# Diário de Trades — Post-Mortems

**Dono:** Chief Analyst.
**Quando registar:** depois de cada trade fechado (TP, SL ou saída manual). Setups em curso são registados com estado "Em curso" e atualizados no fecho. Setups-chave sem execução podem ser registados como "setup / sem execução".
**Lições duráveis** passam para `playbooks/perps-playbook.md` com referência ao ID.

> Privacidade: entradas totalmente anonimizadas. Sem nomes externos, sem conteúdo ou screenshots de comunidades externas, sem endereços de carteira, sem saldos pessoais.

---

## Template de Post-Mortem

```markdown
### #NNN — AAAA-MM-DD — ATIVO DIREÇÃO (Venue)

- **ID:** #NNN
- **Data:** AAAA-MM-DD (hora de Lisboa)
- **Ativo / Venue:**
- **Direção & Tipo:** Long/Short — Tendência (core) | Contra-Tendência (tático / alto risco)
- **Estado:** Em curso / Ordens pendentes | Fechado (TP1 / TP2 / SL / manual)
- **Tese:** (estrutura, níveis, confluências)
- **Entrada / SL / TPs:**
- **Risco em R:** (definido antes da entrada; 1R = risco total planeado)
- **Resultado em R:** (preencher no fecho)
- **O que funcionou:**
- **O que falhou:**
- **Lição destilada para o Playbook:** (regra nº X.Y)
```

---

## Registos

### #001 — 2026-12-18 — BTC LONG (Hyperliquid)

- **ID:** #001
- **Data:** 2026-12-18 (hora de Lisboa)
- **Ativo / Venue:** BTC perp / Hyperliquid · 5x cross · sizing pequeno e controlado
- **Direção & Tipo:** Long — **Contra-Tendência "2 Shots" (VAL + Golden Pocket)**, tático / alto risco
- **Estado:** **Fechado — WIN (saída manual a mercado) · +2,03 $ líquidos**
- **Tese:** Preço perdeu o VAL local (~44.382) e desceu em direção ao Golden Pocket inferior (0.618–0.65, ~43.788–43.914). Bias HTF (1W/1D/4H) continua bearish, pelo que o setup é um bounce contra-tendência gerido em dois tiros: 1.º tiro pequeno numa reação no VAL; 2.º tiro escalonado no Golden Pocket, com a recuperação do VAL como sinal de força após o sweep. Validação da equipa: probabilidade estimada ~30–35% para limite cego e ~38–42% com confirmação após sweep — abaixo do filtro de 55–60%; por isso etiquetado como tático.
- **Entrada / SL / TPs:**
  - 1.º tiro: Long limite **44.375** · SL **44.090** · TP **46.200**
  - 2.º tiro (escalonado): Long limite **43.910** e **43.790** · SL **42.850** · TP1 **46.200** (50% + BE) · TP2 **47.677**

#### Resumo de execução

| Tiro | Abertura | Fecho | Movimento | Bruto | Fees | Líquido |
|---|---|---|---|---|---|---|
| 1 — reclaim do VAL | Long 0,00281 BTC @ 44.375 (12:54) | SL executado @ 44.021 (13:13; gatilho 44.090) | −0,80% | −0,995 $ | 0,074 $ | **−1,069 $** |
| 2 — Golden Pocket | Long 0,00227 BTC @ 43.910 (13:17) | Fecho manual a mercado @ 45.304 (14:48) | +3,17% (+15,8% ROE a 5x) | +3,164 $ | 0,061 $ | **+3,103 $** |
| 2b — limite inferior GP @ 43.790 | Não executado (mínimo das 13:30 em 43.804, falhou por 14 pontos) | Cancelado no fecho | — | — | — | — |
| **Total "2 Shots"** | | | | **+2,17 $** | **−0,14 $** | **+2,03 $** |

- **Contexto da saída:** o 2.º tiro foi fechado a mercado dentro de um impulso vertical em 5m, pouco antes da janela de dados macro dos EUA das 15:00 Lisboa (o BTC recuou para ~45.152 logo a seguir). O TP1 de 46.200 não foi atingido.
- **Higiene pós-saída:** limite 2b cancelado no fecho; **0 ordens órfãs** em aberto.

- **Risco em R:** 1R = risco total planeado dos dois tiros (1.º tiro com risco mínimo; 2.º tiro com o risco principal). Valores de risco planeado em $ omitidos por privacidade.
- **Resultado em R:** positivo em $ (dia verde); resultado líquido de +2,03 $ ≈ 1,9× a perda líquida do 1.º tiro. Resultado em R não calculável sem o risco planeado registado em $.
- **O que funcionou:**
  - **Divisão de risco "2 Shots":** o stop curto do 1.º tiro foi varrido, mas o nível estrutural mais profundo (Golden Pocket) apanhou o bounce real. O 2.º tiro transformou um stop-out precoce num dia líquido positivo.
  - **Entrada no Golden Pocket com stop estrutural:** a entrada em 43.910 ficou logo acima do mínimo das 13:30 (43.804); o stop em 42.850, além da liquidez inferior, não foi ameaçado.
  - **Realização proativa no impulso:** com o bias HTF ainda bearish (abaixo do VAH macro, POC macro ~47.352 por cima, a coincidir com o POC local ~47.677), monetizar o impulso vertical de 5m antes da janela macro das 15:00 evitou devolver o ganho — o preço recuou logo a seguir para ~45.152.
  - **Cancelamento da ordem escalonada:** o limite 2b foi cancelado no fecho, sem ordens órfãs.
- **O que falhou / a melhorar:**
  - **Stop do 1.º tiro curto (< 1× ATR 1h)** executado com slippage (gatilho 44.090, execução 44.021) num dia macro. O tamanho mínimo limitou o dano, mas confirma a vulnerabilidade a pavios prevista na regra 2.1.
  - **Entrada do 1.º tiro sem confirmação de reclaim** (limite cego no VAL), a opção de menor qualidade segundo a regra 4.2.
  - **Probabilidade abaixo do filtro** (30–42%): o resultado positivo não valida o setup como call standard; continua tático / alto risco, e o processo deve continuar a registar a etiqueta.
  - **Registo de risco planeado em $:** sem ele não foi possível expressar o resultado em R. Registar 1R em $ antes da entrada nos próximos trades.
- **Notas de contexto:** Bias macro bearish; dia com eventos macro (quad witching e dados dos EUA 13:30–16:00 Lisboa), contexto desfavorável a limites cegos pesados. Clusters de liquidação de longs abaixo do Golden Pocket (~43.600 e ~42.980–43.060) justificam o stop estrutural do 2.º tiro em 42.850. O stop do 1.º tiro é curto (< 1× ATR 1h), compensado por tamanho mínimo.
- **Lições destiladas:**
  1. A divisão de risco "2 Shots" só acrescenta valor se o 2.º tiro estiver num nível estrutural mais profundo e com stop estrutural; com sizing mínimo no 1.º tiro, o stop-out precoce é absorvível (regra 2.5).
  2. Em bounces contra-tendência com HTF bearish, monetizar impulsos verticais de LTF, sobretudo antes de janelas macro agendadas, em vez de casar com o alvo de swing (regras 1.2, 6.5).
  3. Depois de fechar uma posição, confirmar sempre que não ficam ordens limite escalonadas órfãs (regra 6.6).
  4. Registar o risco planeado em $ para permitir o resultado em R.
- **Lição destilada para o Playbook:** Playbook v1.0 — regras 1.1, 1.2, 2.1–2.4, 3.1, 3.2, 5.1. **Playbook v1.1 — novas regras 2.5, 6.5, 6.6.**

### #002 — 2026-12-20 — BTC LONG (Hyperliquid)

- **ID:** #002
- **Data:** 2026-12-20 (hora de Lisboa)
- **Ativo / Venue:** BTC perp / Hyperliquid · 5x cross · 0,00322 BTC
- **Direção & Tipo:** Long — scalp/intraday
- **Estado:** **Fechado — saída manual a verde (limite reduce-only) · ≈ +0,18 $ líquidos**
- **Entrada / SL / TPs:** Long limite **46.450** (maker) · SL **45.770** · T1 **47.677** (50%) · TP **49.000**
- **Evolução:** máximo de **47.405** (13:00), rejeição na zona 47.300–47.400, flush até **45.936** (14:00), a ~166 $ do SL.
- **Saída:** limite reduce-only @ **46.520**, executada às 16:09, segundo a regra "sair a verde líquido depois de fees".
- **Risco em R:** 1R ≈ 2,19 $ (0,00322 × 680)
- **Resultado em R:** ≈ +0,08R (+0,18 $ líquidos, sem funding)
- **O que funcionou:** disciplina de saída sem perda depois do flush; SL nunca foi tocado.
- **O que falhou:** devolveu quase todo o ganho latente (~+1,4R no máximo); T1 ficou demasiado perto/acima da resistência 47,3–47,4k e nunca foi atingido.
- **Lição destilada para o Playbook:** em dias de liquidez fina, realizar parcial a ~+1R em vez de esperar o T1 exato; T1 abaixo da resistência, não em cima dela (regras 6.8, 6.9).

### #003 — 2026-12-20 — ETH LONG (Hyperliquid)

- **ID:** #003
- **Data:** 2026-12-20 (hora de Lisboa)
- **Ativo / Venue:** ETH perp / Hyperliquid · 5x cross · 0,0624 ETH
- **Direção & Tipo:** Long — retest
- **Estado:** **Fechado — TP (100%) · ≈ +1,84 $ líquidos**
- **Entrada / SL / TPs:** Long limite no retest **1.522** (executado 14:52) · SL **1.507** · TP mercado 100% **1.552**
- **Saída:** **1.552,4** às 18:46
- **Risco em R:** 1R ≈ 0,94 $
- **Resultado em R:** ≈ +1,96R (+1,84 $ líquidos)
- **O que funcionou:** entrada por limite no retest em vez de perseguir o preço manteve o R:R (~2,9R planeado).
- **O que falhou (processo):** a divisão de TP 50/50 proposta a meio do trade (2.ª metade a 1.565,20) não foi aprovada/aplicada a tempo, por isso fechou 100% no T1. O máximo pós-fecho foi 1.556 — o T2 não foi atingido, pelo que a saída total foi correta desta vez.
- **Lição destilada para o Playbook:** decidir a estrutura de TP (parcial + runner) na entrada, não a meio do trade; preferir entradas por limite no retest (regras 6.9, 6.10).

### Resumo do dia 2026-12-20

| Trade | Resultado líquido | R |
|---|---|---|
| #002 BTC Long | ≈ +0,18 $ | ≈ +0,08R |
| #003 ETH Long | ≈ +1,84 $ | ≈ +1,96R |
| **Total (sem funding)** | **≈ +2,02 $** | |

### #004 — 2026-12-22 — BTC SHORT (Hyperliquid)

- **ID:** #004
- **Data:** 2026-12-22 (hora de Lisboa)
- **Ativo / Venue:** BTC perp / Hyperliquid · 3x isolada
- **Direção & Tipo:** Short — continuação bearish
- **Estado:** **Fechado — SL · LOSS**
- **Entrada / SL / TPs:** Short a mercado **45.502** (11:29) · SL **45.950** · TP **44.400**
- **Gestão:** gatilho de auto-breakeven a ≤ **44.950** (SL para 45.450) — nunca atingido; o preço inverteu e rompeu acima de **46.000**.
- **Saída:** SL executado a **45.971** às 20:26 (slippage face ao gatilho de 45.950)
- **Risco em R:** 1R = distância entrada → SL planeada (valores em $ omitidos por privacidade)
- **Resultado em R:** ≈ −1,05R bruto · ≈ −1,09R líquido (fees + slippage)
- **O que funcionou:** SL disciplinado e respeitado — perda contida em ~1R.
- **O que falhou:** short perto do suporte do range antes de a continuação em baixa estar confirmada.
- **Lição destilada para o Playbook:** não shortar o fundo do range sem quebra confirmada; tratar ideias correlacionadas como um único orçamento de risco (regra 6.16).

### #005 — 2026-12-22 — ETH SHORT limite (Hyperliquid)

- **ID:** #005
- **Data:** 2026-12-22 (hora de Lisboa)
- **Ativo / Venue:** ETH perp / Hyperliquid · 3x isolada
- **Direção & Tipo:** Short — limite em resistência (invalidação dependente do BTC)
- **Estado:** **Fechado — SL · LOSS**
- **Entrada / SL / TPs:** Short limite **1.493,80** (executado 20:26) · SL **1.523** · TP **1.428**
- **Contexto da execução:** o limite foi preenchido exatamente no impulso de breakout do BTC acima de 46.000 — o mesmo impulso que parou o #004. O plano previa cancelar este limite se o BTC rompesse 46.000.
- **Saída:** SL executado a **1.525,10** às 20:41
- **Risco em R:** 1R = distância entrada → SL planeada (valores em $ omitidos por privacidade)
- **Resultado em R:** ≈ −1,07R bruto · ≈ −1,10R líquido (fees + slippage)
- **O que funcionou:** SL ativo desde a entrada — perda limitada a ~1R.
- **O que falhou (processo):** falha de invalidação cross-asset — o limite ficou a descansar contra o momentum e foi preenchido no pico do breakout, seguindo direto para o SL.
- **Lição destilada para o Playbook:** cancelar proativamente limites cuja tese depende de outro ativo antes/no gatilho (regras 6.15, 6.16).

### Resumo do dia 2026-12-22

| Trade | Resultado | R (líquido) |
|---|---|---|
| #004 BTC Short | LOSS (SL) | ≈ −1,09R |
| #005 ETH Short | LOSS (SL) | ≈ −1,10R |
| **Total** | | **≈ −2,19R** |

### Estatística acumulada

| Trades fechados | Wins | Losses | Win-rate |
|---|---|---|---|
| 5 (#001–#005) | 3 | 2 | 60% (3/5) |
