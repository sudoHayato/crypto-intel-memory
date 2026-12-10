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
