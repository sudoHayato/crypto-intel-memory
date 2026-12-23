# Playbook de Perps — Manual da Mesa

**Versão:** 1.8 · **Data:** 2026-12-23
**Dono:** Chief Analyst (curadoria) · **Leitores:** todos os especialistas, antes de validar qualquer setup.
**Âmbito:** perps na Hyperliquid (BTC, ETH, SOL, HYPE e maiores movers). Documento vivo: cresce com cada post-mortem de `playbooks/trade-journal.md`.

> Privacidade: este ficheiro contém apenas metodologia. Sem nomes externos, sem conteúdo de comunidades externas, sem endereços de carteira.

---

## 1. Estrutura & Tendência

**Regra 1.1 — Classificar o tipo de trade antes de tudo.**
Antes de avaliar entrada, stop e alvos, classificar o setup face à tendência em 1W / 1D / 4H:
- **A favor da tendência (core):** elegível como call standard se cumprir probabilidade ≥ 55–60% e R:R líquido ≥ 1,5 (T1) / ≥ 2,5 (T2).
- **Bounce contra-tendência (tático):** tratado como tático / alto risco. Tamanho reduzido, confirmação mais exigente, e nunca apresentado como call standard.

**Regra 1.2 — Nunca confundir bounce com reversão de bias.**
Um bounce local (ex.: recuperação de um VAL após sweep) não altera o bias HTF enquanto a estrutura superior (máximos/mínimos descendentes em 1D/4H) não quebrar. Gerir bounces com alvos mais próximos e saídas disciplinadas.

**Regra 1.3 — O contexto de fluxo pesa na probabilidade.**
CVD fortemente vendedor na queda, OI a subir com contas long a aumentar e majors posicionados contra o long reduzem a probabilidade de um long contra-tendência. Registar estes fatores na estimativa de probabilidade.

---

## 2. Padrão "2 Shots" em Contra-Tendência (VAL + Golden Pocket)

**Contexto:** o preço recupera um VAL local após um sweep, mas o bias HTF continua bearish. Em vez de uma única entrada, divide-se o risco em dois tiros.

**Regra 2.1 — 1.º tiro (tentativa no VAL):**
- Tamanho pequeno (risco mínimo em $).
- Entrada numa reação no VAL local.
- Invalidação curta abaixo do mínimo local / do VAL.
- Reconhecer que um stop muito curto (< 1× ATR 1h) é vulnerável a pavios, sobretudo antes de eventos macro. Compensa-se com tamanho reduzido.

**Regra 2.2 — 2.º tiro (rede de segurança no Golden Pocket):**
- Ordens limite escalonadas no Golden Pocket inferior (0.618–0.65) da perna relevante.
- Stop estrutural além do 0.786 e além do cluster de liquidação relevante (ver secção 3).
- Alvos: T1 na zona de resistência/Golden Pocket superior (parcial 50% + BE), T2 no POC / resistência superior.

**Regra 2.3 — Confirmação de força no 2.º tiro.**
Depois de um sweep no Golden Pocket, a força confirma-se pela **recuperação do VAL** (fecho de volta acima do VAL). Sem reação e sem recuperação do VAL, alertar para gestão antes do stop em vez de esperar passivamente.

**Regra 2.4 — Etiqueta.**
O padrão "2 Shots" é **contra-tendência / tático / alto risco**. Regista-se e acompanha-se, mas não conta como call standard do filtro de 55–60%.

**Regra 2.5 — A divisão de risco absorve o stop-out precoce.** *(v1.1, trade #001)*
O 1.º tiro (VAL) pode ser stopado; isso não invalida a ideia se o nível estrutural mais profundo (Golden Pocket) ainda não foi testado. Condições para que a divisão funcione:
- 1.º tiro com risco mínimo, de modo que o seu stop-out seja absorvível pelo 2.º tiro.
- 2.º tiro num nível estrutural mais profundo, com stop estrutural além da liquidez (regras 3.1–3.2).
- Ordens escalonadas do 2.º tiro que não forem executadas são canceladas quando a posição fecha (regra 6.6).
No trade #001, o 1.º tiro perdeu −1,07 $ líquidos; o 2.º tiro no Golden Pocket ganhou +3,10 $ líquidos e o conjunto fechou em +2,03 $ líquidos.

---

## 3. Colocação de Stops vs Clusters de Liquidação

**Regra 3.1 — Nunca colocar o stop imediatamente acima/abaixo de um Golden Pocket** nem dentro de clusters óbvios de liquidação de longs/shorts. Um stop logo acima do GP tende a ser varrido antes do bounce.

**Regra 3.2 — Stop estrutural além da liquidez.**
O stop tem de ficar além do cluster de liquidação relevante e além do 0.786, tipicamente a **≥ 2× ATR 1h** da entrada.

**Regra 3.3 — Coerência stop/tese.**
O stop fica além do nível que a tese diz que aguenta. Um stop que contradiz a tese é um erro de parâmetro: corrigir e reavaliar, não ignorar.

**Regra 3.4 — Stops largos exigem entrada melhor.**
Se o stop estrutural correto afasta demasiado o R:R, a solução é esperar melhor entrada ou confirmação — não encurtar o stop para dentro do ruído.

---

## 4. Confluência Perps (Hyperliquid)

**Regra 4.1 — Cruzar antes de aprovar limites cegos:**
- **Funding:** negativo favorece squeeze de shorts num long; positivo após recuperação pode indicar longs a entrar tarde.
- **OI:** subida de OI durante a queda, com contas long a aumentar, é combustível para sweep de longs.
- **CVD:** fluxo agressor comprador/vendedor na vela relevante.
- **Liquidez real do book (`l2Book`):** onde estão os bids/asks maiores e onde o book é fino.
- **Clusters de liquidação:** ímanes acima e abaixo do preço.

**Regra 4.2 — Entrada limite cega contra a tendência é a opção de menor qualidade.** Preferir gatilho de sweep + reclaim confirmado (ex.: fecho 15m/1h de volta acima do nível varrido).

**Regra 4.3 — Confirmação também tem custo.** Esperar confirmação melhora a probabilidade mas piora a entrada e o R:R. Calcular o R:R da entrada confirmada antes de a propor.

---

## 5. Risco Macro & Sessões

**Regra 5.1 — Dias de eventos macro** (CPI, FOMC, BoJ, quad witching, dados dos EUA 13:30–16:00 Lisboa):
- Evitar limites cegos pesados.
- Reduzir tamanho e/ou escalonar entradas.
- Desconfiar de stops curtos antes da publicação dos dados.

**Regra 5.2 — Registar o calendário macro** na validação de qualquer setup com janela intradiária.

---

### Filtros Intermarket — Regime Macro & Força Relativa

**5.A — Filtro de regime USDT.D (compressão & breakout, 4H / 1W)**
- Usar a dominância do Tether (`USDT.D`) em 4H e 1W como medidor inverso de liquidez e volatilidade macro para perps.
- Compressão apertada / triângulo simétrico em `USDT.D` = expansão de volatilidade iminente. Antes da resolução: evitar exposição sobredimensionada e stops ultra-apertados; deixar o breakout confirmar a direção macro.
- **`USDT.D` rompe para CIMA** = regime risk-off / risco de cascata no BTC → cortar ou proteger longs, não apanhar facas a cair.
- **`USDT.D` rompe para BAIXO** (sobretudo após rejeições com pavio superior no semanal e RSI semanal elevado) = regime risk-on / liquidez a rodar de volta para BTC e alts.

**5.B — Filtro de breakout ETH/BTC & rotação para alts (1W)**
- Acompanhar `ETH/BTC` no semanal para breakouts de linhas de tendência multi-ano / estrutura.
- Se `ETH/BTC` rompe para cima **E** o BTC estabiliza (deixa de implodir / comprime de forma construtiva): preferir longs em ETH e alts com força relativa face a BTC, e escalar saídas (parcial no T1 + runner para o T2) em vez de fechar 100% cedo.
- **Regra de override:** força relativa em `ETH/BTC` NÃO imuniza as alts. Se `USDT.D` rompe forte para cima e o BTC entra em cascata, o risk-off macro prevalece sobre a rotação.

## 6. Gestão de Posição & Sizing

**Regra 6.1 — Risco definido antes de entrar**, em $ e em R, por tiro e no total.
**Regra 6.2 — Parcial de 50% em T1 + mover stop para breakeven;** restantes 50% até T2 ou invalidação.
**Regra 6.3 — Nunca perseguir o preço** depois de passar o nível ideal. Se o nível não for atingido e o preço recuperar antes, não entrar a mercado tarde.
**Regra 6.4 — Tiros táticos com risco mínimo;** o risco total de uma ideia contra-tendência deve ser inferior ao de uma call core.

**Regra 6.5 — Realização de lucro em bounces contra-tendência.** *(v1.1, trade #001)*
Enquanto a estrutura HTF continuar bearish (preço abaixo do VAH macro, POC macro por cima como resistência), tratar o bounce como trade de monetização, não de swing:
- Aproveitar impulsos verticais de LTF (ex.: 5m) para realizar lucro de forma proativa, total ou parcial, em vez de casar com o alvo de swing completo.
- Reforçar esta disciplina antes de janelas agendadas de volatilidade macro dos EUA (15:00/16:00 Lisboa): um impulso antes dos dados pode reverter logo a seguir.
- Se não se fecha, pelo menos proteger o ganho com o stop acima de um nível local relevante (ex.: VAL), garantindo resultado igual ou superior ao breakeven.

**Regra 6.6 — Higiene pós-saída.** *(v1.1, trade #001)*
Depois de fechar uma posição (TP, SL ou manual), verificar sempre na venue que **não ficam ordens limite escalonadas órfãs** da mesma ideia. Uma ordem órfã pode abrir uma nova posição sem gestão. Registar "0 ordens órfãs" no post-mortem.

### Gestão de lucros — Regra 50/50

**Regra 6.7 — Divisão de lucros realizados 50/50 (compounding + acumulação de HYPE).** *(v1.2)*
- Acima da banca base de trading, os lucros líquidos realizados vão-se acumulando até formarem blocos práticos (dimensão suficiente para evitar fricção e taxas em compras minúsculas).
- Cada bloco atingido é dividido **50/50**:
  - **50% permanece na banca de trading:** compounding, que faz crescer o tamanho das posições de forma controlada, e almofada de drawdown face a sequências de stops.
  - **50% é convertido em HYPE spot e colocado em staking nativo:** DCA disciplinado com lucros realizados, yield diário com auto-compound e progressão para os patamares de desconto nas fees de perps/spot, a começar em >10 HYPE = 5%.
- A banca base nunca é usada para a conversão em HYPE; só o lucro realizado acima dela entra na divisão.
- Após a divisão, registar no post-mortem que o bloco foi distribuído (sem valores pessoais).

### Realização & estrutura de TP *(v1.4)*

**Regra 6.8 — Dias de liquidez fina (fins de semana, feriados, sessões mortas): parcial a ~+1R.** Não esperar o T1 exato; realizar parte a ~+1R e mover o SL para BE. *(trade #002)*

**Regra 6.9 — Definir a estrutura de TP na entrada.** Parcial (T1) + runner (T2) e a passagem do SL para BE ficam decididos e colocados com a entrada, não negociados a meio do trade. T1 abaixo da resistência, não em cima dela. *(trades #002, #003)*

**Regra 6.10 — Entradas por limite no retest em vez de perseguir.** Perseguir destrói o R:R; se o retest não vier, o trade não é feito. *(trade #003)*

**Regra 6.11 — Disciplina multi-timeframe (macro vs scalp intraday).** Uma divergência de osciladores 1D/1W (RSI/momentum) ou uma inflexão de índices macro (DXY, dominância de stablecoins) nunca invalida uma estrutura de scalp intraday limpa — e um scalp intraday nunca se transforma num hold macro. Cada setup é gerido no seu timeframe: realizar nos alvos intraday planeados e só inverter o bias direcional com quebra estrutural confirmada, nunca com leituras precoces de osciladores.

**Regra 6.12 — Separação estrita: perps vs pools/spot/colateral.** Pools LP, spot e colateral Aave são longo prazo; perps são exclusivamente para lucro de curto/médio prazo. Nunca rejeitar, filtrar ou justificar um trade de perps (long ou short) com base em exposição spot, LP ou Aave — cada setup de perps é avaliado apenas pelos seus próprios dados de mercado.

**Regra 6.13 — Ímanes de liquidez HTF e stress-test.** POCs nus semanais/mensais e estruturas descendentes de sweep servem de roteiro macro para stress-testar a saúde do colateral DeFi e planear a gestão de risco. As entradas intraday continuam a ser executadas estritamente por estrutura local, volume, funding e níveis de invalidação definidos.

**Regra 6.14 — Execução decisiva da mesa.** Cada call apresenta uma única recomendação fundamentada em dados, com entrada, stop-loss, take-profit e sizing de risco explícitos — nunca um menu de opções em aberto.

**Regra 6.15 — Invalidação cross-asset e ordens limite pendentes.** Qualquer limite pendente cuja tese dependa de outro ativo não romper um nível-chave (ex.: short em ETH invalidado por BTC > 46k) é cancelado proativamente quando o preço se aproxima do gatilho, ou automaticamente no gatilho. Nunca deixar um limite contra o momentum a descansar dentro de um impulso de breakout. (Origem: #005)

**Regra 6.16 — Empilhamento direcional correlacionado.** Evitar combinar um short ativo com um short limite correlacionado pendente quando um único breakout macro/BTC invalida ambos ao mesmo tempo. Setups correlacionados contam como um único orçamento de risco; cancelar entradas secundárias pendentes antes de o líder quebrar estrutura. (Origem: #004, #005)

**Regra 6.17 — Zero bias de ancoragem em posição aberta.** Avaliar sempre qualquer setup contrário ao trade aberto de raiz, como se estivéssemos 100% flat. Nunca usar uma posição aberta como desculpa para descartar um setup oposto mais limpo; se o setup contrário tiver melhor estrutura/R:R, fechar ou virar.

**Regra 6.18 — Respeitar entradas na base com invalidação curta.** Não matar uma entrada limpa em base/higher-low com stop curto e R:R forte só por existir uma resistência local acima — esperar por "confirmação" cara depois do breakout destrói o R:R e deixa-nos presos do lado errado do impulso.

**Regra 6.19 — Reteste de oferta/FVG vs pausas de bid em LTF (não passar shorts cedo demais).** Não rejeitar um short limpo no reteste de oferta/FVG com invalidação curta (< 1%) só porque as velas de LTF pausam em bids locais. Pausas logo abaixo de resistência/oferta são frequentemente distribuição e acumulação de liquidez antes de um long squeeze, não força compradora confirmada.

**Regra 6.20 — Precisão na entrada no extremo & trailing stop cedo.** Entrar no extremo do sweep ou do reteste de oferta com invalidação curta (~0,5%–1%) permite mover o stop para lucro (trailing) mal a estrutura quebra, mantendo alvos realistas na origem do impulso / bolsa de liquidez da procura, em vez de segurar à espera de um colapso total da tendência.

**Regra 6.21 — Gestão do flush de long squeeze em zonas de procura.** Em long squeezes macro ou pós-impulso, esperar V-reversals bruscos assim que os stops de longs alavancados são varridos até à zona de procura. Tirar parcial e mover o SL para breakeven no limite da zona de procura, em vez de perseguir continuação até ao fundo do flush.

---

## 7. Erros a Evitar (Checklist Pré-Trade)

- [ ] O trade está classificado (tendência core vs contra-tendência tático) e o bias HTF está identificado?
- [ ] A probabilidade estimada cumpre 55–60%? Se não, está marcado como tático / alto risco?
- [ ] O stop está além da estrutura, do 0.786 e dos clusters de liquidação (≥ 2× ATR 1h quando aplicável), e não colado a um Golden Pocket?
- [ ] Funding, OI, CVD e liquidez do book foram cruzados, e há evento macro na janela?
- [ ] Risco em $ / R definido, T1 com parcial 50% + BE, R:R líquido ≥ 1,5 (T1) e ≥ 2,5 (T2), e a entrada não está a perseguir o preço?
- [ ] Se for bounce contra-tendência: há plano de realização proativa em impulsos de LTF e antes de janelas macro (regra 6.5)?
- [ ] Há limites pendentes com invalidação noutro ativo ou ideias correlacionadas na mesma direção? Gatilho de cancelamento definido e risco combinado (regras 6.15, 6.16)?

**Checklist Pós-Saída**

- [ ] Posição fechada e todas as ordens limite escalonadas da ideia canceladas (0 ordens órfãs, regra 6.6)?
- [ ] Post-mortem registado em `playbooks/trade-journal.md` com resultado em $ e em R?
- [ ] Os lucros líquidos realizados ultrapassaram o próximo bloco de divisão para a varredura 50/50 banca/HYPE em staking (regra 6.7)?

---

## Histórico de Versões

| Versão | Data | Alteração | Origem |
|---|---|---|---|
| 1.0 | 2026-12-18 | Criação do playbook com regras iniciais de estrutura, padrão "2 Shots", stops vs clusters, confluência perps, macro, sizing e checklist. | Setup BTC Long contra-tendência (ver `trade-journal.md` #001) |
| 1.1 | 2026-12-18 | Novas regras 2.5 (divisão de risco "2 Shots" absorve o stop-out precoce), 6.5 (realização de lucro em bounces contra-tendência, sobretudo antes de janelas macro) e 6.6 (higiene pós-saída: 0 ordens órfãs); checklist pós-saída. | Post-mortem final do trade #001 (BTC Long "2 Shots", fechado WIN) |
| 1.2 | 2026-12-18 | Nova regra 6.7 (gestão de lucros — divisão 50/50 entre compounding da banca e HYPE em staking nativo); verificação do bloco de divisão na checklist pós-saída. | Aprovação da regra de distribuição de lucros pela mesa |
| 1.3 | 2026-12-20 | Novos filtros intermarket 5.A (regime USDT.D: compressão & breakout 4H/1W) e 5.B (breakout ETH/BTC 1W e rotação para alts, com override macro risk-off). | Revisão macro intermarket da mesa |
| 1.4 | 2026-12-20 | Novas regras 6.8 (parcial a ~+1R em dias de liquidez fina), 6.9 (estrutura de TP/runner definida na entrada; T1 abaixo da resistência) e 6.10 (entradas por limite no retest em vez de perseguir). | Post-mortems dos trades #002 (BTC Long) e #003 (ETH Long) |
| 1.5 | 2026-12-22 | Novas regras 6.11 (disciplina multi-timeframe: macro vs scalp intraday), 6.12 (delta-hedge tático da exposição DeFi/spot e abate de dívida), 6.13 (ímanes de liquidez HTF/POCs para stress-test do colateral) e 6.14 (execução decisiva: uma call com entrada/SL/TP/sizing). | Síntese de princípios de mesa/hedge |
| 1.6 | 2026-12-22 | Novas regras 6.15 (invalidação cross-asset: cancelar limites pendentes antes/no gatilho) e 6.16 (empilhamento direcional correlacionado = um único orçamento de risco); item na checklist pré-trade. | Post-mortems dos trades #004 (BTC Short) e #005 (ETH Short) |
| 1.7 | 2026-12-22 | Regra 6.12 reescrita (separação estrita perps vs pools LP/spot/colateral, substitui o delta-hedge tático); novas regras 6.17 (zero bias de ancoragem em posição aberta) e 6.18 (respeitar entradas na base com invalidação curta). | Correções da mesa e revisão de um setup long rejeitado |
| 1.8 | 2026-12-23 | Novas regras 6.19 (reteste de oferta/FVG vs pausas de bid em LTF), 6.20 (entrada no extremo & trailing stop cedo) e 6.21 (gestão do flush de long squeeze em zonas de procura). | Revisão de setups short (BTC e XRP) |
