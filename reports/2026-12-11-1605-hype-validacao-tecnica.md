# HYPE (Hyperliquid) — validação técnica do short (toque) — 2026-12-11 16:05 (Europe/Lisbon = UTC)

Fontes: 0xArchive (HL + Lighter: candles 15m/1h/4h/1d, OI, funding, CVD, liquidações, níveis de liquidação, order book), OKX HYPE-USDT-SWAP e BTC-USDT-SWAP (histórico, ATR, EMAs, RSI, MACD, VWAP, correlação) e `reports/2026-12-11-1605-btc-invalid-hype-setup.md`. Leitura feita entre as 16:08 e as 16:15 Lisboa (= UTC). Dados só de leitura; sem ordens. Não é aconselhamento financeiro.
Convenção de horas: Lisboa = UTC, sem qualquer deslocamento. "Vela 1h das 14:00" = vela que abre às 14:00 e fecha às 15:00; "vela 15m das 14:30" = abre às 14:30 e fecha às 14:45.

## Veredicto
**CONDICIONAL, parâmetros corrigidos (não matar).** A tese (reteste e rejeição na origem da queda de hoje, dentro de uma tendência 1D/1W descendente) mantém-se. Os parâmetros do Scanner têm dois problemas:
1. **Stop 59.75 não cumpre ≥1× ATR 1H** na zona de entrada 59.10–59.20: risco 0.55–0.65 = 0.76×–0.90× do ATR 1H (0.7194). O Scanner usou ATR 0.67 e entrada a 59.0.
2. **T2 56.40 fica logo abaixo do maior cluster de longs** (56.52, 81.6M$) e abaixo do piso 57.0–57.5 (testado 5 vezes desde 03/12): é um alvo que depende de uma varredura completa.

**Trigger corrigido: limite de venda em 59.10–59.20; stop 60.00; T1 57.60 (50% + stop para a entrada); T2 56.60.**
R:R líquido em todos os níveis da zona (a cada 0.01): T1 ≥1.50 e T2 ≥2.54 com comissões de 0.07% e de 0.10%. A entrada por confirmação **falha** o R:R (T1 ≈0.8, T2 ≈2.1).
Probabilidade de T1 antes do stop (com a ordem preenchida): **35%**. **Convicção 35%** (limiar temporário da equipa 30–35%: passa no limite). A esperança matemática é ligeiramente negativa (≈ −0.1R); o setup é marginal.

## 1. Dados e estrutura
### Preço agora (16:08–16:10 Lisboa)
- HL: mark 58.207, oráculo 58.2412, mid book 58.2175. Lighter mark 58.2399. OKX último 58.361 (~16:08). Preço à volta de 58.2–58.4.
- Dia 11/12 (HL, 1d): O 60.169, H 60.282, **L 57.455**, ~58.23. Dia 10/12: O 64.374, H 64.60, L 60.0, C 60.148 (−6.6%). Máximo local de 09/12: 64.975 (4h das 12:00).

### Macro (1W / 1D) — descendente
- 1W (OKX): máximo 97.09 (semana de 26/10) → série de máximos mais baixos (88.99, 76.71, 71.02, 69.75, 72.19, 64.99). Mínimos semanais 59.96, 55.78, 56.10, 54.57 (pavio de 05/12) e 57.20 (semana atual). Preço abaixo de EMA20 (71.39) e de EMA50 (61.06). RSI 45.8. MACD +2.79 (sinal +6.45; histograma −3.67: impulso descendente).
- 1D (OKX, UTC): EMA20 63.59, EMA50 69.01, EMA200 67.67 (preço abaixo das três). RSI 43.0. MACD −2.65 (sinal −2.92; histograma +0.27). ATR 1D 5.61.
- Intervalo 03/12–11/12: topo 64.99 (09/12), fundo 54.57 (05/12). O **piso 57.0–57.5** foi testado: 03/12 (57.06), 04/12 (57.62), 07/12 (57.16–57.20), 08/12 (57.33–57.36) e 11/12 (57.455), com pavio extremo a 54.57 em 05/12.

### Intermédio (4H) — descendente, quebra de intervalo
- EMA20 60.56, EMA50 61.32, EMA200 66.22 (preço abaixo). RSI 40.6. MACD −0.48 (sinal −0.08; histograma −0.40). ATR 4H 1.98.
- Intervalo **58.44–59.47** entre as 05:00 e as 13:59 (máximo anterior das 04:00 em 59.83–59.86). A vela 1h das 14:00 (HL) quebrou o piso do intervalo (58.435/58.456, mínimos das 07:00 e 08:00) com o volume mais alto do dia: 32.7M$ contra 2.9–12M$ nas nove horas anteriores (média 7.8M$, ~4×).
- Velas 4h: 08:00 (HL: O 58.505, H 59.465, L 58.435, C 58.97); 12:00 em curso (OKX: O 58.991, H 59.232, L 57.523, C 58.293), com o mínimo da queda de hoje.

### Curto prazo (1H / 15m) — queda impulsiva e ressalto escalonado
- 1H (OKX): EMA20 59.42, EMA50 60.42, EMA200 61.26 (preço abaixo das três). RSI **34.6**. MACD −0.856 (sinal −0.825; histograma −0.03). ATR 1H (Wilder 14, velas fechadas) **0.7194**.
- 15m: EMA20 58.47, EMA50 58.98, EMA200 60.50. RSI 42.9. MACD −0.278 (sinal −0.239). ATR 15m 0.4007.
- Sequência (HL 15m): vela das 13:45 (O 58.841, C 58.65); das 14:00 (O 58.65, L 58.117, C 58.233; 8.5M$); **das 14:30 (O 58.258, H 58.417, L 57.455, C 57.62; 16.7M$)**; das 14:45 (C 57.618); depois ressalto escalonado: máximos 58.056 (15:00), 58.497 (15:15), 58.623 (15:30), **58.629** (15:45); fecho da vela 15m das 15:45: 58.276. Vela 15m das 16:00 em curso: O 58.276, H 58.419, L 58.207, ~58.23.
- HL 1h: 13:00 (O 59.141, H 59.185, L 58.612, C 58.65), **14:00 (O 58.65, H 58.65, L 57.455, C 57.618)**, 15:00 (O 57.623, H 58.629, L 57.613, C 58.276), 16:00 em curso (O 58.276, H 58.419, L 58.207).
- VWAP (OKX, ancorada): dia 11/12 58.88; intervalo desde 04:00 58.65; desde a quebra (14:00) 58.07; desde 10/12 00:00 61.23; desde o início do rally (09/12 12:00) 61.98.

### Suportes e resistências
- Resistências: **58.43–58.46** (piso do intervalo, agora resistência; ressalto de 15:30–15:45 chegou a 58.63). **58.65** (fecho das 13:00 e abertura das 14:00). **58.88–58.98** (VWAP do dia, EMA50 15m). **59.14–59.19** (origem da queda: abertura 59.141 da vela 1h das 13:00, fecho 59.142 do 15m das 12:45, máximo 59.185; Fib 23.6% da perna de 10/12 em 59.14). **59.42–59.47** (EMA20 1H; máximo 59.465 das 10:00). **59.83–59.86** (máximo das 04:00 de hoje). 60.25 / 60.56 (EMA20 4H) / 60.50 (EMA200 15m). 60.95 (cluster de shorts). 61.2 (VWAP desde 10/12; Fib 50% da perna de 09/12).
- Suportes: **57.45–57.62** (mínimo de hoje 57.455 e fechos de 57.62 e 57.618 das velas 15m das 14:30 e 14:45). **57.0–57.2** (piso testado 5 vezes). **56.52** (cluster de longs de 81.6M$). 54.57 (pavio de 05/12).
- Fibs (retração da queda): perna 10/12 (HL H 64.60 → L 57.455): 23.6% 59.14; 38.2% 60.18; 50% 61.03; 61.8% 61.87. Perna 09/12 (H 64.975): 23.6% 59.23; 38.2% 60.33; 50% 61.22; 61.8% 62.10. A zona 59.10–59.20 é só o Fib 23.6%: retração rasa, típica de tendência forte, mas resistência fraca por si só; o peso vem da origem da queda (59.14–59.19).

### Derivados (HL, salvo indicação)
- Funding: +0.0000054 agora (prémio −0.00046); +0.0000125 às 13:00 e −0.0000145 às 20:00 de 10/12 (amostras). Neutro. Lighter 0.000012.
- OI (milhões de HYPE): 18.42 (10/12 12:00, preço 63.58) → 18.31 (20:00, 60.74) → 18.24 (11/12 06:00, 59.11) → 18.51 (13:00, 59.12) → 18.49 (15:00, 57.62) → 18.53 (agora). OI **plano** (~1.08B$) enquanto o preço caiu −8.5% desde 10/12 12:00: shorts novos a substituir longs liquidados (1.41M$ de longs liquidados na hora das 14:00, 521 posições).
- CVD 1h (USD): 14:00 **−11.45M** (venda 22.1M vs compra 10.6M); 15:00 **+6.35M** (compradores absorveram ~55% da saída); 16:00 (parcial) −0.02M. CVD acumulado desde 12:00 de 10/12: −43.7M. Antes da queda: 13:00 −1.26M. O ressalto tem fluxo comprador.
- Liquidações (HL, 24h): 3.09M$, só longs; sem liquidações de shorts. Picos: 06:00 1.36M$ (208) e 14:00 1.41M$ (521).
- Níveis de liquidação projetados (snapshot 16:05:21, mid 58.268; buckets de ~0.233): **shorts** 59.78 (0.6k$), 60.02 (0.1k$), **60.25 (1.26M$)**, 60.48 (0.23M$), **60.72 (8.1M$)**, **60.95 (89.6M$, 106 posições)**, **61.18 (45.7M$)**, **61.41 (27.0M$)**, 61.65 (4.9M$), 62.58 (6.3M$). **Longs** 58.15 (0.63M$), 57.92 (0.11M$), 57.45 (1.7M$), 57.22 (2.1M$), 56.99 (0.7M$), **56.52 (81.6M$, 88 posições)**, 56.05 (10.3M$), 55.35 (9.0M$), 55.12 (10.7M$). Entre 58.4 e 59.6 não há shorts relevantes (ar vazio).
- Order book HL (16:08, 20 níveis por lado, ±0.05%): bids ≈ 1 440 HYPE (~83.8k$) vs asks ≈ 1 522 HYPE (~88.6k$); spread 0.17 bps. Equilibrado e líquido. Lighter listada (marketId 24): mark 58.2399, funding 0.000012, vol 24h 34.3M (unidades da API) vs 300M$ na HL; book 10 níveis: bids ≈ 287 HYPE (~16.7k$) vs asks ≈ 121 HYPE (~7.1k$), spread 1.1 bps. A execução deve ser na HL.
- Evento: não foi pesquisado nenhum evento específico de HYPE nesta validação; risco macro/BTC tratado em "Contexto BTC".

### Contexto BTC (correlação ~0.65 confirmada)
- Correlação de retornos HYPE/BTC (OKX): 1h 24h **0.67**; 1h 7d 0.70; 1h 14d 0.67; 15m 24h 0.64; 15m 2.5d 0.71. Beta de HYPE sobre BTC 0.63–0.85.
- BTC (OKX) ~46 660: RSI 1D 30.0, EMA20 1H 46 847 e EMA50 1H 47 417 por cima; tendência descendente. A queda das 14:30 foi simultânea (BTC vela 15m das 14:30: O 46 510, L 45 875, C 45 916; mínimo de hoje 45 611 na vela 15m das 15:00) e o ressalto de ambos começou às 15:00.
- O short do BTC do Scanner foi invalidado pelo stop: máximo 15m das 15:45 de 47 000.0 na OKX (46 974 na HL), fecho 1h das 15:00 em 46 681. Para o HYPE, um BTC que recupera 47 000 em fecho 1h (acima do pavio das 15:45 e do EMA20 1H) tira o contexto de fraqueza que sustenta o short: **cancelar a ordem pendente**.
- O BTC já ressaltou +2.3% desde o mínimo de hoje (45 611) e o HYPE +2.0% (57.455 → 58.63). Com beta de 0.63–0.85, um BTC acima de 47 000 em fecho 1h empurra o HYPE para o muro de shorts a 60.7–61.4 e acima do stop. Por isso o fecho 1h do BTC acima de 47 000 invalida o plano.

### Cenários
- **Baixista (base):** ressalto até à origem 59.14–59.19 com rejeição; T1 57.60 (topo do piso); perda do piso 57.0–57.2 abre 56.60 (cluster de longs 81.6M$) e o pavio de 05/12 (54.57).
- **Altista (alternativo):** fecho 1h acima de 59.47 (EMA20 1H, máximo das 10:00) e depois de 59.86 (máximo das 04:00) → 60.25–60.56 (EMA20 4H) → varrimento do bloco de shorts 60.72–61.41 (≈170M$), alvo 60.95–61.2 (VWAP desde 10/12, Fib 50% da perna de 09/12). Este cenário bate no stop.
- **Neutro:** consolidação 57.5–58.9 sem tocar 59.10 (a ordem não preenche e caduca).

## 2. Stop 59.75 vs ATR, estrutura e clusters de shorts
- ATR 1H (OKX, Wilder 14, velas fechadas) **0.7194**; ATR 15m 0.4007; ATR 4H 1.98. O Scanner usa 0.67.
- Stop 59.75: 59.10 → risco 0.65 = **0.90×**; 59.15 → 0.60 = 0.83×; 59.20 → 0.55 = 0.76×. **Falha ≥1× ATR 1H em toda a zona.**
- Estrutura: 59.75 fica acima do máximo das 10:00 (59.465) e abaixo do máximo das 04:00 de hoje (59.83 HL 4h; 59.86 OKX 1h): uma subida até 59.85 varre o stop e volta a cair.
- Clusters de shorts: 59.78 e 60.02 quase vazios (<1k$); o primeiro com valor é 60.25 (1.26M$), depois 60.72 (8.1M$) e o muro de 60.95 (89.6M$) + 61.18 (45.7M$) + 61.41 (27.0M$). Não há cluster na zona 59.2–60.2: o stop deve ficar no "ar vazio" por cima da estrutura e abaixo do 60.25. Pôr o stop acima do muro 60.95 implica risco ≥1.8 contra recompensa 1.5 em T1 (R:R <1).
- **Correção: stop 60.00.** Fica 0.14 acima do máximo estrutural (59.86), 0.25 abaixo do primeiro cluster com valor (60.25) e dá risco de 1.11× (59.20) a 1.25× (59.10) do ATR 1H. Aviso: é um número redondo e o 60.25 está perto; o risco de varrimento existe e está incluído na probabilidade.
- Stops alternativos testados: 59.95 cumpre os números (1.04×–1.18× ATR; T1 1.64–1.97) mas deixa só 0.09 acima do máximo estrutural 59.86 e fica a 1.04× do ATR a 59.20, sem margem; 60.10 falha o R:R em 59.10–59.15 (T1 1.40–1.52; T2 2.36–2.53). O 60.00 dá a melhor margem para estrutura e ATR sem perder R:R em toda a zona.

## 3. R:R líquido
Método: comissões ida e volta de 0.07% do preço de entrada (somadas ao risco e subtraídas à recompensa) e 0.10% como sensibilidade. Stop 60.00, T1 57.60, T2 56.60.

### Entrada por toque — verificação a cada 0.01 de 59.00 a 59.25 (valores selecionados)
| Entrada | Risco / ATR 1H | T1 (0.07%) | T2 (0.07%) | T1 (0.10%) | T2 (0.10%) | Resultado |
|---|---|---|---|---|---|---|
| 59.00 | 1.39× | 1.30 | 2.27 | 1.27 | 2.21 | falha |
| 59.08 | 1.28× | 1.496 | 2.54 | 1.45 | 2.47 | falha |
| 59.09 | 1.27× | 1.52 | 2.57 | 1.48 | 2.51 | falha T1 a 0.10% |
| **59.10** | 1.25× | **1.55** | **2.61** | 1.50 | 2.55 | passa (margem mínima) |
| 59.12 | 1.22× | 1.61 | 2.69 | 1.56 | 2.62 | passa |
| **59.15** | 1.18× | **1.69** | **2.81** | 1.64 | 2.74 | passa |
| 59.18 | 1.14× | 1.79 | 2.95 | 1.73 | 2.87 | passa |
| **59.20** | 1.11× | **1.85** | **3.04** | 1.79 | 2.96 | passa |
| 59.25 | 1.04× | 2.03 | 3.30 | 1.97 | 3.20 | passa (fora da zona) |

**Zona válida: 59.10–59.20.** Todos os níveis, de 59.10 a 59.20 de 0.01 em 0.01, cumprem T1 ≥1.50 e T2 ≥2.5 nas duas hipóteses de comissões, com risco ≥1× ATR 1H (1.11×–1.25×). A margem a 59.10 é mínima (T1 1.502 a 0.10%). Abaixo de 59.10 a zona falha (59.00 → 1.30 / 2.27).
- Com o stop antigo 59.75 o R:R é alto (T1 2.11–2.64) mas o stop não cumpre ≥1× ATR, por isso não é válido.
- T2 56.40 (original): R:R 2.75–3.28 nos mesmos níveis (passa), mas fica logo abaixo do cluster de 56.52. T2 56.60 fica acima do rótulo 56.52: é preenchido quando a cascata de longs começa, sem depender da varredura completa.

### Gestão com saída parcial (entrada 59.15, risco 0.85 + comissões = 0.891)
- Stop antes de T1: **−1.0R**.
- T1 (50% a 57.60), depois stop na entrada: **+0.82R**. T1 e T2 (50% a 56.60): **+2.25R**. (Entrada 59.10: +0.75R e +2.08R; entrada 59.20: +0.90R e +2.45R.)
- Taxas históricas (OKX 1H, 500 velas ~21 dias; ordem limite 1.55% acima do fecho de cada vela, válida 24h; stop +1.44%, T1 −2.62%, T2 −4.31% da entrada; mesma vela conta stop primeiro): ordem preenchida em 76% dos casos (83% em regime descendente). Dos preenchidos: T1 antes do stop **40%** (40% e 41% nos filtros de regime descendente e de queda >3% em 12h); T2 depois de T1 62% (n pequeno). Amostra pequena e sobreposta.
- Ponto de equilíbrio com este perfil: probabilidade de T1 de ≈36–40% (T2 depois de T1 a 55%). Com 35% a esperança é ≈ −0.1R (30% → −0.2R; 40% → ≈ +0.05R).

### Entrada por confirmação (fecho 1h abaixo do piso do intervalo, 58.43–58.46, após reteste rejeitado)
- **A confirmação já ocorreu:** a vela 1h das 15:00 (fecho às 16:00) fez máximo 58.629 (reteste acima de 58.46) e fechou em 58.276 (abaixo). Entrada a 58.28; stop acima do máximo do reteste (58.63) e ≥1× ATR → 59.00.
| Entrada / stop | Risco / ATR 1H | T1 57.60 (0.07% / 0.10%) | T2 56.60 (0.07% / 0.10%) | Resultado |
|---|---|---|---|---|
| 58.28 / 59.00 | 1.00× | 0.84 / 0.80 | 2.15 / 2.08 | falha T1 e T2 |
| 58.28 / 59.25 (acima da origem) | 1.35× | 0.63 / 0.60 | 1.62 / 1.58 | falha T1 e T2 |
| 58.40 / 59.12 | 1.00× | 1.00 / 0.95 | 2.31 / 2.24 | falha T1 e T2 |
- Conclusão: **a entrada por confirmação não cumpre T1 ≥1.5 nem T2 ≥2.5**. O T1 57.60 fica a 0.68 da entrada (0.94× ATR 1H) e não pode descer: abaixo está o piso 57.0–57.5. Com T1 em 57.20 daria 1.37 (falha); só com T1 em 57.00 passaria (1.63), isto é, exigindo a rutura do piso. Reteste mais próximo (entrada 58.55–58.60, stop 59.30–59.35, 1.04× ATR): T1 1.15–1.21, T2 2.41–2.48: também falha. Não armar confirmação.

## 4. Alvos contra suportes e clusters
- **T1 57.60**: fica 0.145 acima do mínimo de hoje (57.455) e à altura do fecho da vela 1h das 14:00 (57.618) e da vela 15m das 14:45 (57.618). Antes do cluster de longs de 57.45 (1.7M$) e do piso 57.0–57.2. Válido: preenche antes do suporte.
- **T2 56.60**: acima de 56.52 (81.6M$, o maior cluster de longs; ~15% do OI de um lado, ~0.53B$) e abaixo do piso 57.0–57.2 (rutura necessária). A cascata do 57.45/57.22 (3.8M$) pode acelerar. Válido, com probabilidade menor; se o piso aguentar, só T1.
- Se T1 for atingido (50% fora, stop na entrada), o remanescente fica protegido; um ressalto desde o piso devolve a posição à entrada sem perda (descontadas comissões).

## 5. Probabilidade e convicção
- **Probabilidade de T1 antes do stop, ordem preenchida: 35%.** Convicção: **35%**.
- Pontos a favor: 1W/1D descendentes; quebra de intervalo com volume ~4× a média das nove horas anteriores; zona = origem da queda + Fib 23.6%; preço abaixo de todas as EMAs 1H/4H/1D; funding neutro (sem squeeze de shorts por funding); base de 40% nas simulações.
- Pontos contra: piso 57.0–57.5 testado 5 vezes e a menos de 1% do preço; RSI 1H 34.6 (sobrevenda que favorece o ressalto); fluxo comprador desde as 15:00 (CVD +6.35M); muro de shorts de ~170M$ a 60.72–61.41 como ímã; BTC com beta ~0.7 já a ressaltar; ordem só preenche com +1.5% desde o preço atual; T2 depende da rutura do piso.
- Limiar temporário da equipa 30–35%: **passa no limite**. Conforme a regra, é um reenvio com parâmetros corrigidos (stop e T2), não uma morte da ideia, porque a tese não está errada.
- Para subir: rejeição 15m com pavio superior ≥50% em 59.14–59.19 e CVD 15m negativo. Para cancelar: ver invalidação.

## 6. Trigger completo (checkável)
- **Ativo / direção:** HYPE, SHORT, Hyperliquid (execução). Lighter só para referência.
- **Condição:** ressalto até à origem da queda de hoje (59.14–59.19; Fib 23.6% da perna de 10/12 em 59.14); a ordem limite é preenchida por toque.
- **Entrada:** ordem limite de venda em **59.10–59.20** (não abaixo de 59.10; não a mercado a ~58.3).
- **Stop:** **60.00** (ordem de stop colocada no preenchimento).
- **T1:** **57.60**, saída de **50%**; depois mover o stop para a entrada (preço de entrada).
- **T2:** **56.60**, saída dos 50% restantes.
- **Invalidação:** (a) antes do preenchimento: fecho 1h do HYPE abaixo de 57.20 (piso perdido sem reteste), ou fecho 1h do BTC acima de 47 000, ou fim da janela; (b) depois do preenchimento: negociação a 60.00 (stop). Alerta: fecho 1h do HYPE acima de 59.47 = tese em dúvida (sem novas entradas).
- **Janela (Lisboa = UTC):** de **11/12/2026 16:20** a **12/12/2026 16:00** (cerca de 24h). Depois de 12/12 16:00 sem preenchimento a ordem caduca; se preenchida, a posição segue o stop e os alvos, com reavaliação a 12/12 16:00.
- **Risco/tamanho:** risco fixo por trade; book líquido (±0.05% com ~85k$ por lado), usar ordem limite.
- **Convicção: 35%.**

## Diferenças face ao relatório do Scanner
- Zona de entrada: o Scanner indica 58.90–59.20 no texto; a validação usa 59.10–59.20 (pedido). Entradas abaixo de 59.10 falham o R:R com o stop corrigido.
- ATR 1H: 0.7194 (Wilder 14, OKX) contra 0.67.
- A confirmação (fecho 1h abaixo de ~58.45 após reteste rejeitado) já aconteceu na vela 1h das 15:00 (fecho às 16:00), mas o R:R não a permite.
- Tendência 4H: a descida desde 64.97 (09/12) até 57.455 (hoje 14:30) confirma-se; o volume da vela 1h das 14:00 foi 32.7M$.

## Verificações feitas antes do commit
- R:R recalculado a cada 0.01 em 59.00–59.25, com comissões 0.07% e 0.10%, T2 56.60 e 56.40: todos os níveis de 59.10 a 59.20 cumprem T1 ≥1.5 e T2 ≥2.5; risco ≥1× ATR 1H em toda a zona.
- Janela escrita com horas Lisboa = UTC, sem deslocamentos; velas descritas por hora de abertura e de fecho.
- Ortografia revista (pt-PT). Sem dados pessoais.
