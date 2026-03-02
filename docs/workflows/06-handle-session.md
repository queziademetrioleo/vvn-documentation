# Workflow 06 — Handle Session

**Nome no n8n:** `vvn-handle-session`
**Arquivo:** `vvn-handle-session.json`
**Tipo:** Sub-workflow (chamado pelo Manage Session e pelo Session Agent tool do vvn-agent)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Executa ações concretas sobre uma sessão existente com base na ação recebida:
- **`nudge`**: Envia mensagem "Ainda está aí?" ao cliente
- **`close`**: Encerra formalmente a sessão (fecha no Firestore, envia mensagem de encerramento, dispara avaliação)
- **Implicit (session-agent)**: Também chamado quando a Viviane usa a tool `session-agent` para encerrar a sessão a pedido do cliente

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n{clientId, sessionId, action}"] --> ENV["Set: Env\n{wppPhoneNumberId: 812914215235732}"]
    ENV --> SW["Switch: Switch Action\n(nudge | close | default)"]

    SW -- "nudge" --> ARE_YOU_MSG["Set: Are you here message\n'Oi, ainda está ai? Gostaria de ajuda em mais algo?'"]
    ARE_YOU_MSG --> SEND_NUDGE["WhatsApp: Send 'are you here' message"]
    SEND_NUDGE --> SET_MSG_SENT["Set: Set message sent\n{nudge10SentAt: now, sessionId}"]
    SET_MSG_SENT --> UPDATE_NUDGE["Firestore: Update message sent in session\nUpsert chat_sessions/{sessionId}\nnudge10SentAt = now"]
    UPDATE_NUDGE --> PREP_PAYLOAD["Code: Prepare payload\n(monta conversa do nudge para histórico)"]
    PREP_PAYLOAD --> CREATE_CONV["Firestore: Create Conversation Chat\n(salva mensagem do assistente no histórico)"]
    CREATE_CONV --> EDIT["Set: Edit Fields\n(output final)"]

    SW -- "close" --> END_MSG["Set: End session message\n'Estou finalizando nossa sessão'"]
    END_MSG --> SET_REMOVE_USER["Set: Set values for remove user session\n{clientId, activeChatSessionId: null}"]
    SET_REMOVE_USER --> UPDATE_CLIENT["Firestore: Update session in client info\nUpsert clients/{clientId}\nactiveChatSessionId = null"]
    UPDATE_CLIENT --> SET_REMOVE_SES["Set: Set values for remove session\n{status: closed, closedAt: now, sessionId}"]
    SET_REMOVE_SES --> UPDATE_SESSION["Firestore: Update session\nUpsert clients/{clientId}/chat_sessions/{id}"]
    SET_REMOVE_SES --> SEND_USEFUL["Execute: Send Usefull Session Message\n(envia avaliação interativa)"]
    UPDATE_SESSION --> SEND_END["WhatsApp: Send 'end session' message"]
    SEND_END --> PREP_PAYLOAD1["Code: Prepare payload1\n(salva mensagem de encerramento no histórico)"]
    PREP_PAYLOAD1 --> CREATE_CONV1["Firestore: Create Conversation Chat1"]
    CREATE_CONV1 --> EDIT
```

---

## Ações Suportadas

### Ação: `nudge`

Enviada pelo **Manage Session** quando o cliente está inativo por 10 minutos.

1. Prepara a mensagem: *"Oi, ainda está ai? Gostaria de ajuda em mais algo?"*
2. Envia via WhatsApp
3. Registra `nudge10SentAt = now` na sessão
4. Persiste a mensagem no histórico de conversas

### Ação: `close`

Enviada pelo **Manage Session** quando o cliente está inativo por 30 minutos, ou pelo **session-agent** quando o cliente confirma encerramento.

1. Prepara a mensagem de encerramento: *"Gostaria de informar que estou finalizando nossa sessão"*
2. Limpa `activeChatSessionId = null` no documento do cliente
3. Atualiza a sessão: `status = closed`, `closedAt = now`
4. Dispara o workflow de **avaliação de utilidade** (Send Usefull Session Message)
5. Envia a mensagem de encerramento via WhatsApp
6. Persiste a mensagem no histórico

---

## Operações Firestore

### Nudge
```
Coleção: clients/{clientId}/chat_sessions/{sessionId}
Operação: upsert
Campos: nudge10SentAt = {timestamp ms}
```

### Close — Limpar sessão do cliente
```
Coleção: clients/{clientId}
Operação: upsert
Campos: activeChatSessionId = null
```

### Close — Fechar sessão
```
Coleção: clients/{clientId}/chat_sessions/{sessionId}
Operação: upsert
Campos:
  status = "closed"
  closedAt = {timestamp ms}
  sessionId = {string}
```

### Salvar mensagem no histórico
```
Coleção: clients/{clientId}/chat_sessions/{sessionId}/conversations
Operação: create
Payload:
  clientId, sessionId, userType="assistant"
  messageId = "nudge-reply-{timestamp}"
  timestamp = {ms}
  type = "text"
  text = {mensagem enviada}
```

---

## Mensagens Enviadas

| Ação | Mensagem (pt-BR) |
|------|-----------------|
| nudge | *"Oi, ainda está ai? Gostaria de ajuda em mais algo?"* |
| close | *"Gostaria de informar que estou finalizando nossa sessão"* |

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `clientId` | string | Número WhatsApp do cliente |
| `sessionId` | string | ID da sessão a ser gerenciada |
| `action` | string | `nudge` / `close` |

---

## Phone Number ID Configurado

```
wppPhoneNumberId: 812914215235732
```
(configurado no node `Env` do workflow)

---

## Quem Chama Este Workflow

| Chamador | Contexto | Ação |
|----------|---------|------|
| `vvn-manage-session` | Inatividade detectada pelo scheduler | `nudge` ou `close` |
| `vvn-agent` (session-agent tool) | Cliente confirmou encerramento | `close` (implícito) |

---

## Posição na Arquitetura

```
vvn-manage-session
    └── Chama: vvn-handle-session
            ├── nudge → WhatsApp + Firestore (nudge10SentAt)
            └── close → Firestore (status=closed) + WhatsApp + [Send Useful Session]
```
