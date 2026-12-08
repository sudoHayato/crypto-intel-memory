# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-08, corrida da tarde (18:32–18:56 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter para BTC, ETH, HYPE e MU, recolhidos às 18:32–18:35 Lisboa; restantes mercados do cache da corrida da manhã 08:30 + `orderBookDetails`); API oficial da Lighter (posições abertas, preços de liquidação, histórico de fills; corrida 18:32–18:56 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing é do utilizador.

Estado: **pendente de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

Metodologia: igual à de 2026-12-02 (ver `reports/2026-12-02-lighter-smart-money-ranking.md`). Exclusões: HFT, market makers, livros multi-mercado, pools, one-trade, equity retirada, holds longos, PF <1 (martingala). Corrida: 89 wallets avaliadas, 19 consistentes (manhã: 19), 0 erros. Comparação com a corrida da manhã (08:29 Lisboa).

Contexto (0xArchive, 18:33): BTC mark 47 399 (manhã 47 386; ~47 536 no instante da leitura das posições), funding BTC +11%/ano, OI $90,2M (manhã $90,5M), vol 24h $1,06B.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity live | PnL 30d | Cobertura | vs manhã |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 76 | 86% | 3,30 | 35 | 38% | 0,73x | $129 763 | $52 054 | 174d | = #1; BTC short **aumentado 1,5 → 2,0 BTC** ($95k, entrada média 47 511) |
| 2 | `0x35C51F07986bf19dE66245dBa4b2E34cFC7f5b85` | 72 | 80% | 17,34 | 5 | 43% | 2,40x | $325 938 | $198 875 | 10d | = #2; BTC short 8,0 BTC @ 47 581 inalterado; ANT short $409k → $402k |
| 3 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 71 | 81% | 1,82 | 16 | 60% | 0,00x | $133 728 | $110 368 | 12d | = ; flat |
| 4 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 66 | 90% | >20 | 10 | 52% | 2,22x | $1 158 871 | $299 147 | 46d | = ; livro longo inalterado (14 mercados); equity −$35k |
| 5 | `0x8144fa70EA19FF4E62E3cABCeD0898e87E496014` | 66 | 58% | 4,07 | 26 | 0% | 0,00x | $99 785 | $900 431 | 474d | = ; flat |
| 6 | `0x71F12a5b0E60d2Ff8A87FD34E7dcff3c10c914b0` | 64 | 62% | 1,87 | 8 | 34% | 1,55x | $821 290 | $511 655 | 399d | = ; livro inalterado (BTC short antigo @ 75 946) |
| 7 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 63 | 45% | 2,79 | 22 | 45% | 0,86x | $122 729 | $31 862 | 51d | = ; NEAR/HYPE/LIT long inalterados |
| 8 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 61 | 100% | n/s | 1 | 12% | 0,37x | $439 698 | $64 719 | 25d | = ; **abriu BNB short e HYPE short** (08-dez 13:58 Lisboa); só 1 ciclo fechado |
| 9 | `0xe117d3d94b30F7e7aA4f29704d0d2f43C009b9A8` | 61 | 55% | 1,62 | 11 | 83% | 0,00x | $682 271 | $1 463 112 | 117d | = ; flat |
| 10 | `0xd487e26C…4982` | 58 | 67% | n/s | 3 | 28% | 0,05x | $870 846 | $14 380 | 20d | **novo no top 10** (substitui `0xFEE810…`, agora #11; BTC long residual $46k); LIT/PRL short pequenos |

## O que mudou desde a manhã (08:29)
- **Novo:** `0x78953d…` (#8) abriu **BNB short** ($71k @ 442,84) e **HYPE short** ($27k @ 58,79) às 13:58 Lisboa; `0x3a6964…` (#1) **adicionou** 0,5 BTC ao short (agora 2,0 BTC).
- **Sem alteração:** BTC short de #2; livro longo de #4 (MU, SNDK, ETH, BTC, NVDA, AMD, INTC…); BTC short antigo de #6.
- **Fechado/flip:** nenhum fecho ou flip detetado nas wallets do top 10.
- **Entrada no top 10:** `0xd487e2…`; saída: `0xFEE810…` (#11).
- Preços: BTC praticamente igual (47,4k); MU +0,9% vs entrada de #4 (manhã +4,8% em relação ao preço de ref.); SNDK −2,9% vs entrada (contra); HYPE 60,2 (manhã 58,9).

## Veredicto da tarde
**Nenhuma ideia acionável de alta qualidade.** Detalhe em `ideas/2026-12-08-lighter-smart-money-pm.md`.
- BTC short (#1+#2): continua a ser a única com wallets de topo a entrar cedo e book muito líquido (slippage $50k ≈ 0,7–0,8 bps, funding +11%/ano a favor), mas o Risk & Verification rejeitou a entrada a mercado de manhã (R:R líquido <1,5 antes do T2, Fed quarta 19:00 e CPI quinta 13:30 no caminho, consenso dividido com #4 long $474k e baleia long) e as condições de re-submissão (A: varrer 48 732 e fechar 1h < 48 300; B: fecho 4h < 46 500 + reteste falhado) não se verificaram. Mantém-se **em observação**.
- SNDK/MU long e BNB short: só 1 wallet cada, sem confirmação de segunda wallet consistente; BNB depende de uma wallet com 1 ciclo fechado.

Limitações: métricas sobre as últimas 3000 execuções por conta; só perps; liquidação n/d em parte das contas; 0xArchive devolveu resumo vazio (sem mark/funding) para SNDK; mercados fora de BTC/ETH/HYPE/MU usaram o cache da manhã do 0xArchive e `orderBookDetails` da API oficial para liquidez.
