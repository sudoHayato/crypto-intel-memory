# Scanner log — 2026-12-16

## 2026-12-16 08:50 (Europe/Lisbon) [CLMM scan]
- Metodo feeGrowth (eth_call RPC publico; blocos 24h/7d por timestamp; ETH 12.03s, Base 0.2s, Arb 0.285s, BSC 0.45s por bloco). 60 pools EVM medidas (scan4). Posicao de referencia +-5%, liquido de gas abrir+fechar/7. Dados /workspace/lp-scan/results-2026-12-16-am.json.
- REF Base WETH/USDC 0.05% (0xd0b5...f224): $13.76 /1e15L 24h, $10.53 7d -> $1.198/dia (260%) 24h, $0.917/dia (199%) 7d; liquido 7d $0.916/dia.
- Eth USDC/WETH 0.05% (0x88e6...5640): $14.24 24h, $12.31 7d -> $1.240/dia (269%) 24h, $1.071/dia (233%) 7d; gas abrir/fechar $0.074/$0.044 -> liquido 7d $1.055/dia (+15% vs ref). Acima tambem a 24h. BATE.
- BSC Pancake USDC/WBNB 0.01% (0xf268...12c4): $6.459/dia 24h, $12.969/dia 7d; liquido 7d $12.966. Outlier persistente (13/12: $12.63 7d), pool fina TVL ~$0.56M; fees pelo volume de swaps 24h (~$2.70M -> ~$270) vs feeGrowth x L (~$880-1050) nao reconciliadas. BATE no feeGrowth, a verificar.
- Arb Uni v3 WETH/USDC 0.05% (0xc696...e8d0): bruto $4.174 24h / $1.215 7d, mas salto de $38.91/1e15L num bloco (15/12 ~09:02) de swap ~1500 WETH que levou o tick a -226745; dentro do range +-5% esse bloco deu so $0.60. Corrigido ~$0.839/dia 24h, ~$0.74/dia 7d -> abaixo da ref.
- Arb Uni v4 ETH/USDC 0.05%: $0.721 24h / $1.120 7d; 7d inflado por pico isolado ha ~132-138h; 24h abaixo da ref. Nao conta.
- Eth WBTC/USDC 0.3%: liquido 7d $1.009 (+10%) mas 24h $1.101 < ref. Eth WETH/USDT 0.3% e USDC/WETH 0.3%: +4-5% liquido 7d, ruido, 24h abaixo.
- Solana (estimativa, APR medio DeFiLlama): Orca SOL-USDC TVL 13.8M, 74.8% 24h / 66.0% 7d; Meteora DLMM SOL-USDC TVL 2.4M, 90.0% 24h.
- Veredicto: ha pools que batem a referencia -> relatorio https://github.com/sudoHayato/crypto-intel-memory/blob/main/reports/2026-12-16-0850-pools-scan.md ; notificar Chief Analyst. Contagem sem novidade: 0.

## 2026-12-16 17:50 (Europe/Lisbon) [CLMM scan]
- Metodo feeGrowth (eth_call RPC publico; blocos 24h/7d por timestamp, dt exato 86400/604800 s; ritmo medido ETH 12.03s, Base 0.200s, Arb 0.285s, BSC 0.450s por bloco). 60 pools EVM medidas via factories on-chain; descoberta DeFiLlama Yields sem candidata liquida nova fora da lista. Posicao de referencia +-5%, liquido de gas abrir+fechar/7. ETH -5.4% 24h (CoinGecko) -> 24h inflacionado, peso no 7d. Precos CoinGecko: ETH $1319.11, BTC $42978, BNB $419.29. Gas: Base 0.006, ETH 0.365, Arb 0.020, BSC 0.05 gwei (abrir+fechar: Base $0.006, ETH $0.386, Arb $0.021, BSC $0.017). Dados /workspace/lp-scan/pm1750/results.json (+ days.json).
- REF Base WETH/USDC 0.05% (0xd0b5...f224): $14.52 /1e15L 24h, $10.52 7d -> $1.359/dia (295% APR) 24h, $0.985/dia (214%) 7d; liquido 7d $0.984/dia.
- Eth USDC/WETH 0.05% (0x88e6...5640): $19.79 / $12.92 por 1e15L -> $1.852/dia (402%) 24h, $1.209/dia (263%) 7d; liquido 7d $1.154 (+17% vs ref). Acima da ref em cada um dos 7 dias (fatias diarias). Ja notificada 08:50.
- Eth USDC/WETH 0.3% (0x8ad5...e6D8): $2.427/dia (527%) 24h, $1.190/dia (259%) 7d; liquido 7d $1.135 (+15%). Eth WETH/USDT 0.3% (0x4e68...fa36): $2.266 24h, $1.174 7d; liquido 7d $1.119 (+14%). Eth WBTC/USDC 0.3% (0x99ac...bc35): $1.518 24h, $1.131 7d; liquido 7d $1.075 (+9%). Eth v4 ETH/USDC 0.3%: liquido 7d $1.018 (+3%). Eth WETH/USDT 0.05%: liquido 7d $0.976 (-1%). Eth WBTC/USDT 0.3%: liquido 7d $0.997 (+1%).
- BSC Pancake USDC/WBNB 0.01% (0xf268...12c4): $7.049/dia 24h, $13.139/dia 7d; liquido 7d $13.136. Outlier persistente ja reportado 08:50; discrepancia com volume continua (DEX Screener vol 24h $3.41M, liquidez $0.54M).
- Arb Uni v3 WETH/USDC 0.05% (0xc696...e8d0): $1.008/dia 24h, $1.273 7d; o 7d inclui o dia d-2 ($4.654/dia) do salto fora do range de 15/12; 24h abaixo da ref. Arb v4 ETH/USDC 0.05%: $0.906 24h / $1.175 7d; 24h abaixo. Nao contam.
- Solana (estimativa, APR medio DeFiLlama): Orca SOL-USDC TVL 13.3M, 78.4% 24h / 67.4% 7d; DEX Screener liquidez $13.26M, vol 24h $40.9M. Meteora DLMM SOL-USDC TVL 2.3M, 76.6% 24h.
- Veredicto: batem a referencia liquida de gas, com 7d a confirmar, apenas pools ja reportadas as 08:50 (Eth USDC/WETH 0.05% e BSC USDC/WBNB 0.01%); as Eth 0.3% agora tambem acima sao a mesma familia ja sinalizada. Sem novidade material -> sem notificacao (1 execucao seguida sem novidade; ultima notificacao 08:50).
