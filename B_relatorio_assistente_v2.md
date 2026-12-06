# Relatório v2 — Atores da jornada de atendimento telefônico ao Seguro-Desemprego

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06. **Base:** `B_relatorio_assistente_v1.md` revisado a
> partir de `B_relatorio_auditoria_v1.md` (auditor: Gemini).
> Convenção: **[confirmado]** = fonte listada na seção 7; **[inferência]** =
> dedução sem fonte direta; **[pendente]** = ponto em aberto declarado.

## 1. Tratamento de cada falha da auditoria v1

Para cada achado escolhi: **(a) corrigir**, **(b) defender com argumento e
evidência** ou **(c) marcar como pendente**.

| Achado | Severidade | Tratamento | Onde está |
|---|---|---|---|
| Papel da Dataprev subdimensionado | P0.1 | **(a) corrigido**, com uma ressalva defendida (b) | Seção 3 |
| Canal 111 descartado sem análise | P0.2 | **(a) corrigido** | Seção 2 |
| Motor de fala e terceirização "não verificados" sem análise de risco | P1.1 | **(a) corrigido** na análise de risco; **(b) defendido** quanto aos nomes de fornecedores | Seção 4 |
| LGPD/DPO isolados da jornada | P1.2 | **(a) corrigido** | Seção 5 |
| Prazos e horários não consolidados | P2.1 | **(c) pendente**, com norma indicada | Seção 6 |
| Taxonomia de atores heterogênea | P2.2 | **(a) corrigido** | Seção 6 |

## 2. Canais telefônicos: 111, 0800 726 0207 e 158 (P0.2)

A v1 afirmou que o 111 "não foi encontrado associado ao seguro-desemprego" e
parou aí. A auditoria tem razão: o 111 **existe e é da Caixa**, e isso importa
para a jornada.

- **111 — Caixa, Bolsa Família.** A página de perguntas frequentes do Bolsa
  Família na Caixa lista o 111, com menu por teclas (ex.: tecle 1 e depois 3
  para consultar pagamento) e identificação por NIS ou CPF **[confirmado]**.
  Não encontrei fonte oficial que inclua o seguro-desemprego no 111.
- **0800 726 0207 — Caixa Cidadão.** Listado pela Caixa entre os canais do
  seguro-desemprego, para status, pendências e pagamento; o cidadão escolhe
  opções na gravação e informa NIS e CPF **[confirmado]**.
- **158 — Central Alô Trabalho, MTE.** Canal oficial do ministério para
  orientação trabalhista e para solicitar o benefício; registrou cerca de
  1,7 milhão de atendimentos no 1º semestre de 2025 **[confirmado]**.

**Impacto na jornada [inferência]:** são **três números de dois órgãos**. Um
trabalhador que já recebeu Bolsa Família tende a ligar para o 111, o número da
Caixa que ele conhece, e não ouvirá nada sobre o seguro-desemprego. Mesmo
acertando a Caixa (0800), ele só obtém status e pagamento: a orientação sobre
a habilitação é do 158. Essa fragmentação é a versão telefônica do
"não é comigo" Caixa × MTE.

## 3. Dataprev como executora do motor de regras (P0.1)

**Correção (a).** A v1 tratou a Dataprev como "operador de TI" genérico. As
fontes mostram mais que isso:

- A habilitação é **automática**: os requisitos são aferidos pelo sistema do
  seguro-desemprego a partir das informações prestadas pelos empregadores
  (portaria do MTE e Resolução CODEFAT 957/2022) **[confirmado]**.
- Os dados vêm do **eSocial**, cujos eventos são incorporados ao **CNIS**; o
  TCU auditou justamente a consistência desses dados, e uma auditoria anterior
  apontou falhas na governança do contrato com a Dataprev e fragilidade nos
  testes de verificação **[confirmado]**.
- Falhas de duplicidade no CNIS ligadas ao eSocial, cuja correção cabe à
  Dataprev junto com o INSS, podem afetar a concessão automática **[confirmado
  em fonte secundária]**.

Portanto, a Dataprev é a **executora do motor de regras** que cruza eSocial e
CNIS e produz o resultado (parcelas emitidas ou notificação de impedimento).
Na tabela, ela passa de "Operador de TI" para **"Executora do motor de regras
de habilitação"**.

**Ressalva defendida (b).** A auditoria diz que a Dataprev "concede ou rejeita
o benefício". Mantenho a distinção: a Dataprev **executa** regras que **não são
dela**. Quem define as regras é o CODEFAT, quem gere o programa e responde pela
decisão é o MTE, e a revisão em caso de inconsistência é um direito garantido
pela própria Resolução CODEFAT 957/2022 **[confirmado]**. Atribuir a decisão à
Dataprev apagaria quem tem responsabilidade legal.

**Relação nova:** URA Caixa (0800) e Central 158 → consultam a base do
seguro-desemprego mantida pela Dataprev → devolvem status ao cidadão
**[inferência]**: as fontes confirmam a consulta por NIS/CPF, não a
arquitetura de integração.

## 4. Motor de fala e terceirização: riscos (P1.1)

**Correção (a) — análise de risco.** Mesmo sem confirmar a tecnologia, os
riscos podem ser mapeados:

1. **Achado novo:** as fontes descrevem as URAs da Caixa (111 e 0800) com
   **menus por teclas** e digitação de NIS/CPF **[confirmado]**. Não há fonte
   oficial de reconhecimento de fala nesses canais. Logo, o "motor de
   reconhecimento de fala e intenção" pode **não existir hoje**: o roteamento
   pode ser uma árvore de menus. Isso muda o ator mais crítico do mapa.
2. **Se** houver reconhecimento de fala: risco de erro com sotaques regionais,
   ruído e fala de pessoas idosas ou com baixa escolaridade, gerando
   transbordo, repetição e desistência **[inferência]**.
3. **Se** for menu por teclas: risco de exclusão de quem não entende a árvore
   de opções ou não tem o NIS à mão **[inferência]**.
4. Em ambos os casos, quem define as métricas de acerto do roteamento não
   aparece em nenhuma fonte **[pendente]**.

**Defesa (b) — nomes de fornecedores.** A auditoria cita empresas de *contact
center* e de IA de voz como prováveis operadoras. Não incluo esses nomes:
nenhuma das buscas encontrou contrato da Caixa ou do MTE que os ligue ao 0800
ou ao 158. Citar empresas sem contrato público seria uma atribuição sem fonte,
o mesmo tipo de falha que a auditoria pede para evitar. A terceirização
continua **[pendente]**, com caminho de verificação: portal de licitações da
Caixa e contratos do MTE (UASG 400045).

## 5. LGPD e o encarregado de dados nos pontos de coleta (P1.2)

**Correção (a).** Os dados tratados na jornada, por ponto de coleta:

| Ponto | Dado | Enquadramento LGPD |
|---|---|---|
| Menu da URA (0800, 111) | NIS e CPF digitados | Dado pessoal **[confirmado]** |
| Consulta à base do seguro-desemprego | Vínculo, demissão, situação do benefício | Dado pessoal, com compartilhamento entre Caixa, MTE e Dataprev **[inferência]** |
| Gravação de chamadas com atendente | Voz | Dado pessoal; vira **dado sensível (biométrico, art. 5º, II)** se a voz for usada para identificar a pessoa, aplicando-se o art. 11 **[confirmado quanto à lei; uso de biometria de voz não verificado]** |

- A Caixa tem **encarregado de dados**, que é o ponto de contato entre a
  instituição, os titulares e a ANPD **[confirmado]**.
- A ANPD discutiu biometria em tomada de subsídios (Nota Técnica 23/2025)
  **[confirmado]**; não encontrei conclusão específica sobre voz.
- **Implicação para o mapa [inferência]:** o encarregado deixa de ser só uma
  linha isolada na tabela e passa a responder pelos pontos acima. Se algum
  canal adotar reconhecimento de voz para autenticação, o encarregado precisa
  ser consultado **antes** da adoção.

## 6. Taxonomia e pontos pendentes (P2)

**Taxonomia corrigida (a).** Cada ator recebe um único nível: **Pessoa**
(cidadão, atendente, supervisor, encarregado); **Organização** (MTE, Caixa,
Dataprev, CODEFAT, TCU, CGU, ANPD, terceirizada); **Sistema** (base do
seguro-desemprego, eSocial/CNIS, motor de roteamento); **Canal** (0800, 111,
158, app Carteira de Trabalho Digital/gov.br, SINE presencial). O app e o SINE
deixam de ser "atores" genéricos e passam a ser **canais** operados por
organizações.

**Pendentes (c):**

- **Prazo do recurso:** fontes secundárias divergem (120 dias × 2 anos). A
  norma de referência é a Resolução CODEFAT 957/2022; o recurso é feito pelo
  gov.br, pelo app ou no SINE **[confirmado quanto aos canais]**.
- **Horário humano do 158:** fontes divergem (segunda a sexta × segunda a
  sábado, 7h–19h); a página de serviço do gov.br é a referência.

## 7. Fontes verificadas

- Caixa — Bolsa Família, perguntas frequentes (canal 111): https://www.caixa.gov.br/programas-sociais/bolsa-familia/perguntas-frequentes/Paginas/default.aspx
- Caixa — Seguro-Desemprego, perguntas frequentes (0800 726 0207): https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- gov.br — Buscar orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Contábeis — Alô Trabalho bate 1,7 mi de atendimentos: https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/
- gov.br — Solicitar o Seguro-Desemprego: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
- gov.br — Cadastrar recurso relativo ao Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- Resolução CODEFAT nº 957/2022: https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm
- TCU — Auditoria abono salarial e seguro-desemprego (TC 008.443/2024-6): https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_
- Câmara — Aviso 50/2024 do TCU (governança do contrato com a Dataprev): https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu
- Jornal Contábil — Falha de duplicidade no CNIS/eSocial: https://jornalcontabil.com.br/noticia/esocial-falha-na-duplicidade-do-cnis-permanece-sem-correcao/
- LGPD (Lei 13.709/2018), texto atualizado: https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.docx
- ANPD — Nota Técnica nº 23/2025 (dados biométricos): https://www.gov.br/anpd/pt-br/acesso-a-informacao/participacao-social/outras-acoes/ts-01-2025/nota-tecnica-no-23-2025-con1-cgn-anpd.pdf
- Caixa — Privacidade (encarregado de dados): https://www.caixa.gov.br/privacidade/Paginas/default.aspx
- Caixa — Licitações: https://www.caixa.gov.br/licitacoes/Paginas/default.aspx
