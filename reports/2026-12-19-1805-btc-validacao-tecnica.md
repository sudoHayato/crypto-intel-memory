# Validação Técnica — BTC-PERP (Hyperliquid) — Pullback Condicional LONG

- **Data/Hora da validação:** Sábado, 19 de dezembro de 2026, ~18:04 Lisboa (= UTC)
- **Ativo / Venue:** `BTC-PERP` (Hyperliquid, modo *read-only*) | Contexto cross-venue: Lighter `BTC` | Referência histórica S/R e ATR: OKX `BTC-USDT-SWAP`
- **Veredicto:** **WATCH (NÃO APROVADO como call standard — KILL para entrada limite cega e KILL para SL <$45.812)**
- **Classificação do setup:** **Contra-tendência macro (1W e 1D bearish) / tático a favor da perna de recuperação 4H**
- **Probabilidade estimada:** **40–45% (toque cego com SL $45.280)** · **45–52% (com confirmação e reteste ≤$46.154)** · **~20–25% (com SL original em $45.750)** — abaixo do mínimo de **55–60%** exigido para call standard

---

## 1. Resumo Executivo

A zona proposta de *pullback* **Golden Pocket ($46.088–$46.154)** tem **confluência técnica real** (EMA50 1H exatamente em **$46.131**, Fib 61,8%–65% do swing local / Fib 38,2% do swing maior em **$46.068**, VWAP ancorada de 18/12 em **$46.021**, EMA200 15m em **$46.007** e **$24,34M em bids reais** em $46.000–$46.100 na Hyperliquid). Contudo, o setup **não passa como call standard** por três razões objetivas:

1. **O stop proposto abaixo de $45.812 (ex.: $45.750) é estruturalmente fatal:** com **ATR 1H exato = $401,75** (Wilder 14, velas fechadas OKX), um SL em $45.750 representa apenas **0,84×–1,01× ATR 1H** (metade da referência de 2× ATR 1H = **$803,50**) e fica **imediatamente acima de um íman de liquidações de longs de $13,29M em $45.549** e do mínimo estrutural de 18/12 20:45 (**$45.439**). Na simulação empírica 1H (últimos ~25 dias, n=432), um stop de −0,80% foi atingido em **85%** dos casos.
2. **Mesmo corrigindo o stop para o nível ótimo ($45.280 = 2,01×–2,18× ATR 1H), a probabilidade continua abaixo de 55–60%:** a tendência macro **1W/1D permanece bearish** (abaixo da EMA20 1D em **$49.542** e EMA20 1W em **$68.160**), o fluxo vendedor acelerou na vela das 17:00 (**CVD −$32,66M**, **$3,22M** em liquidações de longs, OI a recuar de 47,37k para 46,98k BTC) e a taxa-base empírica 1H para SL −1,82% / T1 +3,37% é de apenas **33% T1 primeiro vs 66% SL primeiro**.
3. **Alvos exigentes e dilema entre toque vs confirmação:** **T1 ($47.677)** exige romper o máximo do dia (**$47.468** HL / $47.470 OKX) através de **$138,0M em asks** acumulados entre $46,8k e $47,9k; **T2 ($49.000)** bate numa parede de **$30,69M em liquidações de shorts** ($48.947–$49.072) logo abaixo da EMA20 1D ($49.542). Em **modo toque**, a faixa $46.088–$46.154 cumpre o R:R líquido com SL $45.280 (0 falhas), mas em **modo confirmação** qualquer entrada **≥$46.200** já chumba o mínimo de 1,5R no T1 (a 0,10% de fees).

---

## 2. Fotografia de Mercado e Derivados (18:01–18:04 Lisboa = UTC)

| Métrica | BTC-PERP (Hyperliquid) | BTC-PERP (Lighter) | BTC-USDT-SWAP (OKX) |
|---|---|---|---|
| **Preço atual (mark / last)** | Mark **$46.741** / Mid **$46.741,5** / Oracle $46.761,3 | Mark **$46.769,1** / Oracle $46.783,8 | Last **$46.768,1** |
| **Máximo / Mínimo hoje (19/12)** | Máx **$47.468** (08:00) · Mín vela 17:00 **$46.550** | — | Máx **$47.470** · Mín **$45.690** |
| **Volume 24h** | **$2,529B** | **$1,111B** | — |
| **Open Interest** | **46.979,9 BTC** (~$1,098B *one-side*; desceu de 47.372 BTC às 16:00) | **$99,76M** | — |
| **Funding 1H** | **+0,00001082** (premium −0,000413; neutro) | **+0,000012** (neutro) | — |
| **Liquidações 24h (HL)** | **$39,05M** ($35,53M shorts — pico $24,07M às 01:00; **$3,52M longs — $3,22M às 17:00**) | — | — |
| **CVD 1H (HL, últimos 24h)** | **−$12,06M** acumulado (virou de +$31,71M às 15:00 com **−$10,11M às 16:00** e **−$32,66M às 17:00**) | — | — |

**Calendário macro (sábado, 19/12/2026):** sessão de fim de semana sem dados macro dos EUA; menor liquidez institucional amplifica varreduras de liquidez (*wicks*) antes de reversões genuínas.

---

## 3. Análise Multi-Timeframe (OKX velas fechadas + Hyperliquid)

| TF | Estrutura / Tendência | EMAs (20 / 50 / 200) | RSI (14) | MACD (12,26,9) | ATR (14) | Leitura |
|---|---|---|---|---|---|---|
| **1W** | Macro **bearish**; abaixo de todas as EMAs | EMA20 **$68.160** · EMA50 **$74.321** · EMA200 **$73.682** | **27,9** | −4.999 / sig −1.522 (hist −3.476) | $7.852,28 | Tendência primária descendente (sobrevendido extremo) |
| **1D** | **Bearish** em repique técnico desde $42.466 (16/12) | EMA20 **$49.542** · EMA50 **$58.336** · EMA200 **$68.275** | **33,2** | −4.629 / sig −5.035 (hist +405) | $3.122,90 | Teto dinâmico forte na EMA20 1D ($49.542) |
| **4H** | Perna de recuperação bullish ($42.489 → $43.804 → $47.468) | EMA20 **$45.873** · EMA50 **$46.316** · EMA200 **$53.743** | 61,9 | +308,6 / sig −44,7 (hist +353,3) | **$1.018,81** | Única perna bullish limpa; suporte EMA50/EMA20 em $46.316–$45.873 |
| **1H** | Quebra do range intraday ($46.800–$47.350); vela 17:00 com 3.019 BTC ($141,4M) até $46.550 | EMA20 **$46.793** · **EMA50 $46.131** · EMA200 **$46.321** | 55,3 | +397,4 / sig +463,9 (**hist −66,5**) | **$401,75** | MACD 1H cruzou bearish; **EMA50 1H exatamente no centro do GP**; **2× ATR 1H = $803,50** |
| **15m** | Momento negativo; abaixo da EMA20 ($47.099) e EMA50 ($47.007) | EMA20 **$47.099** · EMA50 **$47.007** · **EMA200 $46.007** | **36,3** | −57,4 / sig +6,3 (hist −63,7) | $177,03 | Pressão vendedora ativa; suporte 15m só junto a $46.007 |

### VWAPs e Retrações de Fibonacci (Swings Reais)
- **VWAPs (OKX 1H):** Dia 19/12 **$46.943** (preço abaixo) · **Desde mínimo 18/12 13:00: $46.021** (colada ao GP) · Desde mínimo 16/12 18:00 **$45.392** · Semanal (14/12) **$45.246**.
- **Swing local 18/12 20:45 ($45.439) → 19/12 08:00 ($47.468) [HL]:** 50% $46.454 · **61,8% $46.214** · **65% $46.149** · **78,6% $45.873** *(em venues com pavio ~$45.350–$45.400, 61,8%–65% cai exatamente em $46.088–$46.154 e 78,6% em $45.812)*.
- **Swing principal 18/12 13:00 ($43.804) → 19/12 08:00 ($47.468) [HL]:** **38,2% = $46.068** · 50% $45.636 · 61,8%–65% $45.204–$45.086.
- **Conclusão de confluência:** **$46.088–$46.154** converge com **EMA50 1H ($46.131)**, **Fib 61,8%–65% local**, **Fib 38,2% do swing de 18/12 ($46.068)**, **VWAP ancorada ($46.021)** e **EMA200 15m ($46.007)**.

---

## 4. Profundidade Real (`l2Book` Hyperliquid) e Mapa de Liquidações

### Livro de Ordens Real (`l2Book` BTC, snapshot 18:04:21 Lisboa = UTC)
- **Bids relevantes (`nSigFigs=3`, faixas de $100):** $46.700 ($18,89M), $46.600 ($27,86M), $46.500 ($17,64M), **$46.400 ($34,59M)**, $46.300 ($9,61M), $46.200 ($3,79M), **$46.100 ($9,27M)**, **$46.000 ($15,07M)** (**$24,34M em $46,0k–$46,1k**), $45.900 ($3,91M), **$45.800 ($9,96M)**, $45.600 ($6,41M). Em `nSigFigs=2`: **$46.000 ($135,06M)** e **$45.000 ($54,09M)**.
- **Asks relevantes (`nSigFigs=3`):** **$46.900 ($35,29M)**, **$47.000 ($28,41M)**, $47.100 ($10,99M), $47.200 ($8,47M), $47.300 ($8,59M), **$47.500 ($14,41M)**, **$47.800 ($9,83M)** (**$138,04M acumulados entre $46,8k e $47,9k**). Em `nSigFigs=2`: **$47.000 ($73,15M)**, **$48.000 ($73,77M)**, **$49.000 ($42,55M)**.

### Mapa de Liquidações BTC (Hyperliquid, snapshot 18:01:17 Lisboa = UTC, mid $46.765)
- **Longs abaixo do preço:**
  - Acima/na zona GP (combustível de varredura): $46.484 ($2,11M), $46.422 ($2,81M), **$46.360 ($7,71M)**, $46.297 ($2,22M), $46.173 ($2,07M), $46.110 ($1,11M), $45.986 ($1,18M).
  - **Íman crítico logo abaixo de $45.812:** **$45.549 ($13,29M — 56 posições)**, seguido por **$45.175 ($4,80M)** e **$44.988 ($3,57M)**.
- **Shorts acima do preço:**
  - $47.326 ($6,36M), **$47.576 ($14,63M — 484 posições)**, $47.700 ($3,94M), **$47.825 ($7,58M)** — zona exata do T1 ($47.677).
  - Parede principal no T2 ($49.000): **$48.947 ($14,52M)** + **$49.072 ($16,18M)** (**$30,69M** combinados).

---

## 5. Stop-Loss Ótimo e Grelha Exata de R:R Líquido (0,07% e 0,10% de Fees)

Referência obrigatória: **ATR 1H exato = $401,75** → **1,5× ATR 1H = $602,62** · **2,0× ATR 1H = $803,50**.
- **Porque SL <$45.812 (ex.: $45.750) NÃO serve:** risco de apenas **$338–$404 (0,84×–1,01× ATR 1H)** e fica **acima** do íman de **$13,29M em $45.549** e do mínimo estrutural **$45.439**.
- **SL estrutural ótimo:** **$45.280** — limpa a Fib 0,786 ($45.812/$45.873), o cluster de **$13,29M em $45.549** e o swing low **$45.439**, garantindo **2,01×–2,18× ATR 1H** em toda a faixa $46.088–$46.154. *(Baixar ainda mais para $45.080, abaixo de $45.175, faz o R:R no T1 chumbar em toda a faixa: 1,32–1,50.)*

### Modo Toque (Entrada Limite $46.088–$46.154 | T1 = $47.677 [50% + BE] | T2 = $49.000)

| SL | Entrada | Risco ($) | Múltiplo ATR 1H | R:R T1 (0,07% / 0,10%) | R:R T2 (0,07% / 0,10%) | Payoff (50% T1+BE / T1+T2) | Cumpre regras? |
|---|---|---|---|---|---|---|---|
| **$45.750** *(proposto)* | $46.088–$46.154 | $338–$404 | **0,84×–1,01×** | 4,20–3,42 / 4,02–3,28 | 7,78–6,45 / 7,46–6,22 | +2,06R–1,67R / +5,99R–4,93R | **NÃO** (SL <1× ATR e acima do cluster $45.549; 85% *stop-out* empírico) |
| **$45.280** *(ótimo)* | **$46.088** | $808 | **2,01×** | **1,85 / 1,81** | **3,43 / 3,36** | +0,91R / +2,64R | **R:R SIM** (0 falhas) · Prob. 40–45% |
| **$45.280** *(ótimo)* | **$46.121** | $841 | **2,09×** | **1,74 / 1,70** | **3,26 / 3,19** | +0,85R / +2,50R | **R:R SIM** · Prob. 40–45% |
| **$45.280** *(ótimo)* | **$46.154** | $874 | **2,18×** | **1,64 / 1,60** | **3,10 / 3,04** | +0,80R / +2,37R | **R:R SIM** · Prob. 40–45% |
| **$45.080** *(abaixo $45.175)* | $46.088–$46.154 | $1.008–$1.074 | 2,51×–2,67× | 1,50–1,35 / **1,46–1,32** | 2,77–2,54 / 2,72–2,50 | +0,73R–0,66R / +2,13R–1,95R | **NÃO** (chumba T1 < 1,5 em toda a faixa) |

### Modo Confirmação (SL = $45.280 | T1 = $47.677 | T2 = $49.000)

| Entrada após confirmação (15m/1H) | Risco ($) | Múltiplo ATR 1H | R:R T1 (0,07% / 0,10%) | R:R T2 (0,07% / 0,10%) | Cumpre R:R? |
|---|---|---|---|---|---|
| **Reteste ≤$46.154** | ≤$874 | ≤2,18× | **≥1,64 / ≥1,60** | **≥3,10 / ≥3,04** | **SIM** |
| **$46.200** | $920 | 2,29× | 1,52 / **1,48** | 2,91 / 2,85 | **NÃO** (chumba T1 a 0,10%) |
| **$46.250** | $970 | 2,41× | **1,39 / 1,36** | 2,71 / 2,66 | **NÃO** |
| **$46.300** | $1.020 | 2,54× | **1,28 / 1,25** | 2,53 / **2,49** | **NÃO** (chumba T1 e T2) |

### Realismo Estrutural dos Alvos e Taxa-Base Empírica
- **T1 ($47.677):** possível se o mercado absorver $46,1k e disparar o *short squeeze* de **$14,63M em $47.576**, mas exige ultrapassar o máximo de hoje ($47.468) e **$138M em asks**. *(Se ajustado para T1 conservador em $47.500, o limite superior $46.154 já falha R:R: 1,45 / 1,41.)*
- **T2 ($49.000):** alinhado com o mega-cluster de **$30,69M em shorts** ($48.947–$49.072) logo abaixo da EMA20 1D ($49.542), mas dependente de continuação fora da liquidez fina de fim de semana.
- **Simulação empírica (OKX 1H BTC, 599 velas fechadas, ~25 dias):**
  - E −1,3% / SL −0,80% ($45.750) / T1 +3,37%: *fill* 80% (n=432) → **T1 primeiro 14%** · **SL primeiro 85%**.
  - E −1,3% / SL −1,82% ($45.280) / T1 +3,37% ($47.677) / T2 +6,24% ($49.000): *fill* 80% (n=432) → **T1 primeiro 33%** · **SL primeiro 66%** · T2 após T1: 47%.

---

## 6. Veredicto e Plano de Observação (WATCH)

- **Veredicto final:** **WATCH** *(NÃO APROVADO como call standard; **KILL** para entrada limite cega e **KILL** para SL em $45.750)*.
- **Janela temporal de observação:** **19/12/2026 18:05 → 20/12/2026 18:00 Lisboa (= UTC)**.
- **Checklist verificável para reavaliação tática (só considerar se TODAS as condições se verificarem):**
  1. Varredura da zona **$46.088–$46.154** (ou pavio breve até $45.800–$46.050 sem perda sustentada de $45.800) com absorção clara no `l2Book` ($24,3M bids em $46,0k–$46,1k).
  2. Vela 15m ou 1H de rejeição inferior + **viragem do CVD 15m/1H para positivo** e estabilização do OI.
  3. Execução apenas em **reteste ≤$46.154**, mantendo **SL $45.280** (2,01×–2,18× ATR 1H), **T1 $47.677** (50% + BE) e **T2 $49.000**.
- **Invalidação imediata do WATCH:** fecho 1H abaixo de **$45.800** ou varredura direta do cluster de **$45.549 ($13,29M)** sem recuperação imediata — nesse cenário, o risco passa para extensão até $44.988–$44.500.

---

*Relatório produzido estritamente em modo read-only com dados em tempo real da Hyperliquid (0xArchive + API pública `l2Book`), Lighter (0xArchive) e histórico técnico da OKX. Sem ordens, sem execução.*
