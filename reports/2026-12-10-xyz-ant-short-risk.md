# RV-18 — xyz:ANT perp SHORT (HL HIP-3, dex "xyz") — pré-validação de risco e setup do Technical

_Risk & Verification — 2026-12-10 ~09:40 (Lisboa = UTC). Só leitura. Não é aconselhamento financeiro._
Ideia: `ideas/2026-12-10-hyperliquid-ideas.md` (Hyperliquid Smart Money / Chief: xyz:ANT short, wallet 0xbbcb0c0a…, "ELITE CONSISTENTE").
**Subjacente não cripto:** xyz:ANT segue uma ação (Anthropic, PBC, Nasdaq: ANT). Fica **fora do foco de perps cripto do utilizador** (Lighter primeiro, depois HL). **O utilizador foi questionado** sobre se quer avaliar este tipo de mercado.

## Veredictos

| Objeto | ≥30% (limiar não confirmado) | ≥40% (regra confirmada pelo utilizador) | Convicção |
|---|---|---|---|
| **Tese / mercado:** xyz:ANT short (ideia smart money) | Aceitável, pendente do setup | Aceitável, pendente do setup | 65% |
| **Setup do Technical:** limite 121,2–121,4 após rejeição com pavio + fecho 1h < 120,5; stop 125,30; T1 113,5; T2 110,5; cancelar com fecho 4h > 123; janela 10/12 15:00 → 11/12 21:00 | **CORRIGIR** | **AGUARDAR** | 70% |

- **Não é REJEITAR:** o mercado é líquido e a tese de reversão na zona de 121 não está errada. Falham parâmetros (T2 com a nossa convenção de custos; o cenário de gap; a regra de cancelamento incoerente).
- A reserva de perfil (subjacente não cripto) fica à espera da resposta do utilizador.
- Sem sizing: é decisão do utilizador.

## Setup do Technical (auditado)

- **Entrada:** só toque, limite 121,2–121,4, depois de uma rejeição com pavio e de um fecho 1h < 120,5.
- **Stop:** 125,30 (2,3× ATR 1h).
- **Alvos:** T1 113,5 (50% + BE); T2 110,5.
- **Cancelamento:** fecho 4h > 123.
- **Janela:** hoje 15:00 → 11/12 21:00.
- **Probabilidade (Technical):** ~30%.
- **R:R líquido (Technical):** 1,82–1,96 / 2,54–2,71.

## 1) O que é o ANT, horário e oráculo

- **Subjacente:** 1 ação ordinária Class A da Anthropic, PBC (Nasdaq: ANT), cotada em USD. A Anthropic fez IPO a 19/11/2026; o mercado está marcado "Converted" no índice de pré-IPO da trade[XYZ], ou seja, já é um perp de ações normal.
- **Contrato:** perpétuo HIP-3 cash-settled em USDC, alavancagem máxima 10x, margem cross, multiplicador de funding 0,5, discovery bound ±20% (até 3 reinícios).
- **Negociação:** 24/7 no HL.
- **Oráculo externo:** 24/5, de domingo 20:05 ET a sexta 20:00 ET. Fora desse período, e em feriados, usa o oráculo interno (EWMA de 30 minutos do impact price do livro). O oráculo move-se no máximo ±50 bps por atualização. O preço externo retoma na abertura seguinte.
- **Mark price:** mediana de (1) oráculo, (2) oráculo + EWMA de 150 s da diferença entre o mid e o oráculo, (3) mediana de melhor bid, melhor ask e último trade. Stops e liquidações usam o mark, que pode atrasar num pico.
- **Snapshot (09:37, 0xArchive):** preço externo 119,2, mark 119,1. HL (09:36): oracle 119,29, mark 119,2, mid 119,165, prevDayPx 115,15.
- **Janela do setup:** hoje 15:00 → sexta 11/12 21:00 está toda dentro do período do oráculo externo, sem fim de semana. Mas a sessão regular da Nasdaq é só 14:30–21:00 UTC. Entre 21:00 e 14:30 UTC o preço vem de venues pós-mercado/overnight mais finas.
- **Amplitude média das velas 1h (desde 3/12):** 01:00–03:00 UTC 2,3–2,5%; 14:00 e 15:00 UTC 4,2% e 3,4%; mediana das velas 1h pós-IPO 1,39% (p90 3,68%, p99 8,50%, máx 11,08%). **A abertura da sexta (14:30 UTC) está dentro da janela.**

## 2) Liquidez, fees e funding

| Item | Valor | Fonte |
|---|---|---|
| Volume 24h | **$291,3M** (Chief: $292M) | HL metaAndAssetCtxs, dex xyz |
| OI | 3,327M ANT × 119,2 = **$396,6M** (Chief: $396M) | HL |
| Limite de OI do deployer | $750M (53% usado) | HL perpDexs |
| Spread | $0,02 = **1,7 bps** | l2Book HL |
| Profundidade ±0,5% (livro agregado) | bids ~$4,1M / asks ~$2,7M | l2Book nSigFigs 4 |
| Profundidade ±1% (livro agregado) | bids ~$6,9M / asks ~$6,6M | l2Book nSigFigs 4 |

**Slippage de uma ordem a mercado (livro agregado):**

| Notional | Venda (entrada short) | Compra (stop / cobertura) |
|---|---|---|
| $25k | 4,2 bps | 4,2 bps |
| $100k | 4,2 bps | 8,6 bps |
| $250k | 8,4 bps | 11,0 bps |
| $500k | 10,5 bps | 14,0 bps |

No livro sem agregação, a venda de $100k dá 2,4 bps e a compra de $100k dá 4,9 bps.

**Fees HIP-3:** o ativo está em **growth mode** (`growthMode: enabled`), com deployer fee scale 1,0. Tier 0: taker **0,009%**, maker **0,003%**, tudo incluído (HL + trade[XYZ]). É ~10× mais barato do que o HIP-3 standard (taker 0,09%, maker 0,03%, metade para cada).

**Funding (HL, horário):**
- Atual: −9,5e-6/h. **Negativo: os shorts pagam.**
- Médias: 24h −1,3e-5/h (96% das horas negativas); 7d −7,5e-6/h; 30d −5,5e-6/h.
- Custo para um short em 36h: ~0,03–0,05% do nocional (~0,01R).
- Cauda: |f| > 1e-4 em 40 de 720 horas, sobretudo à volta do IPO e de 5–6/12 (picos de ±3,6e-4/h). A 1e-4/h, 36h custam ~0,36% (~0,1R).

**Lighter (verificação de perfil):** a Lighter lista um perp ANT, com fees 0, mas só ~$20M de volume 24h e ~$4,2M de OI. A profundidade não foi medida. Não é uma alternativa líquida.

## 3) Risco da wallet 0xbbcb0c0aef0b28125af2f719f81d6a5b76f56f30

**Posição (clearinghouseState dex xyz, ~09:35):**
- xyz:ANT **−2 592,71 ANT** (~$309k), entrada **115,7086**, uPnL **−$9,05k**, cross 10x.
- Sub-conta cross xyz: account value **$77,1k** (~4× efetivo sobre essa sub-conta). Sub-conta xyz total: $181,5k.
- Main dex: account value $351,1k (HYPE short −2 000). Portfolio total: $3,36M.
- Também tem xyz:GOLD long 110 (isolado 20x, +$23,2k).

**Liquidação:** a API devolve 1 257,9, o que não é credível (o total da sub-conta inclui margem isolada do GOLD). Estimativa própria, com equity cross de $77,1k e manutenção de 5%: **~142 (+19%)**. Fica muito acima do nosso stop de 125,30.

**Reforços (fills agrupados por ordem):** só **3 ordens**, sem reduções:

| Data/hora (UTC) | Ordem | Preço | Nocional | Acumulado | Média |
|---|---|---|---|---|---|
| 07/12 21:52 | Open Short | 113,37 | $150k | 1 323,10 | 113,37 |
| 08/12 19:43 | Open Short | 115,64 | $50k | 1 755,47 | 113,93 |
| 09/12 15:10 | Open Short | 119,44 | $100k | 2 592,71 | 115,71 |

O "30 reforços em 24h" do ficheiro de ideias são **fragmentos de fill da ordem de $100k a 119,44** (99 fills no total para as 3 ordens).

**Leitura:** o reforço a 119,44 é perto do máximo de ontem (121,43), depois da queda de 11% de 7/12 e do ressalto. É mais compatível com um fade deliberado do reteste da rutura do que com uma média contra o preço por pânico. Não consigo ver coberturas fora da HL, por isso **uma cobertura presa não fica excluída**.
**Histórico (portfolio HL):** all-time +$4,24M (perp +$763k); 30d +$520k; 7d −$128k.
**Concordância:** 0xd2b2 short ANT desde 96,75 (−22,9% contra) e 0xed48 long antigo.
**Smart money é fonte de ideias, não cópia.**

## 4) Risco de evento (48–72h) e riscos HIP-3

- **CPI:** 13:30 UTC hoje, antes do início da janela (15:00). Sem efeito sobre a entrada, mas pode mexer no mercado de ações americano.
- **Índices:**
  - A inclusão da ANT no FTSE Russell é reportada para 11/12, com compras de fundos indexados para o fecho de 21:00 UTC, **exatamente o fim da janela**.
  - A Nasdaq anunciou a inclusão da ANT no Nasdaq-100 (03/12) para antes da abertura de 21/12. Os resultados da reconstituição saem depois do fecho de 11/12.
- **Pesquisa e oferta:** esperam-se iniciações de cobertura pelos bancos do IPO a 14/12 (consenso ~$144–150). Primeira libertação de lock-up a 15/12 (até 303M ações). Expiração mensal de opções a 18/12. Sem resultados antes de fevereiro.
- **Riscos HIP-3:**
  - O deployer (trade[XYZ]) pode parar a negociação (haltTrading), alterar limites de OI, tabelas de margem, fees e o oráculo (sub-deployers).
  - Uma paragem ou deslistagem liquida posições.
  - Stops disparam pelo mark, que pode atrasar num pico.
  - Existe backstop liquidator onchain e ADL.
  - Ações novas pós-IPO são voláteis: a 1h p99 é 8,5% e a 1D ATR é 9,3.

## 5) Ajuste ao perfil e ATR para o stop

- **Perfil:** perps na Lighter primeiro, depois HL. HIP-3 é HL, mas **o subjacente não é cripto**. Assinalado; decisão do utilizador.
- **ATR14 (HL, Wilder, velas fechadas):** 15m 0,72; **1h 1,79**; **4h 3,81**; **1D 9,32**.
- **Stop 125,30 vs ATR:** 4,0 desde 121,3 = **2,2× ATR 1h**, 1,05× ATR 4h, 0,43× ATR 1D. Passa ≥1× ATR da timeframe de entrada.

**Estrutura (HL, UTC):**
- Máximo de 14d 129,68 (5/12); 6/12 máximo 129,48.
- 7/12: abertura 125,31, fecho 111,55 (−11%).
- 8/12: mínimo 110,53.
- 9/12: máximo 121,43, fecho 120,09.
- 10/12 até agora: máximo 120,53, mínimo 116,27.
- O **stop 125,30 coincide com a abertura de 7/12 (125,31)**, origem da queda. O T1 113,5 está no suporte 113,4–113,7; o T2 110,5 no mínimo de 8/12.

**Liquidações projetadas (0xArchive, snapshot 09:35):**
- Shorts acima: 121,3 0,001M$; 122,5 0,07M$; 123,7 0,07M$; **124,3 0,81M$; 124,9 0,50M$; 125,5 0,24M$** (~1,5M$ entre 124,3 e 125,5). O stop 125,30 está dentro desse bucket.
- Longs abaixo: 112,4 0,10M$; 113,0 0,11M$ (junto ao T1); 110,0 0,10M$.

## 6) R:R líquido com o modelo de custos HIP-3

**Convenções:**
- **Modelo real HIP-3:** entrada e alvos maker (limite; fee 0,003%), stop taker (0,009%) + slippage 5 bps.
- **Convenção da casa (comparação):** ≈0,236% ida e volta, tudo taker + slippage.
- **Overshoot no stop:** base 0,2%. **Casos de gap/pós-mercado 1% e 2%**, porque o stop pode disparar fora da sessão regular e porque a 1h p99 desde o IPO é 8,5%.

| Caso (entrada 121,2 / 121,3 / 121,4) | Modelo real HIP-3 | Convenção da casa |
|---|---|---|
| Bruto | 1,88 / 1,95 / 2,03 — 2,61 / 2,70 / 2,79 | igual |
| Overshoot 0% | 1,84 / 1,91 / 1,98 — 2,56 / 2,65 / 2,74 | 1,69 / 1,75 / 1,82 — 2,37 / 2,45 / 2,54 |
| **Overshoot 0,2% (base)** | 1,74 / 1,80 / **1,87** — 2,41 / 2,49 / **2,58** | 1,60 / 1,66 / 1,72 — 2,25 / 2,32 / 2,39 |
| Overshoot 1% (gap) | 1,42 / 1,46 / 1,51 — 1,97 / 2,02 / 2,08 | 1,32 / 1,36 / 1,40 — 1,85 / 1,90 / 1,95 |
| Overshoot 2% (gap) | 1,15 / 1,18 / 1,22 — 1,60 / 1,64 / 1,68 | 1,08 / 1,11 / 1,14 — 1,51 / 1,55 / 1,59 |

- O "1,82–1,96 / 2,54–2,71" do Technical é consistente com o modelo real **sem overshoot**.
- **Base 0,2%:** o T2 ≥2,5 só passa na borda superior (121,4) no modelo real; falha em toda a zona com a convenção da casa.
- **Gap:** no cenário de 1% o T1 falha ≥1,5 na borda inferior e no meio; no cenário de 2% tudo falha.
- **Saída parcial (50% no T1, stop para a entrada), base 0,2%, modelo real:** +0,86R / +0,89R / +0,92R.
- **Funding:** ~−0,01R em 36h (irrelevante no cenário base).

## 7) Lógica do gatilho

- **O limite acima do fecho de rejeição exige um reteste mais alto.** É realista quanto ao fill: a partir de 119,2, o máximo atinge 121,3 em 6h 43%, 12h 59%, 24h 74%, 36h 81% (velas 1h pós-IPO).
- Mas o fill acontece **enquanto o preço sobe**, por isso é um fade simples do máximo de 121,43, não uma confirmação. Estudo de eventos pós-IPO (183 rejeições com pavio ≥0,8%): o limite foi preenchido em 24h em 93% dos casos. Dos 171 preenchidos: T1 primeiro 47, stop primeiro 123, aberto 1 → **~27%** (amostra em tendência de subida).
- **Passeio aleatório:** P(T1 antes do stop) 33–35%. Technical ~30%. **Estimativa ~30%** (intervalo 27–35%). Passa ≥30% (não confirmado); falha ≥40% (confirmado).
- **Cancelamento "fecho 4h > 123" é incoerente antes do fill:** para fechar 4h acima de 123, o preço tem de atravessar 121,4, por isso o limite já teria sido preenchido. Só faz sentido como **saída após o fill, por fecho**, com perda ≈ (121,3 − ~123) ≈ −0,4R. O Technical deve redefini-lo assim ou retirá-lo.
- **Fim da janela:** coincide com o fecho de 11/12, com possível fluxo de inclusão em índices.

## CORRIGIR — gatilho completo para reenvio

- **Entrada:** limite short **só a 121,40** (borda superior da zona).
- **Stop:** 125,30. Alternativa: 125,60, logo para lá do bucket de liquidações de shorts 124,9–125,5 (modelo real 1,74 / 2,63; convenção da casa 1,61 / 2,45).
- **Alvos:** T1 113,5 (50%, stop para a entrada); **T2 110,0**.
- **Líquido, overshoot 0,2%:** **1,87 / 2,69** (modelo real); **1,72 / 2,51** (convenção da casa). Com gap de 1%: 1,51 / 2,18 e 1,40 / 2,04.
- **P(T1 antes do stop):** 33% (passeio aleatório).
- **Janela:** 10/12 15:00 → 11/12 21:00 UTC. Cancelar limites não preenchidos até ~20:30 UTC de sexta, antes do fecho.
- **Cancelamento:** retirar o cancelamento pré-fill por fecho 4h > 123. Se ficar, defini-lo como saída por fecho depois do fill (~−0,4R).
- **Sem entrada** durante a abertura da sexta (14:30 UTC) nem nas horas overnight de maior amplitude sem ordem stop-market colocada.

## Owners

- Hyperliquid Smart Money: ideia (feito).
- Technical Chart Analyst: setup (feito); correção T2/regra de cancelamento a rever.
- Risk & Verification: veredicto de risco (feito).
- Chief Analyst: síntese, decisão final e ledger.
- Utilizador: decidir se avalia perps com subjacente não cripto.

## Fontes

- **0xArchive (prioritária, só leitura):** preço externo e mark do oráculo (09:37), níveis de liquidação projetados (09:35).
- **API pública HL (dex "xyz"):** metaAndAssetCtxs (volume, OI, funding, oracle/mark), l2Book (spread, profundidade, slippage), candleSnapshot 15m/1h/4h/1d (ATR, estrutura), fundingHistory (30d), perpDexs (limites de OI, multiplicador de funding, sub-deployers), clearinghouseState e userFillsByTime (wallet), portfolio (histórico).
- **Documentação trade[XYZ]:** especificações ANT (horário do oráculo, discovery bounds, funding), fees/growth mode.
- **Mercado de ações (eventos):** anúncio da Nasdaq sobre o Nasdaq-100, calendários de lock-up.
- **Lighter API pública:** verificação do mercado ANT na Lighter.
- **GitHub (só leitura):** ficheiro de ideias, `rules/team-rules.md`.

## Limitações

- A probabilidade é um modelo de passeio aleatório e um estudo de eventos pós-IPO com amostra em tendência de subida; não é uma estatística robusta.
- O preço de liquidação da wallet é estimado; a API devolve um valor não credível.
- Os níveis de liquidação projetados são estimativas; os buckets têm ~0,6.
- As coberturas fora da HL da wallet não são observáveis.
- As datas de eventos de índices vêm de fontes públicas e podem mudar.
