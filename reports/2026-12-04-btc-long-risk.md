# Risk & Verification — BTC LONG condicional (ideia Lighter Smart Money) — 2026-12-04 (08:58–09:05 Lisboa)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Smart money como fonte de ideias, não cópia. Ideia de origem: `ideas/2026-12-04-lighter-smart-money.md` (convicção do Smart Money: 60%).

## Veredicto: AGUARDAR — convicção do auditor 70% de que não se deve entrar agora

Convicção em % = juízo do auditor, não probabilidade estatística. Para o long **a mercado a ~$51 100** a convicção do auditor é ~25% (o Smart Money dá 60%). Para o setup condicional (sweep do mínimo + reclaim, secção 9) é ~55%, desde que as condições se cumpram. Não é REJEITAR porque todos os dados críticos existem, a liquidez é excelente e há margem para um R:R bom com melhor entrada; nenhum critério de rejeição foi acionado.

**Motivo:**
1. **A invalidação da ideia (<$50 000) está em cima de um cluster de liquidações.** Mapa da HL: ≈$301M de longs a liquidar entre $50,1k e $47,0k (clusters de $34,7M, $86,4M, $48,3M e $131,5M) e $504M até $44k. Na Lighter, longs com liquidação em $49 984 ($1,9M), $48 642 ($2,3M), $47 779 (whale, $25,5M) e $46 759 ($5,8M): ≈$35,6M, dos quais 72% são a whale. O stop abaixo de $50k é o ponto onde a cascata dispara.
2. **O stop a $49 900 (risco $1 200 = 2,35%) é só 0,37 ATR 1D / 0,62 ATR 4h / 1,0 ATR 1h → ruído.** R:R a mercado: 0,75 até $52 000; 2,11 até $53 633; 3,30 até $55 055. Com stop abaixo do cluster de $49,07k ($49 000): 0,43 / 1,21 / 1,88. Não cumpre "alta probabilidade".
3. **O fluxo ainda é vendedor.** CVD HL acumulado −$378M desde 03-dez 06:00. Às 07:00 houve venda de −$134M a varrer o mínimo ($50 092), $31,7M de longs liquidados, sem absorção clara. ETF BTC: 11 de 12 sessões em saída desde 17-nov (−$4,70B), −$715,6M em 03-dez. F&G 6 (mínimo recente; 13 ontem).
4. **As 5 wallets são tese fraca para copiar:** todas abriram há <1 dia e estão em perda (−1,0% a −3,6% face à entrada), são traders de curtíssimo prazo (mediana de holding 0,1–0,7 dias em 3 de 5), 2 têm amostra mínima (8 e 2 ciclos), e drawdowns de 90 dias de 38–60% em 4 de 5. Só 1 tem BTC como posição única (#4); #3 tem BTC = 14,5% de um book de $1,76M sobretudo long risco; #2 mantém um short ETH como cobertura parcial.
5. **A favor (por isso não é rejeitado):** RSI 1D 16,6 (4h 31,4), F&G 6, shorts da HL +14% em lucro com o top-100 net short (0,64 long:short em valor) e OI da HL +29% desde ontem (shorts a entrar na queda): é terreno de bounce violento (2 bounces de +7–8% nas últimas 24h, com $95M de shorts liquidados em 24h). Funding ≈ neutro e liquidez excelente.

## 1. Alegações vs verificado

| Alegação | Estado | Dado |
|---|---|---|
| 5 das 10 top wallets long, total $865k | **CONFIRMADO** | BTC long (0xArchive, 08:56 Lisboa): #1 $127,6k, #2 $127,6k, #3 $255,1k, #4 $204,1k, #10 $153,1k = **$867k** (por API Lighter: $867,3k). |
| #2 `0x3a69…` fez flip de short | **CONFIRMADO** | Short BTC −1,5 BTC @ $60 572 em 02-dez (0xArchive, histórico horário); hoje long 2,5 BTC @ $52 056, aberto 03-dez 09:37. Mantém short ETH de $15,5k (@ $1 612). |
| #1 reforçou 4,5× | **NÃO confirmado** | BTC 1 BTC @ $57 053 (03-dez 07:00–08:00) → 2,5 BTC @ $52 448 hoje (2,5× em tamanho; o 4,5× pode ser em notional). |
| Entrada média ~52 190; preço ~51 300 | **CONFIRMADO (≈)** | Média ponderada das 5 = **$52 196**; preço $51 095–51 234 (Lighter mark 51 095, HL mark 51 137, Binance 51 107–51 234, OKX 51 200). Preço a −2,1% da entrada média. |
| Zona 50 100–52 200, invalidação <50 000 | Confirmado como níveis | Mínimo de hoje $50 092 (HL; Binance 24h $50 100, OKX $50 068). Preço dentro da zona (a 2,0% do fundo, 2,2% do topo). Ver secção 7. |
| Funding +10,5%/ano | **CONFIRMADO** | Lighter +0,000012/h = +10,5%/ano; HL +0,0000125/h = +10,95%/ano (base). |
| Mínimo 30d (50 088) testado | **CONFIRMADO (≈)** | Mínimo diário HL $50 092 às 08:00 (pavio). Mínimo 30d anterior era $50 823 (03-dez). |
| Long de $25,6M (`0xcDC0…`) com liquidação ~47 780 | **CONFIRMADO** | 500 BTC, entrada $58 951,6, **margem isolada**, liquidação **$47 779,3** (API oficial Lighter; 0xArchive não publica), −6,5% do preço. UPnL −$3,92M. Aberto há 15,8 dias. |
| Downtrend forte | **CONFIRMADO** | −13,2% desde a abertura de 03-dez; −16,9% vs máx. 7d ($61 495); −36,4% em 30d; abaixo da SMA20 ($60,2k) e SMA50 ($70,8k). |

## 2. As wallets: tese ou hedge?

Fontes: posições e idade — 0xArchive (`get_account_positions`/histórico) e API oficial Lighter; estatísticas de consistência — rastreio interno do Smart Money (últimos 3 000 fills por conta; cobertura 14–170 dias), não re-verificadas por mim.

| # | Wallet (conta) | BTC long (entrada, UPnL, idade) | Resto do book | Peso BTC / alavancagem | Leitura |
|---|---|---|---|---|---|
| 1 | `0xd02cEeBa7ee9362262CfCfd85785Ebd1334C126a` (503459) | 2,5 BTC @ 52 448 · −$3,4k · 0,6 d | NVDA long $62k (@150,5; −$3,2k) | $128k vs equity ~$102k (1,25×); book 1,86× | Direcional long risco, sem cobertura. Mediana de holding 0,11 d (88% dos ciclos <1 d), PF 2,9/WR 64% em 25 ciclos, DD 90d 44%, pior dia −62%. Segundo o rastreio interno fechou tudo a 02-dez e abriu um BTC long pequeno a 03-dez: tático. |
| 2 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` (39837) | 2,5 BTC @ 52 056 · −$2,4k · 0,97 d | ETH short $15,5k (@1 612; +$0,6k) | $128k vs equity ~$124k (1,03×) | Flip de short a long; ETH short = cobertura parcial (12%). WR 85%/PF 2,4, mas média para baixo em 42% dos ciclos, pior ciclo −$10,9k, DD 90d 38%. Tático. |
| 3 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` (549) | 5 BTC @ 51 616 · −$2,5k · 0,84 d | 11 posições, $1,76M: US10Y, NVDA, US100, INTC, DELL, AMD longs; ANT short | BTC = 14,5% do nocional; equity ~$1,17M | BTC é uma peça de um book long risco, não uma tese BTC. Só 8 ciclos em 90d (PF 17,5, amostra pequena), DD 90d 52%. |
| 4 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` (652620) | 4 BTC @ 52 238 · −$4,5k · **0,27 d (≈6,5 h)** | Nenhum | $204k vs equity ~$131k (1,56×) | Única posição, 100% direcional, a mais fresca. Mediana de holding 0,21 d (94% <1 d), DD 90d 60%, pior ciclo −$18,6k. |
| 10 | `0xFEE8103090EA8Aa452B6711996413A636a8DbCe2` (727844) | 3 BTC @ 53 009 · −$5,7k (−3,7%) · 0,96 d | Nenhum | $153k vs equity ~$545k (0,28×) | Única posição mas pequena face ao equity. **Só 2 ciclos fechados em 90d** (PF 590 não tem significado): amostra insuficiente. |

Todas com alavancagem baixa (liquidações a $1,7k–$18,5k ou sem liquidação): **nenhuma delas é fonte de cascata**. Todas estão em perda desde a entrada, e a entrada média ($52 196) já está 2,1% acima do preço.

**Whale `0xcDC0d0Ef3bB314abd0c0D1CAB9634D8e1C7EC191` (192626):** long nu (sem short na HL nem na 2.ª conta Lighter, flat), isolado, margem alocada $5,87M para $25,5M (IMF 20% ≈ 5×), com $21,2M de saldo livre na mesma conta (pode reforçar a margem e mover a liquidação). Posição aberta há 15,8 dias a $58 951,6 médios; PnL 7d −$3,3M (rastreio interno). É 27% do OI long da Lighter ($94M). Se liquidar a $47 779, são ≈$25,5M a vender; o livro visível da Lighter dá ~$25,7M de bid até −0,49% (≈ o livro inteiro) e a HL/Binance/OKX só têm $3–8M a ±0,1–0,3%, por isso o impacto passa para a HL por arbitragem.

**Posicionamento agregado:** os top-100 na HL estão net short (long $542M vs short $846M; 0,64 em valor); na Lighter top-100 0,83 (long $70,1M vs short $84,1M). Dos consistentes do lado oposto: `0x7b727de4275A8209d53876c7a7746948612e36DA` short $3,46M @ $73 741 (+$1,58M) e `0xe117d3d94b30F7e7aA4f29704d0d2f43C009b9A8` short $507k @ $59 868 (+$91k). As 5 wallets long são uma minoria dentro do próprio smart money.

## 3. Preço, volatilidade, momentum (HL API pública + 0xArchive; Binance data-api e OKX)

- Range 24h (HL 1h): $50 092 – $55 055; hoje (UTC): $50 092 – $53 633 (6,9%); ontem $50 823 – $59 627 (16,7%, volume 310k BTC vs 75k em 01-dez).
- ATR14: 1D $3 211 (6,1%), 4h $1 938 (3,8%), 1h $1 193 (2,3%).
- RSI14: 1D **16,6** (18,2 no último fecho), 4h **31,4** (28,9 no último fecho), 1h 35,2. Extremamente sobrevendido; não é, por si só, sinal de fundo.
- SMA20 1D $60,2k; SMA50 $70,8k. Preço a 28% do range de hoje.
- Contexto: F&G **6** (13, 12, 12 nos 3 dias anteriores). ETF spot BTC (Farside, US$m): 17-nov a 03-dez somam −4 704,3 em 12 sessões, 11 em saída; 02-dez +190,2; 03-dez −715,6.

## 4. Funding, basis, OI (0xArchive; confirmação HL API/OKX)

| | HL | Lighter | OKX swap |
|---|---|---|---|
| Atual | +0,0000125/h (+10,95%/ano) | +0,000012/h (+10,5%/ano) | +0,00396%/8h (último liquidado +0,0036%) |
| 24h | média +7,5%/ano | ≈ +9,7%/ano (6 buckets de 4h; +0,000012/h desde as 16:00 de ontem) | ≈ +3,8%/ano |
| 7d | média +5,7%/ano (40 h negativas em 168; 81 h abaixo do base) | médias diárias +0,0000043 a +0,000012/h (≈ +4 a +10%/ano) | ≈ +4,4%/ano |
| Quem paga | longs pagam ≈0,03%/dia | longs pagam ≈0,029%/dia | longs pagam, pouco |

- Custo do funding para o long: negligenciável. O funding da HL cola ao piso; premium perp/oráculo −0,028% (24h), −0,037% (7d), −0,039% (último; −0,070% no summary das 08:58) = perp a negociar abaixo do oráculo, pressão vendedora persistente.
- Basis: HL mark 51 137 vs oráculo 51 162 (−0,05%); Lighter mark 51 095 vs índice 51 113 (−0,04%); OKX swap 51 200 vs Binance spot 51 234 (−0,07%). Lighter–HL ≈ $42 (0,08%).
- Comissões: Lighter taker/maker 0% (BTC, 0xArchive); HL taker 0,045% (docs, tier base).
- OI (convenção HL: soma dos dois lados; um lado ≈ metade): HL 46 660 BTC (≈$2,38B; um lado $1,19B), **+29% desde 03-dez 00:00** (36 051 BTC) com o preço −14% → shorts novos a entrar; −1,1% desde as 08:00. Lighter OI $94,0M (um lado), **−22% desde 03-dez 00:00** ($120,4M): deleveraging/longs a sair. OKX OI $1,93B; rácio contas long/short 3,63 (retalho long).
- CVD HL (taker, $M): cumulativo −378 desde 03-dez 06:00. Picos vendedores: 09:00 03-dez −321; 07:00 04-dez −134. Picos compradores (bounces): 13:00 +199, 15:00 +248, 21:00 +202 (03-dez).

## 5. Liquidações e risco de cascata

- **HL (24h):** $534M, longs $439M / shorts $95M. Horas pesadas de longs: 03-dez 09:00 $261M, 12:00 $60M, 05:00 $60M; **04-dez 07:00 $31,7M** (varrimento do mínimo). Shorts liquidados nos bounces: 13:00–15:00 $42M, 20:00–21:00 $30,6M.
- **Lighter (24h):** liquidações pequenas ($9,7M às 09:00 de 03-dez; $0,92M às 07:00 de hoje).
- **Mapa de liquidação HL (0xArchive, projeção, ±15%):**
  - Longs a liquidar abaixo: ~$50 092 $34,7M · ~$49 069 $86,4M · ~$48 047 $48,3M · ~$47 025 $131,5M · ~$45 000 $66,6M+$101,9M · ~$43 958 $34,6M. **Soma $50,1k–$47,0k ≈ $301M; até $44k ≈ $504M.**
  - Shorts a liquidar acima: ~$52 136 $14,5M · ~$53 159 $12,6M · ~$54 181 $72,5M · ~$55 203 $85,2M · ~$56 225 $36,8M. **Até $55,2k ≈ $186M**; até $58,3k ≈ $251M.
  - Combustível abaixo/acima (a distâncias comparáveis ±8%): $301M vs $186M → assimetria de ≈1,6× a favor da cascata para baixo.
- **Lighter (API oficial; posições ≥$1,4M):** longs com liquidação em $49 984 (`0xc469150c…`, $1,94M, conta com $62k e 0 de saldo livre), $48 642 ($2,32M), **$47 779 (whale, $25,5M)**, $46 759 ($5,82M, conta de $551k): total ≈$35,6M entre $46,7k–$50,0k. Restantes longs grandes liquidam a <$39k.
- **Leitura:** a ideia depende de $50k aguentar, mas $50k é exatamente onde o fuel começa. Uma perda limpa de $50k pode acelerar para $48–49k (clusters de $86M/$48M) e, se chegar a $47,8k, a whale acrescenta $25,5M de venda forçada. Contra isto: a whale tem $21M de margem livre e já aguentou −13%.

## 6. Liquidez, spread e slippage (0xArchive; confirmado com HL API, Binance, OKX)

Entrar a comprar (long) e sair a vender (stop/saída):

| Venue | Spread | Compra 10k / 50k / 100k | Venda 10k / 50k / 100k | Profundidade (bid/ask) |
|---|---|---|---|---|
| Lighter (0xArchive, 70 níveis) | 0,27 bp | 0,14 / 0,21 / 0,34 bp | 1,02 / 1,40 / 1,71 bp | $1,1M/$1,6M nos 70 níveis (±0,04%). Livro oficial (250 ordens/lado): bid $4,1M a 0,1%, $10,6M a 0,2%, $16,2M a 0,3%, $25,7M a 0,49%; ask $6,9M a 0,1%, $15,5M a 0,3% |
| HL (0xArchive, 20 níveis) | 0,20 bp | 0,25 / 0,29 / 0,48 bp | 0,10 / 0,10 / 0,10 bp | bid $3,7M / ask $4,6M a ±0,04% (limite inferior: só 20 níveis) |
| OKX swap (ref.) | 0,02 bp | 0,01 / 0,01 / 0,01 bp | 0,01 / 0,13 / 0,77 bp | ±0,3%: $8,5M / $10,1M |
| Binance spot (ref.) | 0,00 bp | 0,00 / 0,54 / 0,86 bp | 0,00 / 0,01 / 0,39 bp | ±0,5%: $4,3M / $4,9M |

Liquidez não é problema para 10k–100k em nenhuma venue. Volume 24h: HL $15,8B, Lighter $2,27B, Binance spot $7,16B.

## 7. Entrada, invalidação e R:R

Níveis (HL): mínimo hoje $50 092; mínimo 03-dez $50 823; máx. hoje $53 633; topo da zona $52 000–52 200 (fecho 1h 03:00 $52 018); bounce de ontem $55 055.

R:R a mercado (entrada $51 100):

| Stop | Risco | TP $52 000 | TP $53 633 | TP $55 055 | TP $57 000 |
|---|---|---|---|---|---|
| $49 900 (<50k) | $1 200 = 2,35% (0,37 ATR 1D; 0,62 ATR 4h; 1,0 ATR 1h) | 0,75 | 2,11 | 3,30 | 4,92 |
| $49 000 (abaixo do cluster $49,07k) | $2 100 = 4,11% | 0,43 | 1,21 | 1,88 | 2,81 |
| $48 900 | $2 200 = 4,31% | 0,41 | 1,15 | 1,80 | 2,68 |

Entrada no topo da zona ($52 000, stop $49 900): 0,00 / 0,78 / 1,45 / 2,38. Entrada tarde na zona é pior.
Entradas hipotéticas após sweep (exemplos, não previsões): $50 150 com stop $49 000: 1,61 / 3,03 / 4,27 / 5,96; $50 150 com stop $49 200: 1,95 / 3,67 / 5,16 / 7,21; $50 300 com stop $49 500: 2,12 / 4,17 / 5,94 / 8,38.

**Invalidação do long:** fecho 1h abaixo de $50 000 sem reclaim imediato, e fecho 4h abaixo de $49 000 anula de vez (cluster $49,07k aberto). Acima, a tese de bounce é contrariada se um fecho 4h rejeitar $52 200 com CVD vendedor (volta a ser range-trading).

## 8. Squeeze e crowding

- **Shorts lotados:** top-100 da HL net short (0,64), shorts a +14% de lucro, OI HL +29% em 24h, premium perp negativo. Isto cria combustível de bounce (≈$186M de shorts a liquidar até $55,2k) e já deu 2 bounces de +7–8% nas últimas 24h (03-dez 12:00→16:00: $50 823→$55 055; 19:00→21:00: $51 138→$54 638).
- **Mas os bounces foram vendidos:** máximos decrescentes de $55 055 (03-dez 16:00) → $54 638 → $53 633 (04-dez 01:00), e o CVD acumulado continua negativo.
- **Longs lotados no retalho:** OKX contas long/short 3,63 → o lado long de retalho também é grande e é combustível de cascata.

## 9. Condição de entrada melhor (AGUARDAR → APROVAR COM RESERVAS se)

Opção A — **sweep + reclaim (preferida):** o preço varre $50 092 (e idealmente o cluster de $49,07k) e **reclaima $50 100 com fecho 1h/4h**, com CVD a virar para positivo (compras >vendas na hora do reclaim) e liquidações de longs a esgotar; stop abaixo do pavio do sweep. Exemplo: sweep a $49 200, entrada ~$50 150, stop $49 000 → R:R 1,61 (TP $52 000) / 3,03 (TP $53 633).
Opção B — **reclaim de $52 200** com fecho 4h acima e retest mantido: entrada ~$52 300, stop abaixo de $50 800 (último mínimo de swing). R:R até $55 055: 1,8; até $57 000: 3,1.
Não fazer: long a mercado com stop <$50k (ruído e cascata) nem sem stop.

## 10. Limitações

- PF/WR/DD/holding das wallets vêm do rastreio interno (3 000 últimos fills por conta; cobertura 14–170 dias), não re-verificados de forma independente. O "#10" só tem 2 ciclos fechados.
- Equity das contas Lighter (para o peso de cada posição): API oficial da Lighter (a 0xArchive devolve só agregados de posições na Lighter). Preço de liquidação: só a API oficial da Lighter o dá; a 0xArchive devolve `null`. Qualidade dos dados Lighter na 0xArchive: "degraded"/"preliminary".
- Profundidade HL: só 20 níveis (slippage = limite inferior). Mapa de liquidação HL é projeção (clearinghouse) com $68,2M "flagged". O livro Lighter oficial devolve 250 ordens por lado (cobre 0,49%).
- A whale pode adicionar margem a qualquer momento ($21,2M livres); o preço de liquidação não é fixo.
- Convenção do OI HL: a métrica `openInterest` da HL soma os dois lados (BTC: 46 660 BTC; um lado = 23 550 BTC por `get_market_positions_summary`).

## Fontes

0xArchive (prioritária): get_lighter_summary, get_summary, get_account_positions (Lighter e HL), get_account_positions_history, get_lighter_accounts, get_market_positions, get_market_positions_summary (HL e Lighter), get_liquidation_levels, get_liquidation_volume, get_lighter_liquidation_volume, get_cvd, get_open_interest_history, get_lighter_open_interest_history, get_funding_history, get_lighter_funding, get_orderbook, get_lighter_orderbook, get_lighter_candles, get_lighter_instrument. Confirmação independente: API pública Hyperliquid (metaAndAssetCtxs, l2Book, candleSnapshot, fundingHistory), data-api.binance.vision (BTCUSDT ticker, klines, depth), OKX v5 (ticker, books, funding-rate, open-interest, rubik), API oficial da Lighter (account, orderBookOrders, só leitura), alternative.me (F&G), farside.co.uk (ETF BTC).
