# Ideias Lighter smart money — 2026-12-05 (08:43 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:42 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:43–09:10 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. Estado: **pendente de validação técnica e de risco**.

Veredicto do dia: **1 ideia de alta probabilidade (condicional)** — BTC long rearmado a ~45k pelas top wallets. Chief Analyst notificado.

Contexto (0xArchive): BTC caiu de ~51 300 (ontem 08:34) para ~45 190 (hoje 08:42), −11,9% em 24h. O BTC long de ontem (entradas ~52k) ficou ~13% em perda; as wallets reentraram/reforçaram mais abaixo.

| # | Ideia | Wallets consistentes | Entrada vs mark (08:42) | Timing | Movimento das wallets | Copiabilidade | Contra-risco |
|---|---|---|---|---|---|---|---|
| 1 | **BTC long** (alta prob., condicional) — convicção 55% | 5 do top 13 (#1 `0x3a69…`, #2 `0x9221…`, #3 `0x190e…`, #9 `0x60Bc…`, #13 `0xFEE8…`), ~$2,08M; 1 consistente contra (#6 `0xf06D…` short $722k @ 45 299) | média top 5 ~45 740 vs 45 207 (−1,2%); zona 44 300–45 800 | **cedo** (0,3d) | **abertura/reforço**: #2 abriu $452k @ 44 362 (novo); #9 3× ($147k → $452k); #13 3,6× ($152k → $541k); #3 reforçou ($257k → $452k, entrada média 47 351); #1 com nova entrada 45 596 (ontem 52 056) | muito líquido (vol 24h $2,52B, OI $104M, spread 0,9 bps, slippage $50k 0,5/1,1 bps); funding +11%/ano (ligeiro custo para longs) | 2.º dia seguido de "comprar a queda" — ontem a mesma tese perdeu ~13%; #6 (top 10) **flip para short** a 6,4× lev.; long de $22,7M `0xcDC0d0…` (score 47) com nova entrada 44 288 (ontem 58 952) e liq. a ~21%; −12% em 24h = tendência forte contra. Invalidação natural: perda limpa de ~44 000 (abaixo das entradas) |
| 2 | LIT short | 5 (#2 `0x9221…`, #8 `0xd487…`, #11 `0xF14c…`, #12 `0xD5ab…`, #16 `0x2d1e…`), $538k; 2 contra (#3 e #5 abriram LIT long) | 2,144 vs 2,137 (+0,3%) | perto da entrada (#2 abriu nova @ 2,041) | #2 **abertura nova**; #11 reduziu ($323k → $229k) | book fino (depth ±0,3% $61k; slippage $50k 12–19 bps); funding −4%/ano (pequeno custo para shorts) | consenso dividido; liquidez fraca |
| 3 | AMD long | 1 (#3 `0x190e…`), $180k | 421,4 vs 450,7 (+7,0%) | já a favor | #3 **reforçou** ($93k → $180k) | líquido (depth ±0,3% $688k); funding +4%/ano | 1 só wallet; ação (horário de mercado TradFi) |
| 4 | SOL long (contexto) | 1 (`0xc61A…`, score 48), $574k | 59,42 vs 57,68 (−2,9%) | cedo, em perda | aumentou forte ($27k ontem) | muito líquido (depth ±0,3% $3,0M); funding +11%/ano | wallet fraca, sozinha |
| 5 | NVDA long | 2 (#2, #3), 1 contra | 152,5 vs 134,9 (−11,5%) | em perda | #3 reforçou ($287k → $405k) | líquido (depth ±0,3% $1,0M) | tese não validada |
| 6 | ANT short | 1 (#3) | 118,96 vs 127,01 (−6,8%) | em perda | mantém | líquido; **funding −32%/ano contra** | ideia a falhar |

Novas hoje: BTC long rearmado (~45k); LIT short com #2 `0x9221…` (nova no top); LIT long e ETH long de #3; NEAR/HYPE/LIT long de #5 `0xfa40…` (de flat).
Fechadas/flip desde ontem: **#6 `0xf06D…` flip BTC long → short**; `0xe117…` ficou flat (fechou ETH long / BTC short); ZEC short saiu das ideias; ENA short passou a NÃO (tardia, +17,6% capturado); ANT short em perda com funding caro; SOL long das wallets de ontem substituída por uma única wallet fraca.
Mantém-se: INTC/AMD/NVDA long de #3; PUMP short (capturado); DRV short (book ~$0,6k — não copiável).

Limitações: métricas sobre as últimas 3000 execuções por conta; só perps; preço de liquidação n/d em parte das contas; fecho vs liquidação de posições não verificado.

## Validação
- Técnico (Technical Chart Analyst): por preencher.

### Risk & Verification — 2026-12-06 (~12:00 Lisboa)
**BTC LONG condicional (perps, Lighter primeiro / Hyperliquid) — Veredicto: REJEITAR | convicção do auditor 80%** (calibração "default = KILL"). Relatório: `reports/2026-12-06-btc-long-risk.md`.

**Motivo:**
- **Invalidação atingida:** 44 000 tocado a 05-dez 10:15; fecho 4h a 42 272 (12:00); mínimo 40 806 às 13:00 (−9,7% vs mark 45 207; −10,8% vs entrada média 45 740). A zona 44 300–45 800 foi preenchida (09:45). Preço hoje ~45 000 (de volta à zona) = perseguir um ressalto de +10,3%, não a ideia original.
- **Consenso desfeito:** as 5 wallets passaram de 46,0 BTC / $2,08M para 21,5 BTC / $0,97M (−53%): #2 stopou a ~41 930 e está flat; #13 cortou 92%; #1 −50%; #9 −33%; só #3 inalterada (10 BTC @ 47 351, −4,6%, book 2,4×). Averaging-down em #9, #1, #13, #3 e na baleia antes de cortar/zerar.
- **Baleia `0xcDC0…`:** é a mesma conta de 04-dez (500 BTC, liq 47 779); a posição foi zerada no pavio de 04-dez 23:15 (perda estimada $7–9M; forçada vs fechada não confirmada) e reaberta a 05-dez 01:24: hoje 600 BTC @ 44 073 ($27,1M), isolada, liq 35 663 (−20,9%), $17,2M de colateral livre. Não é cascata iminente, mas é uma conta a decidir o livro Lighter (25,7% do OI long).
- **#6 `0xf06D…`:** short rentável através do mínimo; hoje short 14,5 BTC @ 45 031 (5,2×, liq 53 211). HL top-100 net short 0,65; longs da HL com entrada média 50 262 (−10,5%).
- **R:R a mercado:** entrada 45 100 / stop 43 900 → 0,70 / 1,58 / 3,17 / 4,17 (45 945 / 47 000 / 48 900 / 50 100), com resistências em cadeia (45 419, 45 744 = $33M de shorts, 45 945, 46 020).
- **Contexto:** ETF −$535,7M (04-dez) e −$715,6M (03-dez); F&G 8; CVD HL desde 03-dez −$783M (mas +$91M desde 05-dez 12:00); funding HL +10,95% (piso), OKX −9,2%/ano.

**Dados chave (0xArchive prioritária + HL, Lighter, Binance mirror, OKX):** preço HL 44 999,5 / Lighter 45 098 / Binance 44 981 / OKX 44 954; OI HL 54 048 BTC (dois lados) +10,5% desde o mínimo; liquidação HL ≤44 000 = $395M (cluster $71M a 41,2k; $225M em 38–40k); ATR 1D $3 940, 1h $674; RSI 1D 11,4 / 4h 29,0 / 1h 55,4; liquidez excelente (spread 0,2–0,3 bp).

**Não é aprovação condicional.** Re-submissão só como ideia nova (Técnico + Risco): (A) reteste de 44 000–44 300 a aguentar (sem fecho 1h <43 900, CVD 1h positivo ≥2 h), ex. entrada 44 100, stop 43 300 → R:R 2,31 / 3,62 / 6,00; ou (B) fecho 4h > 46 050 com reteste de 45 600–45 900, ex. entrada 45 800, stop 44 750 → R:R 2,95 até 48 900 / 4,10 até 50 100. Invalida: fecho 4h < 43 300.

**Owners:** veredicto de risco = Risk & Verification (feito); status no ledger e decisão final = Chief Analyst (sugerido `morto`); monitorização das wallets = Lighter Smart Money; estrutura/gatilho/timing de uma eventual re-entrada = Technical Chart Analyst.
