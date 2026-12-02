# Melhorias — Fase 1 — SDR Wi-Fi Receiver Monitor

## 1. Objetivos

Após a conclusão das oito semanas do guião, foi iniciada uma etapa de desenvolvimento adicional na branch `melhorias-recetor`. A branch `main` é mantida como referência da implementação original.

O objetivo desta primeira fase foi desenvolver uma aplicação própria para controlar o recetor IEEE 802.11a/g legacy OFDM, visualizar as tramas descodificadas e recolher estatísticas úteis para os ensaios experimentais posteriores. A cadeia de processamento de sinal da Semana 8 foi preservada, sem alterações aos algoritmos de sincronização ou descodificação.

## 2. Arquitetura e organização

A aplicação foi desenvolvida em Python com PyQt5 e PyQtGraph. O GNU Radio continua responsável pelo processamento de sinal e pela validação CRC; a aplicação analisa as tramas MAC exportadas pelo Wireshark Connector (gr-foo) para um PCAP local.

```mermaid
flowchart TD
    A[Interface PyQt5] -->|Frequencia, ganho, equalizador, Start/Stop| B[receiver_worker.py]
    B --> C[Top block GNU Radio]
    P[Pluto SDR] -->|Amostras IQ| C
    C --> D[Decode MAC e Wireshark Connector]
    D --> E[File Sink PCAP]
    E --> F[pcap_reader.py]
    F --> G[receiver_stats.py]
    G --> A
    B -->|Diagnostico| A
    A --> H[receiver_tools.py]
    H --> I[CSV, JSON e PCAP corrigido]
```

| Ficheiro | Função |
|---|---|
| `grc/melhorias_pluto_monitor.grc` | Montagem de receção parametrizável, independente da Semana 8 |
| `scripts/pcap_reader.py` | Leitura incremental do PCAP clássico e interpretação dos cabeçalhos Radiotap e MAC |
| `scripts/receiver_stats.py` | Contadores, estatísticas de SNR, histórico temporal e agregação por ponto de acesso |
| `scripts/receiver_monitor.py` | Interface gráfica, seleção dos parâmetros, gestão do processo e visualização |
| `scripts/receiver_worker.py` | Instanciação e execução do top block gerado pelo GNU Radio num processo independente |
| `scripts/receiver_tools.py` | Exportação CSV, histórico JSON, correção Radiotap e contagem de notificações de overflow |

O script `scripts/wireshark_live.py` da Semana 8 permanece disponível e não foi alterado nesta fase.

O processo de receção é iniciado através de `QProcess`, utilizando o mesmo interpretador Python da interface. O worker importa o top block gerado e chama `start()`. Na paragem normal, a interface envia uma mensagem `STOP` através do stdin e o worker executa `stop()` e `wait()`. Existe uma paragem forçada de recurso caso o processo não termine dentro do limite previsto. Esta separação evita executar o motor de receção diretamente na thread gráfica.

## 3. Evolução da aplicação

| Versão | Desenvolvimento principal |
|---|---|
| v1 | Leitura de PCAP offline e em direto; contadores, gráficos de tramas/s e SNR, categorias MAC e débitos PHY |
| v2 | Identificação de pontos de acesso por Beacon e Probe Response; taxa recente de receção e seleção do histórico gráfico |
| v3 | Controlo do recetor a partir da interface, seleção de banda/canal/ganho, Start/Stop, diagnóstico e ficheiros PCAP independentes |
| v4 | Seleção do equalizador, indicador de atividade, contador de overflows, exportação CSV, histórico de sessões e correção Radiotap |
| v4.1 | Ajustes visuais, codificação de caracteres, duração e overflows no histórico e tratamento do SNR fixo do COMB |

A versão v4.1 constitui a referência funcional desta fase. A mudança de frequência, ganho e equalizador é realizada entre sessões, não durante a aquisição.

## 4. Parametrização do recetor

Na nova montagem, o bloco Options é configurado com ID `melhorias_pluto_monitor`, Generate Options `No GUI` e Run Options `Run to Completion`. Foram utilizados blocos Parameter para expor os seguintes parâmetros:

| ID | Tipo | Valor inicial / função | Argumento CLI |
|---|---|---|---|
| `freq` | Int | 5500000000 Hz | `--freq` |
| `rx_gain` | Int | 40 dB | `--rx-gain` |
| `pcap_path` | String | Caminho local do PCAP | `--pcap-path` |
| `eq_name` | String | `LS` | `--eq-name` |

O PlutoSDR Source e o Frame Equalizer utilizam `freq`; o ganho manual utiliza `rx_gain`; o File Sink utiliza `pcap_path`, com escrita não bufferizada e modo Overwrite. O algoritmo de equalização é selecionado pela expressão `getattr(ieee802_11, eq_name)`.

A taxa de amostragem e a largura de banda RF foram mantidas em 20 MS/s e 20 MHz. O buffer é de 32768 amostras e a deteção utiliza threshold 0.50, min plateau 32 e as janelas de autocorrelação/potência de 48/64 amostras, mantendo a configuração de referência.

A interface apresenta ganhos de 0 a 60 dB e permite escolher canais de 2,4 e 5 GHz. Para os canais convencionais utilizados, a conversão para frequência central é dada por:

$$
f_c = 2407 + 5c\quad\text{MHz},\qquad c=1,\ldots,13
$$

$$
f_c = 5000 + 5c\quad\text{MHz}\qquad\text{(canais de 5 GHz)}.
$$

A operação a 5 GHz utiliza a gama de frequências alargada do Pluto, fora da especificação nominal. Os ensaios realizados são de receção passiva em redes e tráfego autorizados.

## 5. Execução e utilização

### 5.1. Preparação

No ambiente Radioconda, devem estar disponíveis GNU Radio, gr-ieee802-11, gr-foo, PyQt5 e PyQtGraph. O Wireshark é opcional para a análise detalhada das capturas. Para verificar as bibliotecas gráficas:

```cmd
python -c "from PyQt5 import QtCore; print(QtCore.PYQT_VERSION_STR)"
python -c "import pyqtgraph; print(pyqtgraph.__version__)"
```

Abrir `grc/melhorias_pluto_monitor.grc` no GNU Radio Companion e gerar o código Python (F5). Confirmar que o ficheiro `grc/melhorias_pluto_monitor.py` foi criado. A partir da pasta `scripts/`:

```cmd
python ../grc/melhorias_pluto_monitor.py --help
```

O código Python gerado não é versionado; deve ser regenerado após alterações à montagem ou num novo ambiente.

### 5.2. Receção controlada pela aplicação

Fechar outras montagens que estejam a utilizar o Pluto. No Radioconda Prompt, a partir de `scripts/`:

```cmd
python receiver_monitor.py
```

Selecionar a banda, o canal, o ganho e o equalizador, escolher a pasta local de capturas e carregar em **Iniciar recetor**. Para terminar, carregar em **Parar**. A captura e os metadados da sessão são guardados localmente. Não é necessário manter o GNU Radio Companion aberto durante a receção.

### 5.3. Análise offline e acompanhamento externo

A aplicação também permite abrir PCAP existentes ou acompanhar um PCAP que esteja a ser escrito por outra montagem. Estes modos estão disponíveis na interface ou através da linha de comandos:

```cmd
python receiver_monitor.py "CAMINHO_DO_FICHEIRO.pcap"
python receiver_monitor.py "CAMINHO_DO_FICHEIRO.pcap" --live --channel 100
```

Neste segundo comando, `--channel` indica a sintonia ao monitor; não controla o equipamento externo. Não se deve sobrescrever ou truncar um PCAP enquanto estiver a ser acompanhado. O leitor suporta os formatos Radiotap usados no projeto, não todos os formatos possíveis de PCAP/PCAPNG.

## 6. Estatísticas e resultados experimentais

As estatísticas consideram as tramas entregues pelo Decode MAC, e não todas as transmissões RF. O SNR é uma estimativa do recetor, arredondada nos metadados originais; não é RSSI calibrado. Os timestamps são atribuídos pelo computador no momento de exportação e não constituem timestamps RF calibrados. Os gráficos usam intervalos de um segundo, com seleção dos últimos 10, 30 ou 60 segundos.

### 6.1. Validação offline

Foi utilizada uma captura de 2 de dezembro de 2026, adquirida na faculdade no canal 1 (2412 MHz). A aplicação reproduziu os resultados do leitor PCAP:

| Parâmetro | Resultado |
|---|---:|
| Tramas | 422 |
| Duração PCAP | 82.240 s |
| Média de tramas/s | 5.13 |
| Bytes capturados (incluindo Radiotap) | 15710 |
| SNR médio | 24.96 dB |
| SNR mínimo / máximo | 1 / 40 dB |
| Management / Control / Data | 1 / 306 / 115 |
| Beacons | 0 |

| Débito PHY (Mbit/s) | Modulação e código | Tramas |
|---:|---|---:|
| 6 | BPSK 1/2 | 118 |
| 12 | QPSK 1/2 | 69 |
| 18 | QPSK 3/4 | 24 |
| 24 | 16-QAM 1/2 | 211 |

### 6.2. Validação em direto

A receção foi testada em casa no canal 100 (5500 MHz). Num ensaio da v1, foram registadas 1396 tramas em 60.14 s, incluindo 168 Beacons. A identificação dos pontos de acesso foi confirmada na v2 e a gestão do recetor pela própria aplicação na v3.

| Parâmetro | Ensaio v1 | Ensaio v3 |
|---|---:|---:|
| Tramas | 1396 | 946 |
| Duração PCAP (s) | 60.14 | 45.60 |
| Média de tramas/s | 23.21 | 20.75 |
| SNR médio (dB) | 17.99 | 17.15 |
| Beacons | 168 | 141 |
| Pontos de acesso identificados | Não implementado | 2 |

Foi também confirmada a mudança para 2,4 GHz, com receção de tramas no canal 6 (2437 MHz). A ausência de pontos de acesso identificados neste ensaio é compatível com a ausência de Beacon/Probe Response descodificados. A rede anuncia velocidades básicas DSSS/CCK (1, 2, 5.5 e 11 Mbit/s), não suportadas pelo recetor legacy OFDM. A modulação efetiva dos Beacons não foi medida, pelo que esta explicação permanece uma hipótese.

### 6.3. Validação funcional dos equalizadores

A versão v4 permitiu executar os quatro algoritmos disponibilizados pelo gr-ieee802-11, selecionados na interface. As sessões decorreram no canal 100, com ganho de 40 dB e taxa de amostragem de 20 MS/s.

| Equalizador | Tramas descodificadas | SNR médio exportado (dB) |
|---|---:|---:|
| LS | 3564 | 29.69 |
| LMS | 2109 | 33.68 |
| COMB | 52 | Indisponível (42 fixo no código original) |
| STA | 1182 | 31.20 |

Todos os algoritmos produziram tramas. Os valores demonstram o funcionamento da seleção, mas as durações, o tráfego e as condições de canal não foram controlados. Não se pode concluir que um algoritmo é superior aos outros com base nestes ensaios. A contagem reduzida do COMB merece investigação em condições idênticas.

## 7. Diagnóstico e correção dos metadados

### 7.1. Notificações de overflow

O gr-iio apresenta a indicação `O` quando deteta um overflow. A aplicação agrupa estas indicações no diagnóstico e contabiliza as notificações recebidas. Este número não corresponde a uma contagem de amostras nem de tramas perdidas; as mensagens podem chegar em grupos devido ao buffering do processo. A limitação de débito USB a 20 MS/s identificada na Semana 8 mantém-se.

### 7.2. Frequência Radiotap

O Wireshark Connector original do gr-foo utiliza `rhdr->channel = 178`, independentemente da frequência configurada, e representa o SNR através de campos de potência de sinal e ruído. Estes campos não devem ser interpretados como medições calibradas em dBm.

A opção **Exportar PCAP corrigido** gera uma cópia da captura terminada, quando a frequência de sintonia é conhecida. Substitui a frequência fixa e as flags de banda/OFDM pelos valores correspondentes à configuração, removendo os campos de potência fictícia. O conteúdo MAC, a taxa PHY e os timestamps são preservados; o cabeçalho Radiotap passa de 17 para 15 bytes. O PCAP original permanece intacto e continua disponível para análise do SNR exportado. A cópia corrigida não contém SNR. O funcionamento foi confirmado pelo utilizador no Wireshark.

### 7.3. SNR do COMB

No código original do equalizador COMB, encontra-se:

```cpp
double comb::get_snr() { return 42; }
```

Consequentemente, o valor de 42 dB observado não constitui uma estimativa do SNR. Na v4.1 este valor é tratado como indisponível nas estatísticas globais, gráficos, pontos de acesso, exportação CSV e histórico das sessões identificadas como COMB. A alteração foi confirmada na interface. Uma captura externa sem identificação do equalizador não permite distinguir automaticamente o valor fixo de uma estimativa numericamente igual a 42 dB.

## 8. Exportação e histórico

Cada sessão gerida pela interface recebe um nome PCAP independente. O ficheiro associado `.session.json` guarda os parâmetros, início/fim da sessão, estado, duração PCAP, número de tramas, SNR médio e notificações de overflow. O separador Sessões permite consultar e reabrir as capturas existentes.

O CSV agrega as estatísticas e os parâmetros da sessão, incluindo categorias, subtipos e débitos PHY. Não exporta SSID nem BSSID. Os ficheiros PCAP, CSV e JSON de ensaio ficam localmente na pasta `dados/`, fora do repositório, assim como as gravações I/Q. A documentação desta fase não depende de imagens de ecrã.

## 9. Conclusões e trabalho futuro

Foi desenvolvida e validada uma aplicação própria que reúne o controlo do Pluto SDR, a execução do recetor e a análise das tramas numa única interface. A aplicação não substitui o GNU Radio como motor de processamento nem o Wireshark como ferramenta de análise detalhada. Também não elimina os overflows ou acrescenta suporte a formatos PHY diferentes de legacy OFDM.

A próxima fase será dedicada à avaliação experimental controlada do recetor original. Pretende-se criar uma montagem offline parametrizável, processar as mesmas amostras I/Q com LS, LMS, COMB e STA, automatizar a recolha de resultados e avaliar o efeito do ruído e multipercurso. Para avaliar PER e BER será necessário recorrer a sinais de referência com tramas e bits conhecidos. Só após estabelecer uma referência quantitativa serão introduzidas melhorias de deteção, sincronização ou descodificação com Soft Decisions.

## 10. Referências

- B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, 2013. [DOI](https://doi.org/10.1145/2491246.2491248).
- [gr-ieee802-11 — Frame Equalizer](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/grc/ieee802_11_frame_equalizer.block.yml).
- [gr-ieee802-11 — COMB](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/equalizer/comb.cc).
- [gr-foo — Wireshark Connector](https://github.com/bastibl/gr-foo/blob/master/lib/wireshark_connector_impl.cc).
- [PyQtGraph — documentação](https://pyqtgraph.readthedocs.io/).
- [Wireshark — guia do utilizador](https://www.wireshark.org/docs/wsug_html_chunked/).
