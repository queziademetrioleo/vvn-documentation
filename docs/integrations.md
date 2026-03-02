# Integrações Externas

Todos os serviços externos utilizados pelo sistema VVN.

---

## WhatsApp Cloud API (Meta)

**Usado em:** WhatsApp Trigger, Handle Session, CCAI Handoff, Prospect Users, vvn-agent (resposta)

| Parâmetro | Valor |
|-----------|-------|
| API Version | `v22.0` |
| Phone Number ID (produção) | `733254889869611` |
| Phone Number ID (prospecção) | `702434992961399` |
| Phone Number ID (handle-session) | `812914215235732` |
| Base URL | `https://graph.facebook.com/v22.0/{phone_number_id}/messages` |
| Typing indicator | `POST /messages` com `type: "typing_indicator"` |

**Tipos de mensagem utilizados:**
- `text` — respostas textuais da Viviane
- `interactive` (list + button) — avaliação de sessão (rating + useful)
- `template` — prospecção de novos clientes (WhatsApp Business Template)
- `media` — download de imagem, áudio, documento para análise

---

## Google Firebase Firestore

**Usado em:** Praticamente todos os workflows

| Parâmetro | Valor |
|-----------|-------|
| Projeto | `ipnet-digital-efficiency-dev` |
| Modo de acesso | n8n node `googleFirebaseCloudFirestore` |
| Operações usadas | `create`, `upsert`, `getAll`, `query`, `get` |

Ver documentação completa em [database.md](./database.md).

---

## Google Gemini AI

**Usado em:** vvn-agent, vvn-profile-agent, vvn-summary-sessions, vvn-gemini (FAQ RAG), Multimodal Parsing

| Parâmetro | Valor |
|-----------|-------|
| Modelo principal | `gemini-2.5-flash` |
| Node n8n | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` |
| Uso multimodal | `@n8n/n8n-nodes-langchain.googleGemini` (análise de áudio/imagem/documento) |
| File Search (FAQ) | `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` |
| File Store ID | `vvnfaq-aanbbbskhejk` |

**Capacidades usadas:**
- LLM conversacional (agente principal Viviane)
- Análise de imagem, áudio e documentos (multimodal)
- RAG via Gemini File Search (FAQ Agent)
- Sumarização de sessões (Summary Agent)

---

## Pipedrive CRM

**Usado em:** vvn-update-user-profile, vvn-summary-sessions, vvn-wpp-prospect-users

| Operação | Descrição |
|----------|-----------|
| `Search a person` | Verifica se o cliente já existe no Pipedrive pelo e-mail |
| `Create a person` | Cria novo contato no Pipedrive |
| `Update a person` | Atualiza contato existente (vincula à organização) |
| `Create an activity` | Registra atividade (nota HTML com resumo da sessão) |
| `Get many organizations` | Busca organizações para vincular pelo domínio do e-mail |

**Lógica de vinculação a organização:**
- Extrai o domínio do e-mail do cliente (`email.split("@")[1]`)
- Compara com campo customizado `cb911d99d1d46cc8a590d001ec847de5b6651831` (domain) nas organizações
- Se encontrar, vincula o contato à organização correspondente

---

## CCAI Platform (Google Contact Center AI)

**Usado em:** vvn-ccai-handoff, vvn-call-human-agent

| Parâmetro | Valor |
|-----------|-------|
| Base URL | `https://ipnet-7y11yk4.sae1.ccaiplatform.com` |
| Endpoint: criar/obter usuário | `POST /apps/api/v1/end_users` |
| Endpoint: criar chat | `POST /apps/api/v1/chats` |
| Endpoint: enviar mensagem | `POST /apps/api/v1/chats/{chatId}/message` |

**Fluxo de handoff:**
1. Verifica se já existe `ccai_chat_id` na sessão (handoff ativo vs. novo)
2. Se novo: cria end user → cria chat → envia mensagem com histórico
3. Se existente: envia mensagem no chat já criado
4. Se menu fechado: notifica cliente via WhatsApp

---

## Gmail

**Usado em:** vvn-call-human-agent (quando `mode != ccai`)

| Operação | Descrição |
|----------|-----------|
| `Send a message` | Envia e-mail ao agente humano com resumo HTML da conversa |

O e-mail contém o histórico formatado em HTML com bold/italic/strikethrough, nome do cliente, e-mail e histórico completo da sessão.

---

## Google Sheets

**Usado em:** vvn-summary-sessions (leitura de tags), vvn-wpp-prospect-users (lista de prospectos)

| Planilha | Uso |
|----------|-----|
| `OutOFScope Tags` | Tags de tópicos fora do escopo do VVN |
| `FAQ Tags` | Tags de perguntas frequentes |
| `Contact Tags` | Tags de tipo de contato |
| Prospectos (sheet principal) | Lista de prospects para campanha de WhatsApp |

**Campos lidos da planilha de prospectos:**
- `Nome do Gestor Principal` (alias: `clientName`)
- `E-mail do Gestor Principal` (alias: `clientEmail`)
- `Telefone do Gestor Principal` (alias: `clientId`)

---

## OpenRouter (Alternativo)

**Usado em:** vvn-gemini copy (workflow de avaliação RAG)

| Parâmetro | Valor |
|-----------|-------|
| Node | `@n8n/n8n-nodes-langchain.lmChatOpenRouter` |
| Uso | Modelo alternativo para avaliação de qualidade das respostas RAG |

---

## Resumo das Dependências por Workflow

| Workflow | WhatsApp API | Firestore | Gemini | Pipedrive | CCAI | Gmail | Sheets |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| WhatsApp Trigger | ✅ | ✅ | — | — | ✅ | — | — |
| VVN Agent | — | ✅ | ✅ | — | — | — | — |
| Multimodal Parsing | ✅ | — | ✅ | — | — | — | — |
| Resolve Chat Session | — | ✅ | — | — | — | — | — |
| Manage Session | — | ✅ | — | — | — | — | — |
| Handle Session | ✅ | ✅ | — | — | — | — | — |
| Profile Agent | — | ✅ | ✅ | — | — | — | — |
| Update User Profile | — | ✅ | — | ✅ | — | — | — |
| Summary Sessions | — | ✅ | ✅ | ✅ | — | — | ✅ |
| Call Human Agent | — | ✅ | — | — | ✅ | ✅ | — |
| CCAI Handoff | ✅ | ✅ | — | — | ✅ | — | — |
| FAQ Agent (Gemini) | — | — | ✅ | — | — | — | — |
| Prospect Users | ✅ | ✅ | — | ✅ | — | — | ✅ |
