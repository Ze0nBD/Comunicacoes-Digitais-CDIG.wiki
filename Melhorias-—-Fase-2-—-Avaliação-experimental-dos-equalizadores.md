# Melhorias — Fase 2 — Avaliação experimental dos equalizadores

## 1. Objetivo

Após o desenvolvimento do SDR Wi-Fi Receiver Monitor, avaliou-se o desempenho dos quatro equalizadores disponíveis no `gr-ieee802-11`: LS, LMS, COMB e STA. O objetivo não foi desenvolver um novo equalizador, mas estabelecer uma referência experimental e selecionar um algoritmo adequado às próximas melhorias do recetor.

Os testes em tempo real da Fase 1 não garantiam condições de receção idênticas. Nesta fase utilizaram-se gravações I/Q fixas, processadas offline, evitando a influência de variações do tráfego Wi-Fi e de novos overflows do Pluto SDR. Os algoritmos originais de sincronização, equalização e descodificação foram mantidos.

## 2. Montagens e automatização

| Ficheiro | Função |
|---|---|
| `grc/melhorias_equalizadores_offline.grc` | Recetor offline parametrizável, baseado na montagem da Semana 8 |
| `grc/melhorias_wifi_gerador.grc` | Geração de sinais Wi-Fi sintéticos a partir de `wifi_loopback.grc` |
| `scripts/benchmark_equalizers.py` | Comparação automática dos quatro equalizadores sobre a mesma gravação |
| `scripts/benchmark_channel.py` | Varredura de ruído e multipercurso, com agregação de resultados por configuração |

```mermaid
flowchart LR
    A[Gravacao IQ] --> B[Channel Model]
    B --> C[Sync Short e Sync Long]
    C --> D[FFT de 64 pontos]
    D --> E[Frame Equalizer]
    E --> F[Decode MAC e CRC]
    E --> G[Logs SIGNAL]
    F --> H[Logs CRC valido]
    G --> I[Benchmark Python]
    H --> I
    I --> J[CSV e graficos SVG]
```

A montagem offline utiliza File Source em formato Complex (complex64), Head, Channel Model e a cadeia de receção original. As interfaces gráficas foram desativadas para permitir a execução automática até ao fim do ficheiro ou do limite de amostras.

| Parâmetro | Configuração |
|---|---|
| Frequência de amostragem | 20 MS/s |
| Frequência central de referência | 5,5 GHz |
| Throttle | 2 MS/s (velocidade de processamento offline) |
| Atraso de autocorrelação | 16 amostras |
| Janelas de média móvel | 48 (autocorrelação), 64 (potência) |
| Threshold / Min Plateau | 0,50 / 32 |
| Sync Length / FFT | 320 / 64 |
| Equalizador | `getattr(ieee802_11, eq_name)` |

Os parâmetros externos são `--eq-name`, `--freq`, `--iq-path`, `--n-samples`, `--noise-voltage`, `--noise-seed` e `--taps-text`. Os scripts executam o top block gerado pelo GNU Radio e guardam logs, CSV, gráficos SVG e um manifesto JSON com a configuração experimental e a identificação SHA-256 do ficheiro I/Q.

## 3. Métricas

As mensagens `encoding: ... - length: ... - symbols: ...` do Frame Equalizer permitem contar os campos SIGNAL aceites; as mensagens equivalentes do Decode MAC são emitidas após a validação do CRC.

A métrica utilizada foi o número de tramas com CRC válido, complementada pela taxa de validação:

$$
\eta_{\mathrm{CRC}} = \frac{N_{\mathrm{CRC}}}{N_{\mathrm{SIGNAL}}}\times100\%
$$

Esta razão não é a Packet Error Rate (PER): não inclui necessariamente todas as tramas transmitidas, uma vez que algumas podem não ser detetadas. Quando não há campos SIGNAL aceites, a razão fica indefinida. A contagem de tramas válidas permanece zero.

## 4. Gravação real — canal 100

Utilizaram-se 20 milhões de amostras de `semana8_pluto_canal100.bin`, adquiridas com o Pluto na Semana 8. Não foi adicionado ruído nem multipercurso artificial.

| Equalizador | SIGNAL | CRC válido | Validação CRC | Tramas válidas a 24 Mbps |
|---|---:|---:|---:|---:|
| LS | 958 | 470 | 49,06% | 450 |
| LMS | 958 | 472 | 49,27% | 452 |
| COMB | 930 | 17 | 1,83% | 2 |
| STA | 958 | **482** | **50,31%** | **462** |

O LS reproduziu as contagens da Semana 8. Segundo a validação realizada, três execuções por algoritmo produziram as mesmas contagens. O STA obteve mais 12 tramas válidas do que o LS (+2,55% em termos relativos), todas a 24 Mbps (16-QAM 1/2). O COMB apresentou uma degradação acentuada, sobretudo nesta modulação.

## 5. Ensaios sintéticos

Foram utilizados dois sinais:

- **BPSK 1/2 (6 Mbps):** 200 000 amostras do ficheiro `semana2_wifi_gerado.bin`.
- **16-QAM 1/2 (24 Mbps):** novo ficheiro `melhorias_wifi_16qam.bin`, com payload de 100 bytes, gravado após o Packet Pad2 e antes do Multiply Const e do Channel Model. A análise do ficheiro identificou 626 segmentos de sinal de 1281 amostras, com padding configurado para 1000 amostras antes e depois. O comprimento total de 2 053 906 amostras coincide com `626 × (1000 + 1281 + 1000)`, sendo consistente com 626 tramas completas.

Foram simulados dois canais, sem desvio de frequência nem erro de relógio artificial:

$$
h_A[n]=\delta[n],\qquad h_B[n]=\delta[n]+0,5\delta[n-3]
$$

O segundo percurso apresenta um atraso de 150 ns a 20 MS/s. Para cada canal variou-se o Noise Voltage entre 0 e 1, nos pontos `0, 0.01, 0.05, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 1`. Utilizaram-se os seeds 42, 43 e 44 (apenas uma execução por canal e equalizador quando o ruído é zero). Cada varredura completa contém 272 ensaios, todos concluídos sem falhas de execução.

### 5.1. BPSK

Número médio de tramas com CRC válido, para alguns pontos representativos:

| Canal | Noise Voltage | LS | LMS | COMB | STA |
|---|---:|---:|---:|---:|---:|
| Plano | 0,01 | 98 | 98 | 98 | 98 |
| Plano | 0,50 | 98 | 98 | 98 | 98 |
| Plano | 0,80 | 8,67 | 7,00 | **13,67** | 11,33 |
| Multipercurso | 0,01 | 98 | 98 | 98 | 98 |
| Multipercurso | 0,70 | 80,00 | 63,33 | 87,00 | **88,00** |
| Multipercurso | 0,80 | 27,00 | 14,33 | 43,33 | **45,67** |

Ao contrário da gravação real, o COMB apresentou um desempenho competitivo em BPSK. O STA também se revelou robusto nos cenários de ruído elevado com multipercurso.

### 5.2. 16-QAM

Depois de um teste rápido de 24 ensaios, realizou-se a varredura completa. Número médio de tramas com CRC válido:

| Canal | Noise Voltage | LS | LMS | COMB | STA |
|---|---:|---:|---:|---:|---:|
| Plano | 0,01 | 626 | 626 | 626 | 626 |
| Plano | 0,20 | 610,00 | 497,67 | **623,33** | 622,33 |
| Plano | 0,30 | 58,67 | 0,33 | **322,33** | 216,33 |
| Multipercurso | 0,01 | 626 | 626 | 0 | 626 |
| Multipercurso | 0,20 | 609,67 | 500,33 | 0 | **616,67** |
| Multipercurso | 0,30 | 71,33 | 0,67 | 0 | **208,67** |

O COMB não obteve qualquer trama com CRC válido no canal com multipercurso, em toda a varredura 16-QAM. Para Noise Voltage de 0,01, aceitou os 626 campos SIGNAL (BPSK 1/2), mas não conseguiu validar nenhuma trama DATA (16-QAM 1/2). Os restantes algoritmos validaram 626 tramas cada.

## 6. Interpretação e limitações

O COMB estima a resposta complexa do canal por interpolação entre quatro subportadoras piloto. O LS utiliza os Long Training Symbols para estimar a resposta nas subportadoras ativas. Para o canal de dois percursos utilizado neste trabalho:

$$
H[k]=1+0,5e^{-j2\pi 3k/64}
$$

A resposta varia em amplitude e fase entre os pilotos. A interpolação pode, por isso, introduzir erros de equalização relevantes para a 16-QAM, mais sensível a erros de amplitude e fase do que a BPSK. Os resultados são consistentes com esta explicação, embora não constituam uma medição direta do erro de estimação do canal.

Limitações dos ensaios:

- Noise Voltage não é SNR em dB; os sinais BPSK e 16-QAM foram gerados com configurações distintas de payload e escala. Não se pode comparar diretamente a robustez das modulações pelo Noise Voltage.
- Os taps não foram normalizados: a soma dos seus módulos quadrados é 1,25 no canal B. Para uma entrada não correlacionada, isso corresponde a cerca de 0,97 dB de aumento de potência; o aumento efetivo depende do sinal. Não se conclui que o multipercurso melhore o desempenho.
- Apesar de se conhecer a contagem nominal de 626 tramas sintéticas 16-QAM, não foi validada a correspondência individual entre tramas transmitidas e recebidas. Não se apresentam curvas formais de PER ou BER.
- Os tempos de execução incluem o Throttle e não permitem uma comparação rigorosa da complexidade computacional dos equalizadores. O SNR não foi recolhido nestes benchmarks; o COMB, adicionalmente, devolve um valor fixo de 42 no código original, como documentado na Fase 1.
- Com Noise Voltage igual a zero, obtiveram-se menos tramas válidas do que com 0,01, e as contagens variaram entre alguns ensaios sem ruído. Por exemplo, no canal plano 16-QAM, o LS obteve 568 tramas no teste rápido e 556 na varredura completa, enquanto a 0,01 obteve 626. Uma hipótese a investigar é a instabilidade numérica da normalização da autocorrelação nos intervalos sem sinal.

## 7. Reprodução das experiências

Abrir `melhorias_equalizadores_offline.grc`, ajustar os caminhos locais se necessário e gerar o código Python com F5. No Radioconda Prompt, a partir de `trabalho/scripts/`:

```cmd
python benchmark_equalizers.py
python benchmark_equalizers.py --repeat 3
python benchmark_equalizers.py --iq-path "../../dados/semana2_wifi_gerado.bin" --n-samples 200000
python benchmark_channel.py
python benchmark_channel.py --quick --iq-path "../../dados/melhorias_wifi_16qam.bin" --n-samples 2053906
python benchmark_channel.py --iq-path "../../dados/melhorias_wifi_16qam.bin" --n-samples 2053906
```

As gravações, logs, manifestos, CSV e gráficos permanecem localmente em `dados/`, fora do repositório. As tabelas desta página resumem os resultados dos CSV recolhidos.

## 8. Conclusão e próxima fase

O STA apresentou o melhor resultado na gravação real e um desempenho consistentemente favorável nos ensaios sintéticos, em particular com multipercurso. O COMB revelou vantagens no canal plano, mas uma limitação significativa no cenário seletivo em frequência com 16-QAM. Não existe um equalizador universalmente superior.

Para as próximas fases, mantém-se o **LS como referência da implementação original** e seleciona-se o **STA como equalizador preferencial**. O LMS e o COMB continuam disponíveis na aplicação gráfica. Considera-se concluída a avaliação experimental dos equalizadores, sem necessidade de novas modulações ou varreduras.

A Fase 3 será dedicada à melhoria da deteção de tramas, começando pela investigação do comportamento anómalo sem ruído e da normalização da autocorrelação. As alterações deverão ser avaliadas com ensaios direcionados e condições de entrada idênticas, isolando o efeito de cada melhoria.

## Referências

- [gr-ieee802-11 — implementações dos equalizadores](https://github.com/bastibl/gr-ieee802-11/tree/maint-3.10/lib/equalizer)
- [Frame Equalizer](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc)
- [Decode MAC](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/decode_mac.cc)
