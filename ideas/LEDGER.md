# Ledger de ideias

Status: `ideia` (por validar) · `validado` (passou Técnico + Risco, apresentado) · `borderline` (em observação) · `morto`.
Owner do status: Chief Analyst. Datas e horas em hora de Lisboa.

| Data | Ideia | Origem | Status | Evidência | Lição |
|---|---|---|---|---|---|
| 2026-12-03 | ETH SHORT (wallet 0xbbcb0c0a…6f30, ~$1 687) | Hyperliquid Smart Money | morto | Técnico: sem setup (80%). Risco: AGUARDAR; entrada tardia, sinais de squeeze, short possivelmente hedge (13% do nocional numa conta net long). Síntese: reports/2026-12-03-sintese-eth-short.md | Um short pequeno numa conta net long pode ser hedge, não tese. Confirmar o peso no book antes de seguir. |
| 2026-12-04 | BTC LONG condicional (5/10 wallets, média ~52 196) | Lighter Smart Money | morto | Técnico: sem long agora (30%). Risco: AGUARDAR (70%). As condições não se cumpriram: o preço perdeu os 50k e os 49k e caiu para ~45 200 a 05/12, invalidando os dois cenários condicionais. Síntese: reports/2026-12-04-sintese-btc-long.md | O kill estava certo. Smart money a comprar o novo mínimo de 30d em tendência forte vendedora, com invalidação em cima de uma cascata de liquidações, não chega. Exigir sweep + reclaim confirmado. |
| 2026-12-05 | BTC LONG condicional (5 wallets top 13, média ~45 740) | Lighter Smart Money | morto | Risco (06/12 ~12:00): REJEITAR 80%. A invalidação de 44 000 foi atingida a 05/12 10:15 (mínimo 40 806). O notional das wallets caiu 53% e a #2 stopou a ~41 930. Técnico: não entregou (interrompido). Ver reports/2026-12-06-btc-long-risk.md | 2.º dia seguido de smart money a apanhar a faca: a invalidação caiu em ~1h30. Em tendência forte vendedora, ignorar compras de queda sem reclaim confirmado, mesmo com várias wallets alinhadas. |
| 2026-12-06 | BTC LONG em reteste (breakout de 45 400, entrada 46 000–46 100) | Market Scanner | morto | Risco (20:13): REJEITAR 70%. O stop (45 650) contradiz a tese (45 400 como suporte) e vale 0,45× o ATR 1h, em cima de um cluster de sell-triggers. CVD vendedor desde o breakout (HL −$66M, spot −$60M). R:R líquido 1,5–2,0 para ~30–37% de probabilidade de TP1. Downtrend de fundo (−31% em 4d). Ver reports/2026-12-06-btc-long-retest-risk.md | O stop tem de ficar abaixo do nível que a tese diz que aguenta, e acima do ruído (≥1× ATR). Um squeeze de shorts sem fluxo comprador a seguir não é reversão. |
| 2026-12-07 | MU SHORT (convicção da origem 35%) | Lighter Smart Money | borderline | Não foi a Técnico nem a Risco; convicção baixa. Ver ideas/2026-12-07-lighter-smart-money.md | — |
| 2026-12-07 | NVDA SHORT (borderline na origem) | Lighter Smart Money | borderline | Não foi a Técnico nem a Risco. Ver ideas/2026-12-07-lighter-smart-money.md | — |
| 2026-12-07 | HYPE LONG (convicção da origem 30%) | Lighter Smart Money | borderline | Não foi a Técnico nem a Risco; convicção baixa. Ver ideas/2026-12-07-lighter-smart-money.md | — |
| 2026-12-07 | STRK SHORT (wallet 0x888e…6d77, entrada média 0,0577, ~$1M) | Hyperliquid Smart Money | morto | Técnico (09:40): sem setup agora (30%); só condicional (Plano A reteste 0,062–0,066 50%). Risco (09:46): REJEITAR 75%. Preço 0,0560 já abaixo da entrada da wallet, a meio do range; sem stop usável (R:R 0,2–1,2, ATR 1h 8,8%); funding negativo há 5 dias, 49% do OI short nos 9 maiores, asks finos (squeeze); liquidez fraca (29 bp para $100k). Ver reports/2026-12-07-strk-validacao-tecnica.md e reports/2026-12-07-strk-short-risk.md | Uma wallet de elite sem stop e com horizonte de semanas não dá uma entrada para nós: a convicção dela não substitui uma invalidação próxima. Em short contra-tendência com funding negativo e shorts lotados, esperar rejeição confirmada. |

## Em observação (gatilhos para nova submissão, não são calls)
- BTC: sweep e reclaim de 45 400–45 700 com fecho 1h acima de 46 000, CVD perp e spot ≥0 e stop abaixo de 45 300; ou fecho 4H acima de 47 340 com reteste de 46 800–47 000 e stop abaixo de 46 400.
- STRK short: rejeição de 0,0650–0,0665 com fecho 1h abaixo de 0,0625 e stop em 0,0735; ou fecho 4H abaixo de 0,0522 com reteste falhado. Invalida com fecho 4H acima de 0,07275. Unlock a 15-dez a favor.

## Paper hypotheticals
_Nenhum por agora. Só se regista para ideias de alta qualidade ou borderline que o utilizador decida não executar._
