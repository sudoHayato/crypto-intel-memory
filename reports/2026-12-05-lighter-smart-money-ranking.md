# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-05 (08:43 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:42 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:43–09:10 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Score = edge (PF, WR, payoff) + consistência + risco (MDD 90d, alavancagem, liq.) + perfil do setup. Exclusões: HFT, market makers, livros multi-mercado, pools, one-trade, equity retirada, holds longos, PF <1 (martingala).

Corrida: 89 wallets avaliadas; 18 consistentes (ontem 21); ideias derivadas das top 18; 0 erros. Só perps.

Contexto de mercado (0xArchive): BTC ~51 300 (ontem 08:34) → ~45 190 (hoje 08:42), −11,9%; ETH ~1 412.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura fills | vs ontem |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 74 | 86% | 2,85 | 35 | 38% | 1,46x | $124 275 | $81 203 | 171d | ↑ de #2; BTC long $181k com nova entrada 45 596 (ontem 52 056); fechou ETH short |
| 2 | `0x9221A960277fE388b899f58117aA9BD298463002` | 74 | 55% | 4,37 | 11 | 4% | 1,27x | $1 005 763 | $292 546 | 404d | **novo** (ontem excluído por one-trade); abriu BTC long $452k @ 44 362 e LIT short $108k; livro largo de ações/FX |
| 3 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 68 | 88% | 17,49 | 8 | 52% | 2,24x | $1 115 173 | $229 125 | 52d | = ; reforçou BTC ($257k → $452k), NVDA, AMD; abriu ETH long e LIT long |
| 4 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 64 | 50% | n/s | 2 | 12% | 0,14x | $455 332 | $156 548 | 23d | ↑ de #5; livro de shorts pequenos inalterado |
| 5 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 60 | 45% | 2,79 | 22 | 45% | 0,85x | $120 466 | $32 324 | 47d | ↑ de #6; de flat para NEAR/HYPE/LIT long |
| 6 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 60 | 81% | 1,74 | 16 | 60% | 6,38x | $113 158 | $103 914 | 16d | ↓ de #4; **flip BTC long → short $722k @ 45 299** |
| 7 | `0xe117d3d94b30F7e7aA4f29704d0d2f43C009b9A8` | 59 | 62% | 2,06 | 8 | 83% | 0,00x | $675 791 | $1 395 922 | 114d | novo no top 10; flat (fechou ETH long / BTC short) |
| 8 | `0xd487e26C62ed8C28cE3cc70B5791e501C2934982` | 57 | 67% | n/s | 3 | 28% | 0,06x | $866 414 | $93 544 | 16d | ↓ de #7; LIT e PRL short inalterados |
| 9 | `0x60BcA9e00B1cDFA757313B26274175dE323c5B9A` | 57 | 68% | 1,44 | 19 | 39% | 1,94x | $232 915 | $62 817 | 21d | novo no top 10; BTC long 3× ($147k → $452k) |
| 10 | `0xc7F94fB3b3ba614b9B2BF80697ab5A31917005A2` | 57 | n/d | n/s | 0 | 18% | 0,10x | $702 255 | $165 296 | 23d | ↓ de #9; XMR short |

Saíram do top 10: `0xd02cEe…126a` (agora excluída: 1 ciclo = 51% do lucro bruto), `0x005Af5…435b`, `0xFEE810…bCe2` (agora #13, BTC long $541k @ 45 827).

Ideias do dia: ver `ideas/2026-12-05-lighter-smart-money.md`.
