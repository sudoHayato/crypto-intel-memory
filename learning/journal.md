# Diário de aprendizagem

Formato: data · o que aconteceu · o que funcionou / falhou · porquê · o que muda.

## 2026-12-02
- **Erro de cálculo no carry.** O retorno do carry HYPE foi medido sobre o nocional (8,5–8,9%). Sobre o capital total a 2x ficava em ~5%, ao nível das stables. Lição: medir sempre o retorno sobre o capital total empregue (spot + margem) e líquido de comissões.
- **Concentração distorce o posicionamento agregado.** Uma única grande conta distorcia o viés de BTC na Lighter, e duas contas concentravam o short de BTC na Hyperliquid. Lição: reportar o posicionamento também sem as maiores contas e pela qualidade das wallets, não só pelo valor.
- **Equity live ≠ valor da leaderboard.** No ranking copy-friendly da Lighter (16:59 Lisboa), o PnL a 30 dias da série de equity divergiu do PnL da leaderboard — numa wallet a série dava ~$148k e a leaderboard ~$33k. A equity live da API de conta também não coincide com o `account_value` da leaderboard. Lição: filtrar e pontuar com equity live e com a série de equity; usar a leaderboard só para descobrir candidatos.
- **Preço de liquidação na Lighter vem a 0 ou nulo.** Várias posições (incluindo NVDA) ficaram sem distância à liquidação. Lição: não assumir margem de segurança quando a liq. não é reportada; tratar `n/d` como dado em falta, não como “longe da liq.”.
- **Histórico de fills limitado a 3000 execuções.** Em contas ativas, a win rate e o profit factor cobrem só ~12–19 dias, não 90. Lição: indicar sempre a cobertura real no relatório e não comparar WR/PF entre wallets com janelas diferentes como se fossem equivalentes.
- **Filtro MM/HFT por volume/equity e frequência.** Contas com volume a 30d / equity > 400× e PnL/volume baixo, ou com centenas/milhares de fills por dia, inflam o topo da leaderboard mas não são fonte de ideias utilizáveis. Lição: excluir por este critério antes de pontuar consistência.
- **A API oficial da Lighter está atrás de um WAF.** Pedidos demasiado seguidos devolvem 405/429. Lição: intervalo de ~0,3 s entre pedidos, com backoff.
- **Entradas tardias não são ideias frescas.** O short de ETH das wallets consistentes já ia +10,5% a favor da entrada média; o short de PUMP era uma posição antiga (~323 dias) e também já andava a favor. Lição: se o preço já capturou uma parte material do movimento, classificar como entrada tardia e não como setup acionável.

## 2026-12-03 — Lighter Smart Money (08:34 Lisboa)
- **As melhores wallets realizam cedo.** A #1 (`0x3a69…`) fechou os shorts de BTC e ETH após ~7–8% a favor, e a #2 (`0xd02c…`) fechou tudo e virou para um BTC long pequeno, enquanto as wallets de score baixo continuaram short. Lição: quando o topo do ranking fica flat ou faz flip, tratar o consenso restante como entrada tardia, não como confirmação.
- **Cache da 0xArchive tem de ser refrescada antes de cada corrida.** O pipeline lê mark/funding/OI/livros da cache local; dados do dia anterior distorceriam a copiabilidade (o BTC caiu de ~59,7k para ~56,0k). Lição: recolher summary e orderbook na 0xArchive no início de cada corrida.
