# Semana 8 — Descodificação Convolucional e Receção Wi-Fi com o Pluto SDR

## 1. Objetivos

Nesta semana foi concluído o estudo da Secção **2.8 — Frame Decoding** do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, com particular atenção à descodificação convolucional através do algoritmo de Viterbi. A cadeia desenvolvida nas semanas anteriores foi posteriormente testada com sinais Wi-Fi reais adquiridos através do Pluto SDR, primeiro em processamento offline e depois em tempo real.

Como extensão experimental, foi integrada a exportação de tramas MAC em PCAP e desenvolveu-se um script Python para visualização em direto no Wireshark.

## 2. Codificação convolucional

### 2.1. Codificador IEEE 802.11a

O IEEE 802.11a utiliza um código convolucional de taxa base $R=1/2$, comprimento de restrição $K=7$ e seis elementos de memória. Existem, portanto, $2^6=64$ estados possíveis. Cada bit de entrada origina dois bits codificados, obtidos através de operações XOR determinadas pelos polinómios geradores:

$$
G_0=133_8,\qquad G_1=171_8.
$$

Na implementação do codificador em [`lib/utils.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/utils.cc), os bits são inseridos na posição menos significativa do registo e os valores anteriores são deslocados para a esquerda. Devido a esta convenção, são utilizadas as máscaras de bits invertidas `0155` e `0117` (octal), equivalentes aos geradores anteriores.

Para um estado inicial nulo e a sequência de entrada `101`, as operações do codificador produzem, nesta convenção:

| Bit de entrada | Registo (decimal) | Par de saída |
|---:|---:|---|
| 1 | 1 | 11 |
| 0 | 2 | 01 |
| 1 | 5 | 00 |

A sequência codificada é `11 01 00`. O exemplo representa apenas três transições, sem os bits de terminação.

### 2.2. Puncturing e taxas de codificação

As taxas superiores são obtidas através da remoção periódica de alguns bits do código de taxa 1/2. Designando os pares por $(A_i,B_i)$:

| Taxa | Bits mantidos num período | Bits removidos |
|---|---|---|
| 1/2 | $A_1,B_1$ | Nenhum |
| 2/3 | $A_1,B_1,A_2$ | $B_2$ |
| 3/4 | $A_1,B_1,A_2,B_3$ | $B_2,A_3$ |

No recetor, o Depuncturing repõe as posições omitidas como bits sem informação disponível, para que não penalizem indevidamente uma transição no descodificador.

## 3. Algoritmo de Viterbi

A evolução do codificador pode ser representada por uma treliça (*trellis*), na qual cada coluna corresponde a um instante e cada nó a um dos 64 estados. De cada estado partem duas transições possíveis, associadas aos bits de entrada 0 e 1.

Na descodificação com decisões rígidas, a distância de Hamming entre os bits recebidos e os bits esperados fornece uma métrica de erro para cada transição. A métrica acumulada do percurso é a soma das métricas das transições.

$$
D_t(s)=\min_{s'\rightarrow s}\left[D_{t-1}(s')+d_H(r_t,c(s',s))\right].
$$

Em vez de armazenar todas as sequências possíveis, o algoritmo conserva, em cada instante, apenas o melhor percurso que chega a cada estado. Este processo denomina-se *Add-Compare-Select* (ACS). A recuperação dos bits é efetuada através do *Traceback* dos percursos sobreviventes.

```mermaid
flowchart LR
    A[Bits recebidos] --> B[Depuncturing]
    B --> C[Metricas de transicao]
    C --> D[Add-Compare-Select]
    D --> E[Percursos sobreviventes]
    E --> F[Traceback]
    F --> G[Bits descodificados]
```

Por exemplo, se a sequência transmitida `11 01 00` for recebida como `11 11 00`, o percurso correspondente à entrada `101` apresenta distância de Hamming acumulada igual a 1. A redundância permite ao descodificador avaliar a sequência no seu conjunto, em vez de corrigir cada par de bits isoladamente.

### 3.1. Implementação no gr-ieee802-11

A implementação encontra-se em `lib/viterbi_decoder/`, com uma versão genérica e uma versão otimizada para x86. A versão genérica utiliza uma métrica de correspondência equivalente a maximizar o número de bits coincidentes, em vez de minimizar a distância de Hamming. O ACS seleciona, portanto, as métricas mais elevadas nessa convenção.

O código utiliza parâmetros de traceback dependentes da taxa de codificação. A variante efetivamente selecionada pela instalação local do Radioconda não foi confirmada.

Na montagem atual, a decisão sobre os símbolos da constelação é efetuada antes do Decode MAC. A informação sobre a fiabilidade de cada decisão não é preservada, ao contrário de uma descodificação com *Soft Decisions*. Esta diferença constitui uma oportunidade de melhoria futura.

## 4. Preparação do Pluto SDR

A primeira experiência consistiu em verificar a receção de sinais reais através do bloco **PlutoSDR Source** e de um QT GUI Frequency Sink. Foi inicialmente testada a banda de 2.4 GHz, passando depois para a rede Wi-Fi disponível no canal 100, cuja frequência central é 5.5 GHz.

A identificação do canal foi efetuada no Windows através de:

```cmd
netsh wlan show networks mode=bssid
```

O Pluto utilizado tinha sido previamente configurado para operar numa gama de frequências alargada. A receção a 5.5 GHz foi demonstrada experimentalmente, embora esta frequência esteja fora da gama nominal especificada para o equipamento.

A ligação por IP apresentou dificuldades intermitentes na criação do contexto IIO. A deteção automática do dispositivo, deixando o campo IIO Context URI vazio, permitiu continuar as experiências.

| Parâmetro | Configuração final |
|---|---|
| Frequência central | 5.5 GHz |
| Canal | 100 |
| Sample Rate | 20 MS/s |
| RF Bandwidth | 20 MHz |
| Gain Mode | Manual |
| RX Gain | 40 dB |
| Buffer Size | 32768 |
| Quadrature / RF DC / BB DC Correction | True |
| Filter Configuration | Auto |
| IIO Context URI | Vazio (deteção automática) |

![Espectro do canal 100 adquirido com o Pluto SDR](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana8_pluto_espectro_canal100.png)

Com a opção Max Hold e atividade na rede, observou-se uma região espectral ocupada de aproximadamente 16.4 MHz. Este resultado é coerente com a estrutura OFDM legacy de 20 MHz, na qual as subportadoras ativas extremas se encontram separadas por $52\times312.5\,\text{kHz}=16.25\,\text{MHz}$. A visualização espectral não permite, por si só, distinguir todos os formatos PHY presentes nem constitui uma medição calibrada de SNR.

## 5. Captura e processamento offline

### 5.1. Gravação das amostras I/Q

Foi criada a montagem `semana8_pluto_captura.grc`, ligando o Pluto a um Head de 20 milhões de amostras e a um File Sink de tipo Complex. O ficheiro `semana8_pluto_canal100.bin` foi gravado localmente.

O tamanho do ficheiro foi confirmado: 160 000 000 bytes, equivalentes a 20 milhões de amostras complex64 (8 bytes por amostra). À taxa de 20 MS/s, isto corresponde a um segundo nominal de amostras; não garante um segundo contínuo de aquisição RF caso existam perdas de amostras.

### 5.2. Descodificação da gravação

Na montagem `semana8_pluto_descodificacao.grc`, a cadeia das semanas anteriores foi alimentada pela gravação do Pluto. Foi mantido um Throttle de 2 MS/s para reduzir a carga durante o processamento offline; a taxa de amostragem utilizada nos parâmetros do recetor continuou a ser 20 MS/s.

| Parâmetro | Valor |
|---|---|
| File Source | `semana8_pluto_canal100.bin` |
| Repeat / Offset | No / 0 |
| Head | 3 000 000 ou 20 000 000 |
| Channel Model | Taps `[1]`, ruído e CFO adicionais nulos, epsilon 1 |
| Delay da autocorrelação | 16 |
| Moving Average (autocorrelação / potência) | 48 / 64 |
| Scale / Max Iter | 1 / 4096 |
| Threshold / Min Plateau | 0.50 / 32 |
| Sync Length / Delay | 320 / 320 |
| FFT | 64, retangular, Shift Yes |
| Frame Equalizer | LS, 5.5 GHz, 20 MHz |
| Decode MAC | Log ativo, Debug desativado |

A autocorrelação apresentou patamares compatíveis com o Short Training Field. A relação entre as janelas de 48 e 64 amostras explica um patamar ideal aproximado de 0.75 para um sinal repetitivo de potência constante.

![Constelações antes e depois da equalização](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana8_pluto_constelacoes.png)

Após equalização foram observados agrupamentos compatíveis com 16-QAM. As visualizações gráficas são atualizadas de forma assíncrona, pelo que não constituem uma comparação ponto a ponto da mesma trama.

### 5.3. Resultados experimentais

Os resultados registados nas duas execuções são apresentados na tabela seguinte. As mensagens do Frame Equalizer identificam campos SIGNAL aceites e as do Decode MAC correspondem a tramas validadas pelo CRC.

| Amostras processadas | SIGNAL | CRC válido | SNR média (dB) | SNR máxima (dB) |
|---:|---:|---:|---:|---:|
| 3 000 000 | 13 | 10 | 22.23 | 35.99 |
| 20 000 000 | 958 | 470 | 19.48 | 36.61 |

Para o ensaio de 20 milhões de amostras, a mediana das estimativas de SNR foi 13.27 dB. Foram observadas 78 estimativas negativas, evidenciando que nem todos os candidatos aceites pelo SIGNAL são necessariamente tramas reais corretamente identificadas. As estimativas de SNR referem-se apenas aos candidatos com tags disponíveis.

| Encoding | Modulação | Taxa de código | Débito PHY (Mbit/s) | SIGNAL (20 M) | CRC válido (20 M) |
|---:|---|---|---:|---:|---:|
| 0 | BPSK | 1/2 | 6 | 54 | 17 |
| 1 | BPSK | 3/4 | 9 | 8 | 0 |
| 2 | QPSK | 1/2 | 12 | 16 | 3 |
| 3 | QPSK | 3/4 | 18 | 8 | 0 |
| 4 | 16-QAM | 1/2 | 24 | 837 | 450 |
| 5 | 16-QAM | 3/4 | 36 | 9 | 0 |
| 6 | 64-QAM | 2/3 | 48 | 15 | 0 |
| 7 | 64-QAM | 3/4 | 54 | 11 | 0 |
| **Total** | | | | **958** | **470** |

Nas primeiras três milhões de amostras foram validadas quatro tramas a 6 Mbit/s e seis a 24 Mbit/s. As mensagens PDU permitiram identificar tramas Null Data, ACK, CTS, Block ACK e Beacon. A análise de dois Beacons permitiu confirmar o SSID e o BSSID da rede em estudo, omitidos aqui por privacidade.

Ficou assim demonstrada a descodificação de tramas reais legacy OFDM em BPSK, QPSK e 16-QAM. Não foi obtida validação CRC para 64-QAM nestes ensaios. A rede anuncia 802.11ac, mas isto não implica que o recetor implementado descodifique os formatos PHY HT/VHT.

## 6. Receção em tempo real

A montagem `semana8_pluto_realtime.grc` substitui o File Source, Head, Channel Model e Throttle pelo PlutoSDR Source. A cadeia de sincronização, FFT, equalização e descodificação foi preservada.

Inicialmente foram desativados os gráficos, os Tag Debug e o Message Debug, mantendo ativos apenas os logs do Frame Equalizer e do Decode MAC. Foram ensaiados dois tamanhos de buffer:

| Buffer Size | SIGNAL | CRC válido | Indicações `O` |
|---:|---:|---:|---:|
| 32768 | 5015 | 2711 | 11 |
| 131072 | 4419 | 2225 | 10 |

A duração das duas execuções e o tráfego transmitido não foram rigorosamente controlados; os resultados não demonstram que um tamanho de buffer seja superior ao outro. O buffer de 32768 foi reposto na montagem com Wireshark.

### 6.1. Limitação de transferência USB

As indicações `O` na consola correspondem a notificações de overflow da aquisição. Não representam uma contagem exata de amostras ou tramas perdidas.

Considerando a transferência de amostras I/Q com 16 bits por componente, a taxa necessária a 20 MS/s é:

$$
20\times10^6\times(16+16)=640\,\text{Mbit/s}=80\,\text{MB/s}.
$$

Este valor é superior ao limite nominal de 480 Mbit/s do USB 2.0, mesmo antes de contabilizar o overhead. Na configuração de transferência utilizada, aumentar o buffer não resolve uma insuficiência sustentada de débito. A aquisição contínua sem perdas não foi demonstrada.

## 7. Integração com o Wireshark

### 7.1. Exportação para PCAP

Foi criada a montagem `semana8_pluto_wireshark.grc`, com os mesmos parâmetros do recetor em tempo real. Foram desativados todos os logs e blocos de visualização, acrescentando-se o **Wireshark Connector** (gr-foo) à saída de mensagens do Decode MAC, seguido de um File Sink de tipo Byte.

```mermaid
flowchart LR
    A[WiFi Decode MAC] -->|PDU| B[Wireshark Connector]
    B -->|Bytes PCAP| C[File Sink]
    C --> D[Ficheiro PCAP local]
```

| Bloco | Configuração |
|---|---|
| Wireshark Connector | Technology: WiFi; Debug: Disable |
| File Sink | Byte; Overwrite |
| Unbuffered | Off no ensaio inicial; On para visualização em direto |

O Wireshark Connector acrescenta o cabeçalho Radiotap e gera um fluxo PCAP. O primeiro ficheiro aberto diretamente no Wireshark continha 1736 tramas, incluindo CTS, RTS e Block ACK. A interpretação das tramas IEEE 802.11 e dos respetivos cabeçalhos confirmou o funcionamento da exportação.

### 7.2. Desenvolvimento do script de visualização em direto

Foi criado o primeiro script do projeto, [`scripts/wireshark_live.py`](https://github.com/Ze0nBD/Comunicacoes-Digitais-CDIG/blob/main/scripts/wireshark_live.py). O script utiliza apenas a biblioteca standard de Python, lê o cabeçalho PCAP e encaminha os bytes existentes e os novos dados para uma ligação TCP local na porta 8765. O Wireshark é iniciado automaticamente com a interface `TCP@127.0.0.1:8765`.

```mermaid
flowchart TD
    A[Pluto SDR] --> B[GNU Radio: recetor IEEE 802.11a]
    B --> C[Wireshark Connector]
    C --> D[File Sink: PCAP local]
    D --> E[wireshark_live.py]
    E -->|TCP loopback| F[Wireshark]
```

Procedimento de execução no Windows:

1. Executar a montagem `semana8_pluto_wireshark.grc` com Unbuffered On e Overwrite.
2. Abrir um terminal na pasta `scripts/`.
3. Executar `python wireshark_live.py "CAMINHO_DO_FICHEIRO.pcap"`.
4. Manter o GNU Radio e o script ativos enquanto o Wireshark recebe as tramas.
5. No fim, parar a captura no Wireshark, terminar o script com Ctrl+C e parar o GNU Radio.

O script lê desde o início do ficheiro, incluindo eventuais tramas gravadas antes da ligação. Não se deve reiniciar a montagem em modo Overwrite enquanto o script estiver a ler a captura anterior. O PCAP local cresce durante a execução; esta solução não limita automaticamente o espaço em disco. A apresentação das tramas em direto foi validada no Windows 11.

### 7.3. Resultados da captura em direto

![Estatísticas da receção em direto](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana8_pluto_wireshark_stats.png)

| Parâmetro | Valor |
|---|---:|
| Tramas capturadas | 11 240 |
| Intervalo temporal | 71.239 s |
| Média de tramas por segundo | 157.8 |
| Tamanho médio capturado | 55 bytes |
| Total de bytes capturados | 617 968 |
| Débito médio capturado | 69 kbit/s |
| Tramas Beacon | 116 (1.0%) |
| Tamanho de um Beacon capturado | 377 bytes (incluindo Radiotap de 17 bytes) |
| Pacotes perdidos reportados pelo Wireshark | Unknown |

Durante este ensaio continuaram a ocorrer indicações de overflow na consola do GNU Radio. O débito e os tamanhos indicados incluem a informação Radiotap e referem-se apenas aos dados entregues ao Wireshark, não ao débito total da rede nem ao tamanho original de todas as tramas RF.

### 7.4. Análise dos Beacons e do tráfego

O filtro `wlan.fc.type_subtype == 0x08` permitiu isolar os 116 Beacons. Os campos interpretados identificaram o ponto de acesso em estudo, o endereço de destino broadcast e as velocidades legacy de 6, 9, 12, 18, 24, 36, 48 e 54 Mbit/s.

![Beacons identificados no Wireshark](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana8_pluto_wireshark_beacons.png)

O intervalo anunciado de 98 TU corresponde a 100.352 ms, ou aproximadamente 10 Beacons por segundo em condições ideais. Foram observados aproximadamente 1.6 Beacons por segundo. A diferença é um indício de receção incompleta, mas não permite atribuir as perdas exclusivamente aos overflows nem estimar rigorosamente uma PER. Os avisos de disseção assinalados em alguns Beacons não foram investigados nesta semana.

![Evolução temporal da receção de tramas](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana8_pluto_wireshark_io_graph.png)

O gráfico I/O Graphs, com intervalos de um segundo, apresenta picos superiores a 500 tramas por segundo e períodos com receção reduzida. A variação pode resultar tanto da atividade da rede como das limitações de aquisição e descodificação. A curva TCP Errors não constitui uma medida de erros da ligação RF; a interface TCP é apenas o meio de transporte local da captura.

## 8. Organização dos ficheiros

| Ficheiro no repositório | Função |
|---|---|
| `grc/semana8_pluto_teste.grc` | Validação da receção e visualização do espectro |
| `grc/semana8_pluto_captura.grc` | Gravação das amostras complexas |
| `grc/semana8_pluto_descodificacao.grc` | Descodificação offline das gravações |
| `grc/semana8_pluto_realtime.grc` | Receção e descodificação em tempo real |
| `grc/semana8_pluto_wireshark.grc` | Exportação PCAP e integração com o Wireshark |
| `scripts/wireshark_live.py` | Encaminhamento da captura através de TCP local |
| `resultados/semana8_pluto_espectro_canal100.png` | Espectro do canal 100 |
| `resultados/semana8_pluto_constelacoes.png` | Constelações observadas |
| `resultados/semana8_pluto_wireshark_beacons.png` | Tramas Beacon |
| `resultados/semana8_pluto_wireshark_stats.png` | Estatísticas da captura em direto |
| `resultados/semana8_pluto_wireshark_io_graph.png` | Evolução temporal das tramas recebidas |

As gravações binárias I/Q, os PCAP/PCAPNG e os ficheiros Python gerados automaticamente pelo GNU Radio não são necessários no GitHub. As capturas de ecrã publicadas devem ocultar SSID e endereços MAC identificativos, incluindo os valores visíveis nos painéis hexadecimais.

## 9. Conclusões e trabalho futuro

A Semana 8 concluiu o estudo da cadeia de descodificação e demonstrou a recuperação de tramas IEEE 802.11a legacy a partir de sinais reais adquiridos pelo Pluto SDR, tanto offline como em tempo real. A integração com o Wireshark permitiu visualizar as tramas validadas pelo CRC sem recorrer à impressão contínua na consola.

Os resultados mostram que o recetor é funcional, embora a aquisição apresente overflows e não tenha sido demonstrada receção sem perdas. A versão desta semana constitui a referência experimental para as extensões futuras: desenvolvimento de uma aplicação de monitorização, comparação dos equalizadores, melhoria da normalização da autocorrelação e da deteção, e avaliação da descodificação com Soft Decisions. Qualquer comparação futura deverá controlar a gravação de entrada ou as condições de ensaio.

## 10. Referências

- Guião do projeto `80211aRxGuide.pdf`, Semana 8.
- B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, 2013, Secção 2.8. [DOI](https://doi.org/10.1145/2491246.2491248).
- [gr-ieee802-11 — `lib/utils.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/utils.cc).
- [gr-ieee802-11 — `lib/viterbi_decoder`](https://github.com/bastibl/gr-ieee802-11/tree/maint-3.10/lib/viterbi_decoder).
- [gr-ieee802-11 — `lib/decode_mac.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/decode_mac.cc).
- [gr-foo](https://github.com/bastibl/gr-foo).
- [Analog Devices — ADALM-Pluto](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html).
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/).
