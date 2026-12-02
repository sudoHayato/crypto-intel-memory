# Ranking Lighter Smart Money (wallets consistentes) — 2026-12-02 (16:59 Lisboa)

Fontes: 0xArchive (descoberta de wallets, liquidez, funding, open interest e livros de ofertas); API oficial da Lighter (posições abertas e histórico de fills). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. As ideias são fonte de setups, não cópia direta; o sizing fica a cargo do utilizador.

Estado: ranking e ideias **pendentes de validação técnica e de risco**. Nenhuma call deste ficheiro é uma `OPORTUNIDADE` aprovada.

## Metodologia (resumo)

Universo de partida: contas da Lighter com equity live ≥ $100k e PnL positivo a 30 dias e no acumulado, já sem pools. Sobre esse universo correu-se um filtro e um score orientados a consistência (não ao PnL absoluto da leaderboard).

Exclusões rígidas (qualquer uma elimina a wallet do ranking):
- HFT / frequência alta (> 400 fills/dia ou > 25 ciclos/dia)
- padrão de market maker (volume a 30d / equity > 400× e PnL/volume < 0,0005)
- livro sistemático multi-mercado (≥ 25 mercados a 30d ou ≥ 25 posições abertas)
- equity retirada / ≈ 0
- profit factor < 1 com pelo menos 5 ciclos fechados (WR pode ser alta e mesmo assim perder por ciclo)
- um único ciclo a representar > 50% do lucro bruto (amostra “one-trade”)
- holds longos (mediana > 30 dias) — fora do perfil de dias a algumas semanas

Score (0–100), pesos:
- 35% edge (profit factor, win rate, payoff; amostra pequena é puxada para neutro)
- 25% consistência (semanas/dias positivos, concentração do PnL, janelas 24h/7d/30d/90d/all)
- 25% risco (máximo drawdown a 90d, alavancagem efetiva, distância à liquidação quando existe, média para baixo, concentração, uPnL negativo / equity)
- 15% perfil do setup (tempo de hold, frequência, número de mercados, quota em mercados líquidos)

Win rate, profit factor e ciclos fechados vêm do histórico de fills da API oficial, limitado às últimas 3000 execuções. O PnL a 30 dias e o MDD a 90d vêm da série de equity, não da leaderboard (os dois divergem; ver limitações).

Corrida: 89 wallets avaliadas; 22 consistentes (sem exclusões); ideias derivadas das top 22. Só perps.

## Top 10 wallets

| # | Wallet | Score | WR | PF | Ciclos | MDD 90d | Equity live | PnL 30d | Cobertura fills |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | `0xd02cEeBa7ee9362262CfCfd85785Ebd1334C126a` | 76 | 63% | 3,24 | 30 | 44% | $107 814 | $83 653 | 16d (truncado) |
| 2 | `0xf06DCd24D98168c3017448385a3FFc5A0602921e` | 73 | 90% | 2,95 | 20 | 60% | $131 619 | $145 526 | 19d (truncado) |
| 3 | `0x3a6964CcaA0d06D1d3a31e637da89B7A25153656` | 67 | 84% | 1,88 | 32 | 38% | $112 772 | $61 605 | 168d (truncado) |
| 4 | `0x190eD3029b8b7b907400ED07EA0e1f838DAee10e` | 67 | 88% | 17,49 | 8 | 55% | $1 181 030 | $265 002 | 64d (truncado); amostra pequena |
| 5 | `0x78953d6b8B32D33171070A9A6083b50c5018d5eb` | 64 | 50% | n/s | 2 | 12% | $440 095 | $144 088 | 20d (truncado); amostra pequena |
| 6 | `0xFEE8103090EA8Aa452B6711996413A636a8DbCe2` | 63 | 50% | n/s | 2 | 9% | $551 073 | $63 815 | 18d; amostra pequena |
| 7 | `0xfa40dfCA405B5D1bB6b2BB6D5A6F7E9AD56be839` | 63 | 48% | 2,81 | 23 | 45% | $122 818 | $35 606 | 51d (truncado) |
| 8 | `0x38EB8A50C7010D2C33ab24DD613C4E174c8F3b30` | 60 | 67% | 2,65 | 12 | 45% | $462 235 | $183 994 | 12d (truncado); amostra pequena |
| 9 | `0x202a218fCC65C38F94de6AEDE819FFade037dF21` | 59 | 53% | 1,29 | 43 | 22% | $161 229 | $58 199 | 13d (truncado) |
| 10 | `0xd487e26C62ed8C28cE3cc70B5791e501C2934982` | 58 | 100% | n/s | 1 | 28% | $828 759 | $148 268 | 23d (truncado); amostra pequena |

`n/s` no profit factor = menos de 5 ciclos fechados (o rácio não é estável). WR/PF da #1 e da #2 cobrem só ~16–19 dias, não 90. A #10 tem um único ciclo: o 100% de WR não é evidência de consistência.

Havia 12 wallets consistentes abaixo deste top 10 (scores 57–38). Não entram nesta tabela.

## Ideias (síntese; pormenor noutro ficheiro)

Ordenação da síntese da equipa (não a ordem bruta do score automático do scan). Pormenor, zonas de entrada e estado abrir/fechar/inverter: [`/ideas/2026-12-02-lighter-smart-money.md`](../ideas/2026-12-02-lighter-smart-money.md). Todas **PARCIAL**, à espera de validação técnica e de risco, excepto PUMP.

| # | Ideia | Wallets consistentes | Nota curta |
|---|---|---|---|
| 1 | BTC short | 4 (1 do lado oposto); incl. `0x3a69…` @ 60,6k | Muito líquido, funding a favor (~+11%/ano); long de $17,9M do lado oposto |
| 2 | ENA short | 4, nenhum contra | +4% a favor, funding a favor; livro fino (~$184k a ±0,3%); vol. 24h ~$1,1M |
| 3 | NVDA long | 3 (1 do lado oposto); incl. `0xd02c…` @ 154,2 | Ainda perto da entrada (−4,6%); funding contra (~+17%/ano) |
| 4 | ETH short | 5 (1 do lado oposto) | Muito líquido, mas já andou +10,5% — entrada tardia |
| 5 | LIT short | 5, nenhum contra | Junto aos mínimos de 30 dias; livro fino (~$119k); posições agregadas ainda a −25,7% |
| — | PUMP short | 3 | **Não acionável**: posição antiga (~323d), já +9,7% a favor, mercado pouco líquido |

## Exclusões

Das 89 wallets avaliadas, 67 foram excluídas (29 com mais do que um motivo). Motivos (uma wallet pode contar em vários):

- HFT / frequência demasiado alta: 27
- um ciclo a dominar o lucro bruto (one-trade): 24
- PnL a 30d ou acumulado ≤ 0: 18
- profit factor < 1 / padrão tipo martingala: 16
- livro multi-mercado ou demasiadas posições abertas: 10
- holds longos (mediana > 30d): 5
- padrão market maker (volume/equity): 3
- equity retirada / ≈ 0: 3

Exemplos no topo da leaderboard (endereços públicos): `0xf5705A79eF1Ec96360FAcFE9611b3A3F8542E785` (HFT, 99 mercados / 30d), `0xED6C5786c9b04Ef952c74f84B2B8b38aC5Bb523b` (HFT + MM-like, vol/equity 674×), `0xBA6821740243395145204B7902d68D7A5Fa15800` (pré-filtro: vol 30d/equity 2783×).

## Limitações

- O histórico de fills da API oficial está limitado a 3000 execuções: win rate, profit factor e ciclos cobrem por vezes só 12–19 dias em contas ativas. Não comparar estas métricas entre wallets como se tivessem a mesma janela.
- O preço de liquidação na Lighter vem frequentemente a 0 ou nulo; a distância à liq. fica `n/d` e não deve ser assumida.
- A equity live da conta e o PnL da série de equity divergem do `account_value` / PnL da leaderboard. O ranking usa equity live e a série; a leaderboard serve para descoberta, não para pontuar.
- A API oficial está atrás de um WAF: intervalos de ~0,3 s e backoff são necessários, senão os pedidos falham (405/429).
- Só perps; spot de curto/médio prazo não entra neste ranking.
- Entrada já largamente a favor da média das wallets (ex. ETH short +10,5%) não é ideia fresca.
- Sem validação técnica nem de risco, nenhuma destas linhas sobe a `OPORTUNIDADE`.
