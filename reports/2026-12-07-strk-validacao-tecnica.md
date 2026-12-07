# Validação técnica — STRK short (Hyperliquid)

_Technical Chart Analyst, 7 dez 2026, 09:38 Lisboa (UTC+0). Só leitura. Nada aqui é conselho financeiro nem ordem de execução. Horizonte: horas a algumas semanas. Sem limite de risco por trade (sizing do utilizador)._

**Ideia de origem:** Hyperliquid Smart Money, 7 dez ~09:15. Wallet ELITE `0x888e000c78b8f1aada5b3c99f880794907b76d77` short, entrada média 0,0577, preço à ideia ~0,0587, nocional ~1,04 M$, fade de um movimento de +98% em 7d. Probabilidade média, contra-tendência, range diário ~20%.

**Snapshot de mercado (09:35–09:36 Lisboa):** mark HL 0,05606 / mid 0,05607 / oráculo 0,05614; Lighter 0,05596; OKX STRK-USDT-SWAP last 0,05590.

## Veredicto

É um **fade de blow-off no 1H/4H**, não uma inversão da tendência de fundo: o 1D e o 1W viraram para cima depois do mínimo de 0,0244 (2–3 dez). **Não há short válido agora (~0,056).** O preço está numa zona de suporte (retrace 38–50% da perna, VWAP do rip desde 5 dez, mínimo da manhã já defendido a ~0,052) e, com um stop que cumpra ≥ 1× ATR e fique acima da invalidação (0,07275 / 0,0686), o R:R até aos primeiros alvos fica fino (0,3–0,9).

Setup **só condicional**. Convicção: short agora **30%** · **Plano A** (preferido, reteste 0,062–0,066) **50%** · **Plano B** (quebra e reteste de 0,052) **45%**. Qualidade média, alinhada com a ideia; não é de alta probabilidade.

## Verificação dos factos

Fontes: 0xArchive (posições da wallet, summary, velas HL, OI, funding, liquidações, níveis, CVD, orderbook) e OKX STRK-USDT-SWAP público para 1W/1D/4H/1H/15m, EMA/RSI/MACD/ATR/VWAP e histórico além de 30 dias.

- **Wallet `0x888e…6d77`, short, entrada 0,0577:** confirmado. Posição viva na 0xArchive (snapshot 09:29 / reconstrução 08:45): tamanho **−17 777 917,2** STRK, entrada **0,05773**, aberta a **3 dez 18:35:22**. Às 08:45 o mark era 0,06036 (nocional 1,07 M$); às 09:29, mark 0,05602, nocional **995,9 k$**, PnL não realizado +30,4 k$ (a short passou a ganhar com a queda da manhã). Alavancagem 5x cross (máximo do mercado). A conta tem 33 posições; o STRK é uma delas, não a única (valor de conta ~419 k$ às 09:20, nocional total ~3,05 M$).
- **Nocional ~1,04 M$ e «duplicou em 24h»:** confirmado na substância, com matizes. Histórico horário (0xArchive): 3 dez 20:00 já tinha 4,06 M de tokens @ 0,03951 (~153 k$). Manteve esse tamanho até 6 dez 00:00 (já debaixo de água: mark 0,06374, −98 k$). Depois escalou: 6 dez 09:00 → 5,78 M @ 0,04532 (365 k$); 6 dez 19:00 → 7,98 M @ 0,05063 (506 k$); 6 dez 20:00 o nocional foi **518 k$** (mark 0,06497) — é o ~516 k$ da ideia. 7 dez 06:00 → 9,98 M @ 0,05200 (588 k$). **7 dez 08:45 → 17,78 M @ 0,05773 (1,07 M$).** Em 24h (6 dez 09:00 → 7 dez 08:45) o tamanho subiu 5,78 M → 17,78 M (**3,1×**), não apenas 2×; o salto 516 k$ → ~1,04 M$ descreve sobretudo o reforço da madrugada/manhã de 7 dez.
- **Preço ~0,0587 às ~09:15:** plausível. A vela 1H 08:00 fechou 0,05881 (OKX); a 09:00 abriu 0,05880 e já ia em queda (mín. 0,055, fecho 0,05607, incompleta no snapshot). Às 09:35 o preço já estava ~0,056 — **4–5% abaixo da zona da ideia**.
- **Máximo 0,0817 a 6 dez e fecho de volta a ~0,058:** confirmado **na Hyperliquid**. Vela HL 15m e 4H 6 dez 12:00: máximo **0,08167**, fecho 4H **0,06791**. Na OKX o máximo da mesma hora/dia é **0,07275** (a 1H 12:00 fechou 0,06398) — o pavio 0,08167 foi um spike de livro mais fino na HL, não reproduzido no SWAP da OKX. Depois o preço recuou para 0,056–0,058.
- **+98% em 7d:** a ordem de grandeza está correcta, mas o número depende da âncora. Fecho OKX 29 nov (0,02856) → máximo HL 0,08167 = **+186%**; → máximo OKX 0,07275 = **+155%**; → último 0,0559 = **+96%**. Desde o mínimo de 2–3 dez (0,02443) o impulso foi +234% (HL) / +198% (OKX). «+98%» subestima o movimento até ao pavio e aproxima o movimento até ao fecho de volta.
- **Range diário ~20%:** confirmado como média, e recentemente é pior. ADR 14 (velas diárias confirmadas) = **17,7%**. Os últimos quatro dias completos: 42%, 41%, 44% e 42%. Nas últimas 24h (OKX): máxima 0,07275, mínima 0,05191 = **37%**. Volatilidade extrema.
- **Funding ligeiramente negativo (shorts pagam):** o sinal está correcto, a magnitude variou. Snapshot 09:35: HL **−0,0000349**/h (≈ −31%/ano), Lighter **−0,000153**. No histórico HL, a 6 dez de manhã chegou a −0,00020 (≈ −177%/ano) e às 7 dez 07:00, no spike da manhã, **−0,00070 (≈ −614%/ano)**, com prémio −0,75%. Às 09:00 já estava em −0,000049 (≈ −43%/ano). Não é funding «ligeiro» de forma estável: os shorts pagam, por vezes caro.
- **Liquidez vol 24h 63,7 M$ / OI ~19 M$:** à hora da ideia, coerente. Às 09:35: vol HL 63,1 M$, OI 330,2 M tokens × 0,05606 ≈ **18,5 M$**. Lighter está listada, mas o OI é só **696 k$** e o volume 24h 10,0 M$.

## Tendência e estrutura

O movimento desde 0,0244 não é um simples pump de 7 dias isolado: é um **impulso vertical de 5 sessões** depois de um mínimo de exaustão (2–3 dez), com velas diárias de 40%+ de amplitude (2, 3, 4 e 5 dez).

- **1W (OKX, velas 16:00 UTC):** a semana confirmada de 29 nov (que cobre quase todo o impulso) abriu 0,0297, máxima 0,0727, fechou 0,0679, RSI 56,9, acima da EMA20 (0,0445) e ainda abaixo da EMA50 (0,0705). A semana actual (desde 6 dez 16:00) é um pullback (0,0679–0,0692–0,0519–0,0559), RSI 53. A tendência de fundo de muitos meses continua distante dos máximos de 2024, mas o **semanal virou para cima no curto prazo**. EMA200 semanal: série com 147 semanas, insuficiente.
- **1D (OKX):** acima das EMA 20/50/200 (0,0391 / 0,0401 / 0,0402). RSI do dia confirmado de 5 dez 16:00 (o dia do squeeze) **75,8**, MACD histograma positivo. A vela incompleta de 6 dez 16:00 já recuou (fecho 0,0559, RSI 63, ATR 0,00821). **Tendência diária ainda altista**; o short é contra-tendência neste timeframe.
- **4H (OKX / HL):** ainda acima da EMA20 4H (0,0520). RSI 57 (vela 08:00 incompleta; a 04:00 confirmada tinha RSI 65,8). MACD quase a cruzar o sinal (hist −0,00001). Estrutura recente: blow-off HL 6 dez 12:00 (máx. 0,08167, fecho 0,06791), depois 20:00 fechou 0,0583; 7 dez 00:00 mínima 0,05217 / 0,05339 (OKX 4H 04:00), e um **máximo inferior** às 04:00–07:00 em **0,06861–0,06864**. A 4H 08:00 (em curso) vendeu essa subida (0,06295→0,056). Padrão de distribuição de curto prazo, mas a EMA20 4H ainda não foi perdida em fecho.
- **1H:** abaixo da EMA20 (0,0590), sobre a EMA50 (0,0555), RSI 46–50, MACD histograma negativo, ATR 0,00493. **Divergência de RSI no 1H (OKX):** a 01:00 de 6 dez, máxima 0,07049 com RSI **85,9**; a 12:00, máxima 0,07275 com RSI só **60,0**. Exaustão clássica, coerente com o pavio HL a 0,08167.
- **15m:** abaixo das EMA 20/50, RSI 42, MACD histograma negativo. A 07:00 de 7 dez disparou a 0,06816–0,06864 (RSI 76) e foi rejeitada — segundo teste falhado da zona 0,068–0,069.
- **ATR:** 1W 0,0181 · 1D 0,00821 (confirmado 0,00751) · 4H 0,00736 · 1H 0,00493 · 15m 0,00260. Qualquer stop de curto prazo tem de viver com velas 4H de ~0,007 e dias de 0,008–0,015.

**Leitura:** o pavio de 6 dez é **blow-off / exaustão**, não continuação limpa. O recuo e o máximo inferior desta manhã sustentam um fade tático. Não é (ainda) uma inversão diária: o preço continua acima das EMAs de 1D e da EMA20 de 4H, e esta manhã o mínimo ~0,052 já foi comprado até 0,0686.

## Níveis, VWAP e Fibonacci

- **Resistência:** 0,0588–0,0593 (EMA20 1H, zona da ideia); 0,0624–0,0630 (VWAP desde 6 dez e fecho da 4H 04:00); 0,066–0,0686 (máximo inferior desta manhã e oferta 07:00); 0,0699–0,07275 (máximo OKX e zona do fecho pós-pavio HL); 0,08167 (pavio HL — invalidação absoluta de um fade).
- **Suporte:** 0,0555 (EMA50 1H, preço actual); 0,0520–0,0534 (mínimos 7 dez 00:00–04:00, EMA20 4H 0,0520); 0,05191 (mínima 24h OKX); 0,0492–0,0498 (maior cluster de longs a liquidar, 0,48 M$); 0,0474 (fecho 4 dez); 0,0445 (mínima 5 dez); 0,038–0,040 (EMAs diárias e primeira entrada da wallet @ 0,03951); 0,0275–0,031 (base pré-impulso).
- **VWAP 1H OKX:** desde 1 dez 0,0481; desde 5 dez (início do rip) **0,05690** (o preço está ligeiramente abaixo); desde 6 dez 00:00 0,06280; desde o pavio 12:00 0,06239.
- **Fibonacci do impulso 0,02443 → 0,08167 (HL):** 23,6% 0,06816 · 38,2% 0,05980 · 50% 0,05305 · 61,8% 0,04630. Do mesmo mínimo ao máximo OKX 0,07275: 23,6% 0,06135 · 38,2% 0,05429 · 50% 0,04859. **O preço actual (~0,056) cai entre o 38,2% da perna HL e o 50% da perna — zona típica de ressalto, não de breakdown confirmado.**

## Posicionamento e liquidez (0xArchive)

- **Funding / prémio:** shorts pagam na HL e ainda mais na Lighter. Não há lotação óbvia de longs no funding; se acaso, o risco é o contrário (shorts a pagar, squeeze de alívio como o das 07:00).
- **OI HL:** 20,1 M$ no pavio das 12:00 (6 dez) → 16,0 M$ no mínimo da noite (03:00) → 20,3 M$ nas 07:00 (ressalto) → ~18,5 M$ agora. O OI em tokens subiu na subida da manhã (298 M → 323 M). A posição da wallet (17,78 M tokens) é **~5,4% do OI da HL** — concentraçao relevante num alt.
- **Contas (09:29):** HL 1 339 longs / 1 015 shorts (rácio 1,32); valor 9,27 M$ de cada lado; entrada média long 0,0561 / short 0,05592 (ambos praticamente no preço — o livro foi «reiniciado» depois da queda). Top 10 shorts = 51% do lado short. Top 100 quase equilibrado (rácio de valor 0,97). Lighter: OI ~696 k$, rácio de contas 2,44 (mais longs), shorts com entrada média 0,0432 (muito no lucro), top 10 shorts **93%** — mercado minúsculo e concentrado. meta.quality Lighter degradada.
- **Liquidações 24h HL:** apenas 518 k$ no total (longs 287 k$ / shorts 231 k$). No pavio 12:00: 90 k$ de shorts vs 11 k$ de longs (squeeze modestíssimo vs o volume). Na descida para 0,052 (00:00–02:00 de 7 dez): ~207 k$ de longs. No spike das 07:00: 85 k$ de shorts. **Não houve cascata.** Níveis de liquidação (±20%, 09:31, mid 0,05687): só 0,91 M$ de longs abaixo e 0,08 M$ de shorts acima; o único íman decente está em **0,0492–0,0498 (~0,48 M$ de longs)**. Pouco combustível de squeeze acima de 0,060.
- **CVD HL 1H (desde 6 dez 08:00):** no pavio 12:00 o delta foi ainda **+0,94 M$** (compra 4,54 / venda 3,60) — não é um clímax de venda claro nessa hora. Às 07:00 de hoje, +1,47 M$ no spike a 0,068; às 08:00 e 09:00 o delta virou **−0,12 M$ e −0,39 M$** com o preço a cair. Fluxo a deteriorar-se no muito curto prazo, mas sem distribuição inequívoca no topo.
- **Livro (09:36):** HL mid 0,055925, spread 1 tick (0,00001, ~1,8 bp). Profundidade no snapshot: ~77 k$ bids / 86 k$ asks (30 níveis). Slippage aproximado: 10 k$ ~0,12% / 0,04%; 25 k$ ~0,19% / 0,15%; 50 k$ ~0,35% / 0,26%. Utilizável para banca pequena na **Hyperliquid**. Lighter: spread ~4–9 bp, OI 696 k$ — pior para um nocional relevante; e o funding é mais punitivo para o short. **Se houver execução, a HL é o venue preferível aqui**, apesar da prioridade habitual da Lighter.
- **Alt fino:** volume 24h 63 M$ é aceitável, mas OI 18,5 M$, ADR ~18% (dias de 40%) e uma wallet a 5% do OI fazem com que os pavios sejam a regra. O stop tem de ser largo (≥ 1× ATR) e o sizing conservador.

## Planos

**Agora (~0,056): sem setup.** Stop correcto = acima do máximo inferior / máximo OKX e ≥ 1× ATR 4H. Isso aponta para **≥ 0,07275–0,074** (0,056 + 0,00736 = 0,0634 seria 1× ATR, mas fica *abaixo* da invalidação de 0,0686 e seria comido pelo ressalto da manhã). Com stop 0,074, risco 0,018; TP 0,0519 / 0,0474 / 0,039 dá R:R **0,23 / 0,48 / 0,94**. Inaceitável.

**Plano A — short no reteste da oferta (preferido, condicional)**
- Zona: **0,062–0,066** (VWAP desde 6 dez, fecho da 4H 04:00, oferta das 07:00, abaixo do máximo inferior 0,0686). Confirmação: rejeição no 15m/1H nessa zona (fecho 15m a virar abaixo de 0,062 e CVD 1H a não explodir para cima), sem fecho 1H acima de 0,0686.
- Stop: **0,0735–0,0750**, acima do máximo OKX 0,07275 e ≥ 1× ATR 4H a partir da entrada (0,0645 + 0,00736 = 0,0719; usa-se 0,074 para ficar acima da invalidação). Stop físico ~0,0740.
- TPs: TP1 **0,0555–0,0560** (EMA50 1H / VWAP 5 dez) · TP2 **0,0519–0,0522** (mínimos de hoje) · TP3 **0,0474** (fecho 4 dez / cluster 0,0498) · extensão **0,039** (EMAs diárias e entrada inicial da wallet).
- R:R (entrada 0,0645, risco 0,0095 até 0,0740): **0,89 / 1,33 / 1,80 / 2,68**. O TP1 é curto (scale-out); o trade vive do TP2–TP3.
- Invalidação: fecho **4H acima de 0,07275**, ou máximo acima de **0,08167**. Um fecho 4H acima de 0,0686 já enfraquece o máximo inferior e manda esperar.

**Plano B — short na quebra do suporte (alternativa)**
- Gatilho: fecho **4H abaixo de 0,0520** (EMA20 4H e zona dos mínimos de 7 dez) e reteste 0,052–0,054 que falhe.
- Stop: **0,0610** (acima do reteste e ≥ 1× ATR 4H desde 0,0520 → 0,0594; 0,061 dá margem). 
- TPs: 0,0474 · 0,0445 · 0,0390 · extensão 0,031–0,033. R:R (entrada 0,0535, risco 0,0075): **0,81 / 1,20 / 1,93 / 2,87**.
- Invalidação: fecho 4H de volta acima de 0,061 ou 1D acima de 0,0686.

**Riscos:** contra-tendência no 1D/1W; suporte de Fibonacci/VWAP exactamente aqui; a mínima 0,052 já foi comprada esta manhã até 0,0686; funding negativo (shorts pagam) e já houve um squeeze de 07:00; a wallet ELITE vai a 5,4% do OI e reforçou *durante* a subida — não é tese para copiar tamanho; ADR 18–40% (um ATR come um stop curto); CVD no pavio de 6 dez ainda foi positivo; poucas liquidações de longs abaixo (ímã limitado até 0,050). Venue: Hyperliquid; Lighter só com nocional muito pequeno.

**Fontes:** 0xArchive (Hyperliquid + Lighter: posições da wallet `0x888e000c…6d77` ao vivo e em pontos horários, summary, velas 1D/4H/1H/15m, OI, funding, volume de liquidações, níveis de liquidação, CVD, orderbook, resumo de posições; snapshot 09:29–09:36 Lisboa) e OKX STRK-USDT-SWAP público (1W/1D/4H/1H/15m para EMA/RSI/MACD/ATR/VWAP e histórico). A 0xArchive no plano actual só serve velas HL dos últimos 30 dias.
