# Workflow 05 — Manage Session

**Nome no n8n:** `vvn-manage-session`
**Arquivo:** `vvn-manage-session.json`
**Tipo:** Workflow agendado (scheduler)
**Trigger:** `scheduleTrigger`

---

## Responsabilidade

Monitora periodicamente todas as sessões ativas e decide a ação necessária com base no tempo de inatividade do cliente:
- **Nudge** (10 min de inatividade): Envia mensagem perguntando se o cliente ainda está presente
- **Encerrar** (30 min de inatividade): Encerra a sessão automaticamente

---

## Diagrama do Fluxo

```mermaid
flowchart TD
    CRON["⏰ Schedule Session Trigger"] --> ENV["Set: Env Session\ntimeToNudgeUser=10\ntimeToEndSession=30"]
    ENV --> GET_CLIENTS["Firestore: Get all clients\nwith active session\n(query: activeChatSessionId != null)"]
    GET_CLIENTS --> LOOP["SplitInBatches: Loop Over Users"]
    LOOP --> GET_SESSION["Firestore: Get session\nclients/{clientId}/chat_sessions\n(filtra pela sessão ativa)"]
    GET_SESSION --> GET_ACTION["Code: Get action\n(calcula tempo de inatividade)"]
    GET_ACTION --> CALL_HANDLE["Execute: Call handle-session\n(action: nudge | close | noop)"]
    CALL_HANDLE --> LOOP
```

---

## Lógica de Decisão (`Get action`)

```javascript
const NUDGE_MIN = 10;  // minutos até enviar nudge
const CLOSE_MIN = 30;  // minutos até encerrar sessão
const now = Date.now();

// Converte timestamps com suporte a segundos e milissegundos
function toMs(v) {
  if (typeof v === 'number') return v < 1e12 ? v * 1000 : v;
  // ... lida com strings, ISO, etc.
}

const lastActivity = toMs(session.lastActivityAt);
const nudgeSent = toMs(session.nudge10SentAt);

const minutesSinceActivity = (now - lastActivity) / 60000;
const minutesSinceNudge = nudgeSent ? (now - nudgeSent) / 60000 : Infinity;

let action;
if (minutesSinceActivity >= CLOSE_MIN || minutesSinceNudge >= CLOSE_MIN) {
  action = "close";
} else if (minutesSinceActivity >= NUDGE_MIN && !nudgeSent) {
  action = "nudge";
} else {
  action = "noop";
}
```

---

## Thresholds de Inatividade

| Threshold | Valor | Configurado em |
|-----------|-------|----------------|
| `timeToNudgeUser` | 10 minutos | `Env Session` node |
| `timeToEndSession` | 30 minutos | `Env Session` node |

---

## Consulta Firestore

**Clientes com sessão ativa:**
```
Coleção: clients
Operação: query
Filtro: activeChatSessionId != null (ou != "null")
```

**Sessão ativa do cliente:**
```
Coleção: clients/{clientId}/chat_sessions
Operação: getAll
Filtro: sessionId == activeChatSessionId do cliente
```

---

## Payload para `handle-session`

```json
{
  "clientId": "5521987496026",
  "sessionId": "abc123sessionId",
  "action": "nudge | close | noop"
}
```

---

## Frequência de Execução

O `Schedule Session Trigger` é configurado para executar em intervalos regulares (recomendado: a cada 5 minutos para precisão dos thresholds de 10 e 30 minutos).

---

## Posição na Arquitetura

```
[⏰ Schedule Trigger]
    └── vvn-manage-session
            └── Chama: vvn-handle-session (para cada cliente ativo)
```

---

## Observações

- O loop `SplitInBatches` processa clientes um a um para evitar sobrecarga
- O workflow é tolerante a sessões sem `nudge10SentAt` (trata como `0`)
- A ação `noop` não chama o handle-session, poupando recursos
