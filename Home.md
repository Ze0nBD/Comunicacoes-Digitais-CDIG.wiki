# Recetor OFDM IEEE 802.11a — GNU Radio

Bem-vindo à Wiki do projeto desenvolvido no âmbito da unidade curricular de **Comunicações Digitais**, do Mestrado em Engenharia Eletrotécnica e de Computadores da Faculdade de Engenharia da Universidade do Porto (FEUP).

Esta Wiki tem como objetivo documentar o desenvolvimento do projeto, incluindo os conceitos teóricos estudados, a implementação do recetor IEEE 802.11a em GNU Radio, as experiências realizadas e a análise dos resultados obtidos.

## Documentação do Projeto

O trabalho está organizado por semanas, seguindo o guião de acompanhamento disponibilizado pela unidade curricular.

| Semana | Tema |
|--------|------|
| 1 | [Fundamentos OFDM e deteção de tramas](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-1-%E2%80%90-Fundamentos-OFDM-e-Detecao-de-Tramas) |
| 2 | [WiFi Sync Short — Deteção de Tramas e Análise de Parâmetros](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-2-%E2%80%94-WiFi-Sync-Short:-Dete%C3%A7%C3%A3o-de-Tramas-e-An%C3%A1lise-de-Par%C3%A2metros) |
| 3 | [WiFi Sync Long e correção do desvio de frequência](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-3-%E2%80%94-WiFi-Sync-Long-e-corre%C3%A7%C3%A3o-do-desvio-de-frequ%C3%AAncia) |
| 4 | [Alinhamento temporal dos símbolos OFDM](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-4-%E2%80%94-Alinhamento-temporal-dos-s%C3%ADmbolos-OFDM) |
| 5 | [Correção de fase](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-5-%E2%80%94-Corre%C3%A7%C3%A3o-do-Desvio-de-Fase) |
| 6 | [Equalização do canal e descodificação do campo SIGNAL](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-6-%E2%80%94-Equaliza%C3%A7%C3%A3o-dos-S%C3%ADmbolos-OFDM-e-Descodifica%C3%A7%C3%A3o-do-Campo-SIGNAL) |
| 7 | [Desmodulação e descodificação dos dados](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-7-%E2%80%94-Descodifica%C3%A7%C3%A3o-do-Campo-DATA) |
| 8 | [Validação e testes do recetor](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Semana-8-%E2%80%94-Descodifica%C3%A7%C3%A3o-Convolucional-e-Rece%C3%A7%C3%A3o-Wi%E2%80%90Fi-com-o-Pluto-SDR) |

Cada página semanal apresenta os objetivos, a fundamentação teórica, os procedimentos experimentais, os resultados e as respetivas conclusões.

## Melhorias do recetor

Após as oito semanas do guião, foram desenvolvidas cinco fases adicionais de melhoria e avaliação experimental.

| Fase | Tema | Contribuição |
|---|---|---|
| 1 | [SDR Wi-Fi Receiver Monitor](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Melhorias-%E2%80%94-Fase-1-%E2%80%94-SDR-Wi%E2%80%90Fi-Receiver-Monitor) | Aplicação gráfica, controlo do Pluto e análise de capturas. |
| 2 | [Avaliação experimental dos equalizadores](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Melhorias-%E2%80%94-Fase-2-%E2%80%94-Avalia%C3%A7%C3%A3o-experimental-dos-equalizadores) | Comparação de LS, LMS, COMB e STA. |
| 3 | [Melhoria da deteção de tramas](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Melhorias-%E2%80%94-Fase-3-%E2%80%94-Melhoria-da-dete%C3%A7%C3%A3o-de-tramas) | Regularização da energia na autocorrelação normalizada. |
| 4 | [Avaliação quantitativa do desempenho](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Melhorias-%E2%80%94-Fase-4-%E2%80%94-Avalia%C3%A7%C3%A3o-quantitativa-do-desempenho-do-recetor) | Benchmark automático de PER, SNR e multipercurso. |
| 5 | [Otimização adicional do recetor](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/wiki/Melhorias-%E2%80%94-Fase-5-%E2%80%94-Otimiza%C3%A7%C3%A3o-adicional-do-recetor) | Filtragem passa-baixo e avaliação do DC Blocker e AGC2. |

## Síntese dos resultados finais

- Validação da receção legacy OFDM com sinais sintéticos, gravações reais e ADALM-PLUTO, incluindo integração com o Wireshark.
- Desenvolvimento de uma aplicação própria de monitorização e controlo do recetor, com o STA como equalizador inicial.
- Regularização do denominador da autocorrelação: 626 tramas com CRC válido face a 555 na referência, num ensaio sintético, mantendo 482 tramas válidas na gravação real analisada.
- Avaliação quantitativa da PER com 98 tramas completas por ensaio, ruído AWGN e três modelos de canal. A seleção do threshold de 0,50 preservou a robustez ao ruído do recetor de referência nas condições estudadas.
- Integração de um filtro FIR passa-baixo de 8,5 MHz: no canal plano, a PER diminuiu de 88,10% para 62,93% a 2 dB e de 7,14% para 1,02% a 4 dB. A contagem de tramas válidas manteve-se nas duas gravações adicionais avaliadas.

Os resultados são específicos das condições experimentais documentadas. A receção em tempo real foi validada funcionalmente, mas não foi demonstrada receção sem perdas nem medida a PER das redes reais.

## Limitações e trabalho futuro

O recetor suporta as modulações legacy OFDM estudadas, não todos os modos PHY das normas Wi-Fi modernas. A aquisição pelo Pluto apresenta notificações de overflow. A tentativa de transmissão e receção simultâneas de mensagens com um único Pluto permitiu gerar as tramas MAC, mas não confirmou a recuperação da mensagem por RF. A comunicação bidirecional, a transferência de ficheiros e a avaliação de outras técnicas de descodificação constituem possibilidades de trabalho futuro.

## Código e Resultados

Os diagramas GNU Radio, scripts e resultados experimentais selecionados encontram-se disponíveis no [repositório GitHub do projeto](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG).

As gravações I/Q e as capturas PCAP utilizadas nos ensaios são mantidas localmente; consultar o README para as instruções de execução e as limitações de reprodução.

## Referências

- [gr-ieee802-11 — Bastian Bloessl](https://github.com/bastibl/gr-ieee802-11)
- Bloessl, B., Segata, M., Sommer, C., & Dressler, F. (2013). *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*.
