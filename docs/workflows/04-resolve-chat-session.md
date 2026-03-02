# Workflow 04 — Resolve Chat Session

**Nome no n8n:** `vvn-resolve-chat-session`
**Arquivo:** `vvn-resolve-chat-session.json`
**Tipo:** Sub-workflow (chamado via Execute Workflow)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Garante que cada interação tenha uma **sessão válida e ativa** no Firestore. Decide automaticamente se deve **criar uma nova sessão** ou **atualizar a sessão existente** (`lastActivityAt`).

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start"] --> CHECK["Code: Check Session\nAnalisa activeChatSessionId"]

    CHECK --> SW["Switch\n(create_session vs update_session)"]

    SW -- "create_session\n(activeChatSessionId = null/empty)" --> PREP["Code: Prepare session payload\n{clientId, status: 'open', startedAt, lastActivityAt, sessionType}"]
    SW -- "update_session\n(sessionId existente)" --> SET_ACTIVITY["Code: Set activity\n{sessionId, lastActivityAt: now, sessionType}"]

    PREP --> REG_NEW["Firestore: Register new session\nPOST clients/{clientId}/chat_sessions"]
    REG_NEW --> SET_ACTIVE["Set: Set active session\n{activeChatSessionId: newId, clientId}"]
    SET_ACTIVE --> UPDATE_ACTIVE["Firestore: Update active session\nUpsert clients/{clientId}\nativeChatSessionId = newId"]
    UPDATE_ACTIVE --> OUTPUT["Firestore: Output Chat Session\nGET clients/{clientId}/chat_sessions/{id}"]

    SET_ACTIVITY --> UPDATE_CURRENT["Firestore: Update current session\nUpsert clients/{clientId}/chat_sessions/{sessionId}\nlastActivityAt = now"]
    UPDATE_CURRENT --> OUTPUT
```

---

## Lógica de Decisão (`Check Session`)

```javascript
const { activeChatSessionId } = $input.first().json;
const isBotInteraction = Boolean($("Start").first().json.isBotInteraction);

// Normaliza a existência do ID
const hasActiveSession =
  typeof activeChatSessionId === "string"
    ? activeChatSessionId.trim() !== "" &&
      activeChatSessionId.toLowerCase() !== "null" &&
      activeChatSessionId.toLowerCase() !== "undefined"
    : !!activeChatSessionId;

// Retorna: "create_session" ou "update_session"
return {
  action: hasActiveSession ? "update_session" : "create_session",
  sessionType: isBotInteraction ? "bot" : "whatsapp"
};
```

---

## Dados das Operações Firestore

### Criar nova sessão
```
Coleção: clients/{clientId}/chat_sessions
Operação: create
Payload:
  clientId: {string}
  status: "open"
  startedAt: {timestamp ms}
  lastActivityAt: {timestamp ms}
  sessionType: {string}
```

### Atualizar sessão existente
```
Coleção: clients/{clientId}/chat_sessions/{sessionId}
Operação: upsert
Payload:
  sessionId: {string}
  lastActivityAt: {timestamp ms}
  sessionType: {string}
```

### Atualizar cliente com sessão ativa
```
Coleção: clients/{clientId}
Operação: upsert
Payload:
  activeChatSessionId: {string}
  clientId: {string}
```

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `clientId` | string | Número WhatsApp do cliente |
| `activeChatSessionId` | string / null | ID da sessão ativa (do documento do cliente) |
| `isBotInteraction` | boolean | Se a interação foi iniciada por bot (prospecção) |

---

## Output

Retorna o documento completo da sessão do Firestore:
```json
{
  "found": {
    "id": "abc123sessionId",
    "fields": {
      "clientId": { "stringValue": "5521987496026" },
      "status": { "stringValue": "open" },
      "startedAt": { "integerValue": "1748892000000" },
      "lastActivityAt": { "integerValue": "1748892050000" },
      "sessionType": { "stringValue": "whatsapp" }
    }
  }
}
```

---

## Quem Chama Este Workflow

| Chamador | Contexto |
|----------|---------|
| `vnn_whatsapp-trigger` | Toda nova mensagem recebida |
| `vvn-wpp-prospect-users` | Envio de mensagem de prospecção |

---

## Posição na Arquitetura

```
vnn_whatsapp-trigger
    └── Chama: vvn-resolve-chat-session
            ├── Se nova sessão: Cria em Firestore + atualiza activeChatSessionId no cliente
            └── Se sessão ativa: Atualiza lastActivityAt
                    └── Retorna sessionId para o trigger → vvn-agent
```
