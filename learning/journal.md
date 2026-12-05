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

## 2026-12-03 — Hyperliquid Smart Money (23:23 Lisboa)
- **A corrida das 09:00 foi interrompida antes do commit.** O rastreio e as posições ficaram em disco às 09:44 Lisboa, mas a watchlist, os relatórios no GitHub e a Página não foram gravados. Lição: gravar `watchlist.json` e o commit no repositório como passo intermédio, não só no fim da corrida.
- **O 0xArchive/gateway trunca respostas acima de ~20 KB**, mesmo com escrita para ficheiro. Livros grandes (`0x888e`, `0x5f94`) exigem páginas com `limit` baixo (ex. 8) ou fallback para a API pública da Hyperliquid, com a fonte etiquetada.
- **`get_account_positions` com `venue=hyperliquid` não devolve posições HIP-3.** É preciso `venue=hip3` ou a clearinghouse da Hyperliquid com `dex=xyz`. Sem este passo, wallets ELITE parecem ter só o livro do núcleo.
- **A API da Hyperliquid devolve 429 se o rastreio for demasiado largo.** Nesta corrida o universo ficou completo (80/80 candidatas) com orçamento de peso e backoff; na de 2 dez tinha parado nas 68. Lição: manter o orçamento e gravar fills de forma retomável.

## 2026-12-03 — Risk & Verification (23:35 Lisboa)
- **Ler o nocional total da wallet antes de tratar uma posição como tese.** O ETH short da `0xbbcb…6f30` valia só 13% do nocional da conta, que estava net long ~$1,8M (HYPE e ZEC). Lição: verificar sempre o book completo e a direção líquida da wallet; um short isolado pode ser hedge, não convicção.
- **Entrada tardia pode estar também no pior ponto do range, não só longe da entrada da wallet.** O ETH estava a +4% da entrada da wallet, mas já tinha recuperado 83% da queda do dia, estava a meio do range de 7 dias, com RSI 1D 26 e volume 4,8× a média. Lição: medir a distância à entrada da wallet, ao mínimo recente e a retração da perna, e preferir reteste falhado a short a mercado depois de um flush de capitulação.
- **O funding da HL colado ao piso não mede lotação.** O funding do ETH estava no valor base (~+11%/ano) apesar de premium negativo; para a lotação usar posições por venue, rácio long/short, concentração do top-10 e o mapa de liquidação.
- **OI da Lighter vem em USD.** Parte da subida de +17,7% (20:00–21:05) é preço (+2,4%). Lição: converter para unidades antes de ler a variação e comparar com o OI da HL no mesmo intervalo (+2,2%).
- **`get_account_position_changes` devolve uma linha por fill (muito volumoso).** Para datar a abertura de uma posição, usar `get_account_positions` com `timestamp` em vários instantes (snapshots) em vez de paginar o log.

## 2026-12-04 — Lighter Smart Money (09:05 Lisboa)
- **Flat → long em bloco nas top wallets depois de um flush é o sinal mais forte até agora.** Após −8% do BTC em 24h, 5 das top 10 wallets consistentes (4 delas flat ontem) abriram BTC long a 51,6–53k. Lição: um flip/abertura simultânea de várias wallets de topo vale mais do que o consenso agregado, que hoje estava distorcido por um long de $25,6M de score baixo com entrada a 58,9k.
- **Separar o agregado por qualidade de wallet.** A ideia agregada "BTC long" dava −12% vs entrada (por causa da baleia); só com as top 5 a entrada média é ~52,2k e o preço está a −1,7%. Lição: reportar sempre a entrada média do subconjunto de topo além do agregado.
- **Wallet excluída retira ideias.** `0x38EB…` passou a HFT + PF 0,20 e as ideias ANT short/MON long de ontem caíram. Lição: ideias de wallets com poucos dias de histórico precisam de confirmação no dia seguinte.

## 2026-12-04 — Risk & Verification (09:05 Lisboa)
- **OI da Hyperliquid soma os dois lados.** O `openInterest` da HL é long + short; um lado é metade (BTC: 46 660 BTC two-sided = ~$1,19B por lado). Correção ao relatório ETH de 03-dez: o "$1,25B" de OI do ETH era two-sided (um lado ~$625M). Lição: indicar sempre a convenção do OI ao comparar HL com a Lighter (que aqui era um lado).
- **Preço de liquidação e equity das contas Lighter só pela API oficial.** A 0xArchive devolve `null` na liquidação e não tem equity; sem isso não se mede peso/alavancagem nem o risco de cascata (a whale de 500 BTC liquida a 47 779, isolada, com $21M de margem livre que pode mover o preço). Lição: confirmar com a API pública da Lighter antes de falar de risco de cascata.
- **Invalidação em cima do cluster de liquidações = stop é o íman.** A invalidação <50k da ideia coincide com ≈$301M de longs a liquidar entre 50,1k e 47,0k. Lição: ao validar uma ideia com stop num nível redondo, medir o stop em ATR e ver o mapa de liquidação; preferir entrada após sweep + reclaim e stop abaixo do pavio.
- **"Consistentes" podem ser traders táticos.** As 5 wallets long têm holding mediano ≤0,7 d em 3 de 5, drawdowns de 38–60% em 90 d em 4 de 5, uma com só 2 ciclos fechados e todas em perda ao fim de <1 dia. Lição: consenso de wallets só é tese quando há horizonte e amostra compatíveis; verificar ciclos, holding, drawdown e o peso do ativo no book (BTC = 14,5% no #3).
- **Verificar o histórico para confirmar flips e reforços.** `get_account_positions_history` confirmou o flip do #2 (short BTC −1,5 @ 60 572 → long 2,5 @ 52 056), mas o "reforço de 4,5×" do #1 era 2,5× em tamanho. Lição: confirmar multiplicadores de reforço no histórico antes de os citar.

## 2026-12-05 — Lighter Smart Money (09:10 Lisboa)
- **"Comprar a queda" falhou e foi rearmado mais abaixo.** O BTC long das top wallets de ontem (~52k) ficou ~13% em perda com o BTC a −11,9% em 24h; hoje 5 wallets consistentes reentraram/reforçaram a ~45,7k (média). Lição: um consenso de abertura que falha no dia seguinte não invalida as wallets, mas uma segunda entrada no mesmo sentido em tendência forte exige confirmação técnica (sweep + reclaim) antes de ser tratada como alta probabilidade.
- **O ranking roda muito com 1 dia de dados.** 3 das top 10 trocaram (uma passou a one-trade, outra deixou de o ser). Lição: dar mais peso a wallets que se mantêm no top 10 vários dias seguidos (ex.: `0x3a69…`, `0x190e…`, `0x7895…`).
- **Flip de uma top wallet com alavancagem alta.** `0xf06D…` passou de BTC long a short a 6,4× após a queda. Lição: flips com alavancagem efetiva >5× e MDD 60% são sinal tático, não tese; reportar mas não ponderar como as wallets de baixa alavancagem.

## 2026-12-05 — Hyperliquid Smart Money (09:25 Lisboa)
- **Alavancagem efetiva distorcida por posições HIP-3.** O valor da conta core (0xArchive) não inclui a margem das posições `xyz:`, o que dá alavancagens irrealistas (161×, 57×) e empurrou uma wallet com PF 8,2 e 12/12 semanas positivas para ALTO RISCO. Lição: em contas com HIP-3, somar o valor da conta do dex HIP-3 antes de aplicar o limite de 10×, ou marcar a alavancagem como aproximada.
- **Posições com mais de 90 dias não são ideias de curto/médio prazo.** Uma posição de uma ELITE aberta antes da janela de fills aparecia como IDEIA ACCIONÁVEL. Lição/regra: posições sem abertura dentro dos 90d passam automaticamente a SÓ OBSERVAR.
- **Wallet consistente ≠ posição estável.** A única ideia de uma ELITE hoje (HYPE short) vem de uma wallet que fez 1 flip e milhares de ajustes em 24h. Lição: medir a rotação da posição (reforços/reduções 24h) antes de chamar uma ideia de alta probabilidade.
