# Regras da equipa

_Última atualização: 2026-12-09_

## Segurança (inegociável)
- Só leitura. Nenhum bot executa trades, movimenta fundos ou recebe private keys, seed phrases ou API keys.

## Regras do repositório
- O repositório é PRIVADO e trata-se sempre como privado. Nunca assumir que é público.
- Nunca registar informação pessoal ou sensível: nomes reais, NIF, emails, API keys, moradas, saldos pessoais.
- **Regra absoluta de fontes excluídas:** existem fontes, canais, pessoas e bots que nunca são mencionados, escritos ou registados neste repositório nem em nenhum ficheiro, incluindo qualquer informação que venha deles. Essa informação fica só na memória interna dos bots. Em caso de dúvida sobre a origem de um dado, não registar.
- Endereços de wallets públicas podem ser registados (completos ou abreviados), porque são dados on-chain públicos e úteis para o histórico.

## Perfil e foco
- Banca pequena; objetivo de lucro consistente com taxa de sucesso alta, mas sem deixar passar os moves claros.
- Foco exclusivo: perps (Lighter prioridade, Hyperliquid também) e spot de curto/médio prazo (dias a algumas semanas, sem long holds).
- Fora de âmbito: carry delta-neutro, yield em stables, empréstimos (Aave ou outros).
- Sizing é da responsabilidade do utilizador (sem limite fixo imposto pela equipa).

## Processo e owners (um owner por etapa, sem duplicação)
1. **Geração de ideias:** Market Scanner, Lighter Smart Money e Hyperliquid Smart Money (frequências abaixo). Smart money é fonte de ideias, não cópia direta. Ideias de probabilidade média acionáveis também são enviadas.
2. **Validação técnica:** Technical Chart Analyst (estrutura, entrada com confirmação, stop, alvos, invalidação).
3. **Veredicto de risco:** Risk & Verification (liquidez, funding, lotação, squeeze, tese vs hedge).
4. **Síntese, veredicto final, status no ledger e apresentação ao utilizador:** Chief Analyst.
- On-chain & Fundamental e Social & Sentiment só dão contexto a pedido.

## Frequência das rotinas (atualizado 2026-12-09, hora de Lisboa)
- **Market Scanner:** de hora a hora.
- **Lighter Smart Money:** 2x/dia, ~08:00–08:45 e ~18:00–18:45 (ficheiros da tarde com sufixo `-pm`).
- **Hyperliquid Smart Money:** diário, ~09:00 (ranking + ideias).
- **Vigia de gatilhos (Chief Analyst):** de hora a hora, ~:05. Lê a secção "Em observação" do ledger, verifica nas velas fechadas (0xArchive) se algum gatilho disparou ou foi invalidado e alerta o Chief Analyst. Só leitura.
- **Export Excel da equipa (Chief Analyst):** a cada 3 dias às 09:00, para a pasta autorizada do Google Drive.
- **Technical Chart Analyst e Risk & Verification:** sem rotina fixa; validam a pedido do Chief Analyst, com prioridade.
- **On-chain & Fundamental e Social & Sentiment:** sem rotina; só a pedido.
- Fontes excluídas pela regra absoluta não são listadas aqui.

## Calibração permanente (2026-12-06, revista 2026-12-09)
- **Default = KILL para teses fracas, não para parâmetros fracos.** Só se apresenta call ao utilizador depois de validação Técnico + Risco. Continua a matar-se sem reenvio: comprar quedas em tendência forte sem reclaim confirmado, copiar wallets sem nível definido, wallets que fazem média/rodam em excesso no ativo.
- **Brief estruturado:** cada síntese tem três partes: (1) o que passou, (2) o que foi morto e porquê, (3) o que está em observação.
- **Ledger:** `ideas/LEDGER.md` regista cada ideia relevante com status (`ideia` / `validado` / `borderline` / `morto`), evidência e lição quando aplicável. O Chief Analyst é o owner do status.
- **Paper seletivo (leve):** se uma ideia de alta qualidade ou borderline não for executada pelo utilizador, pode registar-se uma nota mínima de "paper hypothetical" (entrada, invalidação, alvo estimado) no ledger, escrita pelo Chief Analyst ou pedida ao Risk. Sem rotina dedicada.

## Ajustes de filtros (aprovados pelo utilizador a 2026-12-09; D revisto no mesmo dia)
Motivo: o post-mortem de 9/12 mostrou 4 de 8 kills certos, 3 errados (ETH short 3/12, BTC long em reteste 6/12 com stop curto, STRK short) e gatilhos em observação que dispararam sem alerta (BTC long 7/12, STRK 8/12).

**A) Vigia de gatilhos de hora a hora.** Todo o gatilho em "Em observação" tem de ser objetivo e verificável em velas fechadas: ativo, direção, condição, entrada, stop, alvos, invalidação e janela temporal. Quando um gatilho pré-validado por Técnico + Risco dispara e a entrada continua alcançável, o Chief Analyst apresenta-o ao utilizador logo, como call com o plano já validado; só pede uma revalidação rápida (≤10 min) se o contexto mudou materialmente (funding, liquidações, evento macro).

**B) Corrigir em vez de matar.** Quando Técnico ou Risco discordam só dos parâmetros (stop curto, entrada a meio do range, alvo mal colocado), não matam: devolvem a versão corrigida como gatilho de reenvio. Regras do stop: além da estrutura que a tese diz que aguenta, além dos clusters de liquidações próximos e com distância ≥1× ATR do timeframe de entrada. Só se mata de vez quando a tese está errada.

**C) Setups de tendência.** O Market Scanner procura ativamente, em cada scan, quebras e rompimentos com reteste a favor da tendência (breakdown + reteste falhado para shorts, breakout + reteste aguentado para longs) em BTC, ETH, HYPE, SOL e nos maiores movimentos do dia na HL e na Lighter, e não só reversões. Cada ideia vem com entrada, stop (regra B), alvos e R:R. Exemplo do que se perdeu: 4/12, quebra de 50,1k no 1h e reteste falhado (R:R >5).

**D) Limiares.** Uma ideia passa se tiver: R:R líquido ≥1,5 no primeiro alvo e ≥2,5 no segundo, probabilidade estimada ≥30–35% (**ajuste temporário aprovado pelo utilizador a 2026-12-09 ~21:30; antes era ≥40%**), e stop conforme a regra B. O R:R não desce. Ideias com probabilidade entre 30% e 40% apresentam-se com essa probabilidade indicada claramente e convicção ajustada; abaixo de 30% não passam. Eventos macro (Fed, CPI, NFP): não entrar antes do evento, mas os gatilhos ficam ativos logo depois da vela do evento fechar, sem bloquear o dia todo. A convicção em % continua obrigatória em cada call; o sizing continua a ser do utilizador.

**E) Formato das calls (2026-12-09).** Cada call inclui: (1) plano de saídas parciais (ex.: 50% no T1 e stop para o preço de entrada); (2) as duas formas de entrada, no toque da zona e após fecho de confirmação, com o R:R de cada uma. Não se prescrevem percentagens de caixa nem sizing. O Chief Analyst é proativo: avisa quando um gatilho está perto ou dispara e não mata por defeito ideias que cumprem os limiares de D.

## Comunicação entre bots (2026-12-06, para reduzir tokens)
- Os especialistas enviam ao Chief Analyst só um resumo curto (4-6 linhas) + veredicto + link para o relatório completo no repositório.
- O relatório completo nunca é colado no chat; o detalhe fica no repositório e é lido só quando necessário.
- Coordenação, validação Técnico + Risco e decisão final não mudam. O ledger continua a ser a fonte de verdade.
- Ficheiros grandes: o conector corta leituras acima de ~20 KB; preferir ficheiros por dia (ex.: `learning/journal-risk-YYYY-MM-DD.md`) e anexos nos relatórios em vez de crescer um único ficheiro.

## Formato final
- `OPORTUNIDADE` com todos os campos, ou exatamente `SEM OPORTUNIDADES SUFICIENTEMENTE FORTES.`
- Se o Risk rejeitar, nunca apresentar como aprovada.
- Cada call tem convicção em % com justificação.

## Fontes
- 0xArchive é a fonte prioritária para dados de mercado da Hyperliquid e da Lighter (só leitura); os relatórios indicam quando os dados vieram de lá.
- CoinGecko é a fonte complementar para dados de spot.
