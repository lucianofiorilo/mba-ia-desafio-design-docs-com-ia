# ADR-007 — Snapshot do payload gravado na inserção na outbox

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53 — decidido no bloco final, após a saída de Marcos e Sofia)
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior de Plataforma), Bruno (Eng. Pleno de Pedidos)
- **Trechos da transcrição:** `[09:51]`–`[09:52]`, com base no formato definido em `[09:43]`
- **Decisões relacionadas:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

Definida a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), restava dizer **o que** cada linha guarda. Bruno levantou a dúvida no
fechamento da call: *"o evento da outbox guarda o payload renderizado já, ou guarda só order_id e
renderiza na hora do envio?"* (`[09:51]`).

A pergunta importa porque existe um intervalo — potencialmente longo — entre o instante em que o
evento nasce e o instante em que ele é entregue. No caminho feliz esse intervalo é de até 2 segundos
([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)), mas com a política de retry do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) a última tentativa pode acontecer cerca de
**15 horas** depois da primeira falha, e um replay de DLQ pode ocorrer dias depois. Nesse meio-tempo
o pedido continua vivo: a máquina de estados em `src/modules/orders/order.status.ts` permite a
cadeia `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, e cada passo dispara um novo
`changeStatus`.

## Decisão

O payload do evento é **renderizado e persistido no momento da inserção na outbox**, como um
snapshot imutável do estado do pedido naquele instante.

Larissa: *"Eu prefiro renderizado já, na hora da inserção. Se o pedido mudar depois, o evento ainda
reflete o estado de quando o status mudou. Senão tem caso esquisito"* (`[09:52]`). Diego concordou
— *"snapshot na inserção"* — e Bruno fechou: *"Beleza, snapshot. Decidido"* (`[09:52]`).

Consequências diretas da decisão:

- A coluna de payload da `webhook_outbox` guarda o JSON completo que será enviado, com o conteúdo
  definido em `[09:43]` (event_id, event_type, timestamp, order_id, order_number, from_status,
  to_status, customer_id e campos básicos da order como total_cents).
- Todas as tentativas de um mesmo evento — incluindo o replay a partir da DLQ — enviam **byte a
  byte o mesmo corpo**, o que é também o que dá sentido ao `X-Event-Id` estável do [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md): mesmo
  identificador, mesmo conteúdo.
- Como a assinatura HMAC do [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) é calculada sobre o corpo, o snapshot torna a assinatura
  reproduzível e verificável a posteriori.

## Alternativas Consideradas

### 1. Guardar apenas `order_id` e renderizar o payload no momento do envio

Alternativa explicitamente colocada por Bruno em `[09:51]`.

**Descartada.** Produz o "caso esquisito" apontado por Larissa (`[09:52]`): um evento
`from: PAID → to: PROCESSING` que só consegue ser entregue horas depois, quando o pedido já está
`SHIPPED`, chegaria ao cliente descrevendo uma transição antiga com dados atuais — um documento
internamente inconsistente. Pior no cenário de retry longo do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md): duas tentativas do mesmo
evento poderiam carregar corpos diferentes, quebrando a premissa de que o `X-Event-Id` identifica
um conteúdo. Há ainda um efeito colateral operacional: renderizar no envio exigiria ler o pedido e
suas relações a cada tentativa, colocando carga de leitura no caminho quente do worker.

## Consequências

### Positivas

- **O evento é um fato histórico, não uma consulta.** Ele descreve o que aconteceu no instante em
  que aconteceu, independentemente do que o pedido virou depois.
- **Retries e replays são idempotentes em conteúdo.** Combinado com o [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), o cliente que
  deduplica por `event_id` nunca vê dois corpos distintos sob o mesmo identificador.
- **Auditoria completa.** O histórico de entregas (`GET /webhooks/:id/deliveries`, pedido por Marcos
  em `[09:34]`) e a DLQ (`[09:18]` Diego, que já previa guardar a payload) mostram exatamente o que
  foi enviado, não uma reconstrução aproximada.
- **Worker mais leve.** O envio não depende de nenhuma leitura adicional do domínio de pedidos.

### Negativas

- **Duplicação de dados.** Informação que já existe em `orders` é copiada para cada evento; a
  `webhook_outbox` cresce mais rápido do que cresceria guardando apenas referências, e o
  arquivamento ficou fora do escopo desta feature (`[09:08]` Diego).
- **Correções de formato não se aplicam retroativamente.** Um bug na montagem do payload afeta todos
  os eventos já enfileirados; corrigi-los exigiria uma migração de dados, não apenas um deploy.
- **Ponto de atenção com dados sensíveis.** O que entra no snapshot fica congelado na tabela pelo
  tempo em que a linha existir — mais um motivo para o payload permanecer enxuto, sem os itens do
  pedido (`[09:43]` Diego).

### Trade-off explícito

Trocamos **espaço em disco e flexibilidade retroativa** por **correção semântica do evento** e
**reprodutibilidade da entrega**. Em um sistema de notificação, um evento que mente sobre o momento
que descreve é um defeito difícil de diagnosticar do lado do cliente; linhas maiores em uma tabela
MySQL são um problema conhecido e barato.
