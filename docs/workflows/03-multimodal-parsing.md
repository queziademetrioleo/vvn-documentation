# Workflow 03 — Multimodal WhatsApp Parsing

**Nome no n8n:** `vvn-multimodal-whatsapp-parsing`
**Arquivo:** `vvn-multimodal-whatsapp-parsing.json`
**Tipo:** Sub-workflow (chamado via Execute Workflow)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Normaliza qualquer tipo de mensagem recebida do WhatsApp em **texto puro**, para que o restante do sistema trate apenas strings. Suporta: texto, imagem, áudio e documento (PDF/Word/etc).

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n(executeWorkflowTrigger)"]
    START --> QT["Switch: Question Type\nRoteamento por tipo de mídia"]

    QT -- "text" --> SET_TEXT["Set Text Message\nmessages[0].text.body"]
    QT -- "image" --> GET_IMG["WhatsApp: Get image URL"]
    QT -- "audio" --> GET_AUD["WhatsApp: Get audio URL"]
    QT -- "document" --> GET_DOC["WhatsApp: Get document URL"]

    GET_IMG --> DL_IMG["HTTP: Download image\n(binary)"]
    GET_AUD --> DL_AUD["HTTP: Download audio\n(binary)"]
    GET_DOC --> DL_DOC["HTTP: Download document\n(binary)"]

    DL_IMG --> ANALYZE_IMG["Gemini: Analyze image\n(transcrição + descrição)"]
    DL_AUD --> ANALYZE_AUD["Gemini: Analyze audio\n(transcrição)"]
    DL_DOC --> ANALYZE_DOC["Gemini: Analyze document\n(extração de texto)"]

    SET_TEXT --> PARSE["Code: Parse Answer\n(normaliza output → textMessage)"]
    ANALYZE_IMG --> PARSE
    ANALYZE_AUD --> PARSE
    ANALYZE_DOC --> PARSE
```

---

## Tipos de Mensagem Suportados

| Tipo | WhatsApp API Type | Processamento | Output |
|------|------------------|---------------|--------|
| Texto | `text` | Extração direta de `messages[0].text.body` | string |
| Imagem | `image` | Download binário → Gemini Vision | `{ transcriptImage: "..." }` |
| Áudio | `audio` | Download binário → Gemini Audio | `{ transcriptAudio: "..." }` |
| Documento | `document` | Download binário → Gemini Document | `{ transcriptDocument: "..." }` |

---

## Node: `Parse Answer`

O code node normaliza o output dos modelos Gemini (que retornam JSON em markdown code blocks) para um formato consistente:

```javascript
// Remove marcações ```json e ```
const cleaned = raw.trim()
    .replace(/^```json\s*/i, '')
    .replace(/^```/, '')
    .replace(/```$/, '');

const parsed = JSON.parse(cleaned);

// Detecta tipo pelo campo presente no JSON
let type = 'unknown';
if ('transcriptImage' in parsed) type = 'image';
else if ('transcriptAudio' in parsed) type = 'audio';
else if ('transcriptDocument' in parsed) type = 'document';
```

### Output do Parse Answer
```json
{
  "textMessage": "Transcrição ou texto da mensagem",
  "type": "text | image | audio | document"
}
```

---

## Integração com Gemini (Multimodal)

O workflow usa o node `@n8n/n8n-nodes-langchain.googleGemini` com capacidade multimodal para:
- **Análise de imagem:** Descreve e transcreve texto da imagem
- **Análise de áudio:** Transcreve o áudio para texto
- **Análise de documento:** Extrai o conteúdo textual do PDF/documento

---

## Inputs Esperados

O payload completo do WhatsApp é recebido pelo `Start`, incluindo a estrutura:
```json
{
  "messages": [{
    "type": "text | image | audio | document",
    "text": { "body": "..." },
    "image": { "id": "..." },
    "audio": { "id": "..." },
    "document": { "id": "..." }
  }]
}
```

---

## Output

```json
{
  "textMessage": "Conteúdo normalizado em texto",
  "type": "text"
}
```

---

## Posição na Arquitetura

```
vnn_whatsapp-trigger
    └── Chama: vvn-multimodal-whatsapp-parsing
            └── Retorna textMessage para o trigger
                    └── Segue para Customer Registration → resolve-chat-session → vvn-agent
```
