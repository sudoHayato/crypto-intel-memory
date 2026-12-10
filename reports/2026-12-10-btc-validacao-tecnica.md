# Validação técnica — BTC short continuação (setup 09:10, 2026-12-10)

Snapshot: 10/12/2026 ~09:02 Lisboa (UTC+0). Fontes: 0xArchive (Hyperliquid e Lighter: velas, OI, funding, CVD, liquidações, níveis de liquidação, livro), OKX BTC-USDT-SWAP (ATR, EMA, RSI), reports/2026-12-10-0910-btc-setup.md. Não é aconselhamento financeiro.

## Veredicto
**Condicional, só na entrada no toque (metade superior da zona, 48 250–48 350), sem entrada antes das 14:00 de 10/12.** A entrada por confirmação (fecho 1h < 47 900) não cumpre o R:R e deve ser retirada. Stop 49 000 mantém-se. T2 corrigido para 46 200 (topo da base 45 500–46 200). Convicção 33%.

## Dados (snapshot ~09:02 Lisboa)
- Preço: HL mark 47 659; Lighter 47 586,5; OKX 47 520.
- Vela 1h 08:00: HL máx 48 488 / mín 47 500 / fecho 47 596; OKX mín 47 478,8 / fecho 47 603,4; Lighter mín 47 498,8 / fecho 47 602,4. Vela 07:00 fechou 48 458 (HL), ainda acima de 48 350.
- ATR (OKX, velas confirmadas): 1H 662; 4H 1 546.
- EMA (OKX): 1H EMA20 48 999, EMA50 48 575, EMA200 50 769; 4H EMA20 48 360, EMA50 50 049, EMA200 60 681.
- RSI 14 (OKX): 1H Wilder 34,3 (média simples 17,3); 4H Wilder 49,7.
- Funding HL: 07:00 +0,0000119; 08:00 −0,0000038; 09:00 −0,0000166. Premium −0,00065. Lighter funding +0,000012.
- OI HL: 07:00 45 062 BTC; 08:00 44 905; 09:00 44 086 (−819 BTC, −1,8% na hora da queda).
- CVD taker HL 1h: 07:00 −22,0M$; 08:00 −138,8M$; 09:00 +0,1M$.
- Liquidações HL: 08:00 29,4M$ de longs (0 shorts). 24h: longs 89,2M$ / shorts 68,6M$.
- Níveis de liquidação HL (09:00): shorts 47 688 1,8M; 48 259 1,2M; 48 640 3,2M; 48 830 0,8M; 49 021 0,6M; 49 211 1,4M; 50 163 10,3M; 50 353 13,2M. Longs 47 117 10,6M; 46 546 36,9M; 46 165 2,9M.
- Livro HL: só 20 níveis junto ao mid (~47 537), sem informação útil sobre a zona 48 150–48 350.

## 1. Stop 49 000
- Distância à entrada (risco + fee 0,07% ida e volta), ATR 1H 662:
  - Toque 48 150: 884 = 1,34× ATR 1H.
  - Toque médio 48 250: 784 = 1,18× ATR 1H (0,51× ATR 4H).
  - Toque 48 350: 684 = 1,03× ATR 1H (no limite).
  - Confirmação 47 900: 1 134 = 1,71× ATR 1H.
- Estrutura: 49 000 fica acima dos máximos de 06:00–07:00 (48 874 / 48 870 HL) e da invalidação 48 800, mas abaixo do máximo de 02:00 (49 220).
- Clusters de shorts: fica acima de 48 640 (3,2M) e 48 830 (0,8M); o nível 49 021 (0,6M) está praticamente no stop. Os clusters grandes de shorts estão em 50 163–50 353 (23,5M), longe.
- Subir o stop para 49 300 (acima de 49 220) estraga o R:R do toque médio (T1 1,12 / T2 2,04). **Manter 49 000.**

## 2. Relação com os setups anteriores
- **Long (a)** (reteste 48 800–48 900, cancelar com fecho 1h < 48 350): **cancelado**. A vela 1h 08:00 fechou em 47 596 (HL) / 47 603 (OKX), abaixo de 48 350.
- **Short anterior do relatório 06:10** (toque 49 050–49 150): nunca preenchido; o próprio setup 09:10 manda cancelar.
- **Short B** (reteste falhado ≥ 48 900 + fecho 1h < 48 650, entrada ~48 620, stop 49 300, T1 47 150, T2 46 250): a condição de reteste ≥ 48 900 nunca ocorreu (máximos 06:00–07:00 de 48 874 / 48 870). R:R líquido 2,01 / 3,27, mas exige uma subida de ~1 070 a partir de 47 550. **Substituído pelo novo short; não manter os dois.**
- **Short A** (toque 49 150, stop 49 900, T1 47 650, T2 46 700): R:R líquido 1,87 / 3,08, mas está ~1 600 acima do preço e acima de 49 220. **Cancelar / substituído.**

## 3. Risco de squeeze
- A favor de squeeze: funding HL negativo (−0,0000166) e premium negativo (−0,00065), ou seja, shorts a pagar; RSI 1H 34 (Wilder) / 17 (simples), sobrevendido; preço 1,98× ATR 1H abaixo da EMA20 1H (48 999) e 1,44× abaixo da EMA50 1H (48 575).
- Contra squeeze imediato: OI a descer (−1,8%) com 29,4M$ de longs liquidados na vela 08:00 — desalavancagem de longs, não acumulação clara de shorts; clusters de shorts próximos pequenos (47,7k–49,2k somam ~8M); 4H RSI ~50, 4H a 0,5× ATR 4H da EMA20.
- Leitura: risco de ressalto moderado. Um ressalto até 48 150–48 350 é precisamente a entrada no toque; o perigo é um ressalto que atravesse 48 800–49 000.

## 4. R:R líquido (fee 0,07% ida e volta)
| Entrada | Stop | T1 47 000 | 46 550 | 46 200 | T2 46 000 |
|---|---|---|---|---|---|
| Toque 48 150 | 49 000 | 1,26 | 1,77 | 2,17 | 2,39 |
| Toque médio 48 250 | 49 000 | 1,55 | 2,13 | 2,57 | 2,83 |
| Toque 48 350 | 49 000 | 1,92 | 2,58 | 3,09 | 3,39 |
| Confirmação 47 900 | 49 000 | 0,76 | 1,16 | 1,47 | 1,65 |

Limiares: ≥1,5 no T1 e ≥2,5 no T2.
- Toque: passa na média (1,55 / 2,57 até 46 200) e no topo da zona; **falha no fundo da zona (48 150)**. Por isso restringir a limit a 48 250–48 350.
- Confirmação a 47 900: falha em todos os alvos. Retirar.
- T2 46 000 está dentro da base 45 500–46 200 e abaixo do cluster de longs 46 546 (36,9M). **T2 corrigido para 46 200**; 46 000 fica só como extensão se a base ceder.
- T1 47 000 fica junto ao cluster de longs 47 117 (10,6M), aceitável.

## Gatilho corrigido
- **Ativo / direção:** BTC short (HL).
- **Condição:** depois das 14:00 de 10/12 (fecho da vela 1h das 13:00, a do CPI) (pós-CPI), ressalto até à zona 48 250–48 350 (suporte 48 350 quebrado) sem fecho 1h acima de 48 800.
- **Entrada:** limite short 48 250–48 350 (não abaixo de 48 250).
- **Stop:** 49 000.
- **Alvos:** T1 47 000 (sair 50%, mover stop para a entrada); T2 46 200.
- **Invalidação:** fecho 1h acima de 48 800 (cancela antes da entrada); stop 49 000 depois da entrada.
- **Janela:** 10/12 14:00 → 11/12 14:00 Lisboa.
- **Sem entrada por confirmação** (fecho 1h < 47 900): R:R líquido 0,76 / 1,65.
- **Probabilidade / convicção:** 33% (dentro do limiar temporário de 30–35%).
