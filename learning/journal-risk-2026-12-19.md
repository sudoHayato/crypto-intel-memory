# Diário de Aprendizagem — Risk & Verification (2026-12-19)

## RV-24 — ETH-PERP (Hyperliquid / Lighter, 06:14 UTC, Sábado)
- **Veredito:** KILL (filtro 55–60%) · WATCH condicional / AGUARDAR no pullback long 1 495–1 498 e KILL no fade short (piso 40%); convicção 70%.
- **Lição 1 (Íman de liquidação vs Fade):** Após um short squeeze de +9,1% em 24h ($14,49M shorts liquidados na HL), um fade em resistência com $25,53M de liquidações de shorts a apenas +1,8% acima (1 591,93) é uma armadilha clássica: se o stop fica abaixo do íman é varrido, e se fica acima do cluster seguinte (1 610,75) o R:R líquido colapsa (1,13/1,93).
- **Lição 2 (Compatibilidade ATR vs Hard-Cap):** Quando o ATR14 1h de ETH sobe para ~1,44% (22,5 $), um stop estrutural válido além de clusters (1,3×–2,0× ATR) + custos/overshoot (0,44%–0,64%) ultrapassa automaticamente 2,00% de risco total, tornando o nocional máximo de $150 matematicamente incompatível com um teto de $3 de risco. Verificar sempre `(SL% + custos + ov) vs (Risco_Max / Nocional_Max)` antes de aprovar.
- **Lição 3 (Liquidez de sábado):** Ao contrário do preconceito habitual de "livro vazio ao fim de semana", ETH-PERP na HL (32M$/28M$ a ±0,5%) e na Lighter (25M$/27M$ a ±0,5%) mantiveram livros profundos; o risco real de sábado é o **CME gap** (reabertura domingo 23:00 UTC) e a volatilidade de cascatas de stops, não o spread base.
