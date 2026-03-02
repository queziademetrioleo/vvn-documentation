# Workflow 01 — WhatsApp Trigger

**Nome no n8n:** `vnn_whatsapp-workflow-trigger`
**Arquivo:** `vnn_whatsapp-workflow-trigger.json`
**Tipo:** Workflow principal (orquestrador de entrada)
**Trigger:** `n8n-nodes-base.whatsAppTrigger` (webhook do WhatsApp Cloud API) + `chatTrigger` (teste interno)

---

## Responsabilidade

É o **ponto de entrada** de todo o sistema. Recebe os eventos do WhatsApp Cloud API e:
1. Normaliza o contexto (ambiente: WHATSAPP ou INTERNAL_CHAT)
2. Roteia por tipo de mensagem (texto, mídia, interativa)
3. Orquestra todos os sub-workflows na sequência correta
4. Envia a resposta final ao cliente

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    A["📱 WhatsApp Trigger\n(webhook Meta)"] --> ENV1["Set Whatsapp Env\nmode=WHATSAPP"]
    B["💬 When chat message received\n(teste interno)"] --> ENV2["Internal Chat Env\nmode=INTERNAL_CHAT"]

    ENV1 --> ENV["Set Env\n(language=PT-BR)"]
    ENV2 --> ENV

    ENV --> SW["Switch\nRoteamento por tipo"]

    SW -- "texto normal" --> MULTI["🎙️ Multimodal Whatsapp Parsing\n(sub-workflow)"]
    SW -- "URL Android/iOS" --> SW1["Switch1\nAndroid vs iOS"]
    SW -- "mensagem interativa\n(avaliação)" --> IPARSER["Interactive Parser\n(parser de list/button reply)"]

    SW1 -- Android --> AND["Set Android URL"]
    SW1 -- iOS --> IOS["Set IOS URL"]
    AND --> SEND_URL["WhatsApp: Send url message"]
    IOS --> SEND_URL

    MULTI --> REG["Execute: Customer Registration\n(busca/cria cliente no Firestore)"]
    REG --> SESSION["Execute: resolve-chat-session\n(cria ou retoma sessão)"]
    SESSION --> HANDOFF_Q{"Handoff?"}

    HANDOFF_Q -- "sim (ccai_chat_id ativo)" --> FETCH["Firestore: Fetch messages from session"]
    HANDOFF_Q -- "não" --> PAYLOAD["Code: Prepare agent payload\n(monta contexto para o agente)"]

    FETCH --> TYPING["HTTP: Typing...\n(indicador digitando WhatsApp)"]
    TYPING --> PAYLOAD

    PAYLOAD --> AGENT["Execute: viviane-agent\n(agente principal)"]
    AGENT --> SW_CHAT["Switch Chat\nWhatsApp vs Internal Chat"]

    SW_CHAT -- WHATSAPP --> SEND_TXT["WhatsApp: Send text message"]
    SW_CHAT -- INTERNAL --> RESPOND["Respond to Chat\n(UI do n8n)"]

    SEND_TXT --> PAYLOAD_SAVE["Code: Prepare payload\n(salva conversa no Firestore)"]
    RESPOND --> PAYLOAD_SAVE

    PAYLOAD_SAVE --> CREATE_CONV["Firestore: Create Conversation Chat\n(persiste mensagem AI)"]

    IPARSER --> ISW["Interactive Switch\nlist_reply vs button_reply"]
    ISW -- "rate (list_reply)" --> RATE_LOGIC["Code: Rate Logic\n{clientId, sessionId, rating}"]
    ISW -- "useful (button_reply)" --> USEFUL_LOGIC["Code: Useful Logic\n{clientId, sessionId, useful}"]

    RATE_LOGIC --> UPDATE_RATE["Firestore: Update rate session"]
    UPDATE_RATE --> BYE["WhatsApp: Send bye"]
    USEFUL_LOGIC --> UPDATE_USEFUL["Firestore: Update useful session"]
    UPDATE_USEFUL --> RATE_TRIG["Execute: Rate Session trigger"]

    HANDOFF_Q2[""]
    SESSION --> HANDOFF_TO_CCAI["Execute: Handoff to CCAI\n(se sessão em handoff ativo)"]
```

---

## Nodes Principais

| Node | Tipo | Descrição |
|------|------|-----------|
| WhatsApp Trigger | `whatsAppTrigger` | Webhook do Meta, recebe todos os eventos |
| When chat message received | `chatTrigger` | Trigger interno para testes |
| Whatsapp Env | `set` | Define `mode = WHATSAPP` |
| Internal Chat Env | `code` | Simula payload WhatsApp para testes internos |
| Env | `set` | Define `language = PT-BR` e propagao payload |
| Switch | `switch` | Roteia: texto normal / URL / mensagem interativa |
| Multimodal Whatsapp Parsing | `executeWorkflow` | Sub-workflow de parsing de mídia |
| Call Customer Registration | `executeWorkflow` | Busca cliente no Firestore |
| Call resolve-chat-session | `executeWorkflow` | Cria ou atualiza sessão |
| Handoff? | `switch` | Verifica se há handoff CCAI ativo |
| Fetch the messages from session | `googleFirebaseCloudFirestore` | Busca histórico da sessão (para handoff) |
| Typing... | `httpRequest` | Envia indicador de digitação ao WhatsApp |
| Prepare agent payload | `code` | Constrói o payload completo para o agente |
| viviane-agent | `executeWorkflow` | Chama o agente Viviane |
| Switch Chat | `switch` | Roteia resposta: WA vs chat interno |
| Send text message | `whatsApp` | Envia resposta ao cliente |
| Prepare payload | `code` | Prepara dados para salvar no Firestore |
| Create Conversation Chat | `googleFirebaseCloudFirestore` | Persiste mensagem no histórico |
| Interactive Parser | `code` | Normaliza eventos de list_reply / button_reply |
| Interactive Switch | `switch` | Roteia: avaliação de utilidade vs rating |
| Useful Logic | `code` | Extrai `{clientId, sessionId, useful}` |
| Rate Logic | `code` | Extrai `{clientId, sessionId, rating}` |
| Update useful session | `googleFirebaseCloudFirestore` | Atualiza campo `useful` na sessão |
| Update rate session | `googleFirebaseCloudFirestore` | Atualiza campo `rating` na sessão |
| Send bye | `whatsApp` | Mensagem de despedida após avaliação |
| Rate Session trigger | `executeWorkflow` | Dispara workflow de avaliação de sessão |
| Handoff to CCAI | `executeWorkflow` | Roteia para workflow de handoff CCAI |
| Switch1 | `switch` | Android vs iOS (envio de URL de app) |
| Android URL / IOS URL | `set` | Define a URL correta do app |
| Send url message to user | `whatsApp` | Envia link do app |

---

## Payload do Agente (`Prepare agent payload`)

O node `Prepare agent payload` constrói o seguinte objeto para o agente Viviane:

```json
{
  "clientId": "5521987496026",
  "sessionId": "abc123",
  "query": "Texto da mensagem atual do usuário",
  "userIsRegistered": true,
  "sessionMessages": [
    {
      "userType": "user",
      "text": "...",
      "timestamp": 1748892050000
    },
    {
      "userType": "assistant",
      "text": "...",
      "timestamp": 1748892060000
    }
  ],
  "agentAlreadyCalled": "2025-06-01 10:30:00"
}
```

---

## Formato das Mensagens Interativas

### List Reply (Avaliação — Rating)
```
id: "rate|sid=<sessionId>|s=<score>"
```
Onde `score` é de 1 a 5.

### Button Reply (Avaliação — Useful)
```
id: "useful|sid=<sessionId>|v=<value>"
```

---

## Ambientes Suportados

| Modo | Trigger | Destino da Resposta |
|------|---------|---------------------|
| `WHATSAPP` | WhatsApp Trigger (webhook) | WhatsApp Cloud API |
| `INTERNAL_CHAT` | Chat Trigger (interface n8n) | Respond to Chat (UI n8n) |

---

## Conexões com Outros Workflows

```
vnn_whatsapp-trigger
    ├── Chama: vvn-multimodal-whatsapp-parsing
    ├── Chama: [Customer Registration] (sub-workflow interno)
    ├── Chama: vvn-resolve-chat-session
    ├── Chama: vvn-agent
    ├── Chama: [Rate Session trigger]
    └── Chama: vvn-ccai-handoff (direto, quando handoff ativo)
```
