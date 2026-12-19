# ETH-PERP (Hyperliquid) — validação técnica pós-breakout — 2026-12-19 06:15 (Europe/Lisbon = UTC)

Fontes: 0xArchive (Hyperliquid ETH e BTC: resumo, candles 15m/1h/4h/1d, OI, funding, CVD, liquidações, níveis de liquidação; Lighter ETH: resumo), API pública Hyperliquid `info` (`l2Book` com `nSigFigs` completo/4/3/2, `metaAndAssetCtxs`), OKX `ETH-USDT-SWAP` e `BTC-USDT-SWAP` (histórico 15m/1H/4H/1D/1W, ATR, EMAs, RSI, MACD, VWAP, perfil de volume, correlação) e regras ativas em `rules/team-rules.md` e `playbooks/perps-playbook.md` (v1.2). Leitura entre as 06:13 e as 06:15 Lisboa (= UTC). Dados só de leitura; sem ordens. Não é aconselhamento financeiro.
Convenção de horas: Lisboa = UTC, sem deslocamentos. "Vela 1h das 05:00" = abre às 05:00 e fecha às 06:00.

## Veredicto
**SEM TRADE (NO TRADE) como call standard.** Nenhum setup cumpre simultaneamente o limiar de probabilidade de **55–60%** (`rules/team-rules.md` e `playbooks/perps-playbook.md` v1.2), R:R líquido ≥1,5 no T1 e ≥2,5 no T2 (com comissões de 0,07% e 0,10%) e stop estrutural ≥1× ATR 1H (tipicamente ≥2× ATR 1H = 45,44$) além de estrutura e clusters de liquidação.

Resumo dos três caminhos avaliados:
1. **Pullback LONG 1 495–1 515 — ELIMINADO (KILL):** contra-tendência HTF, book real da HL fino na zona (1 500 com apenas 0,35M$), clusters de longs logo abaixo (1 490; 1 471; 1 458,6; íman principal em 1 427,2 com 21,74M$) e R:R falha com stop estrutural (1 445–1 448).
2. **Pullback LONG profundo 1 440–1 460 — OBSERVAÇÃO TÁTICA / ALTO RISCO (prob. 30–35%, falha 55–60%):** geometria válida com stop em 1 400 e alvos 1 555 / 1 620 (T1 1,52–2,78; T2 2,58–4,36 líquidos), mas contra-tendência HTF, book fino (0,27–0,64M$/faixa) e exige invalidação total do breakout (−7% a −8%).
3. **SHORT em resistência 1 615–1 625 — MELHOR CANDIDATO EM OBSERVAÇÃO / CONDICIONAL (prob. 40–45%, falha 55–60%):** **a favor da tendência HTF** (1W/1D bearish), na confluência de EMA200 4H (1 620,7) e máximo de 04/12 (1 627,0), após eventual varrimento do cluster de shorts de 25,68M$ em 1 590,4, com BTC sob o POC macro (47 350–47 680). Parâmetros completos de observação: entrada limite **1 615–1 625**, SL **1 680**, T1 **1 500** (50% + BE), T2 **1 440** (T1 1,70–2,21; T2 2,60–3,28 líquidos). Não armar a mercado nem a 1 565: o cluster de 25,68M$ em 1 590,4 (+1,6%) é combustível imediato de squeeze.

---

## 0. Regras ativas verificadas
- **`rules/team-rules.md` (atualizado em 2026-12-18):** pivô confirmado para mesa de perps na Hyperliquid; bots estritamente read-only; probabilidade mínima **55–60%** para calls standard; R:R líquido **≥1,5 no T1** (50% + BE) e **≥2,5 no T2**; setups contra-tendência ou abaixo do limiar marcados explicitamente como táticos / alto risco.
- **`playbooks/perps-playbook.md` (v1.2, 2026-12-18):** classificar tendência core vs contra-tendência tático (Regra 1.1–1.2); stops além da estrutura, do 0,786 e dos clusters de liquidação, tipicamente ≥2× ATR 1H (Regra 3.1–3.2); cruzar funding, OI, CVD, `l2Book` e clusters (Regra 4.1); evitar limites cegos contra a tendência e calcular o custo da confirmação (Regra 4.2–4.3); registar calendário macro (Regra 5.2); gestão 50% T1 + BE, higiene pós-saída com 0 ordens órfãs e divisão 50/50 de lucros realizados (Regras 6.2–6.7).
- **Calendário macro (Regra 5.2):** sábado, 19/12/2026 — sessão de fim de semana, sem publicações macro dos EUA na janela; liquidez tendencialmente mais fina em faixas afastadas do spot, o que aumenta o risco de pavios de liquidação.

---

## 1. Estrutura multi-timeframe, fluxo e liquidez (ETH-PERP)

### Preço atual (06:13–06:15 Lisboa = UTC)
- Hyperliquid: mark **1 564,9**, oráculo 1 565,2, mid **1 565,15**. Lighter: mark 1 564,39 (funding +0,000012, vol 24h 398M$). OKX: último 1 561,95.
- Intervalo 24h (HL): mínimo **1 419,0** (18/12 13:00), máximo **1 578,0** (19/12 05:45; OKX 1 579,0). Movimento de **+11,2%** em ~17 horas.

### Macro (1W / 1D) — bias HTF continua bearish
- **1W (OKX):** tendência descendente clara desde 2 777,7 (semana de 28/09) → 2 451 → 2 159 → 1 867 → 1 726 → 1 541,5 (semana de 07/12) → 1 579,0 (semana atual de 14/12, em curso). Preço muito abaixo da EMA20 1W (**2 025,7**) e da EMA50 1W (**2 256,6**). RSI 30,9. MACD −164,7 (sinal −59,6; histograma −105,1). ATR 1W 281,7.
- **1D (OKX, UTC):** preço ainda abaixo da **EMA50 1D (1 729,4)**, da **EMA200 1D (2 032,3)** e da prateleira de quebra de 23/11–03/12 (**1 601–1 670**; abertura de 04/12 em 1 613,8, máximo em 1 627,0). Contudo, a vela diária fechada de 18/12 fechou em **1 515,1**, acima da **EMA20 1D (1 503,7)**, e a vela de hoje superou o máximo de 09/12 (1 540,1 HL / 1 541,5 OKX). RSI 1D 46,4; MACD −94,0 (sinal −115,4; histograma +21,5). ATR 1D 106,6.
- **Classificação (Regra 1.1–1.2):** o bias HTF mantém-se **bearish** abaixo de 1 601–1 670 / EMA50 1D. O movimento atual é um **rally de alívio / short squeeze em LTF** dentro de uma estrutura macro descendente: qualquer **LONG** é **contra-tendência / tático**; um **SHORT** em resistência estrutural é **a favor da tendência HTF**.

### Intermédio (4H) e curto prazo (1H / 15m) — impulso estendido
- **4H (OKX):** RSI **68,7**; preço acima da EMA20 (1 453,7) e EMA50 (1 447,3), mas abaixo da **EMA200 4H (1 620,7)**. MACD +24,45 (sinal +8,45; histograma +16,0). ATR 4H 42,59.
- **1H (OKX):** RSI **74,8** (sobrecomprado); EMA20 **1 514,9**, EMA50 1 474,2, EMA200 1 448,4. MACD +30,73 (sinal +25,56). **ATR 1H (Wilder 14, velas fechadas): 22,72.**
- **15m (OKX):** RSI 67,1; EMA20 1 552,8, EMA50 1 530,4, EMA200 1 472,4. MACD +8,73 (sinal +10,54; histograma −1,82, a perder impulso). ATR 15m 10,02.
- **Sequência recente (HL 1h / 15m):** breakout a partir de 1 515,7 às 00:00 (máx. 1 566,0, vol. 202M$), continuação às 01:00 (máx. 1 574,1, vol. 172M$), consolidação 02:00–04:00 (1 551–1 570) e novo pico às **05:45 (1 578,0)** com fecho em **1 566,9** (pavio superior de 11,1$, rejeição local). Vela 15m das 06:00 em curso: 1 568,9 → ~1 565.
- **VWAPs (OKX):** dia 19/12 **1 553,6**; desde o breakout (18/12 14:00) **1 511,1**; desde o mínimo de 16/12 (16:00) **1 452,8**; semana (14/12) 1 429,6; desde o mínimo de 05/12 1 428,8.
- **Perfil de volume (OKX, estimativa uniforme por vela):**
  - Pós-crash (desde 04/12 00:00, 1H): **POC ~1 445**, **VAH ~1 500**, VAL ~1 360. O ETH rompeu acima deste VAH.
  - Desde 16/12 16:00 (15m): POC ~1 428, VAH ~1 510, VAL ~1 395.
  - Desde o início do impulso (18/12 14:00, 15m): **POC ~1 498**, VAH ~1 550, VAL ~1 455.
- **Fibonacci:**
  - Perna 18/12 mín. 1 419,0 → 19/12 máx. 1 578,0 (HL): 23,6% 1 540,5; **38,2% 1 517,3**; **50% 1 498,5**; 61,8% 1 479,7; 65% 1 474,7; **78,6% 1 453,0**.
  - Perna 16/12 mín. 1 304,0 → 19/12 máx. 1 578,0 (HL): 23,6% 1 513,3; 38,2% 1 473,3; **50% 1 441,0**; 61,8% 1 408,7.

### Suportes e resistências chave (ETH)
- **Resistências:** 1 574–1 579 (máximos de hoje). **1 590,4** (cluster de shorts 25,68M$). **1 601–1 627** (mínimo de 29/11 em 1 601,3; cluster de shorts 1 609,2 [4,72M$]; abertura de 04/12 em 1 613,8; **EMA200 4H 1 620,7**; máximo de 04/12 em **1 627,0**). 1 659–1 672 (clusters de shorts 7,55M$ + 12,69M$; topo da prateleira de 03/12 em 1 670,7). 1 697–1 730 (cluster 13,56M$; EMA50 1D 1 729,4).
- **Suportes:** 1 547–1 554 (mínimo das 05:00 em 1 547,7; VWAP do dia 1 553,6; bids 1 540–1 560). **1 495–1 515** (POC do impulso ~1 498; VAH pós-crash ~1 500; EMA20 1D 1 503,7; VWAP breakout 1 511,1; EMA20 1H 1 514,9; Fib 38,2%–50%). **1 440–1 460** (POC pós-crash ~1 445; EMA200 1H 1 448,4; EMA20/50 4H 1 447–1 454; VWAP desde 16/12 1 452,8; Fib 78,6% em 1 453,0). **1 414–1 427** (cluster de longs 21,74M$ em 1 427,2; mínimos de 18/12 em 1 419,0 e 1 414,4).

### Derivados, fluxo e livro real (`l2Book` HL)
- **Funding:** +0,0000125 (prémio 0,0) na HL e +0,000012 na Lighter. Estável em base neutra-positiva desde 18/12 18:00 (já sem desconto de funding negativo a alimentar squeeze).
- **OI (HL):** 735,9k ETH (18/12 14:00, preço 1 426) → 782,8k ETH (19/12 00:00, preço 1 515) → 780,6k ETH (04:00) → **778,6k ETH** (~1,22B$ nocional total; ~609M$/lado) agora. Expansão de +6,4% na subida, agora plana nos máximos.
- **Liquidações 24h (HL):** 14,50M$ total — **14,49M$ de shorts (99,95%)** contra apenas 6,6k$ de longs. Picos: 18/12 14:00 (4,37M$), 21:00 (5,06M$), 19/12 00:00 (2,52M$), 01:00 (1,86M$). O breakout foi largamente impulsionado por cobertura forçada de shorts.
- **CVD 1h (HL, USD):** forte compra líquida até 01:00 (acumulado desde 18/12 12:00: **+86,3M$**), seguida de saída vendedora nos máximos: 02:00 −5,9M$, 03:00 −5,8M$, e **05:00 −27,35M$** (venda 52,7M$ vs compra 25,4M$) precisamente na vela que fez o novo máximo de 1 578,0 — sinal claro de distribuição/absorção no topo. 06:00 parcial: +3,1M$.
- **Níveis de liquidação projetados (ETH HL, snapshot 06:11:15, mid 1 568,4; buckets ~6,27$):**
  - **Shorts acima:** 1 584,1 (1,16M$), **1 590,4 (25,68M$, 58 pos.)**, 1 602,9 (1,74M$), **1 609,2 (4,72M$)**, 1 621,7 (1,49M$), **1 634,3 (4,51M$)**, **1 659,4 (7,55M$)**, **1 671,9 (12,69M$)**, **1 697,0 (13,56M$)**.
  - **Longs abaixo:** praticamente vazio de 1 565 até 1 525; **1 521,3 (1,44M$)**, **1 490,0 (2,09M$)**, **1 471,2 (3,31M$)**, 1 458,6 (1,60M$), 1 439,8 (1,51M$), 1 433,5 (1,56M$), e **muro em 1 427,2 (21,74M$, 40 pos.)**.
- **Livro real (`l2Book` HL, 06:13:59):**
  - Topo: spread 0,10$; 20 níveis (±2$) com 8,04M$ bids vs 9,21M$ asks.
  - `nSigFigs=3` (faixas de 10$, em M$):
    - **Bids:** 1 560: **19,29** · 1 550: **26,20** · 1 540: **25,84** (71,3M$ acumulados logo abaixo) · 1 530: 7,34 · 1 520: 11,99 · **1 510: 4,72 · 1 500: 0,35 · 1 490: 2,65** · 1 480: 1,84 · 1 470: 1,29 · **1 460: 0,27 · 1 450: 0,63 · 1 440: 0,64**.
    - **Asks:** 1 570: **22,30** · 1 580: **27,21** · 1 590: **18,53** (68,0M$ acumulados) · 1 600: 6,36 · 1 610: **11,52** · 1 620: 5,06 · 1 630: 5,05 · 1 640–1 690: <0,55M$/faixa (ar vazio até 1 700).
  - **Leitura:** o livro tem suporte forte apenas em **1 540–1 560** (71,3M$); abaixo de 1 520 fica muito fino (1 500 tem 0,35M$; 1 440–1 460 somam apenas 1,54M$). Acima, há 68M$ em asks entre 1 570 e 1 590, e se 1 590,4 (25,68M$ shorts) rebentar, há resistência de asks em 1 610–1 630 (21,6M$) e ar vazio acima de 1 635.

---

## 2. Contexto BTC — teste do POC macro (47 350–47 680) e correlação
- **Correlação e beta ETH/BTC (OKX):** 15m 24h **0,868** (beta 1,01); 1H 24h **0,885** (beta 1,24); 1H 7d **0,881** (beta 1,04); 1H 14d **0,886** (beta 0,96). O ETH não se move de forma independente do BTC.
- **BTC agora (06:13–06:15):** HL mark **47 092** (OKX 46 969), máximo de hoje **47 274** (vela 1h das 01:00), depois travado abaixo de 47 200 nas horas das 05:00 e 06:00.
- **Estrutura HTF BTC:** 1W/1D bearish (abaixo de EMA20 1D **49 542** e EMA50 1D 58 336; RSI 1D 33,2, RSI 1W 27,9). O perfil de volume pós-crash (desde 04/12) confirma o **POC macro em ~47 550** (nós principais 47 400–47 800; VAH ~48 400), alinhado com a zona **47 350–47 680**.
- **Livro e liquidações BTC (HL):** asks pesados em 47 100–47 500 (**92,4M$** acumulados: 47 200 com 30,1M$, 47 300 com 24,4M$); clusters de shorts em **47 548 (16,28M$)**, 47 699 (4,10M$), **48 152 (15,75M$)** e 48 907–49 058 (30,28M$). CVD 1h do BTC perdeu força desde as 02:00 (−28,9M$, −3,9M$, −12,3M$), recuperando ligeiramente às 05:00 (+10,3M$).
- **Implicação para o ETH:**
  - **Cenário de rejeição no POC do BTC (base HTF):** falha em 47 274–47 680 puxa BTC para 45 650–45 800 (POC local / bids 45 800) e devolve o ETH a 1 500 e 1 445.
  - **Cenário de squeeze no BTC (risco imediato para shorts precoces):** ruptura acima de 47 350 ativa o cluster de 16,28M$ em 47 548 em direção a 48 150–48 400 (VAH), o que com beta ~1,0–1,2 empurra o ETH através do cluster de 25,68M$ em 1 590,4 até à zona **1 615–1 630**.

---

## 3. Comparação rigorosa dos candidatos e R:R líquido

Método: comissões de ida e volta de **0,07%** e **0,10%** do preço de entrada (somadas ao risco e subtraídas à recompensa). ATR 1H = **22,72**.

### Candidato A: Pullback LONG 1 495–1 515 — ELIMINADO (KILL)
- **Problema estrutural e de stop:** abaixo da zona existem clusters de longs em 1 490 (2,09M$), 1 471,2 (3,31M$) e 1 458,6 (1,60M$), além do Fib 0,786 em 1 453,0 e do muro em 1 427,2 (21,74M$). Pela Regra 3.1–3.2, o stop mínimo aceitável fica em **1 445–1 448** (ou 1 410 abaixo do muro de 1 427).
- **R:R líquido (com SL 1 448, T1 1 590, T2 1 650):**
  - Entrada 1 495 (risco 47 = 2,07× ATR): T1 1,96 / 1,93 · T2 3,20 / 3,17 (passa).
  - Entrada 1 505 (risco 57 = 2,51× ATR): T1 **1,45 / 1,43** · T2 **2,48 / 2,45** (**falha**).
  - Entrada 1 515 (risco 67 = 2,95× ATR): T1 **1,09 / 1,07** · T2 **1,97 / 1,95** (**falha**).
- Mesmo subindo alvos para 1 615 / 1 670 com SL 1 445, a entrada em 1 515 continua a falhar (T1 1,39 / 1,38; T2 2,17 / 2,15). Somado ao book fino em 1 500 (0,35M$) e ao bias HTF bearish, a zona é eliminada.

### Candidato B: Pullback LONG profundo 1 440–1 460 — OBSERVAÇÃO TÁTICA (prob. 30–35%, falha 55–60%)
- **Confluência:** POC pós-crash ~1 445, EMA200 1H 1 448,4, EMA20/50 4H 1 447–1 454, VWAP desde 16/12 1 452,8, Fib 0,786 (1 453,0).
- **Stop estrutural:** **1 400** (abaixo dos mínimos de 18/12 em 1 419,0 / 1 414,4 e abaixo do cluster de longs de 21,74M$ em 1 427,2; risco 40–60 = 1,76×–2,64× ATR 1H). Alvos: **T1 1 555** (50% + BE), **T2 1 620**.
- **Toque 1 440–1 460 (verificado passo 1$, 0 falhas):**

| Entrada | Risco / ATR 1H | T1 1 555 (0,07% / 0,10%) | T2 1 620 (0,07% / 0,10%) | Parcial 50% T1+BE / T1+T2 | Resultado |
|---|---|---|---|---|---|
| 1 440 | 40 (1,76×) | 2,78 / 2,74 | 4,36 / 4,31 | +1,38R / +3,57R | passa R:R |
| 1 450 | 50 (2,20×) | 2,04 / 2,01 | 3,31 / 3,28 | +1,01R / +2,68R | passa R:R |
| 1 460 | 60 (2,64×) | 1,54 / 1,52 | 2,61 / 2,58 | +0,76R / +2,07R | passa R:R |

- **Confirmação (pavio em 1 440–1 460 + fecho 1h > 1 460):** só passa se o fecho for **≤ 1 460** (em 1 465 dá T1 1,35/1,33 e T2 2,33/2,31 — falha).
- **Por que falha o filtro de 55–60%:** contra-tendência HTF; book real quase vazio na zona (0,27–0,64M$/faixa); chegar lá implica queda de −7% a −8% (breakout falhado); taxa base histórica (OKX 1H, ~25 dias, ordem −7,3%, SL −3,4%, T1 +7,2%) foi de apenas 7% T1 antes do stop. Probabilidade estimada: **30–35%** (tático / alto risco).

### Candidato C: SHORT em resistência 1 615–1 625 — MELHOR CANDIDATO EM OBSERVAÇÃO (prob. 40–45%, falha 55–60%)
- **Tese (a favor da tendência HTF):** aguardar eventual squeeze do cluster de 25,68M$ em 1 590,4 (e 4,72M$ em 1 609,2) até à confluência de **EMA200 4H (1 620,7)** + **máximo de 04/12 (1 627,0)** + prateleira de quebra 1 601–1 670, em sincronia com exaustão/rejeição do BTC em 47 350–48 400.
- **Stop estrutural:** **1 680** (acima dos clusters de shorts em 1 634,3 [4,51M$], 1 659,4 [7,55M$] e **1 671,9 [12,69M$]**, e acima da resistência de 03/12 em 1 670,7; risco 55–65 = **2,42×–2,86× ATR 1H**). Cumpre Regra 3.1–3.2.
- **Alvos:** **T1 1 500** (50% + BE; POC do breakout ~1 498 / VAH pós-crash ~1 500 / EMA20 1D 1 503,7), **T2 1 440** (POC pós-crash ~1 445, acima do muro de longs em 1 427,2).
- **Toque 1 615–1 625 (verificado passo 1$, 0 falhas):**

| Entrada | Risco / ATR 1H | T1 1 500 (0,07% / 0,10%) | T2 1 440 (0,07% / 0,10%) | Parcial 50% T1+BE / T1+T2 | Resultado |
|---|---|---|---|---|---|
| 1 615 | 65 (2,86×) | 1,72 / 1,70 | 2,63 / 2,60 | +0,85R / +2,18R | passa R:R |
| 1 620 | 60 (2,64×) | 1,94 / 1,92 | 2,93 / 2,89 | +0,96R / +2,44R | passa R:R |
| 1 625 | 55 (2,42×) | 2,21 / 2,18 | 3,28 / 3,24 | +1,09R / +2,74R | passa R:R |

- **Entrada por confirmação (varrimento > 1 590 + fecho 1h < 1 575, entrada ~1 570–1 575):** **FALHA** o R:R com SL 1 680 (a 1 575: T1 0,70 / T2 1,26) e mesmo com SL mais apertado em 1 645 (a 1 575: T1 1,04 / T2 1,88). Só passaria com entrada ≥ 1 590 e SL 1 645 (T1 1,58/1,56; T2 2,65/2,62), o que deixa o stop exposto aos clusters de 1 659–1 672 (contra a Regra 3.2).
- **Por que não chega a 55–60% agora:** momento 4H/1H ainda forte (fecho diário acima da EMA20 1D; 71,3M$ de bids em 1 540–1 560), liquidez de fim de semana e taxa base histórica (OKX 1H, ~25 dias, short +3,5% acima, SL +3,7%, T1 −7,4%) de 21% T1 antes do stop (58% SL primeiro; T2 após T1 87%). Com a confluência macro e o RSI 1H em 74,8, a probabilidade estimada sobe para **40–45%**, ainda abaixo de **55–60%**.

---

## 4. Gatilho condicional em observação (NÃO aprovado como call standard)
Dado que o veredicto é **SEM TRADE**, os níveis abaixo servem exclusivamente de **referência em observação** para o Chief Analyst (não executar limite cego sem confirmação de fluxo):

- **Ativo / direção:** ETH-PERP, SHORT, Hyperliquid (a favor da tendência HTF).
- **Condição para reavaliar/armar:** extensão até **1 615–1 625** após varrimento de 1 590,4, acompanhada de rejeição (pavio superior em 15m/1h + CVD 1h negativo) e travagem/rejeição do BTC na zona 47 350–48 400.
- **Entrada (toque):** **1 615–1 625** (não abaixo de 1 615; entrada por confirmação abaixo de 1 590 falha o R:R).
- **Stop:** **1 680** (acima de 1 671,9 e 1 670,7; 2,42×–2,86× ATR 1H).
- **T1:** **1 500** — saída de **50%** e mover stop para a entrada (breakeven). R:R líquido: **1,70–2,21**.
- **T2:** **1 440** — saída dos restantes 50%. R:R líquido: **2,60–3,28**.
- **Invalidação:** (a) antes do preenchimento: fecho 4h do ETH acima de 1 635 ou fecho 4h do BTC acima de 48 500 (rutura do VAH macro), ou queda direta do ETH abaixo de 1 500 sem tocar a zona; (b) após preenchimento: negociação a 1 680.
- **Janela (Lisboa = UTC):** de **19/12/2026 06:15** a **20/12/2026 18:00** (36h; sessão de fim de semana).
- **Probabilidade / Convicção estimada:** **40–45%** (abaixo do limiar de 55–60%; se houver rejeição clara no ETH e no BTC, reavaliar para eventual subida de convicção).

*(Alternativa tática / alto risco em observação, contra-tendência: LONG por toque em **1 440–1 460**, SL **1 400**, T1 **1 555** [50% + BE, R:R 1,52–2,78], T2 **1 620** [R:R 2,58–4,36], prob. **30–35%**, janela 19/12 06:15–20/12 18:00, invalidação <1 400.)*

## Verificações pré-commit
- R:R líquido recalculado a cada 1$ em 1 615–1 625 (SHORT) e 1 440–1 460 (LONG) com comissões de 0,07% e 0,10%: 0 falhas.
- Stops verificados face a ATR 1H (22,72), estrutura e clusters de liquidação da HL.
- Horas em Lisboa = UTC, sem deslocamentos. Ortografia revista (pt-PT).
- Zero dados pessoais, zero endereços de carteira, zero referências externas ou a pessoas.
