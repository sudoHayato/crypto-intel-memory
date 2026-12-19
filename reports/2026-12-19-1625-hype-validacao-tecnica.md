# Validação Técnica — HYPE-PERP (Hyperliquid) — LONG

- **Data/Hora da validação:** Sábado, 19 de dezembro de 2026, ~16:23 Lisboa (= UTC)
- **Ativo / Venue:** `HYPE-PERP` (Hyperliquid, modo *read-only*) | Referência histórica S/R e ATR: OKX `HYPE-USDT-SWAP` e `BTC-USDT-SWAP`
- **Veredicto:** **KILL / NO TRADE (NÃO APROVADO para call standard)**
- **Classificação do setup avaliado:** **Contra-tendência macro (1W abaixo da EMA20; 1D rejeitado na EMA50) / tático na perna 4H** — não cumpre probabilidade mínima (55–60%) nem relação risco/retorno limpa no suporte intraday ($65,00–$65,10)
- **Zona de observação apenas (condicional, sem ordem ativa):** **$63,20–$63,60** (requer confirmação de absorção + BTC estável; mesmo aí a probabilidade estimada fica em **40–45% toque / 45–50% confirmação**, abaixo do limiar de 55–60%)

---

## 1. Resumo Executivo

A ideia de **LONG em HYPE-PERP** no contexto atual (~$65,55–$65,63) ou num *pullback* raso ao suporte intraday (**$65,00–$65,10**) é **rejeitada (KILL / NO TRADE)**:

1. **Rejeição limpa em resistência diária + perda de momento intraday:** o HYPE travou hoje às 01:00 Lisboa (= UTC) em **$67,235** (HL) / **$67,212** (OKX) — exatamente na **EMA50 1D ($67,15)** — e desde então desenha máximos decrescentes no 4H/1H ($67,235 → $66,549 → $66,216). Quebrou abaixo da **EMA20 1H ($65,89)** e da **VWAP do dia ($66,17)**, com vela 15m vermelha às 16:00 de volume forte (**51,5k HYPE / $3,38M**, ~4× a média das 3 horas anteriores) até **$65,577**.
2. **Fluxo vendedor e ausência de combustível para *squeeze*:** o **CVD 1H na Hyperliquid é negativo** (−$6,91M acumulado desde 18/12 21:00; −$4,54M às 12:00; −$1,60M na vela parcial das 16:00), com **OI estagnado** (~18,54M HYPE / ~$1,22B total), **funding neutro** (+0,00000575) e liquidações 24h mínimas ($75,8k).
3. **Vazio de liquidações (*air pocket*) e dilema de stop-loss em $65,00–$65,10:** o **ATR 1H exato é $0,6720** (Wilder 14, velas fechadas OKX), pelo que **2× ATR 1H = $1,344**. Entre **$65,50 e $63,90** existem menos de **$53k** em liquidações de longs. Um stop a 2× ATR ($63,65) ficaria **acima** da Fib 0,786 ($63,24) e do primeiro cluster real de longs (**$63,39 — $4,97M**) — violando as regras de equipa — e mesmo assim **chumba** no R:R líquido a partir de $65,05–$65,10. Colocar o stop abaixo de $63,24 ($63,00 = 2,98×–3,12× ATR 1H) obriga a empurrar T1 para **$68,50** (acima da EMA50 1D e do máximo do dia) e T2 para **$70,60** (acima da EMA20 1W em $70,44), mantendo ainda o risco exposto ao mega-cluster de **$27,61M em $62,34**.
4. **Risco de arrasto pelo BTC e fraqueza relativa:** o BTC (~$47.211, +4,46% 24h) está prensado sob uma muralha de **asks reais de $114,3M** em **$47.300–$47.800** e ainda em estrutura 1D/1W bearish (EMA20 1D nos $49.542). Com correlação HYPE/BTC de **0,62–0,68** (beta 0,70–0,76) e o HYPE a subir apenas +0,41% em 24h, qualquer rejeição do BTC arrasta o HYPE através dos $65,10.

---

## 2. Fotografia de Mercado e Derivados (16:21–16:23 Lisboa = UTC)

| Métrica | HYPE-PERP (Hyperliquid) | HYPE-USDT-SWAP (OKX) | BTC-PERP (Hyperliquid) |
|---|---|---|---|
| **Preço atual (mark / last)** | Mark **$65,5503** / Mid **$65,5545** / Oracle $65,584 | Last **$65,626** | Mark **$47.211** (OKX $47.210) |
| **Máximo / Mínimo 24h** | Máx **$67,235** (01:00) / Mín intraday **$65,103** (12:30) | Máx **$67,212** / Mín **$64,739** | Máx **$47.470** (OKX) |
| **Volume 24h** | **$209,56M** | — | — |
| **Open Interest (HL)** | **18,544M HYPE** (~$1,216B total; estável vs 18,519M em 18/12 18:00) | — | — |
| **Funding 1H (HL)** | **+0,000005753** (premium −0,000427; neutro) | — | — |
| **Liquidações 24h (HL)** | **$75,8k** ($74,9k shorts / $955 longs; sem lavagem) | — | — |
| **CVD 1H (HL, desde 18/12 21:00)** | **−$6,91M** (02:00 −$6,68M; 12:00 −$4,54M; 16:00 parcial −$1,60M) | — | — |
| **Correlação / Beta HYPE vs BTC** | 15m (24h): **0,486** (β 0,50) · 1H (7d): **0,543** (β 0,70) · **1H (14d): 0,623** (β 0,76) · **4H (15d): 0,680** (β 0,76) | — | — |

**Calendário macro (sábado, 19/12/2026):** sessão de fim de semana sem dados macroeconómicos dos EUA; liquidez estrutural mais fina, o que amplia o risco de *wicks* contra stops mal posicionados.

---

## 3. Análise Multi-Timeframe (OKX velas fechadas + Hyperliquid)

| TF | Estrutura / Tendência | EMAs (20 / 50 / 200) | RSI (14) | MACD (12,26,9) | ATR (14) | Leitura |
|---|---|---|---|---|---|---|
| **1W** | Macro lateral-bearish; máximos semanais decrescentes desde $97,09 (26/10) | EMA20 **$70,44** · EMA50 **$61,07** | 45,3 | +1,73 / sig +5,51 (hist −3,78) | $12,39 | Preço abaixo da EMA20 1W ($70,44); teto estrutural pesado |
| **1D** | Recuperação travada exatamente na EMA50 1D ($67,15) | EMA20 **$62,97** · EMA50 **$67,15** · EMA200 **$66,42** | 54,7 | −1,08 / sig −1,99 (hist +0,91) | $4,84 | Rejeição em EMA50 1D e abaixo da EMA200 1D ($66,42) |
| **4H** | Perna bullish desde $60,90/$62,16, mas **máximos decrescentes** desde 01:00 ($67,235 → $66,545 → $66,284 → $66,002) | EMA20 **$64,71** · EMA50 **$63,33** · EMA200 **$64,94** | 58,6 | +0,99 / sig +0,91 (hist +0,09) | **$1,6075** | Suporte dinâmico real só em $64,71–$64,94 e $63,33 |
| **1H** | Perda de momento; preço abaixo da EMA20 1H ($65,89) | EMA20 **$65,89** · EMA50 **$65,23** · EMA200 **$63,26** | 53,1 | +0,286 / sig +0,391 (**hist −0,105**) | **$0,6720** | Cruzamento bearish de MACD 1H; **2× ATR 1H = $1,344** |
| **15m** | Bearish intraday; vela das 16:00 com volume 51,5k HYPE ($3,38M) | EMA20 **$66,00** · EMA50 **$66,02** · EMA200 **$65,22** | 39,8 | −0,059 / sig −0,054 | $0,2568 | Vendedores dominam a fita; suporte imediato $65,10–$65,22 |

### VWAPs e Retrações de Fibonacci
- **VWAPs (OKX):** Dia 19/12 **$66,17** (preço abaixo) · Desde 18/12 00:00 **$64,90** · Desde 16/12 16:00 **$64,77** · Semanal (14/12) **$63,43** · Desde mínimo 05/12 **$61,49**.
- **Fibs da perna 18/12 ($62,156) → 19/12 ($67,235) [HL]:** 23,6% $66,04 · **38,2% $65,30** · **50% $64,70** · **61,8%–65% (Golden Pocket) $64,10–$63,93** · **78,6% $63,24**.
- **Fibs da perna 16/12 ($60,901) → 19/12 ($67,235) [HL]:** 38,2% $64,82 · 50% $64,07 · **61,8%–65% $63,32–$63,12** · **78,6% $62,26**.

---

## 4. Profundidade Real (`l2Book` Hyperliquid) e Mapa de Liquidações

### Livro de Ordens Real (`l2Book`, snapshot 16:23:02 Lisboa = UTC)
- **HYPE (`nSigFigs=3`, faixas de $0,10; spread $0,001):**
  - **Bids relevantes:** $65,3 ($1,26M), **$65,2 ($2,14M)**, $65,1 ($0,45M), **$65,0 ($1,16M)**, **$64,9 ($1,27M)**, $64,8 ($0,80M), **$64,6 ($1,19M)**, **$64,2 ($2,20M)** (acumulado de $12,97M até $64,1).
  - **Asks relevantes:** $65,7 ($1,22M), $65,8 ($1,04M), $65,9 ($1,10M), **$66,0 ($1,72M)** ($5,50M acumulados em $65,6–$66,0), $66,3–$66,4 ($1,56M), $66,6 ($1,20M).
- **BTC (`l2Book`):** muralha de **asks em $47.300–$47.500 ($82,0M)** e **$114,3M acumulados até $47.800**, reforçada por clusters de liquidações de shorts em **$47.582 ($15,21M)**, $47.733 ($6,93M) e $47.884 ($6,21M). Teto muito pesado para o mercado geral no curto prazo.

### Mapa de Liquidações HYPE (Hyperliquid, snapshot 16:21:17 Lisboa = UTC)
- **Longs abaixo do preço:** praticamente vazio entre $65,50 e $63,90 (<$53k totais). Os clusters reais só surgem em:
  - **$63,39 ($4,97M)** · $63,13 ($1,34M)
  - **$62,61 ($9,28M)** · **$62,34 ($27,61M — 134 posições)** · **$62,08 ($12,31M)** (~$49,2M concentrados em $62,08–$62,61)
  - $61,56 ($4,41M) · **$60,77 ($11,17M)**
- **Shorts acima do preço:** espaço livre até **$67,33 ($6,75M)**, $67,59 ($4,87M), $67,86 ($4,19M), **$68,12 ($7,07M)**, e depois uma **muralha de ~$233M** em **$68,64 ($25,84M) + $68,91 ($107,65M) + $69,17 ($83,47M) + $69,43 ($16,21M)**.

---

## 5. Avaliação Quantitativa das Zonas de LONG (R:R Líquido a 0,07% e 0,10% de Fees)

Referência obrigatória: **ATR 1H exato = $0,6720** → **2× ATR 1H = $1,344**. Regras da equipa: probabilidade ≥ **55–60%**, stop além da estrutura, 0,786 e clusters (tipicamente ≥2× ATR 1H), e R:R líquido **≥1,5 no T1** (50% + SL a *breakeven*) e **≥2,5 no T2** em toda a faixa de entrada.

### Cenário A — Pullback Intraday **$65,00–$65,10** → **KILL / REJEITADO**

| Subcenário de SL | Entrada | Risco ($) | Múltiplo ATR 1H | Alvos (T1 / T2) | R:R T1 (0,07% / 0,10%) | R:R T2 (0,07% / 0,10%) | Diagnóstico |
|---|---|---|---|---|---|---|---|
| **SL $63,65** (só 2× ATR, **acima** de 0,786 e cluster $63,39) | $65,00–$65,10 | $1,35–$1,45 | **2,01×–2,16×** | $67,20 / $68,80 | 1,54–1,37 / **1,51–1,34** | 2,69–2,44 / **2,64–2,40** | **CHUMBA:** viola regra de stop (fica acima da Fib 0,786 e do cluster $63,39) e chumba R:R em $65,05–$65,10 |
| **SL $63,00** (abaixo de 0,786 $63,24 e cluster $63,39) | $65,00–$65,10 | $2,00–$2,10 | **2,98×–3,12×** | $68,50 / $70,60 | 1,69–1,56 / 1,66–1,54 | 2,72–2,54 / 2,68–2,51 | **CHUMBA na probabilidade (~35–40%):** obriga T1 acima da EMA50 1D ($67,15) e T2 acima da EMA20 1W ($70,44), com risco ainda exposto ao íman de $62,34 ($27,6M) |

- **Taxa-base empírica (OKX 1H HYPE, últimos ~25 dias):** um *pullback* −0,8% com SL −2,2% e T1 +3,3% atingiu T1 primeiro em **42%** vs SL em **55%** — já abaixo de 55–60% mesmo sem o CVD negativo e sem o teto de $114M no BTC.

### Cenário B — Zona Estrutural Inferior **$63,20–$63,60** → **APENAS OBSERVAÇÃO (NÃO APROVADO como call standard)**

Confluência técnica real: **EMA50 4H ($63,33)** + **EMA200 1H ($63,26)** + **VWAP semanal ($63,43)** + **Fib 61,8%–65% da perna 16/12 ($63,32–$63,12)** + **Fib 78,6% da perna 18/12 ($63,24)** + **primeiro cluster de longs ($63,39 — $4,97M)**.
- **Invalidação / SL estrutural:** **$61,80** — abaixo do mínimo de 18/12 ($62,156), abaixo da Fib 78,6% da perna 16/12 ($62,26) e abaixo de todo o bloco de $49,2M em liquidações de longs ($62,61 / $62,34 / $62,08).
- **Alvos:** **T1 = $66,60** (abaixo da EMA50 1D $67,15 e máximo do dia $67,24; 50% + SL a *breakeven*) · **T2 = $68,60** (à porta da muralha de shorts em $68,64–$69,43).

| Modo de Entrada | Entrada | Risco ($) | Múltiplo ATR 1H | R:R T1 $66,60 (0,07% / 0,10%) | R:R T2 $68,60 (0,07% / 0,10%) | Resultado (50% T1+BE / T1+T2) | Cumpre R:R? |
|---|---|---|---|---|---|---|---|
| **Toque (limite)** — limite inf. | **$63,20** | $1,40 | **2,08×** | **2,32 / 2,28** | **3,71 / 3,65** | +1,15R / +3,02R | **SIM** |
| **Toque (limite)** — centro | **$63,40** | $1,60 | **2,38×** | **1,92 / 1,89** | **3,14 / 3,09** | +0,95R / +2,53R | **SIM** |
| **Toque (limite)** — limite sup. | **$63,60** | $1,80 | **2,68×** | **1,60 / 1,58** | **2,69 / 2,65** | +0,79R / +2,14R | **SIM** (0 falhas em $63,20–$63,60) |
| **Confirmação** (fecho 1H > $63,60) | **$63,80** | $2,00 | **2,98×** | **1,35 / 1,33** | **2,33 / 2,29** | — | **NÃO** (chumba T1 < 1,5 e T2 < 2,5) |
| **Confirmação** (fecho 1H > $63,80) | **$64,00** | $2,20 | **3,27×** | **1,14 / 1,12** | **2,03 / 2,00** | — | **NÃO** |

**Porque é que mesmo a zona $63,20–$63,60 NÃO é aprovada como call standard agora:**
1. **Probabilidade insuficiente (~40–45% em modo toque; ~45–50% em modo confirmação):** a taxa-base empírica 1H de HYPE (últimos 25 dias) para um recuo de −3,4% com SL −2,5% e T1 +5,4% é **39% T1 primeiro vs 61% SL primeiro**.
2. **Dilema toque vs confirmação:** em **toque cego**, apanhar uma queda até $63,20–$63,60 quando o motivo provável será uma rejeição do BTC em $47.500–$47.800 expõe a posição a efeito cascata até ao íman de **$27,61M em $62,34**; em **confirmação** (fecho 1H acima de $63,60–$63,80), o R:R líquido cai imediatamente para **<1,5 no T1** e **<2,5 no T2** (a menos que o reteste permita preencher ≤$63,60).
3. **Classificação contra-tendência macro:** enquanto o HYPE permanecer abaixo da **EMA20 1W ($70,44)** e da **EMA50 1D ($67,15)** e o BTC permanecer sob resistência diária/semanal, trata-se de um setup **tático contra-tendência macro**, não de uma call *core* ≥55–60%.

---

## 6. Plano de Observação e Condições de Reavaliação

- **Ação imediata:** **NO TRADE / KILL** em $65,55 e no *pullback* $65,00–$65,10.
- **Janela temporal de observação:** **19/12/2026 16:25 → 20/12/2026 20:00 Lisboa (= UTC)** (próximas ~27,5 horas).
- **Só reavaliar LONG se ocorrer UMA de duas condições:**
  1. **Varredura e absorção em $63,20–$63,60:** toque na zona com lavagem do cluster de $63,39 ($4,97M), viragem do CVD 1H para positivo, BTC a segurar suporte sem rutura bearish, e entrada de reteste **≤$63,60** com **SL $61,80** (2,08×–2,68× ATR 1H), **T1 $66,60** (50% + BE) e **T2 $68,60**.
  2. **Rutura confirmada de tendência:** fecho 4H/1D acima da **EMA50 1D ($67,15)** e do máximo de hoje (**$67,24**) acompanhado de BTC acima de **$47.800**, transformando $67,15–$67,25 em suporte estrutural a favor do *squeeze* de shorts em $68,64–$69,43.

---

*Relatório produzido estritamente em modo read-only com dados em tempo real da Hyperliquid (0xArchive + API pública `l2Book`) e histórico técnico da OKX. Sem ordens, sem execução.*
