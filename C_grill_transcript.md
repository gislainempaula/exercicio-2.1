# Transcript — sessão /grill-me (Exercício 2.1)

> Sessão no Claude Code, 2026-12-06. 5 rodadas, 18 perguntas (Q1–Q18). **Encerrada.**

## Rodada 1

**Q1 — Material de contexto (relatório v3).** O tutorial recomenda não rodar o grill-me antes da Parte B. Já existe `B_relatorio_assistente_v3.md`? Opções: (a) parar e fazer A+B primeiro; (b) seguir agora como rascunho e refazer depois com a v3.
Recomendação: (a).
**Resposta:** b — seguir como rascunho e refazer com a v3.

**Q2 — Serviço público.** Usar o exemplo: Seguro-Desemprego pela URA da Caixa (canal telefônico 111; órgãos MTE e Caixa)?
Recomendação: sim, salvo vivência direta com outro serviço.
**Resposta:** sim.

**Q3 — Formato do mapa.** Formato B (diagrama mermaid + tabela de atores) em vez de RACI pura?
Recomendação: sim, com coluna RACI resumida na tabela.
**Resposta:** sim.

**Q4 — Fronteira da jornada.** A jornada vai da ligação para o 111 até a resposta (status, agendamento ou encaminhamento ao posto)? Fora: fase anterior (demissão, guias emitidas pelo empregador) e posterior (pagamento).
Recomendação: sim; empregador e pagamento entram como atores indiretos/invisíveis.
**Resposta:** sim.

## Rodada 2

**Q5 — Atores da linha de frente.** Usar quatro atores distintos: (1) Cidadão requerente; (2) URA / menu de voz; (3) Atendente humano N1 da central; (4) Supervisor da central?
Recomendação: sim, os quatro.
**Resposta:** sim.

**Q6 — Atores de IA/automação.** Separar da URA: (a) o motor de reconhecimento de fala e classificação de intenção; (b) o sistema que processa o Seguro-Desemprego, operado pela Dataprev, consultado pela URA?
Recomendação: sim, os dois separados — quem roteia e quem guarda a decisão são papéis diferentes.
**Resposta:** sim.

**Q7 — Quem define as regras.** Incluir o Ministério do Trabalho e Emprego (MTE), gestor do programa, e a Caixa, agente pagador e operadora da URA, como atores separados? CODEFAT entra como Consultado/Informado, só na tabela.
Recomendação: sim — a divisão MTE × Caixa é a principal fonte de "não é comigo" na URA.
**Resposta:** sim.

**Q8 — Empresa terceirizada.** Registrar a empresa contratada que opera a central (call center) e/ou a tecnologia da URA como ator próprio, distinto da Caixa?
Recomendação: sim — executa o atendimento e responde ao contrato (SLA, metas).
**Resposta:** sim.

**Q9 — Controle e reclamações.** Incluir a Ouvidoria da Caixa / plataforma Fala.BR como ator de controle; TCU e CGU só como Informados na tabela?
Recomendação: sim — a ouvidoria é o único controle acionado dentro da jornada.
**Resposta:** sim.

**Q10 — Destinos do encaminhamento.** Incluir (a) posto do SINE / Superintendência Regional do Trabalho (presencial) e (b) app Carteira de Trabalho Digital / gov.br (digital)?
Recomendação: sim, os dois — são as pontas das setas de encaminhamento.
**Resposta:** sim (Q5–Q10 aceitas conforme recomendação).

## Rodada 3

**Q11 — Quem decide o transbordo para o humano.** A URA decide sozinha por regra fixa (ex.: 2 falhas de reconhecimento) ou o cidadão pede "falar com atendente"?
Recomendação: os dois existem, mas a meta de contenção é da Empresa terceirizada, que segura o transbordo para cumprir o SLA — seta "Terceirizada → URA: meta de contenção".
**Resposta:** sim.

**Q12 — Onde o cidadão desiste.** O principal ponto de desistência é a fila de espera pelo atendente humano N1? Entra no mapa como saída "Cidadão → desistência".
Recomendação: sim, com responsável pelo ponto: a terceirizada na operação, a Caixa na fiscalização do contrato.
**Resposta:** sim.

**Q13 — O "não é comigo" Caixa × MTE.** Quando o requerimento foi negado (decisão do MTE), a URA ou o atendente só informam a negativa e encaminham ao SINE ou ao gov.br, sem poder resolver?
Recomendação: sim — o canal é da Caixa, a decisão é do MTE; vira seta tracejada "Atendente ⇢ SINE: recurso" e linha de destaque no mapa.
**Resposta:** sim.

## Rodada 4

**Q14 — Como o cidadão se identifica.** A URA identifica o cidadão pelo CPF digitado ou falado e consulta o sistema da Dataprev, sem ator próprio de autenticação? Ou a conta gov.br vira ator separado?
Recomendação: só o CPF; a conta gov.br aparece apenas no canal digital (app Carteira de Trabalho Digital).
**Resposta:** "Preferimos para este projeto seguir com o CPF sem ator próprio. A conta gov.br é uma boa alternativa, mas somente para público com letramento digital."

**Q15 — Dados pessoais (LGPD).** Incluir o Encarregado de Dados (DPO) da Caixa como "Consultado", só na tabela, respondendo pelas gravações e pelo CPF tratado pela URA e pela terceirizada?
Recomendação: sim, só na tabela — coerente com a decisão da Q14 (CPF como única identificação).
**Resposta:** "Como são dados dos cidadãos, é extremamente importante seguir a LGPD. A Caixa é somente a operadora do produto, mas é corresponsável no tratamento dos dados, portanto incluir um DPO é bem relevante."

**Q16 — O ator mais crítico.** Se pudesse mudar um ator para melhorar a jornada, qual seria e por quê?
Recomendação: o motor de reconhecimento de fala e intenção — decide a rota de todas as ligações e não tem dono visível.
**Resposta:** "O ator mais crítico neste processo é o motor de reconhecimento de fala e intenção, pois ele tem grande relevância no processo, podendo impactar nos indicadores caso não seja eficiente, e está sem um responsável definido."

## Rodada 5

**Q17 — A lista de atores está completa.** Os 16 atores ficam como estão, sem incluir nem tirar nenhum?
Recomendação: sim — cobre linha de frente, IA/automação, retaguarda, normatizadores, fornecedor, controle, proteção de dados e canais de destino.
**Resposta:** "A lista de atores me parece o suficiente para o processo. Se incluirmos novos atores que não sejam relevantes ao processo, podemos burocratizá-lo, reduzindo a eficiência governamental na prestação do serviço."

**Q18 — Dar um responsável ao ator mais crítico.** O mapa deve propor um responsável para o motor de reconhecimento de fala e intenção, ou só registrar a lacuna?
Recomendação: propor — Caixa como dona das métricas de acerto; terceirizada responsável pela operação do motor.
**Resposta:** "Como solução para o motor de reconhecimento de fala, podemos incluir a Caixa como a dona das métricas de acerto do motor, por já ter know-how da operação de inúmeros produtos de governo e possuir uma grande equipe que pode atuar nestas definições. Após feitas, a terceirizada segue sendo a responsável pela operação do motor."

---

**Encerramento:** fronteira de decisões vazia após 5 rodadas (Q1–Q18). Mapa consolidado em `C_mapa_atores.md`, ainda a revisar contra `B_relatorio_assistente_v3.md` (decisão Q1).

---

## Revisão pós-v3 (2026-12-06)

> Nota de revisão, não é rodada nova do grill. Registra as mudanças no mapa
> feitas a pedido da aluna depois de `B_relatorio_assistente_v3.md`, como
> previsto na decisão Q1 (b): "seguir como rascunho e refazer com a v3".

1. **Canais (corrige Q2 e Q4).** O número 111 usado nas rodadas 1–2 não é o
   canal do Seguro-Desemprego. Os canais reais são a **URA da Caixa — 0800 726 0207**
   (Caixa Cidadão) e a **Central Alô Trabalho 158 (MTE)**. A **URA 111 da Caixa
   (Bolsa Família)** entra no mapa como canal de engano. Fonte: v3 §2.
2. **Motor de fala → menu DTMF (revisa Q6(a), Q16 e Q18).** A pesquisa não
   confirmou reconhecimento de fala; a URA da Caixa roteia por **menu DTMF por
   teclas**. O ator "motor de reconhecimento de fala e intenção" é substituído
   pela **Árvore de menus DTMF da URA**. As decisões da aluna continuam
   valendo para o novo ator: ele segue como **ator mais crítico** (Q16: grande
   relevância no processo, impacto nos indicadores, sem responsável definido)
   e a Caixa segue como **dona das métricas** (Q18). Fonte: v3 §5.
3. **Dataprev (refina Q6(b)).** O ator passa a se chamar **Sistema do
   Seguro-Desemprego (motor de regras, Dataprev)**: executa as regras do
   CODEFAT, mas quem responde pela decisão é o MTE. Fonte: v3 §2.
4. **Terceirização (revisa Q8, Q11 e Q18).** A **Empresa terceirizada das
   centrais** não foi confirmada por nenhum contrato público e fica marcada
   como **pendente** no mapa. Fonte: v3 §3.
5. **Identificação (refina Q14).** NIS/CPF são **digitados** no menu, não
   falados. A decisão da Q14 (sem ator próprio; gov.br só no canal digital)
   permanece. Fonte: v3 §5.
6. **Recurso.** Prazo de **120 dias** a partir da notificação, que pode ser só
   digital; análise em cerca de 30 dias. Fonte: v3 §4.
7. **Lista de atores (pondera Q17).** O mapa passa de 16 para 18 atores
   porque a pesquisa mostrou canais reais que faltavam (Central 158 e URA 111),
   não por inclusão de atores irrelevantes, preservando o critério da Q17 de
   não burocratizar o serviço.

8. **Lista final de atores do mapa (18), com os nomes exatos usados em `C_mapa_atores.md`:**
   1. Cidadão requerente
   2. URA da Caixa — 0800 726 0207
   3. Árvore de menus DTMF da URA
   4. Central Alô Trabalho 158 (MTE)
   5. Sistema do Seguro-Desemprego (motor de regras, Dataprev)
   6. Atendente humano N1
   7. Supervisor da central
   8. Empresa terceirizada das centrais (pendente)
   9. Caixa
   10. Ministério do Trabalho e Emprego (MTE)
   11. Ouvidoria Caixa / Fala.BR
   12. Posto SINE / Superintendência Regional do Trabalho
   13. App Carteira de Trabalho Digital / gov.br
   14. Empregador
   15. CODEFAT
   16. TCU / CGU
   17. Encarregado de Dados (DPO) da Caixa
   18. URA 111 da Caixa (Bolsa Família)
