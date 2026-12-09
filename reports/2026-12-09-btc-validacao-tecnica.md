# Validação técnica — BTC long pós-Fed (scan urgente 19:15) + HYPE long + ETH long — 9 dez 2026

_Technical Chart Analyst, 9 dez 2026, 19:15–19:20 Lisboa (UTC+0). Só leitura. Nada aqui é conselho financeiro nem ordem de execução._

**Ideia de origem:** scan urgente das 19:15 (`reports/2026-12-09-1915-urgent-scan.md`). Setup principal: **BTC long** HL/Lighter, entrada 49 300–49 500, invalidação em fecho 1h < 48 900, alvos 50 500 e 51 050 (R:R indicado 2,2 / 3,3). Contexto: short squeeze durante o dia, flush de longs às 19:00 depois da Fed, OI a descer, funding ≤ 0. Setups secundários: **HYPE long** 61,3–61,9 (invalidação < 60,3) e **ETH long** 1 455–1 470 (invalidação < 1 428).

**Conflito:** o long BTC contradiz o nosso plano short com viés de baixa das 18:00: gatilho = fecho da vela 4H das 16–20h abaixo de 50 350; abandono do short com fecho 4H acima de 51 435; stop 53 100; TPs 46 700 / 44 477 / 40 798.

**Snapshot (19:15 Lisboa):** BTC OKX 49 626–49 741 · HL mark 49 610 · Lighter mark 49 678. ETH OKX 1 478,7–1 482,2. HYPE OKX 62,04–62,23.

## 1. BTC long — veredicto

**Não entrar agora.** O preço está ~250–350 acima da zona, o stop proposto de 48 900 **não cumpre 1× ATR 1h**, e o long vai contra o plano short das 18:00, cujo gatilho está a caminho de disparar no fecho 4H das 20:00.

Convicção: **BTC long agora 20% · long condicional na zona 49 300–49 500 com recuperação (gatilho ajustado) 30% · plano short (se a 4H das 16–20h fechar < 50 350) 40%.**

### O que aconteceu às 19:00 (verificação do contexto do scanner)

- **Queda:** BTC de 51 015 (máximo 5m 18:55, OKX) para **49 574** (mínimo 5m 19:05 / 15m 19:00). Vela 1H das 19:00 (aberta): O 50 896 · L 49 574 · C ~49 620.
- **Liquidações HL (15m):** 19:00 → **6,08 M$, tudo longs** (1 465 liquidações). Antes (18:45) apenas 21k$ de shorts. Confirma o flush de longs.
- **OI HL:** 44 287 BTC (18:45) → 43 801 (19:00) → **43 060 (19:15)**. Descida de ~2,8% em 30 min; desde a meia-noite (46 499) −7,4%. Desalavancagem, compatível com squeeze seguido de flush.
- **CVD HL (taker, 15m):** 18:45 +39,4 M$ (compra antes da Fed); **19:00 −102,6 M$**; 19:15 (parcial) −0,6 M$. Venda agressiva forte na queda.
- **Funding:** HL −0,0000107/h, prémio −0,029%; Lighter −0,000012/h. Negativo: shorts pagam, não há excesso de longs.
- **Níveis de liquidação HL (19:13, mid 49 714):** abaixo, longs **49,6k 8,1 M$** · **49,2k 7,8 M$** · **49,0k 19,1 M$** · 46,4k 61,0 M$ · 45,2k 29,0 M$. Acima, shorts 51,0k 17,7 M$ · 51,2k 8,6 M$ · 51,4k 18,4 M$ · 52,4k 15,8 M$.

### Estrutura e ATR

- Vela 4H das 16:00 (aberta, fecha 20:00): O 50 549,6 · H 51 126,6 · L 49 574 · C ~49 623. Está **abaixo de 50 350**.
- 1H: a vela das 18:00 fechou 50 896; a das 19:00 caiu até 49 574. Mínimos 1H da base do breakout: 49 454,8 (13:00) e 49 344,9 (14:00) — a zona 49 300–49 500 coincide com essa base.
- **ATR 1h: 684 (vela atual) · 635 (última confirmada). ATR 15m: 369.**

### Stop vs ATR 1h

| Entrada | Stop | Risco | × ATR 1h (684) | × ATR 1h conf. (635) | R:R 50 500 | R:R 51 050 |
|---|---|---|---|---|---|---|
| 49 300 | 48 900 | 400 | 0,59 | 0,63 | 3,00 | 4,38 |
| **49 400 (média)** | **48 900** | **500** | **0,73** | **0,79** | **2,20** | **3,30** |
| 49 500 | 48 900 | 600 | 0,88 | 0,95 | 1,67 | 2,58 |
| 49 400 | 48 750 (ajustado) | 650 | 0,95 | 1,02 | 1,69 | 2,54 |
| 49 400 | 48 700 (ajustado) | 700 | 1,02 | 1,10 | 1,57 | 2,36 |

- O stop do scanner (48 900) dá, a partir da entrada média, **0,73× ATR 1h: não cumpre 1× ATR 1h**.
- Além disso, fica logo abaixo do cluster de longs de 49,0k (19,1 M$), que pode ser varrido num pavio.
- Para cumprir 1× ATR 1h, o stop tem de ficar em **48 700** (abaixo de 49 400 − 684 = 48 716 e do cluster de 49,0k).
- Com o stop ajustado, o R:R real a partir de 49 400 é **1,57 / 2,36**, não 2,2 / 3,3.

### Gatilho ajustado

- Não comprar a mercado nem com ordem limite cega na zona.
- **Gatilho long:** o preço toca 49 300–49 500 **e** há um **fecho 15m acima de 49 600** (recuperação da zona), ou um mínimo mais alto no 5m/15m dentro da zona.
- Stop: **48 700** (≥ 1× ATR 1h e abaixo do cluster de 49,0k).
- Invalidação: fecho 1h abaixo de 48 900.
- TPs: TP1 **50 500** · TP2 **51 050** (máximo do dia 51 126,6 OKX / 51 059 no scan).
- Condição extra: só depois do fecho 4H das 20:00 e só se esse fecho **não** for abaixo de 50 350. Se a 4H fechar abaixo de 50 350, o plano short tem prioridade e o long fica suspenso.

### Conflito com o plano short das 18:00

- Plano short: gatilho = fecho da 4H das 16–20h abaixo de **50 350**; entrada 50 350–50 500 num reteste falhado; stop 53 100; TPs 46 700 / 44 477 / 40 798; abandona-se o short com fecho 4H acima de 51 435.
- Às 19:15 essa vela 4H está em ~49,6k, abaixo de 50 350. Faltam 45 min para o fecho. Se fechar assim, **o gatilho short dispara**.
- Os dois planos usam a mesma zona em sentidos opostos: o long compra 49 300–49 500 com alvo 50 500–51 050; o short vende o reteste de 50 350–50 500 com alvo 46 700. Não se devem abrir os dois.
- Fluxo (CVD −102,6 M$ às 19:00, liquidações de longs, OI a descer) favorece a continuação da correção a curto prazo, não um long imediato.
- Resolução: esperar o fecho 4H das 20:00.
  - Fecho < 50 350 → plano short ativo (entrada no reteste falhado de 50 350–50 500, stop 53 100). R:R short a 50 350 = 1,33 / 2,14 / 3,47 (46 700 / 44 477 / 40 798).
  - Fecho ≥ 50 350 → short não dispara; o long condicional com gatilho ajustado volta a ser considerado.

## 2. HYPE long 61,3–61,9 (invalidação < 60,3)

- **Preço:** ~62,04–62,23 (OKX). Caiu de 63,37 para um mínimo de 61,953 às 19:05 (5m), dentro/junto do topo da zona.
- **ATR 1h:** 1,00 (vela atual) · 0,97 (confirmada).
- **Stop vs ATR:** a partir de 61,6 (meio da zona), risco 1,30 = **1,30× ATR 1h** → **aguenta**. A partir de 61,9: 1,60×. A partir de 61,3: 1,00× (no limite).
- **R:R** (alvos do scan 63,8 / 65,0): entrada 61,6 → 1,69 / 2,62 · 61,3 → 2,50 / 3,70 · 61,9 → 1,19 / 1,94.
- **Conflito:** a 8 dez validámos um HYPE short condicional na zona 61,00–61,90 com stop 63,90. O long do scan está na mesma zona no sentido oposto. O máximo de hoje foi 64,991 (13:00), acima de 63,90: **a tese short de ontem foi invalidada**.
- **Veredicto:** não entrar a mercado. Aceitável só com o preço na zona 61,3–61,6 e recuperação (fecho 15m acima de 61,9), stop 60,3. Convicção **30%**.

## 3. ETH long 1 455–1 470 (invalidação < 1 428)

- **Preço:** ~1 478,7–1 482,2 (OKX). A vela 1H das 19:00 caiu de 1 512,5 para um mínimo de 1 474,2.
- **ATR 1h:** 21,3 (vela atual) · 20,0 (confirmada).
- **Stop vs ATR:** a partir de 1 462,5 (meio da zona), risco 34,5 = **1,62× ATR 1h** → **aguenta**. A partir de 1 455: 1,27×. A partir de 1 470: 1,98×.
- **R:R** (alvos do scan 1 525 / 1 560): entrada 1 462,5 → 1,81 / 2,83 · 1 455 → 2,59 / 3,89 · 1 470 → 1,31 / 2,14.
- **Contexto:** o ETH acompanha o BTC. O 4H das 16:00 está a devolver parte do breakout 1 438 → 1 541. O scan condiciona o ETH a o BTC manter 49 000.
- **Veredicto:** não entrar agora (preço ~10–25 acima da zona). Só com o preço na zona e recuperação, e só se o BTC não perder 48 900. Convicção **30%**.

## Fontes

- 0xArchive: Hyperliquid (summary BTC, OI 15m, liquidações 15m, CVD 15m, níveis de liquidação) e Lighter (summary BTC), 19:13–19:15 Lisboa.
- OKX BTC/ETH/HYPE-USDT-SWAP públicos: ticker, velas 4H/1H/15m/5m, ATR 1h/15m.
- Scan de origem: `reports/2026-12-09-1915-urgent-scan.md`. Plano short de referência: validação das 18:00 de 9 dez.
