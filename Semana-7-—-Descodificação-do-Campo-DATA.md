# Semana 7 — Descodificação do Campo DATA

## 1. Objetivos

Nesta semana foi estudada a Secção **2.8 — Frame Decoding** do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, seguindo o guião do projeto. Os objetivos consistiram em compreender a desmodulação digital, o desentrelaçamento (*Deinterleaving*), o desembaralhamento (*Descrambling*) e a recuperação do estado do Scrambler.

Foi integrado o bloco **WiFi Decode MAC** na montagem desenvolvida nas semanas anteriores, permitindo validar a cadeia de receção completa através do CRC. Adicionalmente, estudou-se a influência do ruído e do limiar de deteção na recuperação das tramas. A análise aprofundada da descodificação convolucional fica reservada para a Semana 8.

## 2. Cadeia de descodificação do campo DATA

Na implementação atual do módulo `gr-ieee802-11` (branch `maint-3.10`), a decisão de desmodulação é efetuada no Frame Equalizer. O Decode MAC recebe os índices dos símbolos decididos, extrai os bits, efetua o Deinterleaving, a descodificação convolucional (incluindo o Depuncturing quando aplicável), o Descrambling e a verificação do CRC.

```mermaid
flowchart TD
    A[WiFi Frame Equalizer: equalização e decisão] --> B[Extração dos bits]
    B --> C[Deinterleaving]
    C --> D[Descodificação convolucional]
    D --> E[Descrambling]
    E --> F{CRC válido?}
    F -->|Sim| G[Trama MAC sem FCS]
    F -->|Não| H[Descartar trama]
```

### 2.1. Desmodulação digital

Dos 64 índices da FFT, 48 correspondem a subportadoras DATA, quatro a pilotos e 12 a subportadoras não utilizadas (11 de guarda e uma DC). Assim, são desmodulados 48 símbolos da constelação por símbolo OFDM. O número de bits codificados depende da modulação:

| Modulação | Bits por subportadora ($N_{BPSC}$) | Bits codificados por símbolo OFDM ($N_{CBPS}$) |
|---|---:|---:|
| BPSK | 1 | 48 |
| QPSK | 2 | 96 |
| 16-QAM | 4 | 192 |
| 64-QAM | 6 | 288 |

A modulação pode variar de acordo com o RATE indicado no SIGNAL, mas a alteração do número de subportadoras DATA implicaria alterar a estrutura definida pelo IEEE 802.11a.

No equalizador LS, implementado em [`lib/equalizer/ls.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/equalizer/ls.cc), a equalização e a decisão são efetuadas por:

```cpp
symbols[c] = in[i] / d_H[i];
bits[c] = mod->decision_maker(&symbols[c]);
```

A saída de mensagens `symbols` disponibiliza os 48 valores complexos equalizados para visualização, enquanto a saída principal disponibiliza um vetor de 48 bytes, cada um contendo o índice do ponto decidido. O Decode MAC extrai os bits desse índice:

```cpp
for (int i = 0; i < d_frame.n_sym * 48; i++) {
    for (int k = 0; k < d_ofdm.n_bpsc; k++) {
        d_rx_bits[i * d_ofdm.n_bpsc + k] =
            !!(d_rx_symbols[i] & (1 << k));
    }
}
```

Na BPSK, a decisão rígida (*Hard Decision*) distingue os pontos pelo sinal da componente real, com fronteira em $I=0$. As decisões suaves (*Soft Decisions*) preservam também informação sobre a fiabilidade do símbolo. A implementação atual utiliza decisões rígidas, ao contrário da abordagem de decisões suaves descrita no artigo original.

## 3. Deinterleaving

### 3.1. Princípio de funcionamento

O Interleaving altera a ordem dos bits codificados antes da transmissão, através de permutações conhecidas pelo emissor e recetor. A primeira permutação procura mapear bits consecutivos em subportadoras não adjacentes; a segunda distribui os bits por posições de diferente significância na constelação.

Desta forma, erros concentrados em subportadoras adjacentes podem ficar dispersos na sequência entregue ao descodificador convolucional. O Interleaving não corrige erros por si só.

### 3.2. Implementação em C++

A função `deinterleave()` encontra-se em [`lib/decode_mac.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/decode_mac.cc).

Definindo

$$
s=\max(N_{BPSC}/2,1),
$$

as duas permutações inversas são dadas por

$$
i=s\left\lfloor\frac{j}{s}\right\rfloor+\left(j+\left\lfloor\frac{16j}{N_{CBPS}}\right\rfloor\right)\bmod s,
$$

$$
k=16i-(N_{CBPS}-1)\left\lfloor\frac{16i}{N_{CBPS}}\right\rfloor.
$$

No código, os índices são armazenados nos arrays `first` e `second`:

```cpp
int s = std::max(d_ofdm.n_bpsc / 2, 1);
for (int j = 0; j < n_cbps; j++) {
    first[j] = s * (j / s) +
        ((j + int(floor(16.0 * j / n_cbps))) % s);
}
for (int i = 0; i < n_cbps; i++) {
    second[i] = 16 * i -
        (n_cbps - 1) * int(floor(16.0 * i / n_cbps));
}
```

A reposição da ordem dos bits é efetuada individualmente para cada símbolo OFDM:

```cpp
for (int i = 0; i < d_frame.n_sym; i++) {
    for (int k = 0; k < n_cbps; k++) {
        d_deinterleaved_bits[i * n_cbps + second[first[k]]] =
            d_rx_bits[i * n_cbps + k];
    }
}
```

Para BPSK, $s=1$ e $N_{CBPS}=48$. A primeira permutação inversa reduz-se a $i=j$, ficando

$$
k=16j-47\left\lfloor\frac{j}{3}\right\rfloor.
$$

Por exemplo:

| Posição recebida $j$ | Posição original $k$ |
|---:|---:|
| 0 | 0 |
| 1 | 16 |
| 2 | 32 |
| 3 | 1 |
| 4 | 17 |
| 5 | 33 |

Verifica-se que bits recebidos em posições consecutivas são distribuídos por posições afastadas na sequência original.

## 4. Scrambling e Descrambling

O Scrambling combina os bits de informação com uma sequência pseudoaleatória através da operação XOR, reduzindo a ocorrência de sequências longas de bits iguais. Não constitui encriptação nem acrescenta redundância para correção de erros.

$$
s[n]=b[n]\oplus p[n].
$$

Uma vez gerada a mesma sequência no recetor, o Descrambling recupera a informação original:

$$
\hat b[n]=s[n]\oplus p[n]=b[n].
$$

### 4.1. LFSR de sete bits

O IEEE 802.11a utiliza um registo de deslocamento com realimentação linear (*LFSR*) de sete bits, definido por

$$
G(x)=x^7+x^4+1.
$$

Em cada iteração, o feedback corresponde ao XOR das posições 7 e 4. O estado nulo é excluído, resultando em 127 estados iniciais válidos e numa sequência de período 127 bits.

### 4.2. Recuperação do estado do Scrambler

Antes do Scrambling, os primeiros sete bits do campo SERVICE são conhecidos e iguais a zero. Como $0\oplus p[n]=p[n]$, esses sete bits, após a descodificação convolucional, revelam os primeiros sete valores da sequência pseudoaleatória. O recetor pode assim reconstruir o estado do LFSR após os primeiros sete ciclos, sem receber explicitamente a seed original.

Na função `descramble()`, o estado é reconstruído por:

```cpp
int state = 0;
std::memset(out_bytes, 0, d_frame.psdu_size + 2);
for (int i = 0; i < 7; i++) {
    if (decoded_bits[i]) {
        state |= 1 << (6 - i);
    }
}
out_bytes[0] = state;
```

Os restantes bits do SERVICE e da PSDU são processados pelo ciclo:

```cpp
for (int i = 7; i < d_frame.psdu_size * 8 + 16; i++) {
    feedback = (!!(state & 64)) ^ (!!(state & 8));
    bit = feedback ^ (decoded_bits[i] & 0x1);
    out_bytes[i / 8] |= bit << (i % 8);
    state = ((state << 1) & 0x7e) | feedback;
}
```

As máscaras `64` e `8` selecionam os bits 6 e 3 (posições 7 e 4 do registo). A operação XOR recupera o bit original e as operações de deslocamento atualizam o estado e agrupam os bits em bytes. O ciclo termina no final da PSDU, sem entregar os bits TAIL ou PAD. O primeiro byte interno guarda o estado reconstruído; os dois bytes SERVICE são excluídos da trama MAC entregue.

## 5. Integração do Decode MAC e validação do CRC

Foi criado o diagrama [`grc/semana7_descodificacao_data.grc`](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/blob/main/grc/semana7_descodificacao_data.grc), a partir da montagem da Semana 6. A saída principal do Frame Equalizer foi ligada ao WiFi Decode MAC e a saída de mensagens deste ao Message Debug. Foram removidos os File Sink temporários e o Null Sink redundante.

O CRC-32 é calculado sobre a PSDU, incluindo o FCS recebido, e comparado com o resíduo esperado pelo código:

```cpp
boost::crc_32_type result;
result.process_bytes(out_bytes + 2, d_frame.psdu_size);
if (result.checksum() != 558161692) {
    dout << "checksum wrong -- dropping" << std::endl;
    return;
}
```

O registo `decode_mac :info: encoding: ...` ocorre após esta verificação. Assim, a contagem desses registos permite determinar o número de tramas aceites mesmo com o Debug desativado. A mensagem PDU é publicada sem os quatro bytes do FCS.

### 5.1. Ensaio com a gravação real do Moodle

Foi inicialmente usada a trama isolada da Semana 6 (canal 100, 20 MHz, offset 54262, Head 3000, threshold 0.50 e min plateau 32). Os filtros FIR foram substituídos por Moving Average, sem Add Const. Os dois métodos produziram resultados visualmente equivalentes e os mesmos valores de SNR (5.66577 dB) e desvio de frequência (26412.5 Hz) à precisão da consola, para esta trama.

O SIGNAL indicou BPSK 1/2, PSDU de 14 bytes e seis símbolos DATA. O Decode MAC recebeu os seis símbolos e executou a descodificação, mas rejeitou a PSDU por CRC inválido (`checksum wrong -- dropping`). Portanto, a recuperação integral da trama real dentro do GNU Radio ainda não ficou demonstrada. A validação offline estudada na Semana 6 utilizou decisões suaves ponderadas pelo canal, não disponíveis nesta cadeia de decisão rígida.

### 5.2. Ensaio com o sinal sintético

Com o ficheiro `semana2_wifi_gerado.bin`, foi possível validar a cadeia de receção completa. O SIGNAL indicou BPSK 1/2, PSDU de 38 bytes e 14 símbolos DATA, conforme

$$
N_{SYM}=\left\lceil\frac{16+8\times38+6}{24}\right\rceil=14.
$$

Uma das tramas recebidas continha os seguintes bytes:

```text
08 00 00 00
42 42 42 42 42 42
23 23 23 23 23 23
ff ff ff ff ff ff
00 00
78 78 78 78 78 78 78 78 78 78
6f 82 71 cd
```

| Campo | Comprimento (bytes) |
|---|---:|
| Frame Control | 2 |
| Duration | 2 |
| Address 1 | 6 |
| Address 2 | 6 |
| Address 3 | 6 |
| Sequence Control | 2 |
| Payload | 10 |
| FCS | 4 |
| Total | 38 |

O payload corresponde a `xxxxxxxxxx` (0x78 em ASCII). Após a validação do CRC, o Message Debug apresentou uma PDU de 34 bytes, uma vez que os quatro bytes do FCS foram removidos.

## 6. Investigação adicional da sincronização

Nos primeiros testes com o sinal sintético sem ruído foram novamente observadas interrupções prematuras. Foram comparados os resultados com e sem Add Const, utilizando Moving Average de comprimentos 48 e 64, escala 1, Max Iter 4096 e min plateau 32.

| Head | Threshold | Add Const | SIGNAL | CRC válido | Intervalos de 14 símbolos |
|---:|---:|---:|---:|---:|---:|
| 20000 | 0.50 | Ausente | 10 | 7 | 7/9 |
| 20000 | 0.65 | Ausente | 10 | 9 | 9/9 |
| 200000 | 0.65 | Ausente | 98 | 91 | 91/97 |
| 200000 | 0.65 | 0.001 | 99 | 98 | 98/98 |
| 200000 | 0.65 | Ausente (ruído 0.01) | 99 | 98 | 98/98 |

Os testes confirmam que a constante adicionada ao denominador evita as interrupções observadas neste ensaio e que uma pequena quantidade de ruído permite obter o mesmo número de tramas válidas sem a constante. Estes resultados são compatíveis com a hipótese de problemas de precisão numérica na normalização para potências próximas de zero, mas não demonstram isoladamente a origem exata dos erros.

Optou-se por manter os Moving Average sem Add Const, evitando que uma constante fixa reduza excessivamente a métrica de autocorrelação em sinais de baixa potência. Esta escolha não garante estabilidade em todas as condições; os filtros FIR permanecem uma alternativa caso o problema volte a ocorrer.

## 7. Estudo experimental da influência do ruído

Foram realizados ensaios com o sinal sintético, Head 200000, canal sem multipercurso (`taps = [1]`), min plateau 32, equalizador LS e ausência de Add Const. Inicialmente variou-se apenas o Noise Voltage do Channel Model; posteriormente reduziu-se o threshold de 0.65 para 0.50 para avaliar a sua influência em condições de maior ruído.

### 7.1. Resultados

A tabela apresenta as contagens de registos do Frame Equalizer (SIGNAL) e do Decode MAC (CRC válido). A SNR corresponde à média aritmética, em dB, das estimativas disponíveis nas tags `snr`. Estas estimativas provêm das LTS e não incluem as tramas cujo SIGNAL não foi descodificado.

| Noise Voltage | Threshold | SNR média (dB) | SIGNAL | CRC válido |
|---:|---:|---:|---:|---:|
| 0.00 | 0.65 | — | 98 | 91 |
| 0.01 | 0.65 | 40.54 | 99 | 98 |
| 0.05 | 0.65 | 26.57 | 99 | 98 |
| 0.10 | 0.65 | 20.57 | 99 | 98 |
| 0.20 | 0.65 | 14.61 | 99 | 98 |
| 0.30 | 0.65 | 11.17 | 99 | 98 |
| 0.50 | 0.65 | 7.22* | 1 | 1 |
| 0.50 | 0.50 | 6.99 | 99 | 98 |
| 0.70 | 0.50 | 4.40 | 65 | 62 |
| 0.80 | 0.50 | 3.42 | 19 | 12 |

\* Valor da única trama recebida, não uma média representativa de todas as tramas transmitidas.

Nos ensaios com Noise Voltage entre 0.01 e 0.30 foram observados 98 intervalos consecutivos de 14 símbolos entre tags. A última trama não teve confirmação de CRC, possivelmente devido ao limite de amostras do Head. Os resultados são contagens de uma execução por configuração, não estimativas estatísticas definitivas da taxa de erro de trama.

### 7.2. Influência do ruído e da deteção

O aumento do ruído provocou uma dispersão progressiva dos símbolos em torno dos pontos ideais da BPSK, mesmo após equalização. A duplicação do Noise Voltage de 0.05 para 0.10 e de 0.10 para 0.20 reduziu a SNR em aproximadamente 6 dB, coerentemente com a proporcionalidade entre potência de ruído e quadrado da amplitude.

Com Noise Voltage de 0.50, o threshold de 0.65 permitiu recuperar apenas uma trama. A redução para 0.50 permitiu recuperar 99 campos SIGNAL e validar 98 tramas, mostrando que a deteção constituía uma limitação importante neste ensaio.

Com Noise Voltage de 0.70 e 0.80, observou-se uma diminuição tanto do número de SIGNAL descodificados como das tramas validadas. Para 0.80, a SNR média foi 3.42 dB e apenas 12 das 19 tramas identificadas através do SIGNAL foram aceites pelo Decode MAC. Os 18 intervalos entre tags continuaram iguais a 14 símbolos, pelo que pelo menos seis dos campos DATA completos não resultaram num CRC válido. A ausência de mensagens de Debug detalhadas impede uma classificação individual de todas as tramas rejeitadas ou incompletas, em particular da última trama.

Importa notar que a SNR das tramas aceites pelo SIGNAL não é uma medida de todas as transmissões e que um sinal real pode apresentar interferência, multipercurso e distorções adicionais que não são reproduzidas por este modelo de ruído.

## 8. Configuração final

O diagrama foi deixado configurado para demonstrar a descodificação do sinal sintético:

| Parâmetro | Valor |
|---|---|
| File Source | `semana2_wifi_gerado.bin` |
| Offset | 0 |
| Head | 200000 |
| Sample Rate | 20 MHz |
| Channel Model — Taps | `[1]` |
| Noise Voltage | 0.01 |
| Moving Average | 48 (autocorrelação) / 64 (potência) |
| Scale / Max Iter | 1 / 4096 |
| Add Const | Ausente |
| Threshold / Min Plateau | 0.50 / 32 |
| Frame Equalizer | LS |
| Decode MAC — Log / Debug | Enable / Disable |
| Message Debug | Enable |
| Tag Debug — Key Filter | `snr` |

A configuração final combina um ruído reduzido com um limiar de deteção mais sensível. As contagens da Secção 7 referem-se às configurações efetivamente ensaiadas, não a uma nova medição desta configuração final.

## 9. Conclusões

A integração do Decode MAC permitiu demonstrar a receção completa de tramas sintéticas IEEE 802.11a, desde a deteção do preâmbulo até à recuperação da mensagem e validação do CRC. Foram compreendidas as operações de desmodulação, Deinterleaving e Descrambling, incluindo a reconstrução do estado do Scrambler através dos primeiros sete bits do SERVICE.

Os ensaios demonstraram ainda a influência do ruído e do limiar de deteção na recuperação das tramas. A receção integral de tramas reais dentro do GNU Radio continua a constituir um objetivo a aprofundar, juntamente com a análise da descodificação convolucional na Semana 8.

## 10. Referências

- Guião do projeto `80211aRxGuide.pdf`, Semana 7.
- B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, 2013, Secção 2.8. [DOI](https://doi.org/10.1145/2491246.2491248).
- [gr-ieee802-11 — `lib/decode_mac.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/decode_mac.cc).
- [gr-ieee802-11 — `lib/equalizer/ls.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/equalizer/ls.cc).
- [gr-ieee802-11 — `lib/frame_equalizer_impl.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc).
