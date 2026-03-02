# Workflow 08 — Update User Profile

**Nome no n8n:** `vvn-update-user-profile`
**Arquivo:** `vvn-update-user-profile.json`
**Tipo:** Sub-workflow (chamado pelo profile-agent como tool)
**Trigger:** `executeWorkflowTrigger`

---

## Responsabilidade

Persiste os dados de perfil do cliente em dois sistemas:
1. **Firestore** — atualiza o documento `clients/{clientId}` com nome, e-mail e motivo
2. **Pipedrive CRM** — cria ou atualiza o contato, gera nota de atividade e vincula à organização pelo domínio do e-mail

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    START["⚡ Start\n{clientId, clientName, clientEmail, firstContactReason}"]
    START --> SEARCH["Pipedrive: Search a person\n(busca por e-mail)"]
    SEARCH --> EXISTS["Switch: User exists\n(encontrado vs não encontrado)"]

    EXISTS -- "não encontrado" --> CREATE_PD["Pipedrive: Create a person\n{name, email}"]
    CREATE_PD --> GEN_NOTE["Code: Generate Note\n(HTML formatado da atividade)"]
    CREATE_PD --> GET_ORGS["Pipedrive: Get many organizations\n(lista todas as orgs)"]

    GET_ORGS --> FILTER["Code: Filter\n(encontra org pelo domínio do email)"]
    FILTER --> UPDATE_PD["Pipedrive: Update a person\n(vincula à organização)"]

    GEN_NOTE --> CREATE_ACT["Pipedrive: Create an activity\n(nota com dados do primeiro contato)"]

    EXISTS -- "encontrado" --> GROUP["Set: Grouping\n(agrupa paths)"]
    CREATE_ACT --> GROUP
    UPDATE_PD --> GROUP

    GROUP --> PREP["Code: Prepare payload\n(resolve pipedriveId de create ou search)"]
    PREP --> UPDATE_FS["Firestore: Update User Profile Fields\nUpsert clients/{clientId}\nclientName, clientEmail, firstContactReason, pipedriveId"]
```

---

## Operações Firestore

```
Coleção: clients/{clientId}
Operação: upsert
Campos:
  clientName: {string}
  clientEmail: {string}
  firstContactReason: {string}
  pipedriveId: {integer}
```

---

## Operações Pipedrive

### Busca de pessoa
```
Operação: Search a person
Filtro: por e-mail (clientEmail)
```

### Criação de pessoa (se não existir)
```
Operação: Create a person
Dados: { name: clientName, email: [{ value: clientEmail, primary: true }] }
```

### Vinculação à organização
```
Lógica: extrai domínio do e-mail → compara com campo custom cb911d99d1d46cc8a590d001ec847de5b6651831 (domain)
Operação: Update a person → org_id = id da organização encontrada
```

### Criação de atividade (nota)
```
Operação: Create an activity
Conteúdo: Nota HTML com:
  - Nome do cliente
  - E-mail
  - Motivo do primeiro contato
  - Data/hora (formatada em pt-BR)
```

---

## Geração da Nota Pipedrive (`Generate Note`)

```javascript
const mdToHtml = (text) => {
  let x = escapeHtml(text ?? '');
  x = x.replace(/\*\*([^*]+)\*\*/g, '<b>$1</b>');
  x = x.replace(/\*([^*]+)\*/g, '<b>$1</b>');
  x = x.replace(/_([^_]+)_/g, '<i>$1</i>');
  x = x.replace(/~([^~]+)~/g, '<s>$1</s>');
  return x.replace(/\n/g, '<br>');
};
// Gera HTML estruturado com dados do cliente e motivo do contato
```

---

## Resolução do `pipedriveId`

```javascript
let pipedriveId;
try {
  pipedriveId = $('Search a person').first().json.item.id;  // pessoa existente
} catch (error) {
  pipedriveId = $("Create a person").first().json.id;       // pessoa criada
}
```

---

## Inputs Esperados (via Start)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `clientId` | string | Número WhatsApp (chave Firestore) |
| `clientName` | string | Nome completo do cliente |
| `clientEmail` | string | E-mail (usado para busca no Pipedrive) |
| `firstContactReason` | string | Motivo declarado do contato |

---

## Outputs

Não retorna dado explícito (confirmação implícita pelo sucesso da operação Firestore).

---

## Posição na Arquitetura

```
vvn-profile-agent (tool: update-user-Info)
    └── vvn-update-user-profile
            ├── Pipedrive: Search/Create person + Create activity + Update (org)
            └── Firestore: Upsert clients/{clientId}
```
