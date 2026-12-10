# Journal (adenda) — Risk & Verification — 2026-12-10

> Nota de processo: `learning/journal.md` continua acima do limite de leitura do conector (~20 KB), por isso as lições de risco ficam em ficheiros por dia.

## 2026-12-10 — Risk & Verification (~02:05 Lisboa; RV-15 BTC LONG revalidação do RV-13 e ETH LONG, Scanner 02:05) — CORRIGIR (≥30%) / AGUARDAR (≥40%)
- **Uma liquidação parcial não limpa o cluster.** BTC: ~16M$ de longs liquidados, mas o OI só caiu 0,7% e continuam ~57M$ de longs entre ~48,0k e ~48,9k, com 22,7M$ em 48 027 logo abaixo do stop 48 350. Lição: confirmar a limpeza pelo OI e pelo mapa de liquidações projetadas depois do varrimento, não pelo volume liquidado.
- **Um nível de confirmação pode estar em cima de uma parede de asks.** ETH: o gatilho fecho 1h > 1 490 coincide com ~37–45M$ de asks em 1 490. Lição: cruzar o nível de confirmação com o livro antes de o aceitar.
- **O funding do Scanner não bateu com o 0xArchive.** Scanner −7,6e-5 (BTC) e −6e-5 (ETH); 0xArchive horário ≈ neutro. Lição: verificar o funding declarado contra o 0xArchive antes de o usar como argumento.

## 2026-12-10 — Risk & Verification (~06:10 Lisboa; RV-16 BTC SHORT, Scanner 06:10) — CORRIGIR (≥30%) / AGUARDAR (≥40%); FINAL = B
- **Um stop dimensionado para o toque torna o R:R da confirmação <1.** Confirmação ≈48 620 com stop 49 850: 1 230 pts de risco (1,90× ATR 1h) para um T1 a 720 pts; líquido 0,42/1,04. Lição: recalcular o stop para cada modo de entrada, a partir do preço de entrada real desse modo (B: stop 49 300 → 1,52/2,52).
- **Evitar um stop logo abaixo de um cluster grande de shorts sem o dimensionar.** O stop 49 850 fica ~400 pts abaixo do cluster de 16,2M$ em 50 257; um stop acima dele (~50 350) derruba o líquido para 0,74/1,35. Lição: medir a distância do stop ao cluster grande seguinte e testar o R:R com o stop para lá dele antes de o aceitar.

## 2026-12-10 — Risk & Verification (~09:02 Lisboa; RV-17 BTC SHORT, Scanner 09:01) — CORRIGIR (≥30%) / AGUARDAR (≥40%) em ambos os modos
- **O Scanner voltou a citar R:R bruto e a dimensionar o stop para o toque.** O "~1,6/2,9" é bruto; líquido (ov 0,2%) no meio da zona 48 250: 1,18/2,22. Confirmação ≈47 850 com stop 49 000: 1 150 pts de risco (1,79× ATR 1h), líquido 0,54/1,27. Lição: exigir R:R líquido, com a convenção de custos acordada (fees + slippage + overshoot), e recalcular o stop para cada modo de entrada. Vale também para variantes com só 0,07% de fees (T2 técnico 46 200: 1,18/2,01 a 48 250).
- **Cancelar gatilhos obsoletos.** O short B do RV-16 (gatilho de reteste ≥ 48 900) nunca foi ativado; o preço caiu até 47 500 e passou o T1 de B (47 150) sem entrada. Lição: quando o preço passa os alvos sem o reteste, marcar o gatilho como substituído/cancelado e não o manter em paralelo com o setup novo.
- **A regra "48 350" citada pelo Chief era o stop do RV-13, não uma regra do RV-15.** O relatório RV-15 regista a invalidação mais cedo com fecho 1h < 48 700; a regra de exclusividade do RV-16 cancela o long com fecho 1h < 48 650. O long (a) fica cancelado de qualquer forma: fecho das 07:00 = 48 458 (abaixo de 48 650), fecho das 08:00 = 47 596 (abaixo de 48 350). Lição: citar a regra de invalidação pelo relatório que a escreveu (RV e ficheiro) antes de a aplicar a um setup posterior.

## 2026-12-10 — Risk & Verification (~09:40 Lisboa; RV-18 xyz:ANT SHORT, ideia smart money + setup do Technical) — CORRIGIR (≥30%) / AGUARDAR (≥40%)
- **Perps de ações HIP-3 precisam de um caso de gap/overshoot e de uma verificação do horário da sessão.** xyz:ANT segue a ação da Anthropic; fora da sessão regular (14:30–21:00 UTC) e na abertura, as velas 1h têm amplitude média de 2,3–4,2% vs mediana 1,39%. O R:R do Technical (1,82–1,96 / 2,54–2,71) não tinha overshoot; com gap de 1% cai para 1,42–1,51 / 1,97–2,08. Lição: além do overshoot base de 0,2%, testar 1–2% quando o subjacente fecha fora de sessão ou pode abrir com gap, e confirmar se a janela cai dentro do horário do oráculo externo.
- **Os "30 reforços" eram fills de 3 ordens.** A wallet fez só 3 ordens ($150k a 113,37; $50k a 115,64; $100k a 119,44), sem reduções. Lição: agrupar os fills por ordem (oid) antes de descrever o comportamento de uma wallet.
- **Um cancelamento pré-fill acima da zona de entrada é incoerente.** O limite a 121,2–121,4 seria preenchido antes de um fecho 4h > 123. Lição: verificar se uma regra de cancelamento pode disparar antes do fill; se não pode, redefini-la como saída após o fill (~−0,4R) ou retirá-la.

## 2026-12-10 — Risk & Verification (~15:25 Lisboa; RV-19 BTC SHORT, Scanner 15:10) — CORRIGIR (≥30%) / AGUARDAR (≥40%); FINAL = toque 48 220
- **Comparar sempre a convenção de custos antes de comparar R:R.** O "1,60 / 2,73" do Técnico (48 050 / 48 900 / 46 600 / 45 600) reproduz-se exatamente com fees 0,07% e overshoot 0; na convenção da casa (c 0,236% + ov 0,2%) dá 1,26 / 2,20 (0,4%: 1,15 / 2,02). Lição: pedir sempre a convenção (c, overshoot) junto de cada R:R recebido e recalcular.
- **Resolver a geometria em vez de ajustar à mão.** Com stop ≥48 900 (além do cluster 48 851) e T1 ≥46 600 (antes dos clusters de longs), a entrada mínima que cumpre 1,5/2,5 é ~48 153 (ov 0,2%) / ~48 212 (0,4%); o toque 47 900–48 050 é inviável. Lição: antes de rever alvos, calcular a entrada mínima que passa os limiares; muitas vezes o que falha é a zona de entrada.
- **Um gatilho de confirmação pode ficar obsoleto antes de disparar.** "Fecho 1h < 47 800 depois de máx > 47 900" já estava cumprido pela vela das 15:00 (máx 47 956, preço ~47 650), o que seria perseguir (líquido 0,6–0,8). Lição: verificar se o gatilho literal já dispara com as velas atuais; exigir uma vela nova depois da emissão.
- **O ATR varia com a suavização.** 564 (SMA-14) vs 635 (Wilder-14) são o mesmo mercado (HL 552/619; Binance 556/621). Lição: indicar o método de ATR; testar o stop ≥1× nos dois.
- **Verificar o preço antes de aceitar o contexto do Scanner.** O "47 440" era a mínima da vela, não o preço (47 640–47 720).
- **Condições de máximo de um setup anterior podem anulá-lo.** RV-17 B opt1 exigia máx do reteste ≤ 48 400; as velas 13:00 (48 777) e 14:00 (48 694) anularam-no, mesmo com o fecho 1h < 47 900.


## 2026-12-10 — Risk & Verification (~23:10 Lisboa; RV-20 BTC SHORT, Scanner 23:10) — CORRIGIR (≥30%) / AGUARDAR (≥40%)
- **Um R:R "líquido" que bate com o bruto ou com fees de 0,07% sem overshoot não é líquido da casa.** Scanner 1,7/3,0 = bruto a 47 200; Técnico 1,57/2,77 = fee 0,07% sem overshoot (casa: 1,11/2,03). Lição: pedir sempre fee, overshoot e a variante de ATR usados.
- **"1,05× ATR" calculado com stop + fee no numerador não é distância ao stop.** A distância pura (550) é 0,99–1,09× consoante a variante de ATR; declarar a variante.
- **Uma invalidação por fecho acima da zona de entrada não pode ser um cancelamento pré-fill** (o preço atravessa o limite primeiro); após o fill é saída discricionária a 0,27× ATR da entrada. Escolher entre invalidação e stop.
- **Janelas de 48 h para retestes de 1h perdem a premissa** (quebra "recente"); limitar a ~12 h.
- **Stop "50 pts acima do cluster" pode estar dentro do bucket seguinte:** ver o mapa de liquidações e de triggers (parede de ~22,8M$ de compras-gatilho em 48 000) antes de dar o stop por válido.
