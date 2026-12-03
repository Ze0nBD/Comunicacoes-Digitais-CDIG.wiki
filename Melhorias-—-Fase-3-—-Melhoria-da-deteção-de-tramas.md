# Melhorias — Fase 3 — Melhoria da deteção de tramas

## 1. Objetivo

Após a avaliação experimental dos equalizadores na Fase 2, selecionou-se o STA como equalizador preferencial para as próximas melhorias do recetor. A Fase 3 incidiu sobre a deteção do preâmbulo IEEE 802.11, em particular sobre a estabilidade numérica da autocorrelação normalizada utilizada pelo Sync Short.

Nos ensaios sintéticos anteriores verificou-se um comportamento anómalo: o recetor original descodificava menos tramas na ausência de ruído artificial do que quando se adicionava uma pequena quantidade de ruído. Pretendeu-se corrigir este comportamento sem degradar a receção de sinais reais. Avaliou-se ainda uma alteração ao threshold de deteção.

## 2. Normalização original da autocorrelação

A deteção do Short Training Field (STF) explora a periodicidade de 16 amostras do preâmbulo. Na montagem existente, a autocorrelação complexa e a energia são calculadas através de somas móveis:

$$
P[n]=\sum_{k=0}^{47}r[n-k]r^*[n-k-16]
$$

$$
R[n]=\sum_{k=0}^{63}|r[n-k]|^2
$$

A métrica de deteção é dada por:

$$
M[n]=\frac{|P[n]|}{R[n]}
$$

A escala dos dois blocos Moving Average é unitária. Assim, $R[n]$ representa a energia acumulada na janela de 64 amostras, e não a potência média por amostra.

Quando o sinal contém intervalos de silêncio, a energia pode ser nula ou muito reduzida. A divisão pode produzir valores indefinidos ou amplificar resíduos numéricos das somas móveis. Estes valores podem interferir com a identificação do plateau no Sync Short, que utiliza o threshold de 0,50 e o Min Plateau de 32.

A hipótese de instabilidade numérica foi investigada através de uma alteração ao denominador, mantendo os restantes parâmetros da cadeia de receção. Os resultados sustentam esta hipótese, embora não tenha sido realizada uma medição direta de todos os valores indefinidos ou das falsas deteções do Sync Short.

## 3. Regularização do denominador

A solução proposta consiste em impor um limite inferior positivo à energia:

$$
M_{\varepsilon}[n]=\frac{|P[n]|}{\max(R[n],\varepsilon)}
$$

Para valores de energia superiores ao limite, a expressão original é preservada. Para energias inferiores, o denominador é substituído por $\varepsilon$, evitando a divisão por zero quando os valores de entrada são finitos.

### 3.1. Primeira implementação — Rail

Criou-se `melhorias_deteccao_offline.grc` a partir de `melhorias_equalizadores_offline.grc`, preservando a montagem de referência da Fase 2.

Inicialmente foi introduzido um bloco Rail entre o Moving Average de tipo Float (Length 64) e a entrada do denominador do Divide. Utilizou-se um limite inferior de 0,01 e um limite superior de `1e30`.

O primeiro ensaio sintético produziu apenas 8 campos SIGNAL aceites e nenhuma trama com CRC válido. A análise do código-fonte do Rail no GNU Radio 3.10.12 revelou a seguinte implementação interna:

```cpp
d_mid = (d_lo + d_hi) / 2;
d_clip = d_hi - d_mid;
out[i] = d_mid + gr::branchless_clip(in[i] - d_mid, d_clip);
```

Com um limite superior muito elevado, a subtração e a posterior adição do ponto médio em precisão simples podem eliminar a informação dos valores de energia relativamente pequenos por cancelamento numérico. Esta é uma explicação consistente com a degradação observada.

Ao reduzir o limite superior para 1024, mantendo o inferior em 0,01, recuperaram-se as 626 tramas do sinal sintético. No entanto, o ensaio com a gravação real apresentou uma redução de 482 para 468 tramas válidas. Efetuou-se também um ensaio adicional com o limite inferior de 0,0001, obtendo 483 tramas válidas na gravação real.

Apesar destes resultados, decidiu-se substituir o Rail por uma implementação direta do máximo, sem limite superior artificial nem operações de translação pelo ponto médio.

### 3.2. Implementação final — Max + Constant Source

A solução final utiliza os seguintes blocos:

| Bloco | Parâmetro | Valor |
|---|---|---|
| Constant Source | Output Type | Float |
| Constant Source | Constant | `0.0001` |
| Max | IO Type | Float |
| Max | Num Inputs | 2 |
| Max | Input Vector Length | 1 |
| Max | Output Vector Length | 1 |

```mermaid
flowchart LR
    A[Amostras IQ] --> B[Autocorrelacao complexa - janela 48]
    A --> C[Complex to Mag Squared]
    B --> D[Complex to Mag]
    C --> E[Moving Average - janela 64]
    E --> F[Max]
    G[Constant Source - 0.0001] --> F
    D -->|Numerador| H[Divide]
    F -->|Denominador| H
    H -->|Metrica normalizada| I[WiFi Sync Short]
    A -->|Amostras IQ| I
    B -->|Autocorrelacao complexa| I
```

A saída do Max é ligada à entrada 1 do Divide, mantendo a magnitude da autocorrelação na entrada 0. A autocorrelação complexa continua também ligada diretamente à entrada `abs` do Sync Short, utilizada na estimação do desvio de frequência.

A expressão implementada é:

$$
\boxed{M_{\varepsilon}[n]=\frac{|P[n]|}{\max(R[n],10^{-4})}}
$$

O bloco Max compara diretamente os valores de entrada, sem introduzir o cancelamento associado à implementação do Rail. O limite de $10^{-4}$ é um valor experimental escolhido para os sinais testados; não constitui um limiar universal de potência nem uma grandeza calibrada em dBm.

## 4. Validação offline

Os ensaios utilizaram exclusivamente o STA, preservando a configuração de sincronização e descodificação da Fase 2. Não foi adicionado ruído artificial, desvio de frequência ou multipercurso (Noise Voltage 0, Epsilon 1 e taps `[1]`).

A métrica de validação CRC é definida por:

$$
\eta_{\mathrm{CRC}}=\frac{N_{\mathrm{CRC}}}{N_{\mathrm{SIGNAL}}}\times100\%
$$

Esta razão não corresponde diretamente à PER. Um campo SIGNAL aceite que não resulte num CRC válido pode representar uma deteção indevida, uma trama real corrompida ou uma trama cuja descodificação não foi concluída.

### 4.1. Sinal sintético 16-QAM

Utilizaram-se as 2 053 906 amostras de `melhorias_wifi_16qam.bin`, correspondentes a 626 segmentos de trama de 1281 amostras, com padding de 1000 amostras antes e depois de cada trama. A modulação é 16-QAM 1/2 (24 Mbps) e o payload é de 100 bytes.

| Implementação | Threshold | SIGNAL | CRC válido | Validação CRC |
|---|---:|---:|---:|---:|
| Original | 0,50 | 613 | 555 | 90,54% |
| Rail (0,01; 1e30) | 0,50 | 8 | 0 | 0,00% |
| Rail (0,01; 1024) | 0,50 | 626 | 626 | 100,00% |
| **Max (0,0001)** | **0,50** | **626** | **626** | **100,00%** |

A implementação final recuperou 71 tramas com CRC válido relativamente ao ensaio de referência, um aumento relativo de 12,79%. A razão entre a contagem de tramas válidas e a contagem nominal de tramas transmitidas passou de 88,66% para 100%.

A coincidência entre as 626 tramas geradas, os 626 campos SIGNAL aceites e os 626 CRC válidos constitui uma evidência forte de recuperação integral do sinal. Contudo, não se verificou individualmente a correspondência entre as tramas transmitidas e recebidas através dos números de sequência MAC; por isso, não se afirma formalmente uma PER nula nem se excluem duplicações apenas com base nas contagens.

### 4.2. Gravação real do Pluto SDR

Utilizaram-se as mesmas 20 milhões de amostras de `semana8_pluto_canal100.bin` (canal 100, 5500 MHz) avaliadas na Fase 2.

| Implementação | SIGNAL | CRC válido | Validação CRC |
|---|---:|---:|---:|
| Original | 958 | 482 | 50,31% |
| Rail (0,01; 1024) | 536 | 468 | 87,31% |
| Rail (0,0001; 1024) | 966 | 483 | 50,00% |
| **Max (0,0001)** | **958** | **482** | **50,31%** |

Com o limite de 0,01, o Rail reduziu substancialmente os candidatos sem CRC válido, mas perdeu 14 tramas válidas relativamente à referência. Uma explicação possível é a supressão de sinais de menor amplitude. O arredondamento interno do Rail também pode influenciar os resultados.

A implementação final com Max preservou exatamente as contagens globais obtidas com o recetor original na gravação real. Assim, foi possível corrigir o comportamento observado no sinal sintético sem uma degradação mensurável nesta gravação. Não se verificou a identidade individual das 482 tramas em ambos os ensaios.

## 5. Avaliação do threshold de deteção

Com a nova normalização e o STA, comparou-se o threshold original de 0,50 com um threshold de 0,55, mantendo o Min Plateau de 32 e a mesma gravação real.

| Threshold | SIGNAL | CRC válido | Validação CRC | SIGNAL sem CRC válido |
|---|---:|---:|---:|---:|
| **0,50** | **958** | **482** | **50,31%** | **476** |
| 0,55 | 992 | 484 | 48,79% | 508 |

O aumento do threshold resultou em apenas duas tramas válidas adicionais (+0,41%), acompanhado por mais 32 candidatos sem CRC válido. A contagem de campos SIGNAL aceites não é necessariamente uma função decrescente do threshold, uma vez que a alteração do instante de deteção pode influenciar a máquina de estados do Sync Short e as etapas subsequentes.

Considerou-se insuficiente a vantagem observada para justificar a alteração. Manteve-se o threshold de 0,50 e não se implementou um threshold adaptativo nesta fase, evitando complexidade adicional sem benefício demonstrado.

## 6. Integração no recetor em tempo real

A implementação Max + Constant Source foi integrada em `melhorias_pluto_monitor.grc`, montagem utilizada pelo SDR Wi-Fi Receiver Monitor v4.1. Não foi necessário modificar os scripts da interface gráfica. O STA foi selecionado nos ensaios, mantendo-se os restantes equalizadores disponíveis na aplicação.

Realizaram-se duas capturas no ambiente real da biblioteca, com o Pluto SDR, ganho RX de 40 dB e frequência de amostragem de 20 MS/s.

| Parâmetro | Banda 2,4 GHz | Banda 5 GHz |
|---|---:|---:|
| Canal | 1 | 44 |
| Frequência | 2412 MHz | 5220 MHz |
| Equalizador | STA | STA |
| Duração PCAP | 53,75 s | 74,66 s |
| Tramas válidas | 822 | 24 618 |
| Média de tramas/s | 15,29 | 329,73 |
| SNR médio estimado | 9,66 dB | 17,86 dB |
| BSSIDs identificados | 0 | 6 |
| Notificações de overflow | 49 | 66 |

Na banda dos 2,4 GHz, foram recebidas sobretudo tramas de controlo (787), bem como 30 tramas de dados e 5 de gestão. A ausência de pontos de acesso na tabela é compatível com a ausência de Beacons e Probe Responses descodificados. Uma possível explicação, já discutida na Fase 1, é a utilização de DSSS/CCK para estas tramas em algumas redes de 2,4 GHz, não suportada pela cadeia Legacy OFDM. A modulação efetiva dos Beacons neste canal não foi confirmada.

### 6.1. Captura no canal 44

O comando `netsh wlan show networks mode=bssid` identificou previamente uma rede eduroam no canal 44, com intensidade indicada de 86% e Basic Rate de 24 Mbps. A captura confirmou a identificação do mesmo BSSID e de outros cinco BSSIDs, incluindo redes com SSID oculto.

| Categoria | Tramas | Percentagem |
|---|---:|---:|
| Management | 835 | 3,4% |
| Control | 23 271 | 94,5% |
| Data | 512 | 2,1% |
| Total | 24 618 | 100% |

Foram recebidos 572 Beacons e 148 Probe Responses, confirmando o funcionamento da identificação de pontos de acesso após a alteração da normalização.

| Débito PHY | Modulação e código | Tramas válidas |
|---:|---|---:|
| 6 Mbps | BPSK 1/2 | 4 359 |
| 12 Mbps | QPSK 1/2 | 824 |
| 18 Mbps | QPSK 3/4 | 147 |
| 24 Mbps | 16-QAM 1/2 | 19 261 |
| 54 Mbps | 64-QAM 3/4 | 27 |
| Total | | 24 618 |

A maioria das tramas válidas foi descodificada a 24 Mbps (78,2%). A receção de 27 tramas a 54 Mbps confirma também a capacidade de descodificação de Legacy OFDM com 64-QAM 3/4 neste ensaio.

Estas capturas validam funcionalmente a integração em tempo real, mas não permitem atribuir o elevado número de tramas à nova normalização: o tráfego e as condições de receção não foram controlados. Os seis BSSIDs identificados não correspondem necessariamente a seis equipamentos físicos distintos. O SNR apresentado é uma estimativa do recetor, e as notificações de overflow não representam uma contagem exata de amostras ou tramas perdidas.

## 7. Configuração final e reprodução

| Parâmetro | Valor |
|---|---|
| Sample Rate | 20 MS/s |
| Atraso de autocorrelação | 16 amostras |
| Moving Average — autocorrelação | Length 48; Scale 1 |
| Moving Average — energia | Length 64; Scale 1 |
| Limite inferior da energia | `0.0001` |
| Normalização | Max + Constant Source + Divide |
| Sync Short Threshold | 0,50 |
| Min Plateau | 32 |
| Sync Long / FFT | 320 / 64 |
| Equalizador preferencial | STA |

| Ficheiro | Alteração |
|---|---|
| `grc/melhorias_deteccao_offline.grc` | Nova montagem de validação offline |
| `grc/melhorias_pluto_monitor.grc` | Integração da normalização no recetor em tempo real |

A montagem `grc/melhorias_equalizadores_offline.grc` da Fase 2 permanece como referência sem a nova normalização. Após gerar os ficheiros Python com F5, executar no Radioconda Prompt a partir de `trabalho/scripts/`:

```cmd
python benchmark_equalizers.py --equalizers STA --iq-path "../../dados/melhorias_wifi_16qam.bin" --n-samples 2053906
python benchmark_equalizers.py --equalizers STA --flowgraph "../grc/melhorias_deteccao_offline.py" --iq-path "../../dados/melhorias_wifi_16qam.bin" --n-samples 2053906
python benchmark_equalizers.py --equalizers STA
python benchmark_equalizers.py --equalizers STA --flowgraph "../grc/melhorias_deteccao_offline.py"
```

Para a validação em tempo real, gerar `melhorias_pluto_monitor.py` a partir da montagem atualizada e executar:

```cmd
python receiver_monitor.py
```

Os ficheiros gerados pelo GNU Radio e os dados experimentais (I/Q, PCAP, CSV, logs e histórico de sessões) permanecem locais. A Wiki regista os resultados essenciais sem publicar identificadores de dispositivos nem capturas de ecrã das redes observadas.

## 8. Conclusão e próxima fase

A Fase 3 introduziu uma alteração concreta à cadeia de processamento do recetor: a regularização da energia utilizada na autocorrelação normalizada. A implementação final evita a divisão por zero sem impor um limite superior artificial e recuperou as 626 tramas válidas no ensaio sintético, mantendo as 482 tramas válidas da referência na gravação real.

A integração foi validada em tempo real nas bandas de 2,4 e 5 GHz, incluindo a identificação de pontos de acesso. O threshold original de 0,50 foi mantido e não se avançou para um detetor adaptativo. O limite inferior fixo depende da escala do sinal, pelo que a robustez em amplitudes e condições diferentes permanece uma limitação a considerar.

Considera-se concluída a melhoria da deteção de tramas. A Fase 4 será dedicada à avaliação de soft decisions na descodificação de Viterbi, procurando aproveitar a informação de confiança dos símbolos equalizados em vez de utilizar exclusivamente decisões rígidas. A alteração deverá ser comparada com a implementação original em condições controladas, sem repetir a avaliação extensiva dos equalizadores.

## Referências

- [GNU Radio 3.10.12 — implementação do Rail](https://github.com/gnuradio/gnuradio/blob/v3.10.12.0/gr-analog/lib/rail_ff_impl.cc)
- [GNU Radio 3.10.12 — branchless_clip](https://github.com/gnuradio/gnuradio/blob/v3.10.12.0/gnuradio-runtime/include/gnuradio/math.h)
- [GNU Radio 3.10.12 — implementação do Max](https://github.com/gnuradio/gnuradio/blob/v3.10.12.0/gr-blocks/lib/max_blk_impl.cc)
- [gr-ieee802-11 — Sync Short](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/sync_short.cc)
- [gr-ieee802-11 — Decode MAC](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/decode_mac.cc)
