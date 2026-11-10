# Semana 3 — WiFi Sync Long e correção do desvio de frequência

## 1. Objetivos

Nesta semana foi estudado o bloco **`WiFi Sync Long`** do módulo `gr-ieee802-11`, com base na Secção 2.3 do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio* e no guião da unidade curricular. Os objetivos foram:

- Compreender a estimação e a correção do **desvio de frequência** (*Carrier Frequency Offset*, CFO);
- Identificar onde essa correção é implementada no código C++;
- Analisar a função das duas entradas do bloco, incluindo a entrada atrasada;
- Experimentar diferentes valores de desvio de frequência e de atraso;
- Comparar resultados obtidos com um sinal Wi-Fi gerado e com gravações reais fornecidas no Moodle.

As experiências utilizaram o diagrama **`grc/semana3_sync_long.grc`**, desenvolvido a partir do trabalho das Semanas 1 e 2.

## 2. Arquitetura do sistema

A cadeia de processamento utilizada foi, de forma simplificada:

```text
File Source → Head → Channel Model → Throttle
                                      │
                          Autocorrelação normalizada
                                      │
                                WiFi Sync Short
                                      │
                         ┌────────────┴────────────┐
                         │                         │
                      entrada                 Delay = 320
                       direta                     │
                         └────────────┬────────────┘
                                      │
                                WiFi Sync Long
                                      │
                              Tag Debug / File Sink
```

O bloco **`WiFi Sync Short`** identifica regiões com repetição de 16 amostras, características do campo de treino curto (*Short Training Sequence*, STS), e encaminha as amostras selecionadas. O **`WiFi Sync Long`** utiliza a sequência longa de treino (*Long Training Sequence*, LTS), com repetições de 64 amostras, para refinar a sincronização e produzir amostras apropriadas para o processamento OFDM seguinte.

A autocorrelação foi calculada com atraso de **16 amostras**, janela de **48 amostras** no numerador e janela de **64 amostras** para a energia do denominador. No sinal gerado utilizou-se `Add Const = 0.001` para evitar instabilidade nas regiões de silêncio; nas gravações reais utilizou-se `1e-8`, devido à escala muito inferior das amplitudes.

## 3. Estimação e correção do desvio de frequência

### 3.1. Origem do problema

O desvio de frequência resulta, por exemplo, de diferenças entre os osciladores do emissor e do recetor. No sinal complexo de banda-base, manifesta-se como uma rotação progressiva de fase:

$$
r[n] = s[n]e^{j2\pi\Delta f n/F_s},
$$

em que $\Delta f$ é o desvio em hertz e $F_s$ a frequência de amostragem. Nestas experiências, $F_s=20\,\text{MHz}$.

### 3.2. Estimativa inicial e refinamento

O STS contém repetições espaçadas de 16 amostras. A diferença de fase entre duas repetições permite estimar a rotação por amostra. Na implementação estudada, o **`sync_short.cc`** obtém uma estimativa inicial e aplica uma primeira compensação de fase às amostras encaminhadas.

O **`sync_long.cc`** procura pares de picos da correlação com a LTS, preferencialmente separados por **64 amostras**, e calcula uma estimativa residual a partir da diferença de fase dos picos. O algoritmo também considera separações de 63 ou 65 amostras como alternativas. Esta descrição corresponde à versão de código C++ analisada no projeto; o artigo de referência apresenta a estimação baseada no STS como explicação principal.

A correção residual é aplicada às amostras no estado `COPY`, através de uma rotação complexa equivalente a:

```cpp
out[o] = in_delayed[i] * exp(gr_complex(0, d_offset * d_freq_offset));
```

A etiqueta `wifi_start` criada pelo `WiFi Sync Long` transporta o valor:

```cpp
d_freq_offset_short - d_freq_offset
```

Por isso, o campo `Value` da etiqueta representa a **estimativa combinada** segundo a convenção de sinais da implementação, e não apenas a componente residual estimada na LTS. As unidades são **radianos por amostra**. A conversão para hertz é:

$$
\widehat{\Delta f}=\frac{F_s}{2\pi}\,\widehat{\Delta\omega}.
$$

## 4. Testes controlados com desvio de frequência conhecido

Foi utilizado o ficheiro **`semana2_wifi_gerado.bin`**, criado anteriormente a partir do exemplo `wifi_loopback.grc`. Contém 200 000 amostras complexas, com **99 transmissões periódicas**. No `WiFi Sync Short`, mantiveram-se `Threshold = 0.56` e `Min Plateau = 2`.

Para introduzir um CFO conhecido, foi inserido um bloco **`Channel Model`** antes da autocorrelação, com `Noise Voltage = 0`, `Epsilon = 1` e `Taps = 1`. O parâmetro `Frequency Offset` deste bloco é normalizado à frequência de amostragem.

| Desvio introduzido | `Frequency Offset` | Valor observado da etiqueta | Etiquetas `wifi_start` |
|---|---:|---:|---:|
| 0 kHz | `0` | aproximadamente 0 rad/amostra | 99 |
| +20 kHz | `+0.001` | aproximadamente +0.00628318 rad/amostra | 99 |
| −20 kHz | `-0.001` | aproximadamente −0.00628318 rad/amostra | 99 |

O valor teórico para $\pm20\,\text{kHz}$ é:

$$
\Delta\omega=\frac{2\pi(\pm20\,000)}{20\times10^6}
=\pm0.00628319\;\text{rad/amostra}.
$$

As etiquetas surgiram com **1280 amostras de separação na saída** do `WiFi Sync Long`, uma vez que o bloco elimina parte das amostras de treino e os prefixos cíclicos. Estes offsets referem-se ao fluxo de saída, não diretamente às posições do ficheiro de entrada.

**Resultado:** neste sinal controlado, a estimação do CFO apresentou o valor e o sinal esperados em todas as três configurações.

### 4.1. Validação da correção efetiva

A estimação correta da frequência não basta para provar que as amostras foram compensadas. Por isso, foi guardada a saída para o ensaio de **−20 kHz** em `semana3_saida_corrigida_menos20k.bin` e comparada a fase das duas LTS consecutivas de cada transmissão.

Para cada par de blocos de 64 amostras, foi calculado:

$$
C=\sum_{k=0}^{63} y[k+64]y^*[k],
\qquad
\widehat{\Delta f}_{res}=\frac{F_s}{2\pi\,64}\arg(C).
$$

Nos **99 pares de LTS** analisados, obteve-se um **desvio residual médio de aproximadamente +0.00022 Hz**, praticamente nulo em comparação com os −20 000 Hz introduzidos. A diferença de fase esperada antes da correção era **−23,04°** entre duas repetições separadas por 64 amostras; depois da correção ficou aproximadamente em **0°**.

![Validação da correção de frequência](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana3_validacao_correcao_frequencia.png)

*Figura 1 — Diferença de fase entre duas LTS: referência calculada para −20 kHz e saída efetivamente produzida pelo WiFi Sync Long.*

A precisão obtida é própria de uma gravação gerada sem ruído adicional e **não deve ser extrapolada para receção real**.

## 5. Função da entrada atrasada — Delay de 320 amostras

O `WiFi Sync Long` possui uma entrada direta e uma entrada atrasada. A entrada direta é usada para pesquisar a LTS e determinar a referência temporal da trama; a entrada atrasada conserva as amostras enquanto essa pesquisa decorre, para que possam depois ser encaminhadas e corrigidas.

No diagrama de referência, o atraso é **320 amostras**, igual ao valor configurado para `Sync Length`:

$$
T_{320}=\frac{320}{20\times10^6}=16\,\mu s.
$$

Para investigar o impacto deste parâmetro, o `Delay` foi alterado para **256 amostras**, sem modificar `Sync Length` nem os restantes parâmetros. Esta alteração corresponde a uma diferença de **64 amostras**, isto é, **3,2 μs**.

| Indicador | Delay = 320 | Delay = 256 |
|---|---:|---:|
| Amostras de saída | 126 205 | 126 205 |
| Pares examinados | 99 | 99 |
| Correlação normalizada média entre os primeiros dois grupos de 64 amostras | ≈ 1,000 | ≈ 0,118 |
| Alinhamento esperado das duas LTS | Preservado | Deslocado |

A comparação dos ficheiros mostrou que, com `Delay = 256`, o primeiro grupo de 64 amostras corresponde à **segunda LTS** do ensaio com `Delay = 320`; o grupo seguinte já inclui amostras posteriores à LTS. Assim, a correlação baixa não é evidência de que a compensação de frequência tenha falhado: os dois grupos deixaram simplesmente de representar o mesmo padrão repetido.

**Conclusão:** o atraso pode ser modificado, mas não isoladamente. Um valor incompatível com a lógica de pesquisa e seleção do bloco prejudica o **alinhamento temporal**, mesmo quando continuam a surgir amostras e etiquetas.

## 6. Experiências com gravações reais do Moodle

Foram analisados os primeiros **1 000 000 de amostras** (50 ms a 20 MS/s) das gravações dos **canais 36 e 100**. Para estes ensaios, retirou-se o CFO artificial (`Frequency Offset = 0`), manteve-se `Delay = 320` e utilizou-se `Add Const = 1e-8`.

| Indicador | Canal 36 | Canal 100 |
|---|---:|---:|
| Amostras de entrada | 1 000 000 | 1 000 000 |
| Amostras de saída do Sync Long | 188 944 | 240 528 |
| Amostras com autocorrelação acima de 0,56 | 57 113 | 29 751 |
| Maior sequência consecutiva acima do limiar | 2836 | 3088 |

### 6.1. Canal 36 — limitações da autocorrelação

Na primeira experiência de 200 000 amostras, foram observadas **9 etiquetas** na saída do `WiFi Sync Long`, com estimativas de frequência muito variáveis. A comparação dos grupos de 64 amostras associados às etiquetas não forneceu correspondências suficientemente fortes para validar claramente duas LTS consecutivas.

No segmento de 1 milhão de amostras, foram identificadas regiões em que a autocorrelação permanece próxima de **0,75** durante muito mais tempo do que os **160 samples/8 μs** do campo STS. Por exemplo, foi observado um intervalo de **2836 amostras** (aproximadamente **141,8 μs**) acima do limiar.

Este comportamento é compatível com sinais periódicos ou componentes de banda estreita. De facto, para um sinal complexo sinusoidal de amplitude constante, as janelas de 48 e 64 amostras levam, aproximadamente, a:

$$
c[n]\approx\frac{48|A|^2}{64|A|^2}=0.75.
$$

Assim, **autocorrelação elevada não implica necessariamente a presença de um preâmbulo Wi-Fi**.

![Comparação da autocorrelação](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana3_comparacao_autocorrelacao_moodle.png)

*Figura 2 — Diferença entre o plateau associado ao sinal gerado e uma região de autocorrelação prolongada da gravação do canal 36.*

![Comparação espectral](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana3_espectro_lts_vs_candidato_moodle.png)

*Figura 3 — Comparação entre o espectro de uma LTS do sinal gerado e o de um candidato com correlação elevada na gravação do canal 36. O candidato apresenta forte concentração da energia em poucas componentes de frequência.*

Não se conclui que o canal 36 não contenha tramas Wi-Fi; apenas que **os candidatos examinados neste segmento não permitiram validar claramente a sincronização longa**.

### 6.2. Canal 100 — candidatos compatíveis com LTS

A gravação do canal 100 apresentou **menos amostras acima do limiar** de autocorrelação, mas foram encontrados candidatos mais convincentes para as duas LTS, com picos da correlação com o padrão conhecido separados por **64 amostras**.

| Posição na entrada | Posição correspondente na saída | Correlação entre os dois grupos de LTS |
|---:|---:|---:|
| 54 762 | 35 008 | ≈ 0,730 |
| 98 203 | 69 248 | ≈ 0,805 |

No candidato da entrada em **98 203**, a correlação normalizada com a LTS de referência foi aproximadamente **0,584** no primeiro pico e **0,531** no segundo, situado 64 amostras depois. Foi também possível relacionar esse trecho com a saída do `WiFi Sync Long`.

![Procura das duas LTS](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana3_comparacao_lts_canal36_canal100.png)

*Figura 4 — Comparação dos picos de correlação com a LTS conhecida: no candidato do canal 100 observam-se dois picos separados por 64 amostras.*

Estes resultados constituem **indícios de deteção e alinhamento da LTS** no canal 100. Não equivalem, contudo, a uma validação completa da trama, que exigiria etapas posteriores de processamento e descodificação.

### 6.3. Limitações identificadas

A análise das gravações reais evidenciou que:

- Um sinal periódico pode produzir uma métrica de autocorrelação elevada sem corresponder a Wi-Fi;
- Uma etiqueta `wifi_start` não é, por si só, prova de uma trama corretamente sincronizada;
- O `WiFi Sync Long` pode avançar para o encaminhamento de amostras mesmo quando a procura de um par adequado de picos não fornece uma confirmação inequívoca;
- A avaliação deve combinar autocorrelação, correlação com a LTS conhecida e alinhamento das amostras de saída;
- A precisão obtida com dados sintéticos não garante o mesmo desempenho em gravações reais.

## 7. Conclusões

A Semana 3 permitiu estudar o funcionamento do `WiFi Sync Long` e localizar no código C++ os mecanismos de estimação residual, correção de fase, procura da LTS e utilização da entrada atrasada.

Com o sinal Wi-Fi gerado, o recetor estimou corretamente CFO de **0, +20 e −20 kHz**, preservando as **99 deteções**. Para −20 kHz, uma análise independente das amostras de saída confirmou um **desvio residual praticamente nulo**. A alteração de `Delay = 320` para `256` evidenciou a importância do alinhamento temporal: o bloco continuou a produzir saída, mas os grupos selecionados deixaram de representar as duas LTS esperadas.

Nas gravações reais, o canal 36 ilustrou as limitações da deteção baseada exclusivamente na autocorrelação. Já o canal 100 apresentou candidatos mais compatíveis com a estrutura da LTS, com dois picos separados por 64 amostras. Estes ensaios reforçam a necessidade de distinguir **deteção, sincronização e descodificação**, que não são equivalentes.

A análise detalhada da lógica de **alinhamento dos símbolos OFDM**, também realizada pelo `WiFi Sync Long`, será aprofundada na Semana 4, conforme previsto no guião.

## 8. Referências

- Bloessl et al., *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, Secções 2.3 e 2.4.
- Ana Aguiar, *Guide to Work through the 802.11a Receiver Article*, Digital Communications — SDR Project, 2025–2026.
- Código-fonte do módulo `gr-ieee802-11`: `lib/sync_short.cc` e `lib/sync_long.cc`.
