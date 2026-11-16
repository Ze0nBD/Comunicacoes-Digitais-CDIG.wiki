# Semana 4 — Alinhamento temporal dos símbolos OFDM

## 1. Objetivos

Nesta semana foi estudado o **alinhamento temporal dos símbolos OFDM** de um recetor IEEE 802.11a, de acordo com a Secção 2.4 do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio* e com o guião da unidade curricular de Comunicações Digitais. Os objetivos foram:

- Compreender o algoritmo de alinhamento temporal implementado no bloco `WiFi Sync Long`;
- Explicar a utilização de *matched filtering* para alinhamento e de autocorrelação para deteção inicial de tramas;
- Relacionar a equação (6) do artigo com o código C++;
- Interpretar a adição de 64 amostras na equação (7);
- Compreender o funcionamento do `Stream to Vector` e verificar a organização dos vetores OFDM;
- Observar a FFT de um símbolo corretamente alinhado e estudar o efeito de um desalinhamento artificial.

O diagrama GNU Radio usado nesta experiência foi guardado em [`grc/semana4_alinhamento_ofdm.grc`](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/blob/main/grc/semana4_alinhamento_ofdm.grc).

## 2. Estrutura temporal de um símbolo OFDM

Para IEEE 802.11a, com frequência de amostragem de **20 MS/s**, cada símbolo OFDM transmitido ocupa **80 amostras**, divididas em:

| Componente | Número de amostras | Duração |
|---|---:|---:|
| Prefixo cíclico (CP) | 16 | 0,8 µs |
| Parte útil para a FFT | 64 | 3,2 µs |
| Símbolo OFDM completo | 80 | 4,0 µs |

O prefixo cíclico é removido antes da FFT. A FFT de 64 pontos deve receber **as 64 amostras úteis do mesmo símbolo**, devidamente alinhadas. Um alinhamento incorreto pode provocar rotação de fase nas subportadoras ou, se houver mistura de símbolos consecutivos, interferência e distorção espectral.

As sequências de treino longas (*Long Training Sequences*, LTS) contêm um padrão conhecido de 64 amostras, repetido. O recetor utiliza esse padrão para obter uma referência temporal precisa.

## 3. Autocorrelação versus matched filtering

Na deteção inicial, o `WiFi Sync Short` explora a **repetição de 16 amostras** do campo de treino curto (*Short Training Sequence*, STS). A autocorrelação compara o sinal com uma versão atrasada dele próprio, produzindo uma região de valores elevados (*plateau*) quando há repetição. Esta operação é adequada para uma procura contínua e eficiente de possíveis tramas, mas pode reagir também a outros sinais periódicos.

O **alinhamento temporal preciso** é efetuado pelo `WiFi Sync Long`, que compara o sinal recebido com a **LTS conhecida**. A correlação adaptada (*matched filtering*) origina picos estreitos nas posições em que a referência coincide com as amostras recebidas. A procura decorre numa janela mais limitada, depois da deteção inicial e da primeira compensação de frequência.

Assim, a autocorrelação permite detetar *aproximadamente* uma trama, enquanto a correlação com a LTS permite identificar *mais precisamente* a referência temporal dos símbolos. O uso de *matched filtering* desde o início seria possível, mas mais exigente como operação contínua e mais sensível à correspondência com a referência antes da sincronização inicial.

## 4. Algoritmo e implementação no `sync_long.cc`

### 4.1. Equação (6): correlação com a LTS e seleção dos picos

O artigo descreve a seleção dos **três maiores picos** da correlação entre uma janela de 64 amostras do sinal recebido e a LTS conhecida:

$$
N_P=\underset{n}{\mathrm{arg\,max}_3}
\left|\sum_{k=0}^{63}s[n+k]LT^*[k]\right|
$$

Nesta expressão, `arg max₃` representa as posições dos três maiores valores da métrica; `LT[k]` é a sequência de treino conhecida. A conjugação depende da convenção adotada para o filtro de correlação.

Na implementação C++ estudada, a operação de correlação surge no estado `SYNC`:

```cpp
d_fir.filterN(
    d_correlation,
    in,
    std::min(SYNC_LENGTH, std::max(ninput - 63, 0))
);
```

Os resultados são associados aos respetivos índices e armazenados:

```cpp
d_cor.push_back(pair<gr_complex, int>(d_correlation[i], d_offset));
```

A função `search_frame_start()` ordena os candidatos pela magnitude:

```cpp
assert(d_cor.size() == SYNC_LENGTH);
d_cor.sort(compare_abs);
vector<pair<gr_complex, int>> vec(d_cor.begin(), d_cor.end());
```

**Diferença entre artigo e código:** embora a equação (6) descreva os três maiores picos, esta implementação analisa **os quatro maiores** (`vec[0]` a `vec[3]`) e procura um par cuja separação seja preferencialmente de 64 amostras. Também são aceites separações de 63 ou 65 amostras como alternativas:

```cpp
int diff = abs(get<1>(vec[i]) - get<1>(vec[k]));
if (diff == 64) {
    d_frame_start = min(get<1>(vec[i]), get<1>(vec[k]));
    d_freq_offset = arg(first * conj(second)) / 64;
    return;
}
```

Os mesmos picos contribuem para a referência temporal e para o refinamento do desvio de frequência analisado na Semana 3. A obtenção de dois picos com a separação prevista é um critério de sincronização, mas, isoladamente, não garante a descodificação válida da trama.

### 4.2. Equação (7): porque se adicionam 64 amostras?

No artigo, a posição de referência do primeiro símbolo após a LTS é dada por:

$$
n_P=\max(N_P)+64.
$$

A adição de **64 amostras** deve-se ao facto de o último pico da correlação se situar uma repetição longa (64 amostras) antes do fim da região de treino considerada. Esta operação desloca a referência para o início do primeiro símbolo OFDM que se segue, **incluindo o seu prefixo cíclico**.

Na implementação analisada, a lógica não escreve explicitamente `max + 64`: guarda a posição do **primeiro** pico do par como `d_frame_start` e utiliza a posição relativa

```cpp
int rel = d_offset - d_frame_start;
```

Por exemplo, para dois picos separados por 64 amostras, nas posições 110 e 174:

- Artigo: `174 + 64 = 238`;
- Código: `d_frame_start = 110`; os primeiros 128 índices relativos (`rel = 0 ... 127`) são reservados às duas LTS; a região do símbolo seguinte começa em `110 + 128 = 238`.

As duas descrições são compatíveis **quando se usa a mesma referência temporal**, tendo em conta o atraso da entrada `in_delayed` do bloco.

### 4.3. Remoção do prefixo cíclico no estado `COPY`

A seleção de amostras na implementação é feita pela condição:

```cpp
if (rel >= 0 && (rel < 128 || ((rel - 128) % 80) > 15)) {
    out[o] = in_delayed[i] *
             exp(gr_complex(0, d_offset * d_freq_offset));
    o++;
}
```

A condição conserva os **primeiros 128 elementos** correspondentes às duas LTS. Para os símbolos seguintes, considera períodos de 80 amostras e elimina os primeiros 16 elementos de cada período:

| Intervalo de `rel` | Conteúdo | Ação |
|---|---|---|
| 0–63 | LTS 1 | Conservar |
| 64–127 | LTS 2 | Conservar |
| 128–143 | CP do símbolo SIGNAL | Descartar |
| 144–207 | 64 amostras úteis do SIGNAL | Conservar |
| 208–223 | CP do símbolo seguinte | Descartar |
| 224–287 | 64 amostras úteis do símbolo seguinte | Conservar |

O índice de entrada e `d_offset` avançam em todas as amostras; o índice de saída só avança quando uma amostra é conservada. A amostra copiada é obtida de `in_delayed`, pois a correlação e a pesquisa dos picos exigem antecipadamente uma janela de observação. A exponencial complexa realiza a compensação residual de frequência.

## 5. Stream to Vector e FFT

No GNU Radio Companion, foi adicionada a cadeia:

```text
WiFi Sync Long
       |
Stream to Vector (64) ----> Tag Debug (Vector Length = 64)
       |
     FFT (64, Forward, Shift = Yes, janela retangular)
       |
Complex to Mag (Vector Length = 64)
       |
QT GUI Vector Sink (Vector Size = 64)
```

O bloco `Stream to Vector` **não executa sincronização nem FFT**: agrupa cada conjunto de 64 amostras complexas consecutivas num único item vetorial. A FFT recebe esse vetor no domínio do tempo e devolve 64 componentes complexas no domínio da frequência:

$$
X[k]=\sum_{n=0}^{63}x[n]e^{-j2\pi kn/64}.
$$

Com `Shift = Yes`, o índice das componentes apresentadas varia de `−32` a `+31`. Em IEEE 802.11a, **52 componentes são ocupadas** (`−26` a `−1` e `+1` a `+26`), incluindo 48 subportadoras de dados e quatro pilotos; a componente DC e as restantes posições são não utilizadas.

É importante distinguir os domínios: **64 amostras no tempo** entram na FFT, da qual saem **64 componentes de frequência**. O eixo horizontal do gráfico da FFT indica os índices das subportadoras, não os índices temporais das amostras.

## 6. Experiências e resultados

### 6.1. Sinal e parâmetros utilizados

Foi reutilizado o sinal controlado `semana2_wifi_gerado.bin`, com 200 000 amostras complexas e 99 transmissões periódicas. A cadeia manteve `WiFi Sync Short` com `Threshold = 0.56` e `Min Plateau = 2`, `Sync Length = 320` e `Delay = 320`. O `Channel Model` foi configurado sem CFO artificial (`Frequency Offset = 0`), e a proteção da normalização por autocorrelação foi reposta para `Add Const = 0.001`, adequada à escala deste sinal gerado.

### 6.2. Magnitude da FFT de um vetor alinhado

![Magnitude da FFT — subportadoras OFDM](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana4_fft_lts.png)

*Figura 1 — FFT de 64 pontos na saída do Stream to Vector. As 52 posições ocupadas apresentam magnitudes semelhantes; DC e subportadoras de guarda apresentam magnitude quase nula.*

A imagem é compatível com a FFT de uma LTS do sinal gerado. Como estamos a visualizar magnitudes, **este gráfico, isoladamente, não permite identificar inequivocamente qual dos vetores está representado**: outros símbolos BPSK do sinal gerado podem produzir magnitudes semelhantes.

### 6.3. Verificação dos vetores guardados

A saída vetorial foi guardada em `semana4_vetores_ofdm.bin` e analisada como amostras `complex64` organizadas em linhas de 64 elementos.

| Indicador | Resultado |
|---|---:|
| Amostras complexas guardadas | 126 144 |
| Vetores completos de 64 amostras | 1971 |
| Transmissões identificadas pela estrutura conhecida | 99 |
| Grupos completos de 20 vetores | 98 |
| Vetores do último grupo incompleto | 11 |
| Correlação normalizada entre as duas LTS | ≈ 1,000000 |

Nas transmissões completas, observou-se o padrão seguinte:

- Vetor 0: LTS 1;
- Vetor 1: LTS 2;
- Vetor 2: símbolo SIGNAL, após remoção do CP;
- Vetores 3–16: 14 símbolos de dados;
- Vetores 17–19: vetores a zero correspondentes a preenchimento/alinhamento do fluxo de saída, **não** a símbolos transmitidos.

A correlação praticamente unitária entre as LTS consecutivas confirma que estas sequências foram extraídas com o alinhamento esperado no sinal controlado. A identificação do símbolo SIGNAL baseia-se na sua posição e na estrutura conhecida da trama, e não na descodificação do conteúdo.

### 6.4. Efeito de um desalinhamento artificial de 16 amostras

Para demonstrar a importância da seleção da janela da FFT, foi realizada uma experiência **em Python**, a partir do ficheiro produzido pelo GNU Radio. Comparamos:

- **Janela correta:** as 64 amostras úteis do símbolo SIGNAL;
- **Janela deslocada 16 amostras:** as últimas 48 amostras úteis do SIGNAL e as primeiras 16 amostras do símbolo seguinte.

![FFT com alinhamento correto e desalinhamento artificial](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana4_fft_alinhamento_correto_vs_deslocado.png)

*Figura 2 — Comparação das magnitudes da FFT no símbolo SIGNAL: alinhamento correto (azul) e janela temporal artificialmente deslocada 16 amostras (laranja).*

No primeiro símbolo examinado, as magnitudes das posições ocupadas eram praticamente constantes no caso alinhado (aproximadamente 8,875, na escala utilizada); com o deslocamento passaram a variar aproximadamente entre 1,84 e 14,83. A maior magnitude nas posições de guarda/DC passou de aproximadamente zero para 4,32. A fração de energia nessas posições passou de aproximadamente 0% para 2,90%.

Repetindo o teste nas 98 transmissões completas, a diferença espectral relativa mediana, após compensar a rotação de fase esperada para um simples deslocamento circular, foi de cerca de **67,9%** para 16 amostras. Esta métrica **não** representa uma taxa de erros de bits.

**Limitação da experiência:** o ficheiro usado já não contém prefixos cíclicos. Assim, a janela deslocada mistura intencionalmente **dois símbolos diferentes**. Não demonstra o comportamento de um pequeno erro temporal que ainda permaneça dentro do intervalo de proteção do CP, caso em que pode predominar uma rotação de fase por subportadora.

## 7. Conclusões

Nesta semana foi estudado o alinhamento temporal efetuado pelo `WiFi Sync Long`, relacionando o algoritmo do artigo com a implementação C++ de correlação, seleção de picos e remoção dos prefixos cíclicos. A equação (6) corresponde à procura de picos do filtro adaptado à LTS; a equação (7) permite obter a referência para o primeiro símbolo OFDM após o preâmbulo. A implementação analisada utiliza uma referência relativa ao primeiro pico e conserva 128 amostras de LTS antes de selecionar blocos úteis de 64 amostras.

O `Stream to Vector` agrupou corretamente a saída em vetores de 64 elementos, preparando-os para uma FFT de 64 pontos. No sinal gerado, as duas LTS consecutivas apresentaram correlação praticamente unitária. A experiência com deslocamento artificial mostrou que misturar amostras de símbolos diferentes provoca distorção da FFT e energia em posições normalmente não utilizadas.

Assim, os resultados ilustram a importância do alinhamento OFDM para o processamento em frequência. A **correção de fase** das subportadoras após a FFT será estudada na Semana 5.

## 8. Referências

1. B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, 2013, Secção 2.4 (equações 6–8).
2. A. Aguiar, *Guide to Work through the 802.11a Receiver Article*, Comunicações Digitais — SDR Project, 2025–2026, Semana 4.
3. [Código-fonte `gr-ieee802-11`](https://github.com/bastibl/gr-ieee802-11), nomeadamente `lib/sync_long.cc`.
