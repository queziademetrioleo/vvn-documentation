# Workflow 09 — Summary Sessions

**Nome no n8n:** `vvn-summary-sessions`
**Arquivo:** `vvn-summary-sessions.json`
**Tipo:** Workflow agendado (scheduler)
**Trigger:** `scheduleTrigger`

---

## Responsabilidade

Processa automaticamente as sessões encerradas que ainda não possuem resumo. Para cada sessão:
1. Busca todas as mensagens (conversations)
2. Usa Gemini para gerar um resumo estruturado (JSON)
3. Usa outro agente IA para classificar a sessão com tags
4. Persiste resumo, participantes e tarefas identificadas no Firestore
5. Cria uma atividade de acompanhamento no Pipedrive

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    CRON["⏰ Schedule Resume Trigger"] --> GET_SES["Firestore: Get all sessions\nwithout summary\n(query: !summarizedAt)"]
    GET_SES --> LOOP["SplitInBatches: Loop Over Sessions"]
    LOOP --> GET_CONV["Firestore: Get all conversations\nclients/{clientId}/chat_sessions/{sessionId}/conversations"]
    GET_CONV --> PREP_SUM["Code: Prepare summary payload\n(ordena por timestamp ASC)"]

    PREP_SUM --> SUMMARIZER["🤖 Summarizer AI Agent\n(Gemini 2.5 Flash)\nGera resumo JSON"]
    PREP_SUM --> OUT_OF_SCOPE["Google Sheets: OutOFScope Tags"]
    OUT_OF_SCOPE --> FAQ_TAGS["Google Sheets: FAQ Tags"]
    FAQ_TAGS --> CONTACT_TAGS["Google Sheets: Contact Tags"]
    CONTACT_TAGS --> AI_AGENT["🤖 AI Agent\n(Gemini 2.5 Flash)\nClassifica e gera tags"]

    SUMMARIZER --> PARSE_ANS["Code: Parse Answer\n(remove ```json, parseia JSON)"]
    AI_AGENT --> PARSE_TAGS["Code: Parse\n(remove ```json, parseia JSON)"]

    PARSE_ANS --> MERGE1["Merge: Merge1\n(une resumo + tags)"]
    PARSE_TAGS --> MERGE1

    MERGE1 --> PREP_FIELDS["Code: Prepare Fields\n(mescla summary + tags em um objeto)"]
    PREP_FIELDS --> CREATE_SUMMARY["Firestore: Create Chat Summary\nUpsert clients/{clientId}/chat_sessions/{sessionId}"]

    CREATE_SUMMARY --> GET_SUM_ID["Code: Get Summary ID\n(extrai clientId, sessionId, participants, tasks)"]

    GET_SUM_ID --> GET_PARTICIPANTS["SplitOut: Get Participants"]
    GET_SUM_ID --> GET_TASKS["SplitOut: Get Tasks"]

    GET_PARTICIPANTS --> CREATE_PARTICIPANTS["Firestore: Create Participants\ncreate clients/.../participants"]
    GET_TASKS --> CREATE_TASKS["Firestore: Create Identified Tasks\ncreate clients/.../identified_tasks"]

    CREATE_PARTICIPANTS --> MERGE["Merge"]
    CREATE_TASKS --> MERGE

    MERGE --> FETCH_CLIENT["Firestore: Fetch the client info\nGET clients/{clientId}"]
    FETCH_CLIENT --> PREP_NOTE["Code: Prepare note for pipedrive\n(gera HTML com resumo e tarefas)"]
    PREP_NOTE --> CREATE_ACT["Pipedrive: Create an activity\n(nota de acompanhamento)"]
    CREATE_ACT --> SET_SUM["Set: Set summarized\n{summarizedAt: now, sessionId}"]
    SET_SUM --> UPDATE_END["Firestore: Update ended session\nUpsert chat_sessions/{sessionId}\nsummarizedAt = now"]
    UPDATE_END --> LOOP
```

---

## Formato do Resumo (Output do Summarizer AI Agent)

O `Summarizer AI Agent` gera um JSON estruturado (retornado em bloco markdown):

```json
{
  "summary": "Resumo da conversa em linguagem natural",
  "participants": ["Nome do Cliente", "Viviane"],
  "identifiedTasks": [
    {
      "task": "Configurar ramal VoIP",
      "priority": "high",
      "assignedTo": "suporte técnico",
      "dueDate": "2025-06-15"
    }
  ],
  "tags": ["#configuração", "#ramal", "#vvn"]
}
```

---

## Sistema de Tags (`AI Agent` + Google Sheets)

O segundo agente busca tags de três planilhas:

| Planilha | Tipo de Tag |
|----------|------------|
| `OutOFScope Tags` | Tópicos fora do escopo do VVN |
| `FAQ Tags` | Categorias de perguntas frequentes |
| `Contact Tags` | Tipos de contato |

E classifica a sessão com as tags relevantes.

---

## Dados Persistidos no Firestore

### Resumo na sessão (`chat_sessions/{sessionId}`)
```json
{
  "summarizedAt": 1748900000000,
  "summary": "...",
  "tags": ["#configuração"],
  "identifiedTasks": [...]
}
```

### Participantes (`chat_sessions/{sessionId}/participants`)
```json
[
  { "name": "Guilherme" },
  { "name": "Viviane" }
]
```

### Tarefas identificadas (`chat_sessions/{sessionId}/identified_tasks`)
```json
[
  {
    "task": "Configurar ramal",
    "priority": "high",
    "assignedTo": "suporte"
  }
]
```

---

## Integração Pipedrive

```
Operação: Create an activity
Conteúdo: Nota HTML com:
  - Resumo da conversa
  - Tags identificadas
  - Tarefas a acompanhar
  - Dados do cliente (nome, e-mail)
```

---

## `Prepare summary payload`

```javascript
return [{
  sessionInfo: {
    sessionId: $input.first().json.sessionId,
  },
  conversations: $("Get all conversations").all()
    .map(({ json: c }) => ({ ...c }))
    .sort((a, b) => a.timestamp - b.timestamp)  // Ordena ASC
}];
```

---

## `Parse Answer` (Limpeza de Markdown)

```javascript
const cleaned = raw
  .replace(/```json\n?/, "")
  .replace(/```$/, "");
return JSON.parse(cleaned);
```

---

## Consulta Firestore (Sessões Sem Resumo)

```
Coleção: clients/{clientId}/chat_sessions  (via raiz)
Operação: query
Filtro: summarizedAt == null (ou campo não existe) AND status == "closed"
```

---

## Posição na Arquitetura

```
[⏰ Schedule Trigger]
    └── vvn-summary-sessions
            ├── Firestore: Lê conversas
            ├── Gemini: Gera resumo + classifica tags
            ├── Firestore: Salva resumo, participants, identified_tasks
            └── Pipedrive: Cria atividade de acompanhamento
```
