# Ranking Lighter smart money — 2026-12-11 (manhã)

_Corrida da manhã: 2026-12-11, 08:29–08:55 hora de Lisboa. Fontes: 0xArchive (summary, order books, funding/OI; cache refrescada às 08:29) como prioridade; API oficial da Lighter (mainnet.zklighter.elliot.ai) para histórico de fills, PnL diário, posições live e preço de liquidação. Só leitura. Sem conselho financeiro._

Pool: 89 wallets; 19 consistentes após exclusões (HFT, market makers, multi-mercado sistemático, pools, one-trade, levantadas, PF<1).

## Top 10
| # | Endereço | Score | WR | PF | Ciclos | MDD 90d | Lev. ef. | Equity | PnL 30d |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0x565a65…CCB2 | 77 | 85% | 8.25 | 20 | 9% | 0.10x | $476,478 | $25,175 |
| 2 | 0x3a6964…3656 | 75 | 85% | 3.23 | 34 | 38% | 1.55x | $135,838 | $44,083 |
| 3 | 0x8144fa…6014 | 73 | 57% | 3.70 | 30 | 21% | 0.00x | $97,684 | $123,298 |
| 4 | 0x35C51F…5b85 | 71 | 67% | 8.07 | 6 | 43% | 1.10x | $364,673 | $233,349 |
| 5 | 0xf06DCd…921e | 66 | 76% | 1.35 | 17 | 60% | 0.00x | $114,743 | $71,454 |
| 6 | 0x190eD3…e10e | 64 | 91% | >20 | 11 | 52% | 1.76x | $1,133,567 | $295,222 |
| 7 | 0x78953d…d5eb | 64 | 100% | n/s | 1 | 12% | 0.35x | $447,319 | $53,013 |
| 8 | 0x71F12a…14b0 | 63 | 62% | 1.87 | 8 | 33% | 1.54x | $842,360 | $522,234 |
| 9 | 0xfa40df…e839 | 61 | 42% | 2.35 | 26 | 45% | 0.00x | $117,980 | $21,849 |
| 10 | 0xF14ca6…b439 | 56 | n/d | n/s | 0 | 17% | 0.25x | $1,041,764 | $269,654 |

## Alterações vs. ranking de 2026-12-10 (tarde)
- Top 9 praticamente inalterado (scores ±1–2). #10 mudou: entrou 0xF14ca6…b439 (0 ciclos fechados, sem WR/PF — sinal fraco) no lugar de 0xFEE810…bCe2.
- 0xc61AA0… (score 41) mantém-se entre as consistentes e é a fonte da cesta BTC short / BNB short / SOL long.

## Excluídos (resumo)
## Excluídos (top smart-money)
- #2 `0xf5705A79eF1Ec96360FAcFE9611b3A3F8542E785`: HFT / frequência demasiado alta (3377 fills/dia, 30.9 ciclos/dia); livro sistemático multi-mercado (101 mercados em 30d); 107 mercados abertos (não copiável)
- #3 `0xED6C5786c9b04Ef952c74f84B2B8b38aC5Bb523b`: HFT / frequência demasiado alta (4365 fills/dia, 8.7 ciclos/dia); market maker-like (vol30/equity 693×, PnL/vol 0.00031); 1 ciclo = 60% do lucro bruto (one-trade)
- #4 `0x24ab42f365FCff526Ce31aA6b0f4Dc11B8815cAf`: HFT / frequência demasiado alta (6000 fills/dia, 58.0 ciclos/dia); livro sistemático multi-mercado (49 mercados em 30d); 49 mercados abertos (não copiável); profit factor 0.74 < 1 em 29 ciclos (WR 55% mas perde dinheiro por ciclo — padrão martingala/média para baixo)
- #5 `0xBA6821740243395145204B7902d68D7A5Fa15800`: pré-filtro: volume 30d/equity = 2783× (HFT/MM-like)
- #8 `0xcDC0d0Ef3bB314abd0c0D1CAB9634D8e1C7EC191`: PnL 30d ou all-time ≤ 0
- #9 `0x3fDB61110c024cB7bD16Edb8887C8C74f681605E`: livro sistemático multi-mercado (37 mercados em 30d); 38 mercados abertos (não copiável); PnL 30d ou all-time ≤ 0; profit factor 0.46 < 1 em 11 ciclos (WR 36% mas perde dinheiro por ciclo — padrão martingala/média para baixo)
- #11 `0x77375A8c9d13bf79Afb2a87f1B0ac1dFd5F5Bf66`: HFT / frequência demasiado alta (1372 fills/dia, 0.0 ciclos/dia)
- #12 `0x47f5a6397B79deaAca5c456503E7C1A49357b942`: HFT / frequência demasiado alta (665 fills/dia, 0.0 ciclos/dia); 29 mercados abertos (não copiável)
- #13 `0x7c8B30fDbc13AaC8cC0a820f0dB84d7e3845f796`: 1 ciclo = 97% do lucro bruto (one-trade)
- #14 `0x6a878220B92007Ad4b492abBDaa3E6e4522859F8`: HFT / frequência demasiado alta (646 fills/dia, 0.0 ciclos/dia); 34 mercados abertos (não copiável)
- #15 `0x9221A960277fE388b899f58117aA9BD298463002`: profit factor 0.46 < 1 em 17 ciclos (WR 35% mas perde dinheiro por ciclo — padrão martingala/média para baixo)
- #16 `0x8a70632156f53e2FA1FC6ECF58cE839Ef31d896E`: holds longos (mediana 265d) — fora do perfil dias/semanas
- #17 `0x4b5Af8Be16d70bac5EB894B5D8317ECE5C20887f`: HFT / frequência demasiado alta (5591 fills/dia, 14.9 ciclos/dia)
- #19 `0xFBd359e3EdF32795DCA083157Dc0AE1721473196`: holds longos (mediana 267d) — fora do perfil dias/semanas
- #20 `0x828F54ee534957837f80C37E67D39fC548E522d0`: PnL 30d ou all-time ≤ 0; profit factor 0.08 < 1 em 6 ciclos (WR 33% mas perde dinheiro por ciclo — padrão martingala/média para baixo); 1 ciclo = 72% do lucro bruto (one-trade)
- #21 `0xd02cEeBa7ee9362262CfCfd85785Ebd1334C126a`: profit factor 0.33 < 1 em 18 ciclos (WR 67% mas perde dinheiro por ciclo — padrão martingala/média para baixo)
- #22 `0xD5abb71fcB8eF3401bB0f3205A3CA4cB7B875Ce4`: HFT / frequência demasiado alta (540 fills/dia, 0.0 ciclos/dia)
- #23 `0x7fDaFdE5cFb5465924316eCED2d3715494c517D1`: HFT / frequência demasiado alta (2970 fills/dia, 0.0 ciclos/dia)
- #24 `0x7ac0dB5dFa7D1DC7D1901B9AD50E8Bb1813B140E`: equity retirado / ≈ 0; 1 ciclo = 55% do lucro bruto (one-trade); holds longos (mediana 56d) — fora do perfil dias/semanas
- #25 `0x38EB8A50C7010D2C33ab24DD613C4E174c8F3b30`: PnL 30d ou all-time ≤ 0; profit factor 0.19 < 1 em 7 ciclos (WR 29% mas perde dinheiro por ciclo — padrão martingala/média para baixo); 1 ciclo = 58% do lucro bruto (one-trade)
- #26 `0x84C7A2a9331e5229D69688f01B3055Af63651ff1`: market maker-like (vol30/equity 123560128×, PnL/vol 0.00024); equity retirado / ≈ 0
- #27 `0x47570A79CdeF3F063e58FDcF37DD69c0E9689380`: HFT / frequência demasiado alta (522 fills/dia, 0.0 ciclos/dia)
- #28 `0xe357Fa9FeCB084F0303fF341B0bC55c89f2Bb5Ce`: HFT / frequência demasiado alta (5986 fills/dia, 40.0 ciclos/dia); market maker-like (vol30/equity 627×, PnL/vol 0.00015); profit factor 0.80 < 1 em 20 ciclos (WR 55% mas perde dinheiro por ciclo — padrão martingala/média para baixo); 1 ciclo = 72% do lucro bruto (one-trade)
- #29 `0x8408203229eC1010690A0D218a2dA91236D43aA4`: HFT / frequência demasiado alta (494 fills/dia, 0.2 ciclos/dia)
- #30 `0xd6bC19E0274a2Be2EF297ab6E67367D02958B0a7`: market maker-like (vol30/equity 149994397×, PnL/vol -0.00018); PnL 30d ou all-time ≤ 0; equity retirado / ≈ 0; profit factor 0.33 < 1 em 54 ciclos (WR 43% mas perde dinheiro por ciclo — padrão martingala/média para baixo)

Wrote /workspace/lighter/data/copy_20261211_0829  errors=0



_Fonte dos dados: 0xArchive + API oficial Lighter. Pipeline: lighter_copy_friendly.py (pool 70, top 10, 25 wallets de ideias)._
