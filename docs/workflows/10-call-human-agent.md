# Workflow 10 — Call Human Agent

**Nome no n8n:** `vvn-call-human-agent`
**Arquivo:** `vvn-call-human-agent.json`
**ID n8n:** `NxnT2DhmXT6LxJiI`
**Tipo:** Sub-workflow (chamado como tool pelo vvn-agent)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Orquestra o handoff para um agente humano quando o cliente solicita ou demonstra necessidade. Suporta dois modos:
- **CCAI** (`mode=ccai`): Handoff para a plataforma Google CCAI (Contact Center AI)
- **Email** (outros modos): Envia e-mail para o agente humano com histórico HTML

Após o handoff, registra no Firestore que o agente foi chamado (`alreadyCalledAgentAt`), impedindo chamadas duplicadas.

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n{clientId, mode}"] --> FETCH["Firestore: Fetch the client info\nGET clients/{clientId}"]
    FETCH --> GET_CONV["Firestore: Get all conversations\nclients/{clientId}/chat_sessions/{activeChatSessionId}/conversations"]
    GET_CONV --> MODE_SW["Switch: Mode Switch\n(ccai vs email)"]

    MODE_SW -- "ccai" --> PREP_CCAI["Code: Prepare CCAI Data\n(monta payload com histórico formatado)"]
    PREP_CCAI --> CALL_HANDOFF["Execute: Call handoff-try\n(vvn-ccai-handoff)"]
    CALL_HANDOFF --> UPDATE_SES["Code: Update Session\n{sessionId, alreadyCalledAgentAt: now}"]
    UPDATE_SES --> UPDATE_FS["Firestore: Update Session About Agent Called\nUpsert clients/{clientId}/chat_sessions/{sessionId}\nalreadyCalledAgentAt = {datetime}"]

    MODE_SW -- "email" --> PREP_EMAIL["Code: Prepare summary payload\n(gera HTML do histórico)"]
    PREP_EMAIL --> SEND_EMAIL["Gmail: Send a message\n(envia histórico ao agente)"]
    SEND_EMAIL --> UPDATE_SES
```

---

## Payload CCAI (`Prepare CCAI Data`)

```javascript
const clientPhone = String(clientInfo.clientId.integerValue);
const clientName = clientInfo.clientName?.stringValue || 'WhatsApp User';
const clientEmail = clientInfo.clientEmail?.stringValue || `${clientPhone}@whatsapp.user`;
const sessionId = clientInfo.activeChatSessionId?.stringValue;

// Formata histórico
const conversationHistory = conversations
  .map(({ json: c }) => c)
  .sort((a, b) => a.timestamp - b.timestamp)
  .map(c => `[${c.userType === 'user' ? 'Cliente' : 'Viviane'}]: ${c.text}`)
  .join('\n');

return [{
  json: {
    clientId,
    clientPhone,
    clientName,
    clientEmail,
    sessionId,
    lastUserMessage,       // última mensagem do cliente
    conversationHistory,   // histórico completo
    ccaiBaseUrl: 'https://ipnet-7y11yk4.sae1.ccaiplatform.com'
  }
}];
```

---

## Payload Email (`Prepare summary payload`)

Gera HTML formatado com:
- Nome e e-mail do cliente
- Histórico completo da conversa (com bold/italic)
- Data/hora do handoff

```javascript
const mdToHtml = (text) => {
  // Converte *bold*, _italic_, ~strike~ → HTML
  // Substitui \n → <br>
};
```

---

## Registro de Handoff (`Update Session`)

```javascript
const formatter = new Intl.DateTimeFormat('sv-SE', {
  timeZone: 'America/Sao_Paulo',
  year: 'numeric', month: '2-digit', day: '2-digit',
  hour: '2-digit', minute: '2-digit', second: '2-digit',
  hour12: false
});
const dateFormatted = formatter.format(new Date());
// Ex: "2025-06-01 10:30:00"

return {
  sessionId: activeChatSessionId,
  alreadyCalledAgentAt: dateFormatted
};
```

---

## Operação Firestore (Registro)

```
Coleção: clients/{clientId}/chat_sessions/{sessionId}
Operação: upsert
Campos: alreadyCalledAgentAt = "2025-06-01 10:30:00"
```

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `clientId` | string | Número WhatsApp do cliente |
| `mode` | string | `ccai` (CCAI Platform) ou outro (email) |

---

## Controle de Chamada Única

A Viviane verifica no system prompt se `agentAlreadyCalled` existe antes de chamar esta tool:

```
call-human-agent: can only be called once.
Status: {{ $('Start').first().json.agentAlreadyCalled ?
  `Called at ${$('Start').first().json.agentAlreadyCalled}` :
  "not called yet" }}
```

---

## Dados Buscados do Firestore

O workflow busca os dados do cliente no caminho:
```
clients/{clientId}
  → fields.clientName.stringValue
  → fields.clientEmail.stringValue
  → fields.activeChatSessionId.stringValue
  → fields.clientId.integerValue
```

E as conversas em:
```
clients/{clientId}/chat_sessions/{activeChatSessionId}/conversations
```

---

## Posição na Arquitetura

```
vvn-agent (tool: call-human-agent)
    └── vvn-call-human-agent
            ├── Mode: ccai → vvn-ccai-handoff → CCAI Platform API
            └── Mode: email → Gmail → agente humano
                    └── Ambos → Firestore: alreadyCalledAgentAt
```
