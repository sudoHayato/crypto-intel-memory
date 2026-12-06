# Risk & Verification — BTC LONG condicional (ideia Lighter Smart Money de 05-dez) — 2026-12-06 (11:54–12:15 Lisboa)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Smart money como fonte de ideias, não cópia. Ideia de origem: `ideas/2026-12-05-lighter-smart-money.md` (convicção do Smart Money: 55%). Veredicto anterior sobre o mesmo ativo: `reports/2026-12-04-btc-long-risk.md` (AGUARDAR, só após sweep + reclaim). Todas as horas em Lisboa (= UTC em dez).

## Veredicto: REJEITAR — convicção do auditor 80% (calibração "default = KILL")

Convicção em % = juízo do auditor, não probabilidade estatística. O setup tal como foi pedido (long na zona 44 300–45 800, invalidação <44 000) está **invalidado pelo próprio mercado e o consenso de wallets que o sustentava desfez-se**. Preço hoje (~45 000) a voltar à zona não ressuscita uma ideia cuja invalidação foi atingida: entrar agora seria perseguir um ressalto de +10,3% em 23 h. Não cumpre liquidez/confluência/invalidação clara de "alta probabilidade". Os 20% restantes de incerteza vêm do lado oposto: ressalto com combustível real (shorts liquidados, CVD positivo desde o mínimo, baleia a segurar 600 BTC), que pode continuar; se continuar, perde-se a entrada, não o capital. Preferir perder o movimento a validar um setup medíocre.

**Razões (por ordem de peso):**
1. **Invalidação atingida.** 44 000 foi tocado a 05-dez 10:15 (a zona 44 300–45 800 foi preenchida: 44 300 às 09:45), 1h fechou abaixo de 44 000 a partir das 11:00, **4h fechou a 42 272 (candle 12:00)** e o mínimo foi **40 806 às 13:00** (−9,7% face ao mark da ideia, 45 207; −10,8% face à entrada média 45 740). Fechos 1h acima de 44 000 só de forma intermitente (06-dez 03:00, 04:00, 07:00) e sustentada a partir de 06-dez 09:00. Quem tivesse respeitado o stop <44 000 saía a ≈−2,7% (face a 45 207) / −3,8% (face a 45 740); quem não o respeitou chegou a −10%.
2. **O consenso de wallets desfez-se em 24 h.** As 5 wallets passaram de 46,0 BTC / $2,08M (05-dez 09:00, igual ao valor da ideia) para 21,5 BTC / **$0,97M** (−53%). #2 `0x9221…` **stopou** os 10 BTC a ≈41 930 (05-dez 12:31, −5,5%) e está flat em BTC; #13 `0xFEE8…` aguentou 11,97 BTC até ao mínimo e **cortou 11 BTC entre 16:00 e 17:00** (marks 42,3–43,4k), ficou com 0,97 BTC ($44k); #1 `0x3a69…` 5 → 2,5 BTC; #9 `0x60Bc…` 10 → 12 → 8 BTC; só #3 `0x190e…` não mexeu (10 BTC @ 47 351, −4,6%). **3 de 5 reforçaram a perder antes de cortar** (#9: 10→12 BTC entre 10:00 e 13:00; #1: 4→5 BTC às 10:00; #13: 3→12 BTC desde 04-dez). É trading tático com stop discricionário, não tese.
3. **A baleia não é "smart money" a copiar: foi liquidada/zerada e reentrou mais alavancada em dólares.** `0xcDC0…` tinha 500 BTC @ 58 951,6 (liq 47 779, risco da nossa RV-3); reforçou +100 BTC a 04-dez e +24 BTC a 46 500 (22:46) — **averaging-down** — e as snapshots horárias mostram a posição **inexistente às 23:00, 00:00 e 01:00** (pavio a 41 717 às 23:15, volume de liquidações Lighter $59,5M no bucket 20:00–24:00; forçada vs. fechada não confirmado por conta, mas a perda realizada é da ordem de **$7–9M, estimativa**). Reabriu às 01:24 (05-dez): 400 → 500 → **600 BTC @ 44 073,1** ($27,1M, +$648k hoje), **isolada**, margem alocada $5,30M, **liquidação 35 663 (−20,9%)**, $17,2M de colateral cross livre. Resposta à pergunta do pedido: **sim, é a mesma baleia**; a liquidação não se moveu por margem adicionada — a posição antiga foi substituída (47 779 → 35 663). É 25,7% do OI long da Lighter ($105M a um lado). Risco de contágio imediato baixo (liq 21% abaixo), mas é uma única conta a decidir o livro Lighter.
4. **Smart money dividido e o lado short ganhou.** #6 `0xf06D…` (flip ontem) estava short 16 BTC @ 45 299 às 09:00 de 05-dez e atravessou o mínimo no lado certo; hoje reabriu o short (09:53; 4,1 → 7 → **14,5 BTC @ 45 031**, $654k, **5,2× no book**, liq **53 211**, +18%). Top-100 da HL net short (long $555M vs short $848M; 0,65 em valor); entrada média dos longs da HL **50 262** (−10,5% a mercado, 27 324 posições) vs shorts **53 041** (+15% de lucro): oferta de longs em perda por cima do preço.
5. **R:R a mercado fraco e resistências em cadeia.** Entrada 45 100 / stop 43 900 (1 200 = 2,7%; 1,8× ATR 1h; 0,30× ATR 1D): R:R 0,70 (45 945) / 1,58 (47 000) / 3,17 (48 900) / 4,17 (50 100). Pilha de oferta logo acima: 45 419 (máx. de hoje), 45 499–45 500 (fecho de 04-dez/abertura de 05-dez), **45 744 = $33M de shorts HL a liquidar** (atraem), 45 945 (máx. 05-dez), 46 020. Não é "alta probabilidade".
6. **Contexto macro ainda adverso:** ETF BTC spot −$535,7M (04-dez) e −$715,6M (03-dez); 7 de 8 sessões em saída desde 24-nov (−$2 872M); preço abaixo da SMA20 1D ($57 815) e SMA50 ($69 175); F&G 8 (9, 6, 13); CVD HL acumulado desde 03-dez −$783M.

**A favor (por isso 80% e não 95%):** shorts liquidados em 24h $75,1M (longs $71,2M); CVD HL +$91M desde 05-dez 12:00 (compradores a absorver depois do mínimo); OI HL +10,5% e Lighter +11% desde o mínimo; liquidez excelente (spread 0,2–0,3 bp); pouca "gasolina" de longs imediatamente abaixo (só ≈$35M entre 43 000 e 45 300 na HL); baleia com $17M de colateral livre; RSI 4h 29→34 a recuperar.

## 0. O que aconteceu desde 05-dez 09:10

| Hora (Lisboa) | Preço (HL) | Evento |
|---|---|---|
| 05-dez 09:10 | ~45 207 | Pedido do Chief Analyst (mark; zona 44 300–45 800; invalidação <44 000) |
| 09:45 | 44 300 tocado | Zona preenchida |
| 10:15 | 44 000 tocado | **Invalidação atingida** (low 41 922 na hora 10:00) |
| 11:00 | fecho 1h 43 468 | Primeiro fecho 1h abaixo de 44 000 |
| 12:00 | fecho 4h 42 272 | Fecho 4h abaixo de 44 000 |
| 12:31 | ≈41 930 | #2 `0x9221…` sai dos 10 BTC (−5,5%) |
| **13:00** | **40 806** | **Mínimo (−9,7% vs mark da ideia)**; OI HL −3,4%; liquidações HL no bucket 12:00–16:00 $66,7M |
| 16:00–17:00 | 42 258–43 368 | #13 `0xFEE8…` corta 11 de 11,97 BTC |
| 05-dez 17:00 → 06-dez 08:00 | ≈42 000–44 600 | Lateral em baixos 43k; 18 fechos 1h < 44 000 (05-dez 11:00 → 06-dez 08:00) |
| 06-dez 09:00 | fecho 1h 44 628 | Reclaim sustentado de 44 000; #6 reabre short (09:53) |
| 06-dez 11:00 | máx. 45 419 | Máx. de hoje; recuo para ≈45 000 às 12:00 |

Zona 44 300–45 800: **preenchida** (05-dez 09:45); invalidação <44 000: **atingida** (10:15) e confirmada em 4h. Hoje o preço está dentro da zona original (≈45 000) mas depois de a invalidação ter disparado. Intervalo 05-dez: 40 806–45 945 (−10,3% max a min); intervalo 24h: 40 806–45 419.

## 1. Alegações vs verificado

| Alegação | Estado | Dado |
|---|---|---|
| #2 `0x9221…` long $452k @ 44 362 | **CONFIRMADO à data, já não existe** | 10 BTC @ 44 362,3 (aberta 04-dez 23:44, 0xArchive). Stop ≈41 930 às 12:31 de 05-dez; hoje sem BTC (0xArchive e API Lighter). |
| #9 `0x60Bc…` $452k @ 45 458 | **CONFIRMADO à data; hoje $361k** | 10 BTC @ 45 457,9 → 11,5 → 12 → 11,75 → hoje **8 BTC @ 44 888,6** (+$2,1k). Margem cross; alavancagem do book 1,56×. |
| #13 `0xFEE8…` $541k @ 45 827 | **CONFIRMADO à data; hoje $44k** | 11,97 BTC @ 45 826,9 até 05-dez 16:00; hoje 0,968 BTC (−$0,65k). Equity $521k (0,08×). |
| #3 `0x190e…` $452k (média 47 351) | **CONFIRMADO, inalterado** | 10 BTC @ 47 351,2, −$22k (−4,6%); BTC é 1 de 10 posições num book de $2,04M (0xArchive) / $2,76M (API Lighter) vs equity $1,14M → **2,4×**. |
| #1 `0x3a69…` entrada 45 596 | **CONFIRMADO à data; hoje 2,5 BTC @ 44 628** | 4 BTC @ 45 596 (05-dez 09:00) → 5 BTC @ 45 374 (10:00) → hoje 2,5 BTC ($113k, +$1,3k). Equity $124k. |
| Entrada média ~45 740 | **CONFIRMADO (≈)** | Média ponderada das 5 (46,0 BTC, 05-dez 09:00) = **45 740**; hoje (21,5 BTC vivos) = **46 048**, com mid ≈45 000 (−2,3%). |
| Funding +11%/ano | **CONFIRMADO** | HL +0,0000125/h (+10,95%); Lighter +0,000012/h (+10,5%); OKX **negativo** (−0,0084%/8h ≈ −9,2%/ano). |
| #6 `0xf06D…` flip para short $722k a 6,4× | **CONFIRMADO e actualizado** | Short 16 BTC @ 45 299 (05-dez 09:00), manteve 16 BTC @ 44 500 às 18:00; reduziu para 4,12 BTC (06-dez 10:00); hoje **14,5 BTC @ 45 031** ($654k), 5,15× no book, liq 53 211. |
| Long $22,7M `0xcDC0d0…` liq ~21% abaixo | **CONFIRMADO e actualizado** | **600 BTC @ 44 073,1 = $27,1M**, isolada, liq **35 662,6** (−20,9%), margem alocada $5,30M, colateral cross livre $17,2M, UPnL +$648k. É a mesma conta da baleia de 04-dez (500 BTC liq 47 779), posição reiniciada. |
| 2.º dia a comprar a queda; tese de ontem −13% | **CONFIRMADO e agravado** | Entradas de 04-dez (≈52k) estão hoje −13,2%; as de 05-dez 45,7k estão −1,4%, mas passaram por −10,8%. |

## 2. As wallets: tese ou hedge? averaging-down?

Fontes: posições e histórico — 0xArchive (`get_account_positions`, `get_account_positions_history`, `get_account_position_changes`); equity, alavancagem e liquidação — API pública da Lighter (a 0xArchive devolve `null`); contas HL por clearinghouse pública (HL).

| # | Wallet (conta Lighter) | 05-dez 09:00 | Hoje 12:00 | Equity / alav. do book | Leitura |
|---|---|---|---|---|---|
| 2 | `0x9221A960…3002` (40179) | 10 BTC @ 44 362 ($443k) | **0** (stop ≈41 930, perda ≈−$24k) | $0,97M / 0,85× | Stop discricionário no mínimo, sem averaging-down. Tese BTC de 1 dia. Book largo de ações/FX/alts; na HL, short HYPE (possível cobertura de beta). |
| 9 | `0x60BcA9…5B9A` (710415) | 10 BTC @ 45 458 | 8 BTC @ 44 889 ($361k) | $0,23M / 1,56× | **Averaging-down** (10→12 BTC com preço a descer), depois corta 33%. Liq 16 439 (irrelevante). |
| 13 | `0xFEE810…bCe2` (727844) | 11,97 BTC @ 45 827 ($541k) | 0,97 BTC ($44k) | $0,52M / 0,08× | Aguentou o mínimo (−$54k no pior), cortou 92% depois. Mantém só uma pontinha. |
| 3 | `0x190eD3…e10E` (549) | 10 BTC @ 47 351 | 10 BTC @ 47 351 ($452k, −$22k) | $1,14M / **2,4×** | **Averaging-down desde 04-dez** (5 BTC @ 51 616 → 10 BTC @ 47 351). Sem stop visível; BTC é uma peça de um book long de risco (NVDA, ETH, US100, AMD, INTC, DELL…). Posição única a "esperar". |
| 1 | `0x3a6964…3656` (39837) | 4 BTC @ 45 596 | 2,5 BTC @ 44 628 ($113k) | $0,12M / 0,91× | Reforçou 4→5 BTC às 10:00 de 05-dez (a 45 374 médios) e depois cortou para metade. Na HL tem shorts HYPE/BNB (possível cobertura). |
| 6 | `0xf06DCd…921e` (652620) | **short 16 BTC @ 45 299** | short 14,5 BTC @ 45 031 ($654k) | $0,13M / **5,15×** | Direcional short; liq 53 211. Whipsaw: reduziu a 4,12 BTC e voltou a 14,5 BTC em 2 h. Sinal tático (60% MDD, alav. >5×). |
| — | `0xcDC0d0…C191` (192626) | 500 BTC @ 44 288 ($22,6M) | **600 BTC @ 44 073** ($27,1M) | $23,1M / 1,17× | Ver razão 3. Averaging-up depois de liquidação/fecho com perda de ≈$7–9M (estimativa). Margem isolada $5,3M, liq 35 663. |

**Tese vs hedge:** as 4 wallets pequenas são direcionais sem cobertura em BTC (#2 e #1 têm shorts em HYPE/BNB na HL, possível cobertura parcial de beta, não verificada). Nenhuma tem BTC como tese de médio prazo: 3 de 5 cortaram em menos de 24 h. **Averaging-down:** #9 (10→12), #1 (4→5), #13 (3→12 desde 04-dez), #3 (5→10 desde 04-dez) e a baleia (500→600 em 04-dez e +24 a 46 500, antes de zerar). As mesmas wallets de 04-dez (#3, #13, #1 e `0xf06D…`) reforçaram perdedoras ou viraram de lado: sinal de que o "consenso" é seguimento do preço, não antecipação.

## 3. Preço, volatilidade, momentum (HL API pública + 0xArchive; Binance mirror e OKX)

Preços às ~12:00: HL 44 999,5 (mark 45 043 às 11:57; 45 150 às 11:54); Lighter mark 45 098 (mid 45 036); Binance (mirror) 44 981; OKX swap 44 954. Dispersão entre venues ≤0,15%; o mid caiu de ≈45 150 (11:54) para ≈45 000 (12:00) durante a recolha.
- Range 24h: 40 806–45 419 (Binance 24h low 40 833, OKX 40 762); hoje (UTC) 42 940–45 419 (5,8%); ontem 40 806–45 945; 04-dez 41 717–53 633 (**−22% do máximo ao mínimo**, flash 04-dez 23:15).
- ATR14: 1D $3 940 (8,7%) (inflacionado pelas 3 velas de crash); 4h $2 595 (5,75%); 1h $674 (1,5%); 15m $299 (0,66%).
- RSI14: 1D 11,4 (último fecho; 18,6 com a vela parcial de hoje), 4h 29,0 (34,3 parcial), 1h 55,4, 15m 77,5. Sobrevendido em escala de dias, sobrecomprado em 15m: ressalto de curto prazo esticado.
- SMA20 1D $57 815; SMA50 $69 175. Preço a 35% do range de 48h (40 806–52 750).
- Resistências: 45 419, 45 500, 45 744 (cluster de shorts), 45 945, 46 020, 48 899 (cluster $35M). Suportes: 44 000–44 150 (ex-invalidação), 43 600 (mínimo de hoje 06:00), 42 940, 40 806.

## 4. Funding, basis, OI (0xArchive; confirmação HL API/OKX)

| | HL | Lighter | OKX swap |
|---|---|---|---|
| Funding atual | +0,0000125/h (+10,95%/ano; média 7d +8,8%; 13 h negativas em 168) | +0,000012/h (+10,5%/ano) | **−0,0084%/8h** (≈−9,2%/ano) |
| Premium/basis | +0,0022% (mark 45 043 vs oráculo 45 035) | mark 45 098 vs oráculo 45 120 (−0,05%) | premium −0,086% |
| OI | 54 048 BTC (≈$2,43B, **dois lados**); 05-dez 08:00 50 652; mínimo 12:00 48 921; 06-dez 08:00 52 468 | $105,1M (um lado); mín. $94,5M; 08:00 05-dez $98,6M | 32 559 BTC ($1,47B) |
| Volume 24h | $5,16B (04-dez: $15,8B) | $1,56B | n/d (Binance spot $3,24B) |

Funding HL colado ao piso: não mede lotação. OKX negativo + premium negativo = o lado short paga prémio lá. OI a subir desde o mínimo (+10,5% HL, +11% Lighter) com preço a subir = posições novas dos dois lados, ainda sem sinal limpo de short squeeze puro.

## 5. Cascata e liquidações (0xArchive)

- **HL (mapa de liquidação projetado, snapshot 11:56, ±15%; $63,7M "flagged"):** longs a liquidar abaixo: 44 000–45 300 **$8,8M**; 43 000–44 000 $26,3M; 42 000–43 000 $17,8M; **41 000–42 000 $76,7M** (cluster $71,0M a 41 237); 40 000–41 000 $48,5M; 38 000–40 000 **$225M** (clusters 39 434–39 885 $123M). Total ≤44 000: **$395M**. Shorts acima: 45 000–46 500 $48,5M (45 744 = $33,1M); 46 500–48 000 $37,0M; 48 000–50 000 $56,0M (48 899 = $35,4M); ≤50 000 $141,5M. Comparação com 04-dez: o cluster-armadilha ($301M entre 50,1k e 47,0k) já foi consumido; o próximo grande está **abaixo** da invalidação (41,2k e 39,4–39,9k), por isso um stop em 43 900 não está em cima de combustível imediato, mas o espaço entre 43 000 e 41 000 é um "air pocket" de ≈$95M.
- Liquidações HL realizadas (buckets 4h, $): 04-dez 20:00 **$478M** (longs $434M); 05-dez 08:00 $75M; 12:00 $66,7M; 16:00 $44,5M; hoje 08:00 $13,1M (shorts $12,9M, longs $0,2M). 24h: $146M (longs $71M / shorts $75M). Lighter: 04-dez 20:00 **$59,5M**; 05-dez 08:00 $2,8M; 12:00 $2,7M; hoje 08:00 $0,3M.
- **Lighter:** a única fonte de cascata individual é a baleia (liq 35 663; $5,3M de margem para $27,1M, +$17,2M cross livre). As 5 wallets longas não são fonte de cascata (liq 16 439 ou sem liquidação no BTC; #6 short liq 53 211 = $654k). Top-100 Lighter: long $80,0M vs short $94,5M (0,85); entrada média longs 47 976, shorts 52 938.

## 6. Liquidez, spread e slippage (0xArchive; confirmado com HL API, Binance, OKX)

| Venue | Spread | Compra 10k / 50k / 100k | Venda 10k / 50k / 100k | Profundidade |
|---|---|---|---|---|
| Lighter (0xArchive, 50 níveis) | 0,31 bp | 0,45 / 0,96 / 1,18 bp | 0,35 / 0,99 / 1,47 bp | só ±0,03% visível (bid $191k / ask $991k); 500k compra 1,66 bp |
| HL (API pública, 20 níveis) | 0,22 bp | 0,11 / 0,11 / 0,31 bp | 0,11 / 0,11 / 0,11 bp | bid $2,43M / ask $0,96M a ±0,045% (limite inferior: só 20 níveis) |
| Binance spot (mirror) | 0,00 bp | 0,00 / 0,20 / 0,49 bp (500k: 3,06) | 0,00 / 0,00 / 0,31 bp (500k: 2,95) | ±0,1%: $1,25M / $0,86M; ±0,3%: $4,43M / $2,47M |

Liquidez não é problema para 10k–100k. É mais fina do que em 04-dez (volume HL −67%; bid Lighter 50 níveis muito curto), o que agrava saídas em pavio.

## 7. Entrada, invalidação e R:R (só para referência de risco; a execução do gatilho é do Técnico)

R:R a mercado (entrada 45 100, stop 43 900): 0,70 / 1,58 / 3,17 / 4,17 para 45 945 / 47 000 / 48 900 / 50 100. Stop em 1,8× ATR 1h e 0,30× ATR 1D, abaixo do mínimo de hoje (43 597) e logo acima do cluster 43 490 ($8,6M de longs).

**Não é uma aprovação condicional.** Se o Chief Analyst quiser **re-submeter como ideia nova** (novo ciclo Técnico → Risco), os gatilhos que o Risco aceitaria avaliar são:
- **A — reteste de 44 000–44 300 (ex-invalidação) a aguentar:** pavio sem fecho 1h abaixo de 43 900 e CVD 1h positivo em ≥2 horas seguidas. Exemplo: entrada 44 100, stop 43 300 (risco 800 = 1,8%, abaixo de 43 490/43 597) → R:R 2,31 (45 945) / 3,62 (47 000) / 6,00 (48 900) / 7,5 (50 100). Variante entrada 44 250, stop 43 350 → 1,88 / 3,06 / 5,17.
- **B — breakout:** fecho 4h acima de **46 050** (limpa 45 945 e 46 020 e o cluster de shorts 45 744) com reteste de 45 600–45 900 a aguentar. Exemplo: entrada 45 800, stop 44 750 → R:R 2,95 (48 900) / 4,10 (50 100); só 1,14 até 47 000 (por isso exige-se alvo ≥48 900).
- **Invalida qualquer re-entrada:** fecho 4h < 43 300 (abaixo de 43 490 e 43 597) ou perda de 42 900 em fecho 1h; reaparecimento de CVD vendedor com liquidações de longs >$50M numa hora.

## 8. Squeeze e crowding

- **Lado short rentável:** top-100 HL net short (0,65), shorts +15% (entrada 53 041), $75M de shorts liquidados nas últimas 24h e OI a subir: o motor do ressalto foi cobertura de shorts + absorção (CVD +$91M desde 05-dez 12:00). Mas as ofertas de longs em perda (entrada 50 262; $1,22B de cada lado) e a pilha de resistências acima limitam o espaço sem ruptura de 46 050.
- **Retalho:** OKX contas long/short 2,23 (em 04-dez 3,63): menos lotado, ainda long. Lighter contas 1,68; HL contas 2,11.
- **Sem sinal forte de lotação por funding** (HL ao piso, OKX negativo).

## 9. Owners por etapa (um owner por etapa, sem duplicação)

| Etapa | Owner | Estado |
|---|---|---|
| Veredicto de risco (este) | **Risk & Verification** | **REJEITAR**, 80%, feito 2026-12-06 |
| Estado no ledger / veredicto final / apresentação ao utilizador | **Chief Analyst** | Status sugerido `morto` (invalidação atingida; consenso desfeito); não apresentar como `OPORTUNIDADE` |
| Monitorização das wallets e do book (#9, #1, #3, #13, #6, baleia 192626): re-entradas, reforços, flips | **Lighter Smart Money** | Reportar na próxima corrida diária; critério: ≥3 wallets consistentes a reabrir BTC long com preço a defender 44 000 |
| Estrutura, gatilho e timing da entrada (A/B da secção 7), caso haja ressubmissão | **Technical Chart Analyst** | Só a pedido do Chief Analyst; novo ciclo Técnico + Risco antes de qualquer call |

## 10. Limitações

- Estatísticas das wallets (PF/WR/MDD) vêm do rastreio interno do Smart Money, não verificadas por mim. O horário da saída de #9/#1 depois de 05-dez 16:00 não foi reconstituído fill a fill (só snapshots horárias e agora); o corte de #13 está entre 16:00 e 17:00 (estimativa de perda $27–39k).
- Baleia: fecho vs liquidação forçada às 23:15 de 04-dez **não confirmado por conta** (a posição não existe nas snapshots 23:00–01:00); perda de $7–9M é estimativa a partir de 624 BTC @ ~56 873 de entrada média e preços de 41,7k–46,5k.
- Liquidação e equity das contas Lighter só pela API pública da Lighter (a 0xArchive devolve `null`); dados Lighter na 0xArchive com qualidade "degraded/preliminary". Livro HL só 20 níveis e Lighter 50 níveis (slippage = limite inferior/ruído). Mapa de liquidação HL é projeção. Candle diário de hoje é parcial. Preços da HL/OKX/Binance divergem até 0,4% em 6 minutos de recolha. OI HL é a soma dos dois lados (um lado ≈27 060 BTC por `get_market_positions_summary`).
- As APIs oficiais da Binance e da Bybit estão bloqueadas geograficamente; usados mirror data-api.binance.vision e OKX.

## Fontes

0xArchive (prioritária; só leitura): get_summary, get_lighter_summary, get_account_positions (Lighter), get_account_positions_history, get_account_position_changes, get_lighter_liquidations, get_liquidation_levels, get_liquidation_volume, get_lighter_liquidation_volume, get_cvd, get_open_interest_history, get_lighter_open_interest_history, get_lighter_orderbook, get_market_positions_summary (HL e Lighter). Confirmação independente: API pública da Hyperliquid (metaAndAssetCtxs, l2Book, candleSnapshot, fundingHistory, allMids, clearinghouseState), API pública da Lighter (account, orderBookDetails), data-api.binance.vision (ticker, klines, depth), OKX v5 (ticker, books, funding-rate, open-interest, rubik), alternative.me (F&G), farside.co.uk (ETF BTC).
