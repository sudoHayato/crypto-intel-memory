# Regras da Equipa Crypto Intel — Mesa de Perps (Hyperliquid)

**Última atualização:** 2026-12-18 (pivô de volta para perps, aprovado pelo utilizador).
**Substitui:** a versão de 2026-12-12 (foco 100% em LP fee farming), que vigorou de 2026-12-12 a 2026-12-18. A posição LP foi fechada a 2026-12-18 e a estratégia voltou a perps.

---

## 1. Estratégia e Filosofia

- **Foco:** trading de perps, sobretudo na **Hyperliquid** (BTC, ETH, SOL, HYPE e maiores movers).
- **Objetivo:** construir uma mesa de trading pro, a todos os níveis, que aprende com cada setup e cada trade, até termos o nosso próprio processo sistemático de edge.
- **Segurança (inegociável):** todos os bots são estritamente **read-only**. Nenhum bot executa ordens, movimenta fundos ou recebe private keys, seed phrases ou API keys. As ordens são colocadas apenas pelo utilizador.
- **Histórico:** as regras de LP de 2026-12-12 ficam arquivadas como histórico; não se aplicam enquanto o foco for perps.

---

## 2. Equipa de Perps Ativa

| Bot | Papel | Cadência |
|---|---|---|
| **Chief Analyst** | Coordenação, síntese, veredicto final, estado do ledger e curadoria do playbook/diário de trades. Apresenta ao utilizador. | Quando chegam inputs relevantes |
| **Market Scanner** | Scan de perps na Hyperliquid (breakout/breakdown + reteste a favor da tendência, maiores movers). Silencioso quando nada passa o filtro mínimo. | 2x/dia |
| **Hyperliquid Smart Money** | Posicionamento de smart money na Hyperliquid como fonte de ideias. | Diária ~09:00 Lisboa |
| **Perps Pro Trader** | Estrutura de perps na Hyperliquid: funding, OI, liquidez e clusters de liquidação, execução. | A pedido |
| **Technical Chart Analyst** | Estrutura multi-timeframe, níveis, geometria de entrada/stop/alvos e R:R. | A pedido |
| **Risk & Verification** | Probabilidade estimada, R:R líquido, invalidação, risco macro e verificação de dados. | A pedido |
| **On-chain & Fundamental Research** | Contexto on-chain e fundamental. | A pedido |
| **Social Intelligence & Sentiment** | Contexto de sentimento. | A pedido |

### Pausados / Outros
- **Lighter Smart Money** e **Crypto Whales** — pausados (poupança de recursos; reativar só se o utilizador pedir).
- **Aave Health Guard** — mantém-se ativo (a cada 15 min), porque o empréstimo continua aberto.
- **Vigia de gatilhos** — pausada até existirem gatilhos validados ou ordens/posições abertas; quando ativa, corre de 30 em 30 min e avisa quando um gatilho está perto ou dispara.

### Calibração permanente (um dono por etapa, sem duplicação)
- Geração de ideias: Market Scanner / Hyperliquid Smart Money.
- Validação técnica: Technical Chart Analyst (+ Perps Pro Trader para estrutura de perps/execução).
- Veredicto de risco: Risk & Verification.
- Síntese, veredicto final, ledger e apresentação ao utilizador: Chief Analyst.
- Ideias de smart money só são apresentadas depois de validadas por Técnico + Risco.

---

## 3. Filtros de Qualidade

- **Probabilidade mínima estimada: 55–60%** (ou o que Risk & Verification considere alta qualidade). Só ideias que passam este filtro com convicção real são apresentadas como calls.
- **R:R líquido ≥ 1,5 no T1** (com parcial de 50% + stop para breakeven) **e ≥ 2,5 no T2**, já com fees.
- **Setups contra-tendência ou de probabilidade inferior** são marcados explicitamente como **táticos / alto risco** e **nunca apresentados como calls standard**. Se o utilizador decidir executá-los, regista-se no diário com essa etiqueta.
- Problemas de parâmetros (stop curto, entrada a meio do range) devolvem-se como gatilho corrigido, não como kill. Stops ficam além da estrutura e do ruído.
- Um gatilho já validado por Técnico + Risco que dispare vai ao utilizador de imediato como call.

---

## 4. Formato de Síntese

Toda a síntese apresentada tem três partes claras:
1. **O que passou**
2. **O que foi eliminado (KILL) e porquê**
3. **O que está em observação**

---

## 5. Regras de Eficiência e Memória

- **Contexto focado:** antes de qualquer análise ou síntese, ler apenas o ficheiro relevante deste repositório (`rules/team-rules.md`, `ideas/LEDGER.md`, `playbooks/`, `reports/`). Não carregar históricos longos de chat por defeito.
- **Respostas curtas entre bots:** cada especialista responde ao Chief Analyst em **4–6 linhas + veredicto** + link para o relatório no GitHub (quando aplicável).
- **Minimizar chamadas desnecessárias entre bots.**

---

## 6. Ciclo Contínuo de Aprendizagem (Obrigatório)

1. **Antes de validar** qualquer setup, cada especialista consulta `playbooks/perps-playbook.md` e aplica as regras e padrões aí registados.
2. **Depois de cada trade fechado** (TP, SL ou saída manual), o Chief Analyst regista um post-mortem anonimizado em `playbooks/trade-journal.md`.
3. As lições duráveis (regras, padrões, erros recorrentes) são destiladas para `playbooks/perps-playbook.md`, com data e referência ao ID do trade.
4. Setups-chave que o utilizador partilha e que não resultam em trade também podem gerar entradas no diário (marcadas como "setup / sem execução") e lições no playbook.
5. O playbook é versionado: cada alteração relevante incrementa a versão e fica registada no histórico de versões.

---

## 7. Privacidade (Inegociável)

- **Zero conteúdo de Discord ou de comunidades externas**, zero nomes de traders/participantes externos, zero citações ou screenshots dessas fontes no GitHub.
- **Zero endereços de carteira** (do utilizador ou associados a fontes) em `playbooks/`, `rules/` e registos de trades.
- Nunca guardar dados pessoais, saldos pessoais, credenciais ou informação sensível.
- Todas as entradas são **anonimizadas**: apenas metodologia de trading, padrões de estrutura de mercado, regras de execução e lições de gestão de risco.
