# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-04 (08:35 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h, velas 1h e livros de ofertas da Lighter, recolhidos às 08:34 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:35–09:00 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Score = edge (PF, WR, payoff) + consistência + risco (MDD 90d, alavancagem, liq.) + perfil do setup. Exclusões: HFT, market makers, livros multi-mercado, pools, one-trade, equity retirada, holds longos, PF <1 (martingala).

Corrida: 89 wallets avaliadas; 21 consistentes (sem exclusões); ideias derivadas das top 21; 0 erros. Só perps.

Contexto de mercado (0xArchive): BTC caiu de ~56 000 (ontem 08:34) para ~51 300 (hoje 08:34); mínimo de 30 dias a 50 087,8 às 08:00 Lisboa; −15% a 7 dias, −37% a 30 dias.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura fills | vs ontem |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0xd02cEeBa7ee9362262CfCfd85785Ebd1334C126a` | 71 | 64% | 2,91 | 25 | 44% | 1,87x | $101 341 | $83 849 | 14d (truncado) | ↑ de #2; BTC long reforçado ($28k → $127k); reabriu NVDA long |
| 2 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 71 | 85% | 2,44 | 33 | 38% | 1,16x | $122 957 | $67 825 | 170d | ↓ de #1; **flip**: de flat (fechou shorts BTC/ETH ontem) para BTC long; ETH short pequeno |
| 3 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 68 | 88% | 17,49 | 8 | 52% | 1,50x | $1 173 651 | $280 639 | 58d | ↑ de #4; abriu BTC long e ANT short; fechou LIT short; reduziu DELL |
| 4 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 67 | 83% | 2,19 | 18 | 60% | 1,56x | $129 667 | $122 739 | 17d | ↓ de #3; de flat para BTC long |
| 5 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 66 | 50% | n/s | 2 | 12% | 0,17x | $445 965 | $133 402 | 22d | = ; livro de shorts pequenos inalterado |
| 6 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 62 | 48% | 2,81 | 23 | 45% | 0,00x | $122 818 | $35 606 | 52d | = ; flat |
| 7 | `0xd487e26C62ed8C28cE3cc70B5791e501C2934982` | 59 | 100% | n/s | 2 | 28% | 0,06x | $917 212 | $219 060 | 15d | ↑ de #9; LIT e PRL short inalterados |
| 8 | `0x005Af5b77259b9148076DCe5F4204aB8BcE3435b` | 58 | 50% | n/s | 4 | 27% | 0,60x | $547 781 | $38 906 | 32d | = ; reforçou ZEC short ($150k → $181k) |
| 9 | `0xc7F94fB3b3ba614b9B2BF80697ab5A31917005A2` | 57 | n/d | n/s | 0 | 18% | 0,13x | $684 460 | $127 310 | 22d | novo no top 10; XMR short |
| 10 | `0xFEE8103090EA8Aa452B6711996413A636a8DbCe2` | 55 | 50% | n/s | 2 | 9% | 0,28x | $543 759 | $46 899 | 19d | ↓ de #7; de flat para BTC long |

Saiu do top 10: `0x202a21…dF21`. Excluída hoje: `0x38EB8A50C7010D2C33ab24DD613C4E174c8F3b30` (HFT + PF 0,20, padrão martingala) — as ideias ANT short e MON long que vinham desta wallet deixam de contar.

n/s = amostra insuficiente de ciclos fechados para PF.

## Sinal do dia
5 das top 10 wallets consistentes (#1, #2, #3, #4, #10) estão agora **long BTC**, entradas 51 616–53 009 (média ponderada ~52 190), abertas nas últimas ~24h. Ontem só a #1 tinha BTC long ($28k). Detalhe em `ideas/2026-12-04-lighter-smart-money.md`.
