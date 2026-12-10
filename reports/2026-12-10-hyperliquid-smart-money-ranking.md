# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-10)

_Gerado a 10 dez 2026, ~09:45 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing nem limite de risco por trade._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) das wallets acompanhadas (snapshot 10 dez ~09:15–09:25), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias dos mercados com posições.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias, portfolio (métricas) e valores de conta (núcleo + xyz) usados para a alavancagem efetiva.
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1960 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d ou frequência HFT), PnL ≤ 0, PF < 1,3, DD ≥ 35%, < 6 semanas ativas, < 30% de semanas positivas. Liquidações da própria conta: wallets da watchlist ficam visíveis como ALTO RISCO; candidatos novos são excluídos.
- Classes (exatamente uma): ELITE CONSISTENTE (PF ≥ 1,5; ≥ 60% semanas positivas; DD < 20%; ≥ 50 trades; histórico ≥ 90d), RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO (alavancagem efetiva ≥ 10x, DD ≥ 25%, liquidações ou PnL ≤ 0), EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ capital (máximo entre núcleo + xyz, valor de conta 0xArchive e colateral). Aproximada; contas unificadas têm valores inconsistentes entre fontes.
- Screen: 38 de 79 candidatos analisados (watchlist de 17 primeiro, depois 21 pendentes de 9/12; limite de tempo ~16 min). Sem HTTP 429.

## Resumo
- Wallets no ranking: 16 — ELITE CONSISTENTE 2, EM OBSERVAÇÃO 7, RENTÁVEIS RECENTES 2, ALTO RISCO 3, DADOS INSUFICIENTES 2.
- Mudanças de classe vs 9 dez: **0x541e EM OBSERVAÇÃO (deixou de cumprir os critérios ELITE; classe instável perto do limiar)**; **0xbc26 EM OBSERVAÇÃO → ALTO RISCO** (alavancagem efetiva ~27x). Sai: 0x7f1e97… (falhou o critério de ≥ 30% de semanas positivas). Entra: nenhuma.
- ELITE CONSISTENTE hoje: 0x6041f881… e 0xbbcb0c0a….

## Ranking

| # | Wallet | Classe (9 dez) | Classe (10 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ALTO RISCO | **ALTO RISCO** | 99.6 | $544k / $2.36M / $3.69M | $536k | 101% | 9.1 | 78% | 0.7% | 13/13 | 2.8 d | 618 | 10.9x |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $30k / $122k / $124k | $181k | 187% | >100 | 98% | 0.1% | 6/7 | N/D | 188 | 0.9x |
| 3 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 88.3 | $108k / $574k / $798k | $437k | 37% | 11.2 | 78% | 1.7% | 9/13 | 27 h | 50 | 3.4x |
| 4 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 87.8 | −$135k / $55k / $634k | $3.20M | 12% | 4.8 | 87% | 2.7% | 5/7 | 12 h | 158 | 1.0x |
| 5 | `0x1c9e242d85fc0e4376ad1ea56143b9fdf9f61017` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 87.7 | $103k / $228k / $333k | $1k | 7% | 15.6 | 92% | 0.5% | 5/6 | 10 h | 117 | 5.0x |
| 6 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **ALTO RISCO** | 87.6 | $724k / $832k / $1.70M | $289k | 95% | 3.1 | 68% | 21.8% | 10/12 | 31 h | 507 | 27.9x |
| 7 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 76.9 | $764k / $1.60M / $2.13M | $4.35M | 14% | 27.2 | 63% | 0.2% | 5/11 | 9 h | 147 | 0.9x |
| 8 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 73.5 | −$5k / $643k / $1.34M | $5k | 31% | 2.3 | 51% | 8.6% | 9/13 | 44 h | 106 | 1.6x |
| 9 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | ELITE CONSISTENTE | **EM OBSERVAÇÃO** | 72.4 | $0k / $1.33M / $2.28M | $55k | 178% | 7.6 | 49% | 12.5% | 7/12 | 2.8 d | 1164 | 0.7x |
| 10 | `0x015354106478dda69c4aae3c0cf801290b738052` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 71.2 | $1k / $1.97M / $3.52M | $469k | 36% | 6.2 | 89% | 6.9% | 4/7 | 1 h | 70 | 1.5x |
| 11 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 69.6 | $217k / $1.40M / $1.76M | $364k | 100% | 5.4 | 57% | 9.7% | 6/12 | 5.4 d | 23 | 17.7x |
| 12 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 67.3 | −$0k / $327k / $1.12M | $5.70M | 14% | 4.2 | 62% | 1.4% | 6/11 | 21.1 d | 24 | 5.3x |
| 13 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 65.8 | $0k / $257k / $288k | $50k | 4% | 2.6 | 70% | 1.9% | 4/10 | 45 h | 280 | 1.7x |
| 14 | `0x9c16bc8f1104e4d2f72267eb981fa12de7cc4a6f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 64.8 | $695k / $847k / $726k | $371k | 74% | 2.9 | 52% | 12.3% | 6/13 | 8.0 d | 58 | 8.0x |
| 15 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | EM OBSERVAÇÃO | **ALTO RISCO** | 64.7 | −$54k / $275k / $347k | $16k | 82% | 2.4 | 48% | 14.9% | 5/13 | 18 h | 228 | 26.8x |
| 16 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 57.4 | −$29k / $37k / $24k | $0k | 7% | 1.3 | 71% | 8.5% | 5/9 | 15 h | 51 | 0.0x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | liquidações da própria conta nos 90d (53 fills de liquidação) e alavancagem efetiva ~10,9x; mantém-se ALTO RISCO; restantes métricas de topo |
| `0xa4be91ac…` | histórico de atividade de 48 dias (< 90) e PnL realizado 90d > 0 |
| `0x6041f881…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xfce053a5…` | histórico de atividade de 80 dias (< 90) e PnL realizado 90d > 0 |
| `0x1c9e242d…` | rentável mas não cumpre todos os critérios ELITE |
| `0xf220c9b7…` | alavancagem efetiva atual 27.9x (≥ 10x) |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0x541e077a…` | rentável mas não cumpre todos os critérios ELITE |
| `0x01535410…` | rentável mas não cumpre todos os critérios ELITE |
| `0xed48b856…` | 23 trades de fecho (< 50) em 90d |
| `0x5f94a519…` | 24 trades de fecho (< 50) em 90d |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |
| `0x9c16bc8f…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbc26aa64…` | alavancagem efetiva atual 26.8x (≥ 10x) |
| `0xfb8c3414…` | rentável mas não cumpre todos os critérios ELITE |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.
