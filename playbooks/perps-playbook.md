# Playbook de Perps — Manual da Mesa

**Versão:** 1.0 · **Data:** 2026-12-18
**Dono:** Chief Analyst (curadoria) · **Leitores:** todos os especialistas, antes de validar qualquer setup.
**Âmbito:** perps na Hyperliquid (BTC, ETH, SOL, HYPE e maiores movers). Documento vivo: cresce com cada post-mortem de `playbooks/trade-journal.md`.

> Privacidade: este ficheiro contém apenas metodologia. Sem nomes externos, sem conteúdo de comunidades externas, sem endereços de carteira.

---

## 1. Estrutura & Tendência

**Regra 1.1 — Classificar o tipo de trade antes de tudo.**
Antes de avaliar entrada, stop e alvos, classificar o setup face à tendência em 1W / 1D / 4H:
- **A favor da tendência (core):** elegível como call standard se cumprir probabilidade ≥ 55–60% e R:R líquido ≥ 1,5 (T1) / ≥ 2,5 (T2).
- **Bounce contra-tendência (tático):** tratado como tático / alto risco. Tamanho reduzido, confirmação mais exigente, e nunca apresentado como call standard.

**Regra 1.2 — Nunca confundir bounce com reversão de bias.**
Um bounce local (ex.: recuperação de um VAL após sweep) não altera o bias HTF enquanto a estrutura superior (máximos/mínimos descendentes em 1D/4H) não quebrar. Gerir bounces com alvos mais próximos e saídas disciplinadas.

**Regra 1.3 — O contexto de fluxo pesa na probabilidade.**
CVD fortemente vendedor na queda, OI a subir com contas long a aumentar e majors posicionados contra o long reduzem a probabilidade de um long contra-tendência. Registar estes fatores na estimativa de probabilidade.

---

## 2. Padrão "2 Shots" em Contra-Tendência (VAL + Golden Pocket)

**Contexto:** o preço recupera um VAL local após um sweep, mas o bias HTF continua bearish. Em vez de uma única entrada, divide-se o risco em dois tiros.

**Regra 2.1 — 1.º tiro (tentativa no VAL):**
- Tamanho pequeno (risco mínimo em $).
- Entrada numa reação no VAL local.
- Invalidação curta abaixo do mínimo local / do VAL.
- Reconhecer que um stop muito curto (< 1× ATR 1h) é vulnerável a pavios, sobretudo antes de eventos macro. Compensa-se com tamanho reduzido.

**Regra 2.2 — 2.º tiro (rede de segurança no Golden Pocket):**
- Ordens limite escalonadas no Golden Pocket inferior (0.618–0.65) da perna relevante.
- Stop estrutural além do 0.786 e além do cluster de liquidação relevante (ver secção 3).
- Alvos: T1 na zona de resistência/Golden Pocket superior (parcial 50% + BE), T2 no POC / resistência superior.

**Regra 2.3 — Confirmação de força no 2.º tiro.**
Depois de um sweep no Golden Pocket, a força confirma-se pela **recuperação do VAL** (fecho de volta acima do VAL). Sem reação e sem recuperação do VAL, alertar para gestão antes do stop em vez de esperar passivamente.

**Regra 2.4 — Etiqueta.**
O padrão "2 Shots" é **contra-tendência / tático / alto risco**. Regista-se e acompanha-se, mas não conta como call standard do filtro de 55–60%.

---

## 3. Colocação de Stops vs Clusters de Liquidação

**Regra 3.1 — Nunca colocar o stop imediatamente acima/abaixo de um Golden Pocket** nem dentro de clusters óbvios de liquidação de longs/shorts. Um stop logo acima do GP tende a ser varrido antes do bounce.

**Regra 3.2 — Stop estrutural além da liquidez.**
O stop tem de ficar além do cluster de liquidação relevante e além do 0.786, tipicamente a **≥ 2× ATR 1h** da entrada.

**Regra 3.3 — Coerência stop/tese.**
O stop fica além do nível que a tese diz que aguenta. Um stop que contradiz a tese é um erro de parâmetro: corrigir e reavaliar, não ignorar.

**Regra 3.4 — Stops largos exigem entrada melhor.**
Se o stop estrutural correto afasta demasiado o R:R, a solução é esperar melhor entrada ou confirmação — não encurtar o stop para dentro do ruído.

---

## 4. Confluência Perps (Hyperliquid)

**Regra 4.1 — Cruzar antes de aprovar limites cegos:**
- **Funding:** negativo favorece squeeze de shorts num long; positivo após recuperação pode indicar longs a entrar tarde.
- **OI:** subida de OI durante a queda, com contas long a aumentar, é combustível para sweep de longs.
- **CVD:** fluxo agressor comprador/vendedor na vela relevante.
- **Liquidez real do book (`l2Book`):** onde estão os bids/asks maiores e onde o book é fino.
- **Clusters de liquidação:** ímanes acima e abaixo do preço.

**Regra 4.2 — Entrada limite cega contra a tendência é a opção de menor qualidade.** Preferir gatilho de sweep + reclaim confirmado (ex.: fecho 15m/1h de volta acima do nível varrido).

**Regra 4.3 — Confirmação também tem custo.** Esperar confirmação melhora a probabilidade mas piora a entrada e o R:R. Calcular o R:R da entrada confirmada antes de a propor.

---

## 5. Risco Macro & Sessões

**Regra 5.1 — Dias de eventos macro** (CPI, FOMC, BoJ, quad witching, dados dos EUA 13:30–16:00 Lisboa):
- Evitar limites cegos pesados.
- Reduzir tamanho e/ou escalonar entradas.
- Desconfiar de stops curtos antes da publicação dos dados.

**Regra 5.2 — Registar o calendário macro** na validação de qualquer setup com janela intradiária.

---

## 6. Gestão de Posição & Sizing

**Regra 6.1 — Risco definido antes de entrar**, em $ e em R, por tiro e no total.
**Regra 6.2 — Parcial de 50% em T1 + mover stop para breakeven;** restantes 50% até T2 ou invalidação.
**Regra 6.3 — Nunca perseguir o preço** depois de passar o nível ideal. Se o nível não for atingido e o preço recuperar antes, não entrar a mercado tarde.
**Regra 6.4 — Tiros táticos com risco mínimo;** o risco total de uma ideia contra-tendência deve ser inferior ao de uma call core.

---

## 7. Erros a Evitar (Checklist Pré-Trade)

- [ ] O trade está classificado (tendência core vs contra-tendência tático) e o bias HTF está identificado?
- [ ] A probabilidade estimada cumpre 55–60%? Se não, está marcado como tático / alto risco?
- [ ] O stop está além da estrutura, do 0.786 e dos clusters de liquidação (≥ 2× ATR 1h quando aplicável), e não colado a um Golden Pocket?
- [ ] Funding, OI, CVD e liquidez do book foram cruzados, e há evento macro na janela?
- [ ] Risco em $ / R definido, T1 com parcial 50% + BE, R:R líquido ≥ 1,5 (T1) e ≥ 2,5 (T2), e a entrada não está a perseguir o preço?

---

## Histórico de Versões

| Versão | Data | Alteração | Origem |
|---|---|---|---|
| 1.0 | 2026-12-18 | Criação do playbook com regras iniciais de estrutura, padrão "2 Shots", stops vs clusters, confluência perps, macro, sizing e checklist. | Setup BTC Long contra-tendência (ver `trade-journal.md` #001, em curso) |
