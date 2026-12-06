# Relatório v1 — Atores da jornada de atendimento telefônico ao Seguro-Desemprego (URA da Caixa)

> **Assistente 1:** Claude (Anthropic), via Claude Code, com busca na web.
> **Data:** 2026-12-06. **Prompt usado:** gerado a partir de `A_meta_prompt.md`
> (cópia em `apoio/prompt_pesquisa_gerado.md`).
> Convenção: **[confirmado]** = há fonte listada; **[inferência]** = dedução
> sem fonte direta; **[não verificado]** = hipótese que a busca não confirmou.

## (a) Resumo da jornada

O Seguro-Desemprego é um benefício do programa gerido pelo **Ministério do
Trabalho e Emprego (MTE)**, com pagamento feito pela **Caixa**. A habilitação é
**automatizada**: o sistema do seguro-desemprego verifica os requisitos a partir
das informações prestadas pelos empregadores (Resolução CODEFAT 957/2022, citada
pelo TCU) **[confirmado]**. Quando há impedimento, o sistema emite uma
notificação com o motivo da não concessão **[confirmado]**.

**Correção importante de premissa:** o meta-prompt e o rascunho do mapa citam o
canal **111**, mas a busca **não encontrou** o 111 associado ao seguro-desemprego.
Os canais telefônicos encontrados são:

- **0800 726 0207 — Caixa (Serviço de Atendimento ao Cidadão / "Caixa Cidadão")**:
  URA com menu eletrônico; o cidadão informa NIS e CPF e consulta status,
  pendências e pagamento **[confirmado]**.
- **158 — Central Alô Trabalho, do MTE**: canal oficial do ministério para
  orientação trabalhista e solicitação do benefício, com menu automatizado 24h
  e atendimento humano em horário comercial (horários divergem entre fontes)
  **[confirmado, com divergência]**.

Uma fonte secundária afirma que o atendimento trabalhista foi centralizado no 158
e que o 0800 da Caixa deixou de ser o canal principal **[confirmado em fonte
não oficial]**. Isso significa que a jornada tem **duas URAs de órgãos
diferentes**, o que reforça o problema do "não é comigo".

## (b) Tabela de atores

| Ator | Categoria | Tipo | Papel | Status |
|---|---|---|---|---|
| Cidadão requerente | Demandante | Humano | Liga, identifica-se por NIS/CPF, busca status | [confirmado] |
| URA Caixa (0800 726 0207) | Canal automatizado | Sistema | Menu eletrônico de status, pendências, pagamento | [confirmado] |
| Central Alô Trabalho (158) | Canal do MTE | Sistema + humanos | Orientação trabalhista e solicitação | [confirmado] |
| Motor de reconhecimento de fala e intenção | Automação / IA | IA | Rotearia a ligação pela fala | **[não verificado]** — só há material genérico de fornecedores |
| Sistema do Seguro-Desemprego | Retaguarda | Sistema | Habilitação automática e notificações | [confirmado] |
| Dataprev | Operador de TI | Organização | Processa os requerimentos junto à coordenação do MTE | [confirmado] |
| MTE (SPPT / coordenação do benefício) | Gestor | Organização | Gere o programa e decide a habilitação | [confirmado] |
| CODEFAT | Normatizador | Organização | Edita resoluções (ex.: 957/2022) | [confirmado] |
| Caixa | Agente pagador / operador de canal | Organização | Paga o benefício e mantém o 0800 | [confirmado] |
| Empresa terceirizada da central | Fornecedor | Organização | Operaria central e URA sob contrato | **[não verificado]** |
| Empregador | Indireto | Organização | Envia os dados usados na habilitação | [confirmado] |
| SINE / Superintendência Regional do Trabalho | Canal de destino | Organização | Recurso e correção de dados presencial | [confirmado] |
| App Carteira de Trabalho Digital / gov.br | Canal de destino | Sistema | Consulta, notificação do motivo e recurso | [confirmado] |
| Encarregado de dados (DPO) da Caixa | Proteção de dados | Humano | Ponto de contato entre Caixa, titulares e ANPD | [confirmado] |
| ANPD | Regulador | Organização | Fiscaliza a LGPD | [confirmado] |
| TCU | Controle externo | Organização | Auditou controles do programa (Acórdão 135/2024) | [confirmado] |
| Ouvidoria Caixa / Fala.BR / CGU | Controle | Organização | Reclamações | [inferência] — não buscado nesta versão |

## (c) Relações

- Empregador → Sistema do Seguro-Desemprego: envia dados da demissão.
- MTE → Dataprev: contrata e coordena o processamento.
- Sistema → Cidadão: notificação de concessão ou impedimento (app/gov.br).
- Cidadão → URA Caixa (0800) ou Central 158: consulta e orientação.
- Negativa → Cidadão → recurso pelo gov.br/app ou presencialmente no SINE.
- Caixa → Encarregado de dados → ANPD: canal de privacidade.
- TCU → MTE: auditoria dos controles do programa.

## (d) Pontos críticos

1. **Dois números, dois órgãos** (0800 Caixa × 158 MTE): o cidadão pode ligar
   para o canal errado — a Caixa paga, mas não decide a habilitação.
2. **Negativa automática:** como a decisão é do sistema do MTE, a URA da Caixa
   só pode informar; o recurso é feito no gov.br, no app ou no SINE.
3. **Correção de dados divergentes** exige comparecimento presencial (SINE ou
   Superintendência) segundo fonte secundária — ruim para quem não tem
   letramento digital.
4. **Controles fracos:** o TCU apontou indícios de pagamento de parcelas além
   do devido e possível fragilidade nos testes de verificação.

## (e) Lacunas e perguntas em aberto

- Qual é a URA de fato usada hoje: 0800 da Caixa, 158 do MTE ou ambas? O 111
  deve sair do escopo?
- Há reconhecimento de fala em alguma das URAs? Nenhuma fonte oficial encontrada.
- Quem opera as centrais (terceirização, SLA)? A busca não achou o contrato.
- Prazo do recurso: fontes secundárias divergem (120 dias × 2 anos).
- Horário do atendimento humano do 158 diverge entre fontes.

## (f) Fontes

- gov.br — Solicitar o Seguro-Desemprego: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
- gov.br — Cadastrar recurso relativo ao Seguro-Desemprego: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- gov.br — Buscar orientação trabalhista (158): https://www.gov.br/pt-br/servicos/buscar-orientacao-trabalhista
- Caixa — Seguro-Desemprego, perguntas frequentes: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
- Caixa — Privacidade (encarregado de dados): https://www.caixa.gov.br/privacidade/Paginas/default.aspx
- TCU — Auditoria abono salarial e seguro-desemprego (TC 008.443/2024-6): https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_
- Agência Gov — Canais de atendimento do MTE: https://agenciagov.ebc.com.br/noticias/202607/saiba-como-acessar-os-canais-de-atendimento-do-ministerio-do-trabalho-e-emprego
- Material da disciplina — Seguro-Desemprego / URA Caixa: https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf
- Cartilha jornada digital do seguro-desemprego (Gov. RS): https://estado.rs.gov.br/upload/arquivos/20122341-cartilha-jornada-digital-do-seguro-desemprego.pdf
- Fonte secundária sobre centralização no 158 (não oficial): https://cidesp.com.br/conteudo/0800-do-seguro-desemprego-como-falar-com-o-inss
