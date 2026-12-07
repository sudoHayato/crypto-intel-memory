# Hyperliquid Smart Money — Ranking de wallets consistentes (2026-12-07)

_Gerado a 7 dez 2026, ~09:15 hora de Lisboa (UTC+0). Só leitura. Smart money = fonte de ideias, não cópia direta. Sem sizing._

## Fontes
- **0xArchive** (prioritária): posições atuais núcleo + HIP-3 (dex xyz) das 14 wallets (snapshot 7 dez ~08:45–08:55), resumo de mercado (preço, volume 24h, OI, funding) e velas diárias de 16 mercados.
- **API pública Hyperliquid** (`api.hyperliquid.xyz/info`): fills de 90 dias e portfolio (métricas), e posições do núcleo de 0x888e e 0x5f94 (resposta 0xArchive truncada pelo gateway).
- **Leaderboard público** (`stats-data.hyperliquid.xyz/Mainnet/leaderboard`): universo do screen (1 971 contas elegíveis).

## Método
- Janela de 90 dias, referência ≥ 50 trades de fecho. PnL realizado (líquido de comissões) separado do não realizado. ROI 90d = PnL realizado ÷ capital médio.
- Excluídos: vaults, HFT/MM puros (> 8 000 fills em 90d ou frequência HFT), liquidações da própria conta, PnL ≤ 0, PF < 1,3, DD ≥ 35%.
- Classes (exatamente uma): ELITE CONSISTENTE (PF ≥ 1,5; ≥ 60% semanas positivas; DD < 20%; ≥ 50 trades; histórico ≥ 90d), RENTÁVEIS RECENTES (< 90d de histórico), ALTO RISCO (alavancagem efetiva ≥ 10x, DD ≥ 25%, liquidações ou PnL ≤ 0), EM OBSERVAÇÃO, DADOS INSUFICIENTES (< 50 trades ou histórico truncado).
- Alavancagem efetiva = notional total ÷ capital (núcleo + HIP-3; em contas unificadas/portfolio usa-se o maior entre equity somada e colateral). Aproximada.
- Screen: watchlist (14) atualizada primeiro; depois 27 candidatos novos do leaderboard (41 de ~71, limite de tempo). Nenhum candidato novo passou os filtros. Sem HTTP 429.

## Resumo
- Wallets que passam os filtros: 14 — ELITE CONSISTENTE 4, EM OBSERVAÇÃO 5, RENTÁVEIS RECENTES 1, ALTO RISCO 1, DADOS INSUFICIENTES 3.
- Mudanças de classe vs 6 dez: **0x6041 ELITE → EM OBSERVAÇÃO** (semanas positivas 7/12 = 58%, abaixo dos 60%; restantes métricas excelentes: PF 11,5, DD 1,7%); **0xbc26 EM OBSERVAÇÃO → ELITE CONSISTENTE** (8/13 = 62% semanas positivas, PF 2,5, DD 14,8%). Ambas na fronteira dos 60%.
- 0xf220 continua ALTO RISCO (≈22x efetiva).

## Ranking

| # | Wallet | Classe (6 dez) | Classe (7 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 99.6 | $652k / $2.31M / $3.54M | $419k | 104% | 8.6 | 79% | 0.7% | 13/13 | 47 h | 611 | 6.0x |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $45k / $122k / $124k | $157k | 191% | >100 | 98% | 0.1% | 6/6 | N/D | 188 | 0.9x |
| 3 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **ALTO RISCO** | 86.8 | $711k / $673k / $1.65M | $586k | 89% | 3.1 | 68% | 20.9% | 10/13 | 31 h | 506 | 21.8x |
| 4 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE CONSISTENTE | **EM OBSERVAÇÃO** | 82.1 | $108k / $574k / $826k | $499k | 38% | 11.5 | 81% | 1.7% | 7/12 | 15.1 d | 57 | 5.1x |
| 5 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 80.3 | $1.15M / $1.57M / $2.11M | $4.34M | 14% | 25.3 | 62% | 0.2% | 6/11 | 6 h | 149 | 1.0x |
| 6 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 77.5 | $134k / $817k / $1.41M | $26k | 31% | 2.4 | 52% | 8.2% | 9/12 | 47 h | 103 | 0.8x |
| 7 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 75.6 | −$2k / $146k / $629k | $2.89M | 12% | 4.7 | 91% | 1.9% | 4/9 | 12 h | 151 | 1.1x |
| 8 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | ELITE CONSISTENTE | **ELITE CONSISTENTE** | 73.7 | $0k / $1.33M / $2.27M | $116k | 177% | 7.2 | 46% | 12.5% | 8/13 | 3.4 d | 1239 | 0.7x |
| 9 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | EM OBSERVAÇÃO | **ELITE CONSISTENTE** | 71.3 | −$57k / $275k / $352k | $8k | 89% | 2.5 | 47% | 14.8% | 8/13 | 18 h | 230 | 1.0x |
| 10 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 69.2 | −$0k / $257k / $288k | $62k | 4% | 2.6 | 70% | 1.9% | 5/11 | 2.4 d | 280 | 1.6x |
| 11 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 68.9 | $84k / $1.16M / $1.63M | $432k | 92% | 5.1 | 55% | 9.6% | 5/10 | 5.4 d | 22 | 1.2x |
| 12 | `0x8e096995c3e4a3f0bc5b3ea1cba94de2aa4d70c9` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 66.6 | $991k / $1.55M / $1.56M | $3.72M | 36% | 6.0 | 23% | 6.1% | 3/6 | 2 h | 1212 | 0.9x |
| 13 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 57.4 | −$29k / $37k / $23k | $0k | 7% | 1.3 | 69% | 8.6% | 5/9 | 14 h | 52 | 0.0x |
| 14 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUFICIENTES | **DADOS INSUFICIENTES** | 56.1 | −$1k / $327k / $922k | $5.54M | 10% | 2.7 | 60% | 3.5% | 6/12 | 35.2 d | 25 | 7.0x |

Notas: PnL em USD. "Semanas +" = semanas positivas / semanas ativas em 90d. Holding = mediana por trade. N/D = dado indisponível.
