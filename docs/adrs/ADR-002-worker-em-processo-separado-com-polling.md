# ADR-002 — Worker em processo separado consumindo a outbox por polling de 2 segundos

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Diego (Eng. Sênior de Plataforma), Larissa (Tech Lead), Bruno (Eng. Pleno de Pedidos), Marcos (PM)
- **Trechos da transcrição:** `[09:08]`–`[09:14]`, `[09:28]`, `[09:29]`–`[09:30]`
- **Decisões relacionadas:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

Com a outbox decidida ([ADR-001](ADR-001-outbox-no-mysql.md)), a pergunta seguinte foi como as linhas pendentes viram chamadas
HTTP: *"Próximo ponto: como o worker lê isso?"* (`[09:08]` Larissa).

A restrição de produto é conhecida e quantitativa: os clientes consideram "tempo real" qualquer
coisa **abaixo de 10 segundos** (`[09:02]` Marcos). Não há exigência de push instantâneo.

Do lado técnico, a aplicação hoje tem uma única entrada de processo, `src/server.ts`, que constrói o
app Express, sobe o listener HTTP e trata `SIGINT`/`SIGTERM` para desconectar o Prisma (linhas
6–27). O `package.json` expõe apenas `dev` (linha 11) e `start` (linha 13) apontando para esse
arquivo.
Não existe nenhum processo de background no projeto.

## Decisão

O consumo da outbox é feito por um **worker rodando em processo separado da API, em loop de polling
a cada 2 segundos**.

- **Ciclo:** a cada 2 segundos o worker busca os eventos pendentes mais antigos, processa e marca o
  resultado (`[09:09]` Diego). A latência de entrega passa a ter piso de até 2 segundos no pior
  caso, aceito explicitamente por Larissa (`[09:10]`) e por Marcos (`[09:10]`: *"2 segundos serve,
  perfeito"*).
- **Processo próprio, não a mesma instância da API.** Diego: *"se a API reinicia, perde o worker"*
  (`[09:11]`). Larissa propôs a forma concreta: uma entry-point nova espelhando o que já existe em
  `src/server.ts`, ou seja, um `src/worker.ts`, mais um script `npm run worker` (`[09:11]`).
- **Lógica de processamento dentro do módulo.** O `src/worker.ts` é só o bootstrap; a lógica fica em
  um arquivo do módulo de webhooks, como `src/modules/webhooks/webhook.worker.ts` ou
  `webhook.processor.ts` (`[09:28]` Bruno).
- **Mesmo banco, `PrismaClient` próprio.** Mesma `DATABASE_URL`, mas instância nova, porque
  `PrismaClient` é por processo (`[09:30]` Bruno; `[09:11]` Diego: *"mesmo banco, mesma stack. Só
  não pode ser o mesmo processo"*). O projeto já expõe a fábrica adequada em
  `src/config/database.ts`, onde `createPrismaClient()` (linha 4) é separada do singleton `prisma`
  (linha 10) usado pela API.
- **Single-worker por ora.** Um único worker processando em ordem de `created_at` da outbox
  (`[09:12]` Diego).

## Alternativas Consideradas

### 1. Trigger de banco de dados para notificar o worker

Reagir à inserção na outbox em vez de perguntar periodicamente se há algo novo.

**Descartada por limitação técnica do MySQL.** Diego: *"MySQL não tem listener nativo tipo o
NOTIFY/LISTEN do Postgres. Trigger no banco a gente até tem, mas ela não notifica processo externo,
ela só executa SQL"* (`[09:09]`). Notificar o worker exigiria improvisar — escrever em arquivo ou
fazer a trigger bater em um endpoint —, o que o próprio Diego classificou como *"esquisito"*. Como
polling de 2 segundos já cabe no requisito de 10 segundos, o ganho de reatividade não pagaria a
gambiarra.

### 2. Worker embutido no processo da API

Rodar o loop dentro da mesma instância Node que serve o Express, por exemplo via `setInterval` no
bootstrap de `src/server.ts`.

**Descartada.** Acopla dois ciclos de vida que têm motivos diferentes para reiniciar: um deploy ou
restart da API derruba o processamento de eventos no meio (`[09:11]` Diego). Também mistura perfis
de carga distintos — requisições curtas de API e chamadas HTTP externas de até 10 segundos de
timeout ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)) — no mesmo event loop.

## Consequências

### Positivas

- **Isolamento de falhas e de ciclo de vida.** API e worker sobem, caem e escalam de forma
  independente; um deploy da API não interrompe entregas em andamento.
- **Reaproveitamento total da stack.** Mesmo banco, mesmo Prisma, mesmo logger Pino, mesmo padrão de
  bootstrap e shutdown de `src/server.ts` — nenhuma tecnologia nova entra ([ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)).
- **Ordering por pedido enquanto for single-worker.** Como o worker consome em ordem de `created_at`,
  o cliente recebe as transições de um mesmo pedido na sequência correta (`[09:12]` Diego).
- **Custo de implementação baixo.** Um loop com `sleep` é trivial de escrever, testar e depurar,
  sem dependências de mensageria.

### Negativas

- **Latência mínima de até 2 segundos** e consultas ao banco a cada ciclo mesmo quando não há nada
  pendente. Trade-off aceito na reunião (`[09:10]` Larissa).
- **Ponto único de processamento.** Com um único worker, se o processo cair as entregas param até
  ele voltar; os eventos não se perdem (estão na outbox), mas acumulam.
- **Ordering global não é garantido.** A ordem vale por `order_id` e apenas enquanto houver um único
  worker. Diego: *"Se a gente escala pra múltiplos workers em paralelo no futuro, perde a
  garantia"* (`[09:12]`). Larissa determinou registrar isso como **limitação conhecida**
  (`[09:13]`), e Marcos confirmou que nenhum cliente pediu ordering global (`[09:14]`).
- **A escala futura fica em aberto.** Particionar por `order_id` ou usar lock pessimista foram
  citados como caminhos possíveis, mas explicitamente adiados — *"isso é problema do futuro, não
  agora"* (`[09:13]` Diego).
- **Nova unidade de deploy.** O ambiente precisa passar a executar e supervisionar dois processos em
  vez de um.

### Trade-off explícito

Trocamos **reatividade instantânea** e **simplicidade operacional de um único processo** por
**previsibilidade** e **isolamento**. O custo — até 2 segundos de latência e um processo a mais para
operar — é pequeno diante do orçamento de 10 segundos, e a alternativa reativa esbarra em uma
limitação real do MySQL, não em preferência de estilo.
