# Validação Independente de Risco — BTC-PERP Pullback Long (Hyperliquid / Lighter)

- **Data/Hora:** Sábado, 19/12/2026, ~18:05 UTC (Lisboa, UTC+0)
- **Ativo & Venues:** BTC-PERP — Hyperliquid (principal) e Lighter (Fase 2)
- **Dono da etapa:** Risk & Verification (auditoria independente, estritamente read-only; o padrão é KILL)
- **Fontes de dados:** **0xArchive** (prioritária para Hyperliquid e Lighter: velas 1H/4H/1D, funding atual e histórico 48h, OI atual e histórico 48h, CVD 48h, liquidações 24h, níveis projetados de liquidação HL e livro Lighter), cruzado com APIs públicas da Hyperliquid (`l2Book` com `nSigFigs=3/4/default`), Lighter (`orderBookOrders`), OKX (`BTC-USDT-SWAP`) e Kraken (`XBTUSD`). *(Nota: o ticker público da Coinbase Exchange devolveu registo desatualizado das 16:04 UTC a `$47 159,99` com spread invertido e foi excluído do cruzamento.)*

---

## 1. Veredito Executivo

| Filtro de Probabilidade | Setup Proposto (`46 088–46 154`, SL `<45 812`) | Versão Corrigida (Pós-Sweep / Confirmação) | Convicção |
| :--- | :--- | :--- | :--- |
| **Filtro Chief (≥55–60%)** | **KILL** (`REJEITAR`) | **KILL** (`REJEITAR`) | **75%** |
| **Piso Utilizador (≥40%)** | **KILL / CORRIGIR** (`REJEITAR` toque cego com SL `<45 812`) | **WATCH condicional** (`AGUARDAR`, não armado) | **75%** |

- **Probabilidade estimada:**
  - Setup proposto (toque cego no Golden Pocket `46 088–46 154` com SL `45 800`): **~22–28%**.
  - Modo A corrigido (toque pós-sweep CME/cluster em `45 600`, SL `44 900`): **~38–42%**.
  - Modo B corrigido (confirmação pós-sweep + fecho 1H `≥46 000`, entrada `46 000`, SL `45 350`): **~40–45%**.
- **Motivos determinantes do veto ao setup proposto:**
  1. **Stop `<45 812` viola o piso de 1× ATR 1H Wilder:** ATR14 1H (velas fechadas) é `$301,79` (SMA) e **`$388,19` (Wilder)**. Um stop em `45 800` dista apenas `$288–$354` (`0,74×–0,91×` ATR Wilder), tornando o R:R aparente (`2,32–2,77 / 4,91–5,71`) ilusório.
  2. **Armadilha dupla logo abaixo de `45 812` (Clusters + Gap CME):** Na Hyperliquid (0xArchive), existem **`$23,33M` em liquidações de longs entre `$45 000` e `$45 812`**, liderados por um bloco massivo de **`$13,90M` em `$45 549`** (156 posições) e `$6,49M` em `$45 175` (211 posições). Além disso, o fecho CME de sexta-feira (18/12, ~22:00 UTC) situou-se em **`~$45 709`** (~1 030 $ abaixo do preço atual). Se o BTC cair até `46 088–46 154` no fim de semana, o íman combinado do gap CME (`~$45 709`) e do cluster de `$45 549` expõe qualquer stop em `<45 812` a varrimento direto.
  3. **Alargar o stop a partir do GP destrói o T1:** Mantendo a entrada no GP (`46 088–46 154`) e descendo o stop para baixo do cluster `$45 549` e do mínimo estrutural `45 439` (SL `45 350`), o R:R líquido cai para **`1,36 / 2,84`** no ponto médio (`46 121`) e **`1,44 / 2,98`** na borda inferior (`46 088` com T1 conservador `47 563`), falhando o mínimo de `≥1,5` em T1 e ultrapassando a referência de `2,00%` de distância total do stop (`2,03%–2,10%` base; `2,23%–2,30%` stress).
  4. **Quebra intraday com fluxo vendedor real:** A vela 1H das 17:00 UTC rompeu o range `46 800–47 468` com mínimo em `46 550`, volume de `$141M` (~3× média das 8h anteriores), CVD de **`-$32,66M`** e **`$3,22M` em liquidações de longs** (888 eventos, $0 shorts).

---

## 2. Verificação de Mercado, Estrutura e Fluxos

### 2.1 Preço Cross-Exchange (~18:04 UTC)
| Fonte | Preço BTC | Notas |
| :--- | :--- | :--- |
| **Hyperliquid** (0xArchive / API `l2Book`) | `$46 741,0 – $46 773,5` | Oracle `$46 761,3`, spread `0,21 bps` |
| **Lighter** (0xArchive / API pública) | `$46 742,1 – $46 782,3` | Oracle `$46 759,9`, spread `0,36–0,43 bps` |
| **OKX** (`BTC-USDT-SWAP`) | `$46 759,5` | Alinhado |
| **Kraken** (`XBTUSD`) | `$46 739,7` | Alinhado |

### 2.2 Estrutura 1H / 4H e Volatilidade (0xArchive HL)
- **Range 72h:** Mínimo `$42 489` (16/12 18:00 UTC) → Máximo `$47 468` (19/12 08:00 UTC).
- **Quebra intraday:** Após 9 horas de consolidação estreita entre `$46 850` e `$47 468` (volume horário `$44M–$57M`), a vela 1H das **17:00 UTC** abriu em `$47 170`, varreu até `$46 550` e fechou em `$46 819` com `$141M` de volume. A vela em curso das 18:00 UTC negocia em `$46 741–$46 774` (mínimo `$46 710`).
- **ATR14 (velas fechadas):**
  - **1H SMA14:** `$301,79` (`0,645%`)
  - **1H Wilder14:** **`$388,19` (`0,830%`)**
  - **4H SMA14 / Wilder14:** `$1 007,71` / `$1 001,32` (`~2,15%`)
- **Suportes estruturais recentes (18/12):** `$45 693` (abertura 00:00 UTC 19/12), `$45 439` (mínimo 20:00 UTC 18/12), `$45 035` (mínimo 16:00 UTC 18/12) e `$43 804` (mínimo 13:00 UTC 18/12).

### 2.3 Funding, Open Interest, CVD e Liquidações 24h (0xArchive)
- **Funding Hyperliquid:** Atual `+0,00108%/h` (`+9,47%/ano`, premium `-0,041%`); média 24h `+0,00111%/h` (`+9,73%/ano`); média 48h `+0,00103%/h` (`+9,00%/ano`).
- **Funding Lighter:** Atual `+0,00120%/h` (`+10,51%/ano`); média 24h `+0,00116%/h` (`+10,15%/ano`); média 48h `+0,00080%/h` (`+7,03%/ano`).
- **Impacto esperado de funding (long paga):** `0,0266%` em 24h (~12,3 $) e `0,0533%` em 48h (~24,6 $) — impacto marginal (`-0,01` a `-0,02` no R:R), mas desfavorável ao long.
- **Open Interest:**
  - **Hyperliquid:** `46 980 BTC` (`$1,098B` one-side; `-5,05%` em BTC nas últimas 24h desde `49 479 BTC`, indicando redução de risco/desalavancagem). Volume 24h: `$2,53B`.
  - **Lighter:** `$99,77M` one-side (`+6,0%` em 24h; `+13,1%` em 48h desde `$88,20M`).
- **CVD (Hyperliquid, 0xArchive):** 48h `+$32,12M`, **24h `-$12,06M`**, 12h `$0,00M`, **6h `-$36,57M`** (com `-$10,11M` às 16:00 UTC e **`-$32,66M`** às 17:00 UTC). Pressão vendedora agressiva dominante no curto prazo.
- **Liquidações 24h:**
  - **Hyperliquid:** `$39,05M` total (`$35,53M` shorts do squeeze noturno + `$3,52M` longs — sendo `$3,22M` de longs concentrados apenas na vela das 17:00 UTC).
  - **Lighter:** `$1,22M` total (507 eventos; `$197,6k` na vela das 17:00 UTC).

---

## 3. Liquidez de Fim de Semana & Clusters de Liquidação

### 3.1 Profundidade Real do Livro (Sábado 19/12, ~18:04 UTC)
| Venue | Spread | Profundidade ±0,5% (Bid / Ask) | Profundidade ±1,0% (Bid / Ask) | Profundidade ±2,0% (Bid / Ask) |
| :--- | :--- | :--- | :--- | :--- |
| **Hyperliquid** (`l2Book` API, `nSigFigs=3/4`) | `0,21 bps` (`$1`) | `$46,8M–$51,6M` / `$42,1M–$56,5M` | **`$108,9M` / `$93,5M`** | `$141,7M` / `$121,4M` |
| **Lighter** (0xArchive + API pública) | `0,36–0,43 bps` | `>$2,0M` / `>$2,0M` *(só ±0,03% = `$1,91M–$2,00M` / `$1,66M–$2,03M`)* | Truncado pelo limite de 100–250 níveis (`±0,03%`) | — |

Ambas as plataformas apresentam liquidez excelente para execução de BTC-PERP mesmo ao sábado à tarde, com a Hyperliquid ~11× maior em OI. O risco de fim de semana aqui **não é falta de livro**, mas sim risco de **varrimento de clusters + gap na reabertura CME (domingo 20/12 às 23:00 UTC, ~29h)**.

### 3.2 Clusters Projetados de Liquidação (Hyperliquid — 0xArchive, snapshot 18:01 UTC)
*(Nota: A Lighter não disponibiliza preços projetados de liquidação via 0xArchive; clusters da Lighter indisponíveis/não verificáveis.)*

- **Longs abaixo do preço atual (risco de varrimento):**
  - `$46 484`: `$5,11M` (370 pos.)
  - `$46 297`: **`$10,73M`** (292 pos.)
  - `$46 110`: `$3,58M` (223 pos.) — *dentro da zona de entrada proposta*
  - `$45 923`: `$2,04M` (80 pos.) — *entre `45 812` e `46 154`: total `$5,62M`*
  - `$45 736`: `$0,80M` (88 pos.) — *junto ao fecho CME de sexta (`~$45 709`)*
  - **`$45 549`: `$13,90M` (156 pos.)** — **principal íman logo abaixo do SL proposto!**
  - `$45 362`: `$2,14M` (205 pos.)
  - **`$45 175`: `$6,49M` (211 pos.)**
  - **`$44 988`: `$4,86M` (120 pos.)**
  - *Totais acumulados:* `$45 812–$46 154` = `$5,62M` | **`$45 000–$45 812` = `$23,33M`** | `$44 000–$45 000` = `$15,18M`.
- **Shorts acima do preço atual (confluência com alvos):**
  - `$47 233`: `$6,79M` (154 pos.)
  - **`$47 607`: `$17,06M` (663 pos.)** — *exatamente dentro de T1 (`47 563–47 677`); usar `47 563` como T1 conservador antes do muro*
  - `$47 794`: `$9,09M` (541 pos.)
  - **`$48 916`: `$14,74M`** e **`$49 103`: `$17,09M`** — *exatamente em T2 (`49 000`)*

---

## 4. Modelo de R:R Líquido, Plano de Saída Parcial e Distância ao SL

- **Parâmetros do modelo da casa:** Custo ida e volta `c = 0,236%` da entrada; stop overshoot `0,2%` (base) e `0,4%` (stress de fim de semana); funding esperado 24h `0,0266%` (pago pelo long; sensibilidade 48h `0,0533%` varia o R:R em apenas `-0,01` a `-0,02`).
- **Plano de saída parcial (obrigatório em todos os cenários):** Fechar **50% em T1** e mover o stop da metade restante para a entrada (breakeven).
- **Regra de sizing:** Nunca recomendamos tamanho de posição ou % de capital (decisão exclusiva do utilizador). Reportamos apenas a distância percentual total do stop (incluindo custos e overshoot) face à referência de `2,00%`.

| Cenário / Modo | Entrada | SL | Dist. Bruta (× ATR_W) | T1 / T2 | R:R Líq. (ov 0,2%, +fund) | R:R Líq. (ov 0,4%, +fund) | Blend (50/50) | Prob. BE (T1 / Blend) | Dist. Total SL (0,2% / 0,4%) | ≤2,00% Ref.? | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1a. Proposto Toque (mid)** | 46 121 | 45 800 | $321 (**0,83×**) | 47 563 / 49 000 | 2,53 / 5,29 | 2,15 / 4,50 | 3,91 | 28,3% / 20,4% | 1,13% / 1,33% | Sim | **KILL** (SL <1× ATR + acima de $13,9M & CME) |
| **1b. Proposto Toque (low)** | 46 088 | 45 800 | $288 (**0,74×**) | 47 563 / 49 000 | 2,77 / 5,71 | 2,33 / 4,81 | 4,24 | 26,5% / 19,1% | 1,06% / 1,26% | Sim | **KILL** (SL <1× ATR + acima de $13,9M & CME) |
| **2a. Toque Ajustado (mid)** | 46 121 | 45 350 | $771 (1,99×) | 47 563 / 49 000 | **1,36** / 2,84 | **1,24** / 2,60 | 2,10 | 42,4% / 32,2% | 2,10% / 2,30% | Não | **KILL** (falha T1 ≥1,5) |
| **2b. Toque Ajustado (low)** | 46 088 | 45 350 | $738 (1,90×) | 47 563 / 49 000 | **1,44** / 2,98 | **1,32** / 2,71 | 2,21 | 40,9% / 31,1% | 2,03% / 2,23% | Não | **KILL** (falha T1 ≥1,5) |
| **2d. Toque Ultra-Seguro** | 46 088 | 44 900 | $1 188 (3,06×) | 47 563 / 49 000 | **0,98** / **2,01** | **0,92** / **1,89** | 1,49 | 50,6% / 40,1% | 3,01% / 3,20% | Não | **KILL** (falha T1 e T2) |
| **2e. Modo A — Pós-Sweep CME/Cluster** | **45 600** | **44 900** | $700 (1,80×) | **47 563 / 49 000** | **2,05 / 3,66** | **1,87 / 3,32** | **2,85** | 32,7% / 25,9% | **1,97%** / 2,16% | **Sim (base)** | **WATCH** (piso 40%; KILL em 55–60%) |
| **3a. Confirmação Reclaim alta** | 46 150 | 45 350 | $800 (2,06×) | 47 563 / 49 000 | **1,29** / 2,73 | **1,18** / 2,50 | 2,01 | 43,6% / 33,2% | 2,17% / 2,36% | Não | **KILL** (falha T1 ≥1,5) |
| **3d. Modo B — Confirmação Reclaim** | **46 000** | **45 350** | $650 (1,67×) | **47 563 / 49 000** | **1,70 / 3,39** | **1,53 / 3,06** | **2,54** | 37,1% / 28,2% | **1,85%** / 2,04% | **Sim (base)** | **WATCH** (piso 40%; KILL em 55–60%) |

- **EV estimado (blended 50% T1 + 50% T2, ov 0,2%, 24h funding):**
  - **Modo A (`45 600 / 44 900`):** a 38% → `+0,46R`; a 40% → **`+0,54R`**; a 42% → `+0,62R`.
  - **Modo B (`46 000 / 45 350`):** a 40% → **`+0,42R`**; a 45% → `+0,59R`.

---

## 5. Gatilhos Condicionais de Reserva (Apenas WATCH sob Piso 40% — NÃO ARMADOS)

*(Sob o filtro de 55–60% do Chief Analyst, ambos os gatilhos abaixo ficam em **KILL**.)*

1. **Modo A (Toque Pós-Sweep CME/Cluster):**
   - **Entrada:** Limite em `$45 600` (apenas após preenchimento do gap CME `~$45 709` e absorção do cluster de `$13,90M` em `$45 549`).
   - **Stop-loss:** `$44 900` (abaixo de `$45 175` `$6,49M` e `$44 988` `$4,86M`; `1,80×` ATR Wilder; distância total `1,97%` base / `2,16%` stress).
   - **Alvos & Gestão:** T1 `$47 563` (fechar 50% e mover stop para entrada), T2 `$49 000`.
   - **Invalidação pré-fill:** Fecho 1H `<$44 900` ou rally direto `>$47 468` sem pullback.
2. **Modo B (Confirmação Pós-Sweep + Reclaim 1H):**
   - **Condição:** Varrimento abaixo de `$46 088` (testando `$45 550–$45 750`) **sem fecho 1H `<$45 350`**, seguido de fecho 1H de recuperação `≥$46 000`.
   - **Entrada:** Limite/reteste em `$46 000` (não perseguir acima de `$46 050`).
   - **Stop-loss:** `$45 350` (`1,67×` ATR Wilder; distância total `1,85%` base / `2,04%` stress).
   - **Alvos & Gestão:** T1 `$47 563` (fechar 50% e mover stop para entrada), T2 `$49 000`.
   - **Invalidação pré-fill:** Fecho 1H `<$45 350` ou rally direto `>$47 468` sem pullback.
3. **Janela temporal obrigatória (ambos os modos):** Válido apenas até **domingo, 20/12/2026, às 22:00 UTC** (1 hora antes da reabertura dos futuros CME às 23:00 UTC, para evitar exposição a gap de abertura sem confirmação pós-CME).
