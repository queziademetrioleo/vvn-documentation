# Workflow 12 — FAQ Agent (Gemini RAG)

**Nome no n8n:** `vvn-gemini copy` (também referenciado como `vvn-faq-agent`)
**Arquivo:** `vvn-gemini copy.json`
**ID n8n:** `MMKkaFAaUAePczkK` (vvn-faq-agent)
**Tipo:** Workflow híbrido (RAG Agent + avaliação de qualidade + upload de base)
**Triggers:** `formTrigger` (upload), `chatTrigger` (consulta interativa), `evaluationTrigger` (avaliação), `manualTrigger`

---

## Responsabilidade

Implementa a **base de conhecimento** do sistema VVN usando **Gemini File Search** (RAG nativo do Gemini). Contém três funcionalidades distintas:

1. **RAG Agent**: Responde perguntas com base nos documentos indexados no Gemini File Store
2. **Upload de Documentos**: Permite enviar novos documentos para a base via formulário
3. **Avaliação de Qualidade**: Pipeline de avaliação automática das respostas usando dataset + métricas

---

## Diagrama do Fluxo

```mermaid
flowchart LR
    subgraph CONSULTA["Consulta (RAG)"]
        CHAT_TRG["💬 When chat message received"] --> RAG["🤖 RAG Agent\n(Gemini 2.5 Flash)"]
        KB["httpRequestTool: Knowledge Base\nGemini File Search API"] --> RAG
        GEMINI_RAG["Google Gemini Chat Model"] --> RAG
    end

    subgraph UPLOAD["Upload de Documentos"]
        FORM["📋 On form submission\n(upload de arquivo)"] --> LOOP["SplitInBatches: Loop Over Items"]
        MANUAL["▶️ When clicking Execute\n(setup manual)"] --> CREATE_STORE["HTTP POST: Create File Store\n/v1beta/fileSearchStores"]
        LOOP --> UPLOAD_FILE["HTTP POST: Upload File\n/upload/v1beta/files"]
        UPLOAD_FILE --> IMPORT_FILE["HTTP POST: Import File\n/v1beta/fileSearchStores/vvnfaq-aanbbbskhejk:importFile"]
    end

    subgraph AVALIACAO["Avaliação de Qualidade"]
        EVAL_TRG["📊 When fetching a dataset row"] --> EVAL_AGENT["🤖 Eval Agent\n(OpenRouter)"]
        KB1["httpRequestTool: Knowledge Base1\nGemini File Search API"] --> EVAL_AGENT
        OR1["OpenRouter1"] --> EVAL_AGENT
        EVAL_AGENT --> EVAL["Evaluation: Evaluation"]
        GPT_EVAL["GPT (OpenRouter)"] --> EVAL
        EVAL --> METRICS["Evaluation: Set Metrics"]
    end
```

---

## Gemini File Search (Base de Conhecimento)

O RAG utiliza a **API nativa do Gemini** para busca semântica em documentos indexados:

### File Store
```
ID: vvnfaq-aanbbbskhejk
Tipo: fileSearchStore
```

### Endpoint de Consulta
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent

Body (com File Search):
{
  "contents": [{ "parts": [{ "text": "{query}" }] }],
  "tools": [{ "fileSearch": { "fileSearchStoreId": "vvnfaq-aanbbbskhejk" } }]
}
```

### Upload de Arquivo
```
POST https://generativelanguage.googleapis.com/upload/v1beta/files
Content-Type: multipart/form-data
```

### Importar para o Store
```
POST https://generativelanguage.googleapis.com/v1beta/fileSearchStores/vvnfaq-aanbbbskhejk:importFile
```

### Criar File Store (setup inicial)
```
POST https://generativelanguage.googleapis.com/v1beta/fileSearchStores
```

---

## System Prompt do RAG Agent

```
You are a helpful RAG agent. Your job is to answer the user's question
using your Knowledge Base tool to make sure all of your answers are
grounded in truth. Please cite your sources when you're giving your answers.

When you are sending a query to the Knowledge Base tool, only send over
text. No punctuation, quotation marks, or new lines.
```

---

## Pipeline de Avaliação de Qualidade

O workflow inclui um pipeline de avaliação automática para medir a qualidade das respostas:

| Componente | Função |
|-----------|--------|
| `When fetching a dataset row` | Trigger de avaliação (carrega dataset) |
| `Eval Agent` | Gera resposta usando a base de conhecimento |
| `Evaluation` | Compara resposta com esperado |
| `Set Metrics` | Registra métricas (relevância, precisão, etc.) |
| `GPT` | Modelo avaliador (OpenRouter) |

---

## Inputs Esperados (quando chamado como FAQ Agent pelo vvn-agent)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `query` | string | Pergunta para a base de conhecimento |
| `sessionId` | string | ID da sessão (para contexto) |

---

## Output

```json
{
  "response": "A resposta fundamentada na base de conhecimento, com citação de fonte"
}
```

---

## Gestão da Base de Conhecimento

### Adicionar documento
1. Acessar o formulário (`formTrigger`)
2. Fazer upload do arquivo (PDF, DOCX, TXT, etc.)
3. O workflow faz upload para a API Gemini Files
4. Importa o arquivo para o File Store `vvnfaq-aanbbbskhejk`

### Setup inicial (uma única vez)
1. Executar manualmente o workflow
2. O node `Create File Store` cria o store na API Gemini

---

## Posição na Arquitetura

```
vvn-agent (tool: faq-agent)
    └── vvn-faq-agent (ID: MMKkaFAaUAePczkK)
            └── Gemini File Search API
                    └── Documents indexados (FAQ da Vivo VVN)
```
