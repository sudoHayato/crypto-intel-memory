# Validação técnica — BTC short reteste pós-CPI (setup 15:10, 2026-12-10)

Snapshot: 10/12/2026 ~15:09–15:10 Lisboa (UTC+0). Fontes: 0xArchive (Hyperliquid e Lighter: velas, OI, funding, CVD, liquidações, níveis de liquidação, livro), OKX BTC-USDT-SWAP (ATR), reports/2026-12-10-1510-btc-setup.md. Não é aconselhamento financeiro.

## Veredicto
**Condicional, só no toque, com limite a 48 050 (a 48 000 o R:R ao T1 é 1,46 e falha).** Stop corrigido para 48 900 (acima do máximo pós-CPI 48 777 e do cluster de shorts 48 851). T1 corrigido para 46 600 (antes do cluster de longs 46,4–46,6k); T2 45 600 mantém-se, mas está dentro da base 45,5–46,2k. A entrada por confirmação (fecho 1h < 47 800) falha o R:R. Convicção 33%.

## Dados (snapshot ~15:09 Lisboa)
- Preço: HL mark 47 454 (15:09); livro HL mid 47 609,5 (15:10); OKX 47 662; Lighter mark 47 568.
- Velas 1h HL: 13:00 máx 48 777 / fecho 48 127; 14:00 máx 48 694 / fecho 47 850; 15:00 (em curso) máx 47 956 / mín 47 282.
- Lighter 1h: 13:00 máx 48 826; 14:00 fecho 47 868; 15:00 máx 47 950.
- OKX 1h: 13:00 máx 48 800; 14:00 fecho 47 862; 15:00 mín 47 301.
- ATR (OKX, confirmadas): 1H 635; 4H 1 508.
- Funding HL: 13:00 +0,0000123; 14:00 +0,0000124; 15:00 −0,0000014. Lighter +0,000012.
- OI HL: 12:00 42 734 BTC; 14:00 43 678; 15:00 43 525.
- CVD taker HL 1h: 14:00 +2,0M$; 15:00 −83,4M$.
- Liquidações HL: 15:00 4,2M$ de longs. 24h: longs 94,5M$ / shorts 28,2M$.
- Níveis de liquidação HL (15:05): shorts 48 089 1,1M; 48 660 4,7M; 48 851 4,1M; 49 041 2,6M. Longs 47 137 8,6M; 46 566 22,0M; 46 375 17,2M; 44 661 63,5M.
- Livro HL: 20 níveis junto ao mid; asks 47 619 (19,9 BTC) e 47 626 (30,8 BTC) — oferta próxima, sem leitura para a zona 47 900–48 050.

## 1. Zona de reteste e stop
- Zona 47 900–48 050: é o suporte 47 879/47 900 perdido (mínimo da vela 13:00) e está logo abaixo do fecho 14:00 (47 850 é quase o fundo da zona). Faz sentido como reteste, mas a vela 15:00 já fez máximo em 47 956 (HL) — a zona já foi tocada uma vez.
- Stop 48 800: só 23 acima do máximo pós-CPI 48 777 (HL) e abaixo do cluster de shorts 48 851 (4,1M$). Na OKX o máximo 13:00 foi 48 800 e na Lighter 48 826. **Não está além da estrutura nem do cluster.**
- Distância (risco + fee 0,07%), ATR 1H 635: toque 47 900 → 934 = 1,47×; 47 975 → 859 = 1,35×; 48 050 → 784 = 1,23×; confirmação 47 800 → 1 033 = 1,63×. Cumpre ≥1× ATR 1H, mas só 0,5–0,7× ATR 4H.
- **Correção: stop 48 900**, acima de 48 777/48 826 e do cluster 48 851.

## 2. Alvos vs suportes
- T1 46 400 fica dentro dos clusters de longs 46 566 (22,0M$) e 46 375 (17,2M$), junto ao suporte ~46,5k. Risco de reação antes do alvo. **T1 corrigido para 46 600**, antes do cluster.
- T2 45 600 está dentro da base 45,5–46,2k; clusters de longs a 45 613 (3,0M) e 45 423 (5,0M) são pequenos. Mantém-se, com risco de reação na base.

## 3. R:R líquido (fee 0,07% ida e volta)
| Modo | Stop | T1 46 400 | T1 46 600 | T2 45 600 |
|---|---|---|---|---|
| Toque 47 900 | 48 800 | 1,57 | 1,36 | 2,43 |
| Toque médio 47 975 | 48 800 | 1,80 | 1,56 | 2,73 |
| Toque 48 050 | 48 800 | 2,06 | 1,81 | 3,08 |
| Toque 48 000 | 48 900 | 1,68 | 1,46 | 2,53 |
| Toque 48 050 | 48 900 | 1,83 | 1,60 | 2,73 |
| Confirmação 47 800 | 48 800 | 1,32 | 1,23 | 2,10 |
| Confirmação 47 750 | 48 900 | 1,11 | 1,03 | 1,79 |

Limiares: ≥1,5 no T1 e ≥2,5 no T2.
- Toque: passa no meio e no topo da zona; no fundo (47 900) o T2 falha (2,43) e o T1 46 600 falha.
- Confirmação: falha em todos os casos. Retirar.

## 4. Modo preferido
**Toque**, limite a 48 050, stop 48 900, T1 46 600, T2 45 600.

## Reconciliação com setups armados
- **RV-17 B (confirmação ~47 850, stop 48 600, T1 46 300, T2 45 500):** o máximo 48 777 foi na vela 13:00, antes do fecho 14:00 (47 850) que confirmou o gatilho. Depois disso o máximo foi 47 956, abaixo de 48 600: **não foi stopado**. Se a entrada era no fecho 14:00 (~47 850), **foi acionada**; se era limite a 47 850, a vela 15:00 (máx 47 956) também a encheria. R:R líquido com stop 48 600: 1,94 / 2,96. O stop 48 600 fica abaixo do máximo 48 777 — estruturalmente fraco; se ainda não preenchido, alinhar com 48 900 (aí R:R 1,40 / 2,14, falha).
- **Toque 48 250–48 350 (stop 49 000, T1 47 000, T2 46 200):** o preço atravessou a zona nas velas 11:00 (máx 48 307), 12:00 (48 432), 13:00 (48 777) e 14:00 (48 694). **Preenchido se a ordem estava colocada.** Stop 49 000 não tocado; T1 47 000 não atingido (mínimo 47 282). R:R líquido 1,73 / 2,82.
- Invalidação por fecho 1h > 48 800: nenhum fecho 1h acima (máximo de fecho 48 220 às 12:00). Não invalidado.
- Sobreposição: o novo toque e os setups anteriores são todos shorts BTC. Contar como uma só exposição.

## Gatilho corrigido
- **Ativo / direção:** BTC short (HL).
- **Condição:** reteste do suporte perdido 47 900, com rejeição na zona 48 000–48 050.
- **Entrada:** limite short 48 050 (a 48 000 falha o R:R mínimo no T1).
- **Stop:** 48 900.
- **Alvos:** T1 46 600 (sair 50%, mover stop para a entrada); T2 45 600.
- **Invalidação:** fecho 1h acima de 48 800 antes da entrada; stop 48 900 depois.
- **Janela:** 10/12 a partir da vela das 14:00 (pós-CPI) → 11/12 14:00 Lisboa.
- **Sem entrada por confirmação.**
- **Probabilidade / convicção:** 33%.
