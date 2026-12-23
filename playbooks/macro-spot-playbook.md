# Playbook Macro & Spot — Manual da Mesa

**Versão:** 1.0 · **Data:** 2026-12-23
**Dono:** Chief Analyst (curadoria) · **Leitores:** todos os especialistas, antes de validar qualquer leitura de ciclo, acumulação spot ou DCA.
**Âmbito:** leitura macro de ciclo (BTC, ETH, Ouro e força relativa) e gestão de posições spot de convicção. Documento vivo: cresce com cada revisão macro da mesa. A execução de perps continua a reger-se por `playbooks/perps-playbook.md`.

> Privacidade: este ficheiro contém apenas metodologia. Sem nomes externos, sem conteúdo de comunidades externas, sem endereços de carteira, sem saldos nem valores pessoais.

---

## 1. Correlação Não-Linear entre Ciclos (BTCUSD vs ETHBTC / Alt-BTC)

**Regra 1.1 — Os pares de força relativa marcam fundos cíclicos antes do BTCUSD.**
Os pares de força relativa (`ETHBTC`, `OTHERSBTC`, `TOTAL3BTC`) marcam frequentemente fundos cíclicos meses antes do `BTCUSD`. Um fundo em `ETHBTC` é, por isso, um sinal de ciclo antecipado, não um sinal de fundo imediato no preço em USD.

**Regra 1.2 — Força relativa em ETHBTC não impede quedas em USD.**
Estrutura construtiva em `ETHBTC` não impede que o `ETHUSD` continue a cair ou a testar suportes enquanto o BTC ainda corrige. Nunca assumir que "ETHBTC forte = ETH já não cai" em termos de dólar.

**Regra 1.3 — O ciclo nunca substitui o gatilho de perps.**
Uma estrutura macro de ciclo nunca substitui a confirmação e o gatilho de entrada num trade de perps. Quando o BTC assentar fundo, o ETH tende a liderar; até lá, cada setup de perps é validado apenas pela sua estrutura local, confirmação e invalidação.

---

## 2. Lead-Lag entre Classes de Ativos (Ouro/Metais → Mercados Tradicionais → Crypto)

**Regra 2.1 — Os metais preciosos tendem a marcar fundos cíclicos primeiro.**
Metais preciosos como o Ouro tendem a marcar fundos cíclicos primeiro, com atraso posterior nas ações e em crypto. Usar o Ouro como indicador antecedente de viragem de ciclo, sem o tratar como gatilho de execução noutro ativo.

**Regra 2.2 — Separar sempre o viés de curto prazo da zona de acumulação de longo prazo.**
- **Viés técnico de curto prazo (perps):** enquanto o preço se mantiver abaixo de um pivô 2D/4H, o viés continua bearish até à zona de liquidez; se houver short, realizar lucro nessa zona e não insistir em short abaixo dela.
- **Zona de acumulação spot de longo prazo:** situa-se em suportes estruturais e níveis de Fibonacci estruturais, e é avaliada com horizonte de meses.

Um ativo pode estar abaixo do pivô de curto prazo (bearish em perps) e, simultaneamente, dentro de uma zona de acumulação spot de longo prazo. As duas leituras não se contradizem porque pertencem a horizontes diferentes.

---

## 3. Divergências em Timeframes Altos (1M / 2W)

**Regra 3.1 — Distinguir Stochastic RSI de RSI clássico.**
O **Stochastic RSI** é mais rápido e sensível do que o **RSI clássico**. Uma divergência num indicador não equivale automaticamente a uma divergência no outro; identificar sempre qual dos dois está a ser lido antes de tirar conclusões.

**Regra 3.2 — Divergências HTF só contam no fecho da vela.**
Nunca tratar uma divergência mensal ou bi-semanal como confirmada antes do fecho efetivo da vela. Enquanto a vela de 1M ou 2W estiver aberta, a divergência é provisória e serve apenas como contexto, não como confirmação.

---

## 4. DCA Consciente e DCA Evolutivo (Exclusivo para Spot — Proibido em Perps)

**Regra 4.1 — DCA consciente: nunca alocar 100% numa única compra.**
Nunca alocar 100% do capital destinado a um ativo spot numa única compra. Planear antecipadamente **3 ou mais tranches**, bem espaçadas em suportes macro, antes de executar a primeira.

**Regra 4.2 — Preferir DCA evolutivo.**
No **DCA evolutivo**, alocam-se valores crescentes em USD nos níveis mais profundos (ex.: `20% / 30% / 50%`), em vez de concentrar capital no topo. Isto reduz drasticamente o preço médio e transforma regressos à média em lucro líquido.

**Regra 4.3 — Separação estrita: só spot, nunca perps.**
Esta lógica aplica-se apenas a **spot de convicção sem liquidação** (ex.: BTC, ETH, SOL, Ouro). Em **perps alavancados é estritamente proibido** fazer preço médio contra uma posição perdedora: manda sempre o stop-loss.

---

## 5. Checklist de Leitura Macro & Spot

- [ ] A leitura de ciclo distingue pares de força relativa (`ETHBTC`, `OTHERSBTC`, `TOTAL3BTC`) do preço em USD (regras 1.1–1.2)?
- [ ] Alguma decisão de perps está a depender de estrutura macro de ciclo em vez de confirmação/gatilho (regra 1.3)?
- [ ] O viés técnico de curto prazo (pivô 2D/4H) está separado da zona de acumulação spot de longo prazo (regra 2.2)?
- [ ] A divergência HTF está identificada como Stochastic RSI ou RSI clássico, e a vela de 1M/2W já fechou (regras 3.1–3.2)?
- [ ] O plano spot tem 3+ tranches definidas em suportes macro, de preferência em DCA evolutivo (regras 4.1–4.2)?
- [ ] Confirma-se que nenhuma lógica de DCA ou preço médio está a ser aplicada a perps alavancados (regra 4.3)?

---

## Histórico de Versões

| Versão | Data | Alteração | Origem |
|---|---|---|---|
| 1.0 | 2026-12-23 | Criação do playbook com regras 1.1–1.3 (correlação não-linear entre ciclos), 2.1–2.2 (lead-lag entre classes de ativos), 3.1–3.2 (divergências em timeframes altos) e 4.1–4.3 (DCA consciente e evolutivo, exclusivo para spot); checklist de leitura macro & spot. | Revisão macro de ciclo e de acumulação spot da mesa |
