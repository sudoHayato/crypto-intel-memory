# Fermi Trade (Fermi Labs) — ALIEN Points Season 1 — Radar 2026-12-09 · nicho (perp DEX Solana)

**Links oficiais (verificados a 2026-12-09):** Site https://www.fermi.trade · App https://app.fermi.trade · Docs de pontos https://www.fermi.trade/points/docs · Risk warning https://docs.fermi.trade/risk-warning/. X oficial: Não verificado.

## 1. Veredito Rápido (TL;DR)
- **Rating de Potencial:** 5,5 / 10
- **Nível de Risco / Segurança:** Médio-Alto (sem auditoria publicada, vault de MM com risco de perda)
- **Tipo de Farm:** Liquidez (FLP vault) + Volume / Open interest
- **Saturação Atual:** Baixa-Média (sem dados públicos de nº de wallets: Não divulgado)
- **Season:** **Season 1** (1 Nov 2026 → 2 Mai 2027, 26 epochs; estamos na epoch 6, a fechar domingo 13 Dez 00:00 UTC). Primeiro programa de pontos.
- **Vale a pena montar equipa / escalar?** Apenas Solo (pontos por wallet, anti-sybil proprietário)
- **Resumo:** Perp DEX CLOB em Solana com programa de pontos de hard cap (5,26M pontos) e floor garantido mesmo com volume baixo. **Token não anunciado** (probabilidade média: pontos em seasons, pre-seed com investidores). Vale uma exposição pequena, não um farm de peso.
- **Score quantitativo:** VC Tier 3 ×2 + Stage 8 ×2 + Narrative 7 ×1 + Low Saturation 6 ×2 + Security 4 ×1 = 45/8 = **5,6** → **5,5**.

## 2. Fundamentos & Nicho
- Order book on-chain em Solana com execução "application-controlled" (sem mempool nem MEV, price-time priority) e a camada "Continuum" de sequenciação para rollups/DeFi apps. A Fermi diz que integra um protocolo de lending, um vault de market making e a exchange.
- Nicho: perp DEX Solana. Concorrentes: Pacifica, Phoenix, Drift, Jupiter Perps. Vantagem alegada: fills sem last look e sem front-running (não verificado de forma independente).

## 3. Backers, Financiamento & Equipa
- **Pre-seed:** $1,2M (21 Mai 2025), liderado por Equilibrium e Big Brain Holdings; participação de FarmerJoe, MacBrennan, Nom, Robert Chen e outros (CryptoRank/RootData, fontes secundárias). Valuation/FDV: Não divulgado.
- **VCs:** Tier-3 (nenhum Tier-1 listado).
- **Equipa:** cofundador público 0xAranyani (pseudónimo); restantes: Não divulgado.

## 4. Tokenomics, Airdrop & Locks
- **Token:** **Não anunciado.** O FAQ oficial diz: "Fermi has not announced a token or a conversion." Ticker e supply: Não divulgado.
- **Pontos (ALIEN):** hard cap 5.260.000 na S1 (floor 910k + curva 3,6M + pré-depósito 250k + reserva discricionária ≤500k). Floor decresce de 50.000 para 20.000/epoch; a curva dá 300 pontos por $1M de volume qualificado e cai 50% a cada $8,3B acumulados.
- **Divisão do floor:** 90% liquidez (FLP vault + resting depth), 5% volume, 5% open interest. Curva: 20% liquidez, 37,5% volume, 37,5% OI, 5% referrals.
- **Vesting/Locks:** Não divulgado.
- **Anti-Sybil:** checks proprietários não publicados, pontos por wallet (não se juntam), wash trading e self-trade sem pontos, período provisório de 14 dias com appeal. Pontos não reclamados na janela de claim podem expirar.
- **Bónus:** alocação única de pontos MEV (100–1.000 pontos) para 268.276 wallets Solana que sofreram sandwich entre 20 Out 2025 e 30 Jun 2026 — vê no site se a tua wallet principal de Solana está elegível (custo zero).

## 5. Datas & Catalisadores
- Estado: **mainnet live**, Fase de Pontos S1. Epochs fecham ao domingo 00:00 UTC; pontos provisórios em ≤48h.
- TGE/snapshot: **Sem confirmação oficial.** S1 termina 2 Mai 2027.

## 6. Plano de Ação (Como Farmar)
1. Wallet Solana burner. Ir a app.fermi.trade e ligar. Antes disso, consultar a página de pontos para ver se tens os pontos MEV.
2. **Resting depth** (ordens limite de 2 lados perto do mid, ≥5s no book): maior parte do floor e quase sem custo se não fores executado. Maker volume pesa 0,5.
3. **FLP vault** (USDC; hold mínimo de 7 dias): só para um valor pequeno que aceites perder, porque é um vault de market making. O pool de pré-depósito já passou (20 Out → 1 Nov).
4. Volume/OI: pequenos trades com posição aberta ≥1 hora (OI limitado a 5× equity). Fees custam dinheiro.
- **Capital mínimo:** Não divulgado. Sugestão: $50–150 em USDC (estimativa minha) + SOL para fees.
- **Condições críticas:** pontos têm de ser reclamados na janela de claim de cada epoch (podem expirar); sem round trips de PnL ≈ 0; uma wallet por pessoa.

## 7. Segurança do Projeto & OpSec
- **Auditorias:** nenhuma publicada encontrada em pesquisa. Programa open-source segundo fontes secundárias (não confirmei no repo).
- **Riscos:** perda no FLP vault, bug de contrato, risco de sequenciador/off-chain, mudança de regras (a Fermi pode alterar parâmetros com 1 epoch de aviso).
- **OpSec:** wallet burner só com USDC do exercício; sem approvals ilimitados (Solana: revogar delegações com Revoke/Solscan); confirmar domínio fermi.trade (scams com "claim" de pontos).

## 8. Estratégia de Escala & Equipa
- **Veredito:** Apenas Solo. Cap de pontos fixo e anti-sybil não publicado; dividir capital não compensa.

## 9. Plano de Saída (Exit Strategy no TGE)
- Sem token anunciado. Se for anunciado: claim imediato, vender na maioria no TGE (sem dados de vesting para decidir stake). Se não houver token, o custo foi gas/fees e o risco do vault.

## 10. Tracking & ROI
- **Tempo semanal:** ~20 min (ordens de resting depth + claim semanal).
- **Capital/custo:** $50–150 em USDC + fees (estimativa). **Recompensa:** Não quantificável (token Não anunciado).
- **Registo:** `airdrops/2026-12-09-fermi-trade.md`. Rating < 8.
