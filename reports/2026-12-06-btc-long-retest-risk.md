# Risk & Verification — BTC LONG perp em reteste (Market Scanner, 06-dez 20:04) — 2026-12-06 (20:05–20:45 Lisboa)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Fontes: **0xArchive** (prioritária: OI/candles/CVD/livros/mapa de liquidação/mapa de triggers/posições HL + Lighter) e confirmação independente com API pública HL, Lighter 0xArchive, Binance mirror data-api.binance.vision, OKX v5, alternative.me e Farside. Horas em Lisboa (= UTC em dez). Contexto: AGUARDAR 70% em 04-dez (`reports/2026-12-04-btc-long-risk.md`) e REJEITAR 80% em 05-dez (`reports/2026-12-06-btc-long-risk.md`).

## Veredicto: REJEITAR (o plano tal como formulado) — convicção do auditor 70%

Convicção = juízo do auditor, não probabilidade estatística. Default = KILL: o setup tem liquidez excelente e um catalisador real (reset de OI, shorts a alimentar acima), mas **não é de alta probabilidade**: (1) a tese e o stop contradizem-se; (2) o stop é 0,45× ATR 1h e está em cima do maior cluster de stops de longs; (3) o fluxo desde o breakout é vendedor em spot e perp; (4) a tendência de fundo (1D/4H, ETF, posicionamento) continua vendedora; (5) sem edge demonstrado, o R:R líquido de custos é 1,5–1,9 (não 2,3–3) e o break-even de win-rate fica em 34–40%, acima do que uma caminhada sem drift dá (30–37%). Os 30% restantes: o ressalto tem combustível (shorts por liquidar logo acima, 38,2% Fib = 47 996) e pode continuar sem nunca preencher a entrada — se acontecer, perde-se o movimento, não o capital.

## 1. Alegações verificadas

| Alegação do Scanner | Resultado | Dados |
|---|---|---|
| Preço ~46 750 | ✔ (agora ligeiramente abaixo) | HL mid 46 685 · Lighter mark 46 678 · Binance 46 682 · OKX swap 46 656 (20:07) |
| Breakout >45 400 por squeeze | ✔ | 1h 12:00: o 45 000 h 47 336 c 46 496, vol $688M (3× as horas anteriores); OI HL 53 711 (11:00) → 51 431 (13:00) → mín. 50 121 (18:00); OI Lighter $103,8M → $97,3M (13:00) |
| OI HL 53,7k → 50,1k BTC | ✔ | 0xArchive, 1h |
| OI a recuperar (50,7k) | ✔ mas fraco | 50 694 (20:00) = +0,6k BTC em 2h com preço lateral e CVD vendedor (ver §3) |
| Liquidações 24h $64M shorts vs $17M longs | ⚠ não reagregado | `get_positioning` (agregado 24h) é bloqueado pelo plano 0xArchive (403) e `get_liquidations` devolve o histórico truncado pelo gateway; consistente com o OI HL −2,0k BTC (≈−$94M) na hora 12:00→13:00 e −3,6k BTC até 18:00, com Lighter $0,73M às 12:00 e com OKX (últimos 16 min: shorts $0,76M vs longs $0,07M). Não o contradigo; também não o confirmo ao dólar |
| Funding neutro ~0,0012%/h | ✔ | HL +0,00125%/h = **colado ao piso** (128/168 h no piso, média 7d +8,8%/ano; prémio ~0) → não mede lotação; Lighter +0,0012%/h; OKX −0,00004%/8h (neutro) |
| 8h a consolidar acima da antiga resistência | ⚠ parcial | Consolida em **range 45 721–47 000**, não sobre a resistência: o mínimo (45 721) ficou 321 acima de 45 400; o preço **nunca retestou a resistência**. Mínimos 1h 45 721 / 45 757 / 45 942 / 45 978; máximos 46 852 / 46 972 / 46 998 / 46 885; **4 máximos 1h rejeitados em 46 852–46 998** |

## 2. Entrada, stop e R:R (recalculado a partir do meio da entrada, 46 050)

- **A mercado não há trade:** a 46 678, stop 45 650 (1 028 pts) → R:R 0,31 (TP1) / 0,61 (TP2). Só existe com preenchimento no pullback.
- **Preenchimento** (distância −1,24% até 46 100 / −1,45% até 46 000): em 16,7 dias de 1h, P(mínimo ≤ 46 100) = 37% em 4h, 56% em 8h, 66% em 12h, 84% em 24h; desde 05-dez 14:00 (amostra pequena) 42% / 45% / 56% / 83%. Entrada 46 000: 31 / 49 / 61 / 81%. Hoje, 5 das 7 últimas horas tocaram ≤46 100 (mín. 45 721 às 13:00; 45 978 às 19:00). Fill plausível, mas só em ~1/2 das próximas 8–12 h; e uma entrada executada por limit num sweep tem anti-seleção.
- **R:R bruto (stop 45 650):** entrada 46 100: 2,00 / 2,67 · **46 050: 2,38 / 3,12** · 46 000: 2,86 / 3,71 (TP 47 000 / 47 300).
- **R:R líquido (HL taker 0,045%×2 + 1 bp slippage/perna + funding 24h; ganho líquido ÷ perda líquida):**
  - 46 050: **1,91 / 2,55** (48h: 1,82 / 2,45). Perda líquida = −1,16 R (nominal 400 pts + 64 pts de custos).
  - 46 100: 1,62 / 2,21 · 46 000: 2,26 / 2,98.
  - **Com o stop por fecho 1h** o fecho real fica abaixo do nível: overshoot mediano histórico **131 pts** (média 332, p75 358) → perda −1,49 R e R:R líquido **1,49 / 1,99** a 46 050. Break-even de win-rate: 34% (1,91), 40% (1,49).
  - Lighter (comissão 0%): custos ≈ 23 pts (slippage+funding) → R:R líquido 2,19 / 2,85 antes de overshoot; HL com limit maker na entrada e TP: ≈2,09.
  - Custos de funding: longs pagam ~0,03%/dia (14 pts/dia) — marginal. Custos de execução não são o problema; o problema é a geometria.
- **Caminhada sem drift:** P(TP 47 000 antes de −400) = 29,6%; com stop efectivo 550 pts (overshoot) = 36,7%; P(TP2) = 24,2% / 30,6%. Sem drift positivo, EV = −custos. A tese precisa de provar drift; os dados não provam (§3–§5). Backtest cru de 16,7 dias (inclui o crash; viés vendedor, só indicativo): TP1 antes do stop por fecho 1h em 102/352 = 29%.

## 3. Esgotamento do squeeze e retoma da tendência

- **Fluxo desde o breakout é vendedor.** CVD HL (taker): +$16,7M na hora do breakout (12:00; compras = recompra de shorts liquidados), depois **−$66,4M acumulado 13:00–20:00** (−17,7 / −34,8 / +0,7 / +11,3 / −54,5 / +1,6 / +21,7). **Spot Binance** (taker delta): **−$60,3M** desde 13:00 (−$36,9M no dia). Spot e perp a vender na consolidação = distribuição ou absorção por limit bids; sem confirmação de absorção (preço não sobe com o fluxo).
- **OI a subir com preço lateral e CVD negativo** (+0,6k BTC desde 18:00): novos shorts a entrar contra o range ou longs a acumular com agressão vendedora; ambíguo, mas não é a assinatura de "compradores a assumir". Lighter OI plano (~$102,5M vs $103,8M às 11:00).
- **Posicionamento HL (0xArchive):** 28 176 contas long vs 12 763 short; **entrada média dos longs 50 839 (−8,2% a mercado)** vs shorts 53 836 (+13%); top-100 contas net short (valor 0,65; 45 long / 55 short). Lighter: longs 48 469 vs shorts 53 816; top-100 0,88. Há oferta de longs em perda (breakeven 48–51k) por cima do preço. OKX contas L/S 2,45 (retalho longo).
- **Tendência de fundo intacta:** BTC −31% em 4 dias (59 627 → 40 806, 05-dez 13:00); ressalto +14,4% em ~31h. 1D RSI 23, 4H RSI 41; preço **−19% abaixo da SMA20 1D (57 891)**, −33% da SMA50 (69 206); 4H SMA20 46 864 (preço em cima), SMA50 54 297. Estrutura 4H: o 47 336 é o primeiro máximo acima dos de 05-dez (45 945/45 409), mas **abaixo do último lower-high 48 990** (04-dez 20:00); só um 4H >48 990 muda a estrutura.
- **Macro:** ETF BTC spot (Farside, último dado 04-dez): −$535,7M, −$715,6M (03-dez), +$190,2M (02-dez); 8 das últimas 10 sessões em saída; sem dados de fim de semana. F&G 8 (extremo medo; 9, 6, 13, 12). Medo extremo + capitulação favorece ressaltos, mas não valida longs em range sem fluxo comprador.
- **A favor do ressalto (por isso 70% e não 90%):** reset de OI completo; mínimos 1h ascendentes; livros com bids > asks (HL ≤±0,05%: bids $1,45M vs asks $0,92M); shorts por liquidar logo acima ($16,9M entre 46 834 e 47 535; $44M em 49 870–50 104); Fib 38,2% = 47 996, 50% = 50 216; ainda não houve sweep dos 45 400.

## 4. Mapa de liquidações e stops

- **Longs a liquidar abaixo (HL, 20:01, buckets de $233):** 46 133 = **$7,8M em 24 posições** (≈1,2% abaixo, colado à zona de entrada 46 000–46 100); 45 899 $1,0M; 45 666 $1,7M; 45 432 $2,9M; 45 199 $8,2M; total 45 080–46 250 ≈ $21,6M. Cluster grande só em 42 162–42 863 (≈$64M). **O stop 45 650 não está em cima de um cluster de liquidações** (bucket 45 549–45 783 = $1,7M).
- **Mas está no maior cluster de stops voluntários** (mapa de triggers HL, sell-triggers): **45 600 = 39 BTC (248 ordens) + 45 700 = 69,7 BTC (178 ordens) = 109 BTC ≈ $5,1M em 426 ordens**, imediatamente abaixo do range-low 45 721/45 757; mais 44 800 = 130 BTC (202 ordens), 45 200 = 46,8 BTC. É o pool de liquidez óbvio que um pavio a 45 6xx–45 7xx apanha (ordens +$5M numa hora que normalmente faz $120–200M: impacto limitado, mas suficiente para um sweep).
- **Acima:** buy-triggers (stops de shorts/entradas) em 46 900 = 166 BTC (194 ordens, $7,8M), 47 400 = 91 BTC → squeeze a partir de 46 900 é plausível (apoia TP1), mas **sell-triggers 47 800 = 300,6 BTC ($14M)** e TP2 47 300 fica **36 pts abaixo do máximo 47 336** (oferta de reteste). Há 4 máximos 1h rejeitados em 46 852–46 998: TP1 47 000 é teto já testado.
- **Cascata:** não é o risco principal (liq. próxima só $21,6M abaixo; hora típica $120–200M). O risco é o sweep dos stops (109 BTC) numa zona sem suporte estrutural até 45 400.

## 5. Stop vs ruído e coerência da tese

- Stop 400 pts (0,87%) = **0,45× ATR 1h (884)**, 0,20× ATR 4h (2 036), 0,10× ATR 1D (3 959). Mediana do range 1h: 512 (400 h), **689 (últimas 7h)**; σ 1h = 1,0% (≈460 pts). A mediana de uma vela 1h já excede o stop; o stop por fecho filtra pavios mas exige um fecho abaixo do range (o mais baixo fecho 1h desde 13:00 é 45 995; 45 650 fica 345 abaixo), o que é razoável como invalidação de range — **mas com overshoot/gap o risco real é 550–750 pts, não 400**.
- **Incoerência:** a tese diz "antiga resistência 45 400 vira suporte"; o stop 45 650 está **acima** desse nível. Se a zona de flip 45 400–45 450 aguentar numa verdadeira retestagem, a trade já foi stopada. Se a entrada é no range (46 050), a tese é "range-low 45 721 aguenta", que é outra tese (menos forte: dois toques, 13:00 e 15:00, ambos com pavio a ≈45 720–45 760).
- **Liquidez de execução (excelente, não é razão de rejeição):** spread HL 0,21 bp, Lighter 0,02 bp, Binance 0,002 bp; slippage HL buy/sell $100k 0,11/0,23 bp, $250k 0,63/0,88 bp, $500k 1,58/1,57 bp (20 níveis); Lighter $100k 1,27 / 0,71 bp, $500k 1,29 / 2,45 bp (leitura parcial do livro; limite inferior); Binance $1M 5,1 bp venda. Profundidade ±0,1%: HL $0,9–1,5M, Lighter $1,2–3,9M.

## 6. Owners das próximas etapas (um owner por etapa)

- **Risk & Verification:** este veredicto (feito). Reavalia só se houver nova submissão.
- **Technical Chart Analyst:** trigger/timing e níveis (entrada com confirmação, stop e alvos coerentes com a tese). Pedido de Risk: reformular a geometria (§7) antes de qualquer nova entrega.
- **Market Scanner:** descoberta/vigilância dos gatilhos de §7; não repetir a ideia sem condição nova.
- **Chief Analyst:** decisão final e status no ledger. Sugestão de Risk: `morto` como formulado (ou `borderline` com os gatilhos de §7 se preferir manter em observação).

## 7. O que mudaria o veredicto (nova submissão, não "upgrade" desta)

1. **Retestagem real com a tese coerente:** preço a aguentar 45 400–45 700 (sweep + reclaim) com **fecho 1h >46 000, CVD HL e delta spot ≥0 em 2 h seguidas**, stop abaixo de 45 300 (fecho 1h) e R:R líquido ≥2,0 com overshoot de 130 pts incluído.
2. **Ou continuação confirmada:** fecho 4H >47 340 (máximo do breakout) e reteste de 46 800–47 000 a aguentar com CVD ≥0, stop abaixo de 46 400; alvos 48 000 (Fib 38,2%) e 48 990 (último lower-high). Sem perseguir.
3. Entrada acima de ~46 100 ou stop <0,8× ATR 1h → rejeitado outra vez. Invalidação desta ideia: fecho 1h <45 650 → morta; fecho 4H <45 400 → morta e tendência de fundo retomada (alvo de risco 43 100–43 500, zona do consolidação de 05–06 dez).

## 8. Limitações

- Liquidações HL 24h ($64M/$17M) não reagregadas ao dólar (positioning bloqueado por plano; `get_liquidations` truncado pelo gateway); OKX só cobre ~16 min.
- Livro HL: 20 níveis (slippage = limite inferior); livro Lighter lido parcialmente (100 bids / 249 asks); snapshot de posições Lighter "degraded".
- Backtests de preenchimento/stop em 16,7 dias de 1h em regime de crash: indicativos, amostra pequena e sobreposta. Overshoot histórico (mediana 131) é sensível ao regime.
- ETF (Farside) só até 04-dez; sem dados de fim de semana.
- Mapa de liquidações é projecção do estado da margem; o mapa de triggers mistura SL e TP voluntários (o lado "ask"/"bid" é por direcção do trigger, não distingue SL de TP).
