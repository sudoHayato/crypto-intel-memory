# RV-15 — BTC perp LONG (revalidação do RV-13) e ETH perp LONG (ideia nova) — auditoria de risco antes do CPI

_Risk & Verification — 2026-12-10 ~02:05 (Europe/Lisbon). Só leitura. Não é aconselhamento financeiro._
Ideia auditada: `reports/2026-12-10-0205-btc-eth-touch.md` (Market Scanner, 02:05). Referência anterior: `reports/2026-12-09-btc-long-scanner-2210-risk.md` (RV-13).
CPI hoje às 13:30 (Lisboa).

## Veredictos

| Setup | Parâmetros do Scanner | ≥30–35% (ajuste temporário, regra D) | ≥40% (regra confirmada pelo utilizador) |
|---|---|---|---|
| **BTC long (HL)** | Reclaim: fecho 1h > 49 150; stop 48 350; T1 50 650; T2 51 700 | **CORRIGIR** | **AGUARDAR** |
| BTC long, versão corrigida | Reclaim e depois retest com limite 48 850–48 900; stop 47 950; T 50 650 / 51 700; só depois das 14:00 | **APROVAR COM RESERVAS** (marginal) | **AGUARDAR** |
| **ETH long (HL)** | Toque na zona 1 455–1 470 (mín. 1 466); stop 1 428; confirmação fecho 1h > 1 490; T1 1 525; T2 1 560 | **CORRIGIR** | **AGUARDAR** |
| ETH long, versão corrigida | Confirmação fecho 1h > 1 490 (só depois das 14:00), entrada ~1 492; stop 1 458; T1 1 560; T2 1 610 | **APROVAR COM RESERVAS** | **AGUARDAR** |

- **Nenhum dos dois é REJEITAR:** as teses (varrimento de liquidez seguido de recuperação) não estão erradas. Falham os parâmetros (R:R líquido, colocação do stop face aos clusters) e o momento (CPI às 13:30).
- **BTC/ETH são a mesma aposta duas vezes:** correlação dos retornos 1h de 0,87–0,90 (48 h, 7 dias, 30 dias), beta ≈ 0,85–0,93. Um stop num deles é, muito provavelmente, um stop no outro.
- Sem sizing: é decisão do utilizador.

## 1) BTC long (HL) — revalidação do RV-13

### O que mudou face ao RV-13 (22:07 de 09/12)

| | RV-13 (22:03, 09/12) | Agora (02:03, 10/12) |
|---|---|---|
| Preço | ~50 127 | ~48 910–48 990 (mínimo 48 727 às 01:45) |
| Cluster de longs ~49,1k | 16,5M$ em 49 127 | desapareceu (0 em 49 005) |
| Cluster de longs ~48,5–48,6k | 11,5M$ em 48 627 | 11,8M$ em 48 614 |
| Cluster de longs ~48,0–48,1k | 6,7M$ em 48 127 | **22,7M$ em 48 027** |
| Entrada no toque 49 150 | ainda não tocada | **tocada**: 15m 01:30 fechou 49 151; mínimo 48 727. Entrada preenchida; o preço está ~200–250 pts abaixo do toque |
| Veredicto | AGUARDAR 75% / 75% | CORRIGIR (≥30%) / AGUARDAR (≥40%) |

- A queda levou o preço para dentro da zona de longs, mas **não a limpou**.
- A vela 1h das 01:00 (abre 49 711, mínimo 48 727, fecha 48 847) não reclamou 49 150. A vela das 02:00 ainda está a formar-se (~48 906 no snapshot das velas). O gatilho de reclaim (fecho 1h > 49 150) ainda não existe.

### Os longs abaixo de 48,7k estão limpos?

**Não.** Liquidações projetadas HL (0xArchive, snapshot 02:03), longs abaixo do preço:

| Bucket (centro) | Longs |
|---|---|
| 48 809 | 0,6M$ |
| 48 614 | 11,8M$ |
| 48 418 | 13,4M$ |
| 48 222 | 8,0M$ |
| 48 027 | **22,7M$** |

- **Entre ~48,0k e ~48,9k há ~57M$ de longs a liquidar.**
- **Entre 48,1k e 48,4k** ficam os buckets 48 222 (8,0M$) e 48 418 (13,4M$), **~21M$ somados**. O stop 48 350 fica entre estes dois buckets.
- **Logo abaixo do stop** está o maior cluster próximo, 22,7M$ em 48 027. Um varrimento até lá atravessa o stop 48 350.
- **Realizadas (0xArchive):** ~16,3M$ de longs liquidados entre 00:30 e 01:45 (6,8M$ às 01:30 e 6,5M$ às 01:45). O Scanner indica o mesmo (~16M$, de 36,9M$ para 53,2M$ em 24h).
- **OI HL (0xArchive):** 44,38k BTC às 00:00 → 44,09k às 01:00 → 44,07k às 02:00 (**−0,7%**), com o preço a cair ~2,3%. Uma limpeza real teria reduzido o OI de forma clara. É uma liquidação só parcial.
- **CVD HL (0xArchive, 15m):** −18,7M$ às 01:00, −8,2M$ às 01:15, −11,5M$ às 01:30, **−19,3M$ às 01:45**; +4,7M$ às 02:00 (parcial). Do pico das 23:30 até às 01:45 o acumulado caiu ~78M$.
- **Acima (shorts):** só ~1M$ em 50 179; 9,1M$ em 50 570; 12,0M$ em 50 961; 4,4M$ em 51 157; 11,5M$ em 51 548. A subida até T1 50 650 depende de compra real, não de short squeeze. O T2 51 700 fica depois do cluster de 51 548.

### Funding

- **Scanner:** −7,6e-5 (negativo).
- **0xArchive (HL, horário):** +1,1e-5 às 22:00, −2,1e-6 às 23:00, +5,6e-6 às 00:00, −3,1e-6 às 01:00, −4,6e-6 às 02:00. Neutro.
- **OKX:** −4,3e-5 por 8h (≈ −5,4e-6 por hora).
- O valor do Scanner não foi reproduzido. O modelo assume funding ≈ 0, por isso os números não mudam, mas a figura deve ser corrigida.

### R:R líquido (taker 0,045% × 2, slippage 0,03% por perna, funding ≈ 0)

Limiares: ≥1,5 no T1 e ≥2,5 no T2. O "ov" é o overshoot no stop.

| Entrada (stop 48 350, T1 50 650 / T2 51 700) | Bruto | Líquido, ov 0% | Líquido, ov 0,2% | Líquido, ov 0,4% | P(T1 antes do stop) |
|---|---|---|---|---|---|
| Toque 49 150 (já preenchido) | 1,88 / 3,19 | 1,51 / 2,65 | **1,36 / 2,40** | 1,24 / 2,19 | 35% |
| Reclaim, fill ~49 200 | 1,71 / 2,94 | 1,38 / 2,46 | **1,25 / 2,24** | 1,15 / 2,05 | 37% |
| Reclaim, fill ~49 300 | 1,42 / 2,53 | 1,15 / 2,14 | **1,06 / 1,96** | 0,98 / 1,81 | 41% |

- O "~1,7/2,9" do Scanner é o bruto da entrada a ~49 200 (1,71 / 2,94). **Líquido falha os dois limiares** em qualquer fill depois do reclaim.
- **Saída parcial (50% no T1, stop para a entrada):** com o resto a sair no breakeven, o combinado é 0,62R no toque e 0,56R no reclaim a 49 200 (ov 0,2%).

### Stop vs ATR e clusters

- **ATR14 (HL, velas fechadas):** 15m ≈ 323; 1h ≈ 745; 4h ≈ 1 594.
- **Toque 49 150 → 48 350:** 800 pts = 1,07× ATR 1h, 0,50× ATR 4h. Passa ≥1× ATR 1h por pouco.
- **Reclaim 49 200 → 48 350:** 850 pts = 1,14× ATR 1h.
- **Clusters:** o stop 48 350 **não** está além dos clusters. Fica entre 48 222 (8,0M$) e 48 418 (13,4M$), com 22,7M$ em 48 027 logo abaixo. ✘
- **Estrutura:** o mínimo do sweep é 48 727, acima do stop. ✔ para estrutura, ✘ para clusters.

### CPI das 13:30: segurar ou AGUARDAR até às 14:00?

**AGUARDAR até ao fecho da vela das 14:00** (regra D). Amplitude das velas de 1h das 13:00 nos últimos 30 dias (HL; inclui fins de semana, por isso é só um proxy da vela do CPI):

| Medida | Valor |
|---|---|
| Mediana | 606 pts (~1,0%) |
| Média | 806 pts (~1,4%) |
| Máxima | 2 832 pts (4,6%) |

- **Stop a 800 pts do toque 49 150 (1,64%):** a amplitude da vela das 13:00 excedeu 800 pts em 7 de 30 dias; uma queda desde a abertura ≥1,64% aconteceu em 1 de 30.
- **Stop a 567 pts do preço atual (~48 917, 1,16%):** a amplitude excedeu isso em 12 de 30 velas das 13:00 (40%); uma queda desde a abertura ≥1,16% aconteceu em 5 de 30 (17%).
- A distância ao stop é da ordem da amplitude média da vela das 13:00. Segurar uma posição aberta ou uma limite ativa durante o CPI expõe o stop a um pavio de evento.

### CORRIGIR (BTC) — gatilho para reenvio

- **Janela:** só depois do fecho da vela de 1h das 14:00 (pós-CPI).
- **Condição:** fecho 1h > 49 150 (reclaim) e depois **retest com limite 48 850–48 900**. Não entrar a mercado a 49 200+: com esse fill nenhum stop cumpre o R:R e a regra dos clusters ao mesmo tempo.
- **Stop:** 47 950, abaixo do cluster de 48 027 (22,7M$).
- **Alvos:** T1 50 650 (50%, stop para a entrada); T2 51 700.
- **Líquido (ov 0,2%):** a 48 850 → **1,51 / 2,45** (marginal; T2 falha 2,5 por pouco); a 48 800 → 1,63 / 2,62. Stop 900 pts = 1,21× ATR 1h.
- **Probabilidade:** ~31–33%. Passa ≥30%, falha ≥40%.
- **Invalidação mais cedo (Scanner):** fecho 1h < 48 700 sai antes do stop duro e reduz a perda esperada.
- **Saída parcial:** combinado ~0,70R a 48 850 (ov 0,2%).

## 2) ETH long (HL) — ideia nova

### Dados

- **Preço:** HL mark ~1 477–1 478; OKX 1 476,7. Zona 1 455–1 470 tocada (mínimo 1 466,2 às 01:45; fecho 1h 1 473).
- **ATR14 (HL, velas fechadas):** 15m ≈ 9,4; 1h ≈ 21,6; 4h ≈ 47.
- **Liquidações projetadas HL (0xArchive, snapshot 02:03):**
  - Longs: 1,9M$ em 1 474; entre ~1 427 e ~1 468 só ~0,6M$ somados, por isso a zona 1 440–1 465 está limpa; **24,1M$ em 1 421**; pouco entre 1 397 e 1 415.
  - Shorts: 3,3M$ em 1 509; **7,7M$ em 1 551**; 1,5M$ em 1 563.
- **Realizadas (0xArchive):** ~0,1M$ de longs às 01:30–01:45. Pequenas.
- **OI HL (0xArchive):** 751,6k ETH às 00:00 → 748,8k às 01:00 → 742,9k às 02:00 (−1,2%).
- **CVD HL (0xArchive, 15m):** −1,4M$ às 01:45; +0,2M$ às 02:00 (parcial).
- **Funding:** Scanner −6e-5; 0xArchive horário entre −1,6e-5 e +0,5e-6 desde as 22:00. Não reproduzido; neutro a ligeiramente negativo.
- **Livro HL (agregado a 10):** parede de asks em **1 490 de ~37–45M$** (duas leituras, 02:03 e 02:08), que é exatamente o nível de confirmação. Bids: ~36M$ em 1 470, ~30M$ em 1 460, **~28M$ em 1 410** (coincide com o cluster de longs de 1 421).

### Stop vs ATR e clusters

- **Toque 1 466 → 1 428:** 38 pts = 1,76× ATR 1h, 0,81× ATR 4h. Passa ≥1× ATR 1h.
- **Clusters:** o stop 1 428 fica **acima** do cluster de longs de 1 421 (24,1M$; distância de ~7 pts). ✘ Um varrimento até esse cluster apanha o stop primeiro.
- **Confirmação 1 490 → 1 428:** 62 pts = 2,87× ATR 1h, mas T1 1 525 fica a só 35 pts.

### R:R líquido

| Entrada (stop 1 428, T1 1 525 / T2 1 560) | Bruto | Líquido, ov 0% | Líquido, ov 0,2% | P(T1 antes do stop) |
|---|---|---|---|---|
| Toque 1 466 | 1,55 / 2,47 | 1,34 / 2,18 | **1,25 / 2,04** | 39% |
| Toque 1 470 | 1,31 / 2,14 | 1,13 / 1,90 | 1,06 / 1,79 | 43% |
| Confirmação 1 490 | 0,56 / 1,13 | 0,48 / 1,01 | **0,46 / 0,97** | 64% |
| Toque 1 466, stop corrigido 1 410 (abaixo do cluster 1 421) | 1,05 / 1,68 | 0,93 / 1,52 | 0,89 / 1,45 | 49% |

- **Toque:** falha T1 e T2 líquidos.
- **Confirmação com o stop do Scanner:** falha de forma clara.
- **Stop abaixo do cluster no toque:** piora o R:R.
- **Probabilidade:** o Scanner indica 30–33%; o passeio aleatório dá 39% no toque, mas não reflete a queda recente nem o CVD vendedor.

### CORRIGIR (ETH) — gatilho para reenvio

- **Janela:** só depois do fecho da vela de 1h das 14:00 (pós-CPI).
- **Gatilho:** fecho 1h > 1 490. Entrada ~1 492.
- **Stop:** 1 458, abaixo do mínimo 1 466,2 (34 pts = 1,57× ATR 1h).
- **Alvos:** T1 1 560 (50%, stop para a entrada); T2 1 610.
- **Líquido (ov 0,2%):** **1,59 / 2,82**. Com ov 0,4%: 1,48 / 2,63 (T1 abaixo de 1,5).
- **Reserva:** T1 1 560 fica depois do cluster de shorts de 1 551 (7,7M$). Com T1 1 548 o líquido cai para 1,29. Os alvos têm de ficar nestes níveis.
- **Probabilidade:** ~33%. Passa ≥30%, falha ≥40%.
- **Saída parcial:** combinado ~0,75R (ov 0,2%).
- **Posição já aberta a ~1 466 com stop 1 428:** não há variante de toque que passe. Gerir com a saída parcial e atenção ao varrimento do cluster de 1 421.

## Correlação e ressalvas

- **Correlação BTC/ETH (retornos log de fecho 1h, HL):** 0,90 (48 h), 0,87 (7 dias), 0,90 (30 dias); beta ETH sobre BTC ≈ 0,85–0,93. Não somar os dois longs como oportunidades independentes.
- **Probabilidades:** modelo de passeio aleatório, não estatística histórica.
- **CPI:** a amostra das velas das 13:00 é pequena (30) e mistura dias sem dados macro.
- **Níveis de liquidação projetados:** estimativas a partir de posições e margem; os buckets têm ~196 pts (BTC) e ~6 pts (ETH) e mudam entre snapshots.
- **Versões corrigidas:** são propostas do auditor e precisam de validação técnica antes de serem tratadas como setup.

## Owners

- Market Scanner: ideia (feito).
- Technical Chart Analyst: validação técnica das versões corrigidas (pendente).
- Risk & Verification: veredicto de risco (feito).
- Chief Analyst: síntese, decisão final e ledger.

## Fontes

- **0xArchive (prioritária, só leitura):** níveis de liquidação projetados BTC e ETH (snapshot 02:03), volume de liquidações (15m), CVD (15m), OI e funding HL (horário).
- **API pública HL:** mark/funding/OI atuais, velas 15m/1h/4h/1D (ATR, estrutura, amplitude das velas das 13:00, correlação BTC/ETH), livro agregado.
- **Verificação cruzada:** OKX v5 (preço e funding) e Binance mirror (data-api.binance.vision).
- **GitHub (só leitura):** relatório do Scanner, RV-13 e `rules/team-rules.md`.
