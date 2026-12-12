# Scan CLMM de ALTO FEE APR — acionável hoje (12 dez 2026, ~17:55–18:25 Lisboa/UTC)

> Foco do utilizador: lucro real em fees; ficar 100% num dos tokens (SOL/ETH/BNB/USDC/USDT) é aceitável; sem pools de stables mortas; ranges apertados. IL nos limites mostrado de forma transparente, não como bloqueio. Não é aconselhamento financeiro. Sem sizing.
> Dados ao vivo: DeFiLlama Yields, GeckoTerminal v2 (pools + OHLCV hora/dia), Orca API, RPCs públicos (Ethereum, BSC, Base). Cálculos em Python (/workspace/clmm-scan na box).

## 1. Tabela — pools de alto giro hoje (TVL ≥ $2M)
| # | DEX | Chain | Par | Fee | TVL | Vol 24h | Vol/TVL | Fee APR base (Vol24h×fee×365/TVL) | DeFiLlama apyBase / 7d | Reward APR | Fee APR efetivo ±5% (realista / conserv.) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Orca Whirlpool | Solana | SOL/USDC | 0,04% | $14,28M | $44,01M | 3,08 | 45,0% | 51,8% / 75,4% | 0 | **155% / 71%** |
| 2 | Meteora DLMM | Solana | SOL/USDC (binStep 4) | 0,04% | $2,34M | $7,06M | 3,02 | 44,1% | 65,9% / n.d. | n.d. | não calculado (bins DLMM) |
| 3 | Pancake v3 | BSC | USDT/WBNB | 0,01% | $7,03M | $35,70M | 5,08 | 18,5% | n.d. | 0 (sem farm lido) | **105% / 43%** |
| 4 | Uniswap v3 | Ethereum | WETH/USDT | 0,05% | $12,78M | $19,54M | 1,53 | 27,9% | 28,2% / 40,4% | 0 | **138% / 48%** |
| 5 | Orca Whirlpool | Solana | cbBTC/USDC | 0,04% | $2,86M | $5,20M | 1,82 | 26,6% | 34,3% / 74,1% | 0 | 151% / 50% (TVL fino, volume 15,1→11,1→8,7M/dia) |
| 6 | Pancake v3 | Base | WETH/USDC | 0,01% | $2,54M | $7,97M | 3,14 | 11,5% | 23,4% / 31,8% | 0 | 128% / 38% (TVL fino) |
| 7 | Raydium CLMM | Solana | SOL/USDC | 0,04% | $4,63M | $7,52M | 1,62 | 23,7% | 26,1% / 28,5% | 0 | não calculado |
| 8 | Pancake v3 | BSC | BTCB/WBNB | 0,01% | $6,00M | $18,40M | 3,07 | 11,2% | n.d. | n.d. | não calculado (numerário BNB) |

- **Incentivos:** nenhuma pool CLMM com TVL ≥ $2M tem Reward APR > 0 no DeFiLlama; Aerodrome Slipstream: maiores pools $1,3–2,5M TVL e reward 0 → fora. O rendimento é 100% fee orgânico.
- Excluídas por serem stables/mortas: v4 USDC/USDT, USDT/USDS, PYUSD/USDS, etc. (apyBase 0,1–5%). Excluídas por qualidade: ZEC, MU, ANT, SPCX (volume real mas alts de menor liquidez/risco).
- Fee APR base é bruto (volume 24h, TVL total). O APR efetivo abaixo usa a **liquidez ativa lida on-chain** e já desconta protocol fee.

## 2. Metodologia
- **Liquidez ativa:** `slot0()`/`liquidity()`/`fee()` on-chain (Ethereum, BSC) e API Orca (`liquidity`, `sqrtPrice`, `feeRate`, `protocolFeeRate`). Contratos verificados: `factory.getPool` devolve a própria pool (Uniswap v3 Eth; Pancake v3 BSC).
- **Protocol fee (on-chain):** Uniswap v3 WETH/USDT `feeProtocol=68` → 25% das fees ao protocolo; Orca `protocolFeeRate=1300` → 13%; Pancake BSC USDT/WBNB `feeProtocol`=3300 por token (lido do slot0 e interpretado com denominador 1e4 → 33%; interpretação do código Pancake, a confirmar); Pancake Base 1200 → 12%.
- **Fee em range:** `Vol × fee × (1−protocolFee) × L_user/(L_pool+L_user)` com posição de referência $10k (o APR é independente do tamanho para posições pequenas). **Realista** = mediana do volume dos últimos 3 dias completos (GT: Orca 65,1M; ETH/USDT 37,8M; BNB 61,8M); **Conservador** = volume 24h, liquidez concorrente ×1,5 e percentil 25 do tempo em range.
- **Tempo em range (TIR):** simulação com 41 dias de velas horárias reais; "recentrar diariamente" = janelas de 24h com range recentrado a cada entrada (TIR ponderado pelo volume); "semanal estático" = janelas de 7 dias sem recentrar. APR efetivo = fee em range × TIR.
- **IL:** fórmula Uniswap v3 vs HODL da alocação inicial. IL do backtest (41 dias, vol realizada 75–91% e queda de ~38% do ETH) é só informativo.
- Volume validado: GT vs Orca API 24h (44,01M vs 44,16M); GT vs DeFiLlama 7d (ETH/USDT 248M vs 262M).

## 3. Volatilidade (horária, GeckoTerminal) e movimento diário
| Ativo | Vol 7d | Vol 30d | Range 7d | Range 30d | Amplitude média diária H/L (7d / 30d) |
|---|---|---|---|---|---|
| SOL | 74,9% | 90,9% | 55,40–63,27 (14,2%) | 52,14–82,44 (58,1%) | 7,8% / 8,0% |
| ETH | 73,1% | 85,7% | 1 303,92–1 538,78 (18,0%) | 1 257,20–2 022,23 (60,9%) | 7,5% / 6,8% |
| BNB | 63,5% | 75,3% | 419,41–468,28 (11,7%) | 406,09–657,66 (61,9%) | 5,9% / 6,0% |

Com amplitude diária de ~6–8%, ±3% sai do range muitas vezes por dia; ±5% é o ponto onde ainda se capta ~90% do volume (TIR 89–93% recentrando todos os dias).

## 4. As 3 recomendações acionáveis HOJE

### 4.1 SOL/USDC — Orca Whirlpool (Solana), 0,04%
1. **Pool:** `Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE` (tickSpacing 4, config 2LecshUwdy9xi7meFgHtFJQNSKk4KdTrcpvaB56dP2NQ). https://www.orca.so/pools/Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE · https://www.geckoterminal.com/solana/pools/Czfq3xZZDmsdGdUyrNLtRhGc47cXcZtLG4crryfu44zE (HTTP 200). TVL $14,24M, vol 24h $44,16M, fees 24h $17 641, rewards 0.
2. **Range apertado ±5%:** spot 57,789 → **54,899 – 60,697** (−5,00% / +5,03%), ticks **−29 024 / −28 020** (tick atual −28 511). Opção agressiva ±3%: 56,053 – 59,543, ticks −28 816 / −28 212. Opção moderada ±8%: 53,149 – 62,421, ticks −29 348 / −27 740.
3. **Alocação à entrada (valor):** ±5%: **48,9% SOL / 51,1% USDC** (±3%: 49,5/50,5; ±8%: 48,0/52,0). **IL nos limites (informativo):** ±5% −1,33% (em 54,90) / −1,22% (em 60,70); ±3% −0,78% / −0,75%; ±8% −2,22% / −1,89%.
4. **Fee APR líquido (protocol fee 13%), ±5%:** em range 173% (0,47%/dia). Recentrando diariamente (TIR 89%): **realista 155% APR → 0,42%/dia → 2,97%/semana**; conservador **71% → 0,19%/dia → 1,36%/semana**. Sem recentrar (janela de 7 dias, TIR 53%): 91% → 0,25%/dia → 1,75%/semana. ±3%: realista 217% (0,60%/dia, 4,17%/sem), conservador 80% (0,22%/dia, 1,53%/sem). ±8%: realista 105% (0,29%/dia, 2,02%/sem), conservador 49% (0,14%/dia, 0,95%/sem).
5. **Plano de entrada hoje:** sem gatilho de volume. Abrir posição na UI da Orca com os ticks acima, em ambos os lados na alocação indicada; se o spot se afastar >1% do ponto de referência (57,79) antes de mintar, deslocar o range mantendo a largura. Custos Solana: taxa base fixa + rent da posição; taxas de prioridade amostradas variam muito (não quantificado em USD).
6. **Gestão fora de range:** *abaixo do range* ficas 100% SOL (compra a desconto de um token que aceitas segurar): em vez de realizar, mintar um range **só-SOL acima do spot** (ex.: [spot, spot+5%]) sem swap — ganha fees e vende SOL em subidas; ou esperar o regresso (a posição volta a ganhar). *Acima do range* ficas 100% USDC (lucro realizado): mintar um range **só-USDC abaixo do spot** ([spot−5%, spot]) para recomprar SOL em recuos a ganhar fees. Recentrar (fechar e reabrir ±5%) quando fechar 1h a ≤1% de um limite ou fora de range >6h — cada recentragem realiza o IL acumulado. Trocar de pool se vol/TVL 24h < 1,5 três dias seguidos ou APR conservador < 30%. **Riscos:** vol 75–91% (IL e saídas frequentes: no backtest de 24h as fees médias foram 0,51% vs IL realizado médio −0,78%, net vs HODL −0,27%/dia, 63% de janelas positivas), volume em queda (92,1→65,1→61,6M nos últimos 3 dias), risco de contrato/Solana, JIT/MEV.

### 4.2 WETH/USDT — Uniswap v3 (Ethereum), 0,05%
1. **Pool:** `0x11b815efb8f581194ae79006d24e0d814b7697f6` (tickSpacing 10; factory 0x1f98431c8ad98523631ae4a59f267346ea31f984, getPool verificado). https://app.uniswap.org/explore/pools/ethereum/0x11b815efb8f581194ae79006d24e0d814b7697f6 · https://www.geckoterminal.com/eth/pools/0x11b815efb8f581194ae79006d24e0d814b7697f6 (HTTP 200). TVL $12,78M, vol 24h $19,54M, Vol/TVL 1,53.
2. **Range apertado ±5%:** spot 1 464,23 → **1 389,97 – 1 537,69** (−5,07% / +5,02%), ticks **−203 950 / −202 940** (token0 = WETH; tick atual −203 430). ±3%: 1 419,47 – 1 508,75, ticks −203 740 / −203 130. ±8%: 1 346,20 – 1 582,93, ticks −204 270 / −202 650.
3. **Alocação à entrada:** ±5%: **48,5% WETH / 51,5% USDT** (±3%: 49,1/50,9; ±8%: 48,2/51,8). **IL nos limites:** ±5% −1,36% / −1,20%; ±3% −0,80% / −0,74%; ±8% −2,22% / −1,92%.
4. **Fee APR líquido (protocol fee 25%), ±5%:** em range 155% (0,43%/dia). Recentrando diariamente (TIR 89%): **realista 138% → 0,38%/dia → 2,65%/semana**; conservador **48% → 0,13%/dia → 0,91%/semana**. Semanal sem recentrar: 74% (0,20%/dia, 1,43%/sem). ±3%: realista 193% (0,53%/dia, 3,71%/sem), conservador 46% (0,12%/dia, 0,87%/sem). ±8%: realista 95% (0,26%/dia, 1,82%/sem), conservador 34% (0,09%/dia, 0,65%/sem).
5. **Plano de entrada hoje:** mint único na UI da Uniswap com os ticks acima (aprovar WETH e USDT). Gas medido: 0,071 gwei → ~650k gas (unidades assumidas) ≈ $0,07. Se o spot se afastar >1% de 1 464, recalcular mantendo ±5%.
6. **Gestão fora de range:** *abaixo* ficas 100% WETH (compra a desconto): re-entrada só-WETH acima do spot ([spot, spot+5%]) sem swap, ou esperar regresso; *acima* ficas 100% USDT (realização): re-entrada só-USDT abaixo do spot ([spot−5%, spot]). Recentrar quando fechar 1h a ≤1% de um limite ou >6h fora. Trocar de pool se vol/TVL < 1,0 três dias seguidos ou APR conservador < 30% (ex.: Orca SOL/USDC). **Riscos:** conservador cai muito porque o volume 24h (19,5M) está abaixo da mediana 3d (37,8M); IL (backtest 24h: fees 0,26% vs IL −0,67%, net −0,41%/dia); protocol fee 25%; risco USDT; MEV/JIT.

### 4.3 USDT/WBNB — PancakeSwap v3 (BSC), 0,01%
1. **Pool:** `0x172fcd41e0913e95784454622d1c3724f546f849` (fee 100, tickSpacing 1; factory 0x0bfbcf9fa4f9c56b0f40a671ad40e0805a091865, getPool verificado). https://www.geckoterminal.com/bsc/pools/0x172fcd41e0913e95784454622d1c3724f546f849 (HTTP 200) · https://pancakeswap.finance/liquidity/pool/bsc/0x172fcd41e0913e95784454622d1c3724f546f849 (redireciona, HTTP 302). TVL $7,03M, vol 24h $35,70M, Vol/TVL 5,08 (o mais alto desta lista com TVL > $5M).
2. **Range apertado ±5%:** spot 451,14 USDT/BNB → **428,55 – 473,71** (−5,01% / +5,00%), ticks **−61 609 / −60 607** (token0 = USDT, token1 = WBNB; tick atual −61 121; tick mais baixo = BNB mais caro). ±3%: 437,60 – 464,70, ticks −61 417 / −60 816. ±8%: 415,01 – 487,26, ticks −61 891 / −60 286.
3. **Alocação à entrada:** ±5%: **48,7% WBNB / 51,3% USDT** (±3%: 49,3/50,7; ±8%: 48,0/52,0). **IL nos limites:** ±5% −1,33% / −1,20%; ±3% −0,78% / −0,74%; ±8% −2,21% / −1,89%.
4. **Fee APR líquido (protocol fee 33% — a confirmar, ver metodologia), ±5%:** em range 113% (0,31%/dia). Recentrando diariamente (TIR 93%): **realista 105% → 0,29%/dia → 2,01%/semana**; conservador **43% → 0,12%/dia → 0,83%/semana**. ±3%: realista 155% (0,42%/dia, 2,96%/sem), conservador 52% (0,14%/dia, 1,00%/sem). ±8%: realista 69% (0,19%/dia, 1,32%/sem), conservador 27% (0,08%/dia, 0,53%/sem). Backtest 24h (±5%): fees 0,39% vs IL −0,57% (net −0,18%/dia, 73% de janelas positivas — o melhor perfil das três, BNB tem a menor vol: 63,5% 7d).
5. **Plano de entrada hoje:** mint na UI da Pancake com os ticks acima. Gas medido 0,05 gwei BSC → ~650k gas (assumido) ≈ $0,015, logo recentrar custa quase nada.
6. **Gestão fora de range:** *BNB abaixo do range* → 100% WBNB (compra a desconto): re-entrada só-WBNB acima do spot sem swap; *BNB acima* → 100% USDT (realização): re-entrada só-USDT abaixo do spot. Recentrar quando fechar 1h a ≤1% de um limite ou >6h fora. Trocar de pool se vol/TVL < 2 três dias seguidos. **Riscos:** protocol fee alto; BSC (centralização) e USDT; volume concentrado em 1 par; fee de só 0,01% → depende de volume contínuo (mediana 3d 61,8M).

## 5. Alternativas (não escolhidas)
- Orca cbBTC/USDC 0,04% (`HxA6SKW5qA4o12fjVgTpXdq2YnZ5Zv1s7SB4FFomsyLM`): ±5% realista 151% / conservador 50%, mas TVL $2,86M e volume a cair (15,1→11,1→8,7M) → fica atrás do BNB pela robustez da liquidez.
- Pancake v3 Base WETH/USDC 0,01% (`0x72ab388e2e2f6facef59e3c3fa2c4e29011c2d38`): ±5% 128% / 38%, TVL $2,54M.
- Meteora DLMM SOL/USDC e Raydium CLMM SOL/USDC: mesma exposição SOL com menos TVL (2,34M e 4,63M); não modelados (estrutura de bins / conta CLMM não descodificada neste scan).

## 6. Fontes e limites
DeFiLlama Yields (12/12), GeckoTerminal v2, Orca API, RPCs públicos. Limites: 41 dias de histórico numa só regime; L atual constante no backtest; APR efetivo assume recentragem diária e custos de gas baixos; o Reward APR é zero em todas (sem emissões).
