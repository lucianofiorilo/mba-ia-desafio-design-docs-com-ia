# RFC — Sistema de Webhooks de Notificação de Pedidos

| | |
| --- | --- |
| **Autor** | Larissa (Tech Lead) — *"Eu vou abrir o doc de design da feature"* (`[09:50]`) |
| **Status** | Em revisão |
| **Data** | 2026-08-09 (redigido a partir da reunião técnica de quinta-feira, 09:00–09:53 — `TRANSCRICAO.md`) |
| **Revisores** | Bruno (Eng. Pleno, Pedidos) e Diego (Eng. Sênior, Plataforma), convocados em `[09:50]`; Marcos (PM), para validação de escopo; Sofia (Eng. de Segurança), com revisão dedicada de segurança antes do deploy (`[09:46]`) |
| **Escopo** | Arquitetura da solução. O detalhamento de implementação (contratos HTTP, matriz de erros, observabilidade) fica no [FDD](FDD.md); o enquadramento de produto, no [PRD](PRD.md) |

---

## 1. TL;DR

Clientes B2B querem ser notificados quando o status dos pedidos deles muda, em vez de fazer polling
em `GET /orders`. Propomos o **padrão Outbox sobre o MySQL que já temos**: a mudança de status grava
o evento na mesma transação que altera o pedido, e um **worker em processo separado** consome essa
tabela a cada 2 segundos e chama o endpoint do cliente.

As entregas são **assinadas com HMAC-SHA256** usando uma secret exclusiva de cada endpoint,
**retentadas cinco vezes com backoff exponencial** (1m/5m/30m/2h/12h) e, se ainda assim falharem,
arquivadas em uma **dead letter queue** com replay manual restrito a `ADMIN`. A garantia é
**at-least-once**: o cliente pode receber o mesmo evento duas vezes e deduplica pelo `X-Event-Id`.

Nenhuma tecnologia nova entra no projeto. O impacto no código existente se concentra em um único
ponto — o método `changeStatus` de `src/modules/orders/order.service.ts` —, mais um módulo novo em
`src/modules/webhooks` e uma segunda entry-point de processo. Estimativa acordada: **três sprints**,
já incluindo dois dias úteis de revisão de segurança (`[09:46]`).

---

## 2. Contexto e problema

Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — pediram para ser notificados
quando o status dos pedidos deles muda (`[09:00]` Marcos), em vez de fazer polling em `GET /orders`,
integração que Marcos descreveu como "lenta e cara" e que nos custa carga de leitura proporcional ao
número de clientes, não ao de eventos reais. Há pressão comercial concreta: a Atlas sinalizou que
pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00]` Marcos). O
requisito de latência é explícito e quantitativo — **abaixo de 10 segundos** já conta como "tempo
real" para esses clientes (`[09:02]` Marcos); não há exigência de push instantâneo.

O sistema atual não tem mecanismo de notificação externa, fila ou evento. O que existe é uma
transação de mudança de status já densa: em `src/modules/orders/order.service.ts`, o método
`changeStatus` (linha 126) valida a transição pela máquina de estados, movimenta estoque, atualiza
`orders` e grava a auditoria em `order_status_history`, tudo em um bloco atômico. Qualquer proposta
precisa se encaixar aí sem comprometer essa transação.

---

## 3. Proposta técnica

### 3.1 Visão geral

```
    API (processo 1)                          Worker (processo 2)
 ┌──────────────────────────┐              ┌────────────────────────────┐
 │ PATCH /orders/:id/status │              │  loop a cada 2s            │
 │                          │              │                            │
 │  transação:              │              │  lê pendentes mais antigos │
 │   ├ valida transição     │              │  monta headers + assinatura│
 │   ├ movimenta estoque    │  webhook_    │  POST na URL do cliente    │
 │   ├ update orders        │─ outbox ────▶│    (timeout 10s)           │
 │   ├ insert history       │  (MySQL)     │                            │
 │   └ insert outbox ◀──────┼──┐           │  ok    → entregue          │
 │      (só se algum        │  │           │  falha → reagenda (5x)     │
 │       endpoint escuta)   │  │           │  esgotou → dead letter     │
 └──────────────────────────┘  │           └────────────────────────────┘
                               │                        │
                     webhook_endpoints          webhook_dead_letter
                     (url, secret, filtro)      (replay manual, ADMIN)
```

### 3.2 Como o evento nasce

A publicação acontece **dentro da transação de negócio** — regra de Bruno: *"Não pode ter caso de
status mudar e evento não sair"* (`[09:40]`). A forma acordada é `publishWebhookEvent(tx, order,
fromStatus, toStatus)`, que recebe o client transacional em vez de exigir a injeção de um
repositório inteiro no `OrderService` (`[09:41]` Bruno e Diego): se a transação der rollback, o
evento some com ela; se commitar, ele existe com certeza.

Duas características decorrem disso: **só é criado se alguém escuta** — o filtro por status é
aplicado na inserção, então a linha nem é gravada quando nenhum endpoint ativo do cliente ouve
aquela transição (`[09:34]` Bruno), o que mantém enxuta a tabela varrida pelo worker a cada 2s — e
**carrega um snapshot do payload**, renderizado na inserção e imutável dali em diante (`[09:52]`
Larissa), para que um retry 12 horas depois não envie dados atuais descrevendo uma transição antiga.

### 3.3 Como o evento é entregue

O consumo é feito por um **processo separado da API**, entry-point própria espelhando
`src/server.ts` (`[09:11]` Larissa, `[09:28]` Bruno) — separação deliberada, já que *"se a API
reinicia, perde o worker"* (`[09:11]` Diego). O processo abre seu próprio `PrismaClient`, apontando
para o mesmo banco (`[09:30]` Bruno), e faz polling a cada 2 segundos — piso de latência aceito por
Larissa e Marcos (`[09:10]`) contra o orçamento de 10 segundos.

Cada requisição é assinada com **HMAC-SHA256**, com uma secret **exclusiva daquele endpoint**
(`[09:22]` Sofia), gerada por nós e devolvida na criação do cadastro (`[09:31]` Marcos); é
rotacionável via API, com a chave antiga válida por 24h para o cliente migrar sem downtime (`[09:21]`
Sofia). Erro ou timeout de 10s (`[09:42]` Diego) reagenda a tentativa no backoff
1m → 5m → 30m → 2h → 12h; esgotadas as cinco tentativas (~15h de janela), o evento vai para a
**dead letter queue** — tabela separada da outbox para manter limpa a consulta quente do worker
(`[09:18]` Diego) —, de onde só sai por replay manual em endpoint `ADMIN` que registra em log quem
executou (`[09:36]` Sofia e Larissa).

### 3.4 Superfície pública

A feature expõe três famílias de endpoints, todas autenticadas com o JWT existente: **configuração**
(CRUD, filtro de status por endpoint, rotação de secret), **histórico de entregas** (`[09:34]`
Marcos) e **operação** (replay de dead letter restrito a `ADMIN`) — contratos, payloads e códigos de
erro no [FDD](FDD.md). Ponto de modelagem: o `customer_id` **não** vem do JWT, pois o token
representa o operador, não o cliente — viaja no corpo ou no path (`[09:32]` Bruno e Larissa).

### 3.5 Aderência ao que já existe

Nenhuma tecnologia nova entra (`[09:29]` Bruno: *"Não vamos botar nada novo"*). Webhooks vira mais um
módulo em `src/modules/`, na mesma divisão dos cinco existentes; erros estendem `AppError` com
códigos `WEBHOOK_`, tratados pelo error middleware central sem alteração; o replay reusa o
`requireRole` de `src/middlewares/auth.middleware.ts`; o log continua em Pino. Detalhes em
[ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).

### 3.6 Garantias e limites da proposta

| Garantimos | Não garantimos |
| --- | --- |
| Nenhum evento perdido depois do commit da mudança de status | Entrega única — o cliente **precisa** deduplicar pelo `X-Event-Id` (`[09:24]` Diego) |
| Latência abaixo de 10s no caminho feliz | Latência em caso de falha: pode chegar a ~15h até a DLQ |
| Ordem correta dos eventos de um mesmo pedido, enquanto houver um único worker (`[09:12]` Diego) | Ordering global entre pedidos, e ordering de qualquer tipo se escalarmos para múltiplos workers |
| Autenticidade e integridade verificáveis pelo cliente via assinatura | Que o cliente valide a assinatura — é responsabilidade dele |

A limitação de ordering foi discutida e aceita: Larissa determinou registrá-la como limitação
conhecida (`[09:13]`) e Marcos confirmou que nenhum cliente pediu ordering global (`[09:14]`).

---

## 4. Alternativas consideradas

### 4.1 Disparo HTTP síncrono dentro do `changeStatus`

Seria a implementação mais simples e de menor latência. **Descartada** por acoplar o tempo de
resposta da API à disponibilidade de terceiros — *"qualquer cliente lento vai travar mudança de
status pra outros pedidos"* (`[09:04]` Bruno) — e por não ter saída quando o cliente está fora do ar
(*"dá rollback na mudança de status? Não dá"*, `[09:04]`). Diego encerrou: *"Síncrono está fora de
questão"* (`[09:06]`).

### 4.2 Broker externo (Redis Streams ou equivalente)

Entregaria fila, retry e escala prontos. **Descartada** pelo custo de operar infraestrutura nova em
um time pequeno — *"Subir Redis Cluster pra isso é overengineering"* (`[09:07]` Diego) — e por um
problema conceitual: publicar em um broker fora da transação reintroduz a inconsistência que a
outbox elimina, já que o commit no MySQL e o publish no Redis não são atômicos entre si.

### 4.3 Trigger de banco em vez de polling

Eliminaria a latência de 2s e as consultas ociosas do worker. **Descartada** por limitação real do
MySQL — *"não tem listener nativo tipo o NOTIFY/LISTEN do Postgres... a trigger só executa SQL, não
notifica processo externo"* (`[09:09]` Diego) —, o que exigiria improvisos que o próprio Diego chamou
de "esquisito", sem justificar o ganho diante dos 8s de folga no orçamento de latência.

### 4.4 Garantia exactly-once

Pouparia o cliente de deduplicar. **Descartada** por exigir coordenação dos dois lados e um
protocolo de confirmação que cada cliente teria de implementar corretamente (`[09:25]` Diego) — custo
que recairia sobre quem queremos integrar rápido, e cuja falha produziria eventos *perdidos*, pior
que o duplicado.

### 4.5 Três tentativas de retry, em vez de cinco

Liberaria mais cedo eventos irrecuperáveis. **Descartada** por cobrir janela curta demais — *"Se o
cliente teve indisponibilidade de manhã, a gente retentaria três vezes em 30 minutos e mataria. Já
tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada"* (`[09:16]` Diego) —,
mandando para a DLQ trabalho que o sistema resolveria sozinho.

---

## 5. Questões em aberto

Pontos levantados na reunião e deliberadamente não decididos. Nenhum deles bloqueia o início da
implementação, mas todos precisam de dono antes de virarem problema em produção.

1. **Rate limiting de envio por cliente.** Diego levantou o cenário — *"Se o cliente tem 50 pedidos
   mudando de status em um minuto, a gente bombardeia ele com 50 chamadas?"* (`[09:38]`) — e a
   decisão foi observar e implementar se virar problema (`[09:39]`). **Em aberto:** que sinal em
   produção reabre essa conversa.

2. **Escala para múltiplos workers e ordering global.** A ordem por pedido depende de haver um único
   worker. Diego apontou os caminhos (particionar por `order_id` ou lock pessimista) e classificou
   como *"problema do futuro, não agora"* (`[09:13]`). **Em aberto:** que volume torna o
   single-worker insuficiente.

3. **Endurecimento da autorização no CRUD de configuração.** Hoje qualquer role autenticada gerencia
   webhooks; só o replay exige `ADMIN` (`[09:36]`). Sofia aceitou por ora: *"Por enquanto sim. Mais
   pra frente a gente pode endurecer"* (`[09:37]`). **Em aberto:** qual modelo de permissão substitui
   o "por enquanto".

4. **Proteção das secrets em repouso.** O [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) introduz material secreto em uma base que hoje
   só guarda hash de senha, e a reunião não decidiu se essas chaves ficam cifradas. Sofia reservou
   dois dias justamente para isso: *"HMAC e geração de secret eu quero olhar com calma"* (`[09:46]`).
   **Em aberto:** claro versus cifrado, a fechar nessa revisão.

---

## 6. Impacto e riscos

### Impacto técnico

| Área | Impacto |
| --- | --- |
| `src/modules/orders/order.service.ts` | A transação de `changeStatus` (linha 126) ganha uma leitura em `webhook_endpoints` e uma escrita na outbox — caminho mais quente do domínio, tempo de lock cresce um pouco |
| Banco de dados | Quatro tabelas novas e uma migration; outbox cresce continuamente — arquivamento fora de escopo (`[09:08]` Diego) |
| Operação | Uma segunda unidade de deploy: o worker precisa ser executado, supervisionado e reiniciado |
| Segurança | Material secreto passa a existir no banco, com rotação e expiração a gerir — questão em aberto nº 4 |
| Documentação | Marcos documenta a integração no portal, com a deduplicação em destaque (`[09:26]`, `[09:40]`) |

### Riscos

| Risco | Mitigação proposta |
| --- | --- |
| **Perder a Atlas por atraso** (`[09:00]` Marcos) | Três sprints estimados, já com a revisão de segurança (`[09:46]`); o desenho evita infra nova para não somar incerteza de cronograma |
| **Eventos parados na DLQ sem ninguém perceber** — e-mail de alerta adiado (`[09:37]`) e dashboard fora de escopo (`[09:40]`) | Métricas e logs de profundidade da DLQ e taxa de falha, detalhados na observabilidade do [FDD](FDD.md) |
| **Vazamento de secret de um cliente** — já ocorreu antes, em log do próprio cliente (`[09:22]` Diego) | Secret por endpoint limita o raio de explosão a um cadastro; rotação com grace de 24h responde sem downtime ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)) |
| **Cliente indisponível por mais de ~15h perde o evento na prática** | Janela de retry acima do pior caso conhecido (2h, `[09:16]`); acima disso, replay manual da DLQ |
| **Worker é ponto único de processamento** | Nada se perde quando cai: eventos ficam pendentes na outbox e retomam no restart. Escala horizontal é questão em aberto nº 2 |
| **Cliente que ignora o `X-Event-Id` processa duplicado** | Identificador enviado em header e no corpo, com destaque na documentação do portal (`[09:26]` Marcos) |

### Plano de entrega

Larissa estimou **três sprints**: modelagem de outbox e DLQ; worker e retry; CRUD de configuração e
histórico de entregas; integração no `order.service` com testes ponta a ponta; HMAC, schemas e
validações (`[09:46]`). Os **dois dias úteis de revisão de segurança da Sofia** são pré-requisito do
deploy, não etapa opcional (`[09:46]`, `[09:49]`).

---

## 7. Decisões relacionadas

Cada decisão desta proposta tem um ADR próprio, com alternativas e consequências completas:

| ADR | Decisão | Seção deste RFC |
| --- | --- | --- |
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL | 3.2, 4.1, 4.2 |
| [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado com polling de 2s | 3.3, 4.3 |
| [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ | 3.3, 4.5 |
| [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint | 3.3, questão em aberto 4 |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` | 3.6, 4.4 |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto | 3.5 |
| [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload na inserção | 3.2 |
| [ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao.md) | Filtro de eventos na inserção | 3.2 |

Índice completo em [`docs/adrs/README.md`](adrs/README.md).

---

## 8. O que este documento não cobre

| Assunto | Onde está |
| --- | --- |
| Contratos HTTP, payloads, headers, matriz de erros `WEBHOOK_*`, modelagem das tabelas e integração arquivo a arquivo | [FDD](FDD.md) |
| Requisitos funcionais numerados, métricas de sucesso, fora de escopo e critérios de aceitação | [PRD](PRD.md) |
| Rastreabilidade item a item até a transcrição e o código | [TRACKER](TRACKER.md) |
