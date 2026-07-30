## 📂 Workflows

### 1. `workflow-2-formulario-candidatura.json`
Recebe candidaturas via formulário (Nome, E-mail, Cargo Pretendido, Pretensão Salarial), envia e-mail automático de retorno e grava os dados na Data Table **Candidatos**.

**Principais nodes:**
- `On form submission` — formulário de entrada
- `Edit Fields` — padroniza os campos recebidos
- `Identificador De Cargo` — roteia por cargo (Programador / Back End / Front End)
- `Chamar para Entrevista` / `Desconsiderar` — envio de e-mails de retorno
- `Insert row` — grava o candidato na Data Table

### 2. `workflow-3-agente-agendamento.json`
Agente de IA (LangChain + Google Gemini) que identifica candidatos aptos, agenda entrevistas no Google Calendar, envia e-mail de confirmação e atualiza o status do candidato.

**Principais nodes:**
- `When chat message received` — trigger de chat
- `AI Agent` (Gemini + memória) — orquestra o processo
- **Tools do agente:**
  - `Resgatar Candidatos` — consulta a Data Table
  - `Marcar Entrevista` — cria evento no Google Calendar
  - `Enviar email Entrevista` — envia e-mail via Gmail
  - `Atualização Status Agendamento` — atualiza status na tabela

## 🔧 Integrações utilizadas
- Google Gemini (LLM)
- Google Calendar
- Gmail
- n8n Data Tables

## 🚀 Como importar no n8n
1. Acesse seu projeto no n8n (Cloud ou self-hosted)
2. Vá em **Workflows → Import from File**
3. Selecione o `.json` desejado dentro da pasta `workflows/`
4. Reconecte suas próprias credenciais (Gmail, Google Calendar, Gemini) — elas **não** são exportadas por segurança

## 🔐 Segurança e Privacidade
Os arquivos JSON contêm apenas **referências** de credenciais (IDs), nunca segredos ou tokens. Antes da publicação, os seguintes dados foram sanitizados:
- E-mail pessoal do calendário → substituído por `SEU_EMAIL_AQUI@gmail.com`
- `instanceId` da instância n8n → substituído por `INSTANCE_ID_REMOVIDO`
- Nome da empresa nos textos de e-mail → substituído por termo genérico

Ao importar estes workflows na sua própria instância, reconfigure:
1. As credenciais (Gmail, Google Calendar, Gemini)
2. O e-mail/calendário em `Marcar Entrevista`
3. O `dataTableId` para apontar para sua própria Data Table
4. Os textos dos e-mails com o nome da sua empresa/vaga

## 📜 Versionamento
Este projeto segue [Semantic Versioning](https://semver.org/lang/pt-BR/).
Veja o [CHANGELOG.md](./CHANGELOG.md) para o histórico de mudanças.

## 🛠️ Stack
- [n8n](https://n8n.io) — orquestração de workflows
- [LangChain](https://www.langchain.com/) (via n8n) — agente de IA
- Google Gemini — modelo de linguagem
