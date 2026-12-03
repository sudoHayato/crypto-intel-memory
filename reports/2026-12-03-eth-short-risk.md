# Risk & Verification — ETH SHORT (perps, Lighter primeiro, Hyperliquid também) — 2026-12-03 (23:28–23:35 Lisboa)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Smart money como fonte de ideias, não cópia.

## Veredicto: AGUARDAR (não entrar a mercado a ~$1 618–1 621)

**Motivo em 3 linhas:** o short é uma entrada tardia e a mercado está no pior sítio: o preço recuperou 83% da queda de hoje e está a meio do range de 7 dias ($1 480–$1 762), com RSI 1D 26 (sobrevendido) e volume de capitulação (HL 4,8× a média de 7 dias). Houve sinais de squeeze às 20:00–21:15 (liquidações de shorts na HL, OI da Lighter +17,7% com o preço a subir) e o ETH está a bater o BTC (ETH/BTC +9,6% em 24h). Liquidez e custo de funding são ótimos, e a tendência de fundo é descendente, por isso o setup não é rejeitado: tem de ser reteste falhado de $1 650–$1 665, com stop acima de $1 700.

## 1. Alegações vs verificado

| Alegação | Estado | Dado |
|---|---|---|
| Wallet HL `0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30` com short ETH entrada $1 687,4 há ~2,1 dias | **CONFIRMADO** (0xArchive) | Posição: −200 ETH, entrada $1 687,4, mark $1 620,5, UPnL +$13,4k, cross 20x. Sem posição ETH a 2026-12-01 12:00; já aberta no snapshot de 2026-12-01 23:48 → aberta na tarde/noite de 1 dez (≈ 2 dias). |
| PF 2,6 / WR 53% / DD 8,2% | **NÃO verificado por mim** | Vem do rastreio interno de smart money; não há endpoint 0xArchive por wallet para isto. Fica alegado. |
| Preço ~$1 628 | Confirmado (≈) | $1 618–1 621 às 23:28–23:33 (HL 1 619,1/1 621,05; Lighter 1 618,13; Binance spot 1 618,7; OKX swap 1 618,0). |
| Mínimo de hoje $1 480 e recuperou | **CONFIRMADO** | Mínimo $1 480,2 (HL 12:00), $1 480,0 Binance, $1 478 OKX, $1 479,95 Lighter. Ressalto +9,3% desde o mínimo. |
| Volume 24h HL $3,03B / OI $1,26B | **CONFIRMADO** | Vol 24h $3,02B; OI 772,5k ETH ≈ $1,25B (0xArchive e API pública HL). |
| OI Lighter +17,5% (20:00–21:08) com preço a subir | **CONFIRMADO (≈)** | OI $49,45M (20:00) → $58,18M (21:05) = +17,7%; $57,08M às 21:10 (+15,4%). Preço 1 571 → 1 609/1 643. Salto de $1 571→$1 603 em 5 min às 20:10. Desde 21:15 o OI está plano (~$57,8M), hoje $57,2M. Na HL o OI subiu só +2,2% no mesmo intervalo. |
| Outra wallet short há 42 dias; outra já +27,5% | **PARCIAL** | `0xa4be…2520`: ETH short só −45 ETH ($73k), entrada $1 722; `0xfce053a5…f4c0`: ETH short −4 000 ETH ($6,5M), entrada $2 244,8, UPnL +$2,5M (+27,9%). São posições antigas, não confirmação fresca. |

**Nota sobre a wallet `0xbbcb…6f30` (0xArchive):** conta de equity ~$555k (portfolio margin), nocional total $2,47M. O short ETH é só $324k (13%); a conta está net long ~$1,82M (HYPE long 20 000 a $64,73; ZEC long 899 a $818,6, +73% ROE). Há 5 dias (28–29 nov) a mesma wallet construiu um short ETH de ~300→600 ETH a ~$1 644–1 677, reduziu parte a $1 668,3 (29-nov, fills com perdas pequenas) e estava ainda −500 ETH a 30-nov 00:00 e flat a 1-dez 12:00. Leitura: short tático/possível hedge de um book long, não uma tese direcional de convicção. Não é motivo para copiar.

## 2. Preço, volatilidade e momentum (HL API pública + 0xArchive; Binance data-api e OKX como fonte independente)

- Range 24h (dia UTC): $1 480,2 – $1 670,7 (11,8%). Range 7d: $1 480,2 – $1 762,4. 30d: $1 480,2 – $2 450. Preço = 48,8% do range de 7d.
- ATR14: 1D $94,8 (5,8%; com candle vivo $101,6, 6,3%), 4h $47,5 (3,0%), 1h $31 (1,9%).
- RSI14: 1D **26,1** (27,8 no último fecho), 4h 46,7 (39,6 no último fecho), 1h 52,3.
- Dia de capitulação: volume HL 1,91M ETH vs média de 0,40M nos 7 dias anteriores (4,8×); candle 1D com pavio inferior grande (fecho a 72% do range). Preço abaixo da SMA20 1D ($1 707) e da SMA50 ($2 053).
- Contexto: BTC −10,4% em 24h (Binance: 59 000 → 52 865; mínimo 50 855). ETH/BTC 0,02794 → 0,03063 (+9,6%): o ETH segurou-se muito melhor que o BTC.
- Fluxo HL (CVD 1h): sell-side desde as 22:00 (−$19,6M às 22:00; −$6,1M parcial às 23:00; −$31M acumulado desde as 11:00). Os picos de compra foram às 13:00–15:00 e 20:00. Estrutura 1h: máximos decrescentes $1 664,5 (21:00) → $1 651,5 (22:00) → $1 633,4 (23:00).

## 3. Funding e basis (0xArchive; OKX como fonte independente)

| | HL | Lighter | OKX swap |
|---|---|---|---|
| Atual (/h) | +0,0000125 (+10,95%/ano) | +0,000012 (+10,5%/ano) | settled −0,0042%/8h; estimado +0,0078%/8h |
| 24h | média +10,1%/ano | n/d horário (diário 03-dez: +5,0%/ano) | ≈ −0,4%/ano |
| 7d | média +8,3%/ano (mín. −5,3e-6/h; 9 h negativas em 168; 68 h abaixo do base) | médias diárias +0,0000057 a +0,0000115/h (≈ +5 a +10%/ano) | ≈ +3,3%/ano |
| Shorts recebem ou pagam? | **recebem** (≈ 0,03%/dia) | **recebem** (≈ 0,029%/dia) | ~neutro |

- Em ambas as venues o funding é negligenciável. A HL está colada ao piso/base (0,01%/8h): **não mede lotação**. O premium perp/oráculo é negativo (média 24h −0,023%; 7d −0,035%), sinal ligeiro de pressão vendedora persistente.
- Basis: HL mark 1 619,1 vs oráculo 1 619,5 (−0,025%); Lighter mark 1 618,13 vs índice 1 618,92 (−0,049%); OKX swap 1 617,98 vs Binance spot 1 618,68 (−0,043%). Gap HL–Lighter ≈ $1 (0,06%). Sem prémio/carry a favor ou contra.
- Comissões: HL taker 0,045% (docs, tier base); Lighter taker/maker 0% (0xArchive instrument).

## 4. OI, liquidações e posicionamento

- HL OI (ETH): 647k (03-dez 00:00) → 795,6k (16:00) → 772,5k agora: +19,4% no dia, −2,9% desde o pico das 16:00. A subida concentrou-se na queda (04:00–08:00: 703k → 795k) = shorts novos a entrar na descida, agora parcialmente cobertos.
- Liquidações 24h HL: $67,7M, das quais longs $57,1M e shorts $10,5M. Longs liquidados sobretudo 05:00 ($11,6M), 09:00 ($16,5M), 12:00 ($22,7M). **Shorts liquidados na subida 20:00–21:00: $2,1M + $5,1M.** Lighter: pico de liquidações às 05:00 ($0,94M) e 09:00 ($0,62M); depois pequeno (20:00 $23k; 21:00 $12k).
- Posições HL (0xArchive): 11 038 longs vs 6 537 shorts (rácio contas 1,69), valor igual ($625M cada lado). Entrada média longs $1 855 vs shorts $1 913 (shorts +15% em lucro, longs −13%). Top 100 contas: 44 long / 56 short, valor 0,95 long:short (ligeiramente short). Top-10 short = 44,6% do valor short.
- Lighter: 1 872 longs vs 1 194 shorts (rácio 1,57); valor $57,1M vs $56,3M; top-10 short = 71,6% do valor short (muito concentrado). Qualidade dos dados: degraded (meta).
- OKX: rácio contas long/short 3,45 (retalho muito long) e OI $1,14B → o short não é uma posição lotada de retalho.
- Mapa de liquidação projetado HL (0xArchive): acima do preço, shorts a liquidar ≈ $26,7M até $1 746 (maior cluster $17,5M em $1 746; $4,8M em $1 681). Abaixo, longs ≈ $123M até $1 455 (cluster de $80,3M em ~$1 455; $29M em ~$1 390). O combustível mecânico favorece uma extensão para baixo (~4,6×), mas isso é projeção, não garantia.

## 5. Liquidez, spread e slippage (0xArchive, confirmado com HL API pública, Binance e OKX)

| Venue | Spread | Slippage a vender (entrar short) 10k / 50k / 100k | Profundidade |
|---|---|---|---|
| Lighter | 0,80 bp | 0,45 / 0,67 / 0,83 bp (cobrir/comprar: 0,64 / 1,55 / 1,84 bp); 1M: 2,8 bp | bid $3,6M a ±0,1%; $5,4M no livro de 100 níveis (±0,18%); ask $12,7M a ±0,1% |
| HL | 0,62 bp | ≈0,31 bp (limite inferior: o livro só devolve 20 níveis) | bid $6,5–7,1M / ask $7,2M a ±0,1% |
| OKX swap (ref.) | 0,06 bp | 0,03 / 0,03 / 0,03 bp (buy 0,41 / 0,93 / 1,27 bp) | ±0,3%: $21M cada lado |
| Binance spot (ref.) | 0,06 bp | 0,03 / 0,03 / 0,15 bp | ±0,3%: $2,7M bid / $4,9M ask |

Liquidez **não** é problema em nenhuma venue para 10k–100k. Volume 24h: HL $3,02B, Lighter $0,91B, Binance spot $1,72B.

## 6. Risco de squeeze

Presentes: RSI 1D sobrevendido após capitulação; ressalto de 83% da perna de hoje; liquidações de shorts e OI Lighter a subir com o preço depois do flush; ETH a bater o BTC; mega-short da `0xfce0…f4c0` ($6,5M, +$2,5M de lucro) que pode cobrir; Lighter com top-10 = 71,6% do valor short.
Atenuantes: combustível de liquidação de shorts acima do preço é pequeno (≈$5,5M até $1 681); funding ≈ base (shorts não pagam); retalho muito long (OKX 3,45); CVD vendedor nas últimas 2h; máximos decrescentes.
**Risco de squeeze: MÉDIO-ALTO para entrada agora; MÉDIO para entrada no reteste.**

## 7. Entrada tardia e R:R (a partir de ~$1 618)

- Preço vs entrada da wallet: −4,1% (0,73× ATR 1D). 33% da distância entrada→mínimo ($1 687,4 → $1 480,2 = −12,3%) já foi capturada. Preço a +9,3% do mínimo; a $138 (8,5%) do mínimo.
- R:R a mercado (entrada $1 618):

| Stop | Risco | TP $1 563 (zona 4h) | TP $1 520 | TP $1 485 (mínimo) | TP $1 455 (cluster liq.) |
|---|---|---|---|---|---|
| $1 665 (acima do máx. 21:00) | $47 = 2,9% = 0,50 ATR 1D / 0,99 ATR 4h | 1,17 | 2,09 | 2,83 | 3,47 |
| $1 698 (máx. de 2-dez) | $80 = 4,9% | 0,69 | 1,23 | 1,66 | 2,04 |
| $1 726 (máx. de 1-dez) | $108 = 6,7% | 0,51 | 0,91 | 1,23 | 1,51 |

  O stop a $1 665 é <1 ATR 4h (o candle das 21:00 foi de $1 603 a $1 664 numa hora) → ruído. Stops que o ruído não apanha dão R:R <1,7 até ao mínimo. **Não cumpre "alta probabilidade".**
- R:R no reteste (entrada limit): $1 655 / stop $1 698: TP1 $1 563 = 2,14; TP $1 485 = 3,95. $1 650 / stop $1 700: 1,74 e 3,30. $1 660 / stop $1 700: 2,42 e 4,38.

## 8. Invalidação e condição de entrada melhor

- **Invalidação do short (tese):** fecho 4h acima de **$1 698** (máximo de 2-dez; acima do máximo 21:00 de $1 664,5 e do máximo diário $1 670,7). Fecho 1D acima de $1 725,6 anula de vez. Se a `0xfce0…f4c0` reduzir/fechar o short de 4 000 ETH, tratar como aviso de squeeze.
- **Entrada preferida (reteste falhado):** só short se o preço voltar a $1 650–1 665 e for rejeitado (1h fecha abaixo de ~$1 640 com CVD vendedor), com stop acima de $1 700; alvos $1 563 → $1 485 → $1 455.
- **Entrada alternativa (continuação):** fecho 4h abaixo de ~$1 565 (zona de suporte das 18:00–19:00) e reteste falhado dessa zona; stop acima de ~$1 610 (R:R até $1 485 = 1,78; até $1 455 = 2,44).
- **Não fazer:** short a mercado a $1 618 com stop apertado (ruído) nem sem stop (cross 20x como a wallet).

## 9. Limitações

- PF/WR/DD da wallet não verificados de forma independente. Preço de liquidação da wallet "não publicado" (cross): não há distância à liquidação.
- OI Lighter está em USD (parte da subida é preço). Lado (long/short) da subida do OI Lighter não é observável; qualidade do snapshot Lighter "degraded".
- HL só devolve 20 níveis no livro: a slippage reportada é limite inferior. Binance/Bybit oficiais indisponíveis; usado o mirror de market data da Binance e a OKX.
- Mapa de liquidação é projeção (clearinghouse) e usa só $49,6M "flagged".

## Fontes

0xArchive (prioritária): get_summary, get_lighter_summary, get_lighter_open_interest_history, get_open_interest_history, get_funding_history, get_lighter_funding(_current), get_orderbook, get_lighter_orderbook, get_candles, get_lighter_candles, get_liquidation_volume, get_lighter_liquidation_volume, get_liquidation_levels, get_cvd, get_market_positions_summary (HL e Lighter), get_account_positions, get_account_position_changes, get_lighter_instrument. Confirmação independente: API pública Hyperliquid (metaAndAssetCtxs, l2Book, candleSnapshot, fundingHistory), data-api.binance.vision (ETHUSDT, BTCUSDT, ETHBTC, depth), OKX v5 (ticker, books, funding-rate, open-interest, rubik long/short).
