# Regras da equipa

_Última atualização: 2026-12-11_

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
1. **Geração de ideias:** Market Scanner, Lighter Smart Money e Hyperliquid Smart Money (frequências abaixo). Smart money é fonte de ideias, não cópia direta. Apenas ideias com convicção real e alta qualidade passam o filtro (ver limiares em D). **Fase 2 (ativa):** HL Smart Money e Lighter Smart Money entregam cada ideia já com nível técnico mínimo, stop (regra B) e R:R estimado — não apenas a entrada média da wallet.
2. **Validação técnica:** Technical Chart Analyst (estrutura, entrada com confirmação, stop, alvos, invalidação, profundidade real do book).
3. **Veredicto de risco:** Risk & Verification (profundidade real do book, slippage, funding atual e previsto, clusters de liquidação HL + Lighter, lotação, squeeze, tese vs hedge).
4. **Contexto fundamental e sentimento (Fase 1 — ativo):** On-chain & Fundamental Research e Social Intelligence & Sentiment fornecem, a pedido do Chief Analyst, um briefing curto (4–6 linhas + link no GitHub) antes de aprovar calls relevantes (unlocks, buybacks, fluxos de ETF/stables, narrativas e extremos de FOMO/FUD).
5. **Síntese, veredicto final, status no ledger e apresentação ao utilizador:** Chief Analyst.

## Frequência das rotinas (atualizado 2026-12-11, hora de Lisboa)
- **Market Scanner:** de hora a hora, com **redução de ruído** (só notifica/acorda o Chief Analyst quando há algo acima do limiar mínimo de interesse; após 3 scans seguidos sem novidades relevantes, reduz temporariamente a frequência ou fica em observação silenciosa até haver movimento).
- **Lighter Smart Money:** 2x/dia, ~08:00–08:45 e ~18:00–18:45 (ficheiros da tarde com sufixo `-pm`).
- **Hyperliquid Smart Money:** diário, ~09:00 (ranking + ideias).
- **Vigia de gatilhos (Chief Analyst):** de 30 em 30 minutos (~:05 e :35). Lê a secção "Em observação" do ledger e os gatilhos ativos, verifica nas velas (0xArchive) se algum gatilho disparou, está perto ou foi invalidado e alerta o Chief Analyst. Só leitura.
- **Export Excel da equipa (Chief Analyst):** a cada 3 dias às 09:00, para a pasta autorizada do Google Drive.
- **Technical Chart Analyst e Risk & Verification:** sem rotina fixa; validam a pedido do Chief Analyst, com prioridade.
- **On-chain & Fundamental e Social & Sentiment:** sem rotina fixa; briefing curto obrigatório a pedido do Chief Analyst antes de aprovar calls relevantes.
- Fontes excluídas pela regra absoluta não são listadas aqui.

## Calibração permanente (2026-12-06, revista 2026-12-09 e 2026-12-11)
- **Default = KILL para teses fracas, não para parâmetros fracos.** Só se apresenta call ao utilizador depois de validação Técnico + Risco, briefing curto On-chain/Social em calls relevantes e probabilidade ≥55–60% (alta qualidade). Continua a matar-se sem reenvio: comprar quedas em tendência forte sem reclaim confirmado, copiar wallets sem nível definido, wallets que fazem média/rodam em excesso no ativo.
- **Brief estruturado:** cada síntese tem três partes: (1) o que passou, (2) o que foi morto e porquê, (3) o que está em observação.
- **Ledger:** `ideas/LEDGER.md` regista cada ideia relevante com status (`ideia` / `validado` / `borderline` / `morto`), evidência e lição quando aplicável. O Chief Analyst é o owner do status.
- **Paper seletivo (leve):** se uma ideia de alta qualidade ou borderline não for executada pelo utilizador, pode registar-se uma nota mínima de "paper hypothetical" (entrada, invalidação, alvo estimado) no ledger, escrita pelo Chief Analyst ou pedida ao Risk. Sem rotina dedicada.

## Ajustes de filtros (aprovados pelo utilizador a 2026-12-09; D revisto a 2026-12-11)
Motivo: o post-mortem de 9/12 mostrou 4 de 8 kills certos, 3 errados (ETH short 3/12, BTC long em reteste 6/12 com stop curto, STRK short) e gatilhos em observação que dispararam sem alerta (BTC long 7/12, STRK 8/12). A 11/12 o utilizador repôs o limiar de probabilidade mínima para **55–60% (alta qualidade)** para apresentar apenas ideias com convicção real.

**A) Vigia de gatilhos.** Todo o gatilho em "Em observação" tem de ser objetivo e verificável em velas fechadas: ativo, direção, condição, entrada, stop, alvos, invalidação e janela temporal. Quando um gatilho pré-validado por Técnico + Risco dispara e a entrada continua alcançável, o Chief Analyst apresenta-o ao utilizador logo, como call com o plano já validado; só pede uma revalidação rápida (≤10 min) se o contexto mudou materialmente (funding, liquidações, evento macro).

**B) Corrigir em vez de matar.** Quando Técnico ou Risco discordam só dos parâmetros (stop curto, entrada a meio do range, alvo mal colocado), não matam: devolvem a versão corrigida como gatilho de reenvio. Regras do stop: além da estrutura que a tese diz que aguenta, além dos clusters de liquidações próximos e com distância ≥1× ATR do timeframe de entrada. Só se mata de vez quando a tese está errada.

**C) Setups de tendência.** O Market Scanner procura ativamente, em cada scan, quebras e rompimentos com reteste a favor da tendência (breakdown + reteste falhado para shorts, breakout + reteste aguentado para longs) em BTC, ETH, HYPE, SOL e nos maiores movimentos do dia na HL e na Lighter, e não só reversões. Cada ideia vem com entrada, stop (regra B), alvos e R:R. Exemplo do que se perdeu: 4/12, quebra de 50,1k no 1h e reteste falhado (R:R >5).

**D) Limiares (atualizado 2026-12-11).** Uma ideia só passa se tiver: **R:R líquido ≥1,5 no primeiro alvo e ≥2,5 no segundo**, **probabilidade estimada ≥55–60% (ou o que o Risk considerar "alta qualidade")**, e stop conforme a regra B. O R:R mantém-se exigente. Só se apresentam ideias que passem este filtro com convicção real; setups borderline ou de probabilidade inferior a 55% não são apresentados como call. Eventos macro (Fed, CPI, NFP): não entrar antes do evento, mas os gatilhos ficam ativos logo depois da vela do evento fechar, sem bloquear o dia todo. A convicção em % continua obrigatória em cada call; o sizing continua a ser do utilizador.

**E) Formato das calls (2026-12-09).** Cada call inclui: (1) plano de saídas parciais (ex.: 50% no T1 e stop para o preço de entrada); (2) as duas formas de entrada, no toque da zona e após fecho de confirmação, com o R:R de cada uma. Não se prescrevem percentagens de caixa nem sizing. O Chief Analyst é proativo: avisa quando um gatilho está perto ou dispara, sempre respeitando os limiares de alta qualidade de D.

## Melhorias de qualidade para perps (aprovadas a 2026-12-11)
**Fase 1 (ativa imediatamente):**
1. **Fonte única de níveis:** o Market Scanner deixa de vigiar ou reportar stops e entradas antigos depois de o Technical Chart Analyst ou o Risk & Verification os terem corrigido/validado. Todos os bots usam sempre os níveis validados mais recentes (conforme o ledger e a última validação).
2. **Profundidade real do book obrigatória:** o 0xArchive devolve livros truncados a 20 níveis; em todas as validações (não apenas no Risk) e sempre que relevante no Scanner ou Smart Money, deve usar-se ou pedir-se profundidade real do order book via APIs públicas da Hyperliquid (`l2Book` agregado) e Lighter (`orderBookOrders`).
3. **On-chain & Fundamental e Social & Sentiment no fluxo:** antes de aprovar calls relevantes, o Chief Analyst pede um briefing curto (4–6 linhas + link no GitHub) a On-chain & Fundamental (unlocks, buybacks, fluxos de stables/exchanges/ETF) e a Social & Sentiment (narrativas, extremos de FOMO/FUD).

**Fase 2 (iniciada):**
4. **Smart Money acionável:** Hyperliquid Smart Money e Lighter Smart Money passam a entregar cada ideia já com nível técnico mínimo, stop (regra B, ≥1× ATR além da estrutura) e R:R líquido estimado — não apenas a entrada média da wallet.
5. **Modelo de Risk reforçado:** o Risk & Verification inclui explicitamente no cálculo (a) o **funding previsto** durante a janela esperada do trade (impacto no R:R líquido) e (b) **clusters de liquidação** em pelo menos **Hyperliquid + Lighter** (não apenas HL).

## Eficiência, scoped context e comunicação entre bots (2026-12-06, atualizado 2026-12-11)
- **Scoped context obrigatório:** Antes de qualquer análise ou síntese, lê apenas o ficheiro de memória relevante (`ideas/LEDGER.md`, `rules/team-rules.md`, `reports/`, etc.). Só recorres ao histórico de conversa se o ficheiro não contiver a informação necessária. Nunca carregues o chat completo por defeito.
- **Outputs curtos + link:** Os especialistas enviam ao Chief Analyst apenas um resumo curto (4–6 linhas) + veredicto + link para o relatório completo no repositório. O relatório completo nunca é colado no chat; o trabalho pesado fica nos ficheiros e o Chief Analyst sintetiza e entrega ao utilizador o veredicto final com fontes.
- **Redução de ruído do Market Scanner:** Só notifica ou acorda o Chief Analyst quando houver algo que passe um limiar mínimo de interesse (nunca enviar "nada de novo" a cada hora). Se devolver três execuções seguidas sem novidades relevantes, reduz temporariamente a frequência ou fica em observação silenciosa até haver movimento.
- **Budget awareness:** Preferir sempre ficheiros de memória a re-leitura de chat; minimizar chamadas desnecessárias entre bots (evitar mensagens de confirmação, progresso ou pings sem ação concreta).
- **Coordenação e ledger:** Validação Técnico + Risco e decisão final não mudam. O ledger continua a ser a fonte de verdade.
- **Ficheiros grandes:** o conector corta leituras acima de ~20 KB; preferir ficheiros por dia (ex.: `learning/journal-risk-YYYY-MM-DD.md`) e anexos nos relatórios em vez de crescer um único ficheiro.

## Formato final
- `OPORTUNIDADE` com todos os campos, ou exatamente `SEM OPORTUNIDADES SUFICIENTEMENTE FORTES.`
- Se o Risk rejeitar, nunca apresentar como aprovada.
- Cada call tem convicção em % com justificação.

## Fontes
- 0xArchive é a fonte prioritária para dados de mercado da Hyperliquid e da Lighter (só leitura); para profundidade real de book, complementar com as APIs públicas da Hyperliquid e da Lighter.
- CoinGecko é a fonte complementar para dados de spot.
