# Melhorias – Fase 4 – Avaliação quantitativa do desempenho do recetor

## Objetivos

Nesta fase, pretendeu-se avaliar quantitativamente o desempenho do recetor IEEE 802.11 através do cálculo automático da Packet Error Rate (PER), estudando a influência do ruído, da propagação multipercurso e dos diferentes algoritmos de equalização.

Pretendeu-se também validar as melhorias introduzidas na fase anterior em diferentes condições de funcionamento.

## 1. Cálculo automático da PER

Foi desenvolvido o script `benchmark_per.py`, que permite automatizar a execução dos ensaios, contabilizar as tramas corretamente recebidas e calcular a PER:

$$
\mathrm{PER} = \frac{N_{\mathrm{TX}}-N_{\mathrm{RX}}}{N_{\mathrm{TX}}}\times 100\%
$$

Ao contrário da taxa de validação CRC anteriormente utilizada, a PER considera também as tramas que não foram detetadas pelo recetor.

Foi reutilizada a gravação sintética `semana2_wifi_gerado.bin`, contendo 200 000 amostras. Foram consideradas apenas as primeiras 198 500 amostras, correspondentes a 98 tramas completas, excluindo uma trama incompleta no final da gravação.

A identificação das tramas recebidas é realizada através da comparação com uma referência sem ruído, evitando a contabilização de tramas duplicadas ou desconhecidas. As identidades das tramas transmitidas foram inferidas a partir da descodificação de referência com o STA, validada pela contagem independente dos grupos de amostras ativas.

## 2. Metodologia experimental

Os ensaios foram realizados utilizando os seguintes parâmetros:

| Parâmetro | Configuração |
|---|---|
| Frequência de amostragem | 20 MHz |
| Tramas por ensaio | 98 |
| Equalizadores | LS, LMS, COMB e STA |
| SNR (dB) | −5, −2, 0, 2, 4, 6, 8, 10, 15, 20 e 30 |
| Sementes de ruído | 42, 43 e 44 |
| Modelo de ruído | AWGN complexo |

Foram considerados três modelos de canal:

| Canal | Taps antes da normalização |
|---|---|
| Plano | `[1]` |
| Eco moderado | `[1, 0, 0, 0.3]` |
| Eco forte | `[1, 0, 0, 0.7]` |

A energia dos canais foi normalizada e a potência do ruído foi ajustada em função do SNR pretendido, considerando as janelas de transmissão. Para cada combinação de canal e SNR foram realizadas três repetições, com as mesmas sementes de ruído para os diferentes equalizadores. Foi realizado ainda um ensaio sem ruído adicional por canal e equalizador.

O script permite exportar automaticamente os resultados em CSV, os parâmetros experimentais em JSON e os gráficos em SVG.

## 3. Comparação dos equalizadores

Foram realizados 408 ensaios utilizando os quatro equalizadores e os três modelos de canal, com um threshold de deteção de 0,55.

No canal plano, os quatro equalizadores apresentaram desempenhos semelhantes. Com o aumento da intensidade do multipercurso, as diferenças tornaram-se mais evidentes.

A tabela seguinte apresenta os valores de PER obtidos para um SNR de 6 dB, considerando as três repetições (294 tramas transmitidas por condição).

| Equalizador | Canal plano | Eco moderado | Eco forte |
|---|---:|---:|---:|
| LS | 0,68% | 0,68% | 14,97% |
| LMS | 0,68% | 0,68% | 38,44% |
| COMB | 0,68% | 1,02% | 29,93% |
| STA | 0,68% | 0,68% | 5,44% |

O equalizador STA apresentou o melhor desempenho no canal com eco forte a 6 dB, reforçando a sua seleção para os ensaios seguintes.

## 4. Comparação do recetor original e melhorado

A comparação inicial revelou que o recetor melhorado na Fase 3 apresentava uma PER superior à do recetor original para determinados valores de SNR.

Após análise das configurações, verificou-se que os recetores utilizavam thresholds diferentes:

- Recetor original: 0,50.
- Recetor melhorado: 0,55.

Foram realizados novos ensaios utilizando um threshold de 0,50 no recetor melhorado, mantendo a proteção do denominador da autocorrelação. Cada benchmark completo com o STA incluiu 102 ensaios.

### Resultados para SNR = 4 dB

| Canal | Original (0,50) | Melhorado (0,55) | Melhorado (0,50) |
|---|---:|---:|---:|
| Plano | 7,14% | 64,63% | 7,14% |
| Eco moderado | 12,24% | 69,73% | 12,24% |
| Eco forte | 42,86% | 83,33% | 42,86% |

A redução do threshold permitiu recuperar o desempenho do recetor original na presença de ruído.

### Resultados sem ruído adicional

| Canal | Tramas recebidas — original | Tramas recebidas — melhorado (0,50) |
|---|---:|---:|
| Plano | 95/98 | 98/98 |
| Eco moderado | 87/98 | 98/98 |
| Eco forte | 86/98 | 98/98 |
| Total | 268/294 | 294/294 |
| PER global | 8,84% | 0,00% |

O recetor melhorado manteve as vantagens da proteção do denominador, recuperando todas as tramas nos três canais sem ruído adicional.

Nos 33 cenários com ruído avaliados utilizando o STA e um threshold de 0,50, ambos os recetores apresentaram valores de PER agregada iguais.

## 5. Configuração final do recetor

| Parâmetro | Valor |
|---|---|
| Equalizador | STA |
| Threshold | 0,50 |
| Minimum Plateau | 32 |
| Moving Average — numerador | 48 |
| Moving Average — denominador | 64 |
| Proteção do denominador | Ativa |

## 6. Conclusões

O desenvolvimento do sistema automático de cálculo da PER permitiu realizar uma avaliação quantitativa e reprodutível do desempenho do recetor.

Os resultados demonstraram a influência do SNR e da propagação multipercurso na recuperação das tramas, bem como as vantagens do equalizador STA nas condições de multipercurso forte estudadas.

A avaliação permitiu ainda identificar uma limitação associada ao threshold utilizado na fase anterior. A sua redução para 0,50 permitiu preservar os benefícios da proteção do denominador sem comprometer a robustez ao ruído relativamente ao recetor original, nas condições experimentais consideradas.

Estas conclusões são específicas da gravação, dos modelos de canal e das configurações utilizadas. Uma PER medida de 0% indica que não foram observadas perdas nos ensaios considerados, não que a probabilidade de erro seja necessariamente nula.

Na próxima fase serão avaliadas técnicas adicionais de pré-processamento do sinal, utilizando as métricas desenvolvidas nesta fase para determinar a sua eficácia.
