# Risk & Verification — STRK SHORT perp (HL Smart Money, wallet 0x888e…6d77) — 2026-12-07 (09:35–09:55 Lisboa)

Só leitura. Nenhum trade executado. Sizing é decisão do utilizador (sem limite imposto). Fontes: **0xArchive** (prioritária: resumo, funding, OI, CVD, livro L2 HL e Lighter, mapa de liquidação, mapa de triggers, liquidações, posições por mercado e por conta HL, fills da conta) e confirmação independente com API pública Hyperliquid (clearinghouse, fills, portfolio, candles), API pública Lighter, Binance mirror (data-api.binance.vision, spot), OKX v5 (swap), CoinGecko e imprensa cripto (catalisadores). Onde um número vem do 0xArchive está indicado.

## Veredicto: REJEITAR (o plano tal como formulado: seguir o short da wallet a mercado) — convicção do auditor 75%

Convicção = juízo do auditor, não probabilidade estatística. Default = KILL. O short é líquido e a wallet é de qualidade, mas **não é um setup de alta probabilidade para um utilizador que tem de definir stop**: (1) **a entrada já passou** (preço 0,0560 vs 0,0587 da ideia, −4,6% em 1 h; o preço está agora abaixo da média da wallet, 0,0577, e os 7,8 M de unidades que ela adicionou entraram a 0,0651); (2) **a invalidação não existe de forma utilizável**: a wallet não tem stop (liq. HL 0,197 = +252%; colateral ~US$3,1 M em USDC na conta unificada), o stop estrutural fica acima de 0,0686 (+24%) ou de 0,07275 (+31%, invalidação do Técnico) e dá R:R 0,2–1,2, e um stop curto (0,0610) é ~1× ATR 1h numa moeda com ATR diário de 15,6%; (3) **estrutura de squeeze**: funding negativo há 5 dias (shorts a pagar, −30% a −160%/ano), livro de compra fino (US$137k em +0,5%), OI dominado por poucas baleias (top-9 shorts = 49% do OI de um lado, 5 deles em perda), catalisadores nos dois sentidos (L1 quântico/testnet ≤45 dias, Upbit hoje) e só um catalisador a favor (unlock de 15-dez, 1,6% do circulante). A ideia só volta como **ideia nova** com a condição da secção 7.

## 1. Alegações verificadas

| Alegação | Resultado | Dados |
|---|---|---|
| Wallet 0x888e000c78b8f1aada5b3c99f880794907b76d77, short STRK | ✔ | HL clearinghouse + 0xArchive: −17 777 917 STRK, entrada média 0,05773, valor US$995k, uPnL +US$30k a 0,0560; cross, alavancagem 5× |
| Entrada média 0,0577 | ✔ | fills: 0,0394 (12-03 18:35, 4,06 M un.), 0,0590 (12-06 04h), 0,0646 (12-06 18h), 0,0575 (12-07 00h), **0,0651 (12-07 07h, 7,79 M un.)**; média ponderada 0,05773 |
| Preço ~0,0587 | ✘ desactualizado | HL mark 0,05597 · Lighter 0,05596 · Binance spot 0,05602 · OKX swap 0,05597 (09:36–09:40). O 0,0587 era do fecho da hora das 08:00; a 07:00–08:00 houve pico 0,0686 e queda de −18% |
| Posição duplicada em 24 h ($516k → $1,04M) | ✔ aprox. | de 5,78 M un. (12-06 17:00) para 17,78 M un. = +208% em unidades; 444 fills de venda ≈ US$0,76 M vendidos nas últimas 24 h (fills HL; a ideia diz 451); 282 fills só na hora 07:00 (US$507k) |
| +98% em 7 d | ✔ (subestima) | CoinGecko +92,7% 7d; HL candles 1D: 0,0296 (11-30) → 0,0559 = +89%; **mínimo 12-02 0,0245 → máximo 12-06 0,0817 = +233%**; já devolveu −31% do máximo |
| PF 8,6 e 13/13 semanas positivas | ◐ parcialmente verificado | semanas ISO 45–50 (fills HL, líquido de comissões, sem funding): todas positivas; PF realizado da janela = 22 (não é o mesmo período); portfolio HL (amostras ~semanais) mostra PnL perp cumulativo sempre a subir desde 09-set (13 semanas) e total US$7,7 M. **PF 8,6 não reproduzível sem 13 semanas de fills; marcar como não verificado.** Histórico longo é irregular: 2025 teve drawdown de +US$590k para −US$320k |
| Nenhuma outra wallet consistente no trade | ✔ não contraditório | 0xArchive `get_market_positions`: 9 shorts e 6 longs ≥ US$289k (ver §3); não classifiquei as outras (classificação é do HL Smart Money) |
| Funding ligeiramente negativo | ✔ mas subestimado | HL actual −0,0039%/h (−34%/ano); média 12-02→12-07 ≈ −0,0062%/h (−55%/ano), 28 de 30 janelas de 4h negativas, picos −0,0186%/h; Lighter −0,0153%/h (−134%/ano); OKX −0,0696%/8h (−76%/ano) |
| Liquidez volume 24 h $63,7 M, OI ~$19 M | ✔ | HL vol 24h $63,1 M; OI 330,3 M un. × 0,056 = **US$18,5 M dois lados (≈US$9,25 M por lado, 2,1% do market cap US$443 M)** |

## 2. Tese vs hedge (livro completo da wallet)

- **Posições abertas (HL, 09:36):** BTC **long 40,0 BTC a 44 779 (40×, cross, notional US$1,93 M, uPnL +US$140k)**; STRK short US$995k; mais ~30 shorts residuais em alts (US$0,12 M no total, a maioria com ROE +200–460%: ANIME, APE, BERA, AVNT, TRUMP…). Net: **long ≈ US$0,81 M**; STRK = 89% do notional short e 33% do bruto.
- **Conclusão: o STRK short NÃO é um hedge do BTC long.** É a posição direcional dominante entre as alts. O livro é “long BTC alavancado + fade de alts”; a correlação STRK/BTC protege só em parte (STRK pode subir sozinho, como em 12-03 e 12-05 com BTC a cair: BTC 58,9 k → 43,1 k (12-02→12-05) enquanto STRK +155%).
- **Averaging up (sim):** abriu a 0,0394 (12-03), reforçou a 0,059 / 0,0646 / 0,0575 e **7,79 M un. a 0,0651** na hora do pico de hoje. Ficou em perda não realizada no máximo (0,0817) e só está em lucro (+3%) porque o preço caiu hoje. Não é “entrada fresca”; é uma escada de reforços contra a tendência com horizonte de semanas.
- **Alavancagem/tolerância da wallet ≠ a nossa:** conta unificada (`userAbstraction = unifiedAccount`), colateral em spot USDC ~US$3,1 M, valor total da conta ~US$3,74 M, notional bruto US$3,05 M (0,8×). O STRK short é ~0,27× o equity. **Liq. HL 0,1969** (+252%). O mapa de liquidação do 0xArchive tem um cluster de US$1,04 M a 0,0697 (8 contas), que coincide com o cálculo “só margem perp” desta wallet — provável artefacto de modelação de conta unificada (não confirmado). **Em qualquer caso a wallet sobrevive a um retorno a 0,0817 sem stress; nós não.**
- **Horizonte:** a mesma wallet manteve um short STRK durante ~12 meses (entrada 0,104, fechado a 0,03 em 11-20 com ~US$218k realizados nos fills de 5 a 20-nov) e voltou a abrir em 12-03. É posição de semanas a meses, fora do perfil curto/médio do utilizador.
- **Tamanho no mercado:** 17,78 M un. = **10,8% do OI de um lado** em HL; o próprio cover da wallet seria um comprador relevante (ask US$312k em +1%). Execução dela (7,8 M un. numa hora) é parte do fluxo — copiar nível é copiar o impacto dela.

## 3. Lotação de shorts e risco de squeeze

- **OI HL (0xArchive, 4h):** 410 M un. (12-02) → 348 M (12-03 00:00) → pico 545 M (12-03 16:00) → 318 M (12-05 00:00) → 332 M (12-05 12:00) → **330 M agora**. OI em unidades −20% enquanto o preço dobrou: assinatura de short squeeze (shorts a fechar/liquidar). Após o pico de 12-06 voltou a crescer em $ (US$5,4 M → US$9,25 M por lado).
- **Quem segura o OI (0xArchive, posições ≥ US$289k):** shorts: 0x888e 17,8 M · 0x3ee6 13,0 M (0,0592, +US$43k) · 0x07fd 9,7 M (0,0374, **−US$180k**) · 0x8cc9 7,8 M (0,0487, −US$57k) · 0x2fcb 7,5 M · 0x4fe0 7,1 M (−US$18k) · 0x9df2 6,6 M (−US$73k) · 0x5f94 6,1 M (0,0410, −US$91k) · 0xacb6 5,2 M (0,0366, −US$100k) = **80,8 M un. = 49% do OI de um lado**. Longs: 0x258a 14,6 M · 0x5647 12,8 M · 0x5986 12,0 M (0,0389, +US$205k) · 0x1e06 8,1 M · 0xecb6 7,0 M · 0x382b 5,5 M = 60 M = 36%. Mercado dominado por ~15 contas; **5 shorts estão em perda de US$57k–180k** (combustível de capitulação se o preço voltar a 0,065+).
- **Liquidações forçadas (0xArchive, mapa a ±25%, 09:31):** shorts acima: ~US$0,45 M entre 0,058 e 0,071 excluindo o cluster de US$1,04 M a 0,0697; longs abaixo: US$1,2 M entre 0,0429 e 0,0549 (maior: US$384k a 0,0498). Liquidações 24 h: US$224k shorts / US$287k longs — baixas; **o combustível do squeeze já foi queimado em 12-03/12-06 (imprensa: US$7,4 M shorts liquidados só na 24 h de 12-06)** e não é a liquidação forçada que me preocupa hoje, é o **cover voluntário dos shorts em perda** e o funding.
- **Funding:** negativo em 28 de 30 janelas de 4h desde 12-02; custo de manter short (HL, média −0,0062%/h) ≈ 0,15%/dia (picos 0,45%/dia); Lighter −0,0153%/h ≈ 0,37%/dia. Marginal face ao ATR, mas é lotação.
- **Lighter:** STRK listado (market_id 104, comissões 0, 5× máx.); OI ≈ US$0,69 M por lado (12,3 M un.; US$1,38 M somando os dois lados); vol 24h US$9,9 M; **uma única conta (736346) tem short de 7,84 M un. = 64% do OI de um lado** (entrada 0,03825, −US$139k). Mercado fino, dominado por uma posição.
- **OKX swap:** rácio contas long/short 1,28 (mais contas long); OI US$12,6 M; funding −0,0696%/8h. Binance spot 24h US$125,6 M; perp Binance (imprensa) US$1,13 B em 24 h.
- **Squeeze history:** 12-03 (+77% intradiário, vol 99,7 M), 12-05 (+98% intradiário, 76,9 M), 12-06 (máx. 0,0817). Três ondas de compra em 4 dias, cada uma a ultrapassar a anterior até 12-06 12:00.
- **Catalisadores (imprensa, a validar na fonte):** (a) 12-03 StarkWare apresenta L1 independente resistente a quântica, testnet em ≤45 dias (≈ meados de Jan), mainnet Q1 2027; STRK seria o activo nativo — narrativa que pode continuar a atrair; (b) Upbit abriu STRK/BTC e USDT em 12-07 e agenda KRW (16:40 KST = 07:40 UTC): a vela das 07:00 UTC (vol US$9,8 M, máximo 0,0686) é esta; “comprar o rumor, vender a notícia” já aconteceu; (c) **unlock 15-dez: até 127 M STRK (1,6% do circulante; ≈ US$7,1 M)** — pressão modesta mas real, a 8 dias. Todos os catalisadores de subida (testnet, listagens) podem repetir-se; só o unlock é a favor do short.

## 4. Liquidez e custos de execução (0xArchive, 09:36–09:40)

- **HL:** spread 3,6 bp (livro L2 completo 0xArchive; 7 bp na API pública, 20 níveis). Slippage de entrada (vender): **US$25k 10,5 bp · US$50k 17 bp · US$100k 29 bp · US$250k 50 bp · US$500k 77 bp**. Cover (comprar): US$25k 7,8 bp · US$50k 13,7 bp · US$100k 24 bp · US$250k 50 bp. Profundidade bids ±0,5% US$1,05 M; **asks ±0,5% US$137k, ±1% US$312k, ±1,4% US$559k** (lado do squeeze é fino).
- **Lighter (0xArchive):** spread 8,9 bp; slippage US$25k 16/11 bp · US$50k 27/22 bp · US$100k 37/37 bp · US$250k 58/63 bp; profundidade ≈US$328k bids / US$381k asks em ~±1,3%. Comissão 0%.
- **Custos por ida-e-volta (US$50k, HL, taker 0,045% assumido — tier do utilizador por confirmar):** comissões 0,09% + slippage ~0,31% + funding 24 h ~0,17% ≈ **0,6%** do notional; Lighter ≈ 0,5% (sem comissão, funding maior).
- Liquidez **não é o problema** para tamanhos pequenos/médios; o lado de compra (stop/cover) é o mais fino.

## 5. Tendência, momentum e stop (HL candles, 09:40)

- **Volatilidade extrema:** ATR14 15 m 4,4% · **1h 8,8% (0,00494)** · 4h 13,8% (0,0077) · **1D 15,6% (0,0087)**. RSI14: 15 m 42 · 1h 46 · 4h 57 · 1D 66. Preço +60% acima da SMA20 1D (0,0349).
- **Estrutura:** base 0,0245–0,034 (11-22→12-04); impulso 12-05 20:00 → máximo 0,0817 (12-06 12:00); **máximo mais baixo 0,0686 (12-07 07:00, hora da Upbit)**; mínimos 0,0522 (12-07 02:00) e 0,0545 (12-06). O preço (0,0560) está **a meio do range 0,0522–0,0686**, sem estar numa resistência nem num suporte: pior local para um short. Retracções do impulso 0,0245→0,0817: 38,2% = 0,0600; 50% = 0,0533; 61,8% = 0,0466.
- **Stop:** a invalidação lógica está a +24% (acima do máximo mais baixo 0,0686 → 0,0695) ou a +31% (0,0735, acima do máximo OKX 0,07275, a do Técnico) de 0,0560; um stop 0,0610 (acima de 12-07 05h) está a 0,5× ATR 4h / 1,0× ATR 1h — a vela das 07:00 sozinha andou 0,0587→0,0686. Stop no ruído.
- **CVD HL (0xArchive):** acumulado 12-03→hoje ≈ −US$0,3 M (4h) — sem tendência clara; hora 07:00 +US$1,47 M (compra agressiva no pico, onde a wallet vendeu) e 08:00–09:00 −US$0,5 M. Sem sinal de distribuição forte nem de esgotamento comprador.

## 6. R:R (gross e após custos ~0,6% do notional; funding incluído)

| Plano | Entrada | Stop | Risco | T1 0,0522 | T2 0,0466 | T3 0,0394 |
|---|---|---|---|---|---|---|
| A. Seguir agora (a mercado), stop do Técnico (invalidação 0,07275) | 0,0560 | 0,0735 | 31,2% | **0,22** (líq. 0,19) | 0,54 (0,51) | 0,95 (0,91) |
| A2. A mercado, stop acima do máx. inferior 0,0686 | 0,0560 | 0,0695 | 24,1% | **0,28** (líq. 0,25) | 0,70 (0,66) | 1,23 (1,18) |
| A'. A mercado, stop curto (no ruído) | 0,0560 | 0,0610 | 8,9% | 0,76 (líq. 0,65) | 1,88 (1,70) | 3,32 (3,05) |
| B. Reteste da oferta, stop do Técnico | 0,0640 | 0,0735 | 14,8% | 1,24 (líq. 1,15) | 1,83 (1,72) | 2,59 (2,45) |
| B+. Reteste alto 0,0650–0,0665, stop do Técnico | 0,0655 | 0,0735 | 12,2% | 1,66 (líq. 1,54) | 2,36 (2,21) | 3,26 (3,06) |
| B2. Reteste, stop apertado 0,0695 (só 0,18× ATR 1h acima do máx. 0,0686: zona de caça-stops) | 0,0640 | 0,0695 | 8,6% | 2,15 (líq. 1,94) | 3,16 (2,89) | 4,47 (4,12) |
| C. Quebra 0,0522 + reteste falhado | 0,0525 | 0,0562 | 7,0% | n/a (já abaixo) | 1,59 (líq. 1,39) | 3,54 (líq. 3,18) |

R:R líquido = (ganho − 0,6%) ÷ (risco + 0,6%). **O plano A (o que a ideia implica) tem R:R 0,2–0,9 e não aguenta custos nem ruído.** Os planos B só atingem R:R líquido ≥ 2 até T2 com entrada ≥ ~0,065 (B+) ou com stop apertado (B2), que é o stop mais provável de ser apanhado: o R:R “bom” do B2 é ilusório. C exige quebra confirmada e alvo longe (0,0466). Os níveis e stops 0,0735–0,0750 vêm do Técnico (owner dos níveis); aqui só medi R:R, ruído e risco.

## 7. Condições de re-submissão (como ideia nova, Técnico + Risco)

- **B+ (preferido):** rejeição da zona 0,0650–0,0665 (varre a zona, 1h fecha de volta abaixo de 0,0625, CVD 1h a virar negativo) → short ~0,0655, stop 0,0735 (acima da invalidação do Técnico; fecho 1h), R:R líquido ≥ 2 até T2 (calculado 2,21). Entradas mais baixas (0,0640 com stop 0,0735) dão só 1,72 até T2 → não passam. P(preenchimento ≥0,065) ≈ 20–25% em 24–48 h (+16% = ~1,2× ATR 4h; juízo, não backtest).
- **C:** fecho 4h < 0,0522 e reteste 0,0522–0,0535 a falhar, stop < 0,0562 (Técnico propõe stop 0,0610: R:R até 0,0466 cai para ~1,0; não passa).
- **Mortas/invalidam:** fecho 4h > 0,07275 (Técnico) ou máximo > 0,0817; ou OI a subir com preço > 0,0686 e funding a ficar mais negativo que −0,0100%/h (4.ª onda de squeeze).
- Não conta como confirmação adicional a wallet reforçar: já está provado que ela reforça contra a tendência.

## 8. Owners (um owner por etapa)

- **Risk & Verification** = este veredicto (feito). **Technical Chart Analyst** = gatilho/níveis de B ou C (a sua validação, reports/2026-12-07-strk-validacao-tecnica.md, chega a conclusão compatível: sem short válido agora, plano A = reteste 0,062–0,066 ≈ o meu B/B+; não refiz os níveis dele, só verifiquei R:R, stop vs ruído e risco). Complemento do Risco que o relatório técnico não tem: conta unificada com ~US$3,1 M de colateral spot (liq. 0,197), concentração do OI por conta, histórico de averaging up e fills. **HL Smart Money** = monitorização da wallet (fills, redução/cover; sinal útil: wallet a cobrir > 25% da posição). **Chief Analyst** = decisão final e estado no ledger (sugestão: `morto` como formulado; `borderline` só se Técnico validar B).

## 9. Limitações

- 0xArchive: respostas truncadas a ~20 kB pelo gateway (histórico de OI/funding/CVD parcial; livro HL: 58 níveis de bids/100 de asks; fills da wallet obtidos pela API pública HL). Liq. da wallet: HL (0,1969) vs mapa 0xArchive (cluster 0,0697) divergem; não resolvido. Funding Lighter assumido por hora. HL taker fee e tier do utilizador por confirmar. Notícias (L1, Upbit, unlock) de imprensa cripto, não verificadas na fonte primária. PF 8,6 não reproduzido; semanas recentes ✔. Classificação das outras wallets não feita (owner HL Smart Money). Sem dados Binance/Bybit perp (geo-bloqueio).
