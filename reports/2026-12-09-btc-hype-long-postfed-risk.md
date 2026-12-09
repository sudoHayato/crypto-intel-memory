# Validação de risco — BTC LONG e HYPE LONG pós-Fed (scan urgente 19:15) — 2026-12-09 ~19:16 (Europe/Lisbon, UTC+0)

**Auditor:** Risk & Verification (independente, só leitura)
**Setup de origem:** Market Scanner, scan urgente das 19:15 → [reports/2026-12-09-1915-urgent-scan.md](./2026-12-09-1915-urgent-scan.md)
**Pedido:** Chief Analyst (urgente, <10 min)

| Setup | Veredicto | Convicção |
|---|---|---|
| 1) BTC LONG perps HL/Lighter, entrada 49 300–49 500, inv. fecho 1h < 48 900, alvos 50 500 / 51 050 | **REJEITAR** | **75%** |
| 2) HYPE LONG HL, entrada 61,3–61,9, inv. < 60,3, alvos 63,8 / 65,0 | **REJEITAR** | **70%** |

Default = KILL. A convicção é um juízo do auditor, não uma probabilidade estatística. Sizing é decisão do utilizador; aqui só se avalia a distância ao stop. Dados recolhidos entre 19:14 e 19:16 (Lisboa), 15 min depois da decisão da Fed (19:00).

## Owners por etapa
1. **Geração da ideia:** Market Scanner (scan 19:15).
2. **Validação técnica:** Technical Chart Analyst (não pedida nesta passagem).
3. **Veredicto de risco:** Risk & Verification (este relatório).
4. **Síntese e decisão final / ledger:** Chief Analyst.

---

## 1) BTC LONG — REJEITAR (75%)

### Preço e movimento pós-Fed
- Preço ~49 750: HL mark 49 750, OKX BTC-USDT-SWAP 49 643, Lighter 49 636, **CoinGecko spot 49 729** (+4,6% 24h).
- Vela 1h das 19:00: abre 50 896, mínimo 49 475 às 19:06 (−2,8%), depois recupera para ~49 740.
- A zona de entrada 49 300–49 500 está 250–450 abaixo do preço atual. Para haver fill é preciso nova descida, precisamente para dentro do cluster de liquidações abaixo.

### ATR e stop
| Intervalo | ATR 14 |
|---|---|
| 15m | 345 |
| 1h | 735 |
| 4h | 1 296 |
| 1D | 3 982 |

- Do meio da zona (49 400) até 48 900 há 500 pts = 1,01%: **0,68× ATR 1h**, 1,45× ATR 15m, 0,13× ATR 1D. O stop está dentro do ruído de 1h.
- A invalidação é por **fecho de 1h**, não por toque: uma mecha abaixo de 48 900 não tira a posição, e a saída acontece ao fecho, que pode ficar bem abaixo. A vela das 19:00 teve amplitude de 1 422 pts em minutos. Overshoot plausível de 250–750 pts.

### R:R líquido (custos 0,11% ida-e-volta: taker HL 0,045%×2 + slippage + funding ≈ neutro)
| Entrada | Stop | R:R líq. T1 50 500 | R:R líq. T2 51 050 |
|---|---|---|---|
| 49 300 | 48 900 | 2,52 | 3,73 |
| 49 400 | 48 900 | 1,89 | 2,88 |
| 49 500 | 48 900 | 1,44 | 2,29 |

Sensibilidade ao overshoot do stop por fecho (entrada 49 400):
| Overshoot | R:R líq. T1 | R:R líq. T2 | EV T1 (p 35–40%) | EV T2 (p 35–40%) |
|---|---|---|---|---|
| 0 | 1,89 | 2,88 | +0,01 / +0,15R | +0,36 / +0,55R |
| 250 | 1,30 | 1,98 | −0,19 / −0,08R | +0,04 / +0,19R |
| 400 | 1,10 | 1,67 | −0,27 / −0,16R | −0,06 / +0,07R |
| 740 (≈1× ATR 1h) | 0,81 | 1,23 | −0,37 / −0,28R | −0,22 / −0,11R |

- O R:R bruto do scanner (2,2 / 3,3) confirma-se para a entrada 49 400, mas **líquido e com overshoot realista o T1 fica abaixo de 1,5** e o EV do T1 é negativo.
- A probabilidade de 35–40% é um juízo conservador: fluxo vendedor pós-Fed, cluster abaixo e CPI dentro do hold.

### Liquidações e triggers abaixo de 49k (0xArchive, HL, snapshot 19:13)
- Longs a liquidar: **$18,5M a 49 030**, $6,8M a 49 279, $7,8M a 49 652, $1,2M a 49 155.
- Sell-triggers: **306 BTC (≈$15M) no bucket 49 100**, 41,6 BTC a 48 800.
- Conclusão: um fill na zona coloca o stop 48 900 logo abaixo de **$34M+** de liquidações de longs e sell-stops. É um íman para baixo que atravessa a invalidação.

### Acima (íman de shorts)
- Shorts a liquidar: $13,7M a 51 019, $8,8M a 51 143, $7,5M a 51 392, $10,6M a 51 516 → íman para T2, mas longe.
- Buy-triggers: **223 BTC no bucket 50 100** → resistência entre a entrada e T1.

### Fluxo desde a Fed
- **CVD (0xArchive, HL, bucket 15m das 19:00):** delta −$102,6M (venda taker $267,1M vs compra $164,5M). 19:15 (parcial): −$0,65M.
- **OI (0xArchive, HL):** 44 142 BTC às 19:00 → 42 969 às 19:10 → 43 060 às 19:15 (**−2,5%**). Preço e OI caíram juntos: flush de longs, não construção de shorts que pudesse alimentar um squeeze de alta.
- **Funding (HL):** −0,00055%/h às 19:00 (ligeiramente negativo → ajuda marginalmente os longs; no piso, não é sinal).
- Profundidade do livro HL: ±0,5% ≈ $1,39M bids / $1,10M asks.

### Risco de evento
- CPI amanhã (10-dez) às 13:30 (Lisboa). O hold até 50 500/51 050 provavelmente passa pelo CPI, que pode mover um ATR diário (≈4 000 pts), 8× a distância ao stop.

### A favor (25%)
- Tendência de mínimos mais altos em 4h; flush de longs limpa excesso; funding ligeiramente negativo a favor dos longs; T2 junto do íman de shorts a 51,0–51,5k.

### Condição de reenvio (ideia nova)
- Depois do CPI: varrimento de 49 030–48 900 seguido de **fecho 1h de volta acima de 49 300**, com CVD 1h a virar positivo.
- Stop 48 600 (stop duro, ou stop por fecho com folga abaixo do cluster).
- Alvos 50 500 / 51 050, com R:R líquido ≥ 1,5 já com overshoot.

---

## 2) HYPE LONG — REJEITAR (70%)

### Preço e estrutura
- Preço ~62,2: HL 62,236, OKX HYPE-USDT-SWAP 62,26, **CoinGecko spot 62,25** (+4,3% 24h). Acima da zona 61,3–61,9.
- Vela 1h das 19:00: 63,357 → mínimo 61,959.
- 4h: resistência antiga 61,1–61,8 (08–09/12) agora em possível reteste como suporte. Máximo de hoje 64,975 (13h), seguido de rejeição.

### ATR e stop
- ATR 14: 15m 0,50, 1h 1,12, 4h 2,0.
- Do meio da zona (61,6) até 60,3 há 1,3 = 2,1%: ≈1,16× ATR 1h, 0,65× ATR 4h. Aceitável em ruído, mas a invalidação não diz se é por toque ou por fecho (o scan diz fecho 1h).

### R:R líquido (custos 0,11%)
| Entrada | T1 63,8 | T2 65,0 | Distância ao stop |
|---|---|---|---|
| 61,3 | 2,28 | 3,40 | 1,63% |
| 61,6 | 1,56 | 2,44 | 2,11% |
| 61,9 | 1,10 | 1,82 | 2,58% |

- Alvos conforme o scan do Market Scanner. A um alvo estrutural intermédio de 63,0 (congestão 63,0–63,9), o R:R líquido do meio da zona é 0,97.
- Só a metade inferior da zona chega a ≥1,5 no T1.

### Liquidações e triggers (0xArchive, HL)
- Poucas liquidações de longs entre a zona e 60,3 (≈$2,7M somados em 61,0–61,9).
- Abaixo do stop: $5,3M a 60,62, $8,8M a 60,06, $8,5M a 59,87.
- Sell-triggers: 12,7k HYPE a 60,8; 5,2k a 61,4; 4,6k a 61,8.
- Acima: buy-triggers 1,2k HYPE a 63,8 e 2,6k a 64,9.
- Contexto 08/12: cluster de shorts a liquidar $142,7M a 62,04. O preço já está nessa zona (62,2).
- Funding HL +0,00125%/h (neutro).

### Riscos
- CPI amanhã 13:30 dentro do hold.
- Book fino no HYPE (o scan reporta top-10 ≈ $37k bids / $82k asks).
- Correlação com o BTC: os dois longs são o mesmo risco de mercado.

### Condição de reenvio (ideia nova)
- Depois do CPI: reteste de 61,3–61,6 com **fecho 1h de volta acima de 62,0**.
- Primeiro alvo ≥ 63,8, para R:R líquido ≥ 1,5; stop < 60,3.

---

## Fontes
- **0xArchive (prioritária):** BTC OI history (5m), BTC CVD (15m), mapas de níveis de liquidação BTC e HYPE, mapas de trigger orders BTC e HYPE.
- **CoinGecko (spot, complementar):** BTC $49 729 (+4,58% 24h), HYPE $62,25 (+4,34% 24h).
- **API pública HL:** metaAndAssetCtxs (mark, funding, OI), candles 1m/15m/1h/4h/1d (ATR), fundingHistory, l2Book.
- **OKX v5 e API pública Lighter:** cross-check de preço.
- **Limitação:** o histórico de liquidações BTC do 0xArchive veio truncado pelo gateway e não foi usado. O mapa de triggers não distingue stop-loss de take-profit.

## Registo
- Este relatório: reports/2026-12-09-btc-hype-long-postfed-risk.md
- Secção "Validação Risk" acrescentada a reports/2026-12-09-1915-urgent-scan.md
- Lição: learning/journal-risk-2026-12-09.md
- `journal.md` e `LEDGER.md` não foram tocados.
