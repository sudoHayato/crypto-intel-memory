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
- **Ativo / Venue:** BTC perp / Hyperliquid
- **Direção & Tipo:** Long — **Contra-Tendência "2 Shots" (VAL + Golden Pocket)**, tático / alto risco
- **Estado:** **Em curso / Ordens pendentes**
- **Tese:** Preço perdeu o VAL local (~44.382) e desceu em direção ao Golden Pocket inferior (0.618–0.65, ~43.788–43.914). Bias HTF (1W/1D/4H) continua bearish, pelo que o setup é um bounce contra-tendência gerido em dois tiros: 1.º tiro pequeno numa reação no VAL; 2.º tiro escalonado no Golden Pocket, com a recuperação do VAL como sinal de força após o sweep. Validação da equipa: probabilidade estimada ~30–35% para limite cego e ~38–42% com confirmação após sweep — abaixo do filtro de 55–60%; por isso etiquetado como tático.
- **Entrada / SL / TPs:**
  - 1.º tiro: Long limite **44.375** · SL **44.090** · TP **46.200**
  - 2.º tiro (escalonado): Long limite **43.910** e **43.790** · SL **42.850** · TP1 **46.200** (50% + BE) · TP2 **47.677**
- **Risco em R:** 1R = risco total planeado dos dois tiros (1.º tiro com risco mínimo; 2.º tiro com o risco principal). Valores em $ omitidos por privacidade.
- **Resultado em R:** pendente (em curso)
- **O que funcionou:** (preencher no fecho)
- **O que falhou:** (preencher no fecho)
- **Notas de contexto:** Bias macro bearish; dia com eventos macro (quad witching e dados dos EUA 13:30–16:00 Lisboa), contexto desfavorável a limites cegos pesados. Clusters de liquidação de longs abaixo do Golden Pocket (~43.600 e ~42.980–43.060) justificam o stop estrutural do 2.º tiro em 42.850. O stop do 1.º tiro é curto (< 1× ATR 1h), compensado por tamanho mínimo.
- **Lição destilada para o Playbook:** Playbook v1.0 — regras 1.1, 1.2, 2.1–2.4, 3.1, 3.2, 5.1.
