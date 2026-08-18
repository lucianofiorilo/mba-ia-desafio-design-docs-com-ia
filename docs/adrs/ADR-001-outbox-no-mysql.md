# ADR-001 — Padrão Outbox no MySQL para publicação de eventos de webhook

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Diego (Eng. Sênior de Plataforma), Larissa (Tech Lead), Bruno (Eng. Pleno de Pedidos)
- **Trechos da transcrição:** `[09:03]`–`[09:08]`, `[09:40]`–`[09:41]`, `[09:51]`
- **Decisões relacionadas:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md), [ADR-008](ADR-008-filtro-de-eventos-na-insercao.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser
notificados quando o status dos pedidos deles muda, em vez de continuar fazendo polling no
`GET /orders` (`[09:00]` Marcos). A pergunta de abertura da reunião foi se o disparo deveria
acontecer de forma síncrona dentro do service de pedidos ou passar por algum mecanismo intermediário
(`[09:03]` Larissa).

A mudança de status já é hoje uma operação transacional pesada. Em
`src/modules/orders/order.service.ts`, o método `changeStatus` (linha 126) abre uma
`prisma.$transaction` que valida a transição pela máquina de estados, debita ou repõe estoque,
atualiza a linha em `orders` e insere o registro de auditoria em `order_status_history` — tudo
dentro do mesmo bloco atômico (linhas 131–178). Bruno resumiu o risco de acrescentar uma chamada
HTTP nesse meio: *"qualquer cliente lento vai travar mudança de status pra outros pedidos"*
(`[09:04]`), e completou com o problema que não tem saída boa: *"se o cliente tiver fora do ar, o
que a gente faz, dá rollback na mudança de status? Não dá"* (`[09:04]`).

O time é pequeno e não quer operar infraestrutura adicional (`[09:07]` Diego). A stack atual é
Node.js + TypeScript com MySQL via Prisma, sem nenhum broker, fila ou mecanismo de eventos.

## Decisão

Adotamos o **padrão Outbox sobre o MySQL já existente**.

Quando o status de um pedido muda, **dentro da mesma transação SQL** que atualiza `orders` e insere
em `order_status_history`, também é inserida uma linha em uma nova tabela `webhook_outbox`
contendo o evento a ser entregue (`[09:06]` Diego). A publicação passa a ser parte da transação de
negócio: se ela commitou, o evento está registrado; se deu rollback, o evento desaparece junto.
Bruno reforçou a regra na discussão de integração: *"Não pode ter caso de status mudar e evento não
sair"* (`[09:40]`).

Definições que acompanham a decisão:

- A inserção é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que
  recebe o client transacional atual, em vez de injetar um repositório inteiro no `OrderService`
  (`[09:41]` Bruno e Diego).
- A tabela tem índice no campo de status do evento (`pendente`, `processando`, `falhou`,
  `entregue`) e em `created_at`; o worker lê apenas os pendentes em batch pequeno, processa e marca
  como entregue (`[09:08]` Diego). Isso acompanha o padrão de `prisma/schema.prisma`, onde os
  modelos já declaram `@@index([status])` e `@@index([createdAt])` (modelo `Order`, linhas 92–95).
- A chave primária é UUID, seguindo o padrão do projeto — todo modelo em `prisma/schema.prisma` usa
  `@id @default(uuid()) @db.Char(36)` (`[09:51]` Larissa: *"UUID, segue o padrão do resto do
  projeto"*).
- O consumo da tabela é responsabilidade de um processo separado, tratado no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro do `OrderService`

Chamar o endpoint do cliente diretamente no `changeStatus`, dentro ou logo após a transação.

**Descartada.** Acopla o tempo de resposta da nossa API à disponibilidade e à latência de terceiros:
um cliente lento degrada a mudança de status de todos os pedidos (`[09:04]` Bruno). Pior, cria uma
situação sem resposta correta quando o cliente está fora do ar — abortar a mudança de status por
causa de uma notificação seria inaceitável, e ignorar a falha perderia o evento silenciosamente.
Diego foi categórico: *"Síncrono está fora de questão"* (`[09:06]`).

### 2. Broker externo (Redis Streams ou equivalente)

Publicar o evento em um Redis Stream e consumir de lá.

**Descartada.** Exigiria subir e operar infraestrutura nova, incluindo alta disponibilidade, para um
volume que o MySQL atual absorve sem esforço. Diego: *"a gente é um time pequeno. Subir Redis
Cluster pra isso é overengineering. Outbox no MySQL existente resolve"* (`[09:07]`). Há também um
problema conceitual: publicar em um broker fora da transação reintroduz a inconsistência que a
outbox elimina — o commit no MySQL e o publish no Redis não são atômicos entre si.

## Consequências

### Positivas

- **Atomicidade real entre mudança de status e evento.** Não existe estado em que o pedido mudou e o
  evento se perdeu, nem o inverso — a garantia vem do próprio commit do MySQL, sem código de
  compensação.
- **Zero infraestrutura nova.** Reaproveita o MySQL, o Prisma e o pool de conexão já existentes,
  o que era condição prática para o time (`[09:07]`).
- **Eventos auditáveis e reprocessáveis.** A outbox é uma tabela consultável: dá para inspecionar o
  que foi enfileirado, o que falhou e reprocessar, o que sustenta a DLQ do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md).

### Negativas

- **A entrega deixa de ser instantânea.** O evento só sai quando o worker o pega no próximo ciclo de
  leitura, o que adiciona latência (ver [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)). Aceitável porque o alvo acordado com os
  clientes é abaixo de 10 segundos (`[09:02]` Marcos).
- **A transação crítica de `changeStatus` cresce.** Passa a incluir pelo menos uma escrita adicional
  — e, por causa do [ADR-008](ADR-008-filtro-de-eventos-na-insercao.md), também uma leitura na tabela de configuração de webhooks. O bloco
  transacional em `src/modules/orders/order.service.ts:131` fica mais longo e, com ele, o tempo de
  lock das linhas envolvidas.
- **Crescimento da tabela.** Linhas entregues acumulam. O arquivamento (após cerca de 30 dias) foi
  explicitamente colocado fora do escopo desta feature (`[09:08]` Diego), o que significa que o
  crescimento precisa ser observado em produção antes que vire problema.

### Trade-off explícito

Trocamos **entrega imediata** e **simplicidade do caminho feliz** por **garantia de não perder
eventos** e **independência de infraestrutura nova**. A latência introduzida é conhecida e limitada
(2 segundos no pior caso do polling), e cabe folgadamente dentro do requisito de 10 segundos; a
perda silenciosa de eventos, que o disparo síncrono traria, não teria remédio.
