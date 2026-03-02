# Workflow 11 — CCAI Handoff

**Nome no n8n:** `vvn-ccai-handoff`
**Arquivo:** `vvn-ccai-handoff.json`
**Tipo:** Sub-workflow (chamado pelo vvn-call-human-agent)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Gerencia a integração com a **Google CCAI Platform** para handoff de atendimento humano. Suporta dois cenários:
1. **Novo handoff**: Cria end user, cria chat, envia primeira mensagem
2. **Handoff existente**: Envia mensagem em chat já ativo

Também lida com o caso de menu fechado (fora do horário de atendimento).

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n{clientId, clientPhone, clientName,\nclientEmail, sessionId, lastUserMessage,\nconversationHistory, ccaiBaseUrl}"]
    START --> HAS_CCAI["Switch: Has CCAI Session?\n(ccai_chat_id existe na sessão?)"]

    HAS_CCAI -- "novo handoff\n(sem ccai_chat_id)" --> PREP_NEW["Code: Prepare New Handoff Data\n(normaliza dados do cliente)"]
    HAS_CCAI -- "handoff existente\n(ccai_chat_id presente)" --> PREP_EXISTING["Code: Prepare Existing Handoff\n{ccaiChatId, sessionId}"]

    PREP_NEW --> CREATE_USER["HTTP POST: Create/Get End User\n/apps/api/v1/end_users\n{phone, name, email}"]
    CREATE_USER --> EXTRACT_USER["Code: Extract End User ID\n{endUserId, endUserIdentifier}"]
    EXTRACT_USER --> CREATE_CHAT["HTTP POST: Create CCAI Chat\n/apps/api/v1/chats\n{endUserId, metadata}"]

    CREATE_CHAT -- "menu aberto" --> SEND_WPP_START["WhatsApp: Send WPP Handoff Started\n(avisa cliente que handoff iniciou)"]
    CREATE_CHAT -- "menu fechado\n(fora do horário)" --> SEND_WPP_CLOSED["WhatsApp: Send WPP Menu Closed\n(avisa cliente sobre horário)"]

    SEND_WPP_START --> PREP_MSG_NEW["Code: Prepare Send Message (New)\n{ccaiChatId, endUserId, lastUserMessage}"]
    PREP_MSG_NEW --> SEND_MSG_NEW["HTTP POST: Send Message (New Chat)\n/apps/api/v1/chats/{chatId}/message"]
    SEND_MSG_NEW --> PREP_FS["Code: Prepare Firestore Update\n{sessionId, ccai_chat_id, ccai_end_user_id,\nhandoff_status, handoff_initiated_at}"]
    PREP_FS --> UPDATE_SESSION["Firestore: Update Session Handoff\nUpsert clients/{clientPhone}/chat_sessions/{sessionId}"]
    UPDATE_SESSION --> CREATE_MAPPING["Firestore: Create Chat Mapping\nCreate ccai_chat_mappings"]
    CREATE_MAPPING --> RESULT_NEW["Code: Result (New Handoff)\n{success: true, ccai_chat_id, ...}"]

    PREP_EXISTING --> SEND_MSG_EX["HTTP POST: Send Message (Existing Chat)\n/apps/api/v1/chats/{ccaiChatId}/message"]
    SEND_MSG_EX --> RESULT_EX["Code: Result (Existing Handoff)\n{success: true, ...}"]

    SEND_WPP_CLOSED --> RESULT_CLOSED["Code: Result (Menu Closed)\n{success: false, error: 'menu_closed'}"]
```

---

## Endpoints CCAI Platform

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/apps/api/v1/end_users` | POST | Cria ou recupera usuário final |
| `/apps/api/v1/chats` | POST | Cria novo chat CCAI |
| `/apps/api/v1/chats/{chatId}/message` | POST | Envia mensagem ao chat |

**Base URL:** `https://ipnet-7y11yk4.sae1.ccaiplatform.com`

---

## Payload: Criar End User
```json
{
  "phone": "5521987496026",
  "name": "Guilherme",
  "email": "guilherme@empresa.com.br"
}
```

**Resposta:**
```json
{
  "id": "enduser_abc123",
  "identifier": "5521987496026",
  "email": "guilherme@empresa.com.br"
}
```

---

## Payload: Criar Chat
```json
{
  "end_user_id": "enduser_abc123",
  "metadata": {
    "sessionId": "abc123sessionId",
    "source": "whatsapp"
  }
}
```

**Resposta:**
```json
{
  "id": "chat_xyz789"
}
```

Obs: Se o menu estiver fechado, a resposta indica `menu_closed` e o cliente é notificado via WhatsApp.

---

## Payload: Enviar Mensagem
```json
{
  "message": "Olá, estou em dúvida sobre...",
  "end_user_id": "enduser_abc123"
}
```

---

## Persistência no Firestore

### Sessão atualizada
```
Coleção: clients/{clientPhone}/chat_sessions/{sessionId}
Operação: upsert
Campos:
  ccai_chat_id: "chat_xyz789"
  ccai_end_user_id: "enduser_abc123"
  handoff_status: "active"
  handoff_initiated_at: "2025-06-01T10:30:00.000Z"
```

### Mapeamento criado
```
Coleção: ccai_chat_mappings
Operação: create
Campos:
  sessionId: "abc123sessionId"
  ccai_chat_id: "chat_xyz789"
  ccai_end_user_id: "enduser_abc123"
  handoff_status: "active"
  handoff_initiated_at: "2025-06-01T10:30:00.000Z"
  clientId: "5521987496026"
  clientPhone: "5521987496026"
  messageId: "msg_abc"
```

---

## Mensagens WhatsApp

| Situação | Mensagem |
|----------|---------|
| Handoff iniciado com sucesso | Notificação de que foi conectado ao atendente |
| Menu fechado (fora do horário) | Informação sobre horário de atendimento |

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `clientId` | string | Número WhatsApp (para lookup) |
| `clientPhone` | string | Telefone limpo (apenas números) |
| `clientName` | string | Nome do cliente |
| `clientEmail` | string | E-mail do cliente |
| `sessionId` | string | ID da sessão |
| `lastUserMessage` | string | Última mensagem do cliente |
| `conversationHistory` | string | Histórico formatado |
| `ccai_chat_id` | string / null | ID de chat existente (se já houve handoff) |

---

## Outputs

### Novo handoff
```json
{
  "success": true,
  "isNewHandoff": true,
  "ccai_chat_id": "chat_xyz789",
  "ccai_end_user_id": "enduser_abc123",
  "handoff_status": "active",
  "sessionId": "abc123sessionId",
  "message": "New handoff created, message sent, mapping created, and session updated successfully"
}
```

### Handoff existente
```json
{
  "success": true,
  "isNewHandoff": false,
  "ccai_chat_id": "chat_xyz789",
  "sessionId": "abc123sessionId"
}
```

### Menu fechado
```json
{
  "success": false,
  "error": "menu_closed",
  "message": "CCAI menu is closed. User was notified via WhatsApp."
}
```

---

## Posição na Arquitetura

```
vvn-call-human-agent
    └── Chama: vvn-ccai-handoff
            ├── CCAI Platform API: create end_user + create chat + send message
            ├── Firestore: Update session handoff data
            └── Firestore: Create ccai_chat_mappings
```
