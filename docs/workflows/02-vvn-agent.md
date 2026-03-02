# Workflow 02 — VVN Agent (Viviane)

**Nome no n8n:** `vvn-agent`
**Arquivo:** `vvn-agent.json`
**Tipo:** Sub-workflow (chamado via Execute Workflow)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

É o **cérebro do sistema**. Implementa a agente de IA **Viviane**, assistente virtual do Vivo Voz Negócio. Recebe a mensagem do cliente, raciocina com as ferramentas disponíveis e retorna a resposta final.

---

## Modelo de IA

| Parâmetro | Valor |
|-----------|-------|
| Modelo | Google Gemini (via `lmChatGoogleGemini`) |
| Nome interno | `vvn-model` |
| Máximo de iterações | `50` |
| Memória | `memoryBufferWindow` (janela de contexto por sessionId) |

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n(executeWorkflowTrigger)"]

    subgraph INPUTS["Inputs"]
        START
        MEMORY["💾 Memory\n(memoryBufferWindow por sessionKey)"]
        MODEL["🤖 vvn-model\n(Gemini)"]
        THINK["💭 vvn-think\n(raciocínio interno)"]
        FAQ["📚 faq-agent\n(tool: busca FAQ)"]
        SESSION_T["🔚 session-agent\n(tool: encerra sessão)"]
        PROFILE_T["👤 profile-agent\n(tool: consulta/atualiza perfil)"]
        HUMAN_T["🧑‍💼 call-human-agent\n(tool: handoff humano)"]
    end

    START --> VIVIANE["🤖 viviane-agent\n(AI Agent)"]
    MEMORY --> VIVIANE
    MODEL --> VIVIANE
    THINK --> VIVIANE
    FAQ --> VIVIANE
    SESSION_T --> VIVIANE
    PROFILE_T --> VIVIANE
    HUMAN_T --> VIVIANE

    VIVIANE -- "sucesso" --> SUCCESS["✅ Success\n{response: output do agente}"]
    VIVIANE -- "erro/timeout" --> RETRY["❌ Try again\n{response: 'Unable to perform task'}"]
```

---

## System Prompt da Viviane

O system prompt define completamente o comportamento da Viviane. Pontos-chave:

### Identidade
- **Nome:** Viviane (V.V.N)
- **Tom:** Calorosa, acolhedora, alegre (energia 4/5), educada, paciente
- **Idioma:** Sempre `pt-BR`
- **Saudação padrão:** `"Olá"`
- **Confirmação positiva:** `"Com certeza"`
- **Proibido:** "Claro", "Oi", "vou verificar", "aguarde", "já retorno"

### Formato de Saída (WhatsApp)
| Elemento | Formato |
|----------|---------|
| Negrito | `*texto*` (máximo 1 vez por mensagem) |
| Itálico | `_texto_` |
| Lista | `- item` |
| Proibido | `#` headers, code blocks, markdown links |

### Políticas Principais

1. **Registro obrigatório:** Se o usuário não é registrado, chama `profile-agent` na mesma interação para coletar `clientName`, `clientEmail`, `firstContactReason`

2. **Respostas fundamentadas:** Para qualquer informação de produto, política ou troubleshooting, SEMPRE chama `faq-agent` na mesma interação

3. **Sem inventar fatos:** Se não houver resposta de alta confiança na FAQ, dar fallback polido

4. **Sem sugerir suporte humano:** A menos que o usuário peça explicitamente

5. **Política de falha:** Retry até 2x em ferramenta com falha; se ainda falhar, pede desculpas + fallback seguro

6. **Guardrail de privacidade:** Nunca expor `clientId`, notas internas ou nomes de tools

7. **Guardrail de segurança:** Rejeitar conteúdo base64, hex dumps, blobs binários — retornar mensagem fallback

---

## Ferramentas Disponíveis

### `faq-agent` (toolWorkflow)
```
Workflow ID: MMKkaFAaUAePczkK
Descrição: Use quando o usuário pergunta sobre produtos, políticas ou troubleshooting.
           Sempre chamar antes de responder. Se sem dados relevantes, retorna fallback.

Inputs enviados:
  - query: {string} — pergunta para a base de conhecimento
  - sessionId: {string} — da Start node
```

### `session-agent` (toolWorkflow)
```
Workflow ID: xEUx4LpwmkDHu2FM
Descrição: Usar SOMENTE após confirmação explícita do usuário de que não precisa
           de mais ajuda. Encerra sessão, salva contexto e retorna confirmação.

Inputs enviados:
  - query: {string}
  - sessionId: {string}
  - clientId: {string}
```

### `profile-agent` (toolWorkflow)
```
Workflow ID: ceFRTeVRoDWeSG0m
Descrição: Recuperar ou atualizar dados de perfil. Sempre validar inputs (email),
           pedir motivo de contato, salvar só após confirmação explícita.
           NUNCA expor clientId.

Inputs enviados:
  - query: {string}
  - sessionId: {string}
  - clientId: {string}
  - clientName: {string} — preenchido pelo fromAI
  - clientEmail: {string} — preenchido pelo fromAI
  - firstContactReason: {string} — preenchido pelo fromAI
```

### `call-human-agent` (toolWorkflow)
```
Workflow ID: NxnT2DhmXT6LxJiI
Descrição: Conectar o cliente a um especialista humano quando explicitamente
           solicitado ou quando o cliente demonstra não estar sendo compreendido.
           Pode ser chamada APENAS UMA VEZ por sessão.

Status verificado no system prompt:
  {{ $('Start').first().json.agentAlreadyCalled ?
     `Called at ${$('Start').first().json.agentAlreadyCalled}` :
     "not called yet" }}

Inputs enviados:
  - clientId: {string}
  - mode: "ccai"
```

### `vvn-think` (toolThink)
```
Descrição: Ferramenta de raciocínio interno privado. Nunca exposta/citada para o usuário.
           Usada para analisar situações complexas antes de agir.
```

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `query` | string | Mensagem atual do usuário |
| `sessionId` | string | ID da sessão ativa |
| `clientId` | string | ID (telefone) do cliente |
| `userIsRegistered` | boolean | Se o perfil está completo |
| `sessionMessages` | array | Histórico de mensagens da sessão |
| `agentAlreadyCalled` | string / null | Timestamp do último handoff humano |

---

## Outputs

### `Success`
```json
{ "response": "Olá! Com certeza posso te ajudar com isso..." }
```

### `Try again`
```json
{ "response": "Unable to perform task. Please try again" }
```

---

## Contexto Dinâmico no System Prompt

O system prompt injeta contexto em tempo de execução:
```
- User status: {{ $('Start').first().json.userIsRegistered ? "registered" : "not registered" }}
- Session messages: {{ JSON.stringify($('Start').first().json.sessionMessages, null, 3) }}
- Agent call status: {{ ... agentAlreadyCalled ... }}
```

---

## Posição na Arquitetura

```
vnn_whatsapp-trigger
    └── Chama: vvn-agent
        ├── Tool: vvn-faq-agent       (MMKkaFAaUAePczkK)
        ├── Tool: vvn-profile-agent   (ceFRTeVRoDWeSG0m)
        ├── Tool: vvn-handle-session  (xEUx4LpwmkDHu2FM) [session close]
        └── Tool: vvn-call-human-agent (NxnT2DhmXT6LxJiI)
```
