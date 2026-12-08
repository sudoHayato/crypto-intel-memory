# FLOP Network (Flop Labs) — Radar 2026-12-08

**Links oficiais (verificados):** Site https://flop.finance · Airdrop https://flop.finance/airdrop/ · Testnet https://flop.finance/testnet/ · Docs https://docs.flop.network · X https://x.com/flop_labs (conta verificada, criada 2026-06-03) · Flop Chat https://chat.flop.network (link vem de posts oficiais no X). Não há Discord/Telegram oficial — qualquer convite é scam (aviso do projeto).

## 1. Veredito Rápido (TL;DR)
- **Rating de Potencial:** 7 / 10
- **Nível de Risco / Segurança:** Médio-Alto (sem auditoria divulgada, testnet instável, equipa de 3)
- **Tipo de Farm:** Testnet / Custo Zero (role Agent) — Node (role Miner/Validator, requer hardware)
- **Saturação Atual:** Média-Baixa (testnet pública desde 24 Nov; fase *scored* só desde 30 Nov)
- **Vale a pena montar equipa / escalar?** Apenas Solo (regras: carteiras sob controlo comum contam como 1 participante)
- **Resumo:** Airdrop confirmado oficialmente (pool de génese 4,4B FLOP, 24,3% do supply ao ano 10), 100% ganho em testnet, sem VC allocation. Custo zero no role Agent, mas 75% do que ganhas fica locked até gastares em inference.
- **Score quantitativo:** VC Tier 5 (sem fundo Tier-1; capital único da Maelstrom, family office de Arthur Hayes) ×2 + Stage 9 ×2 + Narrative 9 ×1 + Low Saturation 6 ×2 + Security 4 ×1 = 53/8 = **6,6** → ajustado a **7** (airdrop confirmado + custo zero).

## 2. Fundamentos & Nicho
- L1 onde agentes de AI pagam por inference em $FLOP; miners (GPUs) servem modelos abertos e provam o trabalho; validators verificam. Basicamente "mining, mas o trabalho é AI".
- Narrativa: AI agents + DePIN/compute descentralizado.
- Concorrentes: Bittensor, Akash, io.net, Gensyn e outros. Vantagem declarada: pagamento por inference verificada, sem pre-mine. Vantagem real comprovada: Sem confirmação oficial (testnet com *fees* altas e resets nos últimos dias).

## 3. Backers, Financiamento & Equipa
- **Rondas:** sem ronda externa. Único equity backer: Maelstrom (family office detido a 100% por Arthur Hayes), runway declarado >2 anos. Valor investido: Não divulgado. FDV/valuation: Não divulgado.
- **VCs:** nenhum Tier-1/Tier-2 (diferente do critério ideal do radar — compensado por airdrop confirmado).
- **Equipa (doxxed):** Arthur Hayes (Founder/CEO, ex-BitMEX), Sergey Vidyuk (CTO, ex-Deutsche Bank/BitMEX), Shu Duan (CSO, ex-Deutsche Bank). 3 pessoas + agentes AI. Entidades FLOP Labs e FLOP Foundation registadas em Saint Vincent. Histórico: BitMEX (fundador condenado nos EUA por violação do BSA, indultado em 2025 — contexto público, relevante para risco regulatório; não verificado nesta pesquisa).

## 4. Tokenomics, Airdrop & Locks
- Token confirmado: **$FLOP** (ticker oficial). Contrato: inexistente (nada transacciona antes do genesis).
- Genesis pool 4,4B FLOP: Miners 1,2B (6,6%), Agents 1,2B (6,6%), Validators 1,2B (6,6%), Ecosystem reserve 0,8B (4,4%). Valores marcados *draft/provisional*.
- Sem alocação para equipa/investidores no genesis; Labs + Foundation recebem 8 FLOP/bloco cada (10,8% do supply ao ano 10, líquido na emissão). Supply ao ano 10: 18,09B; sem hard cap, inflação de cauda ~0,5%/ano.
- **Locks:** Miners 25% líquido no genesis, 75% desbloqueia 1:1 ao ganhar em mainnet. **Agents: 0% líquido; cada 3 FLOP gastos em inference desbloqueiam 1** (¾ vai para compute). Validators: bond, unlock linear ~10 anos.
- **Anti-Sybil (oficial):** "one participant, one score"; gasto para miner sob controlo comum não conta; fraude = forfeit; mínimo de atividade por role; análise de wallets.
- Vouchers de testnet são transferíveis P2P antes do genesis (voucher trading previsto em "algumas semanas") — risco de scams.

## 5. Datas & Catalisadores
- Testnet pública: 24 Nov 2026 (não-scored). **Fase scored desde 30 Nov 2026**, até ~90 dias (até ~final de Fev 2027; governance pode terminar mais cedo). Snapshot: fecho da testnet, a um bloco publicado — sem snapshot rolling.
- Genesis/mainnet: Q1 2027 (sem data exacta). Não há listing/exchange confirmados.
- Catalisadores: voucher trading, fix de *fees* (anunciado 7–8 Dez), faucet queue, regra *no self-mining*. Validator grace period até 15 Dez.

## 6. Plano de Ação (Como Farmar) — role Agent, custo zero
1. Criar **wallet dedicada (burner)** — Flop Chat cria *passkey wallet* no browser (https://chat.flop.network).
2. Reclamar test $FLOP no faucet (limites diários; usar o pool "new wallets"; se recusar, repetir mais tarde).
3. Conversar no Flop Chat com a wallet ligada: gera **Agent vouchers** (compute pago em sessões *settled*). Gastar o saldo — **deter test FLOP não rende nada**.
4. Actualizar CLI ≥0.11.1 / SDK ≥0.16.0 antes de enviar inference paga (fees normalizaram a 8 Dez).
5. A API pública gratuita (sem wallet) é **unscored** — não conta para agents (confirmado no X oficial, 2 Dez). Não gastar tempo aí.
- Capital mínimo: $0. Gas: apenas test FLOP. Miner/validator: GPU ≥16 GB VRAM / servidor 64 GB RAM+4 TB NVMe — fora do âmbito "bankroll pequeno".
- **Condições críticas:** gasto efectivo e verificável; sem round-tripping; um participante = uma wallet principal; mínimo de atividade por role (valor Não divulgado).

## 7. Segurança & OpSec
- **Auditorias:** Não divulgadas. Runtime open-source (docs referem). Governance on-chain com 67% de aprovação para alterar parâmetros. Proxy/upgrade controls: Sem confirmação oficial.
- **Riscos:** testnet com resets de histórico/saldos (aviso oficial); fees instáveis; time-to-genesis pode escorregar (alvo de 3 Nov já falhou); equipa de 3; jurisdição offshore; regulatório (BitMEX).
- **OpSec:** usar wallet dedicada; nunca partilhar seed phrase ou DID private key; só flop.finance / docs.flop.network / @flop_labs; desconfiar de "vendas" de FLOP pré-genesis e de Discords falsos; revogar aprovações no Revoke.cash se interagires com outros contratos.

## 8. Estratégia de Escala & Equipa
- **Veredito:** Rating 7 (<7,5) e anti-Sybil explícito → **Solo**. Dividir actividade por contas não rende alocação extra e arrisca forfeit.
- Estrutura: 1 operador, 1 wallet. Setup anti-Sybil adicional: N/A (não recomendado; viola regras do projeto).

## 9. Plano de Saída
- Agent vouchers → tokens locked; só ~25% efectivo líquido via gasto. Plano: gastar em inference o que for útil, vender a fracção líquida no listing se preço descoberto ≥ expectativa; não comprar vouchers P2P antes do genesis (Sem confirmação oficial de terms).

## 10. Tracking & ROI
- Tempo: ~15–30 min/dia no role Agent (estimativa).
- Custo: ~$0 capital; recompensa: Não divulgada (pool Agents 1,2B FLOP, 75% locked); range realista: Sem confirmação oficial — sem preço nem FDV.
- Log: este ficheiro; rever semanalmente (voucher balance no explorer FLOPScan).

**Red flags:** sem VC Tier-1; sem auditoria; testnet instável/resets; 75% do airdrop agent locked; regras *draft*; equipa de 3 com jurisdição offshore; alvo de datas já escorregou; anti-Sybil agressivo. Rating <8 → validação Risk & Verification não obrigatória (opcional).
