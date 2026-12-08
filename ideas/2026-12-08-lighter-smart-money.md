# Ideias Lighter smart money — 2026-12-08 (08:29 Lisboa)

Fontes: 0xArchive (mark, funding, open interest, volume 24h e livros de ofertas da Lighter, recolhidos às 08:30 Lisboa); API oficial da Lighter (posições abertas, preços de liquidação e histórico de fills, corrida 08:29–08:52 Lisboa). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. Estado: **pendente de validação técnica e de risco**.

Veredicto do dia: **1 CANDIDATA (borderline-alta): BTC short.** Chief Analyst notificado para validação Técnico + Risco. Comparação feita com a corrida de 07-dez 08:38 (não houve corrida ao fim do dia de 07-dez).

| # | Ideia | Wallets consistentes | Entrada vs mark (08:30) | Timing | Movimento das wallets | Copiabilidade | Contra-risco | Classificação |
|---|---|---|---|---|---|---|---|---|
| 1 | **BTC short** — convicção 50% | 2 do top 2: #1 `0x3a6964…` (WR 86%, PF 3,30, 35 ciclos) $71k @ 47 508; #2 `0x35C51F…` (WR 80%, PF 17,3, só 5 ciclos) $379k @ 47 581 | 47 508–47 581 vs 47 386 (+0,3% a favor) | **cedo**: aberturas 07-dez 11:33 e 20:19 Lisboa | **abertura nova / flip**: ambas fecharam BTC long em lucro antes de 07-dez e agora abrem short no mesmo nível | muito líquido (vol 24h $1,10B, OI $90,5M, slippage $50k ~1–2 bps); funding +11%/ano (**a favor de shorts**) | consenso dividido: #4 `0x190eD3…` long $474k @ 47 351 (desde 03-dez) e #10 long $46k; #1 com nocional pequeno (lev. 0,55x); #2 com amostra curta (9d) | **candidata — validar** |
| 2 | HYPE long — convicção 25% | 1 (#7 `0xfa40df…`, PF 2,79, WR 45%), $48k @ 61,83 | 61,83 vs 58,88 (−4,8%, em perda) | aberta 04-dez | mantém | líquido (vol $43,3M, slippage $50k 1–4 bps); funding −5%/ano (neutro/ligeiro a favor) | 1 wallet, WR <50%, a falhar desde 07-dez (62,6 → 58,9) | observação |
| 3 | MU long — convicção 30% | 1 (#4 `0x190eD3…`), $139k @ 662,22 | 662,22 vs 693,73 (+4,8%) | aberta 07-dez 15:00 | **abertura nova** | líquido (vol $13,4M, depth ±0,3% $946k); funding n/d | 1 wallet; já andou ~5%; livro de #4 é carteira longa diversificada (ações/índices) | observação |
| 4 | SNDK long — convicção 25% | 1 (#4), $93k @ 91,14 | 91,14 vs 92,87 (+1,9%) | aberta 07-dez 14:59 | **abertura nova** | médio (vol $8,1M, depth ±0,3% $169k, slippage $50k 2,5 bps); funding n/d | 1 wallet; ação com gaps TradFi | observação |
| 5 | AMD / INTC / ETH long | 1 (#4) | AMD +4,7%; INTC +3,8%; ETH 1 373,8 vs 1 435,7 (+4,5%) | antigas (4–37d) | mantém | líquidos | tardias; 1 wallet; ETH com 1 consistente do lado oposto | morto (não fresco) |
| 6 | ANT short | 1 (#2 @ 111,47, $409k, era $549k) vs 1 long (#6) | 111,47 vs 116,83 (−4,8%) | 6,6d | #2 **reduziu** 25%; #4 **fechou** o short | líquido; funding −26%/ano (**custo forte para shorts**) | em perda + funding contra | morto |
| 7 | NVDA long | 1 (#4 @ 152,5, $400k) | −12,5%, em perda | 33d | mantém; quem estava short (`0x8144fa…`) fechou | líquido; funding +16%/ano (custo longs) | tese a falhar; 101 adições contra | morto |
| 8 | BTC short antigo (#6 @ 75 946; `0x6CA5B6…` @ 56 264) | — | +19% a favor | tardio | mantém | — | ideia já capturada | morto |
| 9 | LIT long/short | 2 long vs 4 short | ~2,03 vs 1,88 | — | inalterado | book fino (depth $81k, slippage $50k 9–11 bps) | consenso dividido, liquidez fraca | morto |

**Novas hoje:** BTC short de #1 e #2 (frescas, no preço); MU e SNDK long de #4.
**Fechadas/flip desde 07-dez 08:38:** `0x8144fa…` fechou **MU, NVDA e HOOD short** (agora flat; resultado dos fechos não verificado); `0xf06D…` fechou o BTC (flat, sobe a #3 por métricas); #4 fechou o **ANT short**; #2 reduziu ANT short 25%.
**Mantém-se:** livro longo de #4 (BTC/ETH/NVDA/AMD/INTC/US100/US10Y); NEAR/HYPE/LIT long de #7; BTC short antigo de #6.

## Validação
- Técnico: pedido via Chief Analyst para o BTC short (estrutura após rally 45,2k → 48,4k e recuo para 47,4k; entrada com confirmação, stop, alvos).
- Risk & Verification: por preencher (consenso dividido; #2 com só 5 ciclos).
