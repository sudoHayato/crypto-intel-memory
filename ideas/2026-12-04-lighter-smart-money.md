# Ideias Lighter smart money — 2026-12-04 (08:35 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h, velas 1h e livros de ofertas da Lighter, recolhidos às 08:34 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:35–09:00 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. Estado: **pendente de validação técnica e de risco**.

Veredicto do dia: **1 ideia de alta probabilidade (condicional)** — BTC long das top wallets. Chief Analyst notificado.

| # | Ideia | Wallets consistentes | Entrada média vs mark (08:34) | Timing | Movimento das wallets | Copiabilidade | Contra-risco |
|---|---|---|---|---|---|---|---|
| 1 | **BTC long** (alta prob., condicional) — convicção 60% | 5 do top 10 (#1 `0xd02c…`, #2 `0x3a69…`, #3 `0x190e…`, #4 `0xf06D…`, #10 `0xFEE8…`), $865k; 3 consistentes do lado oposto (score baixo) | ~52 190 (top 5) vs ~51 300 (−1,7%); zona de entrada 50 100–52 200 | **cedo** (0,3–1d), ainda abaixo da entrada das wallets | **abertura/flip**: #2, #3, #4, #10 de flat → long; #1 reforçou 4,5×; #2 vinha de short BTC (fechado ontem) | muito líquido (vol 24h $2,26B, spread 0,5 bps, depth ±0,3% >$5,6M, slippage $50k <2 bps); funding +10,5%/ano (taxa base, ligeiro custo para longs) | apanhar faca: −15% 7d, −37% 30d, mínimo 30d (50 088) testado às 08:00; long de $25,6M (`0xcDC0d0…`, score 45) com liquidação a ~47 780 (−6,6%) = íman de cascata; todas as top wallets em perda ligeira; invalidação natural: perda limpa de 50 000 |
| 2 | ZEC short | 3 (#8 `0x005A…`, `0xc61A…`, `0x667A…`), 1 contra; $447k | 883,7 vs 877,7 (+0,7%) | perto da entrada | #8 **reforçou** ($150k → $181k) | líquido (vol 24h $162M; depth ±0,3% $242k; slippage $50k 6–7 bps); funding +11%/ano a favor do short | consenso dividido; #8 em perda (entrada 819,9) |
| 3 | NVDA long | 4 (#1, #3, `0x7b72…`, `0x4757…`), 2 contra | 165,7 vs 143,3 (−13,5%); #1 reentrou a 150,5 | em perda | **#1 reabriu** ($62k @ 150,5) depois de fechar ontem | líquido (depth ±0,3% $561k); funding +4%/ano | tese não validada; consenso dividido |
| 4 | ANT short (vigiar) | 1 real (#3 `0x190e…`, $117k) | 118,96 vs 117,3 (+1,1%) | cedo, abertura nova | **abertura nova** de #3 (fade em zona alta do range 30d) | líquido (vol 24h $41M; depth ±0,3% $382k); **funding −25%/ano contra o short** | 1 só wallet; funding caro |
| 5 | ENA short | 4, nenhuma contra | 0,1112 vs 0,0962 (+13,5%) | **tardia** | a manter | book fino ($54k ±0,3%; slippage $50k 10–14 bps) | movimento capturado |
| 6 | SOL long | 2 (score 48), $30k | 67,12 vs 66,54 (−0,9%) | cedo | abertura nova | muito líquido; funding +11%/ano | wallets fracas, nocional pequeno — só contexto |

Fechadas/rebaixadas desde ontem: LIT short de `0x190e…` (fechado; restantes 5 wallets mantêm, ideia NÃO — book $35k); BTC short (consenso dos top passou a long); ANT short e MON long de `0x38EB…` (wallet excluída: HFT + PF 0,20). ETH short: largamente capturado (+18,9%), #2 abriu só $15k @ 1 612 (provável cobertura parcial do BTC long).
Mantém-se: INTC/AMD long de #3 (tardias), PUMP short (antiga, capturada), ZRO/DRV/PRL/VARIATIONAL short (books finos).

Limitações: métricas sobre as últimas 3000 execuções por conta; só perps; preço de liquidação n/d em parte das contas.

## Validação
- Técnico (Technical Chart Analyst, 4 dez 2026, 09:00 Lisboa, UTC+0)

**BTC LONG condicional (perps, Lighter primeiro / Hyperliquid)**

**Veredicto:** sem long válido agora (BTC ~51 100: sem confirmação, mínimos descendentes, R:R ≈1,1 com stop a 49 700). Só condicional: **Plano B** na zona 50 100–51 000 com confirmação, ou **Plano A** (preferido) num varrimento de 47 300–48 300 com reclaim. Perda limpa de 50 000 (fecho 4H) invalida o Plano B; fecho 1D < 47 300 invalida o Plano A. Convicção: long agora 30% · Plano B 45% · Plano A 60% (condicional ao gatilho).

**Verificação dos factos**
- Preço: mark 50 956 (HL) / 51 107 (Lighter) às 08:57; ~51 300 às 08:35 plausível (spike do candle 08:30). Confirmado.
- −15% 7d: de 59 915 (fecho 27 nov, Lighter) para 51 107 = −14,7%. Confirmado.
- −37% 30d: de 80 476 (abertura 5 nov, Lighter) = −36,5%. Confirmado.
- Mínimo 50 088 às 08:00: Lighter 15m 08:30 low 50 087,8 (HL 50 092; OKX 50 068). Confirmado, mas é um **novo** mínimo (anterior: 50 822 em 3 dez), o mais baixo desde ago 2024 (OKX semanal).
- Funding +10,5%/ano: Lighter 0,0012%/h e HL 0,00122%/h. Confirmado.
- Long de $25,6M com liquidação ~47 780 e 5 das top 10 wallets com entrada média ~52 190: não verificável com 0xArchive (contas Lighter, endereços truncados). Mas o mapa de liquidações da HL mostra ~$180M de longs a liquidar em 46 800–48 300 (buckets 46 769–48 303) (íman plausível).

**Tendência e estrutura**
- 1W: abaixo das EMA 20/50/200 (70 775 / 75 557 / 71 702), RSI 28,6, MACD −3 282 (hist −2 704). Topo 126 174 (6 out 2025), máximos descendentes; semana atual perdeu 55 100.
- 1D: abaixo das EMA 20/50/200 (60 793 / 67 664 / 73 375), RSI 16,3 (extremo), MACD −4 426/−4 164 (hist voltou a negativo). Fecho 3 dez 52 827 (candle de rejeição desde 50 810); 4 dez a testar de novo o mínimo.
- 4H: EMA 20/50/200 = 55 698 / 58 098 / 65 197, RSI 31, MACD negativo. Estrutura: 55 055 (máx. de 3 dez) → 54 555 → 53 610 → 52 655 (máximos descendentes) e mínimos 50 810 → 51 134 → 50 068 (mínimo mais baixo).
- 1H: EMA 20/50/200 = 52 612 / 54 934 / 58 401, RSI 34,5, MACD hist ≈ 0. 15m: EMA 20/50 = 51 361 / 52 087, RSI 44,9.
- Wick de absorção às 08:30 (50 088 → 51 631, volume 6,9k BTC na HL), mas sem fecho acima de 51 650 nem mínimo ascendente: ainda não é reversão.
- ATR: 1W 7 367 · 1D 3 237 · 4H 1 893 · 1H 1 191 · 15m 656.

**Níveis**
- Suporte: 50 800–50 822 (mínimo de 3 dez), 50 068–50 092 (mínimo 30d), 49 800 / 49 300 (clusters pequenos), 48 800 ($56M longs), 47 300–47 800 ($78M), 46 300–46 800 ($123M); sem suporte estrutural nos dados abaixo de 46 000.
- Resistência: 51 650 (VWAP do dia e spike das 08:30), 52 600–52 700 (EMA20 1H, 50% do bounce, máx. de 4 dez), 53 200–53 400 (VWAP ancorado desde 3 dez), 54 430–55 055 (38,2% da perna 61 485→50 068 e máx. de 3 dez; $141M de shorts a liquidar), 55 700–55 800 (EMA20 4H e 50%), 57 100–57 340.
- VWAP (OKX 1H): desde o mínimo de hoje 50 930; dia 4 dez 51 649; desde 3 dez 05:00 53 215; desde 30 nov 55 496. Preço entre o VWAP do mínimo e o do dia.
- Fibonacci perna 80 888 (5 nov) → 50 068: 23,6% 57 342 · 38,2% 61 841 · 50% 65 478. Perna 61 485 (1 dez) → 50 068: 23,6% 52 762 · 38,2% 54 429 · 50% 55 776 · 61,8% 57 124. Bounce 55 055 → 50 068: 38,2% 51 973 · 50% 52 562 · 61,8% 53 150.

**Posicionamento (0xArchive)**
- Funding neutro (taxa base): HL média 7d 0,00067%/h; Lighter 0,00085%/h; prémio HL negativo. Sem squeeze de funding.
- Liquidações HL: 24h longs $439M vs shorts $95M; hoje 07:00 longs $31,7M (flush até 50 166) e 08:00 shorts $4,7M (spike a 51 641). Lighter: ~$0,9M às 07:00.
- OI HL: 36,3k BTC (3 dez 00:00) → 49,6k (15:00) → 43,4k (4 dez 03:00) → 47,2k (08:00, +8,5% em 2h com o preço a cair): posições novas a pressionar o mínimo. OI Lighter: $121M → $95,9M (−20%), estável ~$96–98M nas últimas 12h (sem adição de posições no mínimo).
- CVD HL desde 4 dez 00:00: −$220M líquidos (venda); 07:00 −$134M. Às 08:00 delta ≈ 0 com preço a recuperar (absorção passiva ligeira).
- Mapa de liquidações HL (±12%): longs ~$380M abaixo (concentrados 46 300–48 800), shorts $228M acima (54 400–56 000). Risco de cascata abaixo e combustível de squeeze acima.

**Plano A — long em varrimento + reclaim (preferido, condicional)**
- Zona: 47 300–48 300. Só com varrimento (wick) e fecho 15m/1H de volta acima de 48 300–48 800, CVD 1H a virar positivo.
- Stop 46 200 (abaixo do cluster 46 300).
- TP1 50 100 · TP2 52 700 · TP3 54 700.
- R:R (entrada 47 800): 1,4 / 3,1 / 4,3. Entrada 47 300: 2,5 / 4,9 / 6,7.
- Invalidação: fecho 4H < 46 200; fecho 1D < 47 300.

**Plano B — long tático na zona da ideia (só com confirmação)**
- Zona: 50 100–51 000. Confirmação: varrimento de 50 088 sem fecho 1H < 50 000 e fecho 1H > 51 000 com CVD 1H positivo; ou fecho 1H > 51 650.
- Stop 49 700.
- TP1 52 700 · TP2 54 500 · TP3 55 800.
- R:R (entrada 50 500): 2,75 / 5,0 / 6,6. R:R (entrada 51 000): 1,3 / 2,7 / 3,7.
- Invalidação: fecho 4H < 50 000 (perda limpa); fecho 1D < 50 000 invalida a ideia na zona atual e passa a vigiar o Plano A.

**Agora a ~51 100:** stop 49 700 (1 400) para TP1 52 700 (1 600) = R:R 1,1, abaixo da EMA20 1H e do VWAP do dia, com mínimos descendentes. Não é setup.

**Riscos:** apanhar faca (macro bearish, RSI 1D 16,3, mínimo desde ago 2024); ~$380M de longs liquidáveis abaixo funcionam como íman; um bounce de alívio até 54 400–55 800 é plausível por sobrevenda extrema e $228M de shorts acima. Horizonte: dias a poucas semanas; sizing do utilizador.

**Fontes:** 0xArchive (Hyperliquid + Lighter: summary, candles 1D/1H/15m, OI, funding, liquidações, CVD, níveis de liquidação, orderbook; snapshot 08:57–08:58 Lisboa) e OKX BTC-USDT-SWAP (1W/1D/4H/1H/15m para EMA/RSI/MACD/ATR/VWAP, por a 0xArchive só ter 30 dias de histórico no plano atual).

- Risk: _por preencher_
