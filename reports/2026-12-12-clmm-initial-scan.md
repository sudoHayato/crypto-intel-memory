# Scan inicial CLMM — fee farming (12 dez 2026, ~17:35–18:30 Lisboa/UTC)

> Relatório factual. Todos os valores abaixo vêm de APIs/RPCs consultadas em 12/12/2026 (fontes no fim). Não é aconselhamento financeiro. Sem sizing nem % de caixa.

## 0. Resumo executivo (leitura honesta)
- **Nenhuma pool volátil bate o IL com o volume de hoje.** Para ETH/USDC (Uniswap v3, ±18%) as fees realistas (mediana 3 dias, ~34M/dia) são ~0,92%/semana contra IL médio semanal de ~1,72% (janelas de 41 dias). O ponto de equilíbrio é ~64M/dia (~46M/dia se a vol realizada se mantiver nos ~73% de 7d). O volume de 24h é 19,6M (o pico de 3–5 dez inflaciona a média de 7d: 69M/dia).
- **Ranking por fee efetiva vs IL:** 1) ETH/USDC Uniswap v3 Ethereum 0,05% (melhor conservador e com TVL profundo); 2) SOL/USDC Orca 0,04% (maior fee/TVL, mas IL ainda maior); 3) USDC/USDT Uniswap v3 0,01% (≈0,4–0,8% APR; é praticamente "cash").
- As recomendações abaixo trazem **gatilhos objetivos de entrada** (volume mínimo) — hoje a ETH/USDC e a SOL/USDC estão **abaixo** do gatilho.
- Venues: **Uniswap v3 Ethereum > Aerodrome Base** para ETH/USDC (Aerodrome tem só 1,75M TVL e 1,76M volume 24h; fee on-chain 0,0107%). Uniswap v4 ETH/USDC tem TVL 7–9M e volume 0,4–2,0M/dia (DeFiLlama) — v3 domina. Orca > Meteora para SOL/USDC.

## 1. Tabela comparativa (GeckoTerminal agora + DeFiLlama)
| # | DEX | Chain | Par | Fee tier | TVL | Vol 24h | Vol/TVL | Fee APR base (Vol24h×fee×365/TVL) | DeFiLlama apyBase / apyBase7d | Reward APR |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Uniswap v3 | Ethereum | USDC/WETH | 0,05% | $55,24M | $20,01M | 0,36 | 6,6% | 6,16% / 40,46% | 0 |
| 2 | Uniswap v3 | Ethereum | WETH/USDT | 0,05% | $12,78M | $19,94M | 1,56 | 28,5% | 28,15% / 40,40% | 0 |
| 3 | Uniswap v3 | Base | WETH/USDC | 0,30% | $72,20M | $11,19M | 0,15 | 17,0% | 25,27% / n.d. | 0 |
| 4 | Uniswap v3 | Arbitrum | USDC/WETH | 0,05% | $18,24M | $6,15M | 0,34 | 6,2% | 6,31% / 16,04% | 0 |
| 5 | Aerodrome Slipstream | Base | WETH/USDC | 0,0107% (on-chain) | $1,75M | $1,76M | 1,00 | 3,9% | 0,72% / n.d. | 0 |
| 6 | Orca Whirlpool | Solana | SOL/USDC | 0,04% | $14,27M | $44,53M | 3,12 | 45,6% | 51,77% / 75,38% | 0 |
| 7 | Uniswap v3 | Base | cbBTC/WETH | 0,05% | $21,75M | $16,53M | 0,76 | 13,9% | 14,00% / n.d. | 0 |
| 8 | Uniswap v3 | Ethereum | USDC/USDT | 0,01% | $33,58M | $11,51M | 0,34 | 1,25% | 1,10% / 0,91% | 0 |

Notas de dados: (a) GeckoTerminal rotula a pool Aerodrome como 0,05%, mas `fee()` on-chain = 107 pips = **0,0107%** (DeFiLlama indica 0,0123%); (b) `apyBase` vs `apyBase7d` do DeFiLlama divergem muito (janelas diferentes, pico de 3–5 dez); (c) **todas** as pools têm Reward APR = 0/null (DeFiLlama; Orca `rewards`=0) → o rendimento é 100% fees orgânicas; (d) volumes GeckoTerminal validados: soma horária 7d ETH/USDT 248M vs DeFiLlama 262M; ETH/USDC 303M vs 322M; USDC/USDT 129,5M vs 131M; SOL/USDC 491,6M vs Orca API 494,8M; (e) Pancake v3 Base WETH/USDC 0,01% (0x72ab388e2e2f6facef59e3c3fa2c4e29011c2d38): TVL $2,54M, vol 24h $8,01M (fina demais); Meteora DLMM SOL/USDC (5rCf1DM8LjKTw4YqhnoLcngyZYeNnQqztScTogYHAS6): TVL $2,34M, vol 24h $7,25M (vs Orca $14,27M / $44,5M).

**Protocol fee (on-chain, slot0.feeProtocol):** as pools Uniswap v3 Ethereum ETH/USDC, ETH/USDT, USDC/USDT e cbBTC/WETH (Base) têm `feeProtocol=68` (= 1/4 das fees vai para o protocolo → o LP recebe 75%); Base WETH/USDC 0,3% tem 102 (1/6). Orca: `protocolFeeRate`=1300 (13%). Todos os APR "efetivos" abaixo já estão líquidos disto.

## 2. Metodologia (reprodutível)
- **Preço, liquidez ativa e fee:** `slot0()`, `liquidity()`, `fee()`, `token0/1()` via RPC público (Ethereum, Base, Arbitrum); Orca via API oficial (`liquidity`, `sqrtPrice`, `feeRate`). Contratos verificados: código presente e `factory.getPool(token0,token1,fee)` devolve exatamente o endereço da pool.
- **Alocação e IL:** fórmulas Uniswap v3 (`x = L(1/√P − 1/√Pu)`, `y = L(√P − √Pl)`). IL nos limites = valor da posição / HODL da alocação inicial ao preço do limite − 1.
- **Fee APR em range (sem multiplicador ingénuo):** `fee/dia = Vol_dia × fee × (1 − protocol fee) × TIR × L_user/(L_pool + L_user)`, onde `L_pool` é a liquidez ativa real lida on-chain agora e TIR é o tempo-em-range ponderado pelo volume (simulado em velas horárias de 41 dias, janelas de 7 dias sem rebalance). Cenários: **Conservador** = volume das últimas 24h, TIR percentil 25, e liquidez concorrente ×1,5; **Realista** = mediana do volume dos últimos 3 dias completos, TIR médio, liquidez atual; **Upside** = média 7d (inclui o pico de 3–5 dez).
- **Backtest 41d:** ~139 janelas semanais sobrepostas (passo 6h); fees = volume horário × fee × overlap da vela × share (L atual constante); IL vs HODL da alocação inicial. Limitações: uma só regime (ETH caiu de 2022 para 1257), janelas sobrepostas, L constante, o volume do ETH/USDC inclui dias de 120–375M que dominam a média.
- Volatilidade e ranges: velas horárias GeckoTerminal (pool) para 7d/30d; cross-check com velas diárias GeckoTerminal e OKX.

## 3. Volatilidade e ranges reais
| Ativo | Vol anual. 7d (horária / diária GT / diária OKX) | Vol 30d (horária / diária GT / diária OKX) | Range 7d (mín–máx, amplitude) | Range 30d |
|---|---|---|---|---|
| ETH | 73,1% / 93,3% / 112,3% | 85,7% / 79,4% / 98,3% | 1 303,92 – 1 538,78 (18,0%) | 1 257,20 – 2 022,23 (60,9%) |
| SOL | 74,9% / 97,2% / 131,0% | 90,9% / 92,2% / 109,8% | 55,40 – 63,27 (14,2%) | 52,14 – 82,44 (58,1%) |
| cbBTC/WETH (rácio) | 41,6% (horária) | 43,9% (horária) | 31,267 – 33,880 (8,4%) | 29,575 – 36,963 (25,0%) |
| USDC/USDT | — | — | fecho horário 1,00017–1,00130 | fecho horário 1,00017–1,00331; OKX diário 1,00014–1,00366 |

(As discrepâncias entre amostragens são reais: usa-se o intervalo, não um valor único. Candles horários da pool USDC/USDT têm prints espúrios de baixo volume (0,952 / 1,18) — filtrados.)

Preços spot agora: ETH ≈ 1 464,4 USD; SOL ≈ 57,75 USD; BTC ≈ 47 942 USD.

## 4. Seleção
**Core volátil — ETH/USDC.** Comparação ±18% com o mesmo método (APR efetivo em range, líquido de protocol fee):
| Venue | Liquidez ativa vs share | Cons. | Realista | Upside |
|---|---|---|---|---|
| Uniswap v3 Ethereum USDC/WETH 0,05% | share 0,00106 ($10k) | **18,7%** | 48,0% | **97,5%** |
| Uniswap v3 Ethereum WETH/USDT 0,05% | 0,00086 | 15,5% | 43,0% | 55,1% |
| Uniswap v3 Base WETH/USDC 0,3% | 0,00011 | 7,3% | 51,9% | 95,8% |
| Uniswap v3 Arbitrum USDC/WETH 0,05% | 0,00207 | 11,5% | 52,2% | 80,5% |
| Aerodrome Slipstream Base WETH/USDC 0,0107% | 0,01834 | 8,3% | 27,5% | 31,8% |
→ **Escolha: Uniswap v3 Ethereum USDC/WETH 0,05%** (melhor cenário conservador e upside; Arbitrum empata no "realista" mas tem volume 24h 3× menor). Aerodrome perde (TVL 1,75M, volume 4M/dia, fee 0,0107%).

**Alto volume / venue alternativa — SOL/USDC Orca.** Maior vol/TVL (3,12) e fee/TVL (45,6%); Orca tem 6× o volume e 6× o TVL do Meteora. Alternativa de baixo IL: cbBTC/WETH Base (vol relativa ~42–44% vs ~75–90% do ETH/USD) mas fee efetiva só 3,3% / 13,9% / 28,0% (cons/real/upside) → fica em watchlist.

**Defensiva — USDC/USDT Uniswap v3 0,01% Ethereum.** Única com net positivo no backtest, mas rendimento ≈ 0,4–0,8% APR.

## 5. Recomendações estruturadas

### 5.1 CORE VOLÁTIL — ETH/USDC, Uniswap v3, Ethereum, 0,05%
1. **Pool:** USDC/WETH, Uniswap v3, fee 0,05% (tickSpacing 10), Ethereum — `0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640` (factory 0x1f98431c8ad98523631ae4a59f267346ea31f984, getPool verificado). Links: https://app.uniswap.org/explore/pools/ethereum/0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640 · https://www.geckoterminal.com/eth/pools/0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640 · https://etherscan.io/address/0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640 (todos HTTP 200).
2. **Range:** spot 1 464,44 → **1 199,97 – 1 728,54 USD (−18,06% / +18,03%)**, ticks **201 770 – 205 420** (token0=USDC, token1=WETH; preço mais baixo ↔ tick mais alto). Justificação: vol 7d 73–112% → σ semanal ≈ 10–15%; o 30d teve 60,9% de amplitude e o 7d 18%; backtest: ±18% fica em range 97% do tempo ponderado pelo volume e sai do range em 29% das semanas (±14%: 89% / 59%). **IL exato** (vs HODL da alocação inicial): **−5,62% em 1 199,97** e **−3,96% em 1 728,54**.
3. **Alocação à entrada (valor):** **45,6% WETH / 54,4% USDC**.
4. **Entrada:** só com gatilho de volume — mediana diária 3d ≥ **~64M** (regime de vol 30d, ~86%) ou ≥ **~46M** (vol 7d ~73%). **Hoje: 34,1M (mediana 3d) e 19,6M (24h) → gatilho NÃO cumprido.** Se entrar na mesma: mint único no UI da Uniswap com os ticks acima (apenas ordem de mint, sem estratégias de DCA). Gas medido agora: 0,0625 gwei (eth_gasPrice) → ~650k gas (approve×2 + mint, unidades assumidas) ≈ **$0,06**.
5. **Saída / rebalance:** (i) fechar e recentrar se o preço fechar a 1h fora do range durante ≥24h (posição fora do range não ganha fees); (ii) aviso de recentragem a ≤3% de um limite (≤ ~1 236 ou ≥ ~1 678 USD); (iii) rever semanalmente: sair se a mediana 3d do volume ficar < 50% do break-even em 3 dias seguidos ou se o volume 24h < ~11M (vol/TVL < 0,2); (iv) trocar de pool se outra pool líquida (TVL ≥ $10M) mostrar ≥1,5× o APR efetivo conservador. Gas de rebalance ≈ mesma ordem (<$0,10 a este gwei).
6. **Fee APR / yield (em range, líquido de protocol fee 25%) e riscos:**
   - Conservador **18,7% APR → 0,051%/dia → 0,36%/semana**
   - Realista (mediana 3d 34,1M) **48,0% APR → 0,131%/dia → 0,92%/semana**
   - Upside (média 7d 69,3M) **97,5% APR → 0,267%/dia → 1,87%/semana**
   - Backtest 41d (volumes reais): fees médias 2,54%/semana, IL médio −1,72%/semana (p10 −3,87%), net vs HODL médio +0,82% / mediana +1,07% / p10 −1,03% (78% das janelas positivas) — **inflacionado pelos dias de 120–375M**; com o volume atual o net esperado é negativo (break-even ~64M/dia).
   - Riscos: IL (acima), fora de range, queda de volume (24h 19,6M vs média 7d 69M), protocol fee 25%, smart contract (Uniswap v3 verificado), risco USDC, MEV/JIT. Reward APR = 0 (só fees orgânicas).

### 5.2 ALTO VOLUME / VENUE ALTERNATIVA — SOL/USDC, Orca Whirlpool, Solana, 0,04%
1. **Pool:** SOL/USDC Whirlpool, feeRate 400 (0,04%), tickSpacing 4, Solana — `Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE` (whirlpoolsConfig 2LecshUwdy9xi7meFgHtFJQNSKk4KdTrcpvaB56dP2NQ; `hasWarning:false`). Links: https://www.orca.so/pools/Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE · https://www.geckoterminal.com/solana/pools/Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE · https://solscan.io/account/Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE (HTTP 200). TVL $14,24M (Orca API); vol 24h $44,66M, 7d $494,8M, 30d $2,865B (fees 30d $1,146M).
2. **Range:** spot 57,751 → **48,497 – 67,000 USD (−16,0% / +16,0%)**, ticks **−30 264 / −27 032** (tick atual −28 518). Justificação: vol 7d 75–131%, 30d 91–110%; range 7d 14,2%, 30d 58,1%; backtest ±16%: 92% TIR ponderado, saída do range em 43% das semanas. **IL exato:** **−4,86% em 48,497** e **−3,57% em 67,000**.
3. **Alocação à entrada (valor):** **46,1% SOL / 53,9% USDC**.
4. **Entrada:** gatilho de volume — mediana 3d ≥ **~139M/dia** (break-even vs IL médio 2,16%/semana). **Hoje: 65,1M (mediana 3d), 44,7M (24h) → gatilho NÃO cumprido.** Entrada via UI da Orca com o range acima. Custos Solana: não medidos neste scan (taxa fixa em lamports + rent do NFT da posição).
5. **Saída / rebalance:** recentrar se o preço sair do range >12h ou chegar a ±3% de um limite (≤ ~50,0 ou ≥ ~65,0); sair se vol 24h < 20M (vol/TVL < 1,4) em 3 dias seguidos; trocar para Meteora só se tiver TVL ≥ $10M e ≥1,5× o APR efetivo (hoje TVL $2,34M).
6. **Fee APR / yield (líquido de protocol fee 13%) e riscos:** Conservador **22,9% APR → 0,063%/dia → 0,44%/semana**; Realista **52,6% → 0,144%/dia → 1,01%/semana**; Upside **70,9% → 0,194%/dia → 1,36%/semana**. Backtest 41d: fees 1,27%/semana, IL −2,16%/semana (p10 −5,76%), net médio −0,89%, mediana −0,04%, 48% de semanas positivas. Riscos: vol mais alta que o ETH, IL maior, volume em queda (24h −17,5%, 7d −47,3% vs semana anterior), risco de contrato/Solana, wSOL. Reward = 0.

### 5.3 DEFENSIVA — USDC/USDT, Uniswap v3, Ethereum, 0,01%
1. **Pool:** USDC/USDT, Uniswap v3, fee 0,01% (tickSpacing 1), Ethereum — `0x3416cf6c708da44db2624d63ea0aaef7113527c6` (getPool verificado). Links: https://app.uniswap.org/explore/pools/ethereum/0x3416cf6c708da44db2624d63ea0aaef7113527c6 · https://www.geckoterminal.com/eth/pools/0x3416cf6c708da44db2624d63ea0aaef7113527c6 (HTTP 200). TVL $33,58M, vol 24h $11,51M.
2. **Range:** spot 1,00043 USDT por USDC (tick 4) → **0,9996 – 1,001301** (ticks **−4 a 13**). Justificação: fechos horários dos últimos 7d entre 1,00017 e 1,00130 (99,4% dentro da banda); 30d até 1,00331 (85,4% dentro). IL nos limites: **−0,020% / −0,022%** (exato, par estável); fora do range ficas 100% no token mais fraco.
3. **Alocação à entrada:** **51,1% USDC / 48,9% USDT** (valor).
4. **Entrada:** sem gatilho de volume (IL desprezável). Gas ~$0,06 (0,0625 gwei, 650k gas assumidos).
5. **Saída / rebalance:** recentrar quando o preço sair da banda >24h (backtest: sai da banda em 99% das semanas com ±0,08%, ou seja, requer rebalance frequente; custo de gas negligenciável hoje); **sair imediatamente se USDT ou USDC cair >0,5% vs o par** (depeg) — a posição converte-se no token que se desvaloriza; trocar de pool se vol 24h < 5M.
6. **Fee APR / yield:** Conservador **0,4% APR → 0,001%/dia → 0,01%/semana**; Realista **0,8% → 0,002%/dia → 0,02%/semana**; Upside **1,4% → 0,004%/dia → 0,03%/semana**. Backtest 41d: net médio +0,01%/semana (79% positivas). Riscos: depeg (USDT/USDC), contrato, rendimento praticamente nulo (o par é hiper-competitivo: 25% de protocol fee).

## 6. Watchlist (dados, ainda não recomendadas)
- Uniswap v3 Base cbBTC/WETH 0,05% `0x7aea2e8a3843516afa07293a10ac8e49906dabd1` — vol relativa BTC/ETH ~42–44%, range recomendado ±10% (29,425–36,011 WETH/cbBTC, ticks −266 110/−264 090), IL −2,83%/−2,32%, fee efetiva 3,3%/13,9%/28,0%, backtest net médio −0,26%/semana.
- Uniswap v4 USDC/USDT hooks e USDe/USDC (DeFiLlama apyBase 4,9% / 15,5%; TVL 2–4M; risco hook/depeg) — contratos não verificados neste scan.
- Orca SOL/JitoSOL (apyBase 6,4% / 7d 2,0%, TVL 2,8M).
- Uniswap v4 ETH/USDC (DeFiLlama): TVL 9,2M / vol 1d 1,1M (0,05%), 7,3M / 2,0M (hook dinâmica).

## 7. Fontes
DeFiLlama Yields (https://yields.llama.fi/pools, 12/12/2026), GeckoTerminal API v2 (pools, OHLCV hora/dia), RPCs públicos (publicnode: Ethereum/Base/Arbitrum), Orca API (https://api.orca.so/v2/solana/pools/...), OKX API (velas diárias). Cálculos: Python (código em /workspace/clmm-scan/clmmlib.py na box).
