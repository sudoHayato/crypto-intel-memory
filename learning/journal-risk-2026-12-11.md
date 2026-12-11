# Journal Risk & Verification — 2026-12-11

## RV-21 — ENA short 11:00 (HL/Lighter): CORRIGIR (30% COM RESERVAS / 40% AGUARDAR)
Lições:
1. **Livro truncado = falso alarme de liquidez.** O "~23k$ a ±1%" veio de 20–50 níveis (±0,4%). Antes de invocar "livro fino", obter a profundidade completa (0xArchive L2 com depth alto + API pública agregada nSigFigs=3 para ±2%). Real: HL ~2,5M$/2,0M$ a ±1%; Lighter ~330k$/365k$.
2. **R:R bruto vs líquido.** O 1,56/3,2 do Scanner usa fees 0,07% e nenhum overshoot; no modelo da casa a mesma entrada (0,0958) dá 1,27/2,71. Pedir sempre a entrada exacta + modelo da casa.
3. **ATR conferido a partir das velas**, não de memória: real 0,0015 vs "0,0012" do Scanner (stop 0,0978 passa por pouco).
4. **p×R é quase constante num random walk**: mover a entrada melhora o R:R mas não a probabilidade. Break-even do plano parcial (T1 50% + BE) ≈ 37–39%; o limiar de 40% é break-even, 30% deixa passar EV negativo (~−0,1R a p=35%). Reportar sempre o EV junto da probabilidade.
5. Confirmação após rejeição num alt com T1 a ~3,7% não passa (0,44–1,39): quando o T1 é o suporte do range, o modo confirmação não tem recompensa; só o modo toque fica válido.
6. Sem macro hoje (PPI 15/12); risco de cauda é notícia (Tether/Ethena) — gaps de +7% numa vela 1h em 8/12; usar overshoot de 0,4% como caso base e 0,8% como stress.

## RV-22 — HYPE short 16:05 (HL/Lighter): CORRIGIR (30% COM RESERVAS / 40% AGUARDAR)
Lições:
1. **Dois ATR, duas respostas.** Stop 59,75 com entrada 59,15 = 0,98× ATR14 SMA (0,613) mas só 0,83× Wilder (0,720). Reportar sempre ambas; a regra B exige ≥1× na variante mais exigente quando a diferença é >15% (o dump de 14h inflaciona o Wilder).
2. **Livro truncado outra vez** ("~180k$/lado a ±0,5%"): o L2 do 0xArchive devolve 20 níveis (±0,06%). Real HL ~5,3M$/1,6M$ e Lighter ~3,0M$/2,0M$ a ±0,5%. Rotina: depth no 0xArchive só dá 20 níveis; para ±1–2% usar l2Book agregado (nSigFigs=3) na HL e orderBookOrders (250 ordens) na Lighter.
3. **Cluster dentro do alvo.** T2 56,40 estava dentro do balde 56,40–56,52 com 81M$ de liquidações de longs (e 88M$ de shorts a 61,0): pôr o T2 antes do cluster (56,55) em vez de dentro dele.
4. **Stop "além dos clusters" não é sempre possível**: o cluster grande a +4,7% inviabiliza o R:R; o critério prático é ficar abaixo do primeiro cluster material (60,31, 1,26M$), acima do máximo estrutural + ~1× ATR Wilder.
5. **Resultados da tool cortados a 8 KB** quando escritos em ficheiro (velas, liquidações): refazer séries longas na API pública e pedir intervalos curtos ao 0xArchive.
6. EV a P=32% ≈ −0,15R; break-even 40,5% — outra vez o limiar de 40% coincide com o break-even.
