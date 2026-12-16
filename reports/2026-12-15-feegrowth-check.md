# feeGrowth check — 2026-12-15 (~08:55 Lisbon)

**Method (team feeGrowth method, 2026-12-13).** feeGrowthGlobal0/1X128 read on-chain at the latest block, ~24h ago and ~7d ago (historical blocks located by timestamp). USD fees per unit of in-range L per day = (Δfg0/2^128/10^d0·P0 + Δfg1/2^128/10^d1·P1)·86400/Δt. Converted to a **$168 position at ±5%** around spot (value per L from sqrtPrice). Read-only public RPCs only.
Snapshot: 15/12/2026 08:55 Lisbon. Latest blocks: Ethereum 26634643, Base 70672859. 24h and 7d blocks matched the target timestamps exactly (Δt = 86400 s / 604800 s).
Measured block time: Ethereum ~12.01 s; Base ~2.0 s (0.5 blocks/s) — not 0.2 s.
Prices (CoinGecko): ETH $1371.17, BTC $44588, USDC $0.999653, USDT $0.999345.
Gas: eth_gasPrice × 500k (mint/open) and × 300k (burn+collect/close); rebalance = open+close (800k). Ethereum 0.134 gwei; Base 0.0060 gwei (execution gas only; Base L1 data fee not included, small). Bridge costs not included.
Net = 7d $/day − (open+close)/7.

| Pool | $/1e15 L 24h | $/1e15 L 7d | $168 ±5% $/day 24h | APR 24h | $168 ±5% $/day 7d | APR 7d | Gas open / close / rebalance | Net $/day (7d, after gas) | Beats ref. today (net, 7d)? |
|---|---|---|---|---|---|---|---|---|---|
| Uni v3 Ethereum USDC/WETH 0.3% `0x8ad599c3…e6D8` | $23.58 | $10.98 | $2.165 | 470% | $1.009 | 219% | $0.092 / $0.055 / $0.147 | $0.987 | **Yes** (+9% vs ref net) |
| Uni v3 Ethereum WETH/USDT 0.05% `0x11b815ef…7F6` | $14.88 | $9.50 | $1.367 | 297% | $0.873 | 190% | $0.092 / $0.055 / $0.147 | $0.851 | No (−6%) |
| Uni v3 Base cbBTC/WETH 0.05% `0x7AeA2E8A…abD1` (token0/token1 = WETH/cbBTC) | $41.73 | $29.91 | $0.181 | 39% | $0.130 | 28% | $0.004 / $0.002 / $0.007 | $0.129 | No (−86%) |
| **Ref:** Uni v3 Base WETH/USDC 0.05% `0xd0b53d92…f224` | $14.48 | $9.86 | $1.329 | 289% | $0.905 | 197% | $0.004 / $0.002 / $0.007 | $0.904 | — |

Reference on 13/12: $5.04 per 1e15 L, ~$0.445/day, ~97% APR (24h). Today the reference 24h is ~3x higher ($14.48 per 1e15 L, $1.329/day), consistent with the ~7% ETH drop in 24h inflating volume; the 7d figure ($0.905/day) is close to the 13/12 7d value ($0.947).

## Notes
- ETH fell ~7% in 24h, so 24h figures are inflated; the comparison is weighted on 7d.
- Only **Ethereum USDC/WETH 0.3%** beats today's reference net of gas on 7d: $0.987 vs $0.904/day (gross $1.009 vs $0.905). The edge is ~$0.083/day, about $0.58/week; one mainnet rebalance ($0.147) or a bridge from Base would eat most of a week's edge. On 24h it is also ahead ($2.165 vs $1.329).
- Ethereum WETH/USDT 0.05% is slightly above the reference on 24h ($1.367 vs $1.329) but below on 7d ($0.873 vs $0.905), and below net of gas.
- Base cbBTC/WETH 0.05%: high $ per 1e15 L, but L units differ by token decimals; after converting to $168 at ±5% it earns only ~$0.13/day.
- Caveat: 7d figures assume the position stayed in range all week; a fixed ±5% range would have gone out of range during moves larger than ±5%.
- Ethereum archive reads: publicnode requires a token for archive requests, so historical Ethereum reads used public archive RPCs (blastapi/drpc). All reads succeeded.

## Correção 16/12: bloco Base 0,2 s
- Ritmo Base remedido por `eth_getBlockByNumber` a 16/12 ~09:40 UTC: **0,200 s/bloco** (43200 blocos = 2,40 h; 432000 blocos = 24 h; 3024000 blocos = 7 d). A frase acima "Base ~2.0 s (0.5 blocos/s)" está errada.
- Mas os blocos usados no cálculo **já estavam certos**: foram localizados por timestamp. Blocos do relatório Base 70672859 / 70240859 / 67648859 = 15/12 08:55:47, 14/12 08:55:47 e 08/12 08:55:47 UTC (Δt = 86400 s e 604800 s). Âncora 15/12 08:55:00 UTC: 70672626 / 70240626 / 67648626 (Δt exato). Ethereum 26634643 / 26627456 / 26584435 = 08:55:35, também com Δt exato.
- Recálculo on-chain (só leitura) com a âncora 08:55:00, $168 ±5%:

| Pool | $/1e15 L 24h antigo → novo | $/1e15 L 7d antigo → novo | $/dia 24h antigo → novo | $/dia 7d antigo → novo | Líq. 7d antigo → novo |
|---|---|---|---|---|---|
| **Ref.** Base WETH/USDC 0.05% | $14.48 → $14.47 | $9.86 → $9.86 | $1.329 → $1.329 | $0.905 → $0.905 | $0.904 → $0.904 |
| Base cbBTC/WETH 0.05% | $41.73 → $41.75 | $29.91 → $29.92 | $0.181 → $0.181 | $0.130 → $0.130 | $0.129 → $0.129 |
| Ethereum USDC/WETH 0.3% | $23.58 → $23.58 | $10.98 → $10.98 | $2.165 → $2.165 | $1.009 → $1.009 | $0.987 → $0.987 |

- Conclusão inalterada: só a Ethereum USDC/WETH 0.3% bate a referência líquida a 7d ($0.987 vs $0.904/dia). Este relatório usou $168 (script fgcheck-1215.mjs).
