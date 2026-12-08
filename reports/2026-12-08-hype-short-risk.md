# Risk & Verification — HYPE SHORT (perps, HL Smart Money, ideia de 08-dez) — 2026-12-08 (09:40–09:55 Lisboa, UTC+0)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Smart money = fonte de ideias, não cópia. Default = KILL.

## Veredicto: REJEITAR (seguir o short a mercado ~59,4) | convicção do auditor 75%

(75% é juízo do auditor, não probabilidade estatística.)

**Motivo em 5 linhas**
1. **Não é hedge, mas também não é tese: é um flip táctico.** O short de 10 000 HYPE ($593k) é 51% do nocional bruto da wallet e 79% do nocional short; só 20,7% está coberto por HYPE em staking (2 068,95 HYPE ≈ $123k). Delta líquido de HYPE = −7 931. O book long que fazia dele "possível hedge" a 03-dez (HYPE long 20 000, ZEC long) **já não existe**: a wallet virou de lado 6 vezes em 7 dias.
2. **Rotação confirmada e com perdas.** Nos últimos 7 dias: 7 posições HYPE (S→L→S→L→S→L→S), 3 971 fills, hold médio 16,0 h (mediana 9,9 h), PnL realizado HYPE **−$82,95k** (1 vitória em 6 fechos), mais −$19,1k em aberto agora. Esta posição tem 8 h 55 min, foi aberta 6 h depois de fechar um long com perda de $16,4k e já está 3,3% contra.
3. **Entrada passou e o stop utilizável não dá R:R.** Preço 59,40 vs entrada 57,46 (+3,3% contra). A mercado, com stop estrutural 63,55: R:R líquido (HL) 0,47 / 1,07 / 1,55 / 2,24 para 57,2 / 54,6 / 52,5 / 49,5. Só ≥1,5 com stop curto 60,55 (2,0% = 1,5× ATR 1h, 0,62× ATR 4h, 0,21× ATR 1d), que na amostra mecânica de 200 d é parado em 62% dos casos em 72 h (EV −0,05R).
4. **Combustível de squeeze acima, não abaixo:** shorts a liquidar em +5% ≈ $184M (cluster $142,7M em 62,04) vs longs a liquidar em −5% ≈ $10M (18:1). Fed (qua 19:00, ~33 h) e CPI (qui 13:30, ~52 h) ficam dentro do hold; beta HYPE/BTC 0,6–1,0, e um ressalto do BTC de +5% leva o HYPE a 61,6–62,2, por cima do stop curto.
5. **Catalisadores não ajudam o short:** buybacks do Assistance Fund (≈$86M/30 d, 11,9× as claims reais), team unlock de dez praticamente nulo (≈60 000 HYPE, não 9,92M; próximo 6-jan-2027, fora do hold), Fidelity S-1 (5-dez). Sem funding a favor (piso, +10%/ano): short não é pago por lotação.

**A favor do short (25%):** tendência 1D/1W descendente (preço < SMA20 1D 62,84 e SMA50 71,65; −39% do ATH 97,96); fraqueza relativa (BTC +7,2% e HYPE −3,5% em 48 h); top-100 contas HL net short (63 vs 37 contas, valor 0,91 long:short); escada de sell-triggers abaixo; funding HL +10%/ano recebido pelo short.

**Owners:** Risk & Verification = veredicto de risco (feito). Technical Chart Analyst = níveis/gatilho (relatório `reports/2026-12-08-hype-validacao-tecnica.md`: "short agora 20%", plano condicional 61,0–61,9, stop 63,90 — consistente com este). Hyperliquid Smart Money = monitorização da wallet 0xbbcb…6f30. Chief Analyst = decisão final, ledger e apresentação ao utilizador (sugestão: **morto como formulado**; só reentra como ideia nova pelas condições abaixo).

## 1. Alegações vs verificado

| Alegação | Estado | Dado |
|---|---|---|
| Wallet `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` short HYPE a 57,46, ~$589k | **CONFIRMADO** (0xArchive + API pública HL) | −10 000 HYPE, entrada 57,462, aberto 08-dez 00:56:17 UTC; 132 fills, todos a 57,462 (ordem passiva/maker, 0% crossed). Valor agora $593,7k (mark 59,373), UPnL −$19,11k, ROE −33%, cross 10x, margem $59,4k. |
| Preço ~58,95 (−2,6% vs entrada) | **ENVELHECEU** | Agora 59,34–59,40: HL mark 59,398 / mid 59,3985; 0xArchive mark 59,344–59,373; Lighter mark 59,346; Binance 59,36; OKX swap 59,323; CoinGecko 59,35. **+3,3% contra a wallet.** |
| 6 aberturas / 5 fechos em 7 d | **CONFIRMADO (e pior)** | Ver §3: 7 posições, 6 viragens de lado, hold médio 16 h. |
| HYPE −12,8% em 7 d | Direcção confirmada | CoinGecko 7d −13,9%; 14d −6,8%; 30d −23,0%. |
| Vol 24h $471M, OI ~$1,1B | **CONFIRMADO** | HL vol 24h $464,2M (0xArchive e API HL); OI 18,83M HYPE ≈ $1,12B. |
| "Elite consistente" | **PARCIAL** | HYPE: PnL realizado 45 d = +$23,7k (fees $5,7k) — **mas sem o short de 726 h (30-out→30-nov, +$394k) o resto é −$370k**; 7 d −$82,95k. Noutros mercados 7 d: ZEC +$67,7k, SOXL +$61,0k, ETH +$31,1k, ANT −$30,0k, BTC −$18,3k. |

## 2. Book líquido da wallet (tese vs hedge) — API pública HL (clearinghouseState, spotClearinghouseState, delegations, openOrders) + 0xArchive (get_account_positions HL e HIP-3, get_account_summary)

Conta em **portfolio margin** (PM ratio 0,0118): o risco de liquidação é remoto e a wallet **não precisa de stop** (liquidação não publicada: cross). Não é comparável com uma banca pequena.

| Mercado | Lado | Tamanho | Entrada | Nocional | UPnL | Alav. |
|---|---|---|---|---|---|---|
| HYPE (perp HL) | **short** | 10 000 | 57,462 | $593,3k | −$18,7k a −$19,1k | cross 10x |
| xyz:GOLD (HIP-3) | long | 110 | 3 555,85 | $415,9k | +$24,8k a +$25,1k | isolada 20x (liq. 2 874,7) |
| xyz:ANT (HIP-3) | short | 1 323,1 | 113,37 | $154,7k | −$4,5k | cross 10x |

- Nocional bruto $1,164M; líquido −$332k (short). **HYPE = 51% do bruto, 79% do nocional short.** Sem mais posições perp (flx/vntl/hyna/km/cash vazios; ZEC, ETH, BTC, SOXL todos a zero).
- **Spot / colateral:** USDC $3,27M (de que $2,85M "supplied", $0,45M em hold); HYPE spot 0,14; **HYPE delegado (staking) 2 068,95** em 1 validador (≈ $122,9k = **20,7% do short**; lockups expirados; levantável via unstake); outros tokens sem preço relevante. Equity de perp: core $284,4k (0xArchive; $284,7k API) + dex xyz $139,4k.
- **Delta HYPE líquido** = −10 000 + 2 069 = **−7 931 HYPE (−$471k)**. O staking cobre só 1/5 do short → **não é hedge de spot HYPE**; é direccional.
- **Hedge contra um book long?** Não hoje: sem HYPE long, sem ZEC, sem ETH. O único long é GOLD (descorrelacionado, isolado) — **o short não o cobre**. A leitura "possível hedge" do short ETH de 03-dez (book long HYPE 20 000 + ZEC) **caducou**: esse book foi desfeito.
- **Ordens abertas (frontendOpenOrders): escada de bids de HYPE = 6 × 5 000 = 30 000 HYPE a 49,453 / 49,94 / 50,45 / 50,96 / 51,48 / 52,01** (~$1,5M, 3× o short; cinco delas desde 25-nov; a de 49,453 foi posta a 07-dez 23:55, ~1 h antes do short). Mais bids antigos de ETH (600 a 917, 300 a 947,5, 400 a 915), BTC (20 a 39 333) e ZEC (360 a 571,23), e asks de ZEC (270 a 1 111; 287 a 1 044) sem posição. Leitura: **dip-buyer estrutural** — o short é um fade táctico do ressalto cujo "alvo" é a própria escada de compra (49,5–52,0); se a escada enchesse, a wallet ficava long ~20 000 HYPE. Isto não é um short de convicção para meses; e **sem stop**.
- Funding no short: cum_funding desde a abertura −$53,2 (recebido).

## 3. Rotação em HYPE — fills da API pública HL (userFillsByTime, 45 d: 12 860 fills, 7 641 em HYPE) e 0xArchive (get_account_position_changes / get_account_positions_history, verificação cruzada: fills a 59,88 de 07-dez 15:07 coincidem)

| Posição HYPE | Lado | Hold | Fills | Máx. tam. | PnL realizado |
|---|---|---|---|---|---|
| 29-out 14:56 → 21:16 | short | 6,3 h | 358 | 20 000 | −$233,2k |
| 29-out 21:17 → 30-out 00:11 | long | 2,9 h | 427 | 10 000 | −$54,6k |
| 30-out 18:19 → 30-nov 00:12 | short | **725,9 h** | 2 885 | 15 689 | **+$394,4k** |
| 01-dez 20:07 → 03-dez 15:51 | short | 43,7 h | 640 | 10 000 | +$31,8k |
| 03-dez 16:02 → 04-dez 18:30 | long | 26,5 h | 1 052 | 20 000 | −$56,9k (flip) |
| 04-dez 18:30 → 23:11 | short | 4,7 h | 605 | 11 000 | +$0,3k |
| 04-dez 23:11 → 05-dez 01:09 | long | 2,0 h | 958 | 20 000 | −$29,5k |
| 05-dez 02:22 → 17:23 | short | 15,0 h | 281 | 10 000 | −$12,2k |
| 07-dez 15:07 → 19:01 | long | 3,9 h | 303 | 10 000 | −$16,4k |
| **08-dez 00:56 → agora** | **short** | **8,9 h** | 132 | 10 000 | UPnL −$19,1k |

- Últimos 7 d: **7 posições, 6 viragens de lado, 3 971 fills (≈435/24 h), hold médio 16,0 h, mediana 9,9 h; PnL realizado −$82,95k (fees $2,3k)**; 1 vitória clara em 6 fechos. 14 d: −$26,9k. 30 d: +$216,5k (todo do short de 726 h). 45 d: +$23,7k bruto.
- **Esta posição é nova** (8 h 55 min) e foi aberta 5 h 55 min depois de fechar o long de 07-dez (−$16,4k): re-short após stop-out/flip, não convicção longa. A wallet **consegue** aguentar um short durante semanas (726 h) mas só quando a tendência ajuda; o padrão recente (depois do pico de 30-nov) é flip-flop em horas.
- Entradas todas passivas (maker): a wallet entra com limit orders a preço fixo (57,462 em 132 fills). Para um seguidor, "copiar" a 59,4 é entrar 3,3% pior que ela, sem a sua tolerância a perdas.

## 4. Preço, volatilidade e momentum (API pública HL candleSnapshot; 0xArchive e Binance/OKX como confirmação)

- Range 24h (dia UTC) 57,327–59,678; 7 d 54,592–68,14; 14 d 54,592–72,13; 30 d 54,592–76,69. Preço a ~35% do range de 7 d.
- **ATR14:** 1 h **0,77 (1,30%)**; 4 h **1,91 (3,22%)** [OKX, Technical: 2,46]; 1 D **5,50 (9,26%)**. RSI14: 1 h 51,1, 4 h 44,6, 1 D 40,0. SMA20 1D 62,84; SMA50 71,65.
- Estrutura: máximos decrescentes 67,01 (03-dez) → 66,07 → 63,33 (06-dez) → 63,39 (07-dez); mínimos 54,59 (05-dez), 57,16 (07-dez 20:00), 57,33 (08-dez 01:00). Ressalto de +3,6% desde 57,33; high do dia 59,68 (06:00). Resistências: 59,68–59,80 (VWAP/EMA50 1H), 60,49 (high 07-dez 15:00), 61,0–62,1 (Fib + cluster), 62,84 (SMA20 1D), 63,40.
- **CVD HL (0xArchive, 1 h):** −$57,7M acumulado desde 07-dez 09:00 (venda taker), mas desde 08-dez 00:00 só −$3,3M líquido: o ressalto não foi alimentado por compra taker nem a venda aguenta; neutro.

## 5. Liquidez (0xArchive prioritário; livros HL/Lighter da API pública; CoinGecko para spot)

| | HL | Lighter (market 24) |
|---|---|---|
| Spread | 0,17 bp (0xArchive L2) | 1,4 bp |
| Slippage entrada short $50k / $100k / $250k | **2,7 / 3,7 / 5,8 bp** (venda) | **2,0 / 2,6 / 4,2 bp** |
| Slippage saída (compra) $50k / $100k / $250k | 2,4 / 3,0 / 6,0 bp | 1,9 / 2,6 / 4,3 bp |
| Profundidade ±0,5% (ask / bid) | $2,42M / $1,80M | $2,86M / $2,45M |
| OI | 18,83M HYPE ≈ $1,12B (0xArchive) | $20,0M total (~$9,7M/lado, 0xArchive) |
| Vol 24h | $464M (0xArchive) | $43,8M |
| Taker/maker | 0,045%/0,015% (tier base) | **0% / 0%** |

- O livro L2 do 0xArchive só devolve 20 níveis (±0,05% do mid): a slippage dele é limite inferior; usei o livro HL agregado (nSigFigs=4, ±0,3%) para os números acima. Liquidez **boa** nas duas venues; Lighter com OI pequeno (1/55 da HL) mas livro profundo.
- **CoinGecko (spot):** preço $59,35; mcap $14,10B; FDV $56,36B (FDV/mcap 4,0×); circulante 237,6M / total 949,7M; vol 24h agregado $924M (Tapbit $459M — suspeito de inflacionado, descontar; HL spot $72,6M; WEEX $47,2M; Binance $41,4M; Coinbase $41,3M; Bybit $36,5M; OKX $27,9M); spreads 0,01–0,04%. ATH $97,96 a 23-set-2026 (−39%). Preço de spot alinhado com perp (Binance 59,36; OKX swap 59,323): sem basis relevante.

## 6. Funding, OI, lotação, liquidações e triggers

- **Funding HL (API pública + 0xArchive):** agora +0,0000125/h (**+10,95%/ano**, = base/piso); média 24 h +6,9%/ano, 3 d +9,3%, 7 d **+10,8%**, 14 d +9,7%; 11 horas negativas em 168 (mín. −0,0000969/h); último balde 4 h do 0xArchive ≈ 0 a ligeiramente negativo (prémio −0,036/−0,044%). Short **recebe** ~$7,4/h (≈ 0,06% em 48 h). **Lighter:** +0,0000115/h (≈ +10%/ano; diário 12-01…12-07: +0,0000089 a +0,000012/h). Outros: Binance +4,65e-5/8 h, Bybit −6,2e-5/8 h, OKX −4,7e-5/8 h. **Piso na HL, misto fora → não mede lotação nem dá edge.**
- **OI HL (0xArchive, diário):** 19,17M HYPE (01-dez) → 18,65M (03-dez) → 18,42M (04-dez) → 18,98M (06-dez) → 18,83M agora (−1,8% em 7 d com o preço −14%; USD one-side $661M→$556M). Sem flush de OI. **Lighter** $10,3M→$9,7M por lado (−5,9%).
- **Posições HL (0xArchive get_market_positions_summary):** 12 599 longs vs 5 800 shorts (2,17:1 contas), **valor igual $558,7M cada lado**; entrada média long 59,92 (−0,9%) vs short **64,03** (shorts +7,3% em lucro); top-10 = 43,5% do valor long vs 26,4% do short; **top-100: 37 long / 63 short, valor 0,91 long:short** (ligeiramente short). OKX rácio de contas long/short 2,8 (retalho long). Shorts não estão lotados.
- **Liquidações 24 h (0xArchive):** $1,65M (longs $1,650M; shorts $25). Sem cascata.
- **Mapa de liquidação projectado HL (0xArchive, 09:38, mid 59,373):** acima: 60,26 $28,1M; 60,86 $3,6M; 61,45 $9,6M; **62,04 $142,7M (245 contas)**; 62,64 $19,4M; 63,23 $6,0M → **≈ $184M até +5%**. Abaixo: 56,70 $8,4M; 57,29 $1,5M; … → **≈ $10M até −5%**; depois 56,11 $31,5M, 53,14 $52,8M, 52,55 $97,0M, 51,95 $49,7M. Razão 18:1 a favor de um squeeze para cima nos próximos 5%; o payoff assimétrico do mapa desfavorece o short ao preço actual, e a zona 62,0 é onde o short é melhor (e onde o stop do Technical, 63,90, fica acima do cluster).
- **Mapa de triggers HL (0xArchive, ±12%):** compra (stops de shorts/TP de longs) 18,1k HYPE (~$1,07M), ~1,4–1,9k HYPE (~$85–115k) por balde acima do preço → pouco; venda (stops de longs/TP de shorts) 82,2k HYPE (~$4,9M), com clusters em 57,5 (11,8k HYPE ≈ $0,68M), 56,9 (10,6k), 55,7 (9,5k) e 54,0–54,5 (19,6k) → a escada de TP/stops abaixo é o que sustenta T1/T2, mas é fina frente a $1,1B de OI.

## 7. R:R líquido

**Custos:** taker HL 0,045%×2 (tier base; a wallet tem 0,034%/0,0102% — não aplicável) + slippage $100k 3,7 bp×2 + overshoot de stop 0,15% (=$0,089). Lighter: 0 fee, slippage 2,6 bp×2. Funding recebido (+$0,036 em 48 h) reportado à parte (efeito +0,06 a +0,2R, ignorado no valor base).

**Cenário A — a mercado 59,37, stop curto 60,55** (acima do high de 07-dez 15:00): risco 1,18 (2,0%) = **1,5× ATR 1h / 0,62× ATR 4h / 0,21× ATR 1D**.
| Alvo | Dist. | R:R bruto | **R:R líq. HL** (c/ funding 48 h) | R:R líq. Lighter | Break-even win |
|---|---|---|---|---|---|
| T1 57,2 | 2,17 | 1,84 | **1,52** (1,58) | 1,65 | 40% |
| T2 54,6 | 4,77 | 4,04 | 3,42 | 3,65 | 23% |
| T3 52,5 | 6,87 | 5,82 | 4,96 | 5,26 | 17% |
| T4 49,5 | 9,87 | 8,36 | 7,15 | 7,57 | 12% |
→ passa 1,5 no papel, mas **o stop é ruído**: 2,0% ≈ 1,5× ATR 1h e 0,62× ATR 4h; P(preço tocar +2% em 24/48/72 h) = 57/69/75% (200 d) e há buy-triggers e o magnet de $28M a 60,26.

**Cenário B — a mercado 59,37, stop estrutural 63,55** (acima do high 63,39 e da SMA20 1D 62,84): risco 4,18 (7,0%) = 5,4× ATR 1h / 2,19× ATR 4h / 0,76× ATR 1D.
| Alvo | R:R bruto | **R:R líq. HL** | Lighter | Break-even win |
|---|---|---|---|---|
| T1 57,2 | 0,52 | **0,47** | 0,50 | 68% |
| T2 54,6 | 1,14 | **1,07** | 1,10 | 48% |
| T3 52,5 | 1,64 | **1,55** | 1,59 | 39% |
| T4 49,5 | 2,36 | **2,24** | 2,29 | 31% |
(Com o stop 63,90 do Technical: 0,48 / 0,76 / 1,05 brutos para 57,2 / 55,9 / 54,6 — igual.) → só ≥1,5 em T3 (−11,6%), que na amostra mecânica é atingido em 10% (200 d) / 17% (60 d) / 33% (30 d) das entradas em 72 h antes do stop vs break-even 39%.

**Cenário C — retest 62,0, stop 63,6** (risco 1,60 = 0,84× ATR 4h): R:R líq. HL 2,62 / 4,07 / 5,24 / 6,91; Lighter 2,76 / 4,27 / 5,49 / 7,23. Com stop 63,90 e entrada 61,5: 1,62 / 2,12 / 2,62 (para 57,2 / 55,9 / 54,6). **Só existe se o preço lá chegar** (P(high ≥ +4,4%) em 24/48/72 h = 27/41/49%, 200 d; 24/37/43% últimos 60 d) e tem de ser depois dos eventos.

**Amostra mecânica** (entradas short horárias, 4 800 velas 1h HL, 22-mai→08-dez, stop primeiro em barra ambígua, custos acima; tendência viesada: HYPE −39% do ATH; sobreposta; indicativa):
| Stop / alvo (72 h) | 200 d: win / stop / EV | 60 d: EV | 30 d: EV |
|---|---|---|---|
| 2,0% / 3,7% (R:R 1,53) | 37% / 62% / **−0,05R** | +0,20R | +0,14R |
| 2,0% / 8,0% | 13% / 73% / −0,12R | +0,26R | +0,21R |
| 7,0% / 11,6% (1,56) | 10% / 28% / 0,00R | +0,22R | +0,24R |
| 7,0% / 16,6% (2,25) | 4% / 28% / −0,01R | +0,19R | +0,17R |
→ Sem edge mecânico fora do regime de tendência dos últimos 60 d; **a mercado o short não tem vantagem demonstrável.**

## 8. Risco de evento e beta ao BTC

- **Fed qua 09-dez 19:00 (~33 h 10 min) e CPI qui 10-dez 13:30 (~51 h 40 min)** (Lisboa), ambos dentro do hold de qualquer alvo ≥ T1. Um stop por fecho diário não protege de pavios de evento (ATR 1D 5,5 = 9,3%).
- **Beta HYPE/BTC (retornos log, velas HL):** 30 d 1H β 0,95 (corr 0,71); 4H β 1,01 (0,72); 1D (90 d) β 0,60 (0,46); 7 d 1H β 0,76 (0,66); 48 h β 0,62 (0,55). Capturas diárias (90 d): em dias de BTC<0 HYPE faz 0,77× a variação do BTC; em dias de BTC>0, 0,84×. Technical (OKX): corr 0,66–0,72, β ≈ 0,7–0,8.
- Contexto: BTC 47,8k (HL/Binance 47 824–47 829), ressalto com mínimos mais altos, F&G ~7, e **rejeitei esta manhã o short de BTC**. Em 48 h: BTC +7,2% (44 628→47 829) vs HYPE −3,5% (61,49→59,35) → fraqueza relativa (a favor do short) — mas um ressalto do BTC de +5% (β 0,8–1,0) leva o HYPE a ~61,6–62,2, por cima do stop curto e dentro do cluster $142,7M; o que o short precisa é do mesmo ressalto para entrar melhor, não de entrar antes dele.

## 9. Catalisadores HYPE (imprensa; **não verificados na fonte**, só contexto)

- **Unlock de equipa:** o cliff de 06-dez (9,92M HYPE no calendário) não se materializou: Hyperliquid Labs terá preparado só ~60 000 HYPE (≈ $3,5M); próximo tranche de 9,92M a **06-jan-2027** (fora do hold). Claims históricas = 1,4–17,6% do calendário (6-nov: 180 000). Não há catalisador de oferta a favor do short nos próximos dias.
- **Assistance Fund (buybacks, queimados):** 316 483 HYPE ($19,8M, preço médio $62,44) nas 24 h até 03-dez; diários (Faro): 01-dez 31,3k, 02-dez 41,9k, 03-dez 340,3k, 04-dez 93,4k, 05-dez 72,4k, 06-dez 32,2k HYPE; ~$86M/1,3M HYPE em 30 d; detém ~50,04M HYPE; cobertura 11,9× as claims reais. Bid estrutural (≈$2,9M/dia; ~0,3–0,6% do volume diário), não piso.
- **Fidelity S-1** (5-dez) para um fundo HYPE; "ETF decisions pending". Risco de headline para cima — contra um short.
- Sem votos de governança activos.

## 10. Resubmissão (ideia nova, não reabertura desta)

**(A) Short no ressalto (preferida, alinhada com o Technical):** pavio ao cluster 61,3–62,1 **depois do Fed (qua 19:00) e, de preferência, depois do CPI (qui 13:30)**, e fecho 1h de volta < 61,0 com CVD 1h negativo e OI não a subir. Entrada limit 61,3–62,0, **stop 63,90**, T1 57,2 / T2 55,9 / T3 54,6 → R:R líq. HL ≥ 1,6 / 2,1 / 2,6 (a 61,5). Sem ordem limit resting através dos eventos.
**(B) Quebra:** fecho 4h < 56,9 + reteste falhado 57,2–57,8 (sell-triggers 11,8k HYPE), entrada ~57,4, stop ≤ 59,0, alvos 54,6 / 52,5 → R:R líq. ≥ 1,5 / ≈ 2,6; sem isso não.
**Invalida:** fecho 4h > 63,55 ou fecho 1D > 63,40; BTC fecho 4h > 52 200; a wallet a fechar/virar long (sinal do próprio monitor de wallets, não de cópia).
**Não fazer:** short a mercado ~59,4 com stop curto 60,55 (ruído, evento) nem sem stop como a wallet.

## 11. Limitações

- Liquidação da wallet não publicada (cross, portfolio margin); tier de fee da HL assumido base (a wallet tem 0,034%/0,0102%); 0xArchive L2 só 20 níveis (usei o livro HL agregado); o gateway 0xArchive truncou as séries OI/funding de 4 h (usei séries diárias + API HL); `get_positioning` não usado; funding Lighter por escalão diário.
- A amostra mecânica é viesada pela tendência, sobreposta e usa velas 1h; indicativa. Volume CoinGecko inclui venues suspeitas (Tapbit). Notícias/unlock/buybacks vêm de imprensa e agregadores, não verificados na fonte. Saldos de tokens exóticos da wallet (MAX 40,5M, SENT, etc.) não incluídos.
- Hora de referência: dados 09:37–09:55 Lisboa (UTC+0).

## Fontes
- **0xArchive (prioritária):** get_account_positions (HL e HIP-3), get_account_summary, get_account_position_changes, get_account_positions_history, get_summary, get_orderbook, get_open_interest_history (HL e Lighter), get_funding_history, get_lighter_funding, get_market_positions_summary, get_liquidation_levels, get_trigger_levels, get_cvd.
- **API pública Hyperliquid:** clearinghouseState (core e dex xyz), spotClearinghouseState, delegations, userFees, frontendOpenOrders, userFillsByTime, candleSnapshot (HYPE, BTC), fundingHistory, metaAndAssetCtxs, l2Book.
- **API pública Lighter:** orderBooks/orderBookDetails/orderBookOrders (market 24), funding-rates.
- **CoinGecko (spot):** coins/hyperliquid (preço, mcap, FDV, supply, vol, variações) e tickers.
- **Confirmação independente:** data-api.binance.vision (HYPEUSDT, BTCUSDT), OKX v5 (ticker, funding, OI, rácio long/short HYPE-USDT-SWAP). Imprensa/agregadores (catalisadores): Coinstats, Tokenomist/DefiLlama/Faro, Crypto Briefing, AUREA News, btc-pulse (não verificados na fonte).
- Validação técnica (owner dos níveis): `reports/2026-12-08-hype-validacao-tecnica.md`.
