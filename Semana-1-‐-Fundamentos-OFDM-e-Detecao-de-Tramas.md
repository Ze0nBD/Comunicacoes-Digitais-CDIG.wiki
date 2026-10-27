
# Semana 1 — Fundamentos OFDM e Deteção de Tramas

## 1. Objetivos

Nesta primeira fase do projeto, pretende-se compreender os fundamentos do sistema IEEE 802.11a, estudar a arquitetura do recetor OFDM apresentado no artigo de referência e analisar o processo de deteção de tramas.

Os principais objetivos são:

- Identificar os parâmetros fundamentais do sistema OFDM IEEE 802.11a.
- Compreender a estrutura do preâmbulo e a sua utilização na sincronização.
- Estudar o algoritmo de deteção de tramas através da autocorrelação.
- Identificar os blocos responsáveis pelo cálculo da autocorrelação e da potência.
- Reproduzir experimentalmente o comportamento apresentado na Figura 2 do artigo.
- Analisar a influência do tamanho da janela de autocorrelação.

## 2. Fundamentos OFDM

A técnica OFDM (*Orthogonal Frequency Division Multiplexing*) permite transmitir informação em paralelo através de múltiplas subportadoras ortogonais.

No IEEE 802.11a, os símbolos são construídos através de uma IFFT de 64 pontos, sendo posteriormente recuperados no recetor através de uma FFT.

### 2.1. Parâmetros do IEEE 802.11a

| Parâmetro | Valor |
|---|---|
| Largura de banda do canal | 20 MHz |
| Frequência de amostragem | 20 MS/s |
| Tamanho da FFT/IFFT | 64 |
| Subportadoras de dados | 48 |
| Subportadoras piloto | 4 |
| Subportadoras não utilizadas | 12 |
| Espaçamento entre subportadoras | 312,5 kHz |
| Duração útil do símbolo OFDM | 3,2 µs |
| Duração do prefixo cíclico | 0,8 µs |
| Duração total do símbolo OFDM | 4 µs |

O espaçamento entre subportadoras é dado por:

$$
\Delta f = \frac{f_s}{N_{\mathrm{FFT}}}
=\frac{20\times10^6}{64}
=312,5\ \text{kHz}
$$

A duração útil de um símbolo OFDM corresponde a:

$$
T_u=\frac{64}{20\times10^6}=3,2\ \mu s
$$

O prefixo cíclico contém 16 amostras, correspondendo a 0,8 µs. Assim, cada símbolo OFDM completo contém 80 amostras e apresenta uma duração de 4 µs.

### 2.2. Distribuição das subportadoras

Das 64 posições disponíveis na FFT, apenas 52 são utilizadas: 48 para dados e 4 para pilotos.

As subportadoras piloto encontram-se nos índices -21, -7, +7 e +21, sendo utilizadas como referências durante a receção.

A subportadora central, de índice 0, não é utilizada. As restantes posições nulas situam-se nas extremidades do espectro e funcionam como bandas de guarda.

## 3. Arquitetura do Recetor OFDM

O recetor apresentado no artigo encontra-se dividido em duas partes principais:

**Deteção de tramas:** identifica o início de uma transmissão através da análise das amostras recebidas.

**Descodificação de tramas:** realiza a sincronização, correção de desvios de frequência e fase, FFT, equalização, desmodulação e recuperação dos dados.

O GNU Radio permite implementar estas operações através de blocos interligados, facilitando a análise individual dos diferentes algoritmos.

### 3.1. Stream Tags

As *stream tags* são etiquetas associadas a posições específicas de um fluxo de amostras, permitindo transportar informação adicional entre os blocos.

No recetor descrito no artigo, são utilizadas para sinalizar informações como o início de uma trama, o alinhamento dos símbolos OFDM e os parâmetros de descodificação.

O bloco OFDM Sync Long assinala o início dos símbolos na cadeia de receção, enquanto o OFDM Decode Signal adiciona informação relativa ao comprimento e ao esquema de codificação da trama.

A localização detalhada destas operações no código da implementação será aprofundada durante o estudo dos respetivos blocos.

## 4. Preâmbulo IEEE 802.11a

O preâmbulo contém sequências de treino conhecidas pelo transmissor e pelo recetor, utilizadas para deteção e sincronização.

É constituído por duas partes principais:

- **Short Training Sequence (STS):** sequência de 16 amostras repetida dez vezes, com duração total de 8 µs.
- **Long Training Sequence (LTS):** sequência utilizada principalmente para sincronização temporal e estimação do canal, com duração total de 8 µs.

A repetição presente na STS permite identificar o início de uma transmissão através do cálculo da autocorrelação do sinal recebido.

## 5. Deteção de Tramas por Autocorrelação

O algoritmo apresentado na Secção 2.2 do artigo explora a periodicidade de 16 amostras da STS.

Durante a receção desta sequência, espera-se que:

$$
s[n]\approx s[n-16]
$$

A autocorrelação permite avaliar a semelhança entre o sinal recebido e uma cópia deslocada de 16 amostras.

### 5.1. Cálculo da autocorrelação

A autocorrelação é calculada através de:

$$
a[n] = \sum_{k=0}^{N_{\mathrm{win}}-1} s[n+k]\left(s[n+k+16]\right)^{*}
$$

Onde:

- \(s[n]\) representa as amostras complexas recebidas.
- \(N_{\mathrm{win}}\) representa o tamanho da janela de autocorrelação.
- A barra superior representa o conjugado complexo.

### 5.2. Normalização

Para reduzir a dependência da autocorrelação relativamente à amplitude do sinal, calcula-se também a potência:

$$
p[n]=\sum_{k=0}^{N_{\mathrm{win}}-1}|s[n+k]|^2
$$

O coeficiente de autocorrelação normalizado é então:

$$
c[n]=\frac{|a[n]|}{p[n]}
$$

Durante a receção da STS, espera-se que este coeficiente apresente uma região elevada e relativamente estável, denominada *plateau*.

## 6. Implementação no GNU Radio

Foi desenvolvido o diagrama `semana1_autocorrelacao.grc`, utilizando uma gravação de amostras I/Q disponibilizada pela unidade curricular.

A implementação contém dois ramos de processamento.

### 6.1. Ramo da autocorrelação

O primeiro ramo utiliza os seguintes blocos:

1. **Delay:** introduz um atraso de 16 amostras.
2. **Complex Conjugate:** calcula o conjugado complexo do sinal atrasado.
3. **Multiply:** multiplica o sinal original pela cópia atrasada e conjugada.
4. **Moving Average:** acumula os produtos numa janela de dimensão configurável.
5. **Complex to Mag:** calcula a magnitude da autocorrelação.

### 6.2. Ramo da potência

O segundo ramo utiliza:

1. **Complex to Mag²:** calcula a potência instantânea das amostras.
2. **Moving Average:** acumula a potência numa janela móvel.

As duas saídas são combinadas através do bloco Divide, obtendo-se o coeficiente de autocorrelação normalizado.

Por fim, o QT GUI Time Sink permite visualizar o resultado no domínio do tempo.

Na implementação experimental, a janela da potência foi configurada com dimensão \(N_{\mathrm{win}}+16\), seguindo o exemplo `wifi_phy_hier.grc`.

Esta escolha difere da expressão simplificada do artigo, que utiliza janelas com a mesma dimensão.

O diagrama desenvolvido encontra-se disponível em:

[semana1_autocorrelacao.grc](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/blob/main/grc/semana1_autocorrelacao.grc)

## 7. Procedimento Experimental

Foi utilizada a gravação `Sample1_20MHz_Channel36.bin`, disponibilizada na plataforma Moodle.

Os dados foram interpretados como amostras complexas de 32 bits por componente (`complex64`), formato compatível com os valores observados numa análise preliminar. Esta interpretação deverá ser confirmada com a documentação da gravação.

A experiência utilizou os seguintes parâmetros:

| Parâmetro | Valor |
|---|---|
| Frequência de amostragem | 20 MHz |
| Atraso de correlação | 16 amostras |
| Gravação | Sample1 — Canal 36 |
| Trigger Mode | Normal |
| Trigger Level | 0,4 |
| Trigger Delay | 12 µs |
| Pontos de visualização | 1024 |

Foram realizados testes com quatro tamanhos de janela:

$$
N_{\mathrm{win}}\in\{16,32,48,96\}
$$

Para cada configuração, foi capturado um gráfico da autocorrelação normalizada.

## 8. Resultados Experimentais

### 8.1. Janela de 16 amostras

![Autocorrelação N=16](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/autocorrelacao_N16_canal36.jpg)

Observou-se um plateau próximo de 0,50, com transições rápidas e uma região de autocorrelação elevada relativamente longa.

### 8.2. Janela de 32 amostras

![Autocorrelação N=32](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/autocorrelacao_N32_canal36.jpg)

O plateau apresentou um valor próximo de 0,67, com boa estabilidade e transições bem definidas.

Visualmente, esta configuração revelou um compromisso interessante entre estabilidade e rapidez de resposta.

### 8.3. Janela de 48 amostras

![Autocorrelação N=48](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/autocorrelacao_N48_canal36.jpg)

Para o valor de referência utilizado no artigo, observou-se um plateau próximo de 0,75.

A região de correlação elevada apresentou boa estabilidade, permitindo identificar claramente a presença de um padrão repetitivo.

### 8.4. Janela de 96 amostras

![Autocorrelação N=96](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/autocorrelacao_N96_canal36.jpg)

Com uma janela maior, observou-se um plateau próximo de 0,85.

A subida e a descida tornaram-se mais graduais, enquanto a região aproximadamente constante ficou mais curta.

## 9. Discussão dos Resultados

Os valores observados são coerentes com a normalização utilizada na implementação experimental.

Para uma sequência idealmente periódica, com potência média aproximadamente constante, espera-se:

$$
c[n]\approx\frac{N_{\mathrm{win}}}{N_{\mathrm{win}}+16}
$$

Os resultados podem ser resumidos na seguinte tabela:

| Janela | Valor teórico aproximado | Valor observado |
|---|---|---|
| 16 | 0,500 | 0,50 |
| 32 | 0,667 | 0,67 |
| 48 | 0,750 | 0,75 |
| 96 | 0,857 | 0,85 |

O aumento do tamanho da janela conduz a uma maior suavização, mas também provoca transições temporalmente mais prolongadas.

Por outro lado, as janelas mais curtas apresentam transições rápidas, podendo ser mais sensíveis a perturbações do sinal.

O valor de 32 amostras apresentou visualmente um comportamento interessante. Contudo, não é possível concluir que seja superior ao valor de referência de 48 amostras apenas com estes gráficos.

As capturas foram obtidas através de disparos independentes do QT GUI Time Sink, pelo que podem corresponder a diferentes tramas da gravação.

Uma comparação quantitativa exigiria processar exatamente as mesmas amostras com todas as configurações e avaliar métricas como a taxa de deteção e a ocorrência de falsos alarmes.

## 10. Conclusões

Nesta primeira experiência foi possível implementar e analisar o cálculo da autocorrelação normalizada utilizado na deteção de tramas IEEE 802.11a.

O processamento de uma gravação I/Q permitiu observar regiões de autocorrelação elevada, compatíveis com a periodicidade da sequência curta de treino do preâmbulo.

A variação do tamanho da janela demonstrou a influência deste parâmetro na amplitude, suavização e duração do plateau.

Os resultados permitiram reproduzir qualitativamente o comportamento apresentado na Figura 2 do artigo de referência.

O trabalho realizado constitui uma base para o estudo posterior do bloco OFDM Sync Short, responsável pela decisão de deteção de tramas.

## 11. Referências

1. Bloessl, B., Segata, M., Sommer, C., & Dressler, F. (2013). *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*.

2. [gr-ieee802-11 — Repositório oficial](https://github.com/bastibl/gr-ieee802-11)

3. Guião de acompanhamento do projeto SDR, disponibilizado pela unidade curricular de Comunicações Digitais.
