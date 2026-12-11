# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-11)

_Gerado a 11 dez 2026, ~09:45 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing nem limite de risco por trade._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) das wallets acompanhadas (snapshot 11 dez ~09:25–09:35), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias dos mercados com posições.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias, portfolio (métricas) e valores de conta (núcleo + xyz) usados para a alavancagem efetiva.
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1893 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d ou frequência HFT), PnL ≤ 0, PF < 1,3, DD ≥ 35%, < 6 semanas ativas, < 30% de semanas positivas. Liquidações da própria conta: wallets da watchlist ficam visíveis como ALTO RISCO; candidatos novos são excluídos.
- Classes (exatamente uma): ELITE CONSISTENTE (PF ≥ 1,5; ≥ 60% semanas positivas; DD < 20%; ≥ 50 trades; histórico ≥ 90d), RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO (alavancagem efetiva ≥ 10x, DD ≥ 25%, liquidações ou PnL ≤ 0), EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ capital (máximo entre núcleo + xyz, valor de conta 0xArchive e colateral). Aproximada; contas unificadas têm valores inconsistentes entre fontes.
- Screen: 30 de 80 candidatos analisados (watchlist de 16 primeiro, depois 14 pendentes de 10/12; limite de tempo ~15 min; as contas HFT consomem a maior parte do tempo). Sem HTTP 429.

## Resumo
- Wallets no ranking: 15 — ELITE CONSISTENTE 2, EM OBSERVAÇÃO 8, RENTÁVEIS RECENTES 2, ALTO RISCO 1, DADOS INSUFICIENTES 2.
- Mudanças de classe vs 10 dez: **0x541e EM OBSERVAÇÃO → ELITE CONSISTENTE** (volta a cumprir todos os critérios; classe instável perto do limiar); **0x6041 ELITE CONSISTENTE → EM OBSERVAÇÃO**; **0xf220 e 0xbc26 ALTO RISCO → EM OBSERVAÇÃO** (alavancagem efetiva recalculada < 10x com valores de conta atualizados; aproximação sensível a contas unificadas). Sai da watchlist: 0xfb8c34… (fator de lucro < 1,3; sem posições). Entra: nenhuma.
- ELITE CONSISTENTE hoje: 0x541e077a… e 0xbbcb0c0a….

## Ranking

| # | Wallet | Classe (10 dez) | Classe (11 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ALTO RISCO | **ALTO RISCO** | 99.6 | $534k / $2.44M / $3.77M | $384k | 104% | 8.7 | 75% | 0.7% | 12/12 | 2.6 d | 668 | 2.7x |
| 2 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 91.1 | −$135k / $55k / $634k | $3.20M | 12% | 4.8 | 87% | 2.6% | 6/7 | 12 h | 158 | 0.9x |
| 3 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 89.6 | $25k / $120k / $124k | $201k | 196% | >100 | 98% | 0.1% | 7/7 | N/D | 188 | 0.9x |
| 4 | `0x1c9e242d85fc0e4376ad1ea56143b9fdf9f61017` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 84.4 | $99k / $228k / $333k | $28k | 7% | 15.6 | 92% | 0.5% | 5/7 | 10 h | 117 | 0.5x |
| 5 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE CONSISTENTE | **EM OBSERVAÇÃO** | 84.2 | −$0k / $574k / $798k | $420k | 37% | 11.2 | 78% | 1.7% | 7/12 | 27 h | 50 | 3.3x |
| 6 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **EM OBSERVAÇÃO** | 82.5 | $244k / $782k / $1.68M | −$28k | 100% | 3.2 | 70% | 23.1% | 8/12 | 31 h | 470 | 8.9x |
| 7 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 76.8 | $112k / $1.60M / $2.13M | $5.41M | 14% | 27.2 | 62% | 0.2% | 5/11 | 9 h | 148 | 0.9x |
| 8 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | EM OBSERVAÇÃO | **ELITE CONSISTENTE** | 76.8 | $0k / $1.19M / $2.28M | $30k | 193% | 7.6 | 49% | 13.6% | 8/12 | 2.8 d | 1164 | 0.7x |
| 9 | `0x015354106478dda69c4aae3c0cf801290b738052` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 70.2 | $1k / $1.97M / $3.52M | $248k | 36% | 6.2 | 89% | 7.0% | 4/8 | 1 h | 70 | 0.9x |
| 10 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 69.8 | −$9k / $535k / $1.13M | $33k | 26% | 2.1 | 50% | 8.6% | 8/12 | 44 h | 102 | 0.3x |
| 11 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | ALTO RISCO | **EM OBSERVAÇÃO** | 69.5 | −$4k / $271k / $363k | $97k | 79% | 2.6 | 49% | 13.8% | 6/13 | 17 h | 221 | 0.9x |
| 12 | `0x9c16bc8f1104e4d2f72267eb981fa12de7cc4a6f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 67.4 | $697k / $847k / $742k | $418k | 76% | 3.0 | 54% | 12.3% | 6/12 | 8.0 d | 56 | 4.5x |
| 13 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 67.2 | −$0k / $52k / $1.12M | $5.67M | 14% | 4.2 | 62% | 1.4% | 6/11 | 21.1 d | 24 | 2.4x |
| 14 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 67.1 | $249k / $1.46M / $1.87M | $450k | 108% | 5.7 | 58% | 9.8% | 5/12 | 5.4 d | 24 | 1.0x |
| 15 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 67.0 | $0k / $257k / $288k | $122k | 4% | 2.6 | 70% | 1.9% | 5/10 | 45 h | 280 | 1.0x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | liquidações da própria conta nos 90d (53 fills de liquidação); mantém-se ALTO RISCO; restantes métricas de topo |
| `0xfce053a5…` | histórico de atividade de 81 dias (< 90) e PnL realizado 90d > 0 |
| `0xa4be91ac…` | histórico de atividade de 49 dias (< 90) e PnL realizado 90d > 0 |
| `0x1c9e242d…` | rentável mas não cumpre todos os critérios ELITE |
| `0x6041f881…` | rentável mas não cumpre todos os critérios ELITE |
| `0xf220c9b7…` | rentável mas não cumpre todos os critérios ELITE |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0x541e077a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0x01535410…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xbc26aa64…` | rentável mas não cumpre todos os critérios ELITE |
| `0x9c16bc8f…` | rentável mas não cumpre todos os critérios ELITE |
| `0x5f94a519…` | 24 trades de fecho (< 50) em 90d |
| `0xed48b856…` | 24 trades de fecho (< 50) em 90d |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.
