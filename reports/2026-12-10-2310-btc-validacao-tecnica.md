# Validação técnica — BTC short reteste da quebra de 47 157 (setup 23:10, 2026-12-10)

Snapshot: 10/12/2026 ~23:05 Lisboa (UTC+0). Fontes: 0xArchive (Hyperliquid e Lighter: velas, OI, funding, CVD, liquidações, níveis de liquidação, livro), OKX BTC-USDT-SWAP (ATR, EMA), reports/2026-12-10-2310-btc-setup.md. Não é aconselhamento financeiro.

## Veredicto
**Condicional, só no toque e só a 47 250** (topo da zona proposta). O resto da zona 47 150–47 250 não cumpre o R:R. Stop corrigido para 47 800 (acima do máximo de 18:00, 47 713, e do cluster de shorts 47 791). T1 46 300 e T2 45 600 mantêm-se. A confirmação (fecho 1h < 47 100) falha o R:R. Convicção 35%.

## Dados (snapshot ~23:05 Lisboa)
- Preço: HL mark 46 973; livro HL mid 46 947,5; OKX 46 948; Lighter mark 46 906.
- Velas 1h HL: 21:00 mín 47 176; 22:00 mín 46 889 / fecho 46 946 (quebra de 47 157); 23:00 (em curso) máx 46 951 / mín 46 651. Nota: o mínimo 46 651 é da vela 23:00, não da 22:00 (mín 46 889).
- Máximos desde a quebra: 47 000 (setup) / 46 951–47 014 nas velas 23:00. Sem reteste de 47 150.
- Suporte 47 157: mínimos 15:00 47 190, 16:00 47 153, 21:00 47 176 (HL).
- Máximo de estrutura acima: 16:00 47 730, 17:00 47 731, 18:00 47 713 (HL).
- ATR (OKX, confirmadas): 1H 557; 4H 1 449.
- EMA (OKX): 1H EMA20 47 787, EMA50 48 121; 4H EMA20 48 050.
- Funding HL: 21:00 +0,0000121; 22:00 +0,0000078; 23:00 −0,0000091 (virou negativo). Lighter +0,000007.
- OI HL: 22:00 43 318 BTC; 23:00 42 831 (−1,1%).
- CVD taker HL 1h: 22:00 −35,8M$; 23:00 +6,5M$.
- Liquidações HL: 22:00 5,0M$ longs; 23:00 4,9M$ longs. 24h: longs 73,2M$ / shorts 3,7M$.
- Níveis de liquidação HL (23:00): shorts 47 603 0,8M; 47 791 4,9M; 47 979 7,8M. Longs 46 477 22,6M; 46 289 8,1M; 45 913 8,1M; 45 725 5,7M; 44 786 41,2M; 43 284 64,3M.

## 1. Zona de reteste
47 150–47 250 fica imediatamente acima do suporte perdido 47 157 e abaixo dos máximos de 16:00–18:00 (47 713–47 731). Faz sentido estrutural como reteste. Ainda não houve reteste.

## 2. Stop
- 47 750 fica acima de 47 713 (18:00), mas abaixo do cluster de shorts 47 791 (4,9M$). **Correção: 47 800.**
- Distância com stop 47 800 (risco + fee 0,07%), ATR 1H 557: entrada 47 250 → 583 = 1,05× ATR 1H. Cumpre ≥1× ATR 1H por pouco.
- Com o stop proposto 47 750: 47 250 → 0,96× ATR 1H (falha por pouco).

## 3. Alvos vs suportes
- T1 46 300 fica abaixo do suporte ~46,5k e dentro/abaixo dos clusters de longs 46 477 (22,6M) e 46 289 (8,1M). Pode haver reação antes; aceitável porque está logo depois do cluster.
- T2 45 600 fica dentro da base 45,5–46,2k e acima do cluster ~45k (44 786, 41,2M).

## 4. R:R líquido (fee 0,07% ida e volta; entre parênteses com 0,10%)
| Entrada | Stop | T1 46 300 | T2 45 600 |
|---|---|---|---|
| Toque 47 150 | 47 750 | 1,29 | 2,40 |
| Toque 47 200 | 47 750 | 1,49 | 2,69 |
| Toque 47 250 | 47 750 | 1,72 | 3,03 |
| **Toque 47 250** | **47 800** | **1,57 (1,51)** | **2,77 (2,68)** |
| Confirmação 47 100 | 47 800 | 1,05 | 2,00 |
| Confirmação 47 150 | 47 800 | 1,20 | 2,22 |

Limiares: ≥1,5 no T1 e ≥2,5 no T2.
- Só a entrada 47 250 passa em ambos os alvos com o stop 47 800. A 47 200 e 47 150 falham. **Entrada: apenas 47 250.**
- Confirmação: falha. Retirar.

## 5. Setups armados anteriores (mínimo 46 651)
- **Toque 15:10 a 48 050 (stop 48 900, T1 46 600, T2 45 600):** máximo da vela 15:00 HL 48 013 < 48 050 → **não preenchido**. T1 46 600 não atingido (46 651).
- **RV-17 B (~47 850, stop 48 600, T1 46 300):** acionado no fecho 14:00 (47 850), não stopado (máximos posteriores ≤ 47 731). T1 46 300 não atingido (46 651, faltaram ~350).
- **Toque 48 250–48 350 (stop 49 000, T1 47 000, T2 46 200):** preenchido (máximos 11:00–14:00 até 48 777). **T1 47 000 atingido** (22:00 mín 46 889). Aplicar parcial de 50% no T1 e mover o stop para a entrada (~48 300). T2 46 200 não atingido.

## Gatilho corrigido
- **Ativo / direção:** BTC short (HL; Lighter alternativa).
- **Condição:** reteste do suporte perdido 47 157 até 47 250, com rejeição.
- **Entrada:** limite short 47 250 (apenas este nível).
- **Stop:** 47 800.
- **Alvos:** T1 46 300 (sair 50%, mover stop para a entrada); T2 45 600.
- **Invalidação:** fecho 1h acima de 47 400 antes da entrada; stop 47 800 depois.
- **Janela:** 10/12 a partir da vela das 23:00 → 12/12 23:00 Lisboa.
- **Sem entrada por confirmação.**
- **Probabilidade / convicção:** 35%.
