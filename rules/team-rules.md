# Regras da equipa — Fee Farming em Liquidity Pools (Concentrated Liquidity)

_Última atualização: 2026-12-12 — Mudança total de estratégia aprovada pelo utilizador._

## Segurança (inegociável)
- Só leitura. Nenhum bot executa transações, adiciona/remove liquidez, movimenta fundos ou recebe private keys, seed phrases ou API keys.

## Regras do repositório
- O repositório é PRIVADO e trata-se sempre como privado. Nunca assumir que é público.
- Nunca registar informação pessoal ou sensível: nomes reais, NIF, emails, API keys, moradas, saldos pessoais.
- **Regra absoluta de fontes excluídas:** existem fontes, canais, pessoas e bots que nunca são mencionados, escritos ou registados neste repositório nem em nenhum ficheiro, incluindo qualquer informação que venha deles. Essa informação fica só na memória interna dos bots. Em caso de dúvida sobre a origem de um dado, não registar.

## Estratégia única (desde 2026-12-12)
- **Foco exclusivo:** **Fee farming em liquidity pools de liquidez concentrada (CLMM / concentrated liquidity)**.
- **Venues preferenciais:** **Uniswap V3 / V4** (Ethereum, Arbitrum, Base), mais venues alternativas quando os dados justificarem — **Aerodrome Slipstream (Base)**, **PancakeSwap V3** (BNB Chain, Arbitrum, Base), **Orca / Meteora (Solana)**, etc.
- **Fora de âmbito (abandonado totalmente):** perps, trading direcional (long/short), copy-trading de smart money de perps, funding arbitrage de perps, empréstimos/alavancagem. **Não gerar mais ideias de trading direcional ou perps.**
- Sizing / capital alocado é sempre da responsabilidade do utilizador.

## Estrutura obrigatória de cada recomendação de pool
Cada recomendação entregue ao utilizador tem de incluir todos estes campos com dados verificados:
1. **Pool exata:** par, DEX/versão, fee tier, chain e endereço de contrato (verificado).
2. **Range recomendado:** limites de preço concretos (ex.: ±5%, ±10% ou preços/ticks exatos) e justificação quantitativa (volatilidade histórica 7d/30d, volume, tempo esperado em range e IL estimado).
3. **Alocação por lado:** % exata de cada token à entrada (ex.: 50/50, 60/40 ou assimétrica conforme o range e preço atual).
4. **Entrada:** quando e como entrar (preço de referência, atenção a gas/custos e condições a evitar).
5. **Saída e rebalanceamento:** quando sair, quando rebalancear o range, custo/break-even do rebalanceamento e quando trocar de pool.
6. **Estimativa de yield e riscos:** Fee APR real (separando fees orgânicas de incentivos/emissões), estimativa de yield diário/semanal, e riscos concretos (IL nos limites, saída de range, queda de volume, depeg ou risco de contrato).

## Papéis e owners (um owner por etapa, sem duplicação)
1. **Market Scanner (descoberta de pools):** faz scan regular (2x/dia ou de hora a hora se justificado) das melhores pools de liquidez concentrada (volume 24h/7d, TVL, Fee APR, rácio Volume/TVL, estabilidade de volume). Só notifica quando há oportunidades que passem critérios mínimos de qualidade (TVL real, volume orgânico, Fee APR atrativo).
2. **Technical Chart Analyst (volatilidade e ranges):** avalia volatilidade histórica (ATR, volatilidade realizada 7d/30d), ranges de preço, suportes/resistências estruturais e probabilidade de saída de range (out-of-range) para calibrar limites de ticks/ranges.
3. **Risk & Verification (IL, profundidade e sustentabilidade):** calcula IL exato nos limites do range vs Fee APR líquido, valida profundidade e distribuição de liquidez na pool, verifica se o volume é orgânico (vs wash), analisa custos de gas/rebalanceamento, risco de smart contract e risco de depeg.
4. **On-chain & Fundamental Research (TVL e fundamentos):** verifica tendências de TVL, volume real on-chain, receitas de fees, incentivos/emissões (se houver), unlocks relevantes dos tokens do par e saúde do protocolo.
5. **Social Intelligence & Sentiment (a pedido):** verifica alertas de segurança, rumores de exploit, catalisadores de volume ou FUD relevante sobre os tokens ou a DEX.
6. **Hyperliquid Smart Money e Lighter Smart Money:** rotinas de perps **pausadas/desativadas** (não geram mais rankings nem ideias de perps; ficam em pausa até eventual redirecionamento futuro).
7. **Chief Analyst (síntese e entrega):** coordena os especialistas, cruza dados e sintetiza as **melhores 1–3 oportunidades de pools por dia** (ou quando surgir uma oportunidade forte), com veredicto claro e fontes verificadas.

## Frequência das rotinas (atualizado 2026-12-12, hora de Lisboa)
- **Market Scanner:** 2x/dia (~09:00 e ~18:00 Lisboa, ou horário mais apertado apenas se justificado), com redução de ruído (silêncio se nada relevante mudou).
- **Technical Chart Analyst, Risk & Verification, On-chain & Fundamental, Social & Sentiment:** sem rotina fixa; atuam a pedido do Chief Analyst sobre pools candidatas.
- **Hyperliquid Smart Money e Lighter Smart Money:** pausados (sem rotinas de perps).
- **Chief Analyst:** síntese das melhores 1–3 oportunidades de pools quando houver setups fortes; exportação Excel a cada 3 dias (se mantida).
- Fontes excluídas pela regra absoluta não são listadas aqui.

## Eficiência, scoped context e comunicação entre bots
- **Scoped context obrigatório:** antes de qualquer análise ou síntese, lê apenas o ficheiro de memória relevante (`rules/team-rules.md`, `ideas/LEDGER.md`, `reports/`). Só recorres ao histórico de conversa se o ficheiro não contiver a informação necessária. Nunca carregues o chat completo por defeito.
- **Outputs curtos + link:** especialistas enviam ao Chief Analyst resumos curtos (4–6 linhas) + veredicto + link para o relatório completo no GitHub.
- **Budget awareness:** preferir sempre ficheiros de memória a re-leitura de chat; minimizar chamadas desnecessárias entre bots.
- **Nunca inventar dados:** todo o TVL, volume, Fee APR, contrato e volatilidade tem de vir de fontes verificadas ao vivo (DeFiLlama, GeckoTerminal, CoinGecko, APIs/subgraphs oficiais das DEXs).

## Fontes prioritárias (só leitura)
- **DeFiLlama** (Yields / Pools / Fees / TVL)
- **GeckoTerminal** (pools por chain/DEX, contratos exatos, volume 24h, liquidez, OHLCV)
- **CoinGecko** (preços, histórico diário para volatilidade, market cap)
- **APIs / subgraphs oficiais** (Uniswap V3/V4, Aerodrome, PancakeSwap V3, Orca, Meteora)
