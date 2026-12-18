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
