# Risk & Verification — BTC SHORT (Lighter Smart Money, ideia de 08-dez) — 2026-12-08 ~09:05 Lisboa (UTC+0)

**Veredicto: REJEITAR (como formulado: entrar short a mercado agora) | convicção do auditor 75%** (default = KILL; juízo, não probabilidade estatística). Só leitura; nada aqui é ordem nem conselho financeiro.
Ideia auditada: `ideas/2026-12-08-lighter-smart-money.md` (#1 BTC short, convicção do Chief 50%).

## 1. Owners por etapa (sem duplicar)
| Etapa | Owner | Estado |
|---|---|---|
| Geração da ideia / monitorização das wallets | Lighter Smart Money | feito (08:29) |
| Níveis, gatilho e timing de entrada | Technical Chart Analyst | pedido via Chief; não duplicado aqui (os níveis abaixo são os mínimos para medir R:R) |
| Veredicto de risco | **Risk & Verification** | **este relatório** |
| Síntese, status no ledger, decisão final | Chief Analyst | sugestão: `borderline`→`morto` como formulado; ledger não tocado |

## 2. Fontes (o que veio de onde)
- **0xArchive (prioritária, só leitura):** resumo Lighter (mark 47 877, funding, OI) e HL (mark 47 814, funding, OI, liquidações 24h); mapa de liquidações HL (snapshot 08:53 UTC); mapa de triggers HL (08:56); CVD HL 1h (24h); histórico de OI 1h HL e Lighter; posições de mercado Lighter (shorts e longs, totais) e HL (≥$5M); histórico de fills por conta (750265, 39837).
- **CoinGecko (spot/liquidez):** BTC $47 808 (08:58:53 UTC), vol 24h $42,07B, 24h −1,54%, 7d −21,1%, 30d −37,0%, intervalo 24h 46 159–48 702.
- **Fallbacks/independentes:** API pública HL (candles 1h/4h/1d, l2Book, funding), API pública Lighter (conta por índice = posição, entrada, liquidação, equity; orderBookDetails; funding-rates; livro 100 níveis), Binance mirror data-api.binance.vision (ticker, klines com taker flow), OKX v5 (ticker, funding, OI, rácio L/S), alternative.me (F&G), Farside (fluxos ETF).
- **Limitações:** gateway 0xArchive trunca respostas a ~20 KB (paginei posições); `get_positioning` bloqueado por plano; liquidação por conta na Lighter só via API pública (0xArchive null); livro Lighter só 100 níveis (não cobre $250k); qualidade Lighter "degraded/preliminary" nas posições; contagem de "ciclos" das wallets vem do rastreio interno (não reproduzida).

## 3. Preço e liquidez (todas as fontes alinhadas)
Preço 08:56–09:00 UTC: HL 47 827 / Lighter 47 793 (mark) / Binance 47 828 / CoinGecko 47 808 / OKX 47 937 (swap, ts anterior). **Entrada de referência (agora): 47 830.**
- A ideia refere entradas das wallets 47 508–47 581 e "+0,3% a favor" vs 47 386 às 08:30. **Já está desatualizado:** o preço subiu +0,5–0,7% contra as duas wallets.
- Liquidez excelente: vol 24h HL $4,16B, Lighter $1,10B, Binance spot $1,81B. Spread HL 1 pt (0,2 bp), Lighter ~3 pt. Slippage HL: $100k ≈ 0,1/0,7 bp (venda/compra), $250k ≈ 0,2/1,6 bp, $1M 1,4/2,9 bp. Lighter: $100k ≈ 0,9/1,2 bp; $250k excede os 100 níveis do livro. **Liquidez não é o problema.**
- Taxas: HL taker 0,045%×2 (usado); **Lighter conta standard taker/maker 0** (orderBookDetails) → R:R líquido na Lighter é melhor (tabela em 6).

## 4. Verificação independente das wallets (Lighter API pública + 0xArchive)
| Wallet | Conta | Posição BTC agora | uPnL | Liquidação | Notas |
|---|---|---|---|---|---|
| #1 `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 39837 | **short 1,5 BTC @ 47 508,2** ($71,7k) | −$404 | 132 453 (cross) | equity $129k → 0,55×; **17 ordens abertas** (escada de limites); a 06-dez 07:58 UTC vendeu o long de 8 BTC a ~44 000 (take-profit) e a 07-dez 11:33 UTC passou a short com maker fills 47 348–47 726 → **fade tático depois de realizar lucro**, não tese de tendência |
| #2 `0x35C51F07986bf19dE66245dBa4b2E34cFC7f5b85` | 750265 | **short 8,0 BTC @ 47 581,1** ($382k) | −$1 806 | 83 447 (cross) | equity $317,6k → 1,2×; 5 ordens ligadas à posição (TP/SL, preços não visíveis); abriu a 07-dez 20:19 UTC (maker, 47 582); antes acumulou long a partir de 05-dez 02:32 UTC @ 43 945; API: `total_order_count` 7 (histórico curto ✔); também short ANT 3 500 @ 111,47 (−$18,4k) |
| #4 `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 549 | **long 10 BTC @ 47 351,2** ($478k) | +$4,6k | sem preço (cross, equity $1,20M, 15 posições, maioria TradFi) | confirma o "long $474k" do Chief (agora $478k); **mesma zona de entrada, lado oposto** |
- ✔ confirmado: #1 nocional pequeno, #2 histórico curto, #4 long. **Nenhuma das duas wallets short tem stop visível**; liquidações a 132k/83k tornam o preço de liquidação inútil como invalidação. Reforços/cortes: nenhum corte desde a abertura; #1 escala em escada maker (média 47 508 entre fills 47 348–47 726); #2 média 47 581,1 = fills de 07-dez 20:19 UTC (47 582), sem adições visíveis a outros preços.
- **Agregado Lighter BTC (≥$60k, 0xArchive):** shorts 107 contas, $85,5M, **entrada média 54 835** (muito em lucro, +12,8%); longs 132 contas, $81,2M, entrada média 48 492 (em perda leve); top-10 = 70% / 69% do valor. Baleia long `conta 192626`: **600 BTC @ 44 073, $28,7M (isolada, +$2,2M) = 35% do valor long da Lighter** — do lado contrário. Das 100 maiores posições short, só 47 contas / $9,2M abriram entre 46,9–47,95k; as duas wallets da ideia são $454k (0,5% do OI short).
- **Agregado HL (≥$5M):** 41 shorts $686M (entrada média 55 151) vs 34 longs $505M (50 788); rácio contas L/S 0,83, valor 0,74. Maiores: short 2 034 BTC @ 47 303 (`0x3ff54f…`, $97,4M, −$1,2M — **alinhado com a ideia, aberto nesta zona**); long 1 100 BTC @ 47 937 (`0x04889b…`, $52,7M, abriu agora); long 1 480 BTC @ 42 926 (`0x5d2822…`, +$7,4M).
- Leitura: smart money dividido e tático nesta zona (shorts de ladder $0,07–0,38M vs baleia long $28,7M vs short HL $97M). Fonte de ideia, não sinal de cópia.

## 5. Estrutura, ATR e ruído (HL candles, atualizado)
- Estrutura: mínimos ascendentes **40 806 → 42 940 → 45 872 → 46 535 (hoje)**; máximos 47 336 → 48 732 (07-dez) → **47 959 hoje (lower high vs 48 732, mas sem quebra)**. Range de 4 dias 45 872–48 732; preço a 47 830 na metade superior, **sem fecho 4h abaixo de 46 535 → não há gatilho de short confirmado**.
- ATR14: **1h 501 / 4h 1 330 / 1D 3 877 (8,1%)**; ATR24 1h 591. Range 4h médio (24 velas) 1 987. Ranges diários: 07-dez 2 860, 08-dez 1 424 até agora.
- **Invalidação estrutural:** fecho 4h > 48 750 (máximo de 07-dez; HL 48 732, Binance 48 767) → **stop 48 800 = 970 pts (2,03%)**. Stops mais curtos não são utilizáveis: o máximo de hoje (47 959) está a 130 pts do preço (0,26× ATR 1h = ruído).
- **Stop 970 = 1,94× ATR 1h, 0,73× ATR 4h, 0,49× range 4h médio, 0,25× ATR 1D, 34% do range de 07-dez.** Dentro do ruído de um dia normal; e **sem buffer para evento**.
- Alvos (derivados; a ideia não os dá): **T1 46 535** (mínimo de hoje, −2,7%; cluster sell-trigger 46 700 = 75 BTC), **T2 45 872** (mínimo de 07-dez/higher low, −4,1%; sell-triggers 45 500–45 900 = 69 BTC), **T3 44 400** (base de 06-dez, −7,2%).

## 6. R:R líquido (entrada 47 830, stop 48 800, risco 970 pts)
Custos (pts): taxas HL 43 (0,09%), slippage ida-e-volta 10 (~2 bp), overshoot do stop 75 (0,15× ATR 1h), funding recebido +26 num hold de 48h (HL ≈ +0,00113%/h; só crédito no alvo). Lighter: taxas 0.
| Alvo | Distância | R:R bruto | **R:R líq. HL** | R:R líq. Lighter | Break-even win | P(alvo antes do stop), sem drift | EV (R) HL |
|---|---|---|---|---|---|---|---|
| T1 46 535 | 1 295 | 1,33 | **1,15** | 1,24 | 46,5% | 42,8% | −0,08 |
| T2 45 872 | 1 958 | 2,02 | **1,76** | 1,87 | 36,2% | 33,1% | −0,09 |
| T3 44 400 | 3 430 | 3,54 | **3,10** | 3,27 | 24,4% | 22,0% | −0,10 |
- **Resposta ao ≥1,5:** só se atinge no **T2 (−4,1%)** ou mais longe. O primeiro alvo lógico (T1) fica em 1,15–1,24, abaixo do critério. E no T2 o win-rate necessário (36%) é **superior** ao implícito sem drift (33%): EV ligeiramente negativo.
- Simulação mecânica em candles 1h HL (entrada em cada fecho, stop 970, horizonte 60h; **amostra enviesada pela tendência, sobreposta, só indicativa**): últimos 40d (queda de −37%) T1 64% / T2 54% / T3 37% dos resolvidos; **desde o mínimo de 05-dez 16:00 (regime atual, 65 inícios): T1 8 vs stop 42; T2 3 vs 43**. Ou seja, o edge histórico dos shorts vem da fase de crash; no range pós-fundo o stop de 970 foi o resultado dominante.

## 7. Evento (Fed + CPI) — o ponto decisivo
- **Fed quarta 09-dez 19:00 Lisboa = daqui a ~34 h; CPI quinta 10-dez 13:30 Lisboa = ~52,5 h.** Alcançar T1 (≈1 ATR 4h) e sobretudo T2 passa quase certamente por pelo menos um dos dois eventos. Stop 970 = 1,9× ATR 1h: uma vela de evento de 3–5× ATR 1h (hipótese; 1 500–2 500 pts) ultrapassa-o numa só vela com overshoot (usei 75; em evento pode ser 2–4×). Um stop por fecho diário/4h não protege de pico intradiário.
- Tem dois lados: um evento hawkish/CPI quente pode ajudar o short, mas **com F&G 7 (medo extremo) e −37% em 30d** o risco de squeeze de alívio é simétrico. Sem edge direcional sobre o evento → entrar já é pagar o ruído sem informação adicional.

## 8. Liquidações, triggers, CVD, fluxo, lotação
- **Mapa de liquidações HL (08:53 UTC, mid 47 852):** shorts a liquidar acima: **$46,3M em 47,9–50,0k; $152M em 47,9–52,8k** (clusters 49,6–49,9k $25M; **51,56k $39M**). Longs abaixo: **$18,5M a ~47 732 (4 contas, 0,25% abaixo do preço)**, $42M em 46–47,85k, $75M em 44–47,85k. Combustível de squeeze acima ≈ 2× o de flush abaixo; o cluster de 47 732 é um íman curto (pro-short), mas pequeno ($18,5M vs $4,16B/dia).
- **Triggers HL (08:56):** buy-triggers (stops de shorts/entradas) logo acima: 47 900–48 300 = 136 BTC (~$6,5M), 49 300 = 81,5 BTC → **cluster de stop-run a 0,2–1% da entrada**, antes do stop estrutural. Sell-triggers abaixo: 46 700 (75 BTC), 45 500–45 900 (69 BTC).
- **Liquidações 24h HL:** $50,9M (longs $34,3M, shorts $16,6M).
- **CVD HL (24h, taker):** −$77M acumulado (−$170M 09–13h de ontem, +$128M 14–16h; desde 01:00 de hoje +$33M). **Spot Binance (taker): −$171M 24h, +$4,7M últimas 8h.** Venda líquida sem queda de preço = absorção; fluxo ligeiramente a favor do short mas já a inverter.
- **OI:** HL 46 373 BTC (−13% vs pico 53 454 a 06-dez 12:00; plano desde 07-dez 14:00); Lighter $90,9M por lado (−12% vs $103,4M). Preço subiu 45,2k→47,9k **sem OI novo** (rally de short-covering/spot), logo o move não tem alavancagem fresca a esvaziar; OKX OI $1,61B.
- **Funding:** HL +0,00111%/h (média 72h +9,5%/ano, **no piso de juros, não é sinal de lotação**); Lighter ~+10,5%/ano; Binance +2,7%/ano; OKX −1,2%/ano. O "+11% a favor dos shorts" vale ~+0,027%/dia (≈ +13 pts/dia): irrelevante para o R:R. Rácio L/S contas OKX 1,88 (retail long, ligeiramente contrarian pro-short).
- **ETF (Farside):** 07-dez **+$214M** (primeiro fluxo positivo forte desde +$190M a 02-dez; −$716M e −$536M a 03/04-dez). Saídas a travar. **F&G 7** (medo extremo, 6 ontem).
- **Lotação:** shorts HL top ($686M) e Lighter ($85,5M) em lucro médio de 13%: lotado mas confortável (sem liquidação forçada próxima); cover por realização de lucros, não por liquidação, até ~49–52k.

## 9. Razões para NÃO executar (resumo)
1. R:R líquido ao 1.º alvo 1,15 (HL) / 1,24 (Lighter); só ≥1,5 a −4,1% (T2) com EV ≈ −0,09R.
2. Stop 970 pts = 1,9× ATR 1h, 0,25× ATR 1D, e com stop-run cluster a 0,2–1% da entrada; sem gatilho confirmado (nenhum fecho 4h < 46 535; higher lows intactos).
3. Fed (~34 h) + CPI (~52,5 h) no caminho do trade: gap/overshoot não coberto por stop estrutural.
4. Fluxo e posicionamento a inverter: ETF +$214M, OI plano/em queda, F&G 7, $152M de shorts a liquidar acima vs $75M de longs abaixo.
5. Evidência de smart money fraca e tática: #1 $71,7k (0,55×, escada de maker), #2 só histórico curto (1,2×), contra #4 long $478k e baleia long $28,7M na Lighter; preço já +0,5–0,7% contra as duas wallets.
**A favor (25%):** lower high hoje, repetidas rejeições em 48,0–48,75k, HL short de $97M na mesma zona, longs médios em perda (48,5k), CVD/spot vendedor 24h, íman de liquidações a 47 732 e sell-triggers 46,7k/45,5–45,9k, tendência de fundo −21% 7d / −37% 30d.

## 10. Condição de re-submissão (ideia nova; Técnico + Risco)
- **A) Rejeição do topo do range:** varrer 48 732 e voltar a fechar 1h < 48 300 com CVD 1h negativo e OI a subir no varrimento (shorts novos, não cobertura). Ex.: entrada 48 400–48 600, stop 49 100 (≈600 pts ≈ 1,2× ATR 1h, acima do cluster 48,9k e abaixo dos buy-triggers de 49,3k), alvo T1 46 535 → R:R líquido HL ≈ 2,7. Preferível executar depois da vela das 14:30–15:30 de quinta (pós-CPI) ou com R:R ≥ 2 já descontado o overshoot de evento.
- **B) Quebra do range:** fecho 4h < 46 500 e reteste falhado de 46 500–46 750 (1h fecha < 46 450, CVD perp+spot negativo, OI estável/subir). Ex.: entrada 46 600, stop 47 250 (650 pts), alvo ≥ 44 400 (T3) → R:R líquido HL ≈ 2,8; alvo 45 872 dá só ~0,9 e não serve.
- **Invalida a ideia de short:** fecho 4h > 48 750 (higher high do range; os shorts passam a ser contra-tendência com $152M de combustível acima) ou fecho diário < 46 535 sem reteste (então só A/B acima).
- Em qualquer caso: R:R líquido ≥ 1,5 depois de taxas, slippage, overshoot e funding; pós-Fed (quarta 19h) se o setup for A, pós-CPI se for B.

## 10b. Cruzamento com a validação técnica (owner: Technical Chart Analyst; não duplicado)
O Técnico (08:58) também diz **não entrar agora**: esperar ressalto à zona 48 951–50 819 com rejeição 1H/4H, stop 52 200, TPs 46 700 / 44 477 / 40 798 (`reports/2026-12-08-btc-validacao-tecnica.md`). Convergência: entrada a mercado = não. Nota de risco sobre essa alternativa (cálculo meu, níveis do Técnico): entrada 49 885, stop 52 200 (risco 2 315 pts = 4,6%, 0,6× ATR 1D), custos HL ≈55 + overshoot 75 + funding +26 → R:R líquido **T1 46 700: 1,29 (<1,5); T2 44 477: 2,20; T3 40 798: 3,7**. É a mesma zona que rejeitei a 07-dez (70%): só passa com rejeição confirmada e com o combustível acima (≈$25M a 49,6–49,9k e $39M a 51,56k) já consumido ou invalidado; stop 52 200 fica logo acima do cluster 51 561 ($39M) e dentro de 52,0–52,8k (≈$17,6M).

## 11. Dados para auditoria
HL 1h/4h/1D ATR14: 501 / 1 330 / 3 877; Binance 1h ATR14 472, ATR24 591; HL funding 72h média +0,00109%/h (mín −0,00048%/h, máx +0,00125%/h); Lighter orderBookDetails BTC: mark 47 793,2, taker/maker fee 0, OI USD $182M (duas pontas), vol 24h $1,10B, intervalo 24h 46 058,7–48 750; OKX BTC-USDT-SWAP last 47 937,5, funding actual −0,00112% (8h), OI 33 790 BTC.
