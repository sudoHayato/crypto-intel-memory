# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-08 (08:29 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:30 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:29–08:52 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Score = edge (PF, WR, payoff) + consistência + risco (MDD 90d, alavancagem, liq.) + perfil do setup. Exclusões: HFT, market makers, livros multi-mercado, pools, one-trade, equity retirada, holds longos, PF <1 (martingala).

Corrida: 89 wallets avaliadas; 19 consistentes (07-dez: 19); ideias derivadas das top 19; 0 erros. Só perps. Comparação com 07-dez 08:38 (sem corrida ao fim do dia de 07-dez).

Contexto de mercado (0xArchive, 08:30): BTC 47 386 (07-dez 48 385, −2,1%); funding BTC +11%/ano; HYPE 58,5 (funding −5%/ano).

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura | vs 07-dez |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 77 | 86% | 3,30 | 35 | 38% | 0,55x | $129 973 | $52 268 | 174d | = #1; **abriu BTC short** $71k @ 47 508 (07-dez 11:33) |
| 2 | `0x35C51F07986bf19dE66245dBa4b2E34cFC7f5b85` | 72 | 80% | 17,34 | 5 | 43% | 2,46x | $320 329 | $193 241 | 9d | = #2; **abriu BTC short** $379k @ 47 581 (07-dez 20:19); ANT short reduzido $549k → $409k |
| 3 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 71 | 81% | 1,82 | 16 | 60% | 0,00x | $134 930 | $110 368 | 12d | ↑ de #13; **fechou BTC** — flat |
| 4 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 66 | 90% | >20 | 10 | 52% | 2,18x | $1 193 686 | $334 001 | 46d | = ; **abriu MU e SNDK long**, **fechou ANT short**; resto do livro inalterado |
| 5 | `0x8144fa70EA19FF4E62E3cABCeD0898e87E496014` | 66 | 58% | 4,07 | 26 | 0% | 0,00x | $99 785 | $900 431 | 473d | ↓ de #3; **fechou MU/NVDA/HOOD short** — flat; equity $395k → $100k |
| 6 | `0x71F12a5b0E60d2Ff8A87FD34E7dcff3c10c914b0` | 64 | 62% | 1,87 | 8 | 34% | 1,55x | $825 063 | $515 510 | 398d | = ; livro inalterado (BTC short antigo @ 75 946, PENDLE/CRV short, SPY/ANT long) |
| 7 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 63 | 45% | 2,79 | 22 | 45% | 0,85x | $120 895 | $30 023 | 50d | ↓ de #5; NEAR/HYPE/LIT long inalterados |
| 8 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 63 | 50% | n/s | 2 | 12% | 0,17x | $445 563 | $70 588 | 26d | ↓ de #7; shorts pequenos inalterados |
| 9 | `0xe117d3d94b30F7e7aA4f29704d0d2f43C009b9A8` | 61 | 55% | 1,62 | 11 | 83% | 0,00x | $682 271 | $1 463 112 | 117d | ↓ de #8; flat |
| 10 | `0xFEE8103090EA8Aa452B6711996413A636a8DbCe2` | 56 | 50% | n/s | 2 | 9% | 0,09x | $523 104 | $17 049 | 23d | ↓ de #9; BTC long residual $46k |

Saídas do top 10: `0xF14ca6A58d1fb3cC8e35BEd5ffd522d5F66db439` (LIT short antigo) caiu para fora do top 10.

## Veredicto do dia
**1 candidata borderline-alta: BTC short** — as duas wallets mais bem pontuadas abriram short fresco no preço atual (07-dez 11:33 e 20:19 Lisboa) depois de fecharem o BTC long em lucro; book muito líquido; funding +11%/ano paga aos shorts. Contra: consenso dividido (#4 long $474k), #1 com nocional pequeno e #2 com só 5 ciclos. Convicção 50%. **Chief Analyst notificado** para validação Técnico + Risco.

Ideias detalhadas: `ideas/2026-12-08-lighter-smart-money.md`.

Limitações: métricas sobre as últimas 3000 execuções por conta; só perps; preço de liquidação n/d em parte das contas; o resultado dos fechos (ex.: shorts de `0x8144fa…`) não foi verificado fill a fill.
