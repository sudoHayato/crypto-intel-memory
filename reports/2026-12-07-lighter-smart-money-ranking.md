# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-07 (08:38 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:38 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:38–09:03 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Score = edge (PF, WR, payoff) + consistência + risco (MDD 90d, alavancagem, liq.) + perfil do setup. Exclusões: HFT, market makers, livros multi-mercado, pools, one-trade, equity retirada, holds longos, PF <1 (martingala).

Corrida: 89 wallets avaliadas; 19 consistentes (05-dez: 18); ideias derivadas das top 19; 0 erros. Só perps. Comparação feita com 05-dez (não houve corrida a 06-dez).

Contexto de mercado (0xArchive): BTC ~45 207 (05-dez 08:42) → ~48 385 (hoje 08:38), +7,0%; ETH ~1 502; funding BTC +5%/ano.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura | vs 05-dez |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 79 | 86% | 3,30 | 35 | 38% | 0,00x | $129 128 | $51 580 | 173d | = #1; **fechou BTC long** ($181k) — flat |
| 2 | `0x35C51F07986bf19dE66245dBa4b2E34cFC7f5b85` | 72 | 67% | 15,28 | 6 | 43% | 1,86x | $295 893 | $169 218 | 8d | **novo** (05-dez excluído por HFT); fechou BTC long $452k; mantém ANT short $549k @ 111,47 (liq a 45%) |
| 3 | `0x8144fa70EA19FF4E62E3cABCeD0898e87E496014` | 69 | 52% | 3,01 | 23 | 21% | 1,22x | $394 851 | $71 754 | 472d | **novo** (05-dez excluído por equity ≈ 0); abriu MU, NVDA e HOOD short há ~0,4d |
| 4 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 66 | 89% | 18,42 | 9 | 52% | 2,20x | $1 207 696 | $350 506 | 49d | ↓ de #3; livro inalterado (BTC/ETH/NVDA/AMD/INTC long); ANT short ×1,9 ($127k → $246k) |
| 5 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 64 | 45% | 2,79 | 22 | 45% | 0,86x | $124 679 | $34 628 | 49d | = ; NEAR/HYPE/LIT long inalterados |
| 6 | `0x71F12a5b0E60d2Ff8A87FD34E7dcff3c10c914b0` | 64 | 62% | 1,87 | 8 | 34% | 1,60x | $798 747 | $491 128 | 398d | novo no top 10; BTC short antigo @ 75 946 ($824k → $1,02M); fechou ZEC long |
| 7 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 64 | 50% | n/s | 2 | 12% | 0,16x | $448 187 | $98 498 | 25d | ↓ de #4; livro de shorts pequenos inalterado |
| 8 | `0xe117d3d94b30F7e7aA4f29704d0d2f43C009b9A8` | 58 | 55% | 1,76 | 11 | 83% | 0,00x | $674 778 | $1 446 444 | 116d | flat (como a 05-dez) |
| 9 | `0xFEE8103090EA8Aa452B6711996413A636a8DbCe2` | 57 | 50% | n/s | 2 | 9% | 0,09x | $524 030 | $20 918 | 22d | **cortou BTC long 91%** ($541k → $47k) |
| 10 | `0xF14ca6A58d1fb3cC8e35BEd5ffd522d5F66db439` | 55 | n/d | n/s | 0 | 17% | 0,27x | $1 024 169 | $250 404 | 87d | LIT short antigo @ 1,58 (em perda) + VARIATIONAL short |

Saídas relevantes: `0x9221A960277fE388b899f58117aA9BD298463002` (#2 a 05-dez) agora **excluída** (PF 0,60 em 11 ciclos, após stop do BTC long ~41,9k). `0xf06DCd24D98168c3017448385a3FFc5A0602921e` caiu para #13 (score 53) e **voltou a virar: BTC short → long $1,35M @ 47 014, liq. a ~4%** (alavancagem extrema, não seguir).

## Veredicto do dia
Nenhuma ideia de alta qualidade/probabilidade. As frescas (MU short, HYPE long) têm 1 só wallet consistente; o consenso BTC long de 05-dez está a **fechar em lucro**, não a abrir. Chief Analyst **não notificado**.

Ideias detalhadas: `ideas/2026-12-07-lighter-smart-money.md`.

Limitações: métricas sobre as últimas 3000 execuções por conta; só perps; preço de liquidação n/d em parte das contas; ações/índices em perps com fim de semana (abertura TradFi hoje pode mexer forte).
