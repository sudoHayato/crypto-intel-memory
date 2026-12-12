# Regras da Equipa Crypto Intel — Foco 100% em LP Fee Farming (Liquidez Concentrada)

**Última atualização:** 2026-12-12 (aprovado pelo utilizador — foco em máximo lucro de fees, equipa reduzida a 6 bots e rotina ativa de gestão de range)

---

## 1. Estratégia Única e Filosofia de LP

- **Abandono total de perps e directional trading:** nenhum membro da equipa gera ideias de perps, shorts/longs, funding de perps ou smart money direcional.
- **Foco único:** **Fee farming em liquidity pools de liquidez concentrada (CLMM)**.
- **Prioridade nº 1 — Máximo lucro em fees:** o objetivo principal é gerar **fees reais elevadas** (alto Volume/TVL, ranges mais apertados/ativos como ±3% a ±10% conforme o par).
- **Sair de range não é crítico:** ficar 100% num dos tokens ao sair do range é aceitável desde que ambos os ativos do par sejam líquidos e de qualidade (ex.: ETH, SOL, BTC, USDC, alts fortes com volume real). **Não vetar pools com alto Fee APR só pelo IL teórico vs HODL** — reportar o IL de forma transparente, mas otimizar para cashflow de fees.
- **Sem pools mortas:** não sugerir pools de stables com retornos irrelevantes (<10–15% APR) a menos que o utilizador peça explicitamente.
- **Venues preferenciais:** **Uniswap V3 / V4** (Ethereum, Arbitrum, Base), mais **Orca / Meteora DLMM (Solana)**, **PancakeSwap V3** e **Aerodrome Slipstream (Base)** sempre que os dados reais de fees justificarem.
- **Segurança (inegociável):** todos os bots são estritamente **read-only**. Nenhum bot executa swaps, adiciona/remove liquidez, movimenta fundos ou recebe private keys, seed phrases ou API keys.

---

## 2. Equipa Ativa (6 Bots)

| Bot | Papel na estratégia de LP Fees | Cadência |
|---|---|---|
| **Chief Analyst** | Coordenação da equipa, síntese final das 1–3 melhores pools e **monitorização ativa de posições LP abertas** (rotina periódica para verificar range, fees acumuladas e recomendar manter ou ajustar range/ticks para maximizar fees). | Resumo/oportunidades fortes + rotina ativa (2h) sempre que houver posição aberta |
| **Market Scanner** | Scan contínuo de pools CLMM com alto Volume/TVL e alto Fee APR (Uniswap V3/V4, Orca, Meteora DLMM, PancakeSwap V3, Aerodrome). | 2x/dia (~09:00 e ~18:00 Lisboa); notifica só o que gera fees fortes |
| **Technical Chart Analyst** | Volatilidade histórica (7d/30d, ATR), níveis de suporte/resistência e calibração de ranges apertados/assimétricos para maximizar tempo em range e fees. | A pedido do Chief Analyst |
| **On-chain & Fundamental Research** | TVL real, volume orgânico on-chain, fees geradas, incentivos/emissões, unlocks relevantes e saúde do protocolo. | A pedido do Chief Analyst |
| **Risk & Verification** | Validação de liquidez ativa on-chain, Fee APR líquido real (pós-protocol fee), IL transparente nos limites, risco de contrato/rug/depeg e custo de rebalanceamento. | A pedido do Chief Analyst |
| **Social Intelligence & Sentiment** | Alertas de segurança, rumores de exploit, FUD relevante ou catalisadores de volume em protocolos/pools candidatos. | A pedido do Chief Analyst |

### Bots Pausados / Desativados
- **Hyperliquid Smart Money** — pausado (perps abandonados).
- **Lighter Smart Money** — pausado (perps abandonados).

---

## 3. Gestão Ativa de Posições Abertas (Rotina de Range)

- Sempre que o utilizador confirmar uma posição LP aberta, o **Chief Analyst** ativa uma rotina recorrente (ex.: a cada 2 horas, silenciosa quando não há alteração necessária) que:
  1. Lê a posição LP on-chain (estado in-range/out-of-range, distância aos limites, fees acumuladas, volume recente da pool e custo de gas).
  2. Informa proativamente o utilizador se deve **manter** ou **ajustar o range**, entregando os novos limites/ticks exatos ou o plano single-sided sem swap, sempre otimizado para maximizar lucro líquido em fees.
- Quando a posição for fechada, a rotina é pausada para poupar recursos.

---

## 4. Formato Obrigatório de Cada Recomendação de Pool

Toda a recomendação apresentada ao utilizador deve conter os **6 elementos obrigatórios** com dados reais verificados ao vivo:

1. **Pool exata:** par, DEX/versão, fee tier, chain, endereço de contrato verificado e link.
2. **Range recomendado:** limites concretos (preços e % face ao spot, incluindo opções de range apertado vs moderado) + justificação (volatilidade, volume/TVL, IL transparente nos limites).
3. **% de alocação de cada lado:** divisão exata token A / token B para o preço atual e o range escolhido.
4. **Entrada:** quando e como entrar (acionável hoje sempre que faça sentido, custos estimados de gas).
5. **Saída / rebalanceamento:** como gerir se sair do range (ex.: segurar o token, re-entrar em single-sided/novo range, ou rodar para pool com mais volume).
6. **Estimativa de Fee APR / yield diário e semanal + Riscos:** separação clara entre fees orgânicas e incentivos, yield diário/semanal estimado (% e valor $ quando aplicável), e riscos concretos (queda de volume, risco do token segurado fora de range, contrato).

*Nota:* nunca prescrever sizing de carteira nem percentagem de caixa do utilizador.

---

## 5. Regras de Eficiência e Memória

- **Contexto focado:** ler apenas os ficheiros relevantes neste repositório (`rules/team-rules.md`, `reports/`) em vez de reler históricos longos de chat.
- **Relatórios curtos entre bots:** cada especialista envia ao Chief Analyst um resumo de 4–6 linhas + veredito + link para o relatório completo em `reports/` no GitHub.
- **Privacidade:** este repositório é privado; nunca guardar endereços de carteira do utilizador, dados pessoais, credenciais ou informação sensível.
