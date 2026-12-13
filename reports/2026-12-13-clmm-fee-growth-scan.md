# CLMM fee-growth scan — 2026-12-13 (~20:30 Lisbon)

**Method.** For every pool: feeGrowthGlobal0/1X128 read on-chain at latest, ~24h ago and ~7d ago (blocks located by timestamp). USD fees per unit of in-range liquidity per day, converted to a **$168 position at ±5% around spot** (L computed per pool from sqrtPrice, decimals and USD prices). Already net of protocol fee. This is what a passive LP in range actually earned. It is not Vol/TVL.
Prices used: ETH $1477.57, BTC $47978, BNB $450.18, AERO $0.34584.
Sanity check: Base Uni v3 WETH/USDC 0.05% → $0.446/day, which matches the live position's measured $0.445/day.

**Caveats.** (1) 7d figures assume the position stayed in range all week. ETH moved more than ±5% this week, so a fixed ±5% range would have earned less, but the 7d numbers are still a fair *relative* ranking. (2) The 24h window was quieter than the 7d average on every chain. (3) Uniswap v4 = PoolManager extsload, hookless pools only. (4) Aerodrome: measured fees are what *unstaked* LPs earn. Gauge emissions read **0 right now** (the gauge periodFinish has passed), so staking gives no AERO at the moment.

## Correction
An earlier same-day claim that Base Uni v3 WETH/USDC **0.3%** pays "~10x more" per unit of liquidity than the 0.05% pool was **wrong**. Measured: 0.3% = $4.05 per 1e15 L/24h vs 0.05% = $5.04 ($0.358/day vs $0.446/day for $168 at ±5%; 7d: $0.899 vs $0.947). **Do not migrate to the Base 0.3% pool.**

## Full ranking ($168 at ±5%, sorted by 24h)
| # | Venue | Chain | Pair (token0/token1) | Fee | Pool | TVL | $/day 24h | $/day 7d | $/wk (24h) | $/mo (24h) | APR (24h) | Ticks ±5% | Split % t0/t1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | PancakeSwap v3 | BNB Chain | USDC/WBNB | 0.01% | `0xf2688fb5b81049dfb7703ada5e770543770612c4` | $0.57M | $8.168 | $12.631 | $57.17 | $245.03 | 1775% | -61608 / -60607 | 49/51 |
| 2 | Uniswap v3 | Ethereum | WETH/USDT | 0.3% | `0x4e68ccd3e89f51c3074ca5072bbac773960dfa36` | $43.54M | $0.632 | $1.280 | $4.43 | $18.97 | 137% | -203880 / -202860 | 49/51 |
| 3 | Uniswap v3 | Ethereum | USDC/WETH | 0.05% | `0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640` | $55.62M | $0.518 | $1.189 | $3.63 | $15.55 | 113% | 202830 / 203840 | 49/51 |
| 4 | Uniswap v3 | Base | WETH/USDC | 0.05% | `0xd0b53d9277642d899df5c87a3966a349a798f224` | $4.31M | $0.446 | $0.947 | $3.12 | $13.38 | 97% | -203860 / -202850 | 49/51 |
| 5 | Uniswap v3 | Ethereum | WBTC/USDC | 0.3% | `0x99ac8ca7087fa4a2a1fb6357269965a2014abc35` | $13.32M | $0.425 | $1.411 | $2.98 | $12.76 | 92% | 61200 / 62280 | 49/51 |
| 6 | Uniswap v3 | Ethereum | WETH/USDT | 0.05% | `0x11b815efb8f581194ae79006d24e0d814b7697f6` | $13.21M | $0.422 | $1.029 | $2.96 | $12.67 | 92% | -203860 / -202850 | 49/51 |
| 7 | PancakeSwap v3 | BNB Chain | USDT/BTCB | 0.05% | `0x46cf1cf8c69595804ba91dfdd8d6b960c9b0a7c4` | $14.40M | $0.421 | $0.986 | $2.95 | $12.62 | 91% | -108310 / -107300 | 49/51 |
| 8 | Uniswap v4 | Ethereum | ETH/USDC | 0.01% | `0x00b9edc1583bf6ef09ff3a09f6c23ecb57fd7d0bb75625717ec81eed181e22d7` | n/a | $0.389 | $1.592 | $2.72 | $11.66 | 84% | -203849 / -202848 | 49/51 |
| 9 | PancakeSwap v3 | Base | WETH/USDC | 0.01% | `0x72ab388e2e2f6facef59e3c3fa2c4e29011c2d38` | $2.54M | $0.383 | $0.909 | $2.68 | $11.49 | 83% | -203861 / -202860 | 49/51 |
| 10 | Uniswap v3 | Ethereum | USDC/WETH | 0.3% | `0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8` | $66.90M | $0.382 | $1.312 | $2.68 | $11.47 | 83% | 202800 / 203880 | 49/51 |
| 11 | PancakeSwap v3 | Base | WETH/USDC | 0.05% | `0xb775272e537cc670c65dc852908ad47015244eaf` | $0.44M | $0.375 | $0.872 | $2.62 | $11.25 | 81% | -203860 / -202850 | 49/51 |
| 12 | Aerodrome Slipstream | Base | USDC/cbBTC | 0.01% (ts 100) | `0x4e962bb3889bf030368f56810a9c96b83cb3e778` | $0.97M | $0.375 | $0.968 | $2.62 | $11.24 | 81% | -62300 / -61200 | 49/51 |
| 13 | Aerodrome Slipstream | Base | WETH/USDC | 0.01% (ts 100) | `0xb2cc224c1c9fee385f8ad6a55b4d94e92359dc59` | $1.76M | $0.365 | $0.924 | $2.55 | $10.95 | 79% | -203900 / -202800 | 49/51 |
| 14 | Uniswap v4 | Arbitrum | ETH/USDC | 0.3% | `0x03df2300e83353309c1069ae3ea89c31b361a009f9c36a1de5c8f0afcc45bde8` | n/a | $0.363 | $0.906 | $2.54 | $10.89 | 79% | -203880 / -202860 | 49/51 |
| 15 | Uniswap v3 | Base | USDC/cbBTC | 0.3% | `0xec558e484cc9f2210714e345298fdc53b253c27d` | $1.68M | $0.362 | $0.951 | $2.53 | $10.86 | 79% | -62280 / -61200 | 49/51 |
| 16 | PancakeSwap v3 | BNB Chain | USDT/WBNB | 0.05% | `0x36696169c63e42cd08ce11f5deebbcebae652050` | $7.83M | $0.360 | $0.727 | $2.52 | $10.81 | 78% | -61620 / -60610 | 49/51 |
| 17 | Uniswap v4 | Ethereum | ETH/USDT | 0.3% | `0x50b00c1a5a8e582ec808e97e71598cd135206a9f9c548eab2ed73659e7ee5fa8` | n/a | $0.358 | $1.131 | $2.51 | $10.75 | 78% | -203880 / -202860 | 49/51 |
| 18 | Uniswap v3 | Base | WETH/USDC | 0.3% | `0x6c561b446416e1a00e8e93e221854d6ea4171372` | $73.34M | $0.358 | $0.899 | $2.51 | $10.74 | 78% | -203880 / -202860 | 49/51 |
| 19 | Uniswap v4 | Base | ETH/USDC | 0.3% | `0xe070797535b13431808f8fc81fdbe7b41362960ed0b55bc2b6117c49c51b7eb9` | n/a | $0.356 | $0.898 | $2.49 | $10.67 | 77% | -203880 / -202860 | 49/51 |
| 20 | Uniswap v3 | Arbitrum | WETH/USDC | 0.3% | `0xc473e2aee3441bf9240be85eb122abb059a3b57c` | $2.50M | $0.353 | $0.894 | $2.47 | $10.58 | 77% | -203880 / -202860 | 49/51 |
| 21 | Uniswap v3 | Ethereum | WBTC/USDT | 0.3% | `0x9db9e0e53058c89e5b94e29621a205198648425b` | $13.27M | $0.346 | $1.205 | $2.42 | $10.37 | 75% | 61200 / 62280 | 49/51 |
| 22 | Uniswap v4 | Ethereum | ETH/USDC | 0.3% | `0xdce6394339af00981949f5f3baf27e3610c76326a700af57e4b3e3ae4977f78d` | n/a | $0.343 | $1.095 | $2.40 | $10.30 | 75% | -203880 / -202860 | 49/51 |
| 23 | Uniswap v4 | Ethereum | ETH/USDT | 0.05% | `0x72331fcb696b0151904c03584b66dc8365bc63f8a144d89a773384e3a579ca73` | n/a | $0.335 | $0.831 | $2.34 | $10.05 | 73% | -203850 / -202840 | 49/51 |
| 24 | Uniswap v3 | Arbitrum | WETH/USDT | 0.05% | `0x641c00a822e8b671738d32a431a4fb6074e5c79d` | $3.50M | $0.333 | $0.755 | $2.33 | $9.99 | 72% | -203850 / -202840 | 49/51 |
| 25 | PancakeSwap v3 | BNB Chain | USDT/WBNB | 0.01% | `0x172fcd41e0913e95784454622d1c3724f546f849` | $6.95M | $0.329 | $0.791 | $2.30 | $9.87 | 71% | -61614 / -60613 | 49/51 |
| 26 | Uniswap v4 | Base | ETH/USDC | 0.05% | `0x96d4b53a38337a5733179751781178a2613306063c511b78cd02684739288c0a` | n/a | $0.320 | $0.824 | $2.24 | $9.59 | 69% | -203870 / -202860 | 49/51 |
| 27 | Uniswap v3 | Arbitrum | WETH/USDC | 0.05% | `0xc6962004f452be9203591991d15f6b388e09e8d0` | $18.42M | $0.319 | $0.840 | $2.23 | $9.58 | 69% | -203850 / -202840 | 49/51 |
| 28 | PancakeSwap v3 | Base | USDC/cbBTC | 0.05% | `0x26e263efdc91f0d3279e2ec2bd58a7ca5c2fce62` | $0.10M | $0.315 | $0.795 | $2.21 | $9.46 | 69% | -62250 / -61240 | 49/51 |
| 29 | Uniswap v3 | Arbitrum | WBTC/USDC | 0.05% | `0x0e4831319a50228b9e450861297ab92dee15b44f` | $3.48M | $0.300 | $0.760 | $2.10 | $9.01 | 65% | 61220 / 62230 | 49/51 |
| 30 | Uniswap v3 | BNB Chain | USDT/BTCB | 0.05% | `0x813c0decbb1097fff46d0ed6a39fb5f6a83043f4` | $0.77M | $0.297 | n/a | $2.08 | $8.92 | 65% | -108310 / -107300 | 49/51 |
| 31 | Uniswap v3 | Base | WETH/USDC | 0.01% | `0xb4cb800910b228ed3d0834cf79d697127bbb00e5` | $0.26M | $0.296 | $0.731 | $2.07 | $8.88 | 64% | -203861 / -202860 | 49/51 |
| 32 | Uniswap v3 | Base | USDC/cbBTC | 0.05% | `0xfbb6eed8e7aa03b138556eedaf5d271a5e1e43ef` | $4.65M | $0.291 | $0.769 | $2.03 | $8.72 | 63% | -62250 / -61240 | 49/51 |
| 33 | PancakeSwap v3 | Arbitrum | WETH/USDC | 0.05% | `0xd9e2a1a61b6e61b275cec326465d417e52c1b95c` | $0.53M | $0.285 | $0.753 | $2.00 | $8.56 | 62% | -203850 / -202840 | 49/51 |
| 34 | Uniswap v4 | Arbitrum | ETH/USDC | 0.05% | `0x864abca0a6202dba5b8868772308da953ff125b0f95015adbf89aaf579e903a8` | n/a | $0.282 | $1.248 | $1.97 | $8.45 | 61% | -203860 / -202850 | 49/51 |
| 35 | Uniswap v4 | Ethereum | ETH/USDC | 0.05% | `0x21c67e77068de97969ba93d4aab21826d33ca12bb9f565d8496e8fda8a82ca27` | n/a | $0.271 | $0.804 | $1.89 | $8.12 | 59% | -203860 / -202850 | 49/51 |
| 36 | Uniswap v3 | Arbitrum | WBTC/USDT | 0.05% | `0x5969efdde3cf5c0d9a88ae51e47d721096a97203` | $2.25M | $0.265 | $0.697 | $1.85 | $7.94 | 57% | 61220 / 62230 | 49/51 |
| 37 | Uniswap v4 | Ethereum | ETH/USDT | 0.01% | `0x2287a9620adcbf6250dc71be9ee9b2d3a1ec85a464fc6f5c06669e8d07b61bba` | n/a | $0.259 | $0.911 | $1.81 | $7.76 | 56% | -203855 / -202854 | 49/51 |
| 38 | PancakeSwap v3 | Base | USDC/cbBTC | 0.01% | `0xb94b22332abf5f89877a14cc88f2abc48c34b3df` | $0.71M | $0.248 | $0.616 | $1.74 | $7.45 | 54% | -62246 / -61245 | 49/51 |
| 39 | PancakeSwap v3 | BNB Chain | ETH/USDT | 0.05% | `0xbe141893e4c6ad9272e8c04bab7e6a10604501a5` | $2.97M | $0.247 | $0.645 | $1.73 | $7.42 | 54% | 72480 / 73490 | 49/51 |
| 40 | Uniswap v3 | BNB Chain | USDT/WBNB | 0.05% | `0x6fe9e9de56356f7edbfcbb29fab7cd69471a4869` | $1.99M | $0.222 | $0.547 | $1.55 | $6.66 | 48% | -61620 / -60610 | 49/51 |
| 41 | Uniswap v3 | Base | WETH/USDC | 1% | `0x0b1c2dcbbfa744ebd3fc17ff1a96a1e1eb4b2d69` | $0.20M | $0.209 | $0.927 | $1.46 | $6.26 | 45% | -204000 / -202800 | 49/51 |
| 42 | Aerodrome Slipstream | Base | WETH/USDC | 0.0001% (ts 1) | `0xdbc6998296caa1652a810dc8d3baf4a8294330f1` | $0.03M | $0.090 | $0.185 | $0.63 | $2.69 | 19% | -203859 / -202858 | 49/51 |
| 43 | PancakeSwap v3 | BNB Chain | ETH/BTCB | 0.05% | `0x4bba1018b967e59220b22ca03f68821a3276c9a6` | $2.02M | $0.075 | $0.188 | $0.52 | $2.24 | 16% | -35320 / -34310 | 49/51 |
| 44 | Aerodrome Slipstream | Base | WETH/cbBTC | 0.01% (ts 100) | `0x70acdf2ad0bf2402c957154f944c19ef4e1cbae1` | $1.31M | $0.065 | $0.215 | $0.46 | $1.96 | 14% | -265600 / -264500 | 49/51 |
| 45 | PancakeSwap v3 | Base | WETH/cbBTC | 0.01% | `0xc211e1f853a898bd1302385ccde55f33a8c4b3f3` | $2.96M | $0.065 | $0.151 | $0.45 | $1.94 | 14% | -265594 / -264593 | 49/51 |
| 46 | Uniswap v3 | BNB Chain | ETH/WBNB | 0.05% | `0x0f338ec12d3f7c3d77a4b9fcc1f95f3fb6ad0ea6` | $3.11M | $0.064 | $0.139 | $0.45 | $1.93 | 14% | 11370 / 12380 | 49/51 |
| 47 | PancakeSwap v3 | Base | WETH/cbBTC | 0.05% | `0xd974d59e30054cf1abeded0c9947b0d8baf90029` | $0.30M | $0.061 | $0.170 | $0.42 | $1.82 | 13% | -265600 / -264590 | 49/51 |
| 48 | Uniswap v3 | Arbitrum | WBTC/WETH | 0.05% | `0x2f5e87c9312fa29aed5c179e456625d79015299c` | $14.05M | $0.055 | n/a | $0.39 | $1.66 | 12% | 264560 / 265570 | 49/51 |
| 49 | Uniswap v3 | Ethereum | WBTC/WETH | 0.05% | `0x4585fe77225b41b697c938b018e2ac67ac5a20c0` | $17.05M | $0.055 | $0.161 | $0.39 | $1.66 | 12% | 264560 / 265570 | 49/51 |
| 50 | PancakeSwap v3 | BNB Chain | ETH/WBNB | 0.05% | `0xd0e226f674bbf064f54ab47f42473ff80db98cba` | $9.77M | $0.055 | $0.120 | $0.39 | $1.65 | 12% | 11380 / 12390 | 49/51 |
| 51 | Uniswap v3 | Base | WETH/cbBTC | 0.05% | `0x7aea2e8a3843516afa07293a10ac8e49906dabd1` | $21.82M | $0.053 | $0.152 | $0.37 | $1.60 | 12% | -265600 / -264590 | 49/51 |
| 52 | Uniswap v3 | Base | WETH/cbBTC | 0.3% | `0x8c7080564b5a792a33ef2fd473fba6364d5495e5` | $6.09M | $0.053 | $0.170 | $0.37 | $1.60 | 12% | -265620 / -264540 | 49/51 |
| 53 | Aerodrome Slipstream | Base | WETH/cbBTC | 0.02% (ts 200) | `0x04cb591bb235edea40eb6b993d94d51df9983927` | $0.00M | $0.051 | $0.147 | $0.36 | $1.53 | 11% | -265600 / -264400 | 49/51 |
| 54 | PancakeSwap v3 | Arbitrum | WETH/USDC | 0.01% | `0x7fcdc35463e3770c2fb992716cd070b63540b947` | $0.15M | $0.037 | $0.130 | $0.26 | $1.11 | 8% | -203852 / -202851 | 49/51 |
| 55 | Uniswap v4 | Base | ETH/USDC | 0.01% | `0xe87077fd043c1a6afa5256104acb1d1eb5ca5bc031ee57f9d96c8172ead4bef8` | n/a | $0.024 | $0.056 | $0.17 | $0.73 | 5% | -203856 / -202855 | 49/51 |
| 56 | Uniswap v4 | Arbitrum | ETH/USDC | 0.01% | `0x19235486bda85a935bed1024abfc40ed02cd3fb14b43ced1f644b74c9398451a` | n/a | $0.019 | $0.023 | $0.13 | $0.57 | 4% | -203846 / -202845 | 49/51 |
| 57 | Aerodrome Slipstream | Base | WETH/USDC | 0.005% (ts 50) | `0xaad23a67f2ac693abbe543489aeb3f24f561d517` | $0.00M | $0.000 | $0.002 | $0.00 | $0.00 | 0% | -203800 / -202750 | 49/51 |
| 58 | Aerodrome Slipstream | Base | WETH/USDC | 0.02% (ts 200) | `0x148bc43946a902258916e580b0e6d92aaa74746f` | $0.00M | $0.000 | $0.000 | $0.00 | $0.00 | 0% | -204000 / -202800 | 49/51 |
| 59 | Aerodrome Slipstream | Base | USDC/cbBTC | 0.005% (ts 50) | `0x798a3ae1563c47a310541cc6277ee879cd1be667` | $0.00M | $0.000 | $0.000 | $0.00 | $0.00 | 0% | -66650 / -65600 | 60/40 |
| 60 | Aerodrome Slipstream | Base | USDC/cbBTC | 0.02% (ts 200) | `0x4cf105267d8088698f9668059bc94d8948c03bdf` | $0.00M | $0.000 | $0.000 | $0.00 | $0.00 | 0% | 886600 / 887800 | 0/100 |

## Gas to enter + exit (live gas price)
- Base: ~$0.03–0.05 (0.006 gwei + L1 data)
- Arbitrum: ~$0.03 (0.02 gwei)
- Ethereum: ~$0.10–0.50 now (0.075 gwei × ~750k gas); spikes 10–50x possible. Plus a bridge from Base (~$0.2–1).
- BNB Chain: ~$0.02 (0.05 gwei). Plus a bridge from Base (~$0.5–1). BSC USDC is Binance-Peg.

## Solana (estimates only: pool-average fee/TVL from the APIs, not measured per unit of in-range L)
- Orca SOL/USDC (main whirlpool): TVL $14.2M, pool-average fee APR 41% (24h) / 67% (7d) (DeFiLlama).
- Meteora DLMM SOL/USDC binStep 4 (0.04%): TVL $2.4M, ~32.5% average.
- Raydium CLMM SOL/USDC 0.04%: TVL $5.0M, fee APR 20.5% (24h) / 21.5% (7d).
- For reference, the Base 0.05% pool's pool-average APR is ~13%, while a ±5% position earns ~97%. That is a concentration multiple of ~7x, and it varies a lot by pool (mainnet USDC/WETH 0.05%: ~23x). If Orca behaves similarly, ±5% could reach ~$0.5–1+/day, but this is unverified. Bridging is needed, and opening a position costs rent (mostly refundable) plus possible tick-array initialization (~0.07 SOL, not refunded).

## Verdict
- **Baseline (current): Base Uni v3 WETH/USDC 0.05% — $0.446/day 24h, $0.947/day 7d.**
- Beats it on measured data:
  - **BNB Chain PancakeSwap v3 USDC/WBNB 0.01%** (`0xf2688fb5…12c4`): $8.17/day 24h, $12.6/day 7d. This is an outlier, and it comes from a thin pool: in-range L ≈ 2.1e22, so pool fees are ~$1k/day, implying ~$10M/day volume at 0.01%. Fee growth was steady across the 24h (3h samples), not a single spike. Risks: Binance-Peg USDC, BNB exposure, the fee rate can collapse if more LPs arrive, and tight-range market makers. **Verify in the Pancake UI and test with a small amount first.**
  - **Ethereum Uni v3 WETH/USDT 0.3%** (`0x4e68…fa36`): $0.632 24h (+42%), $1.28 7d (+35%). Gas is cheap today (0.075 gwei), but mainnet gas can spike, which makes rebalancing ±5% risky.
  - **Ethereum Uni v3 USDC/WETH 0.05%** (`0x88e6…5640`): $0.518 24h (+16%), $1.19 7d (+26%).
- Base alternatives (Base 0.3%, Pancake Base, Aerodrome, Base v4 ETH/USDC) are all **below** the current pool.
- Arbitrum: best is Uni v4 ETH/USDC 0.3% at $0.363 or Uni v3 WETH/USDC 0.3% at $0.353, both below baseline.
