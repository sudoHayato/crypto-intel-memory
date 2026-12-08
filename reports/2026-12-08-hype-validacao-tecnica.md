# Validação técnica — HYPE short (HL Smart Money, 8 dez 2026)

_Technical Chart Analyst, 8 dez 2026, 09:41–09:50 Lisboa (UTC+0). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. Horizonte: horas a algumas semanas._

**Ideia de origem:** Hyperliquid Smart Money, 8 dez ~09:45. HYPE short, probabilidade média. Wallet elite 0xbbcb0c0a… abriu short a 57,46 em 08/12 00:56 ($589k). Preço na ideia 58,95 (−2,6% contra a wallet). Short de continuação: "HYPE −12,8% em 7d", entrada perto do mínimo de 14d. Riscos apontados na ideia: a wallet gira HYPE com muita frequência (6 aberturas / 5 fechos em 7d); 0x5f94 (holds longos) está long.

**Snapshot (~09:41–09:43 Lisboa):** OKX HYPE-USDT-SWAP last 59,363 · Hyperliquid mark 59,262 (summary 09:41), mid 59,336–59,373 · Lighter mark 59,329 · CoinGecko 59,31. BTC OKX 47 818.

## Veredicto

**Só setup condicional. Não há short agora a ~59,3–59,4.**

- A tendência 1W/1D é descendente e o posicionamento (CVD vendedor, liquidações de longs) está a favor do short — a tese de continuação é plausível.
- Mas o preço está no **meio do intervalo 57,2–63,4**: a fazer um ressalto de curto prazo desde o mínimo de 57,20 (7 dez 20:00), em cima da EMA20 1H (~59,05) e abaixo da EMA50 1H (~59,78) e da EMA20 4H (~60,31).
- Um short no preço atual obriga a um stop acima de 63,40 (≥ 1× ATR 4H) → risco ~4,5 (1,84× ATR 4H) e R:R de **0,48 / 0,76 / 1,05**. Insuficiente.
- O preço piorou para a wallet desde a ideia: ~3,3% contra a entrada de 57,46 (a ideia dizia 2,6% a 58,95).

**Plano preferido (condicional): short no ressalto à zona 61,00–61,90 com rejeição 1H/4H, stop 63,90** (acima de 63,40 e ≥ 1× ATR 4H até entrada ~61,43; acima disso stop 64,40).

Convicção: **short agora 20% · short na zona 59,8–60,3 com rejeição 30% · short na zona 61,00–61,90 com rejeição 45%.**

## Verificação das afirmações da ideia

| Afirmação | Verificação | Resultado |
|---|---|---|
| Wallet 0xbbcb… short HYPE, entrada 57,46 | 0xArchive `get_account_positions` (snapshot 09:37): short −10 000 HYPE, entrada 57,462, mark 59,373, PnL não realizado −19 110 $; cross 10x | **Confirmado**, posição ainda aberta |
| Preço 58,95, 2,6% contra a wallet | 58,95 / 57,46 − 1 = 2,6%; agora ~59,36 → **3,3% contra** | Confirmado na altura; **desatualizado**: a distância aumentou |
| HYPE −12,8% em 7d | OKX 1H: 69,37 (1 dez 09:00) → 59,28 = **−14,6%**; CoinGecko 7d = **−14,4%** | Direção confirmada; a queda é **maior** do que a indicada |
| Entrada perto do mínimo de 14d | Mínimo de 14d 54,567 (5 dez 13:00); entrada 57,46 = +5,3% acima dele | Parcialmente: está na metade inferior do intervalo de 14d (54,57–72,19), não junto ao mínimo |
| Liquidez: vol 24h $471M, OI ~$1,1B | HL: vol 24h $464M, OI 18,83M HYPE ≈ $1,12B | Confirmado |
| Wallet gira muito HYPE | Não verificado (histórico de fills da wallet não consultado) | Mantém-se como risco da ideia |

## Estrutura e indicadores (OKX HYPE-USDT-SWAP; HL e Lighter confirmam os níveis 4H)

- **1W:** tendência descendente desde outubro. Abaixo da EMA20 semanal (70,06), em cima da EMA50 semanal (60,78). RSI 43,8. Semana atual (aberta 6 dez 16:00): 57,20–63,40, a fechar ~59,28. Sem histórico para EMA200 semanal (95 semanas).
- **1D:** abaixo da EMA20 (63,88), EMA50 (69,63) e EMA200 (71,43). RSI 41,5. MACD abaixo de zero, histograma positivo mas a encolher (+0,09). Mínimos: 54,567 (vela de 4 dez 16:00), 57,20 (vela de 7 dez 16:00). Máximos recentes: 63,892 e 63,397. Vela diária OKX fecha às 16:00 Lisboa.
- **4H:** abaixo da EMA20 (60,31) e EMA50 (61,87). RSI 44,2. MACD negativo, histograma negativo a encolher (−0,075). Queda de 63,397 (7 dez 04:00) a 57,20 (7 dez 20:00); depois ressalto até 59,68 (8 dez 04:00–06:00) e consolidação 58,48–59,68. **ATR 4H 2,463 (confirmado)**.
- **1H:** em cima da EMA20 (59,05), abaixo da EMA50 (59,78). RSI ~50. MACD positivo desde 03:00 (hist +0,23): ressalto intradiário ainda ativo. ATR 1H 0,89.
- **15m:** acima das EMA20/50 (59,02 / 58,91), RSI 58, sem rutura: intervalo 58,48–59,68.
- **VWAP ancorada** no máximo de 7 dez 04:00: **59,80**.

**Leitura:** ressalto corretivo dentro de tendência descendente 1D/1W. Favorece shorts em resistência (61,0–61,9), não no meio do intervalo.

## Níveis

- **Resistência:** 59,68–59,80 (máximo do ressalto 8 dez / VWAP ancorada / EMA50 1H 59,78) · 60,30 (EMA20 4H, 50% da queda 63,397→57,20) · **61,00–61,90 (zona short preferida: 61,8% da queda 63,397→57,20 = 61,03; 38,2% da queda 72,192→54,567 = 61,30; EMA50 4H 61,87; cluster de shorts 61,87–62,10)** · 62,10–63,40 (cluster de shorts / máximos 6–7 dez) · 63,90 (stop).
- **Suporte:** 58,48 (mínimo 15m 08:15) · **57,20–57,36** (mínimos 7 dez 20:00 / 8 dez 01:00; **TP1 57,20**) · 56,60–56,17 (clusters de longs) · **55,90 (TP2)** · **54,57 (TP3, mínimo de 14d)** · 54,03.
- **Fibonacci da queda 63,397 → 57,20:** 23,6% 58,66 · 38,2% 59,57 · 50% 60,30 · 61,8% 61,03 · 78,6% 62,07. O preço (~59,36) está entre 23,6% e 38,2%.

## Posicionamento e liquidez (0xArchive + OKX)

- **OI HL:** 18,83M HYPE (≈ $1,12B). Estável: 18,66M (7 dez 20:00) → 18,94M (8 dez 04:00) → 18,84M (08:00). Sem desalavancagem relevante no ressalto. Lighter OI ~$9,7M (estável). OKX OI $82,8M.
- **Funding:** HL 4H: +0,0000124/h (00:00), +0,0000115/h (04:00), **−0,0000030/h (08:00, parcial)**, prémio −0,044%. Summary 09:41: +0,0000125/h. Lighter +0,000012/h. OKX −0,000052 (período de 8h). Neutro a ligeiramente negativo: não há lotação de longs nem de shorts; o funding não dá vantagem clara a nenhum lado, mas a descida do HL para negativo sugere alguma procura de shorts.
- **CVD HL (taker, 4H):** venda forte de 7 dez 08:00 (−13,4M$) e 12:00 (−22,0M$), continuando em 16:00 (−12,8M$) e 20:00 (−6,4M$). 8 dez 00:00 −3,6M$, 04:00 −0,6M$, **08:00 (parcial) +0,9M$**. Acumulado desde 6 dez 00:00: **−46,1M$**. O fluxo agressor continua vendedor, com a pressão a abrandar no ressalto.
- **Volume de liquidações HL (4H):** 7 dez 12:00 longs 1,29M$; 16:00 longs 0,13M$; 20:00 longs 0,23M$; 8 dez 00:00 ≈ 0. 24h: $1,65M, quase tudo longs (1,650M$ longs vs 0,00002M$ shorts). Sem cascata.
- **Níveis de liquidação HL (09:38, mid 59,373):** acima, shorts 59,97 16,8M$ · 60,20 6,2M$ · 61,39 6,5M$ · **61,87 80,6M$** · **62,10 56,7M$** · 62,58 11,1M$ · 62,82 8,1M$. Abaixo, longs 54,03 10,2M$ · 55,93 16,1M$ · 56,17 14,3M$ · 56,64 7,4M$. **Cluster grande de shorts em 61,87–62,10 (~137M$)**: combustível de squeeze se o preço subir até lá; é também a zona short preferida, por isso a entrada exige rejeição confirmada. O stop 63,90 fica acima deste cluster.
- **Livro:** HL (09:42, 20 níveis) spread 0,001 (0,17 bp); ask 59,337 com 855 HYPE. OKX ±0,5%: bids 4,1M$ / asks 9,2M$; ±1%: bids 11,8M$ / asks 13,3M$. Oferta maior do que procura perto do preço. Liquidez suficiente para banca pequena.

## Planos

**Short agora (~59,36): não.**
- Stop obrigatório acima de 63,40 (máximo 6–7 dez, nível que invalida a tese de continuação) e ≥ 1× ATR 4H → **63,90**.
- Risco 4,54 (1,84× ATR 4H). R:R para 57,20 / 55,90 / 54,60 = **0,48 / 0,76 / 1,05**.
- A entrada da wallet (57,46) está abaixo do preço e já não é alcançável sem uma descida até ao suporte 57,2.

**Zona intermédia 59,80–60,30 (máximo do ressalto / VWAP / EMA20 4H): não preferida.**
- Com stop 63,90: R:R a 59,80 = 0,63 / 0,95 / 1,27; a 60,30 = 0,86 / 1,22 / 1,58. Primeira resistência, mas o R:R não compensa.

**Plano preferido — short no ressalto à zona 61,00–61,90 (condicional)**
- Entrada: limite na zona, só com rejeição 1H/4H (pavio rejeitado + fecho 1H de volta abaixo da zona, ou máximo inferior no 15m/1H). Preferir a metade superior (≥ 61,30) para melhor R:R.
- Stop: **63,90** (acima de 63,40 e do cluster de shorts 61,87–62,10). Cumpre ≥ 1× ATR 4H (2,463) para entradas até ~61,43; para entradas acima de 61,43 usar **stop 64,40**.
- TPs: TP1 **57,20** (mínimos 7–8 dez) · TP2 **55,90** (cluster de longs 55,93) · TP3 **54,60** (mínimo de 14d 54,567).
- R:R (TP1 / TP2 / TP3): entrada 61,00 → 1,31 / 1,76 / 2,21 · entrada 61,30 → 1,58 / 2,08 / 2,58 · entrada 61,43 → 1,71 / 2,24 / 2,77 · entrada 61,87 com stop 64,40 → 1,85 / 2,36 / 2,87.
- Invalidação: fecho 4H acima de 63,40 / 63,90 (novo máximo acima de 6–7 dez); aviso antecipado com fecho 1D acima de 63,40.

**Alternativa de quebra:** só com fecho 4H abaixo de 57,20 e reteste falhado de 57,20–57,40. Stop acima de 59,80 e ≥ 1× ATR 4H (~59,90). Entrada ~56,90 → R:R para 54,60 / 53,00 = 0,77 / 1,30. Fraco: não é cenário base.

## Risco de eventos (Fed quarta 9 dez 19:00; CPI quinta 10 dez 13:30 Lisboa)

- Não deixar ordens limit na zona 61,0–61,9 antes dos eventos sem confirmação: um pavio de evento pode varrer o cluster de shorts 61,87–62,10 (~137M$) e até 63,4, e voltar.
- Se a zona for atingida antes/durante um evento, esperar o fecho 1H/4H depois do evento para confirmar a rejeição.
- Se houver posição aberta antes da Fed, o stop 63,90 é a perda máxima planeada (sizing do utilizador).
- Um movimento pós-evento com fecho 4H acima de 63,90 invalida a tese short; um abaixo de 57,20 abre a alternativa de quebra.

## Correlação com BTC

- Correlação dos retornos HYPE–BTC (OKX): 1H 72h 0,70 / 168h 0,66 · 4H 60 períodos 0,69 · 1D 30 dias 0,72. Beta ≈ 0,7–0,8.
- BTC OKX ~47,8k (7d −21,5%); o nosso plano BTC é short só em 48 951–50 819 após rejeição, stop 52 200.
- Movimento do BTC de 47,8k até à zona 48 951–50 819 = +2,3% a +6,3% → HYPE (beta ~0,75) ≈ +1,7% a +4,7% → **~60,4 a ~62,1**. Ou seja, o ressalto do BTC à sua zona short tende a levar o HYPE à zona 61,0–61,9: **os dois planos estão alinhados** (shorts em ressalto, condicionais).
- Se o BTC cair sem ir à zona, o HYPE provavelmente testa 57,2; aí só a alternativa de quebra (fraca). Se o BTC fechar acima de 52 200 (invalida o short BTC), o HYPE provavelmente rompe 63,4 → invalidação também do short HYPE.

## Fontes

- 0xArchive: Hyperliquid (summary, histórico de OI e funding 4H, CVD 4H, volume de liquidações 4H, níveis de liquidação, orderbook, posições da wallet 0xbbcb0c0a…) e Lighter (summary, velas 4H, histórico de OI), 09:37–09:43 Lisboa.
- OKX HYPE-USDT-SWAP e BTC-USDT-SWAP públicos: velas 1W/1D/4H/1H/15m (EMA, RSI, MACD, ATR, VWAP, Fibonacci, correlação), ticker, funding, OI, orderbook.
- CoinGecko: preço HYPE e variação 7d/14d/30d, OHLC 4H para cruzamento.
