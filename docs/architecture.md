# Arquitetura Geral do Sistema VVN

## Visão Geral

O VVN é um sistema de atendimento conversacional multi-workflow construído em n8n. Cada responsabilidade é isolada em um workflow separado, que se comunicam via **Execute Workflow** (chamadas síncronas internas) ou via **Schedule Trigger** (agendamentos assíncronos).

---

## Diagrama de Componentes

```mermaid
graph TB
    subgraph ENTRADA["Entrada de Mensagens"]
        WA_TRG["📱 WhatsApp Trigger\n(vnn_whatsapp-workflow-trigger)"]
        CHAT_TRG["💬 Internal Chat Trigger\n(para testes internos)"]
    end

    subgraph PARSING["Parsing & Normalização"]
        MULTI["🎙️ Multimodal Parsing\n(vvn-multimodal-whatsapp-parsing)\nÁudio / Imagem / Documento / Texto"]
    end

    subgraph REGISTRO["Registro & Sessão"]
        REG["👤 Customer Registration\n(sub-workflow interno)"]
        RESOLVE["🔄 Resolve Chat Session\n(vvn-resolve-chat-session)\nCria ou retoma sessão"]
    end

    subgraph AGENTE["Agente Principal"]
        VVN["🤖 Viviane Agent\n(vvn-agent)\nGemini 2.5 Flash\nMax 50 iterações"]
    end

    subgraph TOOLS["Ferramentas do Agente"]
        FAQ["📚 FAQ Agent\n(vvn-gemini-faq)\nRAG via Gemini File Search"]
        PROF["👤 Profile Agent\n(vvn-profile-agent)\nConsulta e atualiza perfil"]
        SESS["🔚 Session Agent\n(vvn-handle-session)\nEncerra sessão"]
        HUMAN["🧑‍💼 Call Human Agent\n(vvn-call-human-agent)\nHandoff humano"]
        THINK["💭 vvn-think\n(raciocínio interno)"]
    end

    subgraph HUMAN_FLOW["Handoff Humano"]
        CCAI["☎️ CCAI Handoff\n(vvn-ccai-handoff)\nipnet CCAI Platform"]
        EMAIL["📧 Gmail\nEmail para agente"]
    end

    subgraph PERFIL["Gerenciamento de Perfil"]
        UPDATE_PROF["✏️ Update User Profile\n(vvn-update-user-profile)\nFirestore + Pipedrive"]
    end

    subgraph SCHEDULED["Agendamentos Automáticos"]
        MANAGE["⏱️ Manage Session\n(vvn-manage-session)\nA cada X min"]
        HANDLE["🔧 Handle Session\n(vvn-handle-session)\nNudge / Encerrar"]
        SUMMARY["📝 Summary Sessions\n(vvn-summary-sessions)\nDiário"]
        PROSPECT["📣 Prospect Users\n(vvn-wpp-prospect-users)\nDiário 10h BRT"]
    end

    subgraph DB["Banco de Dados"]
        FS[("🔥 Firestore\nipnet-digital-efficiency-dev")]
    end

    subgraph EXT["Integrações Externas"]
        PIPEDRIVE[("💼 Pipedrive CRM")]
        SHEETS[("📊 Google Sheets\nFAQ / Tags")]
        WA_API["📱 WhatsApp\nCloud API"]
        CCAI_API["☎️ CCAI Platform API"]
    end

    WA_TRG --> MULTI
    CHAT_TRG --> REG
    MULTI --> REG
    REG --> RESOLVE
    RESOLVE --> VVN

    VVN --> FAQ
    VVN --> PROF
    VVN --> SESS
    VVN --> HUMAN
    VVN --> THINK
    VVN --> WA_API

    PROF --> UPDATE_PROF
    UPDATE_PROF --> FS
    UPDATE_PROF --> PIPEDRIVE

    HUMAN --> CCAI
    HUMAN --> EMAIL
    CCAI --> CCAI_API
    CCAI --> FS

    MANAGE --> HANDLE
    HANDLE --> FS
    HANDLE --> WA_API

    SUMMARY --> FS
    SUMMARY --> PIPEDRIVE
    SUMMARY --> SHEETS

    PROSPECT --> FS
    PROSPECT --> PIPEDRIVE
    PROSPECT --> WA_API

    VVN --> FS
    RESOLVE --> FS
    REG --> FS
```

---

## Diagrama de Sequência — Mensagem Recebida

```mermaid
sequenceDiagram
    participant U as 👤 Cliente (WhatsApp)
    participant WA as WhatsApp Cloud API
    participant TRG as WA Trigger
    participant MULTI as Multimodal Parsing
    participant REG as Customer Registration
    participant RS as Resolve Chat Session
    participant FS as Firestore
    participant AGENT as Viviane Agent
    participant FAQ as FAQ Agent
    participant WA2 as WhatsApp (resposta)

    U->>WA: Envia mensagem (texto/áudio/imagem)
    WA->>TRG: Webhook POST
    TRG->>MULTI: Normaliza tipo de mídia
    MULTI->>TRG: Retorna texto/transcrição
    TRG->>REG: Busca cliente por clientId (phone)
    REG->>FS: GET clients/{clientId}
    FS-->>REG: Dados do cliente
    REG->>RS: clientId + activeChatSessionId
    RS->>FS: GET/CREATE chat_sessions
    FS-->>RS: sessionId
    RS->>AGENT: query + sessionId + clientId + histórico
    AGENT->>FAQ: Consulta base de conhecimento
    FAQ-->>AGENT: Resposta fundamentada
    AGENT->>FS: Salva mensagem em conversations
    AGENT->>WA2: Envia resposta ao cliente
    WA2->>U: 💬 Resposta da Viviane
```

---

## Diagrama de Sequência — Handoff Humano

```mermaid
sequenceDiagram
    participant U as 👤 Cliente
    participant VVN as Viviane Agent
    participant CHA as Call Human Agent
    participant CCAI as CCAI Handoff
    participant FS as Firestore
    participant CCAI_P as CCAI Platform

    U->>VVN: "Quero falar com um humano"
    VVN->>CHA: clientId + mode=ccai
    CHA->>FS: Busca cliente + sessão + conversas
    CHA->>CCAI: Prepara payload com histórico
    CCAI->>CCAI_P: POST /end_users (cria usuário)
    CCAI_P-->>CCAI: endUserId
    CCAI->>CCAI_P: POST /chats (cria chat)
    CCAI_P-->>CCAI: ccaiChatId
    CCAI->>CCAI_P: POST /chats/{id}/message
    CCAI->>FS: Atualiza sessão com ccai_chat_id
    CCAI->>FS: Cria mapeamento em ccai_chat_mappings
    CCAI-->>CHA: success + ccai_chat_id
    CHA->>FS: Marca alreadyCalledAgentAt na sessão
```

---

## Diagrama de Sequência — Agendamentos

```mermaid
sequenceDiagram
    participant CRON as ⏰ Schedule Trigger
    participant MS as Manage Session
    participant FS as Firestore
    participant HS as Handle Session
    participant WA as WhatsApp API
    participant SUM as Summary Sessions
    participant PD as Pipedrive

    Note over CRON,HS: Fluxo Manage Session (a cada X min)
    CRON->>MS: Dispara
    MS->>FS: Query clients com activeChatSessionId != null
    loop Para cada cliente ativo
        MS->>FS: GET chat_sessions/{id}
        MS->>HS: sessionId + clientId + action
        alt Inativo > 10min → Nudge
            HS->>WA: "Ainda está aí?"
            HS->>FS: nudge10SentAt = now
        else Inativo > 30min → Encerrar
            HS->>WA: Mensagem de encerramento
            HS->>FS: status=closed, closedAt=now
            HS->>FS: activeChatSessionId=null
        end
    end

    Note over CRON,PD: Fluxo Summary Sessions (diário)
    CRON->>SUM: Dispara
    SUM->>FS: Query sessions sem summarizedAt
    loop Para cada sessão encerrada
        SUM->>FS: GET conversations
        SUM->>SUM: Gemini gera resumo + tasks
        SUM->>FS: Salva resumo, participants, identified_tasks
        SUM->>PD: Cria atividade com nota HTML
        SUM->>FS: summarizedAt = now
    end
```

---

## Comunicação Entre Workflows

| Workflow Chamador | Workflow Chamado | Dados Enviados | Dado Recebido |
|------------------|-----------------|----------------|---------------|
| vnn_whatsapp-trigger | vvn-multimodal-parsing | payload WA completo | `{ textMessage, type }` |
| vnn_whatsapp-trigger | Customer Registration | clientId | dados do cliente |
| vnn_whatsapp-trigger | vvn-resolve-chat-session | clientId, activeChatSessionId | sessionId |
| vnn_whatsapp-trigger | vvn-agent | query, sessionId, clientId, userIsRegistered, sessionMessages | resposta do agente |
| vnn_whatsapp-trigger | Rate Session / Useful | clientId, sessionId, rating/useful | — |
| vnn_whatsapp-trigger | CCAI Handoff (direto) | clientId, sessionId | — |
| vvn-agent (tool) | vvn-faq-agent | query, sessionId | resposta fundamentada |
| vvn-agent (tool) | vvn-profile-agent | query, clientId, sessionId, clientName, clientEmail, firstContactReason | resposta |
| vvn-agent (tool) | vvn-handle-session (session close) | query, sessionId, clientId | confirmação |
| vvn-agent (tool) | vvn-call-human-agent | clientId, mode=ccai | resultado handoff |
| vvn-manage-session | vvn-handle-session | sessionId, clientId, action | — |
| vvn-call-human-agent | vvn-ccai-handoff | clientId, clientPhone, clientName, clientEmail, sessionId, lastUserMessage, conversationHistory | ccai_chat_id |
| vvn-wpp-prospect-users | vvn-resolve-chat-session | clientId, activeChatSessionId | sessionId |
| vvn-profile-agent (tool) | vvn-update-user-profile | clientId, clientName, clientEmail, firstContactReason | confirmação |

---

## Variáveis de Ambiente / Configuração

| Variável | Valor / Contexto | Workflow |
|----------|-----------------|----------|
| `language` | `PT-BR` | WhatsApp Trigger |
| `mode` | `WHATSAPP` / `INTERNAL_CHAT` | WhatsApp Trigger |
| `timeToNudgeUser` | `10` minutos | Manage Session |
| `timeToEndSession` | `30` minutos | Manage Session |
| `wppPhoneNumberId` | `812914215235732` | Handle Session |
| `phone_number_id` | `733254889869611` | WhatsApp Trigger |
| `ccaiBaseUrl` | `https://ipnet-7y11yk4.sae1.ccaiplatform.com` | CCAI Handoff |
| Firebase Project | `ipnet-digital-efficiency-dev` | Todos os workflows |
