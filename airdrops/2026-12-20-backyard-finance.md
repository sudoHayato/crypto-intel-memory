# Backyard Finance — Season 1 (Backyard BBQ; antes do 1.º airdrop) — Auditoria Completa 2026-12-20 · nicho (DeFi / Yield Aggregator em Solana)

**Links oficiais (verificados 2026-12-20):** Website / App oficial: https://backyard.finance · App direta: https://app.backyard.finance · Docs (GitBook): https://backyard-fi.gitbook.io/backyard-finance · Docs Season 1: https://backyard-fi.gitbook.io/backyard-finance/rewards/backyard-bbq-season-1 · X oficial: https://x.com/backyard_fi · Artigo oficial Season 1: https://x.com/backyard_fi/status/2126345625209892934 · DefiLlama: https://defillama.com/protocol/backyard-finance · Colosseum: https://colosseum.com/arena/projects/backyard-finance-2

**Season:** **Season 1 (Backyard BBQ)** — lançada a 26 Nov 2026 com a atualização V2 e incentivos live em `$YARD` (a decorrer há 24 dias a 20 Dez 2026; houve Season 0 de 21 Jul a Nov 2026 só com XP e badges) — **antes do 1.º airdrop / pré-TGE** `[C]`.

---

## 1. Veredito Rápido (TL;DR)
- **Rating de Potencial:** **5,0 / 10** *(abaixo de 8 → não se sugere Risk & Verification)*
- **Risco:** **Alto** (contratos wrapper próprios em Solana **sem auditoria pública** `[C]`, repositório GitHub privado `[C]`, risco composto de smart contracts)
- **Tipo de Farm:** Capital / Liquidez em vaults de stablecoins e SOL (exige permanência de **90 dias** para multiplicador máximo de tempo e acumulação prévia de XP para desbloquear badges `[C]`)
- **Saturação:** **Baixa** em TVL (**$1,65M** no DefiLlama a 20 Dez 2026; 3.836 seguidores no X `[C]`), mas com **assimetria desfavorável para novos entrantes** face aos 800+ detentores de badges da Season 0 `[C]`
- **Escala:** **Solo** (ou **Skip / Observar** para bancas muito pequenas até haver auditoria pública e tokenomics claras)
- **Score quantitativo:** `(VC 2,5×2 + Early 7,0×2 + Narrativa 6,5 + Baixa saturação 7,5×2 + Segurança 2,5) / 8 = 43,0 / 8 = 5,38` → **ajustado conservadoramente para 5,0 / 10** (desconto de −0,38 porque uma carteira nova começa com badge `×0` e time multiplier `×0`, leva 90 dias a atingir `×1` de tempo, paga `≥7,5%` de performance fee e expõe capital em contratos wrapper não auditados).
- **Resumo:** Yield aggregator em Solana dentro do teu nicho, com token `$YARD` confirmado e TVL ainda minúsculo ($1,65M), mas com **zero VCs Tier-1/2**, **zero auditorias públicas**, código fechado e uma mecânica de Season 1 que penaliza severamente bancas pequenas e carteiras novas sem badge da Season 0.

---

## 2. Fundamentos & Nicho
- **Nicho:** Sim — **DeFi / Yield Aggregator & Capital Allocator em Solana** `[C]`.
- **Produto `[C]`:** A Backyard Finance permite combinar múltiplos vaults de rendimento de Solana numa única estratégia (manual ou futuramente auto-rebalanceada) e gerir tudo num só dashboard (`app.backyard.finance`, também disponível na Solana Mobile Seeker). Integra stablecoins (`USDC`, `USDG`, `USDS`, `USD1`, `USX`), liquid staking (`jitoSOL`), PayFi (`Huma Classic`) e crédito RWA (`Hastra PRIME` e `Hastra AUTO`).
- **Protocolos integrados `[C]`:** Os docs listam **40 vaults** distribuídos por **9 protocolos** (**Kamino** 25, **Jupiter Lend** 6, **Hastra** 3, **Syntropia** 1, **Perena** 1, **Loyal** 1, **Huma** 1, **Lulo** 1, **Jito** 1); o anúncio da V2 refere "40+ vaults em 10 protocolos".
- **Métricas reais (20 Dez 2026) `[C]`:**
  - **TVL atual (DefiLlama):** **$1.654.804** (~$1,65M), praticamente estagnado desde 3 Dez 2026 (ATH de $1,66M a 5 Dez 2026).
  - **Histórico Season 0 (21 Jul – Nov 2026):** ~$2M TVL, ~$2,8M volume de depósitos, 10.000+ estratégias criadas, 10.000+ participantes e 800+ utilizadores com badges `[C]`.
  - **Utilizadores ativos na Season 1 e receitas acumuladas:** **Não divulgado**.
- **Taxas `[C]`:** Performance fee **a partir de 7,5%** em estratégias com rebalanceamento manual (varia por vault). O rebalanceamento automático (previsto para Q4 2026, ainda não lançado a 20 Dez) terá performance fee **a partir de 10%**. A "Vault Infrastructure" (para curadores lançarem vaults) também está marcada como "TBA / Q4 2026" nos docs.
- **Concorrência em Solana:** Concorre diretamente com os próprios protocolos subjacentes (**Kamino**, **Jupiter Lend**, **Lulo**) e outros agregadores/otimizadores (**Exponent**, **Gamma**, **Hubra**). A proposta de valor é conveniência multi-protocolo + incentivos em `$YARD`, mas cobrando ≥7,5% sobre o yield base.

---

## 3. Backers, Financiamento & Equipa
- **Investidores / VCs & Rondas:** **Não divulgado** (DefiLlama regista `raises: []`; nenhuma ronda pre-seed ou seed pública foi anunciada até 20 Dez 2026 `[C]`).
- **Grants & Hackathons confirmados `[C]`:**
  - **$10.000 grant** da **Superteam Ukraine** (`@SuperteamUKR`).
  - **Stellar Community Fund (SCF) grant** (valor: **Não divulgado**; projeto participou no Stellar Demo Day a 8 Dez 2026).
  - **Colosseum Crypto World's Fair Hackathon:** **Honorable Mention** (anunciada a 16 Dez 2026; 3.º hackathon da equipa).
  - **Solana Mobile Monolith Hackathon winner** e **InspiraLabs 10x Founders Demo Day winner**.
- **Equipa (pública na página Colosseum, baseada na Ucrânia) `[C]`:**
  - **Alex Kondratenko** (`@unnamed_member`) — Founder & CEO (product lead Web3 desde 2020, background em fintech data analytics).
  - **pultik** — Co-founder & CTO (backend & blockchain engineer; nome completo **Não divulgado**).
  - **Vladyslav Serhieiev** (`@affatanr`) — Blockchain Developer.
  - **Mango** (`@MangoOnSOL` / `@mango_`) — Growth Hacker.
- **Entidade legal:** **Não divulgado**.

---

## 4. Tokenomics, Airdrop & Locks
- **Token `$YARD` `[C]`:** Confirmado oficialmente nos docs e no X como o futuro token nativo do protocolo, com modelo de governação anunciado como **ve3,3** ("ve3,3-style economy" nos docs para boost de APR e liquidez em novos vaults).
- **Dados em falta:** Supply total, distribuição/alocação exata da Season 1, orçamento total de `$YARD` da Season 1, vesting/locks no TGE e data do TGE: **Não divulgado**.
- **Mecânica de incentivos da Season 1 `[C]`:**
  - Em vez de pontos opacos, a app credita diretamente uma **alocação estimada em `$YARD`** de hora a hora (sem necessidade de claim manual dos `$YARD`, ao contrário do XP que exige claim na página Rewards dentro da janela de cada vault).
  - **Fórmula oficial:** `Total YARD = YARD reward APR × badge multiplier × vault multiplier × time multiplier`.
  - **Time multiplier (`×0` a `×1`):** sobe linearmente ao longo de **90 dias** por depósito (Dia 1 = `×0`, Dia 30 ≈ `×0,33`, Dia 45 = `×0,5`, Dia 60 ≈ `×0,67`, Dia 90+ = `×1`). Cada novo depósito abre o seu próprio relógio; levantamento parcial reduz proporcionalmente mantendo a idade do restante; levantamento total zera o relógio (mas **não apaga** os `$YARD` já acumulados) `[C]`.
  - **Badge multiplier (`×0` a `×3,0`):** carteiras novas começam **sem badge (`×0`)** `[C]`. Os 7 níveis de badge (baseados em XP) vão de **Junior Cook** (400 XP → `×0,2`) até **Executive Chef** (900.000 XP → `×3,0`; níveis intermédios: Steward 7k, Station Chef 25k, Sauce Chef 70k, Deputy Chef 200k, Head Chef 420k XP) `[C]`. Os multiplicadores exatos dos 5 níveis intermédios não estão tabelados nos docs (**Não divulgado**).
  - **Vault multiplier:** `×1` por defeito; boost extra apenas em partner vaults selecionados `[C]`.
  - **Diluição:** A APR em `$YARD` **não é fixa** — desce à medida que o TVL da plataforma sobe e que o orçamento da Season 1 é consumido; se o orçamento esgotar, a acumulação para `[C]`.
  - **Projeção de FDV na app `[C]`:** Por defeito, o dashboard projeta o valor dos teus `$YARD` a **$50M FDV** (slider ajustável entre $10M e $150M FDV) — valor altamente otimista para um protocolo de $1,65M TVL sem VCs.
- **Season 0 `[C]`:** Não distribuiu `$YARD`, mas os badges conquistados na Season 0 transitaram automaticamente para a Season 1 com o mesmo rank, permitindo a esses ~800 utilizadores acumular `$YARD` com multiplicador ativo desde o dia 1.
- **Referrals:** **Não divulgado** nos docs oficiais.

---

## 5. Datas & Catalisadores
- **21 Jul 2026 `[C]`:** Início da Season 0 (Yield Manager V1).
- **26 Nov 2026 `[C]`:** Lançamento da **Backyard V2** e início da **Season 1 (Backyard BBQ)** com emissões live de `$YARD`.
- **8 Dez 2026 `[C]`:** Participação no Stellar Demo Day (beneficiário SCF grant).
- **16 Dez 2026 `[C]`:** Menção honrosa no Colosseum Crypto World's Fair Hackathon.
- **17 Dez 2026 `[C]`:** Integração do vault **Lulo Protected USDC** (senior tranche).
- **Q4 2026 (atrasado / pendente a 20 Dez) `[C]`:** Lançamento prometido nos docs do rebalanceamento automático e da Vault Infrastructure.
- **Fim da Season 1 & Data do TGE de `$YARD`:** **Não divulgado**.

---

## 6. Plano de Ação
> **Nota honesta para banca pequena:** Dada a ausência de auditoria pública e o arranque a `×0` de badge + `×0` de tempo, **só faz sentido entrar se aceitares risco alto de smart contract** e quiseres apenas plantar uma posição exploratória de baixo risco financeiro. Caso contrário, **passar** até existir auditoria pública.

1. **Preparar carteira burner Solana:** Usa uma carteira Phantom/Solflare dedicada (nunca a principal) com ~0,05 SOL para taxas de transação e o capital em **USDC** (ou SOL para `jitoSOL`).
2. **Aceder à app oficial `[C]`:** Entra em `https://app.backyard.finance`, liga a burner e verifica se há aviso de restrições geográficas no interface.
3. **Escolher vaults de menor risco base e/ou com Vault Multiplier `[C]`:** Seleciona 1–2 vaults de protocolos mais maduros integrados (ex.: **Lulo Protected USDC**, **Kamino**, **Jupiter Lend** ou **jitoSOL**) e confirma a performance fee individual de cada vault (a partir de 7,5%) antes de depositar.
4. **Desbloquear o 1.º badge rapidamente (crítico!) `[C]`:** Uma carteira sem badge tem multiplicador `×0`. Acompanha a página **Rewards → Activity** e **faz claim manual do XP dentro da janela de cada vault** (se levantares antes da janela fechar, perdes o XP desse período) até atingires **400 XP (Junior Cook, `×0,2`)** e depois **7.000 XP (Steward)**.
5. **Manter capital sem levantamentos totais:** Deixa o depósito ativo para fazer subir o **Time Multiplier** rumo aos 90 dias (`×1`). Evita retirar tudo e voltar a depositar, pois isso zera o relógio.
6. **Capital mínimo realista para banca pequena:**
   - **Mínimo técnico:** Não há mínimo explícito nos docs.
   - **Mínimo prático:** **$300–$500 em USDC** durante **≥90 dias** (se quiseres mesmo testar). Abaixo de $100–$200, entre o arranque a `×0` de badge, a rampa lenta de 90 dias, o `×0,2` do Junior Cook (15× abaixo do Executive Chef) e os ≥7,5% de performance fee, o retorno esperado em `$YARD` dificilmente compensa o risco de smart contract não auditado.
   - *Referência dos docs `[C]`:* Com $1.000 depositados, TVL de $1M e badge `×1`, a estimativa oficial é ~3,26 YARD/dia ao Dia 30 e ~9,78 YARD/dia ao Dia 90+. Com TVL atual de $1,65M, esse valor já é ~40% menor (~5,9 YARD/dia ao Dia 90+ com badge `×1`, ou ~1,18 YARD/dia com Junior Cook `×0,2`).
7. **Portugal (UE) & KYC:** Sem KYC anunciado na app self-custodial; **Terms of Service e lista de jurisdições restritas: Não divulgado** (não existem páginas legais públicas nos docs nem no site — confirmar no interface antes de assinar).

---

## 7. Segurança do Projeto & OpSec
- **Auditorias:** **Não divulgado** (**0 auditorias** listadas no DefiLlama `[C]`; nenhuma menção a auditorias nos docs oficiais nem no X oficial `@backyard_fi`).
- **Arquitetura de custódia `[C]`:** A página `Vault list` dos docs mostra que cada vault na Backyard tem um **Backyard vault contract** próprio em Solana que envolve o **Native vault contract** do protocolo subjacente e emite um **Vault LP token** da Backyard. Logo, os fundos **não** ficam apenas expostos ao protocolo base (Kamino/Jupiter/Huma/etc.) — ficam expostos ao **risco composto** dos contratos wrapper da Backyard + contratos nativos + estabilidade das stablecoins/RWA subjacentes.
- **Código-fonte:** O repositório listado no Colosseum (`github.com/backyardfinance/backyard-monorepo`) devolve **404 (privado / não open-source)** `[C]`.
- **Multisig / Upgradeability / Timelocks:** **Não divulgado**.
- **OpSec obrigatória:**
  - Nunca colocar mais do que uma pequena fração da banca que possas perder integralmente.
  - Usar burner Solana isolada.
  - Atenção a vaults com **cooldown de levantamento** (exigem pedido prévio e por vezes claim manual na tab *Claim* `[C]`).

---

## 8. Estratégia de Escala & Equipa
- **Solo (ou Skip):** A mecânica de XP (que escala com o TVL do depósito) e de badges (400 a 900.000 XP) **penaliza dividir banca por várias carteiras**. Com banca pequena, dividir capital só atrasa atingir o badge mínimo (`×0,2`). Se entrares, concentra numa única carteira burner.

---

## 9. Plano de Saída
- **Durante a Season 1:** Monitorizar semanalmente o TVL no DefiLlama, a tua taxa real de acumulação de `$YARD` e eventuais anúncios de auditoria ou fim da Season 1 em `@backyard_fi`. Se o TVL disparar sem o teu badge subir, ou se o orçamento da Season 1 estiver perto do fim, retira o capital (os `$YARD` já acumulados ficam registados na conta `[C]`).
- **No TGE de `$YARD`:** Projetos de micro-TVL sem VCs e com modelo `ve3,3` tendem a sofrer forte pressão vendedora no claim inicial. **Vender 70–85% no claim** caso haja liquidez razoável em DEX Solana, evitando fazer lock longo em `veYARD` sem provas de receita sustentável.

---

## 10. Tracking & ROI + Red Flags
- **Tracking:** Acompanhar semanalmente: (1) Dashboard da Backyard (XP por reclamar, nível de badge, `$YARD` acumulados), (2) TVL no DefiLlama (`defillama.com/protocol/backyard-finance`), (3) anúncios de auditoria/TGE em `@backyard_fi`.
- **ROI esperado:** **Baixo a medíocre para bancas pequenas** quando ajustado ao risco. Embora esteja no nicho (Solana DeFi) e tenha TVL baixo ($1,65M), o custo de oportunidade de bloquear USDC/SOL durante 90 dias em contratos não auditados começando a `×0` de badge é desfavorável face a alternativas melhor financiadas (ex.: Bread/Miden).
- **Red Flags obrigatórias:**
  1. **Zero auditorias públicas** (`audits: "0"` no DefiLlama) com contratos wrapper próprios da Backyard a deter posições LP `[C]`.
  2. **Código-fonte fechado** (repositório GitHub oficial devolve 404) e multisig/upgrade authority **Não divulgados** `[C]`.
  3. **Zero VCs Tier-1/2** — apenas micro-grants ($10k SuperteamUKR + SCF grant) e menção honrosa de hackathon `[C]`.
  4. **Tokenomics opacas:** supply total, orçamento da Season 1, vesting e data de TGE de `$YARD` **Não divulgados**, enquanto a UI projeta um otimista **$50M FDV** por defeito num protocolo de **$1,65M TVL** `[C]`.
  5. **Penalização estrutural a novos entrantes:** carteira nova começa a `×0` (badge) e `×0` (tempo durante 90 dias), enquanto 800+ veteranos da Season 0 já acumulam com multiplicador ativo até `×3,0` `[C]`.
  6. **Performance fee elevada (`≥7,5%`)** em cima de yield que podes obter diretamente na Kamino/Jupiter/Lulo sem risco de wrapper `[C]`.
  7. **Ausência de Terms of Service / entidade legal / jurisdições públicas** nos docs e site `[C]`.
  8. **Atrasos de roadmap:** rebalanceamento automático e Vault Infrastructure marcados como "Q4 2026" nos docs continuam por lançar a 20 Dez 2026 `[C]`.
