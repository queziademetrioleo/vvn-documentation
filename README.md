# VVN — Viviane Virtual Assistant (Vivo Voz Negócio)

> Documentação técnica completa do sistema de atendimento via WhatsApp com IA, construído em n8n.

---

## O que é o VVN?

O **VVN (Vivo Voz Negócio)** é um sistema de atendimento automatizado via WhatsApp para clientes corporativos da Vivo. O sistema utiliza uma agente de IA chamada **Viviane**, construída sobre o modelo Google Gemini, capaz de:

- Responder perguntas sobre produtos e políticas da Vivo (RAG via base de conhecimento)
- Coletar e atualizar o perfil do cliente
- Gerenciar sessões de conversa com controle de inatividade
- Interpretar mensagens de áudio, imagem e documentos (multimodal)
- Realizar handoff para agentes humanos via CCAI quando necessário
- Resumir sessões encerradas e sincronizar com Pipedrive CRM
- Prospectar clientes novos via WhatsApp com mensagens template

---

## Navegação Rápida

| Documento | Descrição |
|-----------|-----------|
| [Arquitetura Geral](docs/architecture.md) | Visão macro do sistema, fluxo de dados e diagrama de componentes |
| [Banco de Dados — Firestore](docs/database.md) | Coleções, documentos, campos e subcoleções |
| [Integrações Externas](docs/integrations.md) | APIs e serviços de terceiros utilizados |
| **Workflows** | |
| [01 — WhatsApp Trigger](docs/workflows/01-whatsapp-trigger.md) | Ponto de entrada: recebe mensagens do WhatsApp |
| [02 — VVN Agent (Viviane)](docs/workflows/02-vvn-agent.md) | Agente principal de IA |
| [03 — Multimodal Parsing](docs/workflows/03-multimodal-parsing.md) | Interpretação de áudio, imagem e documento |
| [04 — Resolve Chat Session](docs/workflows/04-resolve-chat-session.md) | Criação e atualização de sessões |
| [05 — Manage Session](docs/workflows/05-manage-session.md) | Scheduler de controle de inatividade |
| [06 — Handle Session](docs/workflows/06-handle-session.md) | Ações sobre sessões (nudge / encerrar) |
| [07 — Profile Agent](docs/workflows/07-profile-agent.md) | Sub-agente de perfil do cliente |
| [08 — Update User Profile](docs/workflows/08-update-user-profile.md) | Atualização no Firestore e Pipedrive |
| [09 — Summary Sessions](docs/workflows/09-summary-sessions.md) | Resumo automático de sessões encerradas |
| [10 — Call Human Agent](docs/workflows/10-call-human-agent.md) | Handoff para agente humano |
| [11 — CCAI Handoff](docs/workflows/11-ccai-handoff.md) | Integração com CCAI Platform |
| [12 — FAQ Agent (Gemini RAG)](docs/workflows/12-faq-agent-gemini.md) | Base de conhecimento via Gemini File Search |
| [13 — Prospect Users](docs/workflows/13-prospect-users.md) | Prospecção ativa de novos clientes |

---

## Stack Tecnológica

| Camada | Tecnologia |
|--------|-----------|
| Orquestração | n8n (self-hosted) |
| IA / LLM | Google Gemini (gemini-2.5-flash) |
| Canal de Mensageria | WhatsApp Cloud API (Meta) |
| Banco de Dados | Google Firebase Firestore |
| CRM | Pipedrive |
| Handoff Humano | Google CCAI Platform |
| E-mail | Gmail API |
| Dados de Prospecção | Google Sheets |

---

## Fluxo de Alto Nível

```
Cliente (WhatsApp)
        │
        ▼
[WhatsApp Trigger] ──► [Multimodal Parsing]
        │                      │
        │              (áudio/imagem/doc → texto)
        │                      │
        ▼                      ▼
[Customer Registration] ◄──────┘
        │
        ▼
[Resolve Chat Session]
        │
        ▼
[Viviane Agent] ────► [FAQ Agent]      (base de conhecimento)
        │        ────► [Profile Agent] (perfil do cliente)
        │        ────► [Session Agent] (encerrar sessão)
        │        ────► [Call Human]    (handoff humano)
        │
        ▼
[Resposta via WhatsApp]

─── Agendamentos ────────────────────────────────────────────
[Manage Session] (a cada X min) ──► [Handle Session]
[Summary Sessions] (diário)     ──► Firestore + Pipedrive
[Prospect Users] (diário 10h)   ──► WhatsApp Template + Firestore
```

---

## Identificadores de Workflow no n8n

| Workflow | ID n8n |
|----------|--------|
| vvn-faq-agent | `MMKkaFAaUAePczkK` |
| vvn-session-agent (handle-session) | `xEUx4LpwmkDHu2FM` |
| vvn-profile-agent | `ceFRTeVRoDWeSG0m` |
| vvn-call-human-agent | `NxnT2DhmXT6LxJiI` |

---

*Documentação gerada a partir dos exports JSON dos workflows n8n. Versão: 2025.*
