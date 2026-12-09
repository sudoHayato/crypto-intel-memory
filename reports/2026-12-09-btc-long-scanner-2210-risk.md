# RV-13 — BTC perp LONG (Market Scanner 22:10) — auditoria de risco

_Risk & Verification — 2026-12-09 ~22:07 (Europe/Lisbon). Só leitura. Não é aconselhamento financeiro._
Ideia auditada: `reports/2026-12-09-2210-btc-setup.md`.

## Veredictos

| Entrada | Veredicto | Convicção |
|---|---|---|
| Toque: limite 49 150, stop 48 350, T1 50 650, T2 51 700 | **AGUARDAR** | 75% |
| Confirmação: fecho 1h > 51 100 + reteste 50 850 aguentado, entrada ~50 950, stop 50 100, T1 52 400, T2 53 600 | **AGUARDAR** | 75% |

- **Toque:** o R:R líquido falha os dois limiares (T1 **1,36** < 1,5; T2 **2,40** < 2,5, com 0,2% de overshoot no stop). Os ~1,7/2,9 do Scanner são **brutos** (1,88 / 3,19). O stop 48 350 fica dentro da zona de longs a liquidar entre 48,1k e 48,9k e não protege de uma vela do CPI. Probabilidade de chegar ao T1 antes do stop: **~35%**, que falha ≥40% e passa ≥30%.
- **Confirmação:** o R:R líquido dá **T1 1,24** e **T2 2,36**. Falha. A entrada coincide com a zona do short pós-CPI (50 819–51 126). Probabilidade: **~37%**, que falha ≥40% e passa ≥30% (no limite do intervalo 30–35% da regra D).
- A tese (comprar o sweep da base do range 49 025–51 059, ou o breakout com reteste acima de 51,1k) **não está errada**. Falham os parâmetros e o momento (CPI 10/12 13:30 Lisboa). Nenhuma versão corrigida passa o R:R e a regra do stop ao mesmo tempo, por isso fica AGUARDAR e não CORRIGIR.

## Dados de mercado (22:00–22:07 Lisboa)

- **Preço:** HL mark 50 127 (oracle 50 150); OKX 50 121; Binance mirror 50 142.
- **Estrutura:** desde as 17:00 o preço anda entre 49 025 e 51 059. Houve sweeps em 49 025 (19:30) e 49 199 (20:20). Às 21:30 houve novo mínimo em 49 513 e o preço voltou a ~50,1k.
- **ATR14 (HL, velas fechadas):** 1h ≈ 752, 4h ≈ 1 723, 1D ≈ 3 745.
- **Funding HL (0xArchive):** entre −0,0015% e +0,0011% por hora nas últimas 8h, ou seja, neutro. Às 22:00 estava em +0,0008%. Lighter (0xArchive): +0,0002%.
- **OI HL (0xArchive):** 44,56k BTC às 18:00 → 43,39k às 19:00 → 44,42k às 20:00 → **43,53k às 22:00**. OI e preço estão planos: não há longs novos a entrar.
- **OI Lighter (0xArchive):** 90,3M$, um pouco abaixo dos 92,0M$ das 20:00.
- **CVD HL (0xArchive):** −113M às 19:00, +114M às 20:00, **−43M às 21:00** (vendedores).
- **Liquidações realizadas HL (0xArchive):** 19:00 ≈ 11,0M$ de longs; 20:00 ≈ 22,7M$ de longs e 9,2M$ de shorts; 21:00 ≈ 0,9M$ de longs.

## Liquidações projetadas HL (0xArchive, snapshot 22:03)

- **Longs abaixo:** 16,5M$ em 49 127, 11,5M$ em 48 627 e 6,7M$ em 48 127. Cerca de 41M$ entre 48,1k e 49,4k. Muito mais abaixo: 43,6M$ em 46,4k e 112M$ em 45,6k.
- **Shorts acima:** 8,2M$ em 50 377, 6,5M$ em 50 627 e 14,2M$ em 50 877. Cerca de 66M$ entre 51k e 53k (13,9M$ em 51,6k; 15,0M$ em 52,4k). Cerca de 106M$ entre 53,6k e 54,9k.
- **Leitura para o toque:** a entrada 49 150 fica praticamente em cima do cluster de longs de 49 127. O caminho até ao stop 48 350 atravessa 48 627 (11,5M$), e 48 127 fica logo abaixo do stop. É uma zona onde uma cascata de liquidações de longs pode arrastar o preço para lá do stop.
- **Leitura para os alvos:** o T1 do toque (50 650) fica antes do cluster de shorts de 50 877, mas o T2 (51 700) e os alvos da confirmação (52 400 / 53 600) atravessam clusters de shorts entre 51k e 53k.

## Livro HL (API pública, agregado a 100)

- **Bids:** 28,7M$ entre 50,0k e 50,1k; 28,3M$ entre 49,9k e 50,0k; 10,8M$ entre 49,1k e 49,2k.
- **Asks:** 26,3M$ entre 50,2k e 50,3k; 14,1M$ entre 51,1k e 51,2k; 9,4M$ entre 51,7k e 51,8k.
- Liquidez funda dos dois lados; não é um problema para este setup.

## R:R líquido e stop vs ATR

Custos: taker HL 0,045% × 2, slippage 0,03% por perna, funding ≈ 0. Overshoot no stop de 0,2% (numa vela do CPI pode ser maior).

| Entrada | Stop | R:R líq. T1 | R:R líq. T2 | Stop vs ATR 1h / 4h | 50% no T1 → BE (resto) |
|---|---|---|---|---|---|
| Toque 49 150 | 48 350 | **1,36** | **2,40** | 1,06× / 0,46× | 0,62R |
| Toque 49 150, overshoot 0,4% | 48 350 | 1,24 | 2,19 | — | 0,56R |
| Toque 49 150, sem overshoot | 48 350 | 1,51 | 2,65 | — | 0,68R |
| Confirmação 50 950 | 50 100 | **1,24** | **2,36** | 1,13× / 0,49× | 0,55R |
| Confirmação no reteste 50 850 | 50 100 | 1,47 | 2,70 | 1,00× / 0,44× | 0,66R |
| Confirmação, entrada pior 51 100 | 50 100 | 0,96 | 1,94 | 1,33× / 0,58× | 0,42R |

- **Saídas parciais (50% no T1, stop para a entrada):** com o resto a sair no breakeven, o resultado combinado é ~0,6R nos dois modos. O plano reduz o ganho esperado, porque corta a cauda que justifica o T2.
- **Stop do toque (48 350):** 800 pts = 1,06× ATR 1h, no limite da regra ≥1× ATR do timeframe de entrada. Está abaixo do mínimo do sweep (49 025), mas **não para lá dos clusters de longs** entre 48,1k e 48,9k (a invalidação é por fecho de 1h, e o pavio pode atravessá-lo).
- **Stop da confirmação (50 100):** 850 pts = 1,13× ATR 1h, mas fica **dentro** do mínimo do sweep das 21:30 (49 513).

## Probabilidade (T1 antes do stop)

- Modelo: passeio aleatório, P = distância ao stop / (distância ao stop + distância ao T1). Sem tendência: toque ~35%, confirmação ~37%.
- O Scanner indicou ~33% e ~30%.
- **Limiar ≥40% (anterior):** as duas falham.
- **Limiar ≥30–35% (ajuste temporário da regra D, 09/12 ~21:30):** as duas passam, mas o R:R líquido continua a falhar, e o R:R não desce. O veredicto continua AGUARDAR nos dois casos.

## Risco do CPI (10/12, 13:30 Lisboa)

- Se a ordem limite em 49 150 ficar ativa durante a noite, pode ser executada **na própria vela do CPI**.
- A vela de 1h da Fed, às 19:00, teve um intervalo de 1 872 pts (50 897 → 49 025). Isso é mais do que a distância do limite ao stop (800) e mais do que a do mínimo de 49 025 ao stop (675). Um sweep do CPI até 48,1–48,3k pode executar a entrada e o stop na mesma hora.
- Na confirmação, o gatilho e o reteste também podem acontecer dentro da volatilidade do CPI, com falsos rompimentos dos dois lados.
- Regra D: não entrar antes do evento; os gatilhos ficam ativos logo depois de fechar a vela do evento.

## Conflito com o short pós-CPI

- O short pós-CPI tem entrada no toque em 50 819–51 126 e stop em 53 000–53 100.
- A entrada da confirmação (~50 850–50 950, gatilho fecho 1h > 51 100) fica **dentro** dessa zona.
- Os alvos da confirmação (52 400 / 53 600) atravessam o stop do short.
- São apostas opostas na mesma zona. Só uma pode ser válida, e isso deve ser decidido depois de fechar a vela do CPI.

## Porque não há versão corrigida

| Variante testada | R:R líq. T1 | R:R líq. T2 | Stop vs ATR 1h |
|---|---|---|---|
| Toque 49 150, stop 48 050 (abaixo do cluster 48 127), T 51 050 / 52 400 | 1,36 | 2,38 | 1,46× |
| Toque 49 150, stop 48 050, T 50 650 / 51 700 | 1,05 | 1,85 | 1,46× |
| Toque 49 150, stop 47 900 | 0,94 | 1,66 | 1,66× |
| Confirmação 50 850, stop 49 800 (abaixo de 49 513) | 1,22 | 2,24 | 1,26× |

Para cumprir a regra do stop (além da estrutura e dos clusters, ≥1× ATR), o stop tem de descer e o R:R líquido cai abaixo dos limiares. Puxar os alvos para cima põe-nos dentro dos clusters de shorts entre 51k e 53k e baixa a probabilidade. Por isso não há uma correção que passe.

## Gatilhos para reavaliar (só depois de fechar a vela de 1h do CPI, 10/12 14:30 Lisboa)

- **Toque:** sweep de 49,0–49,1k com reclaim e fecho de 1h acima de 49,3k; entrada ~49 300.
  - O stop teria de ficar abaixo de 48 127 (~48 000). Com isso, o R:R ao T1 50 650 não chega a 1,5.
  - Só faz sentido se houver um alvo acima de 51,6k com espaço livre, sem clusters de shorts pelo meio.
- **Confirmação:** só depois de se resolver o conflito com o short. Exige fecho de 1h acima de 51,1k **depois do CPI**, com reteste de 50 850 aguentado.
  - O stop teria de ficar abaixo de 49 513, e os alvos 52 400 / 53 600 teriam de continuar livres.
  - Mesmo assim, com o stop nesse sítio o R:R do T1 fica abaixo de 1,5.
- **Invalidação comum:** fecho de 1h abaixo de 48 127.

Sem sizing: é decisão do utilizador.

## Owners

- Market Scanner: ideia (feito).
- Risk & Verification: veredicto de risco (feito).
- Chief Analyst: síntese, decisão final e ledger.

## Fontes

- **0xArchive (prioritária, só leitura):** funding HL (histórico horário), OI HL (histórico horário), níveis de liquidação projetados, volume de liquidações, CVD, resumo da Lighter (mark, funding, OI).
- **API pública HL:** mark/funding/OI atuais, velas 15m/1h/4h/1D (ATR e estrutura), livro agregado.
- **Verificação cruzada de preço:** OKX v5 e Binance mirror (data-api.binance.vision).
- **GitHub (só leitura):** relatório do Scanner e `rules/team-rules.md`.

## Limitações

- A probabilidade é um modelo de passeio aleatório, não uma estatística histórica.
- O overshoot do stop é uma estimativa; numa vela do CPI pode ser maior.
- Os níveis de liquidação projetados são estimativas a partir das posições e da margem.
