# Ranking Hyperliquid Smart Money (wallets consistentes) — 2026-12-03 (23:23 Lisboa)

Fontes: 0xArchive (posições do núcleo às 23:02–23:14 Lisboa; resumo de mercado de BTC, ETH, HYPE, XMR, SOL, ZEC, TRUMP, PURR e VVV às 23:19 Lisboa; candles diários de BTC, ETH, HYPE e XMR). API pública da Hyperliquid (fills a 90 dias, portfolio, preços de liquidação; posições de 0x888e e 0x5f94 porque o 0xArchive/gateway trunca respostas >~20 KB; posições HIP-3 via clearinghouse `dex=xyz`; volume/OI/funding dos restantes mercados, incluindo HIP-3). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver a Página e `watchlist.json`). Wallet Score 0–100 (consistência 22, fator de lucro 16, drawdown 16, win rate 10, ROI 90d 10, holding 10, frequência 5, amostra 6, recência 5). Sem pressuposto de tamanho ou de risco por trade. Classes: ELITE CONSISTENTE / RENTÁVEIS RECENTES / ALTO RISCO / EM OBSERVAÇÃO / DADOS INSUFICIENTES.

Corrida: o rastreio das ~09:00 Lisboa (leaderboard reutilizado desta pasta `copy_20261203T0900Z`, sem novo leaderboard à noite) ficou completo — 1 879 contas elegíveis, conjunto de 398, 80 candidatas analisadas, 13 passaram os filtros com score ≥ 50. Posições e preços foram refrescados às 23:02–23:22 Lisboa (os dados das 09:44 estavam ~14 h atrasados). A corrida da manhã foi interrompida às 09:44, antes de gravar no GitHub e de atualizar a Página.

## Top wallets consistentes

| # | Wallet | Score | Classe | PnL 7d / 30d / 90d | uPnL | PF | WR | Sem+ / meses+ | DD | Holding | vs 2 dez |
|---|---|---:|---|---:|---:|---:|---:|---|---:|---|---|
| 1 | `0x888e000c78b8f1aada5b3c99f880794907b76d77` | 99,3 | ELITE CONSISTENTE | $340k / $2,06M / $3,16M | $311k | 8,2 | 77% | 13/13 · 3/3 | 1,2% | 49 h | = #1; fechou SKHX long (+$68k) e BTC short (+$32k) |
| 2 | `0x6921352064dc79139dad8b5b7ed2c982ce0fda21` | 92,8 | DADOS INSUFICIENTES (22 trades) | $6k / $1,21M / $1,32M | $19k | n.m. | 95% | 9/11 · 3/3 | 0,1% | 28 h | = #2; estava flat, abriu BTC long hoje |
| 3 | `0xa4be91acc74feabab71b8878b66b8f5277212520` | 90,0 | RENTÁVEIS RECENTES (42 d) | $20k / $93k / $94k | $131k | 2 956 | 98% | 5/6 · 2/2 | 0,1% | N/D | nova; shorts de ETH, SOL e BTC |
| 4 | `0xfce053a5e461683454bf37ad66d20344c0e3f4c0` | 88,1 | EM OBSERVAÇÃO | $45k / $189k / $582k | $2,43M | 3,7 | 91% | 6/7 · 2/3 | 3,5% | 12 h | subiu de #5; manteve ETH short e abriu BTC long |
| 5 | `0x6041f881358c71d64bc9253c9ba0391df69f7d98` | 85,2 | ELITE CONSISTENTE | $0 / $614k / $718k | $393k | 10,2 | 80% | 9/13 · 3/3 | 1,6% | 15 d | desceu de #3; reduziu o BTC short |
| 6 | `0xf220c9b7b4c0e5e785ebe4b40b17576ce24473e0` | 82,0 | ALTO RISCO (alav. 13,7x) | $196k / $408k / $1,10M | $877k | 2,4 | 67% | 10/12 · 3/3 | 22,4% | 31 h | era #4 EM OBSERVAÇÃO e estava flat; abriu BTC short e xyz:XYZ100 long |
| 7 | `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` | 78,1 | ELITE CONSISTENTE | $55k / $831k / $1,34M | $217k | 2,6 | 53% | 9/12 · 3/3 | 8,2% | 56 h | nova no ranking |
| 8 | `0xbc26aa64cdb55f160ccbbc4ee31aeb7e4609bde1` | 71,6 | EM OBSERVAÇÃO | −$7k / $379k / $401k | $0 | 3,4 | 47% | 5/12 · 2/3 | 7,2% | 19 h | nova; agora flat (fechou SP500, XYZ100 e BTC com perdas na semana) |
| 9 | `0xceec48581b3145a575508719f45da07dc57fa7ce` | 71,3 | EM OBSERVAÇÃO | $822k / $830k / $1,34M | $3,72M | 12,7 | 59% | 4/12 · 3/3 | 0,2% | 12 h | = #6; manteve HYPE short e abriu BTC long pequeno |
| 10 | `0xd2b2a8ab7a8c903501f4db4ee45c67522a4511ed` | 70,8 | EM OBSERVAÇÃO | $281k / $278k / $288k | $11k | 2,6 | 70% | 5/11 · 2/3 | 1,9% | 57 h | nova |
| 11 | `0x541e077ac38c56d7bf590924d249c60b0c80071d` | 69,2 | EM OBSERVAÇÃO | $138k / $1,60M / $2,25M | $129k | 6,3 | 44% | 7/13 · 2/3 | 13,4% | 5,7 d | nova; realizou BTC short (+$148k); resta PURR short ilíquido |
| 12 | `0xfb8c34145bdea190693325d0ab01e81120909b3f` | 66,4 | EM OBSERVAÇÃO | $34k / $66k / $52k | −$9k | 2,2 | 72% | 5/9 · 2/3 | 8,4% | 14 h | era #7; XMR long ainda aberto, agora −7,2% |
| 13 | `0x5f94a51948d2376ad34a6fadfa2544e651b74b96` | 58,0 | DADOS INSUFICIENTES (25 trades) | −$1k / $327k / $922k | $5,67M | 2,7 | 60% | 6/11 · 3/3 | 3,7% | 35 d | = #8; holds longos, só observar |

PF `n.m.` na #2: 22 trades com perdas quase nulas (fator de lucro não é comparável). A #3 tem histórico de só 42 dias (RENTÁVEIS RECENTES); o PF 2 956 também não é comparável a amostras longas.

## Alterações face a 2 de dezembro (17:16 Lisboa)

- Entraram no filtro: `0xa4be…2520`, `0xbbcb…6f30` (ELITE), `0xbc26…bde1`, `0xd2b2…11ed`, `0x541e…071d`.
- `0x6921…da21` passou de flat a BTC long (entrada $51 727, hoje).
- `0xfce0…f4c0` e `0xceec…a7ce` abriram BTC long (além dos shorts antigos de ETH e HYPE).
- `0xf220…73e0` deixou de estar flat: BTC short e xyz:XYZ100 long grande; a alavancagem efetiva (13,7x) passou a classe ALTO RISCO.
- `0x6041…7d98` reduziu o BTC short (de ~18 para ~14,4 BTC); o short continua +35% a favor.
- `0xbc26…bde1` fechou e ficou flat. `0x541e…071d` realizou o BTC short.
- O XMR long de `0xfb8c…9b3f` (única ideia acionável a 2 dez, então −0,2%) está a −7,2% da entrada, com um XMR short contrário em `0xd2b2…11ed`.
- Preços (0xArchive, 23:19 Lisboa): BTC $53 420 (a 2 dez ~$59 745); ETH $1 624,6; HYPE $65,615; XMR $357,46. O dia 3 de dezembro teve um intervalo alargado (BTC $50 823–$59 627; ETH $1 480–$1 671).

## Limitações

- Posições de 0x888e e 0x5f94: fallback da API da Hyperliquid (o 0xArchive trunca livros grandes). HIP-3 não vem no `venue=hyperliquid`.
- Candles de 14 dias em 0xArchive só foram refrescados para BTC, ETH, HYPE e XMR; nos outros mercados o setup pode usar candles da manhã ou ficar N/D.
- O acordo entre wallets é só entre as 13 consistentes (não há novo top 25 nesta atualização).
- Mercado agregado BTC (0xArchive, top 100): mais valor em short do que em long (rácio long/short 0,65); em contas totais há mais longs (26 376 vs 11 487 shorts).
