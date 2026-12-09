# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-09)

_Gerado a 9 dez 2026, ~09:45 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing nem limite de risco por trade._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) das wallets acompanhadas (snapshot 9 dez ~09:10–09:20), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias dos mercados com posições.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias, portfolio (métricas) e valores de conta (núcleo + xyz) usados para a alavancagem efetiva.
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1924 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d ou frequência HFT), PnL ≤ 0, PF < 1,3, DD ≥ 35%, < 6 semanas ativas. Liquidações da própria conta: wallets da watchlist ficam visíveis como ALTO RISCO; candidatos novos são excluídos.
- Classes (exatamente uma): ELITE CONSISTENTE (PF ≥ 1,5; ≥ 60% semanas positivas; DD < 20%; ≥ 50 trades; histórico ≥ 90d), RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO (alavancagem efetiva ≥ 10x, DD ≥ 25%, liquidações ou PnL ≤ 0), EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ capital (máximo entre valor de conta 0xArchive, colateral e núcleo + xyz). Aproximada; contas unificadas têm valores inconsistentes entre fontes (0xbc26 mantém o valor de ontem).
- Screen: 32 de 76 candidatos analisados (watchlist de 16 primeiro, depois 16 pendentes da corrida de 8/12; limite de tempo ~16 min). Sem HTTP 429.

## Resumo
- Wallets no ranking: 17 — ELITE CONSISTENTE 3, EM OBSERVAÇÃO 8, RENTÁVEIS RECENTES 2, ALTO RISCO 2, DADOS INSUFICIENTES 2.
- Mudanças de classe vs 8 dez: **0x541e EM OBSERVAÇÃO → ELITE CONSISTENTE**. Entra: 0x7f1e97… (EM OBSERVAÇÃO). Nenhuma sai.
- ELITE CONSISTENTE hoje: 0x6041f881…, 0x541e077a… e 0xbbcb0c0a….

## Ranking

| # | Wallet | Classe (8 dez) | Classe (9 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ALTO RISCO | **ALTO RISCO** | 99.6 | $521k / $2.39M / $3.62M | $684k | 101% | 8.8 | 78% | 0.7% | 13/13 | 2.5 d | 626 | 5.1x |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $39k / $122k / $124k | $174k | 191% | >100 | 98% | 0.1% | 6/6 | N/D | 188 | 0.9x |
| 3 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 88.6 | $108k / $574k / $816k | $439k | 38% | 11.4 | 79% | 1.7% | 9/13 | 27 h | 52 | 4.2x |
| 4 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **ALTO RISCO** | 86.7 | $776k / $809k / $1.74M | $295k | 95% | 3.2 | 68% | 21.3% | 10/13 | 31 h | 508 | 28.4x |
| 5 | `0x1c9e242d85fc0e4376ad1ea56143b9fdf9f61017` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 81.0 | $103k / $228k / $333k | −$1k | 7% | 15.6 | 92% | 0.5% | 5/8 | 10 h | 117 | 5.8x |
| 6 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 75.7 | −$135k / $55k / $634k | $3.21M | 13% | 4.8 | 87% | 2.7% | 3/8 | 12 h | 158 | 0.9x |
| 7 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 75.2 | $744k / $1.57M / $2.10M | $4.86M | 14% | 25.2 | 62% | 0.2% | 5/12 | 6 h | 147 | 1.0x |
| 8 | `0x7f1e97d8eb3ddb8659cb59d611becc438f89b7a2` | — (nova) | **EM OBSERVAÇÃO** | 74.7 | −$10k / $304k / $309k | $157k | 106% | 8.1 | 67% | 3.6% | 4/12 | 14 h | 55 | 9.1x |
| 9 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | EM OBSERVAÇÃO | **ELITE CONSISTENTE** | 74.0 | $0k / $1.33M / $2.28M | $79k | 178% | 7.5 | 49% | 12.5% | 8/13 | 2.8 d | 1170 | 0.7x |
| 10 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 73.7 | $14k / $760k / $1.39M | −$10k | 32% | 2.4 | 51% | 8.6% | 8/12 | 44 h | 105 | 1.4x |
| 11 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 73.5 | $217k / $1.29M / $1.76M | $357k | 100% | 5.4 | 57% | 9.7% | 6/10 | 5.4 d | 23 | 1.1x |
| 12 | `0x015354106478dda69c4aae3c0cf801290b738052` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 69.0 | $1k / $1.97M / $3.52M | $679k | 36% | 6.2 | 85% | 6.9% | 4/8 | 1 h | 73 | 1.5x |
| 13 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 68.3 | $0k / $257k / $288k | $91k | 4% | 2.6 | 70% | 1.9% | 5/11 | 2.1 d | 280 | 1.6x |
| 14 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 66.3 | −$45k / $279k / $357k | $11k | 86% | 2.5 | 48% | 14.2% | 6/13 | 18 h | 225 | 1.3x |
| 15 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 65.4 | −$0k / $327k / $1.12M | $5.50M | 14% | 4.2 | 62% | 1.4% | 6/12 | 21.1 d | 24 | 5.5x |
| 16 | `0x9c16bc8f1104e4d2f72267eb981fa12de7cc4a6f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 64.5 | $695k / $847k / $726k | $356k | 77% | 2.9 | 52% | 12.9% | 5/11 | 8.0 d | 58 | 8.2x |
| 17 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 55.7 | −$29k / $37k / $24k | $0k | 7% | 1.3 | 71% | 8.5% | 4/8 | 14 h | 51 | 0.0x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | liquidação da própria conta a 07/12 ~12:48 (xyz:SOXL long, ≈ −$11,9k); mantém-se ALTO RISCO; restantes métricas de topo |
| `0xa4be91ac…` | histórico de atividade de 47 dias (< 90) e PnL realizado 90d > 0 |
| `0x6041f881…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xf220c9b7…` | alavancagem efetiva atual 28.4x (≥ 10x) |
| `0x1c9e242d…` | rentável mas não cumpre todos os critérios ELITE |
| `0xfce053a5…` | histórico de atividade de 79 dias (< 90) e PnL realizado 90d > 0 |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0x7f1e97d8…` | rentável mas não cumpre todos os critérios ELITE |
| `0x541e077a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xed48b856…` | 23 trades de fecho (< 50) em 90d |
| `0x01535410…` | rentável mas não cumpre todos os critérios ELITE |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbc26aa64…` | rentável mas não cumpre todos os critérios ELITE |
| `0x5f94a519…` | 24 trades de fecho (< 50) em 90d |
| `0x9c16bc8f…` | rentável mas não cumpre todos os critérios ELITE |
| `0xfb8c3414…` | rentável mas não cumpre todos os critérios ELITE |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.
