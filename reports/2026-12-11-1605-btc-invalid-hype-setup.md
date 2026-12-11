# 2026-12-11 16:05 (Europe/Lisbon) - BTC condicional invalidada / HYPE short borderline

Fontes: 0xArchive MCP (HL get_summary, get_candles, Lighter summary), API publica Hyperliquid info (candles, l2Book, metaAndAssetCtxs). Sem sizing.

## 1. BTC - condicional anterior (short, toque 46150-46300, stop 46800)
- Toque: 15:15 UTC (15m) max 46342 -> zona tocada.
- INVALIDADA por stop: 15:45 max 46974 > stop 46800 (fecho 1h 15h 46684, abaixo de 46800, mas wick acima do stop). Minimo do dump 45652 (T1 45400 nao atingido).
- Estado agora: BTC ~46600 (HL mark 46615, Lighter 46585), funding HL 5.6e-6, Lighter 1.2e-5, OI HL 41907 BTC, liq 24h 40.1M$ (32.1M longs). ATR 1h(24h) ~503.
- Sem ideia nova: short no reteste 46850-46970 daria R:R liquido <1.5 ao T1 com stop >=1xATR; long reclaim R:R<1. Veredicto BTC: sem trade.

## 2. HYPE (Hyperliquid) - short BORDERLINE ~30%
- Contexto: 4h em queda de 64.97 (9 dez) para 57.455 (min 14h UTC, vol 32.7M$ vs ~6M$ tipico); fecho 1h 14h 57.618 e bounce para 58.629; agora 58.27. Mov 24h -7.2% (HL ctx), OI ~1.08B$, vol 24h ~300M$, funding +5.0e-6, liq 24h 3.1M$ so longs.
- Liquidez: book ~180k$/lado a +-0.5%; spread normal.
- Plano: venue Hyperliquid, short, horizonte horas-2 dias.
  - Entrada no toque: 58.90-59.20 (origem do dump 13h/14h).
  - Entrada apos confirmacao: fecho 1h <58.2 NAO cumpre R:R (T1 ~57.2 => ~1.0) -> so toque.
  - Stop 59.75 (acima de 59.465 max 10h e >=1xATR 0.67).
  - T1 57.60 (parcial), T2 56.40.
  - R:R liq ~1.6 T1 / ~3.2 T2 (entrada 59.0, taxas descontadas ~).
  - Invalida: fecho 1h >59.75.
- Prob ~30% (tendencia 4h descendente, mas dump ja estendido e bounce em curso).

## 3. ENA (sem mudanca material)
- Short borderline anterior (stop 0.0970): 15h max 0.096283 (sem stop), min 0.094067, preco 0.0956, T1 0.0925 nao atingido. Book ~25-35k$/lado (fino). Mantem-se ~30%.

## Movers 24h HL (vol>5M$): VVV -14.1% (OI 51M$, vol 18M$), ALGO +9.7% (vol 7M$), ZEC -7.5%, HYPE -7.2%, STRK -6.9%. VVV/ALGO/STRK sem liquidez para setup.

## Validação (Risk & Verification) — RV-22, 11/12/2026 ~16:15 UTC
**HYPE short (toque 59,10–59,20 / stop 59,75 / T1 57,60 / T2 56,40): CORRIGIR.** ≥40% (vinculativo): AGUARDAR (P ~32%, convicção 50%). ≥30% (não confirmado): a versão corrigida passaria COM RESERVAS. Relatório completo: `reports/2026-12-11-hype-short-1605-risk.md`.
- Tese válida (não é REJEITAR). Parâmetros falham: stop 0,60–0,65 = 0,98–1,06× ATR SMA14 (0,613) e 0,83–0,90× Wilder (0,720); stop só 0,285 acima do máximo 59,465; entrada a meio do range de hoje (58,44–59,47).
- R:R líquido (ov 0,2% / 0,4%): 59,10 1,50(1,497)/2,82 · 1,32/2,49; 59,15 1,64/3,04 · 1,44/2,67; 59,20 1,80/3,29 · 1,57/2,86. Confirmação (fecho 1h <58,2 → 0,26/0,92; reteste 58,90 → 1,05/1,99; quebra 57,40 → 0,45/1,10): retirada.
- Livro "~180k$ a ±0,5%" = leitura truncada (20 níveis). Real: HL ~5,3M$/1,6M$ a ±0,5%, ~7,6M$/6,2M$ a ±1%; Lighter 3,0M$/2,0M$ a ±0,5%, 4,6M$/4,2M$ a ±1%. Liquidez OK.
- Clusters (0xArchive): shorts 60,31 1,26M$; 61,01 **88M$** (+4,7%); longs 56,46 **81M$** (dentro do T2 56,40). Funding HL +1,0e-5/h (o short recebe), Bybit −0,0085%/8h; OI +2,2% desde 00:00 UTC com preço a descer.
- **Gatilho corrigido (só toque):** limite 59,45 (fills ≥59,40), stop 60,20, T1 57,60 (50% + stop para a entrada), T2 56,55 → 1,69/2,73 (0,4%: 1,51/2,44); 59,40: 1,57/2,56. Cancelar: fecho 1h >60,20 pré-fill, fecho 1h <57,70 sem fill, fecho 1h BTC >47 500, funding HL <−3e-5/h. Janela 11/12 16:30 UTC → 12/12 04:30 UTC.
- EV do plano parcial ≈ −0,15R a P=32%; break-even ≈ 40,5%.
