# ADR-005 — Garantia de entrega at-least-once com idempotência delegada via `X-Event-Id`

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Diego (Eng. Sênior de Plataforma), Larissa (Tech Lead), Sofia (Eng. de Segurança), Marcos (PM), Bruno (Eng. Pleno de Pedidos)
- **Trechos da transcrição:** `[09:24]`–`[09:26]`, `[09:44]`, `[09:51]`
- **Decisões relacionadas:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)

## Contexto

O mecanismo de entrega combina outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) com retry automático ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), e isso torna a
duplicata inevitável na prática: se o destino processa a requisição mas a resposta se perde, ou se o
timeout de 10 segundos estoura depois de o cliente já ter gravado o evento, o worker vai marcar a
tentativa como falha e reenviar. O mesmo vale para uma queda do worker entre o envio bem-sucedido e
a marcação da linha como entregue.

Diego trouxe o ponto de forma explícita: *"a gente vai garantir at-least-once. Pode acontecer de o
cliente receber o mesmo evento duas vezes. Ele tem que estar preparado"* (`[09:24]`). Bruno fez a
pergunta prática que faltava: *"E como ele diferencia?"* (`[09:25]`).

## Decisão

A semântica de entrega é **at-least-once**, e a deduplicação é **responsabilidade do cliente**,
viabilizada por um identificador único e estável enviado em todo request.

- **`X-Event-Id`**: header com um **UUID gerado no momento em que o evento entra na outbox**
  (`[09:25]` Diego). O identificador é único por evento e **não muda entre tentativas** — todas as
  até 5 tentativas do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) carregam o mesmo `X-Event-Id`, que é o que torna a deduplicação
  possível do lado do cliente.
- **O mesmo `event_id` viaja também no corpo** do evento (`[09:43]` Diego, ao definir o payload),
  de modo que o cliente pode deduplicar sem depender de leitura de header.
- **UUID como formato**, coerente com o padrão do projeto: todo modelo em `prisma/schema.prisma` usa
  `@id @default(uuid()) @db.Char(36)`, e Larissa confirmou a escolha para a outbox em `[09:51]`. A
  dependência `uuid` já está declarada em `package.json` (linha 32).
- **O contrato é documentado para o cliente.** Marcos assumiu: *"Eu posso documentar isso bem
  destacado no portal de desenvolvedor pros clientes, sem problema"* (`[09:26]`).

## Alternativas Consideradas

### 1. Exactly-once

Garantir que cada evento chegue ao cliente uma única vez.

**Descartada.** Diego: *"Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais
complexo"* (`[09:25]`). Exactly-once sobre HTTP não é alcançável apenas do nosso lado — exigiria um
protocolo de confirmação em duas fases com o endpoint do cliente, ou seja, mudar o contrato de
integração de "recebi um POST" para algo que cada cliente teria de implementar corretamente. O custo
recai justamente sobre quem queremos que integre rápido, e a falha desse protocolo produziria
eventos *perdidos*, que é o modo de falha pior. Diego fechou com o argumento de mercado:
*"At-least-once com event_id resolve 99% dos casos"* — *"Stripe faz assim, GitHub faz assim"*
(`[09:25]`).

### 2. Deduplicação do nosso lado, antes do envio

Manter um registro de entregas confirmadas e nunca reenviar um evento cuja confirmação já tivéssemos.

**Descartada implicitamente** pela mesma discussão. Não resolve o caso que origina a duplicata: a
resposta perdida. Quando o timeout estoura, nós não sabemos se o cliente processou ou não; qualquer
decisão nossa é um chute. Escolher não reenviar transformaria duplicata em perda de evento, o que
contraria a garantia central da outbox ([ADR-001](ADR-001-outbox-no-mysql.md)).

## Consequências

### Positivas

- **Retry agressivo se torna seguro.** As 5 tentativas do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) e o replay manual de DLQ só são
  aceitáveis porque duplicar é um resultado previsto e tratável, não um bug.
- **Nenhuma perda de evento.** Entre duplicar e perder, o sistema sempre erra para o lado de
  duplicar.
- **Contrato familiar.** Clientes que já integram com Stripe ou GitHub reconhecem o padrão e
  frequentemente já têm o código de deduplicação pronto (`[09:25]` Diego).
- **Implementação simples do nosso lado.** O UUID é gerado uma vez, na inserção, e viaja imutável —
  não exige estado adicional nem coordenação.

### Negativas

- **Transfere responsabilidade ao cliente.** Sofia registrou a objeção: *"Isso joga responsabilidade
  pro cliente"* (`[09:25]`). Um cliente que ignore o `X-Event-Id` pode processar o mesmo evento duas
  vezes e gerar efeito colateral duplicado no sistema dele.
- **Cria dependência de documentação.** A qualidade da integração passa a depender do portal do
  desenvolvedor deixar o requisito de deduplicação explícito (`[09:26]` Marcos); um contrato só
  documentado em texto é mais frágil que um contrato imposto por código.
- **Aumenta a superfície de suporte.** Relatos de "recebi duplicado" viram chamado esperado, e não
  incidente — o time precisa saber responder isso sem investigar como se fosse defeito.

### Trade-off explícito

Aceitamos **duplicatas ocasionais e uma obrigação imposta ao cliente** em troca de **nunca perder
eventos** e de uma implementação que cabe no prazo de três sprints (`[09:46]` Larissa). A
alternativa mais forte (exactly-once) transferiria complexidade maior para o mesmo cliente, na forma
de um protocolo de confirmação, e ainda assim degradaria para perda de evento quando falhasse.
