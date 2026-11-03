# Semana 2 — WiFi Sync Short: Deteção de Tramas e Análise de Parâmetros

## 1. Objetivos

Nesta segunda fase do projeto, pretende-se compreender o funcionamento do bloco **WiFi Sync Short** da implementação `gr-ieee802-11`, responsável pela deteção inicial de tramas OFDM IEEE 802.11a.

Os objetivos específicos são:

- Estudar a utilização da autocorrelação normalizada na decisão de deteção.
- Analisar a máquina de estados implementada no bloco (`SEARCH` e `COPY`).
- Compreender os parâmetros `Threshold` e `Min Plateau`.
- Avaliar experimentalmente o efeito destes parâmetros no número de deteções.
- Identificar limitações do método e demonstrar, com um sinal de referência, uma situação de falha de deteção.

O trabalho dá continuidade à [Semana 1 — Fundamentos OFDM e Deteção de Tramas](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-1-%E2%80%90-Fundamentos-OFDM-e-Detecao-de-Tramas).

## 2. Fundamento da Deteção

O preâmbulo IEEE 802.11a contém uma **Short Training Sequence (STS)** constituída por dez repetições de um padrão de 16 amostras, com duração total de 8 µs à frequência de amostragem de 20 MS/s. Esta periodicidade permite detetar regiões de elevada autocorrelação.

O sinal recebido é comparado com uma versão atrasada de 16 amostras. A métrica utilizada pelo detetor é a autocorrelação normalizada:

$$
c[n]=\frac{|a[n]|}{p[n]}
$$

onde $a[n]$ é a autocorrelação complexa e $p[n]$ representa uma estimativa da potência. A normalização reduz a dependência da decisão relativamente à amplitude absoluta do sinal.

Na implementação experimental, foram usadas uma janela de 48 amostras para a autocorrelação e uma janela de 64 amostras para a potência, seguindo `wifi_phy_hier.grc`. Esta escolha difere da formulação simplificada da Secção 2.2 do artigo, que apresenta janelas de igual dimensão. Para um sinal idealmente periódico e de potência aproximadamente constante, esta configuração origina uma métrica próxima de $48/64=0,75$ durante o plateau, como observado na Semana 1.

## 3. Funcionamento do WiFi Sync Short

O bloco recebe três fluxos sincronizados:

| Entrada | Tipo | Informação |
|---|---|---|
| `in` | Complexo | Amostras I/Q originais |
| `abs` | Complexo | Autocorrelação complexa $a[n]$, incluindo a fase |
| `cor` | Real | Métrica normalizada $c[n]$ |

O bloco funciona como uma **válvula**: procura um plateau de autocorrelação, descarta amostras enquanto não encontra uma condição de deteção e, após a deteção, encaminha amostras para os blocos seguintes. Durante esta operação, estima e compensa um desvio de frequência a partir da fase da autocorrelação.

### 3.1. Estado SEARCH

No estado `SEARCH`, o bloco verifica se `cor` ultrapassa o limiar configurado. O contador `d_plateau` aumenta com amostras consecutivas acima desse limiar e é reposto a zero quando a condição deixa de se verificar.

Na implementação analisada, a deteção ocorre quando o contador já atingiu `MIN_PLATEAU`. Por isso, `Min Plateau = 2` exige **três amostras consecutivas** acima do `Threshold`.

Ao confirmar uma deteção, o bloco passa para `COPY`, estima o desvio de frequência e acrescenta ao fluxo de saída uma *stream tag* com a chave `wifi_start`.

### 3.2. Estado COPY

No estado `COPY`, o bloco encaminha amostras e aplica uma rotação de fase para compensar o desvio de frequência estimado. Continua, em paralelo, a observar a autocorrelação e pode criar novas etiquetas `wifi_start` quando deteta outro plateau, respeitando a condição temporal `d_copied > MIN_GAP`.

No código C++ analisado (`sync_short.cc`), foram identificadas as constantes:

| Constante | Valor | Interpretação |
|---|---:|---|
| `MIN_GAP` | 480 amostras | Intervalo mínimo interno antes de admitir uma nova deteção no estado `COPY` |
| `MAX_SAMPLES` | `540 × 80 = 43 200` | Limite de amostras copiadas antes do regresso a `SEARCH`, caso não haja reinicializações por novas deteções |

À frequência de 20 MS/s, estes valores correspondem a 24 µs e 2,16 ms, respetivamente. A lógica de redeteção no estado `COPY` permite reiniciar a contagem de amostras copiadas.

### 3.3. Etiquetas wifi_start e desvio de frequência

A etiqueta `wifi_start` assinala uma **deteção declarada pelo algoritmo** e transporta como valor uma estimativa do desvio angular de frequência:

$$
\widehat{\Delta\omega}=\frac{\arg(a[n])}{16}
$$

O valor está expresso em radianos por amostra. A etiqueta é gerada pelo bloco `sync_short`, podendo ser observada através de `Tag Debug`.

É importante distinguir uma deteção de uma trama corretamente descodificada: a presença de `wifi_start` não confirma, por si só, que tenha sido recebida uma trama IEEE 802.11a válida.

## 4. Implementação no GNU Radio

Foi criado o diagrama `semana2_sync_short.grc` a partir da implementação da Semana 1, preservando os ramos de autocorrelação e potência. Foram acrescentados os blocos `WiFi Sync Short`, `Tag Debug` e `Head`.

O fluxo principal é:

`File Source → Head → Throttle → processamento da autocorrelação → WiFi Sync Short → Tag Debug`

O `WiFi Sync Short` recebe diretamente as amostras complexas, a autocorrelação complexa **antes** de `Complex to Mag` e a métrica real após `Divide`. O `QT GUI Time Sink` permaneceu ligado à métrica normalizada, permitindo a sua observação.

O `Tag Debug` foi configurado para filtrar a chave `wifi_start`. Inicialmente, a impressão de mensagens durante o processamento de toda a gravação provocou instabilidade no ambiente. Para controlar a quantidade de resultados, adicionou-se `Head` e limitou-se cada ensaio a 200 000 amostras.

| Parâmetro experimental | Valor |
|---|---|
| Gravação | `Sample1_20MHz_Channel36.bin` |
| Frequência de amostragem dos dados | 20 MS/s |
| Amostras processadas | 200 000 (segmento inicial de 10 ms) |
| Atraso da autocorrelação | 16 amostras |
| Janela da autocorrelação | 48 amostras |
| Janela da potência | 64 amostras |
| `Tag Debug` | Tipo Complex; filtro `wifi_start` |

Para a experiência de referência foram também criados `semana2_falha_deteccao.grc`, para gerar o sinal Wi-Fi de teste, e `semana2_teste_falha.grc`, para o analisar com a normalização regularizada.

O `Throttle` foi usado apenas para controlar a velocidade de reprodução. Não altera a frequência de amostragem com que os dados foram originalmente adquiridos. O nível de *trigger* do `QT GUI Time Sink` também é independente do `Threshold` usado pelo detetor.

## 5. Procedimento Experimental

Foram efetuados sete ensaios sobre o **mesmo segmento inicial da gravação**, mantendo inalterados os restantes blocos e variando apenas `Threshold` e `Min Plateau`.

Em cada execução, foram recolhidas as etiquetas `wifi_start` apresentadas pelo `Tag Debug`. As etiquetas foram contadas e os intervalos entre offsets consecutivos foram analisados.

Os offsets registados referem-se ao **fluxo de saída** do `WiFi Sync Short`, que pode descartar amostras durante `SEARCH`. Portanto, não devem ser interpretados como posições absolutas das tramas no ficheiro original.

## 6. Resultados Experimentais

| Threshold | Min Plateau | Etiquetas `wifi_start` |
|---:|---:|---:|
| 0,56 | 2 | 107 |
| 0,70 | 2 | 92 |
| 0,80 | 2 | 0 |
| 0,56 | 16 | 104 |
| 0,56 | 64 | 63 |
| 0,56 | 128 | 21 |
| 0,65 | 16 | 90 |

### 6.1. Efeito do Threshold

Com `Min Plateau = 2`, o aumento do limiar de 0,56 para 0,70 reduziu o número de etiquetas de **107 para 92**, uma redução de aproximadamente **14,0%**. Com `Threshold = 0,80`, não foi observada qualquer etiqueta no segmento processado.

A ausência de deteções com 0,80 é coerente com o plateau próximo de 0,75 observado anteriormente para a janela de 48 amostras. Contudo, um valor médio ou aproximado de 0,75 não constitui um limite superior rigoroso para todos os instantes do sinal.

### 6.2. Efeito do Min Plateau

Mantendo `Threshold = 0,56`, os resultados foram:

| Min Plateau | Etiquetas | Redução face a Min Plateau = 2 |
|---:|---:|---:|
| 2 | 107 | — |
| 16 | 104 | 2,8% |
| 64 | 63 | 41,1% |
| 128 | 21 | 80,4% |

A passagem de 2 para 16 teve pouco impacto. Já os valores 64 e 128 reduziram significativamente o número de deteções declaradas. Para `Min Plateau = 128`, são exigidas 129 amostras consecutivas acima do limiar (6,45 µs a 20 MS/s), o que pode tornar difícil reconhecer plateaus mais curtos ou degradados.

### 6.3. Combinação de parâmetros

O ensaio com `Threshold = 0,65` e `Min Plateau = 16` produziu **90 etiquetas**, menos 17 do que a configuração inicial (0,56 / 2), correspondendo a uma redução de **15,9%**.

Como os dois parâmetros foram alterados simultaneamente relativamente à referência, este ensaio não permite isolar a contribuição individual de cada um deles.

### 6.4. Intervalos entre deteções

Uma parte importante das etiquetas apareceu separada por **481 amostras no fluxo de saída**, valor muito próximo do limite `MIN_GAP = 480` presente no código.

| Configuração (Threshold / Min Plateau) | Intervalos exatamente de 481 amostras |
|---|---:|
| 0,56 / 2 | 33 |
| 0,56 / 16 | 33 |
| 0,56 / 64 | 6 |
| 0,56 / 128 | 2 |
| 0,65 / 16 | 16 |

Estes resultados são compatíveis com a redeteção frequente no estado `COPY`, logo após a condição mínima de afastamento voltar a ser satisfeita. **Não permitem, no entanto, concluir que cada uma dessas etiquetas seja um falso alarme.**

## 7. Discussão e Limitações

Os resultados mostram que tanto o limiar de autocorrelação como a duração mínima exigida para o plateau influenciam a quantidade de deteções declaradas.

O uso de valores pouco restritivos pode produzir muitas etiquetas, incluindo potenciais deteções repetidas. Por outro lado, valores demasiado exigentes podem impedir a identificação de regiões com características compatíveis com a sequência curta de treino.

Foram identificadas as seguintes limitações e questões em aberto. A experiência controlada, detalhada nas Secções 7.1–7.3, permitiu validar especificamente a falha causada por um limiar excessivo e identificar um possível mecanismo de falsas deteções numéricas:

1. **Falsos alarmes e deteções perdidas:** na gravação do Moodle não foram identificadas, de forma independente, as posições verdadeiras dos preâmbulos; por isso, não é possível calcular taxas de deteção ou de falsos alarmes para esse conjunto de dados. A experiência com sinal conhecido, descrita adiante, permite uma demonstração controlada da perda de deteção.
2. **Dependência dos parâmetros:** o desempenho depende do `Threshold`, de `Min Plateau`, da duração do plateau e das características do sinal e do ruído.
3. **Redeteção no estado COPY:** a lógica associada a `MIN_GAP` pode gerar etiquetas sucessivas durante regiões prolongadas de correlação elevada.
4. **Duração limitada do encaminhamento:** o código utiliza `MAX_SAMPLES`, embora a deteção de um novo início possa reiniciar a contagem. Esta escolha pode limitar o tratamento de algumas tramas.
5. **Posições das etiquetas:** os offsets observados em `Tag Debug` pertencem à saída do detetor e não identificam diretamente a posição original no ficheiro.

A experiência sobre a gravação do Moodle indicou que `Threshold = 0,80` pode impedir a deteção. O ensaio posterior com sinal Wi-Fi gerado pelo próprio GNU Radio permitiu confirmar esta falha num caso controlado, após estabilizar numericamente a normalização.

### 7.1. Demonstração controlada com um sinal Wi-Fi conhecido

Para complementar os ensaios com a gravação do Moodle, foi criada uma experiência controlada a partir do exemplo `wifi_loopback.grc` do `gr-ieee802-11`. O transmissor `WiFi PHY Hier` foi configurado para **20 MHz**, e as amostras foram recolhidas após `Packet Pad2`, que introduz períodos de preenchimento entre transmissões. O sinal foi guardado em `semana2_wifi_gerado.bin` através de `Head` e `File Sink`.

O ficheiro contém **200 000 amostras complexas** (`complex64`), correspondentes a **10 ms** a 20 MS/s. A análise das amostras identificou **99 regiões periódicas de treino**, separadas por **2021 amostras** (101,05 µs). No plateau, a métrica normalizada aproxima-se de **0,75**, de acordo com a utilização de janelas de 48 amostras para a autocorrelação e de 64 amostras para a energia.

![Preâmbulo Wi-Fi: influência do limiar de deteção](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana2_preambulo_limiares.png)

*Figura: aproximação de um único preâmbulo do sinal gerado, com a autocorrelação normalizada e os limiares de 0,56 e 0,80. O plateau situa-se perto de 0,75: ultrapassa o primeiro limiar mas não o segundo. O eixo temporal indica a posição na gravação.*

### 7.2. Deteções anómalas e instabilidade numérica

Numa primeira fase, sem proteção do denominador, a execução do `WiFi Sync Short` sobre o sinal gerado produziu **105 etiquetas `wifi_start`** com `Threshold = 0,56`. Surgiram também etiquetas com limiares **0,80** (7 etiquetas), **0,90** (13 etiquetas) e até **1,00**, apesar de o plateau observado ser próximo de 0,75. Estas contagens não são necessariamente monótonas: as decisões alteram as transições entre os estados `SEARCH` e `COPY` e os pontos em que surgem novas etiquetas.

Para investigar este comportamento, foi reconstruída em Python a métrica utilizada no GNU Radio:

$$
c[n]=\frac{|a[n]|}{E[n]}
$$

O cálculo de referência, realizado em precisão elevada sobre o ficheiro gerado, apresentou um **máximo de cerca de 0,75033**. O sinal contém períodos de silêncio com amostras nulas; nessas regiões, o denominador pode tornar-se zero. Uma simulação com acumulação em `float32` reproduziu valores infinitos da divisão, compatíveis com o aparecimento de deteções espúrias. Esta simulação constitui evidência do **mecanismo numérico possível**, mas não demonstra isoladamente que cada etiqueta anómala do GNU Radio tenha exatamente essa origem.

![Comparação das deteções antes e depois da regularização](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana2_comparacao_protecao.png)

*Figura: número de etiquetas `wifi_start` registadas no GNU Radio, antes e depois de adicionar 0,001 ao denominador, para os mesmos 200 000 pontos do sinal gerado. O gráfico apresenta contagens de deteções, não de tramas descodificadas. A redução é compatível com a eliminação de deteções espúrias, mas não identifica por si só a origem exata de cada tag.*

Para testar a hipótese no próprio diagrama, inseriu-se um bloco `Add Const` com valor **0,001**, entre o `Moving Average` da energia (64 amostras) e a entrada do denominador do `Divide`:

$$
c_{\varepsilon}[n]=\frac{|a[n]|}{E[n]+\varepsilon},\qquad \varepsilon=0,001.
$$

Com a mesma gravação, o mesmo `Min Plateau = 2` e a mesma janela de 48 amostras, obtiveram-se os seguintes resultados:

| Threshold | Proteção do denominador | Etiquetas `wifi_start` |
|---:|---|---:|
| 0,56 | Não | 105 |
| 0,80 | Não | 7 |
| 0,90 | Não | 13 |
| 1,00 | Não | Foram observadas etiquetas |
| **0,56** | **Sim, +0,001** | **99** |
| **0,80** | **Sim, +0,001** | **0** |
| **1,00** | **Sim, +0,001** | **0** |

Com a normalização regularizada e `Threshold = 0,56`, todas as **99 etiquetas** surgiram com intervalos de **2021 amostras**: os 98 intervalos sucessivos foram iguais. Esta periodicidade coincide com os 99 padrões de treino identificados no ficheiro. Em contrapartida, com `Threshold = 0,80`, **não foi gerada nenhuma etiqueta**, apesar de o mesmo ficheiro continuar a conter os preâmbulos. Esta constitui uma **demonstração controlada de falha de deteção por limiar excessivo**.

### 7.3. Limites da regularização e implicações

A constante `0,001` foi adequada à amplitude do **sinal sintético usado neste ensaio**, cuja energia acumulada durante as transmissões é muito superior a esse valor. **Não deve ser considerada universal**: num sinal muito mais fraco, uma constante fixa pode reduzir artificialmente a métrica e provocar perdas de deteção.

Uma solução mais robusta consiste em verificar se a energia ultrapassa um limiar mínimo antes de efetuar a divisão:

$$
c[n]=
\begin{cases}
\dfrac{|a[n]|}{E[n]}, & E[n]>E_{\min} \\
0, & E[n]\leq E_{\min}
\end{cases}
$$

O valor de $E_{\min}$ deve ser escolhido de acordo com a escala de potência e com o nível de ruído, idealmente de forma adaptativa. Também é relevante avaliar a estabilidade numérica dos blocos utilizados para calcular as somas móveis.

**Conclusão da demonstração:** no sinal Wi-Fi conhecido, o algoritmo detetou 99 regiões periódicas com `Threshold = 0,56` após regularização, mas nenhuma com `Threshold = 0,80`. Foram ainda observadas deteções anómalas sem proteção numérica, eliminadas nesta experiência com a regularização. As contagens anteriores sobre a gravação do Moodle mantêm-se como resultados observados da implementação original, mas não permitem distinguir, sem validação independente, tramas reais de falsas deteções.


## 8. Conclusões

Nesta segunda fase foi estudado o funcionamento do `WiFi Sync Short`, incluindo a sua máquina de estados, a utilização da autocorrelação normalizada, a criação da etiqueta `wifi_start` e a estimativa inicial do desvio de frequência.

Os sete ensaios realizados mostraram que o aumento do `Threshold` ou do `Min Plateau` pode reduzir substancialmente o número de deteções. Foi também observada uma relação entre deteções sucessivas e a constante `MIN_GAP`, o que merece atenção na avaliação da robustez do algoritmo.

Os resultados sobre a gravação do Moodle caracterizam a **sensibilidade da decisão de deteção**, mas não permitem determinar a qualidade de cada deteção sem referência independente. A experiência adicional com um sinal Wi-Fi conhecido confirmou **99 deteções periódicas para `Threshold = 0,56` e zero para `Threshold = 0,80`**, com proteção numérica do denominador. Foi também identificado o risco de deteções espúrias durante períodos de energia nula ou muito reduzida.

Como continuação, pretende-se avançar para o estudo do **WiFi Sync Long**, associado à correção do desvio de frequência e à sincronização temporal.

## 9. Referências

1. Bloessl, B., Segata, M., Sommer, C., & Dressler, F. (2013). *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, Secção 2.2.
2. [gr-ieee802-11 — Repositório da implementação](https://github.com/bastibl/gr-ieee802-11), em particular `lib/sync_short.cc`.
3. Aguiar, A. (2025–2026). *Guide to Work through the 802.11a Receiver Article*, guião fornecido na unidade curricular de Comunicações Digitais.
4. [Semana 1 — Fundamentos OFDM e Deteção de Tramas](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-1-%E2%80%90-Fundamentos-OFDM-e-Detecao-de-Tramas).
