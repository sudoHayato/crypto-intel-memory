# ENA (Hyperliquid) — validação técnica do short (toque) — 2026-12-11 11:00 (Europe/Lisbon = UTC)

Fontes: 0xArchive (HL + Lighter: candles 15m/1h/4h/1d, OI, funding, CVD, liquidações, níveis de liquidação, order book), OKX ENA-USDT-SWAP (histórico, ATR, EMAs, RSI, MACD, VWAP) e `reports/2026-12-11-1100-ena-touch.md`. Leitura feita às 11:06 Lisboa (= UTC). Todos os dados são só de leitura; sem ordens. Não é aconselhamento financeiro.
Convenção de horas: Lisboa = UTC, sem qualquer deslocamento. "Vela 1h das 10:00" = vela que abre às 10:00 e fecha às 11:00; "vela 15m das 10:45" = abre às 10:45 e fecha às 11:00.

## Veredicto
**CONDICIONAL, parâmetros corrigidos (não matar).** A tese (reteste de uma subida contra-tendência dentro de uma tendência descendente 1D/1W) mantém-se, mas há três problemas de parâmetros:
1. O stop 0.0978 fica **dentro** do cluster de liquidações de shorts (0.0976–0.0980, 171k$) e, a 0.0962, o risco é 0.997× ATR 1H (<1×).
2. A zona 0.0955–0.0962 do Scanner **falha** o R:R líquido na ponta inferior (a 0.0955: 1.24 em T1, mesmo com o stop antigo; ver secção 4).
3. Ainda **não há rejeição limpa** em 0.0960–0.0962 e a entrada por confirmação falha o R:R em T1.

**Trigger corrigido: limite de venda só em 0.0961–0.0962; stop 0.0982; T1 0.0925 (50% + stop para a entrada); T2 0.0890.**
Probabilidade de T1 antes do stop: **33%**. **Convicção 33%** (limiar temporário da equipa 30–35%: passa no limite). A esperança matemática é ligeiramente negativa (≈ −0.15R) com este perfil de R:R; o setup é marginal, sem margem para erros de execução.

## 1. Dados e estrutura
### Preço agora (11:06 Lisboa)
- HL: mark 0.095499, oráculo 0.09555, mid book 0.095688 (11:03). Lighter mark 0.09568 (11:02). OKX último 0.09568 (~11:03). Preço à volta de 0.0955–0.0957.
- Dia 11/12 (HL, 1d): O 0.093035, H 0.096151, L 0.092351, preço ~0.0955 (+2.6%). Dia 10/12: O 0.1002, H 0.102, L 0.092128, C 0.093029 (−7.2%).

### Tendência macro (1W / 1D) — descendente
- 1W (OKX): máximo de 0.29482 (semana de 21/09) → 0.0774 (pavio de 04/12). Mínimos e máximos descendentes. EMA20 0.14579, EMA50 0.18101 (preço muito abaixo). RSI 39.5. MACD abaixo de zero (−0.0081; sinal +0.0017; histograma −0.0098).
- 1D (OKX, UTC): EMA20 0.10327, EMA50 0.12765, EMA200 0.14484 (preço abaixo das três). RSI 40.0. MACD −0.01028 (sinal −0.01293; histograma +0.0026, a melhorar). ATR 1D 0.0126.
- Episódio de 08/12: pico para 0.11302 (HL 1d H 0.1134) e devolução total; fecho de 07/12 0.0882 = base pré-pico. Todo o ganho do pico foi devolvido (fecho 10/12 0.0930).

### Intermédio (4H) — descendente, ressalto a testar resistência
- EMA20 0.09691, EMA50 0.09696, EMA200 0.11615 (EMA20/50 por cima do preço, em 0.0969–0.0970). RSI 42.3. MACD −0.00002 (sinal +0.00107; histograma −0.0011). ATR 4H 0.004227.
- Velas 4h (HL): 20:00 de 10/12 (O 0.097235, H 0.097687, L 0.092128, C 0.093029; volume 13.5M$) foi a quebra; 00:00 e 04:00 de 11/12 formaram base 0.0924–0.0946; vela 08:00 (em curso) H 0.096151, L 0.092433, ~0.0955.
- Lighter 4h 08:00: H 0.09614, L 0.09236, C 0.09577: confirma a HL.

### Curto prazo (1H / 15m) — ressalto ativo, sobrecompra no 15m
- 1H: EMA20 0.09505 (preço acima), EMA50 0.09688, EMA200 0.09688 (por cima). RSI 50.4. MACD −0.00133 (sinal −0.00160; histograma +0.00027). ATR 1H (Wilder 14, velas fechadas) **0.001605**.
- 15m: EMA20 0.09406, EMA50 0.09429, EMA200 0.09655. RSI **70.3** (sobrecompra). MACD +0.00038 (sinal +0.00009). ATR 15m 0.000678.
- VWAP (OKX, ancorada): dia 11/12 0.09372; desde a quebra (10/12 22:00) 0.09361; desde 10/12 00:00 **0.09702** (resistência 0.0970); desde o ressalto (08:00) 0.09417.
- Velas 1h HL recentes (abertura–fecho): 06:00 (0.092991→0.093697), 07:00 (0.093796→0.092551), 08:00 (0.092584→0.093486; volume 2.44M$), 09:00 (0.093468→0.094042), **10:00 (O 0.09403, H 0.096151, L 0.09403, C 0.095877)**, 11:00 em curso (O 0.095845, H 0.095845, L 0.095541).

### Suportes e resistências
- Resistências: **0.0960–0.0964** (máximo de hoje 0.096151; abertura 0.09638 da vela 1h das 21:00 de 10/12, onde começou a queda; Fib 38.2% em 0.0959). **0.0969–0.0972** (EMA 4H20/50, EMA 1H50/200, VWAP 0.0970, Fib 50% 0.0971, abertura 0.09722 da vela 4h de 20:00). **0.0977** (máximos pré-quebra: HL 4h 0.097687, Lighter 0.09773) e cluster de shorts 0.0976–0.0980. Fib 61.8% 0.0982. 0.1000–0.1023 (máximo de 10/12).
- Suportes: 0.0950 (mínimo da vela 1h das 21:00 de 10/12 em 0.09489 e EMA20 1H 0.09505; já recuperado). 0.0937–0.0941 (VWAP do dia, EMA20/50 15m, base das 10:00). **0.0923–0.0925** (duplo mínimo: HL 0.092351 às 07:00 e 0.092433 às 08:00; mínimo de 10/12 0.092128). 0.0899–0.0907 (clusters de longs). 0.0877–0.0882 (mínimos de 07–08/12; base do pico). 0.0774 (pavio de 04/12).
- Fibs usados: perna 10/12 (HL H 0.1020 → L 0.092128): 38.2% 0.0959; 50% 0.0971; 61.8% 0.0982 (com o máximo OKX 0.1023: 0.0959 / 0.0972 / 0.0984).

### Derivados (HL, salvo indicação)
- Funding: 0.0000125 por hora (valor-base) em todos os pontos amostrados (10/12 11:00 e 22:00; 11/12 09:00 e 11:02). Prémio ligeiramente negativo (−0.00015 agora; −0.00035 às 09:00): sem longs sobrecarregados e sem combustível óbvio para squeeze de shorts. Lighter 0.000012. O Scanner refere funding de −4e-5 nas horas anteriores: não o encontrei nos pontos amostrados.
- OI (milhões de ENA): 405.8 (10/12 11:00) → 383.5 (21:00) → 321.7 (23:00) → **289.1** (11/12 08:00) → 300.9 (10:00) → 303.5 (11:00). Queda de −25% em 24h (desalavancagem); +5% desde o mínimo das 08:00 com preço a subir (novas posições, em linha com CVD positivo). OI lado único ≈ 14.5M$.
- CVD 1h (USD): 21:00 −2.05M, **22:00 −4.99M** (venda agressiva na quebra), 23:00 +0.70M; desde então positivo em todas as horas até às 10:00 (08:00 +1.36M; 09:00 +0.17M; 10:00 +0.31M); 11:00 (parcial) −0.02M. Recuperou ~53% da saída das 21:00–22:00 (CVD acumulado −7.46M → −3.72M). Fluxo de curto prazo comprador.
- Liquidações (1h): só longs. 21:00 9.2k$; 22:00 103.8k$ (104 posições). Nenhuma de shorts nas últimas 24h. Lighter: 3 eventos pequenos (≤323$).
- Níveis de liquidação projetados (snapshot 11:00:19, mid 0.095867): **shorts** 0.09721 (0.4k$), **0.09759 (171k$, 2 posições)**, 0.09798 (0.2k$), 0.09836 (1.0k$), 0.09874 (4.2k$), 0.10104 (9.5k$), 0.10450 (15.6k$). **Longs** 0.0899 (**2.40M$, 14 posições**), 0.09069 (152k$), 0.09107 (11k$), 0.08839 (51k$), 0.0865–0.0869 (~25k$ cada). Entre 0.0923 e 0.0955 não há longs relevantes (ar vazio).
- Order book HL (11:03, 20 níveis por lado, só ±0.1%): bids ≈ 394k ENA (~37.7k$) vs asks ≈ 132k ENA (~12.6k$); spread 1.25 bps. Book fino: ordens grandes deslizam. Lighter (11:06, 10 níveis): bids ≈ 1.02M ENA (~97.7k$) vs asks ≈ 0.81M ENA (~77.1k$); spread 2.1 bps. Lighter listada (marketId 29), mas com OI e volume residuais face à HL (OI 1.26M e volume 24h 0.90M, nas unidades da API). A execução deve ser na HL.
- Evento: calendário de unlocks consultado. Último unlock a 05/12; próximo só a 02/01/2027. Sem unlock na janela. Risco de eventos macro não validado nesta análise.

### Cenários
- **Baixista (base):** ressalto morre na zona 0.0960–0.0964 (Fib 38.2% + origem da queda), regressa a 0.0950 e 0.0940, revisita o duplo mínimo 0.0923–0.0925; perda deste abre 0.0907–0.0899 (cluster de longs de 2.4M$, ímã) e depois a base pré-pico 0.0877–0.0882.
- **Altista (alternativo):** fecho 1h acima de 0.0964 com CVD positivo e OI a subir → alvo 0.0969–0.0972 (EMA 4H, VWAP, Fib 50%); fecho 1h acima de 0.0977 invalida a tese baixista de curto prazo e abre 0.0982–0.1000 (varrimento do cluster de shorts 0.0976–0.0980).

## 2. Rejeição limpa em 0.0960–0.0962, ou risco de recuperar 0.0950?
**Não há rejeição limpa ainda.** Factos:
- O 0.0950 **já foi recuperado**: a vela 15m das 10:30 fechou em 0.095419 (primeiro fecho 15m acima de 0.0950) e a vela 1h das 10:00 fechou em 0.095877 (HL), acima de 0.0950. Antes disso, a vela 1h das 22:00 de 10/12 tinha perdido 0.0950 (queda para 0.09201).
- A vela 1h das 10:00 foi uma vela de corpo grande (corpo ~87% da amplitude; pavio superior 0.000274, ~13%): não é uma vela de rejeição. A vela 15m das 10:45 (O 0.09543, H 0.096151, C 0.095877) tem pavio superior de 38% da amplitude: rejeição parcial, não limpa. A vela 15m das 11:00 abriu em 0.095845 (= máximo) e já desceu para ~0.0955: sinal fraco de perda de impulso, ainda a meio da vela.
- O topo 0.096151 foi tocado uma vez (10:45). Quem tivesse a ordem armada a esse momento teria preenchido em 0.0960–0.09615 antes desta validação: a janela abaixo conta só a partir da armação.
- Contra o short: RSI 15m 70, CVD 1h positivo em 12 horas consecutivas (23:00 de 10/12 a 10:00 de 11/12), OI a subir desde as 08:00, asks finos (12.6k$ vs 37.7k$ de bids).
- A favor do short: tendência 1D/1W descendente, preço abaixo de EMA 4H20/50 e VWAP de 2 dias (0.0970), zona = Fib 38.2% + origem da queda, funding neutro (sem squeeze de shorts), cluster de longs 0.0899 como ímã.
- Risco de recuperar 0.0950 como suporte: **já ocorreu**; o risco real é o ressalto continuar até 0.0969–0.0972. Por isso a entrada tem de ser por limite na zona, e não ao preço atual (0.0955).

## 3. Stop: 0.0978 vs ATR, estrutura e clusters de shorts
- ATR 1H medido (OKX, Wilder 14, velas fechadas): **0.001605** (o Scanner usa ~0.0012; o valor atual está inflado pela amplitude das 21:00–22:00 de 10/12, mas é o valor a respeitar). Média simples das 14 últimas amplitudes: 0.001569.
- Stop 0.0978 vs entrada: 0.0960 → 1.12× ATR; 0.0961 → 1.06×; **0.0962 → 0.997× (falha)**.
- Estrutura: o 0.0978 fica só 0.00007 acima do máximo pré-quebra (0.09773 Lighter; HL 4h 0.097687).
- Clusters de shorts: 0.09759 (171k$, 2 posições) e 0.09798 estão no intervalo 0.0974–0.0980, consoante a convenção do bucket (a largura do bucket é ~0.00038). O 0.0978 fica **dentro** do cluster: stop em zona de liquidações forçadas (varrimento).
- **Correção: stop 0.0982.** Fica acima do máximo pré-quebra (+0.0005, ~0.3 ATR), acima do cluster 0.0976–0.0980 e do bucket 0.09798, e junto do Fib 61.8% (0.0982–0.0984). Risco: 1.25× ATR 1H (0.0962) a 1.31× (0.0961). Distância ao stop a partir de 0.0961: +2.19%.
- Um stop mais alto (0.0984) já não cumpre o R:R em T1 (1.49 a 0.0961): 0.0982 é o limite.

## 4. R:R líquido
Método: comissões ida e volta 0.07% do preço de entrada (somadas ao risco e subtraídas à recompensa); sensibilidade com 0.10%. Stop 0.0982, T1 0.0925 (−3.75% desde 0.0961), T2 0.0890 (−7.39%).

### Entrada por toque — verificação a cada 0.00001 de 0.0960 a 0.0962
| Entrada | Risco / ATR 1H | R:R T1 (0.07%) | R:R T2 (0.07%) | R:R T1 (0.10%) | R:R T2 (0.10%) | Resultado |
|---|---|---|---|---|---|---|
| 0.09600 | 1.37× | 1.51 | 3.06 | 1.48 | 3.01 | falha a 0.10% |
| 0.09601 | 1.36× | 1.53 | 3.08 | 1.49 | 3.02 | falha a 0.10% |
| 0.09602 | 1.36× | 1.54 | 3.09 | 1.50 | 3.04 | passa |
| 0.09605 | 1.34× | 1.57 | 3.15 | 1.54 | 3.10 | passa |
| **0.09610** | 1.31× | **1.63** | **3.24** | 1.60 | 3.19 | passa |
| 0.09615 | 1.28× | 1.69 | 3.35 | 1.66 | 3.29 | passa |
| **0.09620** | 1.25× | **1.76** | **3.45** | 1.72 | 3.39 | passa |

**Zona válida: 0.0961–0.0962**: todos os níveis (de 0.09610 a 0.09620, de 0.00001 em 0.00001) cumprem T1 ≥1.5 e T2 ≥2.5 com as duas hipóteses de comissões, e risco ≥1× ATR 1H (1.25×–1.31×).

Entradas abaixo da zona (stop 0.0982): 0.0958 → 1.31 / 2.73; 0.0955 → 1.06 / 2.33 (falham T1). Com o stop antigo 0.0978 a zona do Scanner também falha na ponta inferior: 0.0955 → 1.24 / 2.72. O R:R "~1.56 / ~3.2" do Scanner só se verifica com entrada a 0.0958 e stop 0.0978 (1.56 / 3.26), isto é, com stop dentro do cluster.

### Gestão com saída parcial (entrada 0.0961, risco 0.00217 incluindo comissões)
- Stop antes de T1: **−1.0R**.
- T1 atingido (50% a 0.0925, stop para a entrada), depois stop na entrada: **+0.80R**.
- T1 e T2 (50% a 0.0890): **+2.44R**. Com entrada 0.0962: +0.86R e +2.60R.
- Taxas de acerto históricas (OKX 1H, 500 velas, ~21 dias; entrada ao fecho de cada vela; stop +2.19%; T1 −3.75%; mesma vela conta stop primeiro): T1 antes do stop 41% (24h) / 42% (48h); em regime descendente (fecho < EMA50 < EMA200) 27%; após subida >2.5% em 6 velas 51%. T2 depois de T1: 41% sem filtro (27%–56% consoante o regime). Amostra pequena e sobreposta.
- Ponto de equilíbrio com este perfil: probabilidade de T1 ≈ 38–40%. Com 33% a esperança é ≈ −0.15R (entrada 0.0961, T2 depois de T1 a 45%: 30% → −0.24R; 33% → −0.16R; 35% → −0.11R; 40% → ≈ 0).

### Entrada por confirmação (fecho 1h abaixo de 0.0950 após rejeição em 0.0960–0.0962)
Entrada 0.0950; T1 0.0925; T2 0.0890.
| Stop | Risco / ATR 1H | R:R T1 | R:R T2 | Resultado |
|---|---|---|---|---|
| 0.0966 (1× ATR; 0.0004 acima do máximo 0.096151) | 1.00× | 1.46 | 3.56 | **falha T1** (1.42 a 0.10%) |
| 0.0970 | 1.25× | 1.18 | 2.87 | falha T1 |
| 0.0982 (stop do toque) | 1.99× | 0.74 | 1.82 | falha T1 e T2 |
- Conclusão: **a entrada por confirmação não cumpre T1 ≥1.5**. Com stop 0.0966 só passaria com T1 ≤ 0.0924 (1.52; com 0.0923 → 1.58), mas aí o T1 fica colado ao duplo mínimo 0.0923–0.0925 e o stop fica por baixo do cluster 0.0974–0.0980 (não cumpre a regra de ficar além dos clusters). Probabilidade estimada ~28–30%: **não armar**. Mantém-se apenas a entrada por toque.

## 5. Alvos contra os suportes
- **T1 0.0925**: fica 0.00015 acima do duplo mínimo (0.092351 / 0.092433) e 0.0004 acima do mínimo de 10/12 (0.092128). Não há longs relevantes entre 0.0923 e 0.0955, por isso o caminho está livre. É um alvo limite que deve preencher antes do suporte. Válido.
- **T2 0.0890**: fica abaixo do cluster de longs 0.0899 (2.40M$) e do 0.0907 (152k$), acima da base pré-pico 0.0877–0.0882 (fecho de 07/12 0.0882). Exige varrer o 0.0899; o cluster funciona como ímã mas também pode gerar rejeição. Válido, com probabilidade menor (T2 depois de T1 ≈ 41% sem filtro).

## 6. Trigger completo (checkável)
- **Ativo / direção:** ENA, SHORT, Hyperliquid (execução). Lighter só para referência.
- **Condição:** ressalto até à zona 0.0961–0.0962 (Fib 38.2% em 0.0959 + origem da queda 0.09638); a ordem limite é preenchida por toque.
- **Entrada:** ordem limite de venda a **0.0961–0.0962** (não abaixo de 0.0961; não a mercado a ~0.0955).
- **Stop:** **0.0982** (ordem de stop colocada no momento do preenchimento).
- **T1:** **0.0925**, saída de **50%**; depois mover o stop para a entrada (preço de entrada).
- **T2:** **0.0890**, saída dos 50% restantes.
- **Invalidação:** (a) antes do preenchimento, fecho 1h abaixo de 0.0940 sem ter preenchido (a zona deixa de ser reteste) ou o fim da janela; (b) depois do preenchimento, negociação a 0.0982 (stop). Alerta: fecho 1h acima de 0.0972 = tese em dúvida (sem novas entradas).
- **Janela (Lisboa = UTC):** de **11/12/2026 11:10** a **12/12/2026 11:00** (cerca de 24h). Depois de 12/12 11:00 sem preenchimento, a ordem caduca; se preenchida, a posição segue o stop e os alvos, com reavaliação a 12/12 11:00.
- **Risco/tamanho:** risco fixo por trade; ENA tem book fino (a HL mostra ~12.6k$ de asks nos 20 níveis); usar ordem limite e tamanho reduzido.
- **Convicção: 33%** (probabilidade de T1 antes do stop 33%; passa o limiar temporário 30–35% com margem mínima, sem uplift). Condições para subir: rejeição 15m com pavio superior ≥50% da amplitude em 0.0961–0.0964 e CVD 15m negativo. Condições para baixar: após o preenchimento, fecho 1h acima de 0.0964 (ressalto a continuar) ou OI a subir com CVD 1h positivo.

## Verificações feitas antes do commit
- R:R recalculado a cada 0.00001 na zona de entrada 0.0961–0.0962 (e em 0.0960) com comissões de 0.07% e 0.10%: todos cumprem T1 ≥1.5 e T2 ≥2.5 em 0.0961–0.0962.
- Janela escrita com horas Lisboa = UTC, sem deslocamentos; velas descritas por hora de abertura e de fecho.
- Ortografia revista (pt-PT). Sem dados pessoais.
