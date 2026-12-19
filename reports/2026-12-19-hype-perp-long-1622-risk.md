# Validação Independente de Risco — HYPE-PERP Long (Hyperliquid / Lighter)

**ID:** RV-25 · **Data/Hora:** Sábado, 19/12/2026 · 16:23 Lisboa (UTC+0)
**Ativo / Direção / Plataforma:** `HYPE-PERP` **LONG** · Hyperliquid (primária) e Lighter (verificação Fase 2)
**Dono por etapa:** Chief Analyst (enquadramento/pedido) · **Risk & Verification** (auditoria independente e veto) · Utilizador (sizing e execução; este agente opera estritamente *read-only* e nunca recomenda sizing nem % de capital).
**Fontes de dados:** **0xArchive** (fonte prioritária para Hyperliquid e Lighter: summaries, velas 1h/4h, funding histórico 48h, OI histórico 48h, CVD 48h, liquidações 48h e clusters de liquidação projetados na Hyperliquid), cruzado com APIs públicas da Hyperliquid (`l2Book` `raw`/`nSigFigs=4`/`3` e `candleSnapshot`), Lighter (`orderBooks` e `orderBookOrders` 250 níveis/lado), OKX (`HYPE-USDT-SWAP`, `BTC-USDT-SWAP`) e Kraken (`XBTUSD`).

---

## 1. Veredito Executivo

| Filtro de Probabilidade | Veredito (Labels Chief) | Veredito Interno | Convicção | Probabilidade Estimada |
|---|---|---|---|---|
| **Filtro permanente (≥ 55–60%)** | **KILL** | `REJEITAR` | **80%** (no veto) | 25–28% (atual) · 38–45% (condicionais) |
| **Piso confirmado (≥ 40%)** | **KILL** no long atual (~$65,55–$65,66) · **WATCH** condicional (não armado) apenas no toque pós-sweep ($62,25) ou na confirmação acima de $66,60 | `REJEITAR` (atual) / `AGUARDAR` (condicional) | **80%** (veto atual) / **55%** (condicionais) | 25–28% (atual) · ~40% (toque $62,25) · ~42% (reclaim >$66,60) |

**Resumo do veto:** O long imediato em `HYPE-PERP` (~$65,55–$65,66) falha simultaneamente em estrutura (máximos decrescentes consecutivos em 4H desde $67,235), força relativa (lag de -3,04 pp em 24h e -4,04 pp em 48h/72h face a BTC, com BTC já encostado à resistência $47 560–$47 800), fluxo (CVD consistentemente vendedor na Hyperliquid: -$32,83M em 48h, -$5,31M em 24h, -$3,44M em 12h), livros pesados do lado *ask* e assimetria de liquidações (bolsa de **$56,38M** em liquidações de longs entre $62,08 e $63,34 logo abaixo). Nenhum stop estrutural a partir do preço atual concilia proteção contra esse íman com o R:R líquido mínimo (≥1,5 T1 / ≥2,5 T2).

---

## 2. Verificação de Mercado, Estrutura e Força Relativa (16:23 UTC)

### 2.1 Preços Cruzados e Spreads
- **HYPE Hyperliquid (0xArchive):** Mark `$65,5503` · Oracle `$65,5840` · Mid `$65,5545` · Premium `-0,0427%` · Spread raw `0,15 bps` · Vol 24h `$209,56M`.
- **HYPE Lighter (0xArchive / API pública):** Mark `$65,6094` · Oracle/Index `$65,6188` · Spread `1,07 bps` · Vol 24h `$27,41M` · Fees maker/taker `0,00%`.
- **HYPE OKX (`HYPE-USDT-SWAP`):** Last `$65,684` (24h: mín `$64,739` / máx `$67,212`). Desvio HL vs OKX: `-0,20%` (consistente).
- **BTC Cruzado:** Hyperliquid `$47 211` (0xArchive) · Lighter `$47 217,7` (0xArchive) · OKX `$47 214,6` · Kraken `$47 195,6`.

### 2.2 Estrutura 4H e Força Relativa vs BTC (0xArchive + HL API)
- **Máximos decrescentes em 4H confirmados desde $67,235 (19/12 00:00 UTC):**
  - `00:00`: H `67,235` / L `65,794` / C `66,442` (Vol `$58,6M`)
  - `04:00`: H `66,457` / L `65,803` / C `66,016` (Vol `$18,0M`)
  - `08:00`: H `66,549` / L `65,816` / C `66,176` (Vol `$16,5M`)
  - `12:00`: H `66,284` / L `65,103` / C `65,929` (Vol `$25,9M`)
  - `16:00` (em formação): H `65,978` / L `65,577` / C `65,626` (Vol `$3,8M`)
- **BTC encostado à resistência:** 3 velas 4H seguidas travadas em `47 371 / 47 468 / 47 437` imediatamente abaixo de `47 560–47 800`, após um short squeeze de `$40,51M` em shorts liquidados na HL nas últimas 24h (99,1% do total).
- **Lag claro de HYPE vs BTC:**
  - **24h:** HYPE `+0,82%` vs BTC `+3,86%` (**-3,04 pp**)
  - **48h:** HYPE `-0,84%` vs BTC `+3,19%` (**-4,04 pp**)
  - **72h:** HYPE `+6,13%` vs BTC `+10,16%` (**-4,04 pp**)
  - **7d:** HYPE `+10,54%` vs BTC `-1,20%` (**+11,73 pp**) — HYPE já subiu de `$57,163` a `$67,235` (+17,6% em 14d) e mostra exaustão no topo do range.
  - **Correlação 1h HYPE–BTC:** `r = 0,53` (`β = 0,63` em 48h; `β = 0,73` em 96h). Se BTC rejeitar em `47 560–47 800`, o beta descendente tende a arrastar HYPE.

### 2.3 Volatilidade (ATR14 — velas fechadas)
- **HYPE 1h ATR14:** SMA = **`$0,5479`** (`0,84%`) · Wilder = **`$0,6747`** (`1,03%`) — idêntico entre 0xArchive (`$0,5479 / $0,6752`) e HL API.
- **HYPE 4h ATR14:** SMA = **`$1,4680`** (`2,24%`) · Wilder = **`$1,6089`** (`2,45%`).
- **BTC 1h ATR14:** SMA = `$300,1` · Wilder = `$385,0`.

---

## 3. Funding, OI, Fluxo (CVD), Liquidez de Sábado e Clusters

### 3.1 Funding e Impacto Esperado (0xArchive)
- **Hyperliquid:** Atual `+0,0005753%/h` (`+5,04%/ano`) · Média 24h `+0,00086%/h` (`+7,49%/ano`, intervalo `-0,00273%` a `+0,00125%`) · Média 48h `+0,00098%/h` (`+8,62%/ano`).
  - **Custo esperado para LONG na HL:** `0,0138%–0,0205%` em 24h · **`0,0276%–0,0410%`** em 48h (impacto residual no R:R: `-0,01R` a `-0,03R`).
- **Lighter:** Atual `+0,00120%/h` (`+10,51%/ano`) · Média 24h `+0,00120%/h` · Média 48h `+0,00100%/h`.
  - **Custo esperado para LONG na Lighter:** `0,0288%` em 24h · `0,0576%` em 48h.

### 3.2 Open Interest, CVD e Liquidações 24h/48h (0xArchive)
- **OI Hyperliquid:** `18,54M HYPE` (`$1,216B` dois lados / `$609,50M` um lado) — estável/ligeiramente a recuar (`-0,09%` em 24h, `-0,65%` em 48h em tokens).
- **OI Lighter:** `$7,83M` um lado (`$15,65M` dois lados) — `-1,73%` em 24h, `+1,76%` em 48h.
- **CVD Hyperliquid (taker flow):** Negativo em todas as janelas — **48h: `-$32,83M`** (Buy `$262,3M` vs Sell `$295,1M`), **24h: `-$5,31M`**, **12h: `-$3,44M`**. Confirma distribuição ativa nas subidas.
- **Liquidações 24h/48h:** HL 24h `$75,6k` (`$1,0k` longs / `$74,6k` shorts); HL 48h `$893,6k` (`$816,1k` longs / `$77,5k` shorts). Lighter 24h `$730` (48h `$3,6k`).

### 3.3 Profundidade Real do Livro de Sábado (Hyperliquid vs Lighter)

| Plataforma | Spread | ±0,1% (Bids / Asks) | ±0,5% (Bids / Asks) | ±1,0% (Bids / Asks) | ±2,0% (Bids / Asks) |
|---|---|---|---|---|---|
| **Hyperliquid** (`nSigFigs=3`, raw `0,15 bps`) | 0,15 bps | $0,15M / $0,64M | **$1,98M / $3,34M** | **$5,81M / $6,91M** | **$10,53M / $10,44M** |
| **Lighter** (250 níveis/lado, cobr. ±1,0%) | 1,07 bps | $0,59M / $0,48M | **$2,39M / $3,08M** | **$4,28M / $5,78M** | n/d (>250 níveis) |

- **Leitura:** A liquidez de sábado é profunda em ambas as plataformas (slippage de entrada `<1 bps` para ordens pequenas), pelo que a liquidez **não** impede execução. Contudo, ambos os livros estão **desequilibrados para venda (ask-heavy)** a ±0,5% e ±1,0% (1,69× mais liquidez nos asks na HL a ±0,5%).

### 3.4 Clusters de Liquidação Projetados (Hyperliquid — 0xArchive `16:21 UTC`, ±12%)
- **Longs abaixo de $65,63 (risco de varrimento):**
  - `$63,81` (-2,65%): `$0,67M`
  - **`$63,34` (-3,37%): `$4,92M`** (20 pos.)
  - **Zona crítica `$62,08–$62,55` (-4,57% a -5,29%): `$47,95M`** (`$8,46M` em `$62,55`, **`$24,91M` em `$62,40`**, `$2,92M` em `$62,24`, `$11,66M` em `$62,08`) — **acumulado `$56,38M` até `$62,08`**, coincidente com o mínimo de 18/12 (`$62,156`).
  - Mais abaixo: `$61,61` (`$4,09M`), `$60,66` (`$9,19M`), `$60,03` (`$4,90M`), `$58,14` (`$91,40M`).
- **Shorts acima de $65,63 (alvos / íman de squeeze só se romper $67,24):**
  - `$67,28` (+2,64%): `$6,31M`
  - **Muralha `$68,54–$69,64` (+4,56% a +6,24%): `$240M+`** (`$22,35M` em `$68,54`, `$29,38M` em `$68,85`, **`$146,93M` em `$69,01`**, `$14,62M` em `$69,17`, `$13,31M` em `$69,48`).
  - Acima: `$70,59–$70,90` (`$13,85M`).
- **Lighter:** *Clusters projetados de liquidação indisponíveis/não verificáveis na Lighter via 0xArchive* (apenas volume histórico de liquidações disponível).

### 3.5 Catalisadores e Risco de Fim de Semana
- **Reabertura CME:** Domingo, 20/12/2026 às **23:00 UTC** — risco clássico de gap/volatilidade nas últimas horas de domingo.
- **Unlocks HYPE:** Próximo unlock mensal previsto para **29/12/2026** (10 dias fora; sem impacto direto numa janela de 24–48h, mas fator de oferta de curto/médio prazo).

---

## 4. Modelo de R:R Líquido (Casa + Funding 48h) e Compatibilidade com Distância de Stop

**Parâmetros do modelo:** Custo ida e volta `c = 0,236%` da entrada · Overshoot no stop `0,2%` (base) e `0,4%` (stress fim de semana) · Funding esperado 48h HL (média 24h) = `0,0410%` · Plano de saída parcial obrigatório: **50% em T1 e mover stop para a entrada (BE)**, restantes 50% para T2.
**Nota sobre sizing:** *Nunca recomendamos sizing, nocional ou % de capital (decisão exclusiva do utilizador).* Reportamos apenas a distância matemática total do stop (%) face à referência de `2,00%` (`$3 / $150`).

| Cenário & Modo | Entrada / Stop (raw %, ×ATR-W) | T1 / T2 | Risco Total Base / Stress | Cabe ≤2,00%? | R:R Líq. Base (0,2% + 48hF) | R:R Líq. Stress (0,4% + 48hF) | Prob. Est. | BE (50/50) | EV (50/50) | Passa R:R? |
|---|---|---|---|---|---|---|---|---|---|---|
| **A1 · Imediato** (SL curto <65,10) | 65,60 / 64,85 (1,14%, 1,11×) | 67,20 / 69,00 | 1,58% / 1,77% | Sim / Sim | **1,37 / 3,11** | **1,22 / 2,76** | 25% | 30,9% | -0,19R | **NÃO** (T1<1,5) |
| **A2 · Imediato** (SL <64,63) | 65,60 / 64,45 (1,75%, 1,70×) | 68,50 / 70,50 | 2,19% / 2,38% | **Não / Não** | 1,90 / 3,29 | 1,74 / 3,02 | 28% | 27,8% | +0,01R | R:R sim, Prob/Clusters **NÃO** |
| **A3 · Imediato** (SL <cluster 62,08) | 65,60 / 61,85 (5,72%, 5,56×) | 69,00 / 71,00 | 6,14% / 6,33% | **Não / Não** | **0,80 / 1,30** | **0,78 / 1,26** | 35% | 48,8% | -0,28R | **NÃO** |
| **B1 · Toque Médio** ($64,65) | 64,65 / 63,15 (2,32%, 2,22×) | 67,20 / 69,00 | 2,75% / 2,95% | **Não / Não** | **1,33 / 2,34** | **1,24 / 2,19** | 32% | 35,2% | -0,09R | **NÃO** |
| **B2 · Toque Estrutural** ($63,00) | 63,00 / 61,85 (1,83%, 1,70×) | 66,00 / 67,80 | 2,26% / 2,45% | **Não / Não** | 1,99 / 3,25 | 1,83 / 2,99 | 38% | 27,6% | +0,38R | R:R sim, Prob<40% |
| **B3 · Toque Pós-Sweep** ($62,25) | 62,25 / 61,35 (1,45%, 1,33×) | 65,50 / 67,20 | **1,88%** / 2,08% | **Sim** / Marg. | **2,63 / 4,08** | **2,38 / 3,70** | **~40%** | 22,9% | +0,74R | **SIM** (piso 40%) |
| **C1 · Confirmação** (Reclaim >$66,60) | 66,65 / 65,65 (1,50%, 1,48×) | 69,00 / 70,80 | **1,93%** / 2,13% | **Sim** / Marg. | **1,68 / 3,08** | **1,53 / 2,79** | **~42%** | 29,6% | +0,42R | **SIM** (piso 40%) |
| **C2 · Confirmação** (SL <$65,10) | 66,65 / 65,00 (2,48%, 2,45×) | 69,50 / 71,50 | 2,91% / 3,10% | **Não / Não** | **1,38 / 2,41** | **1,29 / 2,26** | 45% | 34,6% | +0,30R | **NÃO** |
| **C3 · Confirmação** (Breakout >$67,25) | 67,30 / 65,70 (2,38%, 2,37×) | 70,50 / 72,80 | 2,81% / 3,00% | **Não / Não** | 1,59 / 2,81 | **1,49 / 2,63** | 45% | 31,2% | +0,44R | Falha stress (T1=1,49) |

---

## 5. Gatilhos Condicionais de Reserva (WATCH / AGUARDAR — NÃO ARMADOS)

- **Sob o filtro de 55–60% do Chief:** **KILL total** — nenhuma variante atinge 55–60%.
- **Sob o piso de 40% do utilizador (apenas monitorização condicional, sem ordem armada):**
  1. **Modo Confirmação (C1 — preferencial se BTC romper `47 560–47 800`):** Fecho 1H ou 4H `> $66,60` (quebra dos máximos decrescentes em 4H) **com BTC acima de `$47 560`**. Entrada `$66,65`, Stop `$65,65` (`1,48×` ATR-W; `1,93%` risco base), T1 `$69,00` (50% + stop para a entrada, encostado à muralha de `$146,9M` em `$69,01`), T2 `$70,80`. Invalidação se perder `$65,10` antes do breakout.
  2. **Modo Toque Pós-Sweep (B3 — apenas se houver flush controlado sem colapso macro de BTC):** Limite `$62,25` (após varrimento da bolsa `$62,08–$62,55`), Stop `$61,35` (`1,33×` ATR-W; abaixo de `$61,61`; `1,88%` risco base), T1 `$65,50` (50% + stop para a entrada), T2 `$67,20`. *Risco residual:* continua acima do cluster de `$60,66` (`$9,19M`).
- **Janela de validade:** Até domingo, **20/12/2026 às 22:30 UTC** (30 min antes da reabertura CME às 23:00 UTC).
