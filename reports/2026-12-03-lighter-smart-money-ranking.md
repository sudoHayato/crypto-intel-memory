# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-03 (08:34 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:34 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Score = 35% edge (PF, WR, payoff) + 25% consistência + 25% risco (MDD 90d, alavancagem, liq.) + 15% perfil do setup. Exclusões: HFT, market makers, livros multi-mercado (≥25), pools, one-trade, equity retirada, holds medianos >30d, PF <1 (martingala).

Corrida: 89 wallets avaliadas; 22 consistentes (sem exclusões); ideias derivadas das top 22; 0 erros. Só perps.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura fills | vs ontem |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0x3a6964…3656` | 75 | 85% | 2,65 | 34 | 38% | 0,00x | $120 580 | $64 690 | 169d | ↑ de #3; fechou shorts BTC e ETH, agora flat |
| 2 | `0xd02cEeBa7ee9362262CfCfd85785Ebd1334C126a` | 75 | 62% | 3,43 | 29 | 44% | 0,28x | $98 196 | $85 804 | 16d (truncado) | ↓ de #1; fechou NVDA long, US100 short e NBIS long; abriu BTC long |
| 3 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 71 | 82% | 1,92 | 17 | 60% | 0,00x | $117 594 | $103 610 | 17d | ↓ de #2; flat |
| 4 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 68 | 88% | 17,49 | 8 | 52% | 1,29x | $1 194 150 | $275 699 | 64d | = ; livro de ações (NVDA, INTC, AMD, US100, DELL) |
| 5 | `0x78953d…d5eb` | 65 | 50% | n/s | 2 | 12% | 0,17x | $444 113 | $117 362 | 21d | = |
| 6 | `0xfa40df…e839` | 63 | 48% | 2,81 | 23 | 45% | 0,00x | $122 818 | $35 606 | 51d | ↑ de #7; flat |
| 7 | `0xFEE810…bCe2` | 61 | 50% | n/s | 2 | 9% | 0,00x | $551 073 | $59 107 | 18d | ↓ de #6; flat |
| 8 | `0x005Af5…435b` | 61 | 50% | n/s | 4 | 27% | 0,52x | $576 096 | $61 629 | 31d | novo no top 10 |
| 9 | `0xd487e2…4982` | 60 | 100% | n/s | 2 | 28% | 0,06x | $918 159 | $251 408 | 14d | ↑ de #10 |
| 10 | `0x202a21…dF21` | 59 | 53% | 1,29 | 43 | 22% | 0,00x | $161 229 | $52 149 | 14d | ↓ de #9; flat |

Saiu do top 10: `0x38EB8A…3b30` (agora #11).
PF `n/s` = menos de 5 ciclos fechados (amostra insuficiente).

## Leitura do dia
- As três wallets mais consistentes estão **flat ou quase flat**: a #1 realizou os shorts de BTC (entrada 60 572) e ETH (entrada 1 702) com o BTC a 56 0xx; a #2 fechou tudo e abriu um BTC long pequeno ($28k @ 57 052,7, 0,28x). Sinal de que o movimento de baixa já foi em grande parte capturado pelas melhores wallets.
- Os shorts grandes de BTC/ETH que continuam abertos são de wallets com score mais baixo (40–49) e já estão +15–16% a favor: entradas tardias.

## Limitações
- WR/PF/ciclos só cobrem os últimos ≤3000 fills (ver coluna Cobertura).
- Preço de liquidação vem nulo em vários mercados (sobretudo ações) → `n/d`, não “longe da liq.”.
- Posições são um instantâneo das 08:34 Lisboa.
