# FDD — Sistema de Webhooks de Notificação de Pedidos

| | |
| --- | --- |
| **Documento** | Feature Design Document — especificação de implementação |
| **Status** | Pronto para implementação, pendente da revisão de segurança (`[09:46]` Sofia) |
| **Data** | 2026-08-09 (derivado da reunião técnica de quinta-feira, 09:00–09:53 — `TRANSCRICAO.md`) |
| **Proposta de origem** | [RFC](RFC.md) · Decisões: [ADRs 001–008](adrs/README.md) |
| **Público** | Quem vai implementar. Assume o RFC lido |

---

## 1. Contexto e motivação técnica

A aplicação é um OMS em Node.js 20 + TypeScript, com Express, MySQL via Prisma 5.22 e log estruturado
com Pino. Ela **não tem hoje nenhum mecanismo de notificação externa, fila ou evento** — o que existe
é o ciclo de vida do pedido, com máquina de estados e controle transacional.

O ponto técnico que condiciona todo o desenho está em `src/modules/orders/order.service.ts`: o método
`changeStatus` (linha 126) roda dentro de uma `prisma.$transaction` (linha 131) que valida a
transição, movimenta estoque, atualiza `orders` e grava `order_status_history`. Qualquer publicação
de evento precisa entrar **dentro** desse bloco para herdar sua atomicidade, e precisa custar pouco,
porque é o caminho mais quente do domínio.

Do outro lado, a entrega é uma chamada HTTP para fora da nossa infraestrutura, com latência e
disponibilidade que não controlamos — natureza incompatível com uma transação de banco aberta. Daí a
separação em dois tempos: **publicar é síncrono e transacional; entregar é assíncrono e retentável**
([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).

---

## 2. Objetivos técnicos

1. Publicar um evento por mudança de status **na mesma transação** do `changeStatus`, sem nenhum caso
   em que o status mude e o evento não exista (`[09:40]` Bruno).
2. Entregar o evento ao endpoint do cliente em **menos de 10 segundos** no caminho feliz (`[09:02]`
   Marcos), com o polling de 2 segundos como piso de latência (`[09:09]` Diego).
3. Tolerar indisponibilidade do destino por até **~15 horas** antes de considerar a entrega
   permanentemente falha (`[09:17]` Diego).
4. Permitir ao cliente **verificar autenticidade e integridade** de cada envio, sem depender de
   segredo compartilhado global (`[09:22]` Sofia).
5. Não introduzir nenhuma dependência nem tecnologia nova no projeto (`[09:29]` Bruno).
6. Manter o `changeStatus` funcionalmente inalterado do ponto de vista de quem chama a API: mesmo
   contrato, mesmos códigos de erro, mesma semântica.

### Não são objetivos

Ordering global entre pedidos, entrega exactly-once, processamento paralelo por múltiplos workers e
notificação ativa de falhas ao cliente. Cada um tem justificativa registrada no [RFC](RFC.md) e nos
ADRs correspondentes.

---

## 3. Escopo e exclusões

**Entra:** modelagem das quatro tabelas novas; a função de publicação chamada de dentro do
`changeStatus`; o processo worker com polling, retry, backoff e DLQ; assinatura HMAC-SHA256 com
rotação; o módulo `src/modules/webhooks` com CRUD de configuração, histórico de entregas e replay
administrativo.

**Não entra** (descartado ou adiado na reunião — detalhamento no [PRD](PRD.md)): e-mail de alerta ao
cliente quando o webhook falha (`[09:37]` Larissa), dashboard visual (`[09:40]` Larissa), webhooks
de entrada (`[09:02]` Marcos), arquivamento de linhas antigas da outbox (`[09:08]` Diego) e rate
limiting de envio (`[09:39]`, em aberto).

---

## 4. Modelo de dados

Quatro tabelas novas, seguindo as convenções de `prisma/schema.prisma`: PK `String @id
@default(uuid()) @db.Char(36)`, `@@map` em snake_case e `@@index` nas colunas de consulta.

### 4.1 `webhook_endpoints` — configuração

Campos conforme `[09:21]` Bruno e Sofia: `url`, `secret`, `customer_id`, `active`, mais a lista de
status ouvidos (`[09:33]` Marcos) e o par de campos que sustenta a rotação com grace period
(`[09:21]` Sofia): `previous_secret` e `previous_secret_expires_at`. Índices em `customer_id` e
`active` — é a consulta feita dentro da transação do `changeStatus`.

### 4.2 `webhook_outbox` — eventos a entregar

`event_id` (UUID, o que vai no `X-Event-Id`), `webhook_endpoint_id`, `event_type`, `payload`
(snapshot JSON — [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)), `status`, `attempts`, `next_attempt_at`, `last_error`,
`created_at`. Índice composto em (`status`, `next_attempt_at`) e índice em `created_at`, que é a
ordem de processamento (`[09:08]` e `[09:12]` Diego).

Estados: `PENDING` → `PROCESSING` → `DELIVERED`, ou de volta a `PENDING` com `next_attempt_at`
futuro quando falha, ou `FAILED` ao esgotar as tentativas (`[09:08]` Diego).

> **Granularidade — decisão de implementação.** Grava-se **uma linha por (mudança de status ×
> endpoint interessado)**, cada uma com seu próprio `event_id`. É o que torna coerentes o
> `X-Webhook-Id` (`[09:44]` Sofia) e o retry independente por destino. Consequência a documentar no
> portal: se um mesmo cliente cadastrar dois endpoints ouvindo o mesmo status, cada um recebe um
> `event_id` distinto para a mesma mudança — a deduplicação do cliente é por endpoint, não global.

### 4.3 `webhook_deliveries` — histórico de tentativas

Uma linha por tentativa, para atender ao pedido de Marcos em `[09:34]`: resultado, payload, resposta
e tempo de resposta. Campos: `outbox_id`, `webhook_endpoint_id`, `attempt`, `http_status`,
`duration_ms`, `response_body` (truncado), `error`, `created_at`. Índice em (`webhook_endpoint_id`,
`created_at`).

### 4.4 `webhook_dead_letter` — falhas permanentes

Conforme `[09:18]` Diego — payload, motivo da falha e timestamp —, mais `event_id`,
`webhook_endpoint_id`, `attempts` e os campos de auditoria do replay (`replayed_at`, `replayed_by`),
exigidos por Sofia em `[09:36]`.

---

## 5. Fluxos detalhados

### 5.1 Publicação do evento (dentro da transação)

Acontece em `src/modules/orders/order.service.ts`, no `changeStatus`, depois do
`tx.orderStatusHistory.create` (linha 159) e antes do `findUnique` final:

```
publishWebhookEvent(tx, order, fromStatus, toStatus)
  │
  1. SELECT endpoints ativos de order.customerId cujo filtro contém toStatus
  │     └─ nenhum? retorna sem gravar nada  ........................ [09:34] Bruno
  │
  2. monta o payload (snapshot) uma vez  ........................... [09:52] Larissa
  │
  3. para cada endpoint: gera event_id (UUID) e INSERT em webhook_outbox
  │     status = PENDING, attempts = 0, next_attempt_at = agora
  │
  └─ qualquer erro aqui propaga e derruba a transação inteira  ..... [09:40] Bruno
```

A função recebe o `tx` e não injeta repositório no `OrderService` (`[09:41]` Bruno e Diego), o que
mantém intacta a assinatura do construtor (linhas 27–30).

**Payload do evento** (`[09:43]` Diego — sem os itens do pedido, de propósito):

```json
{
  "event_id": "8f14e45f-ea3d-4b2c-9c1f-77a0d0e2b6a1",
  "event_type": "order.status_changed",
  "timestamp": "2026-08-09T14:32:07.412Z",
  "order_id": "3c9a1f52-0f7e-4a1b-8b1d-6f2c9e4a7b03",
  "order_number": "ORD-000412",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "b21c7a90-5d3e-4f8a-9e6b-1c4d2a8f0e55",
  "total_cents": 149900
}
```

Os valores de `from_status` e `to_status` são os do enum `OrderStatus` de `prisma/schema.prisma`
(linhas 16–23). Quem precisar dos itens busca em `GET /api/v1/orders/:id` (`[09:43]` Diego).

### 5.2 Processamento pelo worker

```
loop, a cada 2s  ................................................ [09:09] Diego
  │
  1. SELECT * FROM webhook_outbox
       WHERE status = 'PENDING' AND next_attempt_at <= now()
       ORDER BY created_at ASC          ← a ordem por pedido vem daqui  [09:12]
       LIMIT <batch pequeno>                                            [09:08]
  │
  2. marca as linhas como PROCESSING (evita reprocesso em caso de ciclo longo)
  │
  3. para cada linha:
       ├─ carrega o endpoint; se inativo ou removido → encerra sem entregar
       ├─ verifica o tamanho do payload (limite 64KB)  ............. [09:24] Diego
       ├─ calcula a assinatura HMAC-SHA256 com a secret vigente  ... [09:22] Sofia
       ├─ POST na url do cliente, timeout de 10s  .................. [09:42] Diego
       ├─ grava uma linha em webhook_deliveries (sempre, sucesso ou falha)
       └─ 2xx → DELIVERED   |   erro/timeout → passo 5.3
```

O processo é separado da API e abre seu próprio `PrismaClient` (`[09:11]` e `[09:30]`) —
detalhamento em [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md).

### 5.3 Falha e reagendamento

```
attempts += 1
  │
  ├─ attempts < 5 → status = PENDING
  │                  next_attempt_at = agora + backoff[attempts]
  │                  backoff = [1min, 5min, 30min, 2h, 12h]  ....... [09:17] Diego
  │
  └─ attempts = 5 → status = FAILED
                     INSERT em webhook_dead_letter (payload, motivo, timestamp)  [09:18]
```

O contador e o horário da próxima tentativa vivem **na linha da outbox**, não em memória: o worker
pode reiniciar entre duas tentativas sem perder o agendamento.

### 5.4 Dead letter e replay

O replay é manual e administrativo (`[09:18]`, `[09:35]` Diego). Ele recoloca o evento na outbox
como `PENDING` com `attempts = 0` e `next_attempt_at = agora`, preservando o `event_id` original —
o cliente que já tiver recebido e processado esse evento vai deduplicá-lo ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). A linha da
DLQ é marcada com `replayed_at` e `replayed_by`, atendendo à exigência de auditoria de Sofia
(`[09:36]`).

### 5.5 Rotação de secret

`[09:21]` Sofia: a secret nova passa a valer imediatamente, a antiga vai para `previous_secret` com
`previous_secret_expires_at = agora + 24h`, e os envios passam a ser assinados com a nova. A antiga
continua válida apenas do lado do cliente, que tem essa janela para migrar o verificador. Expirado o
prazo, os campos são limpos.

---

## 6. Contratos públicos

### 6.1 Convenções herdadas da API atual

- **Prefixo**: `/api/v1` (`src/app.ts:67`).
- **Autenticação**: `Authorization: Bearer <jwt>`, via `authenticate` (`src/middlewares/auth.middleware.ts:27`).
- **Erros**: `{ "error": { "code", "message", "details"? } }`, produzido por
  `src/middlewares/error.middleware.ts:15`.
- **Listagens**: `{ "data": [...], "pagination": { page, pageSize, total, totalPages } }`, de
  `paginated()` em `src/shared/http/response.ts:22`; `pageSize` máximo 100, como em
  `listOrdersQuerySchema` (`src/modules/orders/order.schemas.ts:25`).
- **Correlação**: toda resposta traz `X-Request-Id` (`src/middlewares/request-logger.middleware.ts:8`).
- **A `secret` nunca aparece em respostas de leitura** — só na criação e na rotação.

### 6.2 `POST /api/v1/webhooks` — cadastrar

O `customerId` vai no corpo, **não** é lido do JWT: o token representa o usuário operador, não o
cliente (`[09:32]` Bruno e Larissa). A secret é gerada por nós e devolvida **uma única vez**
(`[09:31]` Marcos).

**Request**
```json
{
  "customerId": "b21c7a90-5d3e-4f8a-9e6b-1c4d2a8f0e55",
  "url": "https://atlas-comercial.example.com/integracoes/oms/webhook",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**201 Created**
```json
{
  "id": "d4f1b8c2-33a7-4e90-b5c1-9a0e7f6d2b48",
  "customerId": "b21c7a90-5d3e-4f8a-9e6b-1c4d2a8f0e55",
  "url": "https://atlas-comercial.example.com/integracoes/oms/webhook",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9Qk2mR7vXpL4tN1sB6yD8fJ3hA5cE0wZ",
  "createdAt": "2026-08-09T14:20:11.003Z"
}
```

**Status:** `201` criado · `400` `WEBHOOK_INVALID_URL` (URL não-HTTPS, `[09:23]` Sofia) ou
`VALIDATION_ERROR` · `401` sem token · `404` `NOT_FOUND` se o `customerId` não existe.

### 6.3 `GET /api/v1/webhooks?customerId=…` — listar por cliente

Pedido em `[09:33]` Bruno.

**Request** (sem corpo — parâmetros via query string: `customerId`, `page`, `pageSize`).

**200 OK**
```json
{
  "data": [
    {
      "id": "d4f1b8c2-33a7-4e90-b5c1-9a0e7f6d2b48",
      "customerId": "b21c7a90-5d3e-4f8a-9e6b-1c4d2a8f0e55",
      "url": "https://atlas-comercial.example.com/integracoes/oms/webhook",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-08-09T14:20:11.003Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**Status:** `200` · `400` `VALIDATION_ERROR` (paginação ou `customerId` inválido) · `401`.

### 6.4 `PATCH /api/v1/webhooks/:id` — editar

Aceita `url`, `events` e `active`, todos opcionais (`[09:33]` Bruno).

**Request**
```json
{
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false
}
```

**200 OK** — o recurso completo, sem a `secret`:
```json
{
  "id": "d4f1b8c2-33a7-4e90-b5c1-9a0e7f6d2b48",
  "customerId": "b21c7a90-5d3e-4f8a-9e6b-1c4d2a8f0e55",
  "url": "https://atlas-comercial.example.com/integracoes/oms/webhook",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false,
  "createdAt": "2026-08-09T14:20:11.003Z"
}
```

**Status:** `200` · `400` `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENT_FILTER` · `401` ·
`404` `WEBHOOK_NOT_FOUND`.

> Alterar `events` **não** afeta eventos já gravados na outbox — consequência direta do filtro na
> inserção ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao.md)), a destacar no portal do desenvolvedor.

### 6.5 `DELETE /api/v1/webhooks/:id` — remover

**Request** (sem corpo — id no path).

**204 No Content**, sem corpo — mesmo padrão de `OrderController.delete`
(`src/modules/orders/order.controller.ts:51`). `404` `WEBHOOK_NOT_FOUND` se não existir.

### 6.6 `POST /api/v1/webhooks/:id/secret/rotate` — rotacionar secret

**Request** (sem corpo — id no path).

**200 OK**
```json
{
  "id": "d4f1b8c2-33a7-4e90-b5c1-9a0e7f6d2b48",
  "secret": "whsec_2Hx8pQ4mT6nR9vK1yB3dF7jL5aC0sW",
  "previousSecretExpiresAt": "2026-08-10T14:41:52.118Z"
}
```

**Status:** `200` · `401` · `404` `WEBHOOK_NOT_FOUND`. A janela de 24h vem de `[09:21]` Sofia.

### 6.7 `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas

Pedido literal de Marcos em `[09:34]`: *"esses são os últimos 100 webhooks que vocês mandaram pra
mim, sucesso/falha, payload, response, tempo de resposta"*.

**Request** (sem corpo — parâmetros via query string: `page`, `pageSize`).

**200 OK**
```json
{
  "data": [
    {
      "id": "7a1c3e55-9b2f-4d6a-8e07-c1b4f2a9d380",
      "eventId": "8f14e45f-ea3d-4b2c-9c1f-77a0d0e2b6a1",
      "eventType": "order.status_changed",
      "attempt": 2,
      "outcome": "SUCCESS",
      "httpStatus": 200,
      "durationMs": 341,
      "requestPayload": { "event_id": "8f14e45f-…", "to_status": "SHIPPED" },
      "responseBody": "{\"received\":true}",
      "createdAt": "2026-08-09T14:33:09.782Z"
    },
    {
      "id": "1d8b6f04-2c7a-4913-b5e8-30af7c6d9152",
      "eventId": "8f14e45f-ea3d-4b2c-9c1f-77a0d0e2b6a1",
      "eventType": "order.status_changed",
      "attempt": 1,
      "outcome": "FAILURE",
      "httpStatus": null,
      "durationMs": 10000,
      "requestPayload": { "event_id": "8f14e45f-…", "to_status": "SHIPPED" },
      "responseBody": null,
      "error": "WEBHOOK_DELIVERY_TIMEOUT",
      "createdAt": "2026-08-09T14:32:17.455Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

**Status:** `200` · `401` · `404` `WEBHOOK_NOT_FOUND`.

### 6.8 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — reprocessar

Path definido por Diego em `[09:35]`. **Exige role `ADMIN`** (`[09:36]` Sofia e Larissa), aplicada
com o `requireRole` existente (`src/middlewares/auth.middleware.ts:49`).

**Request** (sem corpo — id no path).

**202 Accepted**
```json
{
  "deadLetterId": "5e2f9a13-7c04-4b8d-a1e6-92f3c7b5d840",
  "eventId": "8f14e45f-ea3d-4b2c-9c1f-77a0d0e2b6a1",
  "status": "PENDING",
  "replayedBy": "0c7d4a19-6b32-4e58-9f01-2d8a5c3b7e64",
  "replayedAt": "2026-08-09T15:02:44.910Z"
}
```

**Status:** `202` reenfileirado · `401` · **`403` com código `FORBIDDEN`** · `404`
`WEBHOOK_DEAD_LETTER_NOT_FOUND` · `409` `WEBHOOK_ALREADY_REPLAYED`.

> O `403` **não** tem código `WEBHOOK_*`: ele é emitido pelo `requireRole`, que lança
> `ForbiddenError` com código `FORBIDDEN` (`src/shared/errors/http-errors.ts:21`). Reusar o
> middleware ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) implica aceitar o código dele — criar um código próprio exigiria
> duplicar lógica de autorização, o que a decisão de reuso rejeita.

### 6.9 Contrato de saída — o que o cliente recebe

```http
POST /integracoes/oms/webhook HTTP/1.1
Host: atlas-comercial.example.com
Content-Type: application/json
X-Event-Id: 8f14e45f-ea3d-4b2c-9c1f-77a0d0e2b6a1
X-Webhook-Id: d4f1b8c2-33a7-4e90-b5c1-9a0e7f6d2b48
X-Timestamp: 2026-08-09T14:32:07.412Z
X-Signature: sha256=1f3a…  (hex do HMAC-SHA256 do corpo, com a secret do endpoint)
```

Headers conforme `[09:44]` Diego e Sofia; assinatura conforme [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md). Corpo: o payload da
seção 5.1.

**Semântica esperada do cliente:** qualquer `2xx` é sucesso. Qualquer outro status, erro de conexão
ou ausência de resposta em 10 segundos é falha e agenda retry (`[09:42]` Diego). O corpo da resposta
é registrado, mas não interpretado. O cliente **deve** deduplicar por `X-Event-Id` (`[09:25]` Diego).

> **Ponto para a revisão de segurança da Sofia (`[09:46]`).** A reunião definiu assinar "o payload"
> (`[09:20]`) e enviar `X-Timestamp` para o cliente detectar replay (`[09:44]`), mas não disse se o
> timestamp entra no material assinado. Se ficar de fora, um atacante que capture um envio válido
> pode reenviá-lo alterando o header. **Recomendação:** assinar a concatenação
> `X-Timestamp + "." + corpo`, como fazem Stripe e GitHub — a mesma referência que embasou o
> [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md). Decisão a fechar na revisão, antes do deploy.

---

## 7. Matriz de erros

Todos estendem `AppError` (`src/shared/errors/app-error.ts`) e são serializados sem alteração pelo
error middleware existente (`[09:29]` Bruno). Prefixo `WEBHOOK_` conforme `[09:29]` Larissa.

| Código | HTTP | Classe base | Quando ocorre | Fonte |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `NotFoundError` | Endpoint inexistente em qualquer rota `/webhooks/:id` | `[09:28]` Bruno |
| `WEBHOOK_INVALID_URL` | 400 | `ValidationError` | URL ausente, malformada ou com esquema `http` | `[09:23]` Sofia |
| `WEBHOOK_INVALID_EVENT_FILTER` | 400 | `ValidationError` | Lista de status vazia ou com valor fora do enum `OrderStatus` | `[09:33]`–`[09:34]`; `prisma/schema.prisma:16-23` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `NotFoundError` | Replay de um id que não existe na DLQ | `[09:35]` Diego |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | `ConflictError` | Replay de uma linha de DLQ já reprocessada | Decorrência da auditoria de replay, `[09:36]` Sofia |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — | `AppError` | Payload acima de 64KB: a entrega falha, não é truncada | `[09:23]`–`[09:24]` Sofia e Diego |
| `WEBHOOK_DELIVERY_TIMEOUT` | — | `AppError` | Destino não respondeu em 10s | `[09:42]` Diego |
| `WEBHOOK_DELIVERY_FAILED` | — | `AppError` | Resposta não-2xx ou erro de conexão | `[09:15]` Diego |

Os três últimos ocorrem **dentro do worker**, não em uma requisição HTTP: não viram resposta de API,
e sim o campo `error` da linha em `webhook_deliveries` e o motivo registrado na DLQ. Estão na matriz
porque compartilham o mesmo vocabulário de códigos.

**Códigos que deliberadamente não existem.** Bruno citou `WEBHOOK_SECRET_REQUIRED` como exemplo em
`[09:28]`, mas ele não cabe no desenho final: a secret é **gerada pelo sistema** e nunca informada
pelo cliente (`[09:31]` Marcos), então não há requisição em que ela possa faltar. Da mesma forma, o
`403` do replay usa `FORBIDDEN`, do middleware reusado (seção 6.8).

---

## 8. Estratégias de resiliência

| Mecanismo | Configuração | Origem |
| --- | --- | --- |
| Timeout da chamada HTTP | 10 segundos, tratado como falha | `[09:42]` Diego |
| Tentativas | 5 no total | `[09:15]`–`[09:16]` Diego |
| Backoff | 1min → 5min → 30min → 2h → 12h (~15h de janela) — [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | `[09:17]` Diego |
| Estado terminal | `webhook_dead_letter`, com replay manual `ADMIN` | `[09:18]`, `[09:36]` |
| Atomicidade | Publicação dentro da transação de `changeStatus` | `[09:40]` Bruno |
| Idempotência | `X-Event-Id` estável entre tentativas e no replay | `[09:25]` Diego |
| Reinício do worker | Contador e `next_attempt_at` persistidos na linha; nada em memória | Decorrência de [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Shutdown gracioso | `SIGINT`/`SIGTERM` encerram o ciclo atual antes de sair, como em `src/server.ts:13-21` | `src/server.ts` |

**Fallback não existe por decisão.** Não há canal alternativo de notificação: o e-mail de alerta foi
adiado (`[09:37]` Larissa) e o dashboard ficou fora de escopo (`[09:40]`). O único caminho de
recuperação depois da DLQ é o replay manual — o que torna a observabilidade abaixo um requisito, e
não um extra.

---

## 9. Observabilidade

### Métricas

| Métrica | Tipo | Para que serve |
| --- | --- | --- |
| `webhook_outbox_pending` | gauge | Profundidade da fila; se cresce sem parar, o worker não está dando conta |
| `webhook_event_lag_seconds` | histograma | `created_at` → entrega. **É a métrica do SLA de 10 segundos** (`[09:02]` Marcos) |
| `webhook_delivery_attempts_total` | contador por `outcome` e `attempt` | Taxa de sucesso na primeira tentativa versus nas seguintes |
| `webhook_delivery_duration_ms` | histograma por endpoint | Identifica o cliente lento antes de ele estourar o timeout |
| `webhook_dead_letter_total` | contador | **A mais crítica**: sem e-mail nem dashboard, é o único sinal de que há eventos parados |

### Logs

Pino, com os mesmos padrões de `src/shared/logger/index.ts` e nomes de evento em snake_case, como já
se faz em `'http_request'` (`request-logger.middleware.ts:23`) e `'server_started'` (`server.ts:10`):
`webhook_event_published`, `webhook_delivery_succeeded`, `webhook_delivery_failed`,
`webhook_dead_lettered` e `webhook_replayed` — este último carregando o `userId` de quem executou,
que é a auditoria exigida por Sofia em `[09:36]`.

> **Ajuste obrigatório na configuração do logger.** O `redact.paths` atual
> (`src/shared/logger/index.ts:4-11`) cobre `authorization`, `cookie`, `*.password`,
> `*.passwordHash`, `*.token` e `*.accessToken` — **não cobre `secret`**. Sem acrescentar `*.secret`
> e `*.previousSecret`, qualquer log do objeto de configuração expõe a chave de assinatura. É
> exatamente o acidente que Diego relatou ter acontecido com um cliente (`[09:22]`).

### Tracing

O projeto **não tem stack de tracing distribuído** — não há OpenTelemetry nem equivalente em
`package.json`, e introduzir um contraria a decisão de não adicionar dependências (`[09:29]` Bruno).
A correlação disponível é o `X-Request-Id`, gerado ou propagado em
`src/middlewares/request-logger.middleware.ts:6`.

**Proposta:** persistir na linha da outbox o `request_id` da requisição que originou a mudança de
status e repeti-lo em todos os logs do worker referentes àquele evento. Isso encadeia
`PATCH /orders/:id/status` → publicação → cada tentativa de entrega em uma única busca por
`requestId`, atravessando os dois processos sem nenhuma biblioteca nova. Tracing distribuído de
verdade fica como evolução, junto da discussão de escala (questão em aberto nº 2 do [RFC](RFC.md)).

---

## 10. Integração com o sistema existente

| Arquivo | O que muda | Detalhe |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | **Única alteração de lógica no código existente.** Dentro da transação de `changeStatus` (linha 131), após o `tx.orderStatusHistory.create` (linha 159), entra `publishWebhookEvent(tx, order, fromStatus, toStatus)` | Recebe o `tx`, não injeta repositório: o construtor (linhas 27–30) permanece com `OrderRepository` e `PrismaClient` (`[09:41]` Bruno e Diego) |
| `src/modules/orders/order.status.ts` | Nenhuma alteração | Fonte de verdade das transições (linhas 3–10); o filtro de eventos valida contra os mesmos valores. Note que `DELIVERED` e `CANCELLED` são terminais (`isTerminal`, linha 20) — não geram eventos posteriores |
| `src/shared/errors/app-error.ts` | Nenhuma alteração | `AppError(message, statusCode, errorCode, details)` (linhas 3–16) é a base dos erros `WEBHOOK_*` |
| `src/shared/errors/http-errors.ts` | Nenhuma alteração | `InvalidStatusTransitionError` (linha 45) e `InsufficientStockError` (linha 55) são o molde: subclasse de `ConflictError`/`NotFoundError` fixando o código |
| `src/middlewares/error.middleware.ts` | **Nenhuma alteração** | Despacha por `instanceof AppError` (linha 15); os erros novos já saem no formato padrão (`[09:29]` Bruno) |
| `src/middlewares/auth.middleware.ts` | Nenhuma alteração | `authenticate` (linha 27) em todas as rotas; `requireRole('ADMIN')` (linha 49) só no replay (`[09:36]`) |
| `src/middlewares/validate.middleware.ts` | Nenhuma alteração | `validate({ body, params, query })` valida os schemas Zod do módulo, como em `order.routes.ts:16-24` |
| `src/routes/index.ts` | **Duas linhas**: importar `buildWebhookRouter` e registrar `router.use('/webhooks', …)` em `buildApiRouter` (linhas 21–31) | O router de admin entra sob `/admin/webhooks` |
| `src/app.ts` | Instanciar o controller de webhooks em `buildControllers` (linhas 26–53), no mesmo padrão dos demais | Nenhuma mudança estrutural |
| `src/shared/logger/index.ts` | **Acrescentar `*.secret` e `*.previousSecret` ao `redact.paths`** (linhas 4–11) | Ver a nota da seção 9 |
| `src/shared/http/response.ts` | Nenhuma alteração | `paginated()` (linha 22) serve listagem e histórico de entregas |
| `src/config/database.ts` | Nenhuma alteração | O worker chama `createPrismaClient()` (linha 4) em vez de importar o singleton `prisma` (linha 10) — `PrismaClient` é por processo (`[09:30]` Bruno) |
| `src/config/env.ts` | Novas variáveis validadas no `envSchema` (linhas 3–10): intervalo de polling, tamanho do batch e timeout HTTP | O padrão do arquivo é falhar rápido: env inválida chama `process.exit(1)` (linha 22) |
| `src/server.ts` | Nenhuma alteração | Modelo para o novo `src/worker.ts`: bootstrap, log de início e shutdown em `SIGINT`/`SIGTERM` (linhas 6–27) |
| `prisma/schema.prisma` | Quatro modelos novos e uma migration | Seguindo `@id @default(uuid()) @db.Char(36)`, `@@map` snake_case e `@@index`; o enum `OrderStatus` (linhas 16–23) é reusado no filtro |
| `package.json` | Script `worker` novo, ao lado de `dev` (linha 11) e `start` (linha 13) | Nenhuma dependência nova — ver seção 11 |

### Arquivos novos

```
src/worker.ts                                  ← entry-point do processo  [09:11]
src/modules/webhooks/
  webhook.controller.ts   webhook.service.ts   webhook.repository.ts
  webhook.routes.ts       webhook.schemas.ts
  webhook.worker.ts       ← loop de polling e entrega               [09:28]
  webhook.signer.ts       ← HMAC-SHA256                             [09:22]
  webhook.publisher.ts    ← publishWebhookEvent(tx, …)              [09:41]
  webhook.errors.ts       ← erros WEBHOOK_*                         [09:28]
```

---

## 11. Dependências e compatibilidade

**Nenhuma dependência nova**, e isso é viável de fato, não só desejável:

- **HMAC-SHA256** sai do módulo nativo `node:crypto` — nada a instalar.
- **Chamada HTTP com timeout** usa o `fetch` global do Node, disponível porque o projeto exige
  Node ≥ 20 (`package.json:7-9`).
- **UUID** já é dependência declarada (`uuid` 11.0.3, `package.json:32`) e já é usada em
  `src/middlewares/request-logger.middleware.ts:2`.
- **Validação** com o `zod` 3.23.8 existente; **log** com o `pino` 9.5.0 existente.

**Compatibilidade com o que já roda:**

- A API pública atual não muda. `PATCH /api/v1/orders/:id/status` mantém request, response e códigos
  de erro; o único efeito observável é um acréscimo marginal de latência pela leitura e escrita a
  mais dentro da transação.
- Clientes sem webhook cadastrado não sofrem nenhum impacto: sem endpoint interessado, nada é
  gravado ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao.md)).
- A migration só cria tabelas novas; nenhuma tabela existente é alterada.
- **Ordem de deploy:** migration → API → worker. Subir o worker antes da migration o faria falhar
  ao consultar tabelas inexistentes; subir a API antes do worker apenas acumula eventos pendentes,
  que são processados assim que o worker entra.

---

## 12. Critérios de aceite técnicos

1. Um `changeStatus` que sofre rollback (por exemplo, por `InsufficientStockError`) **não** deixa
   linha na `webhook_outbox` — teste de integração explícito.
2. Um `changeStatus` bem-sucedido, com endpoint ativo ouvindo aquele status, grava exatamente uma
   linha por endpoint interessado, com `event_id` distinto.
3. Nenhuma linha é gravada quando nenhum endpoint do cliente ouve aquele status (`[09:34]`).
4. Do commit até a entrega bem-sucedida decorrem **menos de 10 segundos** em ambiente de teste com o
   destino respondendo normalmente (`[09:02]`).
5. A assinatura enviada em `X-Signature` é reproduzível por um verificador independente que tenha a
   secret e o corpo bruto.
6. Um destino que responde 500 é retentado exatamente 5 vezes, nos intervalos 1m/5m/30m/2h/12h, e
   depois aparece em `webhook_dead_letter` (`[09:17]`).
7. Um destino que não responde em 10 segundos é tratado como falha, não como sucesso (`[09:42]`).
8. O payload entregue reflete o estado do pedido no momento da mudança, mesmo que o pedido tenha
   avançado de status antes da entrega ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)).
9. Todas as tentativas de um mesmo evento carregam o mesmo `X-Event-Id`, inclusive após replay de DLQ.
10. O replay responde `403` para token com role `OPERATOR` e registra `userId` no log quando executado
    por `ADMIN` (`[09:36]`).
11. Cadastro com URL `http://` é recusado com `400` e código `WEBHOOK_INVALID_URL` (`[09:23]`).
12. Nenhum log, em nenhum nível, contém o valor de uma secret (seção 9).
13. `src/middlewares/error.middleware.ts` permanece sem alterações e ainda assim serializa
    corretamente todos os erros `WEBHOOK_*` (`[09:29]`).
14. Reiniciar o worker no meio de uma janela de backoff não antecipa nem perde a tentativa agendada.

---

## 13. Riscos técnicos e mitigação

| Risco | Mitigação |
| --- | --- |
| A leitura extra em `webhook_endpoints` dentro da transação de `changeStatus` aumenta o tempo de lock no caminho mais quente do sistema | Consulta indexada por (`customer_id`, `active`), retornando poucas linhas; medir a duração da transação antes e depois em ambiente de carga |
| Uma linha travada em `PROCESSING` (worker morto no meio do envio) nunca é reprocessada | Tratar como pendente toda linha em `PROCESSING` com `updated_at` mais antigo que um limiar; a duplicata resultante é coberta pelo at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Um cliente lento consome o ciclo do worker e atrasa a entrega para todos os demais | Timeout de 10s limita o dano por evento; a métrica `webhook_delivery_duration_ms` por endpoint identifica o culpado. Rate limiting segue em aberto (`[09:39]`) |
| Crescimento indefinido de `webhook_outbox` e `webhook_deliveries`, já que o arquivamento ficou fora de escopo (`[09:08]`) | Monitorar `webhook_outbox_pending` e o tamanho das tabelas; o arquivamento entra como trabalho futuro, com o critério de disparo definido pela observação |
| Secret vazada em log apesar da redaction — por exemplo, ao logar o objeto inteiro em um `catch` | Regra de revisão de código no módulo, mais o critério de aceite nº 12 e a revisão de segurança de Sofia (`[09:46]`) |
| Replay em massa após um incidente sobrecarrega um cliente que acabou de voltar | O replay é manual e um a um (`[09:18]`); um replay em lote só deve existir junto com a decisão de rate limiting |
| Alterar `events` ou desativar um endpoint não afeta eventos já enfileirados, gerando entrega "indesejada" | Comportamento documentado no portal do desenvolvedor e na seção 6.4; consequência aceita em [ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao.md) |
