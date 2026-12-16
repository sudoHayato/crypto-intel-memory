# Scanner log — 2026-12-15

## 2026-12-15 08:55 (Europe/Lisbon) [CLMM scan]
- DeFiLlama + DEX Screener (CG 429). ETH -7% 24h -> volume alto. UniV3 Eth USDC-WETH 0.3% (0x8ad5...e6D8) TVL 63M vol 35-42M V/T ~0.6 APR 51.1% (7d 38%); UniV3 Eth WETH-USDT 0.05% (0x11b8...97F6) TVL 11.6M vol 37-39M V/T 3.3 APR 43.6% (7d 45.9%); UniV3 Base cbBTC-WETH 0.05% (0x7AeA...abD1) TVL 20.1M vol 54-58M V/T 2.8 APR 36.8%. Orca SOL-USDC TVL 13.6M APR 77% (7d 66.6%); Base WETH-USDC 0.3% APR 59.6%. Sem incentivos.
- Veredicto: mudanca material (APRs 2-3x) -> notificar Chief Analyst. Relatorio: https://github.com/sudoHayato/crypto-intel-memory/blob/main/reports/2026-12-15-0855-pools-scan.md. Contagem sem novidade: 0.

## 2026-12-15 17:58 (Europe/Lisbon) [CLMM scan]
- Metodo feeGrowth (eth_call RPC publico; blocos 24h/7d por timestamp; ETH 12.02s/bloco, Base 0.2s/bloco; precos CoinGecko; dados /workspace/lp-scan/feegrowth-2026-12-15-1800.json). Posicao de referencia +-5%, liquido de gas aberto+fecho.
- REF Base WETH/USDC 0.05% (0xd0b5...f224): $18.94 /1e15L 24h, $10.36 7d -> $1.73/dia (375% APR) 24h, $0.944/dia (205%) 7d; gas ~0.01$; liquido 7d $0.943/dia.
- Eth USDC/WETH 0.3% (0x8ad5...e6D8): $24.75 24h, $11.08 7d -> $2.26/dia (490%) 24h, $1.01/dia (219%) 7d; gas abrir+fechar $0.26 (0.23 gwei, anormalmente baixo) -> liquido 7d $0.973/dia (+3% vs ref).
- Eth WETH/USDT 0.05% (0x11b8...97F6): $23.80 24h, $10.61 7d -> $2.17/dia 24h, $0.967/dia (210%) 7d; liquido 7d $0.930/dia (-1% vs ref).
- Base WETH/cbBTC 0.05% (0x7AeA...abD1): $48.7 24h, $30.1 7d mas liquidez/L maior -> $0.209/dia (45%) 24h, $0.129/dia (28%) 7d; muito abaixo.
- Veredicto: nenhuma bate a referencia de forma robusta (melhor, Eth USDC/WETH 0.3%, +3% liquido a 7d so com gas a 0.23 gwei; a ~0.5 gwei desaparece; dentro do ruido; picos 24h inflacionados pela queda de ETH). Sem notificacao (1 execucao seguida sem novidade; ultima notificacao 08:55).
