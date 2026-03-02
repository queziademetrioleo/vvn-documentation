# Banco de Dados — Google Firebase Firestore

**Projeto Firebase:** `ipnet-digital-efficiency-dev`

---

## Estrutura de Coleções

```
ipnet-digital-efficiency-dev (projeto)
│
├── clients/                          ← Coleção raiz de clientes
│   └── {clientId}/                   ← Documento do cliente (ID = número WhatsApp)
│       ├── [campos do cliente]
│       ├── chat_sessions/            ← Subcoleção de sessões
│       │   └── {sessionId}/          ← Documento de sessão
│       │       ├── [campos da sessão]
│       │       ├── conversations/    ← Subcoleção de mensagens
│       │       │   └── {messageId}   ← Documento de mensagem
│       │       ├── participants/     ← Subcoleção de participantes
│       │       │   └── {docId}       ← Documento de participante
│       │       └── identified_tasks/ ← Subcoleção de tarefas identificadas
│       │           └── {taskId}      ← Documento de tarefa
│       └── profiles/                 ← Subcoleção de perfil (lida pelo profile-agent)
│           └── {docId}
│
└── ccai_chat_mappings/               ← Coleção raiz de mapeamentos CCAI
    └── {docId}                       ← Mapeamento sessão ↔ CCAI chat
```

---

## Coleção: `clients`

**Caminho:** `/clients/{clientId}`

O `clientId` é o número de telefone WhatsApp do cliente (ex: `5521987496026`).

| Campo | Tipo | Descrição | Definido em |
|-------|------|-----------|-------------|
| `clientId` | string (inteiro) | Número WhatsApp do cliente | Registro inicial |
| `clientName` | string | Nome completo do cliente | Profile Agent |
| `clientEmail` | string | E-mail do cliente | Profile Agent |
| `firstContactReason` | string | Motivo do primeiro contato | Profile Agent |
| `activeChatSessionId` | string / null | ID da sessão ativa atual | Resolve Chat Session |
| `pipedriveId` | string / integer | ID do contato no Pipedrive | Update User Profile |
| `hasAlreadyEngagedFirstTimeAt` | string (datetime) | Timestamp do 1º envio de prospecção | Prospect Users |
| `hasAlreadyEngagedSecondTimeAt` | string (datetime) | Timestamp do 2º envio de prospecção | Prospect Users |

**Exemplo de documento:**
```json
{
  "clientId": "5521987496026",
  "clientName": "Guilherme",
  "clientEmail": "guilherme@empresa.com.br",
  "firstContactReason": "Configurar ramal VVN",
  "activeChatSessionId": "abc123sessionId",
  "pipedriveId": 42,
  "hasAlreadyEngagedFirstTimeAt": "2025-06-01 10:00:00",
  "hasAlreadyEngagedSecondTimeAt": "2025-06-02 10:00:00"
}
```

---

## Subcoleção: `clients/{clientId}/chat_sessions`

**Caminho:** `/clients/{clientId}/chat_sessions/{sessionId}`

| Campo | Tipo | Descrição | Definido em |
|-------|------|-----------|-------------|
| `clientId` | string | Referência ao clientId pai | Resolve Chat Session |
| `status` | string | `open` / `closed` | Resolve / Handle Session |
| `startedAt` | number (ms) | Timestamp de início | Resolve Chat Session |
| `lastActivityAt` | number (ms) | Última atividade do usuário | Resolve Chat Session |
| `sessionType` | string | Tipo da sessão | Resolve Chat Session |
| `closedAt` | number (ms) | Timestamp de encerramento | Handle Session |
| `nudge10SentAt` | number (ms) | Timestamp do envio do nudge | Handle Session |
| `summarizedAt` | number (ms) | Quando o resumo foi gerado | Summary Sessions |
| `rating` | string / number | Avaliação dada pelo usuário (1–5) | WhatsApp Trigger (Interactive) |
| `useful` | string / boolean | Se o atendimento foi útil | WhatsApp Trigger (Interactive) |
| `alreadyCalledAgentAt` | string (datetime) | Quando foi solicitado agente humano | Call Human Agent |
| `ccai_chat_id` | string | ID do chat no CCAI Platform | CCAI Handoff |
| `ccai_end_user_id` | string | ID do end user no CCAI Platform | CCAI Handoff |
| `handoff_status` | string | `active` | CCAI Handoff |
| `handoff_initiated_at` | string (ISO) | Timestamp de início do handoff | CCAI Handoff |

**Exemplo de documento:**
```json
{
  "clientId": "5521987496026",
  "status": "closed",
  "startedAt": 1748892000000,
  "lastActivityAt": 1748893200000,
  "closedAt": 1748895600000,
  "sessionType": "whatsapp",
  "nudge10SentAt": 1748894400000,
  "summarizedAt": 1748898000000,
  "rating": "4",
  "useful": "yes",
  "ccai_chat_id": null,
  "handoff_status": null
}
```

---

## Subcoleção: `clients/{clientId}/chat_sessions/{sessionId}/conversations`

**Caminho:** `/clients/{clientId}/chat_sessions/{sessionId}/conversations/{messageId}`

| Campo | Tipo | Descrição | Definido em |
|-------|------|-----------|-------------|
| `clientId` | string | Referência ao clientId | WhatsApp Trigger / Handle Session |
| `sessionId` | string | Referência à sessão | WhatsApp Trigger / Handle Session |
| `userType` | string | `user` / `assistant` | WhatsApp Trigger |
| `messageId` | string | ID único da mensagem (wamid ou gerado) | WhatsApp Trigger |
| `timestamp` | number (ms) | Epoch em milissegundos | WhatsApp Trigger |
| `type` | string | `text` / `image` / `audio` / `document` | Multimodal Parsing |
| `text` | string | Conteúdo textual da mensagem | WhatsApp Trigger / Multimodal |

**Exemplo de documento:**
```json
{
  "clientId": "5521987496026",
  "sessionId": "abc123sessionId",
  "userType": "user",
  "messageId": "wamid.HBgN...",
  "timestamp": 1748892050000,
  "type": "text",
  "text": "Olá, preciso configurar meu ramal"
}
```

---

## Subcoleção: `clients/{clientId}/chat_sessions/{sessionId}/participants`

**Caminho:** `.../participants/{docId}`

Gerada pelo **Summary Sessions** a partir do resumo da IA.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `name` | string | Nome do participante identificado pela IA |

---

## Subcoleção: `clients/{clientId}/chat_sessions/{sessionId}/identified_tasks`

**Caminho:** `.../identified_tasks/{taskId}`

Gerada pelo **Summary Sessions** — tarefas identificadas no contexto da conversa.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| *(campos do JSON gerado pela IA)* | variável | Estrutura livre conforme output do Summarizer Agent |

---

## Subcoleção: `clients/{clientId}/profiles`

**Caminho:** `/clients/{clientId}/profiles/{docId}`

Lida pelo `get-user-profile-info` (tool do Profile Agent).

| Campo | Tipo | Descrição |
|-------|------|-----------|
| *(campos de perfil)* | variável | Dados de perfil do cliente (espelha o documento pai) |

---

## Coleção: `ccai_chat_mappings`

**Caminho:** `/ccai_chat_mappings/{docId}`

Mapeamento entre sessões VVN e chats do CCAI Platform.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `sessionId` | string | ID da sessão no Firestore |
| `ccai_chat_id` | string | ID do chat na CCAI Platform |
| `ccai_end_user_id` | string | ID do end user na CCAI Platform |
| `handoff_status` | string | `active` |
| `handoff_initiated_at` | string (ISO) | Timestamp do início do handoff |
| `clientId` | string | clientId do cliente |
| `clientPhone` | string | Telefone sem formatação |
| `messageId` | string | ID da mensagem inicial enviada ao CCAI |

---

## Consultas Utilizadas nos Workflows

| Workflow | Tipo | Caminho | Filtro |
|----------|------|---------|--------|
| Manage Session | Query | `/clients` | `activeChatSessionId != null` |
| Summary Sessions | Query | `clients/{id}/chat_sessions` | `summarizedAt` não existe (sessões sem resumo) |
| Prospect Users | GetAll | `/clients` | — (todos os clientes) |
| Handle Session | Upsert | `/clients/{id}/chat_sessions/{id}` | por sessionId |
| Resolve Chat Session | Create/Upsert | `/clients/{id}/chat_sessions` | — |
| WhatsApp Trigger | Create | `conversations` | — |
| CCAI Handoff | Create | `/ccai_chat_mappings` | — |

---

## Diagrama ER Simplificado

```mermaid
erDiagram
    CLIENTS {
        string clientId PK
        string clientName
        string clientEmail
        string firstContactReason
        string activeChatSessionId FK
        int pipedriveId
        string hasAlreadyEngagedFirstTimeAt
        string hasAlreadyEngagedSecondTimeAt
    }

    CHAT_SESSIONS {
        string sessionId PK
        string clientId FK
        string status
        number startedAt
        number lastActivityAt
        string sessionType
        number closedAt
        number nudge10SentAt
        number summarizedAt
        string rating
        string useful
        string alreadyCalledAgentAt
        string ccai_chat_id
        string ccai_end_user_id
        string handoff_status
        string handoff_initiated_at
    }

    CONVERSATIONS {
        string messageId PK
        string sessionId FK
        string clientId FK
        string userType
        number timestamp
        string type
        string text
    }

    PARTICIPANTS {
        string docId PK
        string sessionId FK
        string name
    }

    IDENTIFIED_TASKS {
        string taskId PK
        string sessionId FK
    }

    CCAI_CHAT_MAPPINGS {
        string docId PK
        string sessionId FK
        string ccai_chat_id
        string ccai_end_user_id
        string handoff_status
        string clientId FK
    }

    CLIENTS ||--o{ CHAT_SESSIONS : "tem"
    CHAT_SESSIONS ||--o{ CONVERSATIONS : "contém"
    CHAT_SESSIONS ||--o{ PARTICIPANTS : "tem"
    CHAT_SESSIONS ||--o{ IDENTIFIED_TASKS : "tem"
    CHAT_SESSIONS ||--o| CCAI_CHAT_MAPPINGS : "mapeada em"
```
