# Recrutamento Itaú — Automação n8n

Projeto de automação do processo de recrutamento, construído no n8n, composto por dois workflows que trabalham em conjunto.

## Arquitetura

```
[Candidato preenche formulário]
            ↓
  Workflow 2 — Formulário de Candidatura
            ↓
   Grava dados na Data Table "Candidatos"
            ↓
  Workflow 3 — Agente de Agendamento (IA)
            ↓
  Agenda entrevista + envia e-mail + atualiza status
```

## Workflows

### `workflow-2-formulario-candidatura.json`
Recebe candidaturas via formulário (Nome, E-mail, Cargo Pretendido, Pretensão Salarial), envia e-mail automático de retorno ao candidato e grava os dados na Data Table **Candidatos**.

**Nodes principais:**
- `On form submission` — formulário de entrada
- `Edit Fields` — padroniza os campos
- `Identificador De Cargo` — roteia por cargo (Programador / Back End / Front End)
- `Chamar para Entrevista` / `Desconsiderar` — e-mails de retorno
- `Insert row` — grava o candidato na tabela

### `workflow-3-agente-agendamento.json`
Agente de IA (LangChain + Google Gemini) responsável por identificar candidatos aptos, agendar entrevistas no Google Calendar, enviar e-mail de confirmação e atualizar o status do candidato.

**Nodes principais:**
- `When chat message received` — trigger de chat
- `AI Agent` (Gemini + memória) — orquestra o processo
- **Tools do agente:**
  - `Resgatar Candidatos` — lê a Data Table
  - `Marcar Entrevista` — cria evento no Google Calendar
  - `Enviar email Entrevista` — envia e-mail via Gmail
  - `Atualização Status Agendamento` — atualiza status na tabela

## Integrações utilizadas
- Google Gemini (LLM)
- Google Calendar
- Gmail
- n8n Data Tables

## Como importar no n8n
1. Acesse seu projeto no n8n Cloud (ou instância self-hosted)
2. Vá em **Workflows → Import from File**
3. Selecione o `.json` desejado dentro da pasta `workflows/`
4. Reconecte as credenciais (Gmail, Google Calendar, Gemini) — elas **não** são exportadas por segurança

## ⚠️ Segurança
Os arquivos JSON contêm apenas **referências** de credenciais (IDs), nunca segredos ou tokens. Antes de publicar, os seguintes dados foram sanitizados/removidos:
- E-mail pessoal do calendário → substituído por `SEU_EMAIL_AQUI@gmail.com`
- `instanceId` da instância n8n → substituído por `INSTANCE_ID_REMOVIDO`

Ao importar estes workflows na sua própria instância, reconfigure:
1. As credenciais (Gmail, Google Calendar, Gemini)
2. O e-mail/calendário em `Marcar Entrevista`
3. O `dataTableId` para apontar para a sua própria Data Table "Candidatos"

## Versionamento
Este projeto segue [Semantic Versioning](https://semver.org/lang/pt-BR/).
Veja o [CHANGELOG.md](./CHANGELOG.md) para o histórico de mudanças.
