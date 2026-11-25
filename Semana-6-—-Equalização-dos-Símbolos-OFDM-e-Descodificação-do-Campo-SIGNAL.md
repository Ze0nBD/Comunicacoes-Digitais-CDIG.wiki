# Semana 6 — Equalização dos Símbolos OFDM e Descodificação do Campo SIGNAL

## 1. Objetivos

Nesta semana foram estudadas as Secções **2.6 — OFDM Equalize Symbols** e **2.7 — OFDM Decode Signal** do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*. Os objetivos foram compreender a equalização das subportadoras, identificar as funções desempenhadas pelo equalizador e estudar a estrutura da trama IEEE 802.11a e a descodificação do campo SIGNAL.

Foram realizados ensaios com um sinal sintético sujeito a multipercurso e ruído, seguidos de uma investigação adicional sobre a deteção de tramas nas gravações reais do Moodle. Esta investigação permitiu comparar duas implementações da autocorrelação e recuperar os símbolos de dados de uma trama real, cuja integridade foi posteriormente validada em Python.

## 2. Equalização dos símbolos OFDM

### 2.1. Modelo do canal

Após a sincronização, remoção do prefixo cíclico e FFT, a transmissão pode ser representada, para cada subportadora, por

$$
Y[k]=H[k]X[k]+W[k],
$$

onde $X[k]$ representa o símbolo transmitido, $H[k]$ a resposta complexa do canal, $Y[k]$ o símbolo recebido e $W[k]$ o ruído. Este modelo pressupõe um alinhamento adequado, um canal aproximadamente constante durante o símbolo e um prefixo cíclico suficiente para acomodar o multipercurso.

O canal pode introduzir alterações de amplitude e fase diferentes para cada subportadora. A equalização procura compensar estas alterações antes de tomar as decisões de desmodulação.

### 2.2. Estimação do canal pelo método LS

As duas sequências longas de treino (LTS) transportam valores conhecidos pelo recetor. Para uma subportadora ativa, sendo $L[k]$ o valor de treino conhecido, a estimação LS (*Least Squares*) utilizada neste trabalho é dada por

$$
\hat H[k]=\frac{Y_1[k]+Y_2[k]}{2L[k]}.
$$

A média das duas LTS reduz a influência do ruído na estimação. Uma vez obtida a resposta do canal, os símbolos seguintes são equalizados através de

$$
\hat X[k]=\frac{Y[k]}{\hat H[k]}.
$$

Para um canal conhecido exatamente, esta operação equivale a recuperar $X[k]$ acrescido do termo $W[k]/H[k]$. Assim, a equalização não elimina o ruído e pode amplificá-lo nas subportadoras onde a magnitude do canal é reduzida. Na prática, existe ainda erro na própria estimação de $H[k]$.

### 2.3. Implementação em C++

Na versão `maint-3.10` do módulo `gr-ieee802-11`, o algoritmo encontra-se em [`lib/equalizer/ls.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/equalizer/ls.cc), na função `ls::equalize()`. Esta função é chamada pelo bloco **WiFi Frame Equalizer**, implementado em [`lib/frame_equalizer_impl.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc).

O índice do símbolo determina a operação a realizar:

| Índice | Símbolo | Operação |
|---:|---|---|
| 0 | Primeira LTS | Guardar os 64 valores recebidos em `d_H` |
| 1 | Segunda LTS | Estimar a resposta do canal e a SNR |
| 2 | SIGNAL | Equalizar e tomar decisões BPSK |
| 3 em diante | DATA | Equalizar e desmodular segundo o RATE descodificado |

Na segunda LTS, para cada uma das 52 subportadoras ocupadas, o código soma os valores das duas sequências e divide pelo dobro do valor conhecido:

```cpp
d_H[i] += in[i];
d_H[i] /= LONG[i] * gr_complex(2, 0);
```

Nos símbolos seguintes, a correção e a decisão de desmodulação são realizadas por:

```cpp
symbols[c] = in[i] / d_H[i];
bits[c] = mod->decision_maker(&symbols[c]);
```

O algoritmo também calcula uma estimativa da SNR a partir das somas e diferenças das duas LTS, utilizando a expressão implementada em `ls.cc`:

$$
\mathrm{SNR}_{\mathrm{dB}}=10\log_{10}\left(\frac{\sum_k|Y_1[k]+Y_2[k]|^2}{2\sum_k|Y_1[k]-Y_2[k]|^2}\right).
$$

Esta estimativa depende da qualidade da sincronização e da semelhança entre as duas sequências de treino, não constituindo uma medição independente da SNR física.

Das 64 posições da FFT, 52 são ocupadas: 48 transportam dados e quatro são pilotos. A componente DC, as 11 posições de guarda e os quatro pilotos não são entregues como símbolos de dados. Com a FFT deslocada (`Shift = Yes`), os pilotos encontram-se nos índices 11, 25, 39 e 53, e a componente DC no índice 32.

A saída principal `out` do Equalizer fornece vetores de 48 bytes contendo decisões de constelação. Para BPSK cada decisão representa um bit, mas para modulações de ordem superior representa um índice de constelação correspondente a vários bits. A saída de mensagens `symbols` fornece vetores de 48 valores complexos equalizados, permitindo observar a constelação antes das decisões rígidas.

### 2.4. Limitações da implementação original do artigo

O artigo de 2013 descreve uma correção de magnitude baseada numa aproximação da resposta do sistema, dependente das características dos filtros e do transmissor. A precisão dessa correção limitava a implementação original à receção com BPSK e QPSK, uma vez que as modulações de ordem superior exigem distinguir também diferentes níveis de amplitude.

Esta limitação é histórica: na versão atual estudada, o `WiFi Frame Equalizer` dispõe de constelações BPSK, QPSK, 16-QAM e 64-QAM. O método LS estima diretamente a resposta complexa das subportadoras a partir das LTS.

## 3. Validação experimental da equalização

### 3.1. Montagem experimental

O diagrama `grc/semana6_equalizacao_signal.grc` foi construído a partir da montagem da Semana 5. Conservou-se a cadeia de sincronização, FFT de 64 pontos e equalização LS. A rotação artificial introduzida na semana anterior foi desativada, utilizando `[1+0j]*64` no `Multiply Const`.

A visualização anterior à equalização é obtida a partir das 64 posições da FFT, enquanto a visualização posterior é obtida pela saída `symbols` do Equalizer, seguida de `PDU to Tagged Stream`.

| Parâmetro | Valor |
|---|---|
| Frequência de amostragem | 20 MHz |
| FFT | 64 pontos, com Shift |
| Head | 200000 amostras |
| Channel Model — Taps | `[1, 0, 0, 0.5]` |
| Channel Model — Frequency Offset | 0 |
| Channel Model — Epsilon | 1 |
| Equalizer | LS |
| Multiply Const | `[1+0j]*64` |

### 3.2. Canal multipercurso sem ruído

O canal introduz um percurso direto de amplitude 1 e uma réplica atrasada de três amostras, com amplitude 0,5:

$$
h[n]=\delta[n]+0,5\delta[n-3].
$$

A resposta em frequência é dada por

$$
H[k]=1+0,5e^{-j2\pi k3/64}.
$$

O atraso de três amostras é inferior ao prefixo cíclico de 16 amostras utilizado nos símbolos DATA. A magnitude teórica varia entre 0,5 e 1,5, o que explica a forma ondulada observada no gráfico das subportadoras ocupadas. Tendo em conta a escala da FFT do sinal sintético, observaram-se magnitudes aproximadamente entre 4,4 e 13,3.

![Resposta das subportadoras num canal multipercurso](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana6_resposta_canal_multipercurso.png)

*Figura 1 — Magnitudes das subportadoras OFDM e autocorrelação normalizada durante o ensaio de multipercurso.*

Antes da equalização, os símbolos BPSK encontram-se distribuídos em torno de duas circunferências, devido à variação da amplitude e da fase do canal com a subportadora. Após a equalização, recuperam-se os dois pontos esperados, próximos de −1 e +1 no eixo real.

![Constelações antes e depois da equalização LS](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana6_constelacoes_equalizacao.png)

*Figura 2 — Constelações antes da correção e após a equalização de um canal multipercurso sem ruído.*

Os dois gráficos não utilizam a mesma escala nem exatamente o mesmo conjunto de componentes: o primeiro inclui as posições da FFT, enquanto o segundo apresenta apenas os 48 valores complexos de dados. A comparação demonstra a recuperação da estrutura BPSK, e não uma medição direta do ganho do equalizador.

### 3.3. Canal multipercurso com ruído

Repetiu-se o ensaio com `Noise Voltage = 0.1`, mantendo os restantes parâmetros. A presença de ruído provoca dispersão dos pontos antes e depois da equalização. Apesar disso, os dois agrupamentos BPSK continuam reconhecíveis após a correção.

![Constelações na presença de ruído](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana6_constelacao_ruido.png)

*Figura 3 — Efeito do ruído sobre a constelação antes e depois da equalização LS.*

Conclui-se que a equalização compensa a distorção introduzida pelo canal, mas não elimina o ruído. Não foi medida a taxa de erro de bits neste ensaio.

## 4. Estrutura da trama IEEE 802.11a

### 4.1. Delimitação da transmissão

A delimitação de tramas pode ser realizada através de sequências de sincronização, delimitadores especiais ou campos de comprimento. No IEEE 802.11a, o preâmbulo permite identificar o início da transmissão física, enquanto o campo SIGNAL contém a informação necessária para determinar a duração e interpretar os símbolos seguintes.

A unidade transmitida na camada física (PPDU) apresenta a seguinte estrutura, para 20 MHz:

| Campo | Duração | Função |
|---|---:|---|
| STS | 8 µs | Deteção e sincronização inicial |
| LTS | 8 µs | Sincronização fina e estimação do canal |
| SIGNAL | 4 µs | RATE e LENGTH, entre outros bits |
| DATA | Variável | Transporte da PSDU e bits auxiliares |

O campo DATA contém a PSDU (*PHY Service Data Unit*), que transporta a trama da camada MAC, bem como os campos SERVICE, TAIL e PAD. O comprimento indicado no SIGNAL refere-se à PSDU em bytes e não apenas à informação útil da aplicação.

### 4.2. Campo SIGNAL

O SIGNAL possui 24 bits antes da codificação:

| Campo | Posições | Número de bits | Função |
|---|---|---:|---|
| RATE | 0–3 | 4 | Modulação e taxa de codificação do DATA |
| Reserved | 4 | 1 | Reservado |
| LENGTH | 5–16 | 12 | Comprimento da PSDU em bytes |
| Parity | 17 | 1 | Paridade par dos bits 0 a 16 |
| TAIL | 18–23 | 6 | Terminação do codificador convolucional |

Como o recetor ainda desconhece a modulação do DATA, o SIGNAL é sempre transmitido com BPSK e codificação convolucional de taxa 1/2. Os 24 bits originam 48 bits codificados, que são sujeitos a interleaving e mapeados nas 48 subportadoras de dados de um único símbolo OFDM. O SIGNAL não é sujeito ao scrambling aplicado ao DATA.

### 4.3. Descodificação do SIGNAL no C++

Na implementação atual, a equalização e a descodificação do SIGNAL estão integradas em `frame_equalizer_impl.cc`, ao contrário da arquitetura de blocos separados apresentada no artigo.

Quando `d_current_symbol == 2`, a função `decode_signal_field()` recebe as 48 decisões BPSK produzidas pelo equalizador e realiza três operações:

1. `deinterleave()` — restaura a ordem dos bits codificados segundo a tabela `interleaver_pattern`.
2. `d_decoder.decode()` — aplica a descodificação convolucional de Viterbi com parâmetros BPSK 1/2.
3. `parse_signal()` — extrai RATE e LENGTH e verifica a paridade.

O deinterleaving reorganiza os bits sem alterar os seus valores. O seu objetivo é desfazer a distribuição de bits consecutivos por subportadoras distintas, que reduz o impacto de erros em rajada na descodificação convolucional.

Na função `parse_signal()`, as operações de deslocamento binário e OR reconstituem os valores inteiros:

$$
r=\sum_{i=0}^{3}b_i2^i,\qquad L=\sum_{i=5}^{16}b_i2^{i-5}.
$$

A paridade é calculada com XOR sobre os primeiros 17 bits e comparada com o bit recebido na posição 17. Se não coincidir ou se o RATE não for reconhecido, o SIGNAL é rejeitado. A paridade não deteta todos os padrões de erro e não substitui a verificação do CRC da trama MAC.

### 4.4. Modulações e número de símbolos DATA

O valor do RATE é convertido num índice interno de codificação, e o recetor seleciona a modulação a utilizar no DATA:

| RATE (`r`) | Encoding | Modulação | Taxa de código | Bits por símbolo ($N_{\mathrm{DBPS}}$) | Débito a 20 MHz |
|---:|---:|---|---|---:|---:|
| 11 | 0 | BPSK | 1/2 | 24 | 6 Mbps |
| 15 | 1 | BPSK | 3/4 | 36 | 9 Mbps |
| 10 | 2 | QPSK | 1/2 | 48 | 12 Mbps |
| 14 | 3 | QPSK | 3/4 | 72 | 18 Mbps |
| 9 | 4 | 16-QAM | 1/2 | 96 | 24 Mbps |
| 13 | 5 | 16-QAM | 3/4 | 144 | 36 Mbps |
| 8 | 6 | 64-QAM | 2/3 | 192 | 48 Mbps |
| 12 | 7 | 64-QAM | 3/4 | 216 | 54 Mbps |

O número de símbolos DATA é calculado por

$$
N_{\mathrm{SYM}}=\left\lceil\frac{16+8L+6}{N_{\mathrm{DBPS}}}\right\rceil,
$$

onde 16 corresponde aos bits SERVICE e 6 aos bits TAIL. O arredondamento para cima permite incluir os bits de padding necessários para preencher o último símbolo.

Se o SIGNAL for aceite, o bloco cria as tags `frame bytes`, `encoding`, `snr`, `nominal frequency`, `frequency offset`, `beta` e `csi`, associadas ao início do DATA. Estas informações são utilizadas pelos blocos seguintes na descodificação. O número de símbolos calculado permite limitar o processamento do DATA até ao final previsto da trama, salvo se uma nova sincronização o interromper antes.

### 4.5. Validação experimental do SIGNAL

No sinal sintético, com multipercurso e sem ruído, foram obtidas 99 mensagens idênticas:

```text
frame_equalizer :info: encoding: 0 - length: 38 - symbols: 14
```

Para BPSK 1/2 e uma PSDU de 38 bytes:

$$
N_{\mathrm{SYM}}=\left\lceil\frac{16+8\times38+6}{24}\right\rceil=14.
$$

O número de bits de padding é $14\times24-326=10$. Os offsets das 99 tags foram 0, 14, 28, ..., 1372. Todos os 98 intervalos consecutivos contêm exatamente 14 itens de saída, o que é coerente com a delimitação do DATA. A integridade da PSDU sintética ainda não foi avaliada por CRC nesta montagem.

## 5. Investigação adicional da sincronização

### 5.1. Testes iniciais com gravações do Moodle

A gravação do canal 100 (20 MHz) foi inicialmente processada com a mesma cadeia do sinal sintético, sem introduzir distorções artificiais no `Channel Model`. Os ensaios com diferentes thresholds, durações mínimas do plateau e constantes de proteção produziram candidatos SIGNAL, mas as constelações não eram reconhecíveis e as estimativas de SNR eram geralmente reduzidas.

Com `Threshold = 0.65`, `Min Plateau = 32` e um milhão de amostras, a redução do `Add Const` de `1e-3` para `1e-6` aumentou o número de candidatos SIGNAL de 2 para 9, sem confirmar uma receção correta. Os offsets frequentemente indicavam menos símbolos do que os previstos pelo SIGNAL. A aceitação da paridade e do RATE não era suficiente para considerar estes candidatos tramas válidas.

### 5.2. Influência da constante de proteção e dos filtros

A métrica utilizada na deteção é a magnitude da soma de produtos complexos entre o sinal e uma versão atrasada de 16 amostras, dividida pela soma da potência:

$$
M[n]=\frac{\left|\sum_{k=0}^{47}r[n-k]r^*[n-k-16]\right|}{\sum_{k=0}^{63}|r[n-k]|^2+\varepsilon}.
$$

As janelas de 48 e 64 amostras abrangem, respetivamente, os produtos de autocorrelação e as amostras envolvidas nesses produtos. A configuração de referência com `Moving Average` e `Scale = 1` realiza somas deslizantes. No sinal sintético, o plateau obtido é aproximadamente 0,75. A constante $\varepsilon$ evita a divisão por zero e reduz a métrica em regiões de potência muito baixa.

A redução dessa constante provocou perdas de símbolos mesmo no sinal sintético. Foi criada uma montagem experimental independente, `grc/semana6_teste_sincronizacao.grc`, para investigar o problema sem alterar a referência funcional. Foram comparados os blocos `Moving Average` com os filtros FIR de coeficientes unitários utilizados no artigo (`Decimation = 1`).

Os resultados dos registos da consola foram:

| Filtro | Janelas autocorr. / potência | Constante | SIGNAL aceites | Intervalos de 14 símbolos | Intervalos incorretos | Último offset |
|---|---|---|---:|---:|---:|---:|
| Moving Average | 48 / 64 | `1e-3` | 99 | 98 | 0 | 1372 |
| Moving Average | 48 / 64 | `1e-4` | 99 | 93 | 5 | 1362 |
| Moving Average | 48 / 64 | `1e-6` | 97 | 68 | 28 | 1289 |
| Moving Average | 48 / 48 | `1e-6` | 99 | 89 | 9 | 1345 |
| FIR | 48 / 64 | `1e-6` | 99 | 98 | 0 | 1372 |
| FIR | 48 / 64 | Sem constante | 99 | 98 | 0 | 1372 |

O filtro complexo foi configurado com `Taps = [1]*48` e o filtro real da potência com `Taps = [1]*64`. Os resultados foram recuperados integralmente, incluindo na ausência da constante de proteção. A acumulação de erros de precisão numérica na soma deslizante do Moving Average é uma hipótese compatível com estes resultados, mas não foi medida diretamente. A ausência da constante não elimina o risco de divisão por zero em regiões de potência nula.

A substituição dos filtros, por si só, não resolveu a receção da gravação real: com um milhão de amostras, `Threshold = 0.65` e `Min Plateau = 32`, continuaram a surgir os mesmos nove candidatos SIGNAL de baixa qualidade observados anteriormente com Moving Average e `Add Const = 1e-6`.

### 5.3. Identificação de uma trama real

Para investigar a gravação diretamente, foi guardado um segmento de um milhão de amostras complexas (`complex64`), correspondente a 50 ms à taxa de amostragem assumida de 20 MHz.

A análise offline em Python procurou as LTS conhecidas, em vez de depender apenas do detetor de autocorrelação. Foram identificadas duas transmissões com primeiras LTS nas posições 54762 e 67721 (índices de amostra a partir de zero). A descodificação offline com decisões suaves ponderadas pelo canal permitiu recuperar uma trama de controlo CTS de 14 bytes, com CRC válido, em ambas as posições. O estudo prosseguiu com a primeira transmissão.

O máximo da autocorrelação na região STS da primeira transmissão era aproximadamente 0,63. Assim, o threshold de 0,65 impedia a deteção desta trama, apesar de funcionar no sinal sintético. Reduziu-se o threshold para 0,50 e isolou-se a região da gravação em torno da trama.

Configuração final do ensaio, guardada em `grc/semana6_moodle_trama1.grc`:

| Parâmetro | Valor |
|---|---|
| Gravação | Canal 100, 20 MHz |
| File Source — Offset | 54262 amostras |
| Head | 3000 amostras |
| Channel Model — Taps | `[1]` |
| Noise Voltage / Frequency Offset | 0 / 0 |
| FIR — Autocorrelação / Potência | 48 / 64 taps |
| Add Const | Ausente |
| Threshold | 0,50 |
| Min Plateau | 32 |
| Sync Length / Delay | 320 / 320 |
| Frame Equalizer | LS |
| Frequência central / largura de banda | 5,5 GHz / 20 MHz |

Foi obtido no GNU Radio:

```text
frame_equalizer :info: encoding: 0 - length: 14 - symbols: 6
Offset: 0  Key: snr  Value: 5.66577
Offset: 0  Key: frequency offset  Value: 26412.5
```

O número de símbolos previsto é coerente com a expressão teórica:

$$
N_{\mathrm{SYM}}=\left\lceil\frac{16+8\times14+6}{24}\right\rceil=6.
$$

Inicialmente, com `Head = 1500`, foram guardados apenas cinco símbolos DATA. Com `Head = 3000`, obtiveram-se os seis símbolos previstos (288 valores complexos, correspondentes a 2304 bytes). A constelação apresentava dois agrupamentos BPSK, mas com dispersão significativa.

### 5.4. Validação offline da trama recuperada

A análise das amostras à saída do `Sync Long` permitiu confirmar que as duas LTS e os sete símbolos OFDM seguintes (SIGNAL e seis DATA) estavam alinhados com as posições esperadas na gravação. A estimativa de desvio de frequência baseada na comparação direta das LTS da gravação foi de aproximadamente +19,82 kHz, enquanto o GNU Radio indicou +26,41 kHz. A comparação das LTS à saída do `Sync Long` revelou uma diferença residual de cerca de −6,60 kHz.

A partir dos seis símbolos complexos disponibilizados pelo Equalizer, foram testadas offline três métricas de descodificação BPSK, seguidas de deinterleaving, Viterbi, descrambling e verificação do CRC da PSDU:

| Método de decisão | Métrica | CRC da trama recuperada |
|---|---|---|
| Rígida | Sinal da componente real | Inválido |
| Suave | Componente real | Inválido |
| Suave ponderada pelo canal | $|\hat H[k]|^2\mathrm{Re}\{\hat X[k]\}$ | Válido |

A ponderação permite atribuir maior importância às subportadoras com estimativas de canal mais fortes. A recuperação de uma PSDU CTS de 14 bytes com CRC válido confirma que os símbolos complexos entregues pelo recetor continham informação suficiente para recuperar a trama. O resultado foi verificado offline a partir dos binários da experiência; **não corresponde a uma descodificação MAC integral no GNU Radio**. A descodificação do DATA será estudada nas próximas semanas.

A validação foi realizada numa região selecionada da gravação e não demonstra ainda uma receção automática e fiável de todas as tramas do ficheiro.

## 6. Conclusões

O algoritmo LS foi estudado e validado num canal multipercurso controlado, recuperando a estrutura da constelação BPSK. Verificou-se que a presença de ruído limita a qualidade dos símbolos equalizados e que a divisão pela resposta do canal pode amplificar o ruído nas subportadoras mais atenuadas.

A estrutura da trama IEEE 802.11a e a implementação do campo SIGNAL foram analisadas. No sinal sintético, foram descodificados 99 campos SIGNAL com os mesmos valores de RATE e LENGTH, e todos os 98 intervalos entre tags consecutivas corresponderam aos 14 símbolos DATA esperados.

A investigação adicional demonstrou que a escolha dos filtros e da constante de proteção afeta a sincronização do sinal sintético. Com filtros FIR foi possível conservar os resultados de referência mesmo sem a constante. A análise do sinal real revelou também a necessidade de escolher o threshold em função da qualidade dos preâmbulos recebidos, e não apenas do plateau do sinal ideal.

Finalmente, foi recuperada uma trama real de 14 bytes na gravação do canal 100, com validação offline do CRC a partir dos símbolos equalizados pelo GNU Radio. Permanecem por estudar a descodificação integral do DATA dentro do GNU Radio e a deteção automática fiável de tramas em gravações reais.

## 7. Referências

1. B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, Secções 2.6 e 2.7.
2. [gr-ieee802-11 — `ls.cc` (branch `maint-3.10`)](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/equalizer/ls.cc).
3. [gr-ieee802-11 — `frame_equalizer_impl.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc).
4. [gr-ieee802-11 — `wifi_rx.grc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/examples/wifi_rx.grc).
5. Guião da unidade curricular — *Guide to Work through the 802.11a Receiver Article*, Semana 6.
