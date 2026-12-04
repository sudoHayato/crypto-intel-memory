# Hyperliquid Smart Money — ideias (3 dez 2026, 23:23 Lisboa)

Smart money como fonte de ideias, não cópia. Todas as ideias abaixo precisam de validação técnica e de risco antes de qualquer call. Fonte principal: 0xArchive (posições e resumo de mercado às 23:02–23:19 Lisboa), complementada pela API pública da Hyperliquid (fills, liquidações, livros grandes e HIP-3). Só leitura. Sem sizing.

Estado: **pendente de validação técnica e de risco**. Nenhuma linha é uma `OPORTUNIDADE` aprovada.

## Universo

1 879 elegíveis, conjunto de 398, 80 candidatas analisadas (rastreio da manhã completo), 13 passaram os filtros (score ≥ 50). Face a 2 dez (8 wallets), entraram 5 contas novas. Posições e preços refrescados às 23:02–23:22 Lisboa.

## Wallets consistentes (resumo)

- `0x888e…6d77` — ELITE, score 99,3: 90d realizado $3,16M, PF 8,2, DD 1,2%, 13/13 semanas positivas
- `0x6041…7d98` — ELITE, score 85,2: 90d $718k, PF 10,2, DD 1,6%
- `0xbbcb…6f30` — ELITE (nova), score 78,1: 90d $1,34M, PF 2,6, WR 53%, DD 8,2%
- `0xa4be…2520` — RENTÁVEIS RECENTES (42 d, nova), score 90,0
- `0xfce0…f4c0` e `0xceec…a7ce` — EM OBSERVAÇÃO, ambos com BTC long novo além dos shorts antigos
- `0xf220…73e0` — passou a ALTO RISCO (alavancagem 13,7x)
- `0x6921…da21` e `0x5f94…4b96` — DADOS INSUFICIENTES (22 e 25 trades de fecho)

## Ideias acionáveis agora (IDEIA ACCIONÁVEL)

Ordenadas por qualidade da ideia e consistência da wallet. Liquidez = volume 24h / open interest.

1. **ETH short** — `0xbbcb…6f30` (ELITE, score 78,1). Entrada $1 687,4 (zona única), preço ~$1 625 a $1 628, **+3,5%** a favor (~0,6× o range diário médio). Aberta há **2,1 dias**. Sem fills materiais nas últimas 24 h. Volume 24h $3,03B, OI $1,26B (0xArchive). Acordo: também short em `0xa4be…2520` (RENTÁVEIS RECENTES, posição de 42 dias, zona larga $1 514–$2 425, +5,5%) e em `0xfce0…f4c0` (EM OBSERVAÇÃO, entrada antiga $2 245, já +27,5% — ESPERAR MELHOR ENTRADA). Setup: a meio do intervalo de 14 dias. **Esta é a ideia mais sólida do dia**, mas o ETH já fez o mínimo de $1 480 hoje e recuperou; não é entrada na origem do movimento.

2. **xyz:ANT short** — `0x888e…6d77` (ELITE). Entrada $116,92, zona $115,6–$123,0, preço ~$121, **−3,3%** (ligeiramente contra). Aberta há **0,7 dias**. Volume 24h $729M (HL API). Setup de reversão perto do máximo de 14 dias. `0xd2b2…11ed` também está short, mas já −24,8% (ESPERAR). Mercado HIP-3.

3. **HYPE long** — `0xbbcb…6f30` (ELITE). Zona $62,63–$66,01, preço ~$65,73, **+1,5%**. Aberta há **0,3 dias** (hoje). Volume 24h $1,40B (0xArchive). **Desacordo:** `0xceec…a7ce` mantém HYPE short de $16,8M, entrada $80,32, já +18,2% (ESPERAR MELHOR ENTRADA). Não tratar como consenso.

4. **xyz:SOXL short** — `0x888e…6d77` (ELITE). Zona $46,06–$46,10, preço ~$47,5, **−2,9%**. Aberta há **0,2 dias**. Volume 24h $284M (HL API). Desacordo: `0xbbcb…6f30` está long SOXL, já +50,5% (ESPERAR).

5. **BTC long** — várias wallets, **sem consenso**. `0x6921…da21` (DADOS INSUFICIENTES, 22 trades): entrada $51 727 (perto do mínimo de 14 dias, $50 823), +3,6%, aberta há 0,5 dias. `0xfce0…f4c0` e `0xceec…a7ce` (EM OBSERVAÇÃO) também abriram BTC long hoje (−5,1% e −1,7%). Do outro lado, shorts antigos ainda abertos: `0x6041…7d98` (ELITE, entrada $82 450, +35%, ESPERAR), `0xf220…73e0` (ALTO RISCO, 40x, SÓ OBSERVAR), `0xa4be…2520` (40x, SÓ OBSERVAR) e `0xd2b2…11ed` (88 dias, SÓ OBSERVAR). O BTC caiu de ~$59,7k (2 dez) para $53,4k; os shorts consistentes já capturaram a maior parte do movimento, mas a leitura long ainda tem amostra fraca.

6. **XMR** — já não é uma ideia limpa. O long de `0xfb8c…9b3f` (EM OBSERVAÇÃO, a única acionável a 2 dez) está a **−7,2%** da entrada $384,75, preço $357,5. `0xd2b2…11ed` está short XMR (entrada $375,9, +5,0%). Desacordo direto; volume 24h $58,8M (0xArchive).

Outras acionáveis no algoritmo, mas fracas para follow-up: xyz:GOLD long de `0xf220…73e0` (ALTO RISCO, 42 dias); xyz:BRENTOIL long de `0x6041…7d98` (ELITE, mas aberto há mais de 90 dias).

## Esperar melhor entrada (principais)

- ETH short de `0xfce0…f4c0`: +27,5% (~4,4× ADR), 30+ dias.
- HYPE short de `0xceec…a7ce`: +18,2% (~2,1× ADR), aberto há mais de 90 dias; a wallet chegou a reduzir e hoje acrescentou um BTC long pequeno.
- BTC short de `0x6041…7d98`: +35% (~5,9× ADR), aberto há mais de 90 dias.
- TRUMP short de `0x888e…6d77`: +65,8%, aberto há mais de 90 dias.
- SOL short de `0xa4be…2520`: +20,9%, 42 dias.
- ZEC long de `0xbbcb…6f30`: +16,1%.

## Leitura

O dia foi violento (BTC chegou a $50 823 e fechou perto de $53,4k). As wallets ELITE não apresentam um consenso único: há um ETH short fresco na `0xbbcb…6f30`, um HYPE long fresco na mesma wallet contra o HYPE short antigo da `0xceec…a7ce`, e um início de BTC long em contas com amostra curta ou em observação, contra shorts antigos já muito a favor. Ideias frescas de curto/médio prazo existem, mas nenhuma está suficientemente limpa para ser tratada como `OPORTUNIDADE` sem validação técnica e de risco.

## Validação
- Técnico (Technical Chart Analyst, 3 dez 2026, 23:30 Lisboa)

**ETH SHORT (perps, Lighter primeiro / Hyperliquid)**

**Veredicto:** sem short válido agora (ETH ~1 618, a meio do range, R:R <1). Válido apenas numa zona melhor (1 660–1 685) com confirmação, ou na quebra de 1 563. O ressalto desde 1 480 não invalida a ideia; só um fecho 4H > 1 726 a invalida. Convicção 80% de que não há setup agora (R:R <1, a meio do range e acima do VWAP ancorado); convicção 60% no Plano A se a zona 1 660–1 685 for testada com rejeição (macro e 4H bearish, mas 1D sobrevendido e risco de relief rally).

**Verificação de factos**
- Mínimo do dia: 1 480,2 (Hyperliquid, 1H, 12:00); OKX 1 478,0. Confirmado.
- Preço atual: 1 617,6 (mid HL, 23:30). Referência da ideia (~1 628) confere.
- OI da Lighter: 49,45 M$ (20:00) → 58,18 M$ (21:05) = +17,7%, com o preço a subir de ~1 571 para ~1 610–1 647. Confirmado.

**Tendência e estrutura**
- 1W: abaixo das EMA 20/50/200 (2 102 / 2 296 / 2 427), RSI 32,7, MACD negativo, máximos descendentes desde 2 807.
- 1D: RSI 26,7 (sobrevendido), abaixo da EMA20 (1 749); pavio longo em 1 478; range 1 600–1 730 nos últimos 10 dias.
- 4H: máximos descendentes (1 726 → 1 698 → 1 664); EMA 20/50/200 = 1 635 / 1 663 / 1 872.
- 1H: máximos/mínimos ascendentes pós-mínimo (mínimo 1 563–1 565); EMA 20/50/200 = 1 602 / 1 623 / 1 663.
- 15m: RSI 53, EMA20 1 618 (neutro).
- ATR: 1D 102 · 4H 52 · 1H 31 · 15m 18.

**Níveis**
- Resistência: 1 660–1 670 (EMA50 4H + EMA200 1H + pavio 1 664,6), 1 680–1 698, 1 726, 1 749 (EMA20 1D).
- Suporte: 1 600–1 617, 1 573 (VWAP ancorado no mínimo / 50% do flush), 1 563 (mínimo ascendente 1H), 1 536, 1 478–1 480.
- Fibonacci do flush de 3 Dez (1 666 → 1 480): 38,2% 1 551 · 50% 1 573 · 61,8% 1 595 · 78,6% 1 626. O pavio 1 664,6 recuperou ~99%.
- Fibonacci da perna 1 726 (1 Dez) → 1 478: 61,8% 1 632 · 78,6% 1 673.
- Fibonacci da perna 2 451 (4 Nov) → 1 478: 23,6% 1 708 · 38,2% 1 850.

**Posicionamento (HL + Lighter)**
- Funding praticamente neutro (~+0,00125%/h HL; ~+0,0009%/h Lighter).
- Liquidações HL de 3 Dez: longs 57,1 M$ (flush de capitulação), shorts 10,5 M$ (7,2 M$ entre as 20:00 e as 22:00 → squeeze parcial no último impulso).
- OI da HL +22% desde as 04:00 (shorts novos na quebra); OI da Lighter reconstruído para ~58 M$ com liquidações mínimas.
- Cluster de liquidação de longs na HL em ~1 450 (~71 M$); shorts em ~1 710–1 742 (~15 M$).

**Plano A — short no re-teste (preferido)**
- Entrada: 1 660–1 685, com rejeição confirmada (fecho 15m/1H abaixo de ~1 650).
- Invalidação / stop: 1 732 (acima de 1 726,4 e das liquidações de shorts); fecho 4H > 1 726 invalida.
- TP1 1 575 · TP2 1 490 · TP3 1 450.
- R:R (entrada 1 675): 1,7 / 3,3 / 3,9. R:R (entrada 1 685): 2,3 / 4,1 / 5,0.

**Plano B — short na quebra**
- Gatilho: fecho 1H < 1 563, re-teste de 1 555–1 560.
- Stop 1 598 · TP1 1 505 · TP2 1 450 · R:R ~1,5 / 2,9.

**Riscos:** sobrevendido no 1D (relief rally até 1 700–1 750 plausível); entrar a 1 618 dá R:R <1. Horizonte: dias a poucas semanas. Dimensionamento a cargo do utilizador.

**Fontes:** 0xArchive (Hyperliquid + Lighter: summary, candles, OI, funding, liquidações, CVD, níveis de liquidação, orderbook; snapshot 23:27–23:30 Lisboa) e OKX ETH-USDT-SWAP (1W/1D/4H para EMA/RSI/MACD/ATR, por a 0xArchive só ter 30 dias de histórico no plano atual).
- Risk (Risk & Verification, 3 dez 2026, 23:35 Lisboa) — **ETH short (`0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30`): AGUARDAR.** Posição confirmada (0xArchive): −200 ETH, entrada $1 687,4, aberta entre 1-dez 12:00 e 23:48; preço ~$1 620 (+4,1% a favor). Liquidez e funding ótimos (slippage <1 bp até 100k na Lighter e na HL; funding ≈ +11%/ano, shorts recebem ~0,03%/dia), mas é entrada tardia: ressalto de +9,3% desde o mínimo de $1 480, RSI 1D 26 após volume de capitulação (4,8× a média), shorts liquidados na HL e OI da Lighter +17,7% a subir com o preço (20:00–21:05), ETH/BTC +9,6% em 24h. A wallet está net long ~$1,8M (o short ETH é 13% do nocional): sem evidência de convicção direcional. Entrada preferida: reteste falhado de $1 650–1 665, stop acima de $1 700 (invalidação: fecho 4h > $1 698); alvos $1 563 / $1 485 / $1 455. Detalhe: `/reports/2026-12-03-eth-short-risk.md`.
