# Ranking Hyperliquid Smart Money (wallets consistentes) — 2026-12-06 (19:30–20:05 Lisboa)

Fontes: **0xArchive** (posições do núcleo e HIP-3 `dex=xyz` às 19:27–19:34 Lisboa; resumo de mercado e candles diários de BTC, ETH, HYPE, SOL, XMR, VVV, PURR e dos mercados HIP-3 xyz:GOLD, XYZ100, ANT, BRENTOIL, SP500, JPY e HOOD). **API pública da Hyperliquid** como fallback: leaderboard, fills a 90 dias, `portfolio`, preços de liquidação e as posições do núcleo de 0x888e e 0x5f94 (o 0xArchive/gateway truncou a resposta acima de ~20 KB). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Contexto: corrida de recuperação pedida pelo utilizador, com dados atuais. O mercado está em queda forte: BTC $46,1k (53,4k a 3 dez; máximo de 14 dias ~$64,6k a 23 nov; mínimo de 5 dez $40,8k), ETH $1 437,9 (1 624,6 a 3 dez), HYPE $62,5 (65,6), SOL $61,8, XMR $299,9 (357,5). Preços do 0xArchive às 19:33 Lisboa.

Metodologia: igual à de 2026-12-02/03/05. Wallet Score 0–100 (consistência 22, fator de lucro 16, drawdown 16, win rate 10, ROI 90d 10, holding 10, frequência 5, amostra 6, recência 5). Referência: 90 dias e ≥50 trades. Exclui vaults, HFT/MM puro (> 8 000 fills em 90d), contas com liquidações da própria conta e perfis de risco extremo. Classes: ELITE CONSISTENTE / RENTÁVEIS RECENTES / ALTO RISCO / EM OBSERVAÇÃO / DADOS INSUFICIENTES. Sem pressuposto de tamanho ou de risco por trade.

Corrida: leaderboard fresco (1 942 contas elegíveis), 75 candidatas. As 14 wallets da watchlist foram refrescadas primeiro e as outras 31 candidatas até ao corte de tempo (45 de 75 analisadas em ~17 min; sem HTTP 429). Nenhuma candidata nova passou os filtros com score ≥ 50 (as novas falharam por HFT, PnL ≤ 0, liquidações da própria conta ou poucas semanas ativas). `0x6921…da21` (3 dez) estava nas candidatas mas ficou por analisar no corte de tempo (N/D).

## Top wallets consistentes (PnL realizado separado do não realizado)

| # | Wallet | Classe (3 dez) | Classe (6 dez) | Score | PnL realizado 7d / 30d / 90d | PnL não realizado (agora) | ROI 90d | PF | Win rate | Max DD | Semanas + | Holding típico (mediana) | Trades 90d | Alav. efetiva |
|---|---|---|---|---:|---|---:|---:|---:|---:|---:|---|---|---:|---:|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | ELITE | **ELITE CONSISTENTE** | 99.6 | $414k / $2.07M / $3.30M | $396k | 98% | 8.2 | 78% | 0.7% | 12/12 | 44 h | 577 | 7.0x (≈7–11x, aprox.) |
| 2 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | RENTÁVEIS RECENTES | **RENTÁVEIS RECENTES** | 90.0 | $42k / $119k / $121k | $176k | 183% | >100 | 98% | 0.1% | 6/6 | N/D | 186 | 0.9x |
| 3 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 89.1 | $42k / $189k / $663k | $3.07M | 13% | 5.9 | 95% | 2.1% | 6/7 | 12 h | 146 | 1.2x |
| 4 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | ALTO RISCO | **ALTO RISCO** | 86.3 | $666k / $589k / $1.59M | $669k | 85% | 3.0 | 68% | 20.9% | 9/12 | 31 h | 514 | 17.3x |
| 5 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | ELITE | **ELITE CONSISTENTE** | 85.3 | $108k / $607k / $826k | $500k | 38% | 11.5 | 81% | 1.7% | 8/12 | 15.1 d | 57 | 5.0x |
| 6 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | EM OBSERVAÇÃO | **ELITE CONSISTENTE** | 75.9 | $0k / $1.33M / $2.27M | $123k | 177% | 7.2 | 46% | 12.5% | 8/12 | 3.4 d | 1239 | 0.7x |
| 7 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 75.4 | $1.14M / $1.57M / $2.11M | $4.37M | 14% | 25.3 | 62% | 0.2% | 5/12 | 6 h | 149 | 1.0x |
| 8 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | ELITE | **ELITE CONSISTENTE** | 74.3 | $98k / $817k / $1.41M | $27k | 31% | 2.4 | 52% | 8.2% | 8/12 | 47 h | 103 | 3.1x |
| 9 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 72.0 | −$40k / $292k / $369k | −$13k | 93% | 2.7 | 48% | 14.9% | 7/12 | 18 h | 224 | 1.0x |
| 10 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 69.5 | −$0k / $257k / $288k | $63k | 4% | 2.6 | 70% | 1.9% | 5/11 | 2.4 d | 280 | 1.8x |
| 11 | `0x8e096995c3e4a3f0bc5b3ea1cba94de2aa4d70c9` | — | **DADOS INSUFICIENTES** | 66.5 | $991k / $1.55M / $1.56M | $4.28M | 36% | 6.0 | 23% | 6.0% | 3/6 | 2 h | 1212 | 1.0x |
| 12 | `0xed48b856556a69c7c40229c9c4c829b909257c9b` | — | **DADOS INSUFICIENTES** | 65.7 | $84k / $1.16M / $1.63M | $398k | 92% | 5.1 | 55% | 9.6% | 5/12 | 5.4 d | 22 | 1.2x |
| 13 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | EM OBSERVAÇÃO | **EM OBSERVAÇÃO** | 59.1 | −$29k / $37k / $23k | $0k | 7% | 1.3 | 69% | 8.6% | 6/10 | 14 h | 52 | N/D |
| 14 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | DADOS INSUF. | **DADOS INSUFICIENTES** | 57.9 | −$1k / $327k / $922k | $5.50M | 10% | 2.7 | 60% | 3.6% | 6/11 | 35.2 d | 25 | 7.2x |

Notas: PF `>100` na #2 (`0xa4be…`) vem de perdas quase nulas em 45 dias de histórico (RENTÁVEIS RECENTES; não comparável a amostras longas). A #1 (`0x888e…`) é conta unificada: a alavancagem efetiva é **aproximada** — ≈7,0x com o valor de conta unificado do 0xArchive ($1,42M) e 11,3x contando só o núcleo ($883k); foi classificada com o valor unificado (ELITE CONSISTENTE), mas está no limiar dos 10x. A #4 (`0xf220…`) é ALTO RISCO mesmo somando o valor do dex HIP-3 (17x; colateral negativo). A #11 (`0x8e09…`) tem fills só de 69 dos 90 dias (alta frequência, holding mediano 2 h). O PF e a win rate da #6 (`0x541e…`) refletem 1 239 trades (winrate 46%, PF 7,2).

## Alterações face a 3 de dezembro (23:23 Lisboa) e a 5 de dezembro (09:25 Lisboa)

- **Classes:** `0x888e…` ELITE (3 dez) → ALTO RISCO (5 dez) → ELITE CONSISTENTE agora (alavancagem aproximada, ver nota). `0xbc26…` EM OBSERVAÇÃO (era ALTO RISCO a 5 dez). `0x541e…` passou de EM OBSERVAÇÃO (3 dez) a ELITE CONSISTENTE. `0xbbcb…`, `0x6041…` mantêm ELITE; `0xa4be…` RENTÁVEIS RECENTES; `0xf220…` ALTO RISCO.
- **Ideia principal de 3 dez (ETH short de `0xbbcb…`, entrada $1 687,4):** a wallet fechou-a a 04/12 22:50 com ~+$25,6k realizados (ETH caiu de $1 628 para ~$1 438). Hoje `0xbbcb…` só tem xyz:GOLD long ($418k); fechou HYPE short com −$99,4k (05/12 17:23), ZEC long +$66,8k e xyz:SOXL long +$165,5k (04/12).
- **XMR long de `0xfb8c…` (−7,2% a 3 dez):** fechado a 06/12 11:19 com −$28,8k realizados; a wallet está flat. O XMR short de `0xd2b2…` (entrada $375,9) está agora +19,7% a favor.
- **Mercado:** BTC −13,7% face a 3 dez ($53 420 → $46,1k). `0x6041…` mantém o BTC short de $82,4k (+44%, > 90 dias; reduziu 13 vezes em 7d). `0x8e09…` (BTC short $10,7M, +28,5%, > 90 dias) comprou $2,7M de volta nas últimas 24h (cobertura). Em sentido contrário, `0xceec…` e `0xfce0…` abriram BTC long a 3 dez (entradas médias $48,3k e $54,3k, ambas a perder) e as wallets de score alto mas ALTO RISCO (`0xf220…`, `0x888e…`) abriram BTC long em 44,35–44,5k a 5–6 dez (hoje +3,7% a +4,5%).
- **Aberturas novas desde 5 dez:** `0xbc26…` fechou BTC e ETH long a 06/12 13:21 (+$2,6k e +$9,3k) e mantém xyz:SP500 short e xyz:XYZ100 short alavancados; `0x888e…` aumenta um short de STRK a perder (−27,8%; 173 reforços em 24h).

## Limitações

- Posições do núcleo de `0x888e…` e `0x5f94…`: fallback da API da Hyperliquid (o 0xArchive truncou a resposta). HIP-3 só via `venue=hip3` (`dex=xyz`); outros dexes HIP-3 não foram consultados.
- Candles de 14 dias e volume/OI refrescados só para os mercados das posições das wallets não-ALTO-RISCO com notional relevante (lista acima); STRK, MINIMAX, SOXL, SOXS e restantes mercados menores ficam com liquidez N/D e, por isso, SÓ OBSERVAR.
- Volume 24h de mercados HIP-3 de fim de semana (ex.: xyz:GOLD $8,9M) está deprimido; a liquidez normal é maior.
- Acordo entre wallets só entre as 14 da watchlist (não há top 25 novo).
- A análise ficou a 45 de 75 candidatas por limite de tempo (~30 min).
