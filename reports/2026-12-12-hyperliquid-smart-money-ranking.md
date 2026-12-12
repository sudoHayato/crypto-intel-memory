# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-12)

_Gerado a 12 dez 2026, ~09:45 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing nem limite de risco por trade._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) das wallets acompanhadas (snapshot 12 dez ~09:15–09:35 hora de Lisboa), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias dos mercados com posições.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias e portfolio (métricas).
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1884 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d), PnL ≤ 0, PF < 1,3, DD ≥ 35%, < 6 semanas ativas, < 30% de semanas positivas. Liquidações da própria conta: wallets da watchlist ficam visíveis como ALTO RISCO; candidatos novos são excluídos.
- Classes (exatamente uma): ELITE CONSISTENTE, RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO, EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ valor de conta devolvido pela 0xArchive; aproximada e N/D quando a conta não é devolvida (contas unificadas dão valores inconsistentes entre fontes).
- Screen: 36 de 80 candidatos analisados (watchlist de 15 primeiro, depois 21 pendentes de 11/12; limite de tempo ~16 min; as contas HFT consomem a maior parte do tempo). Sem HTTP 429.

## Resumo
- Wallets no ranking: 17 — ELITE CONSISTENTE 2, EM OBSERVAÇÃO 8, RENTÁVEIS RECENTES 3, ALTO RISCO 1, DADOS INSUFICIENTES 3.
- Mudanças vs 11 dez: **sem mudanças de classe nas 15 wallets anteriores**. Entram 2 wallets vindas dos pendentes: **0xccaeb98c… (RENTÁVEIS RECENTES**, 82 dias de histórico, 65 trades) e **0x0cacfc8c… (DADOS INSUFICIENTES**, 36 trades de fecho). Nenhuma sai.
- ELITE CONSISTENTE hoje: 0x541e077a… e 0xbbcb0c0a….

## Ranking

| # | Wallet | Classe (11 dez) | Classe (12 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ALTO RISCO | **ALTO RISCO** | 99.6 | $572k / $2.42M / $3.79M | $569k | 109% | 8.8 | 76% | 0.7% | 12/12 | 2.3 d | 672 | 8.3x |
| 2 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 91.1 | −$135k / $55k / $634k | $3.12M | 12% | 4.8 | 87% | 2.6% | 6/7 | 12 h | 158 | 1.0x |
| 3 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $19k / $120k / $126k | $189k | 203% | >100 | 98% | 0.1% | 7/7 | N/D | 191 | 0.9x |
| 4 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 85.9 | $262k / $799k / $1.70M | $214k | 99% | 3.2 | 70% | 22.7% | 9/12 | 31 h | 472 | N/D |
| 5 | `0x1c9e242d85fc0e4376ad1ea56143b9fdf9f61017` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 84.7 | $115k / $244k / $349k | $6k | 8% | 16.3 | 93% | 0.5% | 5/7 | 10 h | 122 | 1.1x |
| 6 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 84.3 | −$0k / $574k / $798k | $349k | 38% | 11.2 | 78% | 1.7% | 7/12 | 27 h | 50 | 3.3x |
| 7 | `0x015354106478dda69c4aae3c0cf801290b738052` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 78.0 | −$0k / $1.97M / $3.52M | $515k | 36% | 6.2 | 89% | 6.8% | 5/7 | 1 h | 70 | 1.5x |
| 8 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 77.4 | −$0k / $1.19M / $2.28M | $0k | 193% | 7.6 | 50% | 13.6% | 8/13 | 2.4 d | 1143 | N/D |
| 9 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 75.3 | $20k / $1.60M / $2.13M | $5.00M | 14% | 27.2 | 62% | 0.2% | 5/12 | 9 h | 148 | 0.9x |
| 10 | `0xccaeb98ce9ca54f76bf0029cf9f12c894e253dd6` | — (nova) | **RENTÁVEIS RECENTES** | 74.9 | $176k / $571k / $553k | $144k | 66% | 31.9 | 68% | 2.2% | 3/10 | 43 h | 65 | 0.9x |
| 11 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 72.9 | −$4k / $275k / $366k | $50k | 81% | 2.6 | 50% | 14.0% | 7/13 | 17 h | 217 | N/D |
| 12 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 72.6 | $204k / $580k / $492k | −$124k | 7% | 3.7 | 79% | 1.9% | 5/11 | 2.1 d | 403 | 2.8x |
| 13 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 69.8 | −$78k / $470k / $1.13M | −$17k | 26% | 2.1 | 50% | 8.6% | 8/12 | 44 h | 102 | 1.6x |
| 14 | `0x9c16bc8f1104e4d2f72267eb981fa12de7cc4a6f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 67.1 | $505k / $847k / $742k | $435k | 75% | 3.0 | 54% | 12.1% | 6/12 | 8.0 d | 56 | 7.1x |
| 15 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 66.9 | $249k / $1.46M / $1.87M | $277k | 110% | 5.7 | 58% | 10.0% | 5/12 | 5.4 d | 24 | N/D |
| 16 | `0x0cacfc8c96b84bc5698fcdcb5ffd536b4a246170` | — (nova) | **DADOS INSUFICIENTES** | 63.4 | $471k / $501k / $445k | $0k | 96% | 6.9 | 61% | 11.9% | 4/9 | 18.8 d | 36 | N/D |
| 17 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 59.7 | −$66k / −$14k / $1.05M | $5.79M | 13% | 3.6 | 60% | 1.4% | 6/11 | 35.2 d | 25 | 5.4x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | liquidações da própria conta nos 90d (53 fills de liquidação); mantém-se ALTO RISCO; restantes métricas de topo |
| `0xfce053a5…` | histórico de atividade de 82 dias (< 90) e PnL realizado 90d > 0 |
| `0xa4be91ac…` | histórico de atividade de 50 dias (< 90) e PnL realizado 90d > 0 |
| `0xf220c9b7…` | rentável mas não cumpre todos os critérios ELITE |
| `0x1c9e242d…` | rentável mas não cumpre todos os critérios ELITE |
| `0x6041f881…` | rentável mas não cumpre todos os critérios ELITE |
| `0x01535410…` | rentável mas não cumpre todos os critérios ELITE |
| `0x541e077a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0xccaeb98c…` | histórico de atividade de 82 dias (< 90) e PnL realizado 90d > 0 |
| `0xbc26aa64…` | rentável mas não cumpre todos os critérios ELITE |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0x9c16bc8f…` | rentável mas não cumpre todos os critérios ELITE |
| `0xed48b856…` | 24 trades de fecho (< 50) em 90d |
| `0x0cacfc8c…` | 36 trades de fecho (< 50) em 90d |
| `0x5f94a519…` | 25 trades de fecho (< 50) em 90d |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.
