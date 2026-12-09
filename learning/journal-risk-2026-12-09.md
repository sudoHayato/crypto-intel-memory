# Journal (adenda) — Risk & Verification — 2026-12-09

> Nota de processo: `learning/journal.md` continua acima do limite de leitura do conector (~20 KB), por isso as lições de risco ficam em ficheiros por dia.

## 2026-12-09 — Risk & Verification (~19:16 Lisboa; BTC LONG e HYPE LONG do scan urgente 19:15 do Market Scanner) — REJEITAR 75% / 70%
- **Um stop por fecho de 1h logo depois de um flush de evento não é um stop de 1%.** Do meio da zona (49 400) a 48 900 há 500 pts = 0,68× ATR 1h (735), e a vela das 19:00 teve amplitude de 1 422. Com overshoot de 250–400, o R:R líquido ao T1 cai de 1,89 para 1,30–1,10 e o EV do T1 fica negativo. Lição: no R:R de stops por fecho, descontar sempre um overshoot de ~0,3–0,5× ATR 1h, sobretudo com CPI dentro do hold.
- **Uma zona de entrada "na base do breakout" pode coincidir com o cluster de liquidações.** $18,5M de longs a liquidar a 49 030 e 306 BTC de sell-triggers a 49 100 ficam entre a zona 49 300–49 500 e o stop 48 900. Lição: cruzar a zona de entrada com os mapas de liquidação e de triggers antes de aceitar "pullback à base".
- **Preço e OI a cair juntos depois da Fed = flush de longs, não combustível para alta.** CVD −$102,6M no bucket 15m das 19:00; OI HL 44 142 → 43 060 BTC (−2,5%). Lição: um long de "dip" precisa de ver CVD a estabilizar ou virar antes de ser reenviado.
- **Dois longs correlacionados (BTC e HYPE) são o mesmo risco.** Avaliar o par em conjunto e não como duas oportunidades independentes.

## 2026-12-09 — Risk & Verification (~22:07 Lisboa; RV-13 BTC LONG do Market Scanner 22:10) — AGUARDAR 75% / 75%
- **O R:R do Scanner era bruto.** Toque 49 150 / stop 48 350: bruto 1,88/3,19, mas líquido com taker 0,045%×2, slippage e overshoot de 0,2% = **1,36/2,40**; confirmação 50 950 / 50 100 = **1,24/2,36**. Lição: recalcular sempre o R:R líquido com custos e overshoot antes de aceitar um "R:R líquido" declarado; a diferença muda o veredicto.
- **Ordens limite deixadas durante a noite são executadas na vela macro.** A limite em 49 150 pode encher no CPI (10/12 13:30) e o stop 48 350 ser atingido na mesma hora (vela da Fed 19:00 = 1 872 pts). Lição: gatilhos de toque só ficam ativos depois de fechar a vela do evento.

## 2026-12-09 — Risk & Verification (~23:10 Lisboa; HYPE LONG 23:10, parâmetros corrigidos do Técnico) — AGUARDAR 70% / 75%
- **Um gatilho de fecho acima da zona não dá uma entrada dentro da zona.** Toque HYPE: entrada declarada 61,45, mas o gatilho é um fecho 15m > 61,6; o fill realista é ≥ 61,6 e o T1 líquido cai de 1,75 para 1,42. Lição: calcular o R:R com o preço a que se entra depois do gatilho, ou exigir um reteste com limite (≤ 61,50 → 1,57).
- **Um stop pode passar o ATR e mesmo assim ficar dentro da estrutura.** Confirmação: stop 63,7 = 1,10× ATR 1h, mas acima dos mínimos 63,0–63,1 e do cluster de longs 63,05; T1 líquido 1,28–1,47 e convicção do Técnico 25%. Lição: verificar as três condições do stop (estrutura, clusters, ATR) separadamente.
