# ADR-006 — Webhooks como módulo convencional, reusando os padrões existentes do projeto

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Bruno (Eng. Pleno de Pedidos), Larissa (Tech Lead), Diego (Eng. Sênior de Plataforma), Sofia (Eng. de Segurança)
- **Trechos da transcrição:** `[09:27]`–`[09:30]`, `[09:36]`, `[09:40]`–`[09:41]`
- **Decisões relacionadas:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)

> Este é o ADR que ancora o pacote no código existente: todas as referências abaixo apontam para
> arquivos reais do repositório base.

## Contexto

A feature adiciona um domínio inteiro ao sistema — cadastro de endpoints, outbox, worker, DLQ,
histórico de entregas — e a tentação natural em algo assim é trazer ferramental novo junto
(biblioteca de fila, scheduler, cliente HTTP com retry embutido, outro validador).

O projeto, porém, tem convenções fortes e uniformes. Bruno abriu o bloco de estrutura enunciando-as:
*"A gente tem um padrão claro na codebase. Cada domínio é um módulo em src/modules com controller,
service, repository, routes e schemas. Webhook vai seguir igual"* (`[09:27]`). Sobre dependências,
foi ainda mais direto: *"o logger, que é Pino, já tá no projeto inteiro. Não vamos botar nada novo"*
(`[09:29]`).

## Decisão

O domínio de webhooks é implementado como **mais um módulo convencional**, aderente a todos os
padrões vigentes. Nada de tecnologia nova entra por causa desta feature. Larissa formalizou:
*"reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de
schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros"* (`[09:30]`).

### Padrões reusados e onde eles vivem hoje

| Padrão existente | Arquivo de referência | Como o módulo de webhooks o utiliza |
| --- | --- | --- |
| Módulo por domínio (controller / service / repository / routes / schemas) | `src/modules/orders/` (e `auth`, `users`, `customers`, `products`) | Nova pasta `src/modules/webhooks` com a mesma divisão (`[09:27]` Bruno) |
| Router construído por função e montado no router raiz | `src/modules/orders/order.routes.ts` (`buildOrderRouter`), `src/routes/index.ts` (`buildApiRouter`, linhas 21–31) | `buildWebhookRouter(controller)` registrado em `buildApiRouter` sob `/webhooks` |
| Autenticação e autorização por middleware | `src/middlewares/auth.middleware.ts` — `authenticate` (linha 27) e `requireRole` (linha 49) | `router.use(authenticate)` como em `order.routes.ts:14`; `requireRole('ADMIN')` no replay de DLQ (`[09:36]` Larissa e Sofia) |
| Validação declarativa com Zod no middleware | `src/middlewares/validate.middleware.ts`, usado em `src/modules/orders/order.routes.ts:16-24` na forma `validate({ params, body, query })` | `webhook.schemas.ts` com os schemas de criação, edição, listagem e params; inclui a exigência de URL `https` (`[09:23]` Sofia) |
| Hierarquia de erros de aplicação | `src/shared/errors/app-error.ts` — `AppError(message, statusCode, errorCode, details)` (linhas 3–16) | Classe base para os erros do módulo |
| Erros específicos com código próprio | `src/shared/errors/http-errors.ts` — `InvalidStatusTransitionError` (linha 45) e `InsufficientStockError` (linha 55) como modelos | Erros `WebhookNotFoundError`, `WebhookInvalidUrlError` etc. com códigos prefixados `WEBHOOK_` (`[09:28]`–`[09:29]` Bruno e Larissa) |
| Tratamento centralizado de erro na borda HTTP | `src/middlewares/error.middleware.ts` — trata `AppError` (linha 15), `ZodError` (linha 26) e erros do Prisma (linha 37) | Nenhuma alteração necessária: os erros novos são `AppError` e já saem no formato `{ error: { code, message, details } }` (`[09:29]` Bruno) |
| Logging estruturado com Pino | `src/shared/logger/index.ts` | Reuso na API e no worker, inclusive para o log de auditoria do replay (`[09:36]` Sofia) |
| Convenções de schema do banco | `prisma/schema.prisma` — `@id @default(uuid()) @db.Char(36)`, `@@map` em snake_case, `@@index` por coluna de consulta | Tabelas novas seguem as mesmas convenções (`[09:51]` Larissa, sobre UUID) |
| Fábrica de client Prisma separada do singleton | `src/config/database.ts` — `createPrismaClient()` (linha 4) e `prisma` (linha 10) | O worker instancia o seu próprio client, por ser outro processo (`[09:30]` Bruno) |
| Resposta paginada padronizada | `src/shared/http/response.ts` — `paginated()`, usado em `src/modules/orders/order.service.ts:41` | Histórico de entregas (`GET /webhooks/:id/deliveries`) devolve no mesmo formato |
| Bootstrap de processo com shutdown gracioso | `src/server.ts` (linhas 6–27) | Modelo para o novo `src/worker.ts` (`[09:11]` Larissa) |

### Ponto de integração no domínio de pedidos

A alteração no código existente é cirúrgica e fica em um único lugar: o método `changeStatus` de
`src/modules/orders/order.service.ts` (linha 126). Dentro da transação já existente (linha 131),
depois do `tx.order.update` (linha 158) e do `tx.orderStatusHistory.create` (linha 159), entra a
chamada de publicação do evento.

A forma foi decidida na reunião: uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`
que **recebe o client transacional** em vez de exigir a injeção de um repositório inteiro no
`OrderService`. Bruno propôs (`[09:41]`) e Diego aprovou: *"Boa, função pura recebendo o tx. Não
precisa injetar repository inteiro"* (`[09:41]`). Isso preserva a assinatura do construtor do
`OrderService` (linhas 27–30), que hoje recebe apenas `OrderRepository` e `PrismaClient`.

## Alternativas Consideradas

### 1. Introduzir biblioteca de fila/agendamento (BullMQ, Agenda ou similar)

Delegar polling, retry, backoff e DLQ a uma biblioteca pronta em vez de implementá-los.

**Descartada.** As soluções desse tipo pressupõem Redis ou outro armazenamento próprio, o que
reintroduz a infraestrutura extra já recusada no [ADR-001](ADR-001-outbox-no-mysql.md) (`[09:07]` Diego), e retiraria a
atomicidade entre a mudança de status e o registro do evento — o núcleo da decisão. Some-se a
posição explícita de Bruno sobre dependências novas: *"Não vamos botar nada novo"* (`[09:29]`).

### 2. Estrutura própria para o domínio de webhooks

Organizar o módulo de outra forma (por exemplo, separando um "core" de entrega da camada HTTP), por
se tratar de um domínio com processo de background e não apenas CRUD.

**Descartada.** O ganho de expressividade não compensa quebrar a uniformidade de cinco módulos já
existentes: qualquer pessoa do time sabe onde procurar cada coisa em `src/modules/<domínio>/`. A
particularidade real — o processamento em background — é acomodada dentro da própria convenção, com
o processador vivendo em `src/modules/webhooks/webhook.worker.ts` e apenas a entry-point fora
(`[09:28]` Bruno).

## Consequências

### Positivas

- **Curva de aprendizado nula.** Bruno, que faz a integração no domínio de pedidos, e Diego, que faz
  a plataforma, trabalham sobre convenções que já dominam — relevante para o prazo de três sprints
  (`[09:46]` Larissa).
- **O error middleware absorve os erros novos sem alteração.** Como `src/middlewares/error.middleware.ts`
  despacha por `instanceof AppError` (linha 15), toda classe nova de erro do módulo já responde no
  formato padrão da API. Nenhuma linha muda ali (`[09:29]` Bruno).
- **Superfície de mudança mínima no código existente.** Fora a nova pasta e a nova entry-point, a
  alteração se concentra em `changeStatus` e no registro do router em `src/routes/index.ts`.
- **Segurança e autorização por caminho conhecido.** O `requireRole('ADMIN')` do replay usa o mesmo
  middleware que o resto do sistema, sem lógica de permissão paralela.

### Negativas

- **Retry, backoff, agendamento e DLQ passam a ser código nosso**, com os testes e a manutenção que
  isso implica — exatamente o que uma biblioteca de fila entregaria pronta.
- **Acoplamento ao Prisma e ao MySQL.** A garantia transacional depende de o publicador receber o
  `tx` do Prisma; trocar de ORM ou de banco no futuro atinge o núcleo da feature.
- **A convenção de módulo é uma acomodação imperfeita.** Um worker não é um controller: o módulo
  passa a ter um arquivo que não segue a tríade controller/service/repository, e a fronteira entre
  o que é "do módulo" e o que é "do processo" precisa ser mantida por disciplina.
- **O CRUD nasce com autorização frouxa.** A configuração de webhooks aceita qualquer role
  autenticada; Sofia aceitou apenas por ora — *"Por enquanto sim. Mais pra frente a gente pode
  endurecer"* (`[09:37]`) —, o que deixa um item pendente registrado como questão em aberto.

### Trade-off explícito

Trocamos **poder e conveniência de ferramentas especializadas** por **consistência, previsibilidade
e independência de infraestrutura**. Escrevemos à mão mecânica que uma biblioteca daria de graça,
mas mantemos uma base que qualquer pessoa do time lê sem contexto adicional — e evitamos que a
feature arraste um serviço novo para dentro da operação.
