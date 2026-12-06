# Meta-prompt — Exercício 2.1

> Meta-prompt enviado ao **assistente 1** (com Deep Research ativado) para que
> ele **elabore o prompt** da pesquisa da Parte B. Este arquivo é o pedido,
> não a pesquisa.

---

## 1. Contexto

Sou aluna de pós-graduação em Transformação Digital e estou analisando um
serviço público concreto: o **Atendimento ao Seguro-Desemprego pela URA
(Unidade de Resposta Audível) da Caixa Econômica Federal, no canal telefônico
0800 726 0207 (Caixa Cidadão)**, considerando também a **Central Alô Trabalho
158**, do MTE. O programa é gerido pelo **Ministério do Trabalho e Emprego
(MTE)**; a **Caixa** atua como agente pagador e operadora do 0800 726 0207.

A jornada que me interessa começa quando o cidadão liga para o 0800 726 0207
(Caixa) ou para o 158 (MTE) e termina
quando ele obtém uma resposta: status do requerimento, orientação ou
encaminhamento para outro canal (posto do SINE / Superintendência Regional do
Trabalho, ou o app Carteira de Trabalho Digital / gov.br). Etapas anteriores
(demissão, dados enviados pelo empregador) e posteriores (pagamento) só me
interessam pelos atores que influenciam o atendimento.

O que já sei ou suspeito, e quero que a pesquisa confirme ou refute:

- a URA identifica o cidadão pelo CPF e consulta um sistema de retaguarda
  (possivelmente operado pela Dataprev);
- parte da URA usa reconhecimento de fala e classificação de intenção;
- a central de atendimento pode ser operada por empresa terceirizada, com
  metas contratuais (SLA) que influenciam o transbordo para atendentes humanos;
- quando o benefício é negado, a decisão é do MTE, e o canal da Caixa só
  consegue informar e encaminhar — o cidadão ouve "não é comigo";
- há tratamento de dados pessoais (CPF, gravações) sujeito à LGPD;
- boa parte do público da URA tem baixo letramento digital.

## 2. Objetivo

Quero **mapear todos os atores** dessa jornada — humanos, organizações,
sistemas e componentes de IA/automação — e o papel de cada um. A pesquisa
servirá de contexto para uma etapa posterior, em que um agente de IA vai me
entrevistar para decidir o mapa final de atores. Por isso preciso de um
material **rico, verificável e organizado**, não de um resumo genérico.

## 3. Tarefa para você

**Não faça a pesquisa ainda.** Elabore um **prompt** para um assistente de
deep research realizar essa pesquisa. O prompt que você escrever deve pedir:

1. Identificação de atores em todas as camadas: cidadão e linha de frente;
   automação e IA (URA, reconhecimento de fala, roteamento); sistemas de
   retaguarda; órgãos gestores e normatizadores (MTE, Caixa, CODEFAT);
   fornecedores e terceirizados; controle e ouvidoria (Ouvidoria da Caixa,
   Fala.BR, TCU, CGU); proteção de dados (encarregado/DPO); canais de destino.
2. Para cada ator: nome, categoria, tipo (humano, organização, sistema, IA),
   papel na jornada, em que momento entra e sai, e com quem se relaciona.
3. Os pontos críticos da jornada: transbordo para humano, filas e
   desistência, identificação do cidadão, negativa do benefício.
4. A separação explícita entre **fatos confirmados** e **inferências**.

## 4. Horizonte temporal

Priorizar informações de **2022 a 2026**. Normas e contratos mais antigos só
se ainda estiverem vigentes, sempre com a data indicada.

## 5. Formato de saída esperado

O prompt deve pedir uma resposta em seções: (a) resumo da jornada;
(b) **tabela de atores** com as colunas do item 3.2; (c) relações entre atores
(quem aciona, contrata, fiscaliza ou informa quem); (d) pontos críticos;
(e) lacunas e perguntas em aberto; (f) lista de fontes.

## 6. Critérios de fonte

O prompt deve exigir **fontes verificáveis com URL**: sites oficiais (gov.br,
MTE, Caixa, Dataprev), legislação e resoluções do CODEFAT, relatórios do TCU
e da CGU, portais de compras e contratos públicos e, com cautela, imprensa
reconhecida. Afirmações sem fonte devem ser marcadas como **não verificadas**.
Não aceitar fontes inventadas: se não encontrar, dizer que não encontrou.
