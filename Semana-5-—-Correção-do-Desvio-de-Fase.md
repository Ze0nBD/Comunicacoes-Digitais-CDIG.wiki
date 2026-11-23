# Semana 5 — Correção do Desvio de Fase

## 1. Objetivos

Nesta semana foi estudada a **Secção 2.5 — Phase Offset Correction** do artigo *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*. O trabalho procurou responder a três questões do guião:

1. Porque é necessária a correção de fase?
2. Onde se encontra o código C++ que estima o desvio de fase?
3. Como é aplicado o desvio estimado aos valores recebidos?

O estudo foi complementado por uma experiência no GNU Radio, introduzindo uma rotação de fase artificial de **+45°**, analisando a estimativa obtida pelo recetor e comparando as constelações antes da correção e depois da equalização.

## 2. Enquadramento e necessidade de correção

Nas semanas anteriores foram estudadas a deteção de tramas, a correção inicial do desvio de frequência e o alinhamento dos símbolos OFDM. Após a FFT de 64 pontos, cada símbolo é representado por 64 valores complexos no domínio da frequência. Mesmo depois da sincronização, podem persistir erros de fase causados, por exemplo, por pequenas diferenças na temporização e na frequência dos osciladores.

Uma rotação comum de fase modifica a orientação dos pontos da constelação, podendo prejudicar a desmodulação. Para um erro comum de fase $\beta$, o sinal pode ser representado por:

$$
Y[k]=X[k]e^{j\beta}.
$$

A compensação consiste em aplicar a rotação contrária:

$$
Y_{\mathrm{corr}}[k]=Y[k]e^{-j\beta}.
$$

Uma rotação pura altera o ângulo dos valores complexos, mas **não altera a sua magnitude**. Por isso, a constelação IQ é mais informativa do que um gráfico de magnitudes para esta experiência.

A norma IEEE 802.11a define quatro subportadoras piloto nas posições $k=-21,-7,+7,+21$. Estes pilotos transportam valores BPSK conhecidos pelo recetor, com uma sequência de polaridade dependente do índice do símbolo OFDM. A comparação entre os pilotos recebidos e os valores esperados permite estimar a fase. O artigo descreve uma correção baseada nos quatro pilotos e na variação linear da fase com a frequência.

## 3. Implementação no código C++

Na versão utilizada do módulo `gr-ieee802-11`, a operação encontra-se no ficheiro [`lib/frame_equalizer_impl.cc`](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc), na função `frame_equalizer_impl::general_work()`. No GNU Radio Companion, o bloco chama-se **WiFi Frame Equalizer**.

### 3.1. Entrada e identificação da trama

O bloco recebe um vetor de **64 componentes complexas**, produzido pela FFT. A tag `wifi_start`, colocada na cadeia de sincronização, permite reconhecer o início de uma nova trama e reiniciar os parâmetros de processamento, incluindo o índice do símbolo (`d_current_symbol`) e a estimativa residual (`d_er`).

### 3.2. Compensação dependente da subportadora

O primeiro ciclo aplica uma correção cujo ângulo depende do índice da subportadora:

```cpp
// compensate sampling offset
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0,
        2 * M_PI * d_current_symbol * 80 *
        (d_epsilon0 + d_er) * (i - 32) / 64));
}
```

Aqui, `i - 32` representa a posição da subportadora, de −32 a +31, `80` corresponde às 80 amostras de um símbolo OFDM incluindo o prefixo cíclico, `d_epsilon0` é a estimativa inicial de erro relativo e `d_er` acompanha a componente residual. Esta operação é **diferente da rotação comum** que será estimada por `beta`.

### 3.3. Estimação da fase comum pelos pilotos

Os pilotos ocupam os índices `11`, `25`, `39` e `53` no vetor da FFT com *shift*, correspondendo a $k=-21,-7,+7,+21$.

Para os símbolos a partir do campo SIGNAL, o código consulta a sequência conhecida de polaridades:

```cpp
gr_complex p = equalizer::base::POLARITY[(d_current_symbol - 2) % 127];
```

Em seguida, combina os quatro pilotos, compensando os sinais BPSK esperados, e calcula o argumento complexo da soma:

```cpp
beta = arg((current_symbol[11] * p) +
           (current_symbol[39] * p) +
           (current_symbol[25] * p) +
           (current_symbol[53] * -p));
```

O valor `beta` corresponde à **fase comum estimada** para o símbolo. Para as duas LTS iniciais, o código utiliza uma expressão própria, sem a mesma sequência de polaridades dos símbolos seguintes.

### 3.4. Aplicação da correção

A estimativa `beta` é aplicada às 64 componentes da FFT:

```cpp
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0, -beta));
}
```

Deste modo, os pilotos são utilizados para **estimar** a fase, mas a rotação inversa é aplicada a **todas as subportadoras** do símbolo. Posteriormente, o bloco executa a equalização do canal e produz 48 valores de dados, assunto que será aprofundado na Semana 6.

### 3.5. Acompanhamento do erro residual

O código também compara os pilotos de símbolos consecutivos, recorrendo a `d_prev_pilots` e ao conjugado complexo, para estimar a evolução residual de fase. A estimativa é atualizada através de um filtro exponencial:

```cpp
double alpha = 0.1;
d_er = (1 - alpha) * d_er + alpha * er;
```

Assim, a implementação distingue a **compensação dependente da subportadora**, a **correção de fase comum** por `beta` e a **atualização da estimativa residual** por `d_er`.

**Nota sobre o artigo e o código:** a Secção 2.5 do artigo descreve uma estimação por regressão linear a partir dos quatro pilotos. Na implementação `frame_equalizer_impl.cc` examinada, não existe uma regressão linear explícita sobre as fases dos quatro pilotos: a fase comum é obtida pelo argumento da soma e a componente dependente da subportadora usa `d_epsilon0 + d_er`. O parâmetro **LS** selecionado no bloco corresponde ao algoritmo de equalização do canal e não deve ser confundido com a estimação de `beta`.

## 4. Experiência no GNU Radio

### 4.1. Montagem

O diagrama `grc/semana5_correcao_fase.grc` foi construído a partir do trabalho da Semana 4. Conservou-se a cadeia `WiFi Sync Short → WiFi Sync Long → Stream to Vector → FFT (64 pontos)`. A partir da FFT foram acrescentados:

- Um bloco **Multiply Const**, configurado como `Complex`, com vetor de comprimento 64, para introduzir uma rotação controlada.
- O **WiFi Frame Equalizer**, com algoritmo `LS`, largura de banda `20e6` e restantes parâmetros mantidos do ensaio.
- Um **Tag Debug** na saída principal do Equalizer, com filtro `beta`, para observar a fase estimada nas tramas descodificadas.
- Uma visualização da constelação **antes da correção**, com `Vector to Stream` (`Num Items = 64`, `Vector Length = 1`) após o `Multiply Const`.
- Uma visualização da constelação **após a equalização**, através da saída de mensagens `symbols` do Equalizer, convertida em fluxo complexo pelo `PDU to Tagged Stream`.

A saída principal `out` do Equalizer fornece vetores de **48 bytes** e foi também ligada a um `Null Sink` com `Vector Length = 48`.

Foi utilizado o sinal sintético já testado nas semanas anteriores, com `Channel Model` configurado sem ruído e sem desvio adicional de frequência. A perturbação de fase foi introduzida **depois da FFT**, isolando esta experiência da correção inicial realizada pelo `WiFi Sync Long`.

### 4.2. Configurações e resultados

Foram realizados dois ensaios:

| Ensaio | Constante do `Multiply Const` | Rotação introduzida | `beta` observado |
|---|---|---:|---:|
| Referência | `[1+0j] * 64` | 0° | Aproximadamente 0 rad |
| Rotação controlada | `[0.70710678+0.70710678j] * 64` | +45° | 0,785398 rad (≈45°) |

No primeiro ensaio foram observadas **99 tags `beta`** com valores próximos de zero (ordem de $10^{-8}$ rad). No segundo foram observadas **99 tags**, todas com o valor apresentado de `0.785398` rad.

A recuperação da fase é coerente com:

$$
45^\circ-\beta\frac{180^\circ}{\pi}\approx 0^\circ.
$$

A constelação antes da correção passou a apresentar os pontos BPSK aproximadamente na diagonal do plano IQ. Na saída de símbolos equalizados, os pontos permaneceram próximos de $(-1,0)$ e $(+1,0)$.

### 4.3. Comparação das constelações

![Comparação das constelações antes da correção de fase e depois da equalização, com rotação artificial de +45 graus](https://raw.githubusercontent.com/Ze0nBD/Comunicacoes-Digitais-CDIG/main/resultados/semana5_comparacao_constelacoes.png)

*Figura 1 — Na visualização superior, os componentes da FFT foram rodados artificialmente em +45°. Na visualização inferior, a constelação BPSK recuperada após a equalização encontra-se novamente alinhada com o eixo real.*

**Limitação da comparação:** os dois gráficos não representam exatamente o mesmo conjunto de valores nem utilizam a mesma escala. O superior inclui as 64 posições da FFT (incluindo pilotos, LTS e posições não utilizadas, quando presentes); o inferior apresenta os 48 símbolos complexos de dados disponibilizados após a equalização. Assim, a imagem ilustra a recuperação da orientação da constelação, mas não permite atribuir as diferenças de amplitude exclusivamente à correção de fase. A confirmação quantitativa é fornecida pelas tags `beta`.

## 5. Conclusões

A experiência permitiu identificar e analisar a implementação da correção de fase na cadeia de receção IEEE 802.11a. A perturbação artificial de **+45°** foi estimada pelo Equalizer com o valor `beta = 0.785398 rad`, enquanto o ensaio de referência produziu valores praticamente nulos. As constelações mostraram uma rotação visível antes da correção e pontos BPSK novamente alinhados depois da equalização.

Os resultados demonstram o funcionamento da **estimação e compensação da fase comum**, nas condições ideais do ensaio. Não foi realizada uma avaliação com ruído, variação temporal de fase, taxa de erro de bits ou comparação isolada da compensação de amostragem. A equalização do canal será estudada em maior detalhe na **Semana 6**.

## 6. Referências

1. B. Bloessl, M. Segata, C. Sommer e F. Dressler, *An IEEE 802.11a/g/p OFDM Receiver for GNU Radio*, Secção 2.5.
2. [gr-ieee802-11 — `frame_equalizer_impl.cc` (branch `maint-3.10`)](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/frame_equalizer_impl.cc).
3. Guião da unidade curricular — *Guide to Work through the 802.11a Receiver Article*, Semana 5.
