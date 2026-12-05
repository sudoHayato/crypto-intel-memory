# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-05)

_Gerado: 05/12/2026 ~09:25 (hora de Lisboa). Janela: 90 dias. Referência: ≥ 50 trades de fecho._

**Fontes:** posições abertas, preços, funding, OI, volume 24h e candles diários via **0xArchive** (snapshot ~08:47–09:15 Lisboa); fills de 90d, portfolio e preços de liquidação via API pública Hyperliquid (`api.hyperliquid.xyz/info`); universo de candidatos via `stats-data.hyperliquid.xyz/Mainnet/leaderboard` (fresco de hoje). Só leitura.

**Screen:** 13 wallets da watchlist anterior + candidatos do leaderboard (filtro: conta $50k–$50M, PnL mês e all-time > 0, turnover 1–120×/mês, excluídas contas já marcadas HFT). 53 de 68 candidatos analisados (limite de tempo); 14 passaram os filtros (score ≥ 50, sem liquidações próprias, DD realizado < 35%, ≥ 30% semanas positivas, ativas < 14 dias, não HFT).

**Contexto de mercado (0xArchive):** BTC ~45 200 (vs ~53 400 a 03/12), ETH ~1 412; liquidações de longs em BTC nas últimas 24h ≈ $559M (vs ≈ $88M de shorts).

## Ranking

| # | Wallet | Classe | Score | PnL realizado 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ALTO RISCO | 99.6 | $3.26M | $551k | 96% | 8.24 | 78% | 0.7% | 12/12 | 44 h | 570 | 12.7x |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | 90.0 | $107k | $218k | 171% | >100 | 98% | 0.1% | 6/6 | N/D | 173 | 0.9x |
| 3 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | EM OBSERVAÇÃO | 88.5 | $615k | $3.16M | 12% | 4.34 | 93% | 2.9% | 7/8 | 12 h | 148 | 1.2x |
| 4 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | 86.4 | $1.58M | $474k | 88% | 2.96 | 68% | 21.6% | 10/13 | 31 h | 522 | 161.1x |
| 5 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE CONSISTENTE | 85.3 | $826k | $516k | 38% | 11.54 | 81% | 1.7% | 8/12 | 15.1 d | 57 | 5.4x |
| 6 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | 74.7 | $1.42M | $10k | 31% | 2.45 | 53% | 8.2% | 8/12 | 2.1 d | 102 | 1.1x |
| 7 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | 74.6 | $2.09M | $5.19M | 14% | 19.00 | 62% | 0.2% | 5/13 | 9 h | 152 | 1.0x |
| 8 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | ELITE CONSISTENTE | 74.5 | $2.27M | $150k | 164% | 7.21 | 46% | 11.6% | 8/13 | 3.8 d | 1248 | 0.8x |
| 9 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | ALTO RISCO | 70.2 | $351k | $10k | 94% | 2.63 | 46% | 15.9% | 7/12 | 18 h | 222 | 56.9x |
| 10 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | 68.7 | $288k | $111k | 4% | 2.57 | 70% | 1.9% | 5/12 | 2.4 d | 280 | 1.5x |
| 11 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | 68.3 | $52k | -$37k | 15% | 2.13 | 72% | 8.5% | 7/11 | 14 h | 53 | 1.4x |
| 12 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | 65.2 | $1.63M | $469k | 91% | 5.10 | 55% | 9.5% | 4/11 | 5.4 d | 22 | N/D |
| 13 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | 58.0 | $922k | $5.68M | 10% | 2.70 | 60% | 3.5% | 6/11 | 35.2 d | 25 | 6.7x |
| 14 | `0x8e096995c3e4a3f0bc5b3ea1cba94de2aa4d70c9` | DADOS INSUFICIENTES | 52.2 | $307k | $5.67M | 7% | 2.01 | 23% | 5.8% | 3/6 | 2 h | 1210 | 0.8x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | alavancagem efetiva atual 12.7x (≥ 10x) |
| `0xa4be91ac…` | histórico de atividade de 43 dias (< 90) e PnL realizado 90d > 0 |
| `0xfce053a5…` | rentável mas não cumpre todos os critérios ELITE |
| `0xf220c9b7…` | alavancagem efetiva atual 161.1x (≥ 10x) |
| `0x6041f881…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0x541e077a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xbc26aa64…` | alavancagem efetiva atual 56.9x (≥ 10x) |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |
| `0xfb8c3414…` | rentável mas não cumpre todos os critérios ELITE |
| `0xed48b856…` | 22 trades de fecho (< 50) em 90d |
| `0x5f94a519…` | 25 trades de fecho (< 50) em 90d |
| `0x8e096995…` | fills disponíveis na API cobrem só 68 dos 90 dias (conta de alta frequência: histórico truncado) |

**Notas de leitura**
- PnL realizado = soma de closedPnl − fees nos fills de 90d. PnL não realizado = posições abertas agora (0xArchive). ROI 90d = PnL realizado / capital médio. Max DD = drawdown do PnL realizado acumulado face ao capital.
- **Alavancagem efetiva** = notional aberto / valor da conta core (0xArchive). Em contas com posições HIP-3 (`xyz:`), a margem dessas posições não entra no valor da conta core, por isso a alavancagem pode estar **sobrestimada** (ex.: `0xf220c9…` 161×, `0xbc26aa…` 57×). `0x888e00…` passa a ALTO RISCO só por este critério (12,7× ≥ 10×); o histórico continua de topo (PF 8,2; 12/12 semanas positivas; DD 0,7%).
- `0xed48b8…`: conta core com valor 0 (tudo em HIP-3), alavancagem N/D.

## O que mudou vs a corrida anterior (03/12)
- **Saiu:** `0x6921352064dc79139dad8b5b7ed2c982ce0fda21` — passou a ter liquidações da própria conta e drawdown realizado ≥ 35%; posição BTC long fechada.
- **Entraram:** `0xed48b856556a69c7c40229c9c4c829b909257c9b` (DADOS INSUFICIENTES: 22 trades) e `0x8e096995c3e4a3f0bc5b3ea1cba94de2aa4d70c9` (DADOS INSUFICIENTES: histórico truncado, alta frequência).
- **Mudanças de classe:** `0x888e00…` ELITE CONSISTENTE → ALTO RISCO (alavancagem atual); `0x541e07…` EM OBSERVAÇÃO → ELITE CONSISTENTE; `0xbc26aa…` EM OBSERVAÇÃO → ALTO RISCO (alavancagem atual).
- **ELITE CONSISTENTE agora:** `0x6041f881…`, `0xbbcb0c0a…`, `0x541e077a…`.
