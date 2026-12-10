# Journal (adenda) — Risk & Verification — 2026-12-10

> Nota de processo: `learning/journal.md` continua acima do limite de leitura do conector (~20 KB), por isso as lições de risco ficam em ficheiros por dia.

## 2026-12-10 — Risk & Verification (~02:05 Lisboa; RV-15 BTC LONG revalidação do RV-13 e ETH LONG, Scanner 02:05) — CORRIGIR (≥30%) / AGUARDAR (≥40%)
- **Uma liquidação parcial não limpa o cluster.** BTC: ~16M$ de longs liquidados, mas o OI só caiu 0,7% e continuam ~57M$ de longs entre ~48,0k e ~48,9k, com 22,7M$ em 48 027 logo abaixo do stop 48 350. Lição: confirmar a limpeza pelo OI e pelo mapa de liquidações projetadas depois do varrimento, não pelo volume liquidado.
- **Um nível de confirmação pode estar em cima de uma parede de asks.** ETH: o gatilho fecho 1h > 1 490 coincide com ~37–45M$ de asks em 1 490. Lição: cruzar o nível de confirmação com o livro antes de o aceitar.
- **O funding do Scanner não bateu com o 0xArchive.** Scanner −7,6e-5 (BTC) e −6e-5 (ETH); 0xArchive horário ≈ neutro. Lição: verificar o funding declarado contra o 0xArchive antes de o usar como argumento.
