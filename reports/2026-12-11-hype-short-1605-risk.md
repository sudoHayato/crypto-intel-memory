# RV-22 — Validação de risco: HYPE SHORT (Scanner 16:05, 11/12/2026)

_Risk & Verification · 11/12/2026 ~16:25 UTC · só leitura · sem sizing_

Origem: `reports/2026-12-11-1605-btc-invalid-hype-setup.md` (secção 2). Regras lidas: `rules/team-rules.md` (atualização 2026-12-09).

## 0. Veredicto

| Limiar de probabilidade | Veredicto |
|---|---|
| **≥40% (vinculativo, confirmado pelo utilizador)** | **AGUARDAR** (P ≈ 32%, faixa 28–36%) |
| ≥30% (temporário, NÃO confirmado pelo utilizador a este agente) | **CORRIGIR** → a versão corrigida (secção 8) passaria como **APROVAR COM RESERVAS** |

Convicção: **50%**. EV do plano parcial na versão corrigida ≈ −0,15R a P=32%; break-even ≈ 40,5% (confirma que o limiar de 40% é o break-even e que 30% deixa passar EV negativo).

A tese (continuação de baixa por reteste falhado, macro risk-off, 4h com máximos decrescentes) **não está errada** → não é REJEITAR. Os **parâmetros** do Scanner falham em 3 pontos: (1) stop < 1× ATR 1h; (2) stop apenas 0,285 acima do máximo estrutural 59,465 e a 0,4% de overshoot o R:R do toque desce a 1,32–1,57/2,49–2,86; (3) a confirmação não tem geometria viável.

## 1. Fontes (qual veio de onde)

- **0xArchive (prioritária, só leitura):** livro L2 HL e Lighter (snapshot de 20 níveis por lado), níveis de liquidação (get_liquidation_levels, shorts e longs, ±6%), funding atual HL e Lighter, resumo Lighter, histórico OI 4h, velas 1h HL/Lighter (amostra; a saída da ferramenta foi cortada a 8 KB, por isso a série completa foi refeita na API pública).
- **API pública Hyperliquid:** velas 1h (169) e 4h, l2Book agregado (nSigFigs 3/4/5), fundingHistory, metaAndAssetCtxs, predictedFundings.
- **API pública Lighter:** orderBookOrders (250 ordens por lado), orderBooks.
- **Independentes:** Binance, Bybit, OKX, Coinbase, Kraken (preço, funding Bybit); notícias/dados públicos (DefiLlama/Tokenomist unlocks, Assistance Fund, crypto.news, Decrypt, FXStreet).

## 2. Preço e contexto

- HYPE ~58,43 (HL mid 58,43, mark 58,432, oracle 58,458; Lighter mid 58,378/mark 58,457; Binance perp 58,446; Bybit 58,425; OKX 58,426; Coinbase 58,425; Kraken 58,43). Todos dentro de 0,1%: preço confirmado. (O "58,27" do Scanner era o fecho 15:00 = 58,276.)
- Estrutura 1h: dump 13:00→14:00 (59,141→57,455, vol 32,5M$ na vela de 14h), bounce a 58,629 (15h). Hoje (11/12) o preço esteve num range 58,44–59,47 durante ~6h (08h–13h). **Máximo estrutural: 59,465 (10h)**; seguem 59,219 (09h), 59,185 (13h). Máximos anteriores: 60,282 (00h), 61,12 (10/12 20h).
- 4h: 64,97 (9/12) → 64,60 → 63,68 → 61,12 → 59,47: máximos decrescentes; mín 57,455. Tendência de baixa intacta, mas -10% em 2 dias e bounce de apenas +1,7%.
- Entrada de 59,10–59,20 está a +1,1% a +1,3% do preço, **a meio do range de hoje**, não num nível estrutural. Não é um reteste do máximo do range (59,465).
- **BTC (contexto, nome do ficheiro `btc-invalid`):** HL mark ~46 748, fecho 1h 16:00 46 695; mín 24h 45 652, máx 47 731. Vigia anterior (short 46 150–46 300) invalidada por wick 46 974 (confirma o Scanner). Macro: Fed subiu 25 bps a 9/12 (4,00–4,25%, projeções com mais 2 subidas em 2027), CPI nov. 3,7% a/a em 10/12, DXY 105,4 (máx desde mar/25), S&P −2,9% e Nasdaq −3,3% a 10/12. Sem evento macro agendado para hoje; próximo FOMC 26–27/01/2027 (PPI ~15/12). Contexto risk-off favorece o short, mas BTC já fez −4% e está em suporte (45 652).

## 3. Livro de ordens real (profundidade, sem leitura truncada)

**Armadilha confirmada:** o snapshot L2 do 0xArchive devolve só 20 níveis por lado (HL: 58,298–58,355, ≈ ±0,06%). O "~180k$/lado a ±0,5%" do Scanner é uma leitura truncada. Profundidade real:

| Venue | ±0,5% (ask / bid) | ±1% (ask / bid) | ±2% (ask / bid) | Spread | Fonte |
|---|---|---|---|---|---|
| **Hyperliquid** | ~5,3M$ / ~1,6M$* | ~7,6M$ / ~6,2M$ | ~10,9M$ / ~11,1M$ | 0,17 bps (0,001) | API pública l2Book nSigFigs=3 (balde de 0,1; *bid ±0,5% subestimado pelo arredondamento do balde) + 0xArchive (spread) |
| **Lighter** | 2,96M$ / 2,04M$ | 4,60M$ / 4,19M$ | ask só vai a +1,4% (250 ordens): ≥6,1M$ / 6,28M$ | 0,98 bps | API pública orderBookOrders, mid 58,378 |

Slippage de um stop-market de compra (preço de fill médio vs mid, ordem a consumir o ask): na Lighter 10k$ → +0,014%, 25k$ → +0,021%, 50k$ → +0,029%, 100k$ → +0,038%. Na HL (±1% = 7,6M$) é do mesmo nível. **Liquidez não é um problema; os 0,2%/0,4% de overshoot cobrem gaps de vela, não falta de livro.**

Lighter tem taxas 0% (taker/maker) na API pública; o modelo da casa (0,236%) mantém-se vinculativo. Sensibilidade (informativa): com c = 0,03% o setup original daria 2,08/3,71 a 59,15 — a falha **não** é o R:R, é a estrutura/ATR do stop.

Volume 24h: HL ~300,8M$ (OI 18,53M HYPE ≈ 1,08B$); Lighter ~34,3M$ (OI público 17,2M$; o campo OI do 0xArchive Lighter, 8,62M, tem unidade incoerente — ignorado).

## 4. ATR 1h e stop

Velas 1h fechadas até 15:00 UTC (a vela 16:00 está em curso, excluída), 168 velas:

| ATR | Valor |
|---|---|
| ATR14 SMA | **0,613** |
| ATR14 Wilder | **0,720** |
| ATR24 SMA | 0,691 |
| ATR48 SMA | 0,807 |
| TR mediano 24h | 0,60 |

O Scanner diz "ATR 0,67" (fica entre as duas variantes). Distância do stop 59,75:

| Entrada | Distância stop | × ATR SMA14 (0,613) | × ATR Wilder14 (0,720) |
|---|---|---|---|
| 59,10 | 0,650 (1,10%) | 1,06 | 0,90 |
| 59,15 | 0,600 (1,01%) | **0,98** | **0,83** |
| 59,20 | 0,550 (0,93%) | **0,90** | **0,76** |

→ **Falha a regra B (≥1× ATR 1h)** em 59,15/59,20 por ambas as variantes e em 59,10 pela Wilder. O stop 59,75 está só 0,285 (0,48%) acima do máximo 59,465, isto é, ~0,4× ATR: a sweep do range alto (como os wicks de 60,28 às 00h e 59,22/59,47 em 09–10h) apanha-o facilmente.

## 5. Clusters de liquidação (0xArchive, snapshot 16:05–16:10 UTC)

**Acima (liquidações de shorts, stop dos longs/magnetos de squeeze):**
- 59,84 / 59,96: 0,6k$ / 0,1k$ (irrelevante)
- 60,31: 1,26M$ (12 posições)
- 60,66 / 60,77 / 60,89: 2,5M$ / 5,7M$ / 1,1M$ (~9,3M$)
- **61,01: 88,4M$ (95 posições)**, 61,12: 23,6M$, 61,24: 22,1M$, 61,36: 17,9M$, 61,47: 9,1M$ (>160M$ entre 61,0 e 61,5)

→ O stop 59,75 **não** está dentro de nenhum cluster, mas **há um magneto de 88M$ a +4,7%** (61,0). Um stop "além de todos os clusters" (>61,5) exigiria um risco de ~3%, o que torna o R:R inviável; o compromisso é ficar abaixo do cluster de 60,31 (1,26M$), que é pequeno, e acima do máximo estrutural + 1× ATR.

**Abaixo (liquidações de longs, imãs para o preço e para o T2):**
- 57,28: 1,44M$; 57,51: 1,39M$ (perto do T1 57,60: sem cluster relevante no T1)
- 56,00: 9,1M$; **56,46: 81,3M$ (44 posições)** ← T2 56,40 está **dentro** do balde (56,40–56,52)
- 55,06–55,41: ~19,5M$

→ T2 56,40 é executável mas não fiável: o preço tende a ser sugado para 56,46 e a reagir ali. Recomenda-se T2 56,55 (antes do cluster).

Total dentro de ±6%: 539,7M$ longs vs 539,5M$ shorts (equilibrado).

## 6. Funding, OI, flows

- **Funding HL:** +1,02e-5/h (+0,0010%/h ≈ +8,9% anualizado; média 24h +8,4e-6/h; mín −2,2e-5, máx +1,25e-5 [cap]) — **o short recebe** um pouco. Previsto HL +1,13e-5/h. Prémio −0,106% (0xArchive) / −0,043% (API HL): mark abaixo do oracle, sem crowding de longs.
- **Funding Lighter:** +1,2e-5/h (≈ +10,5% anualizado). **Bybit: −0,0085%/8h** (shorts pagam lá) → shorts a acumular noutras venues, algum combustível de squeeze.
- **OI HL:** 18,59M HYPE (9/12 12:00) → 18,14M (11/12 00:00, mínimo) → 18,53M agora (+2,2% em 16h enquanto o preço caiu 60,2→58,4): **short build moderado**, não limpeza. Contra: OI USD −42% desde o pico de outubro (crypto.news/CoinGlass).
- **Liquidações 24h:** ~3,1–3,8M$, 92% longs (sem capitulação grande: dump de 14h foi sobretudo volume spot/perp, não cascata).

## 7. Catalisadores

- **Unlocks:** nenhum até 6/01/2027 (9,92M HYPE, Core Contributors). Sem risco de oferta nova na janela.
- **Assistance Fund (buyback):** ~0,8M$ (parcial) a 1,8M$/dia nos últimos dias (média 6d 2,4M$/dia, 30d 88M$) — suporte constante mas pequeno face a 300M$/dia de volume; mais ativo quando o preço cai.
- **Macro:** sem evento agendado hoje; risco de cauda = notícias (dólar/quantum/ETF flows). Não bloqueia por evento.

## 8. R:R líquido (modelo da casa)

Modelo: c = 0,236% da entrada (ida e volta); risco = |stop − entrada| + c + overshoot × preço do stop; recompensa = |alvo − entrada| − c. T1 = 57,60 (50%), T2 56,40 (original) / 56,55 (corrigido). Valores T1/T2.

### 8.1 Setup do Scanner — modo toque (stop 59,75, T1 57,60, T2 56,40)

| Entrada | Bruto | ov 0,2% | ov 0,4% | stress 0,8% | stress 1,0% |
|---|---|---|---|---|---|
| 59,10 | 2,31/4,15 | **1,497**/2,82 → 1,50 (no limite; falha por 0,003) | 1,32/2,49 | 1,07/2,02 | 0,98/1,85 |
| 59,15 | 2,58/4,58 | 1,64/3,04 | 1,44/2,67 | 1,16/2,14 | 1,05/1,95 |
| 59,20 | 2,91/5,09 | 1,80/3,29 | 1,57/2,86 | 1,25/2,28 | 1,13/2,07 |

- A **R:R do Scanner ("~1,6/~3,2 a 59,0") está confirmada** com overshoot 0,2%, mas depende de preencher na metade alta da zona (≥59,15). A 0,4% só 59,20 passa T1.
- **Falha por parâmetros (ATR + estrutura), não por R:R.**

### 8.2 Modo confirmação (obrigatório pelo formato permanente)

| Variante | Entrada/Stop/T1/T2 | ov 0,2% | ov 0,4% | Resultado |
|---|---|---|---|---|
| Scanner literal: fecho 1h <58,2 | 58,20 / 59,75 / 57,60 / 56,40 | 0,26/0,92 | 0,24/0,86 | **Falha** (stop a 2,7%) |
| Reteste rejeitado: fecho 1h <58,90 após wick ≥59,10 | 58,90 / 59,75 / 57,60 / 56,55 | 1,05/1,99 | 0,95/1,80 | **Falha** |
| Idem com stop apertado 59,55 | 58,90 / 59,55 / 57,60 / 56,55 | 1,28/2,43 | 1,13/2,15 | **Falha** (e stop 0,09 acima do máx.; 0,9× ATR Wilder) |
| Idem com stop válido (60,20) | 58,90 / 60,20 / 57,60 / 56,55 | 0,74/1,42 | 0,69/1,32 | **Falha** |
| Quebra de 57,455 (fecho 1h <57,40) | 57,40 / 58,75 / 56,55 / 55,50 | 0,45/1,10 | 0,42/1,03 | **Falha** (T1 em cima do cluster 56,46) |

→ **Confirmação retirada**: nenhuma variante passa 1,5/2,5; é o mesmo padrão do ENA (T1 próximo do suporte, stop longe). Só o modo toque tem geometria.

### 8.3 Versão corrigida — modo toque (stop além da estrutura, ≥1× ATR, abaixo do cluster 60,31)

Limite 59,45 (aceitar fills ≥ 59,40), stop 60,20, T1 57,60, T2 56,55:

| Entrada | Dist. stop (×SMA / ×Wilder) | ov 0,2% | ov 0,4% | stress 0,8% | stress 1,0% |
|---|---|---|---|---|---|
| 59,40 | 0,80 (1,31× / 1,11×) | **1,57/2,56** | 1,41/2,29 | 1,17/1,91 | 1,08/1,76 |
| 59,45 | 0,75 (1,22× / 1,04×) | **1,69/2,73** | 1,51/2,44 | 1,25/2,01 | 1,15/1,85 |
| 59,35 (não aceitar) | 0,85 | 1,45/2,40 | 1,31/2,16 | 1,09/1,81 | 1,01/1,67 |

(Com T2 56,40 em vez de 56,55: 59,40 1,57/2,70; 59,45 1,69/2,88 — mas o T2 fica dentro do cluster de 81M$.)

Porquê 59,45–60,20: entrada à altura do máximo estrutural (59,465: double-top/sweep rejeitado), stop 0,735 acima do máximo (≈1× ATR Wilder), abaixo do cluster 60,31 e longe do 61,0. **Limitação:** a 0,4% de overshoot o T2 falha por pouco (2,29–2,44); passa com ov 0,2% (regra da casa).

## 9. Probabilidade e EV

- P(T1 antes do stop | fill) ≈ **32%** (28–36%): tendência de baixa, máximos decrescentes e macro risk-off (+); mas dump de −10% já esticado, preço em suporte 57,455, Assistance Fund a comprar, funding positivo, short build moderado e magneto de squeeze a 61,0 (−).
- Probabilidade de fill do limite 59,40 em 12h ≈ 50% (vol 0,73%/h nas últimas 24h; toque a +1,66%).
- EV do plano parcial (50% T1 → stop na entrada; 50% T2; P(T2|T1)=55%): P=30% −0,25R; 33% −0,18R; 36% −0,11R; **40% ≈ 0R**; 45% +0,12R. Break-even ≈ 40,5%. No setup original (59,15) o EV a 33% é −0,12R.

## 10. Plano de saídas parciais

- **T1 57,60:** fechar 50% e mover o stop do restante para a entrada (BE, mais custos ~0,24%).
- **T2 56,55:** fechar o resto. O cluster de 81M$ a 56,46 pode inverter o preço; não esperar que o trade atravesse esse nível.
- Se perder o T1 e o preço fechar 1h acima de 59,60 depois do fill: reavaliar (sinal de que o range alto está a ser reclamado).

## 11. Gatilho de reenvio (CORRIGIR) — completo

**HYPE SHORT, HL (e Lighter, que tem livro de profundidade comparável), só toque:**
- **Entrada:** limite de venda em **59,45** (não aceitar fills <59,40).
- **Stop:** **60,20** (stop-market de compra; 0,735 acima do máximo 59,465 e abaixo do cluster 60,31).
- **T1:** **57,60** (50% + stop para a entrada). **T2:** **56,55**.
- **Net R:R:** 1,69/2,73 a 59,45 (ov 0,2%); 1,51/2,44 (ov 0,4%); 1,57/2,56 a 59,40.
- **Invalidação / cancelar:** fecho 1h >60,20 antes do fill; fecho 1h <57,70 sem fill (T1 quase atingido, entrada obsoleta); fecho 1h BTC >47 500; funding HL < −3e-5/h; funding/OI mostrar crowding de shorts (OI +5% em 4h com preço a descer).
- **Janela:** 11/12 16:30 UTC → 12/12 04:30 UTC (12h) ou até nova validação.
- **Exclusividade:** uma só exposição short em HYPE; sem sizing.

Nota: a versão corrigida passa os limiares de R:R (1,5/2,5 a ov 0,2%) mas **a probabilidade (~32%) fica abaixo de 40%** → AGUARDAR sob a regra vinculativa; só seria elegível a APROVAR COM RESERVAS sob o limiar de 30% (não confirmado) e com EV negativo ≈ −0,15R.

## 12. Riscos principais (razões para NÃO executar)

1. Stop original <1× ATR e a 0,285 do máximo estrutural: apanhado por sweep normal.
2. Entrada a meio de range, sem rejeição confirmada; preço pode não chegar lá (fill ~50%/12h) ou chegar e continuar (magneto 88M$ a 61,0).
3. Dump já esticado (−10%/2 dias, vela de 14h com 32,5M$ de volume) com suporte em 57,455; T1 57,60 fica a 0,14 do mínimo.
4. Assistance Fund compra HYPE em quedas; short build noutras venues (Bybit funding negativo) = combustível de squeeze.
5. EV negativo abaixo de P≈40%.

_Sem sizing nem % de capital. Só leitura._
