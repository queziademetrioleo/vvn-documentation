# Workflow 07 — Profile Agent

**Nome no n8n:** `vvn-profile-agent`
**Arquivo:** `vvn-profile-agent.json`
**ID n8n:** `ceFRTeVRoDWeSG0m`
**Tipo:** Sub-workflow / AI Agent (chamado como tool pelo vvn-agent)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Sub-agente especializado em **perfil do cliente**. Responsável por:
- Recuperar informações de perfil existentes para personalização
- Coletar dados faltantes (`clientName`, `clientEmail`, `firstContactReason`)
- Validar e atualizar o perfil após confirmação explícita do usuário
- Nunca expor o `clientId` internamente para o usuário

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start"] --> PROF_AGENT["🤖 profile-agent\n(AI Agent — Gemini)"]

    MEMORY["💾 Memory\n(memoryBufferWindow)"] --> PROF_AGENT
    MODEL["🤖 session-model\n(Gemini)"] --> PROF_AGENT
    THINK["💭 profile-think1\n(raciocínio interno)"] --> PROF_AGENT
    GET_PROFILE["🔥 get-user-profile-info\n(Firestore Tool — getAll\nclients/{clientId}/profiles)"] --> PROF_AGENT
    UPDATE_INFO["✏️ update-user-Info\n(toolWorkflow — vvn-update-user-profile)"] --> PROF_AGENT

    PROF_AGENT -- "sucesso" --> SUCCESS["✅ Success\n{response: output}"]
    PROF_AGENT -- "erro" --> RETRY["❌ Try again\n{response: 'Unable to perform task'}"]
```

---

## System Prompt do Profile Agent

### Visão Geral
```
Personalization layer que adapta respostas baseado no perfil do usuário
e atualiza dados de perfil faltantes (nome, email, motivo de contato).
```

### Responsabilidades Principais
1. Recuperar perfil do usuário para personalização
2. Coletar dados faltantes (`clientName`, `clientEmail`, `firstContactReason`)
3. Adaptar tom e formato sem alterar fatos
4. Validar e atualizar informações de perfil

### Ferramentas do Profile Agent

#### `profile-think` (toolThink)
- Análise interna para verificar completude do perfil e planejar estratégia
- Nunca exposta ao usuário

#### `get-user-profile-info` (Firestore Tool)
```
Operação: getAll
Coleção: clients/{clientId}/profiles
Retorna: dados completos do perfil do cliente
```

#### `update-user-Info` (toolWorkflow)
```
Chama: vvn-update-user-profile
Dados enviados: clientId, clientName, clientEmail, firstContactReason
```

---

## Fluxo de Coleta de Perfil

```mermaid
sequenceDiagram
    participant VVN as Viviane (vvn-agent)
    participant PA as Profile Agent
    participant FS as Firestore
    participant UUP as Update User Profile

    VVN->>PA: query + clientId + sessionId + (fromAI: clientName, clientEmail, firstContactReason)
    PA->>FS: get-user-profile-info → clients/{clientId}/profiles
    FS-->>PA: Dados do perfil (pode estar incompleto)

    alt Perfil incompleto
        PA->>VVN: Solicita dados faltantes (response ao agente)
        VVN->>PA: Usuário fornece dados (nova chamada)
        PA->>PA: Valida e-mail (formato correto)
        PA->>PA: Confirma com usuário antes de salvar
        PA->>UUP: update-user-Info com dados validados
        UUP->>FS: Atualiza clients/{clientId}
        UUP->>Pipedrive: Cria/atualiza contato
    else Perfil completo
        PA->>VVN: Retorna dados para personalização
    end
```

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `query` | string | Intenção da Viviane (coletar/recuperar perfil) |
| `sessionId` | string | ID da sessão para memória |
| `clientId` | string | ID (telefone) do cliente |
| `clientName` | string (fromAI) | Nome fornecido na conversa |
| `clientEmail` | string (fromAI) | E-mail fornecido na conversa |
| `firstContactReason` | string (fromAI) | Motivo do contato fornecido |

---

## Outputs

### `Success`
```json
{ "response": "Olá, Guilherme! Perfil atualizado com sucesso..." }
```

### `Try again`
```json
{ "response": "Unable to perform task. Please try again" }
```

---

## Regras do Agente

1. **Validação de e-mail:** Sempre verificar formato antes de salvar
2. **Confirmação explícita:** Nunca salvar dados sem confirmação do usuário
3. **Sem expor clientId:** Nunca revelar o número de telefone como ID interno
4. **Falha no update:** Oferecer retry ou ticket de suporte
5. **Tom adaptativo:** Usar o nome do cliente após coleta

---

## Posição na Arquitetura

```
vvn-agent (tool: profile-agent)
    └── vvn-profile-agent
            ├── Tool: get-user-profile-info → Firestore (clients/{id}/profiles)
            └── Tool: update-user-Info → vvn-update-user-profile
```
