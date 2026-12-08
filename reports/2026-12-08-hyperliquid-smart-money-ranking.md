# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-08)

_Gerado a 8 dez 2026, ~09:45 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing nem limite de risco por trade._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) e totais de conta das 17 wallets acompanhadas (snapshot 8 dez ~09:20–09:35), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias de 42 mercados.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias e portfolio (métricas).
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1926 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d ou frequência HFT), PnL ≤ 0, PF < 1,3, DD ≥ 35%, < 6 semanas ativas. Liquidações da própria conta: wallets da watchlist ficam visíveis como ALTO RISCO; candidatos novos são excluídos.
- Classes (exatamente uma): ELITE CONSISTENTE (PF ≥ 1,5; ≥ 60% semanas positivas; DD < 20%; ≥ 50 trades; histórico ≥ 90d), RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO (alavancagem efetiva ≥ 10x, DD ≥ 25%, liquidações ou PnL ≤ 0), EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ capital (núcleo + HIP-3, ou colateral unificado quando maior). Aproximada.
- Screen: 36 de 80 candidatos analisados (watchlist de 14 primeiro, depois 22 pendentes da corrida de 7/12; limite de tempo). Sem HTTP 429.

## Resumo
- Wallets no ranking: 16 — ELITE CONSISTENTE 2, EM OBSERVAÇÃO 8, RENTÁVEIS RECENTES 2, ALTO RISCO 2, DADOS INSUFICIENTES 2.
- Mudanças de classe vs 7 dez: **0x888e ELITE → ALTO RISCO** (liquidação da própria conta a 07/12 no long xyz:SOXL, ≈ −$11,9k; PF 8,5, DD 0,7% e 13/13 semanas positivas mantêm-se); **0x6041 EM OBSERVAÇÃO → ELITE** (8/13 semanas +); **0xbc26 ELITE → EM OBSERVAÇÃO** (7/13 semanas +; alavancagem efetiva corrigida para ~1x com colateral unificado); **0x541e ELITE → EM OBSERVAÇÃO**; **0xfce0 EM OBSERVAÇÃO → RENTÁVEIS RECENTES** (78 dias de histórico).
- Entram: 0x015354…, 0x9c16bc…, 0x1c9e24… (EM OBSERVAÇÃO). Sai: 0x8e0969… (menos de 6 semanas ativas na janela).
- ELITE CONSISTENTE hoje: 0x6041f881… e 0xbbcb0c0a….

## Ranking

| # | Wallet | Classe (7 dez) | Classe (8 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ELITE CONSISTENTE | **ALTO RISCO** | 99.6 | $536k / $2.36M / $3.59M | $418k | 105% | 8.5 | 78% | 0.7% | 13/13 | 2.0 d | 620 | 6.5x |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $40k / $122k / $124k | $179k | 212% | >100 | 98% | 0.1% | 6/6 | N/D | 188 | 0.9x |
| 3 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **ALTO RISCO** | 86.9 | $776k / $809k / $1.74M | $387k | 94% | 3.2 | 68% | 21.0% | 10/13 | 31 h | 510 | 31.3x |
| 4 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | EM OBSERVAÇÃO | **ELITE CONSISTENTE** | 83.4 | $108k / $574k / $826k | $443k | 38% | 11.5 | 81% | 1.7% | 8/13 | 15.1 d | 57 | 4.2x |
| 5 | `0x1c9e242d85fc0e4376ad1ea56143b9fdf9f61017` | — (nova) | **EM OBSERVAÇÃO** | 79.7 | $110k / $227k / $332k | −$0k | 7% | 15.5 | 90% | 0.5% | 5/8 | 10 h | 86 | 9.9x |
| 6 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 78.5 | $995k / $1.57M / $2.11M | $5.35M | 14% | 25.3 | 62% | 0.2% | 6/12 | 6 h | 148 | 1.0x |
| 7 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 76.9 | $54k / $808k / $1.39M | $4k | 30% | 2.4 | 51% | 8.2% | 9/12 | 44 h | 105 | 1.3x |
| 8 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | EM OBSERVAÇÃO | **RENTÁVEIS RECENTES** | 76.1 | −$67k / $82k / $661k | $3.17M | 13% | 5.8 | 90% | 2.2% | 3/8 | 12 h | 154 | 1.0x |
| 9 | `0x015354106478dda69c4aae3c0cf801290b738052` | — (nova) | **EM OBSERVAÇÃO** | 72.2 | $1k / $1.97M / $3.52M | $575k | 36% | 6.2 | 85% | 7.1% | 4/7 | 1 h | 73 | 1.1x |
| 10 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | ELITE CONSISTENTE | **EM OBSERVAÇÃO** | 70.8 | $0k / $1.33M / $2.27M | $103k | 177% | 7.3 | 48% | 12.5% | 7/13 | 3.4 d | 1208 | 0.8x |
| 11 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | ELITE CONSISTENTE | **EM OBSERVAÇÃO** | 68.9 | −$53k / $279k / $357k | $1k | 90% | 2.5 | 48% | 14.8% | 7/13 | 18 h | 225 | 1.0x |
| 12 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 68.8 | $0k / $257k / $288k | $76k | 4% | 2.6 | 70% | 1.9% | 5/11 | 2.1 d | 280 | 1.6x |
| 13 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 68.0 | $217k / $1.29M / $1.76M | $304k | 99% | 5.4 | 57% | 9.6% | 5/11 | 5.4 d | 23 | 1.1x |
| 14 | `0x9c16bc8f1104e4d2f72267eb981fa12de7cc4a6f` | — (nova) | **EM OBSERVAÇÃO** | 62.5 | $695k / $847k / $726k | $357k | 76% | 2.9 | 52% | 12.8% | 4/11 | 8.0 d | 58 | 8.2x |
| 15 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 57.4 | −$29k / $37k / $23k | $0k | 7% | 1.3 | 69% | 8.5% | 5/9 | 14 h | 52 | N/D |
| 16 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 56.1 | −$1k / $327k / $922k | $5.28M | 10% | 2.7 | 60% | 3.6% | 6/12 | 35.2 d | 25 | 6.3x |

| Wallet | Motivo da classe |
|---|---|
| `0x888e000c…` | liquidação da própria conta a 07/12 ~12:48 (xyz:SOXL long, 53 fills liquidados, ≈ −$11,9k); restantes métricas de topo |
| `0xa4be91ac…` | histórico de atividade de 46 dias (< 90) e PnL realizado 90d > 0 |
| `0xf220c9b7…` | alavancagem efetiva atual 31.3x (≥ 10x) |
| `0x6041f881…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0x1c9e242d…` | rentável mas não cumpre todos os critérios ELITE |
| `0xceec4858…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbbcb0c0a…` | PF ≥ 1,5; ≥ 60% semanas positivas; drawdown < 20%; ≥ 50 trades; histórico ≥ 90d |
| `0xfce053a5…` | histórico de atividade de 78 dias (< 90) e PnL realizado 90d > 0 |
| `0x01535410…` | rentável mas não cumpre todos os critérios ELITE |
| `0x541e077a…` | rentável mas não cumpre todos os critérios ELITE |
| `0xbc26aa64…` | rentável mas não cumpre todos os critérios ELITE |
| `0xd2b2a8ab…` | rentável mas não cumpre todos os critérios ELITE |
| `0xed48b856…` | 23 trades de fecho (< 50) em 90d |
| `0x9c16bc8f…` | rentável mas não cumpre todos os critérios ELITE |
| `0xfb8c3414…` | rentável mas não cumpre todos os critérios ELITE |
| `0x5f94a519…` | 25 trades de fecho (< 50) em 90d |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.

## Lições desta corrida (não escritas em learning/journal.md: o ficheiro excede o limite de leitura do conector e reescrevê-lo apagaria entradas de outros bots)
- **Uma liquidação pontual numa wallet ELITE muda a classe, mesmo com métricas de topo.** 0x888e (PF 8,5; 13/13 semanas +) teve o long xyz:SOXL (aberto em flip a 07/12) liquidado ~4h40 depois; a perda foi pequena face ao capital, mas mostra alavancagem de posição agressiva em HIP-3 → ALTO RISCO e as suas ideias passam a SÓ OBSERVAR.
- **Alavancagem efetiva em contas com colateral unificado:** o cálculo só com a equity do núcleo deu 56,7x a 0xbc26; com colateral unificado dá ~1x. Usar sempre max(equity núcleo + HIP-3, colateral) antes de classificar.
