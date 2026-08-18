# ADR-008 — Filtro de eventos aplicado na inserção na outbox, não no envio

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Bruno (Eng. Pleno de Pedidos), Diego (Eng. Sênior de Plataforma), Marcos (PM)
- **Trechos da transcrição:** `[09:33]`–`[09:34]`
- **Decisões relacionadas:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)

## Contexto

Cada endpoint cadastrado escolhe quais transições quer receber. Marcos descreveu o requisito:
*"Filtro de eventos é uma lista dos status que o webhook quer ouvir. Tipo 'só quero saber quando
vira SHIPPED e DELIVERED'"* (`[09:33]`).

Os valores possíveis vêm do enum `OrderStatus` de `prisma/schema.prisma` (linhas 16–23) — `PENDING`,
`PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED` —, e as transições válidas entre eles
estão codificadas em `src/modules/orders/order.status.ts` (linhas 3–10). Na prática, um pedido gera
poucas transições, mas muitos clientes se interessam por apenas uma ou duas delas.

Com o filtro definido, sobrava decidir **onde** ele é aplicado. Diego fez a pergunta: *"Filtra na
inserção do outbox ou na hora de mandar?"* (`[09:34]`).

## Decisão

O filtro é aplicado **na inserção na outbox**. Bruno: *"Na inserção. Se nenhum webhook do customer
quer aquele status, nem insere. Economiza linha na tabela"* (`[09:34]`). Diego concordou no mesmo
minuto.

Isso significa que a função `publishWebhookEvent(tx, order, fromStatus, toStatus)` — proposta em
`[09:41]` e chamada de dentro da transação de `changeStatus`
(`src/modules/orders/order.service.ts:126`) — consulta, ainda dentro da transação, os endpoints
ativos do `customer_id` do pedido que declararam interesse no status de destino, e só grava linhas
na outbox se houver ao menos um. A outbox passa a conter **apenas eventos que serão efetivamente
entregues**.

## Alternativas Consideradas

### 1. Filtrar no momento do envio

Inserir na outbox toda mudança de status e deixar o worker decidir, a cada evento, quais endpoints
devem recebê-lo.

**Descartada** pelo custo de armazenamento e de processamento inútil: toda transição de todo pedido
viraria linha na tabela, inclusive as de clientes que não têm webhook cadastrado — que são a maioria
dos pedidos hoje, já que a feature nasce atendendo três clientes B2B (`[09:00]` Marcos). O worker
varre a outbox a cada 2 segundos ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)); encher essa tabela com eventos descartáveis penaliza
justamente a consulta mais frequente do sistema.

A alternativa tem, em contrapartida, uma propriedade que perdemos e que vale registrar: com o filtro
no envio, a outbox seria um log completo de mudanças de status, e alterar a configuração de um
webhook afetaria imediatamente os eventos ainda não entregues.

## Consequências

### Positivas

- **Tabela enxuta.** Só entra na outbox o que tem destino, o que mantém rápida a consulta de
  pendentes executada a cada ciclo do worker.
- **Trabalho descartado cedo.** A decisão de não notificar é tomada uma vez, na origem, em vez de a
  cada leitura do worker.
- **Menos pressão sobre o crescimento da tabela**, tema já sensível porque o arquivamento de linhas
  antigas ficou fora do escopo desta feature (`[09:08]` Diego).

### Negativas

- **A transação crítica de `changeStatus` ganha uma leitura.** O bloco transacional de
  `src/modules/orders/order.service.ts:131` — que hoje já valida a transição, movimenta estoque,
  atualiza `orders` e insere em `order_status_history` — passa a consultar também a tabela de
  configuração de webhooks. É pouco, mas está no caminho mais quente do domínio de pedidos.
- **Não existe backfill.** Um webhook cadastrado (ou editado para incluir um novo status) depois de
  uma mudança de status **não** recebe o evento correspondente, porque ele nunca chegou a existir.
  O cliente que ativar a integração hoje só verá eventos a partir de agora.
- **Mudança de configuração não afeta o que já está na fila.** Um endpoint que remova `SHIPPED` da
  lista ainda receberá os eventos de `SHIPPED` já gravados e pendentes — coerente com o snapshot
  imutável do [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md), mas potencialmente surpreendente para quem espera efeito imediato.
- **A outbox deixa de ser um log completo de mudanças de status.** Quem precisar dessa visão deve
  consultar `order_status_history`, que continua registrando todas as transições
  (`src/modules/orders/order.service.ts:159`).

### Trade-off explícito

Trocamos **flexibilidade retroativa da configuração** e **completude do log de eventos** por
**economia de armazenamento** e **um caminho de leitura mais rápido no worker**. A perda é aceitável
porque `order_status_history` já preserva o histórico completo das transições no domínio de pedidos,
e porque nenhum cliente pediu para receber eventos anteriores ao cadastro do webhook.
