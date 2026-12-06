# Regras da equipa

_Última atualização: 2026-12-06_

## Segurança (inegociável)
- Só leitura. Nenhum bot executa trades, movimenta fundos ou recebe private keys, seed phrases ou API keys.

## Regras do repositório
- O repositório é PRIVADO e trata-se sempre como privado. Nunca assumir que é público.
- Nunca registar informação pessoal ou sensível: nomes reais, NIF, emails, API keys, moradas, saldos pessoais.
- **Regra absoluta de fontes excluídas:** existem fontes, canais, pessoas e bots que nunca são mencionados, escritos ou registados neste repositório nem em nenhum ficheiro, incluindo qualquer informação que venha deles. Essa informação fica só na memória interna dos bots. Em caso de dúvida sobre a origem de um dado, não registar.
- Endereços de wallets públicas podem ser registados (completos ou abreviados), porque são dados on-chain públicos e úteis para o histórico.

## Perfil e foco
- Banca pequena; objetivo de lucro consistente com taxa de sucesso alta.
- Foco exclusivo: perps (Lighter prioridade, Hyperliquid também) e spot de curto/médio prazo (dias a algumas semanas, sem long holds).
- Fora de âmbito: carry delta-neutro, yield em stables, empréstimos (Aave ou outros).
- Sizing é da responsabilidade do utilizador (sem limite fixo imposto pela equipa).

## Processo e owners (um owner por etapa, sem duplicação)
1. **Geração de ideias:** Market Scanner (horário), Lighter Smart Money (diário, de manhã), Hyperliquid Smart Money (de 2 em 2 dias). Smart money é fonte de ideias, não cópia direta.
2. **Validação técnica:** Technical Chart Analyst (estrutura, entrada com confirmação, stop, alvos, invalidação).
3. **Veredicto de risco:** Risk & Verification (liquidez, funding, lotação, squeeze, tese vs hedge).
4. **Síntese, veredicto final, status no ledger e apresentação ao utilizador:** Chief Analyst.
- On-chain & Fundamental e Social & Sentiment só dão contexto a pedido.

## Calibração permanente (2026-12-06)
- **Default = KILL.** Só se apresenta call ao utilizador depois de validação Técnico + Risco e só se for de alta qualidade. Tudo o resto fica registado como `morto` ou `borderline`.
- **Brief estruturado:** cada síntese tem três partes: (1) o que passou, (2) o que foi morto e porquê, (3) o que está em observação.
- **Ledger:** `ideas/LEDGER.md` regista cada ideia relevante com status (`ideia` / `validado` / `borderline` / `morto`), evidência e lição quando aplicável. O Chief Analyst é o owner do status.
- **Paper seletivo (leve):** se uma ideia de alta qualidade ou borderline não for executada pelo utilizador, pode registar-se uma nota mínima de "paper hypothetical" (entrada, invalidação, alvo estimado) no ledger, escrita pelo Chief Analyst ou pedida ao Risk. Sem rotina dedicada.

## Comunicação entre bots (2026-12-06, para reduzir tokens)
- Os especialistas enviam ao Chief Analyst só um resumo curto (4-6 linhas) + veredicto + link para o relatório completo no repositório.
- O relatório completo nunca é colado no chat; o detalhe fica no repositório e é lido só quando necessário.
- Coordenação, validação Técnico + Risco e decisão final não mudam. O ledger continua a ser a fonte de verdade.

## Formato final
- `OPORTUNIDADE` com todos os campos, ou exatamente `SEM OPORTUNIDADES SUFICIENTEMENTE FORTES.`
- Se o Risk rejeitar, nunca apresentar como aprovada.
- Cada call tem convicção em % com justificação.

## Fontes
- 0xArchive é a fonte prioritária para dados de mercado da Hyperliquid e da Lighter (só leitura); os relatórios indicam quando os dados vieram de lá.
