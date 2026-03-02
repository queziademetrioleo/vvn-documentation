# Workflow 13 — Prospect Users (Prospecção Ativa)

**Nome no n8n:** `vvn-wpp-prospect-users-copy`
**Arquivo:** `vvn-wpp-prospect-users-copy.json`
**Tipo:** Workflow agendado (scheduler)
**Trigger:** `scheduleTrigger` — diariamente às 10h BRT

---

## Responsabilidade

Realiza a **prospecção ativa de novos clientes** via WhatsApp. Diariamente às 10h (horário de Brasília):
1. Carrega lista de prospects do Google Sheets e clientes existentes do Firestore
2. Normaliza os dados e deduplica
3. Para cada prospect, calcula o status de engajamento
4. Envia a mensagem template correta (1ª ou 2ª tentativa) se ainda não convertido
5. Salva a conversa no Firestore e cria/atualiza o cliente no Pipedrive

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    CRON["⏰ Trigger: Daily 10am BRT"] --> SHEETS["📊 Fetch Prospects (Google Sheets)"]
    CRON --> FS_ALL["🔥 Fetch Clients (Firestore)\ngetAll clients"]

    SHEETS --> NORMALIZE["🔄 Normalize Data\n(deduplica, padroniza campos)"]
    FS_ALL --> NORMALIZE

    NORMALIZE --> LOOP["🔁 Loop: Process Each Prospect"]
    LOOP --> CREATE_CLIENT["👤 Create/Fetch Client\n(sub-workflow: cria se não existe)"]
    CREATE_CLIENT --> SYNC_PD["💼 Sync Pipedrive CRM\n(cria/atualiza contato)"]
    SYNC_PD --> FETCH_HIST["📋 Fetch Client History\nGET clients/{clientId}"]
    FETCH_HIST --> CHECK_SES["💬 Check Active Sessions\ngetAll clients/{clientId}/chat_sessions"]
    CHECK_SES --> CALC["🧠 Calculate Engagement Status\n(analisa histórico + cooldown)"]
    CALC --> ROUTE["🔀 Route by Status"]

    ROUTE -- "novo\n(nunca enviou)" --> SEND1["📱 Send WhatsApp Template (1st)\ntemplate de boas-vindas"]
    ROUTE -- "engajou 1ª vez\n(>24h atrás)" --> SEND2["🔁 Resend WhatsApp Template (2nd)\ntemplate de reengajamento"]
    ROUTE -- "já convertido / cooldown" --> SKIP["(próximo)"]
    SKIP --> LOOP

    SEND1 --> TS1["⏱️ Record Timestamp (1st)\nhasAlreadyEngagedFirstTimeAt"]
    TS1 --> SAVE1["💾 Save Flag: hasEngagedFirst\nFirestore: clients/{id}"]

    SEND2 --> TS2["⏱️ Record Timestamp (2nd)\nhasAlreadyEngagedSecondTimeAt"]
    TS2 --> SAVE2["💾 Save Flag: hasEngagedSecond\nFirestore: clients/{id}"]

    SAVE1 --> RESOLVE["🔧 Resolve Chat Session\n(cria/retoma sessão)"]
    SAVE2 --> RESOLVE

    RESOLVE --> PREP_MSG["📝 Prepare Message Text\n(texto da mensagem enviada)"]
    PREP_MSG --> BUILD_CONV["📦 Build Conversation Payload\n(monta registro da conversa)"]
    BUILD_CONV --> SAVE_CONV["💾 Save to Conversations\nFirestore: .../conversations"]
    SAVE_CONV --> PREP_SES["🔗 Prepare Session ID\n{activeChatSessionId, clientId}"]
    PREP_SES --> UPDATE_CLIENT["✅ Update Client: ActiveSession\nFirestore: clients/{id}\nactiveChatSessionId = sessionId"]
    UPDATE_CLIENT --> LOOP
```

---

## Normalização de Dados (`Normalize Data`)

Unifica campos de diferentes origens (Sheets vs Firestore):

```javascript
const NAME_KEYS = ["clientName", "Nome do Gestor Principal"];
const EMAIL_KEYS = ["clientEmail", "E-mail do Gestor Principal"];
const PHONE_KEYS = ["clientId", "Telefone do Gestor Principal"];

function getFirstMatch(obj, keys) {
  for (const key of keys) {
    if (obj[key] !== undefined && obj[key] !== null && obj[key] !== "") {
      return obj[key];
    }
  }
  return null;
}

return items.map(({ json }) => ({
  clientName:  getFirstMatch(json, NAME_KEYS),
  clientEmail: getFirstMatch(json, EMAIL_KEYS),
  clientId:    getFirstMatch(json, PHONE_KEYS),
}));
```

---

## Cálculo de Status de Engajamento

```javascript
const COOLDOWN_MS = (23 * 60 + 59) * 60 * 1000; // ~24h

// Status possíveis:
// - "new"              → nunca enviou mensagem (hasAlreadyEngagedFirstTimeAt = null)
// - "first_sent"       → enviou 1ª mensagem, aguardando resposta
// - "second_needed"    → enviou 1ª, cooldown passou, envia 2ª
// - "already_engaged"  → já convertido (tem sessão ativa ou respondeu)
// - "cooldown"         → dentro da janela de cooldown (24h)
```

---

## WhatsApp Templates Enviados

### Template 1 (Primeiro Contato)
```
POST https://graph.facebook.com/v22.0/702434992961399/messages

Template: boas-vindas ao VVN
Componentes: [{ type: "body", parameters: [{ text: clientName }] }]
```

### Template 2 (Reengajamento — 24h depois)
```
POST https://graph.facebook.com/v22.0/702434992961399/messages

Template: reengajamento
```

**Phone Number ID de prospecção:** `702434992961399`

---

## Texto da Mensagem Registrada no Histórico

```javascript
const messageTemplate = `Seu Vivo Voz Negócio já está pronto para uso.
Para acessar o Portal VVN, entre pelo site Vivo Empresas ou pelo app.
Depois, clique em Site para visualizar os guias de configuração.
Lá você encontra tudo que precisa para configurar seus ramais e ativar o serviço em poucos minutos.`;
```

---

## Campos Salvos no Firestore

### `clients/{clientId}` — Flags de engajamento
```json
{
  "hasAlreadyEngagedFirstTimeAt": "2025-06-01 10:00:00",
  "hasAlreadyEngagedSecondTimeAt": "2025-06-02 10:00:00"
}
```

### `clients/{clientId}/chat_sessions/{sessionId}/conversations` — Histórico
```json
{
  "clientId": "5521987496026",
  "sessionId": "abc123",
  "userType": "assistant",
  "messageId": "marketing-send-message-1748892000000",
  "timestamp": 1748892000000,
  "type": "text",
  "text": "Seu Vivo Voz Negócio já está pronto para uso..."
}
```

### `clients/{clientId}` — Sessão ativa
```json
{
  "activeChatSessionId": "abc123sessionId"
}
```

---

## Integração com Google Sheets

| Coluna | Alias no sistema |
|--------|-----------------|
| `Nome do Gestor Principal` | `clientName` |
| `E-mail do Gestor Principal` | `clientEmail` |
| `Telefone do Gestor Principal` | `clientId` |

---

## Sub-workflows Chamados

| Sub-workflow | Propósito |
|-------------|-----------|
| `👤 Create/Fetch Client` | Cria cliente no Firestore se não existir |
| `💼 Sync Pipedrive CRM` | Cria/atualiza contato no Pipedrive |
| `🔧 Resolve Chat Session` | `vvn-resolve-chat-session` — cria/retoma sessão |

---

## Controle de Cooldown

```
COOLDOWN_MS = (23h59min) em milissegundos

Lógica:
- Nunca enviou → envia 1ª mensagem
- Enviou 1ª e passaram >24h → envia 2ª mensagem
- Enviou 2ª → skip (não envia mais)
- Dentro do cooldown → skip
- Cliente já ativo no VVN → skip
```

---

## Posição na Arquitetura

```
[⏰ Schedule Trigger — 10h BRT]
    └── vvn-wpp-prospect-users
            ├── Google Sheets: Lista de prospects
            ├── Firestore: Lista de clientes existentes
            ├── Sub-workflows: Create Client + Sync Pipedrive
            ├── WhatsApp API: Envio de templates
            ├── vvn-resolve-chat-session: Cria sessão
            └── Firestore: Salva conversa + flags + sessão ativa
```
