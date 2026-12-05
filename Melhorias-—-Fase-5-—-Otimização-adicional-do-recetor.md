# Melhorias — Fase 5 — Otimização adicional do recetor

## Objetivos

Nesta fase foram avaliadas três técnicas de pré-processamento do sinal recebido: filtragem passa-baixo, remoção da componente DC e controlo automático de ganho (AGC). O objetivo foi melhorar a robustez do recetor IEEE 802.11 sem modificar a biblioteca `gr-ieee802-11`, mantendo apenas as alterações com benefícios demonstrados experimentalmente.

## 1. Metodologia experimental

Foi criado o flowgraph `melhorias_preprocessamento_offline.grc` a partir do recetor da Fase 4, preservando o `melhorias_deteccao_offline.grc` como referência. Os testes recorreram aos scripts `benchmark_per.py` e `benchmark_equalizers.py`, desenvolvidos nas fases anteriores.

Nos ensaios de PER foi reutilizada a gravação sintética `semana2_wifi_gerado.bin`, considerando as primeiras 198 500 amostras e as 98 tramas completas identificadas na Fase 4.

| Parâmetro | Configuração |
|---|---|
| Frequência de amostragem | 20 MHz |
| Equalizador | STA |
| Threshold de deteção | 0,50 |
| Minimum Plateau | 32 |
| SNR à entrada do pré-processamento | 2, 4 e 6 dB, além da referência sem ruído adicional |
| Sementes de ruído | 42, 43 e 44 |
| Modelos de canal | Plano, eco moderado e eco forte (normalizados em energia) |

Cada condição com ruído foi avaliada com três sementes, correspondendo a 294 tramas transmitidas no total. A referência sem ruído adicional foi avaliada uma vez, com 98 tramas. Os valores de PER apresentados correspondem à média das três realizações de ruído, quando aplicável.

## 2. Filtragem passa-baixo (Low Pass Filter)

Foi introduzido um filtro FIR passa-baixo entre o `Channel Model` e o `Throttle`, antes da sincronização. A filtragem é aplicada a todos os ramos do recetor.

O objetivo foi reduzir o ruído fora da banda ocupada pelas subportadoras OFDM, preservando a informação útil do sinal. Para um sinal IEEE 802.11a com frequência de amostragem de 20 MHz, as subportadoras ativas encontram-se entre aproximadamente −8,125 MHz e +8,125 MHz.

### 2.1. Configuração

| Parâmetro | Valor |
|---|---|
| FIR Type | Complex → Complex (Decimating) |
| Decimation | 1 |
| Gain | 1 |
| Sample Rate | 20 MHz |
| Cutoff Frequency | 8,5 MHz |
| Transition Width | 1 MHz |
| Window | Hamming |

### 2.2. Resultados de PER

| Canal | SNR | PER sem filtro | PER com filtro |
|---|---|---:|---:|
| Plano | Sem ruído adicional | 0,00% | 0,00% |
| Plano | 2 dB | 88,10% | 62,93% |
| Plano | 4 dB | 7,14% | 1,02% |
| Plano | 6 dB | 0,00% | 0,00% |
| Eco moderado | Sem ruído adicional | 0,00% | 0,00% |
| Eco moderado | 2 dB | 89,46% | 68,71% |
| Eco moderado | 4 dB | 12,24% | 4,08% |
| Eco moderado | 6 dB | 0,00% | 0,00% |
| Eco forte | Sem ruído adicional | 0,00% | 0,00% |
| Eco forte | 2 dB | 98,64% | 98,64% |
| Eco forte | 4 dB | 42,86% | 36,39% |
| Eco forte | 6 dB | 4,42% | 4,42% |

No canal plano, a 2 dB, o número de tramas corretamente recuperadas aumentou de 35 para 109, num total de 294 tramas transmitidas. A 4 dB, a PER diminuiu de 7,14% para 1,02%, correspondendo a uma redução relativa de aproximadamente 85,7%.

No canal com eco moderado também se verificaram melhorias a 2 e 4 dB. No canal com eco forte, a melhoria foi mais limitada, sendo observada a 4 dB.

Das 12 condições avaliadas, cinco apresentaram uma redução da PER média e sete permaneceram inalteradas. Não foi observada degradação da PER média nestas condições.

### 2.3. Validação com gravações adicionais

Para verificar se o filtro prejudicava a descodificação de outros sinais, foram realizados ensaios com a gravação real `semana8_pluto_canal100.bin` (20 milhões de amostras) e a gravação sintética `melhorias_wifi_16qam.bin` (1 milhão de amostras).

| Gravação | Configuração | SIGNAL aceite | CRC válido | CRC/SIGNAL | Tempo |
|---|---|---:|---:|---:|---:|
| Pluto | Sem filtro | 958 | 482 | 50,31% | 10,73 s |
| Pluto | Com filtro | 956 | 482 | 50,42% | 10,74 s |
| 16-QAM | Sem filtro | 305 | 304 | 99,67% | 1,23 s |
| 16-QAM | Com filtro | 305 | 304 | 99,67% | 1,23 s |

O número de tramas com CRC válido manteve-se igual em ambas as gravações. A ligeira subida da taxa CRC/SIGNAL na gravação real deve-se à diminuição da contagem de campos SIGNAL aceites, e não a um aumento do número de tramas válidas. Esta taxa não corresponde à PER.

Os tempos de execução foram praticamente iguais nos ensaios realizados, não se observando um aumento relevante do tempo total de processamento.

**Decisão:** manter o Low Pass Filter na configuração testada.

## 3. Remoção da componente DC (DC Blocker)

Foi avaliado um bloco `DC Blocker`, colocado após o Low Pass Filter, com o objetivo de remover componentes contínuas indesejadas do sinal recebido.

| Parâmetro | Valor |
|---|---|
| Type | Complex |
| Length | 64 |
| Long Form | True |

O teste em canal plano revelou uma degradação do desempenho. Em particular, sem ruído adicional, foram aceites os 98 campos SIGNAL, mas apenas 30 tramas passaram na verificação CRC, correspondendo a uma PER de 69,39%.

Este resultado sugere que a configuração testada pode afetar a descodificação dos dados, embora a causa exata não tenha sido investigada. Não foram realizados ensaios com offset DC artificial nem outras configurações do bloco.

**Decisão:** retirar o DC Blocker do recetor final.

## 4. Controlo automático de ganho (AGC2)

Foi avaliado o bloco `AGC2`, colocado após o Low Pass Filter, para compensar variações de amplitude do sinal recebido.

| Parâmetro | Valor |
|---|---|
| Type | Complex |
| Attack Rate | 0,01 |
| Decay Rate | 0,001 |
| Reference | 1,0 |
| Gain | 1,0 |
| Max Gain | 10,0 |

O AGC2 não apresentou melhorias na PER média para os níveis de SNR testados. Na ausência de ruído adicional, o número de tramas corretamente recebidas diminuiu de 98 para 97.

Não foram realizados ensaios específicos com variações controladas de amplitude, pelo que estes resultados não excluem a utilidade do AGC noutras condições de receção.

**Decisão:** retirar o AGC2 do recetor final.

## 5. Comparação global das técnicas

A tabela seguinte resume os resultados em canal plano para as diferentes configurações. O DC Blocker e o AGC2 foram avaliados separadamente, ambos em conjunto com o Low Pass Filter.

| SNR | Sem pré-processamento | Apenas filtro | Filtro + DC Blocker | Filtro + AGC2 |
|---|---:|---:|---:|---:|
| Sem ruído adicional | 0,00% | 0,00% | 69,39% | 1,02% |
| 2 dB | 88,10% | 62,93% | 63,61% | 62,93% |
| 4 dB | 7,14% | 1,02% | 2,04% | 1,02% |
| 6 dB | 0,00% | 0,00% | 1,02% | 0,00% |

O Low Pass Filter foi a única técnica que apresentou vantagens consistentes nos ensaios realizados, sem degradação das métricas agregadas avaliadas nas gravações adicionais.

## 6. Integração no recetor em tempo real

O Low Pass Filter foi mantido no flowgraph `melhorias_preprocessamento_offline.grc` e integrado no `melhorias_pluto_monitor.grc`, imediatamente após o bloco `PlutoSDR Source` e antes dos ramos de sincronização.

Foi realizado um teste funcional com o ADALM-PLUTO, utilizando o script `receiver_monitor.py` e uma rede Wi-Fi no canal 36 (5,180 GHz). O monitor continuou a funcionar corretamente após a introdução do filtro.

Este teste constitui uma validação funcional em tempo real, e não uma medição comparativa da PER, uma vez que não se conhece o número total de tramas transmitidas pela rede observada.

## 7. Configuração final

| Parâmetro | Configuração |
|---|---|
| Equalizador selecionado | STA |
| Threshold | 0,50 |
| Minimum Plateau | 32 |
| Moving Average – numerador | 48 |
| Moving Average – denominador | 64 |
| Proteção do denominador | Ativa |
| Low Pass Filter | Ativo – corte a 8,5 MHz |
| DC Blocker adicional | Não utilizado |
| AGC2 adicional | Não utilizado |

## 8. Conclusões

A avaliação experimental permitiu identificar a filtragem passa-baixo como uma melhoria do recetor nas condições de ruído e multipercurso estudadas. A introdução do filtro reduziu a PER em cinco das condições sintéticas avaliadas, mantendo o número de tramas válidas nas gravações adicionais e o funcionamento do monitor em tempo real.

O DC Blocker e o AGC2, nas configurações experimentadas, não justificaram a sua inclusão no recetor final. A seleção das melhorias foi, assim, fundamentada em resultados quantitativos, evitando acrescentar complexidade desnecessária ao sistema.

Após a conclusão desta fase, foi ainda explorada a possibilidade de transmitir e receber mensagens utilizando um único ADALM-PLUTO em full-duplex. Embora tenha sido validada a geração das tramas MAC, não foi possível confirmar a recuperação das mensagens através da receção RF, tendo sido observadas limitações na transferência de amostras.

Considerou-se concluído o desenvolvimento do recetor com as melhorias introduzidas nas cinco fases. A comunicação bidirecional e a transferência de ficheiros ficam como propostas de trabalho futuro.
