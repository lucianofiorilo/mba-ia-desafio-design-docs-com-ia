# Guia Rápido — entendendo o desafio sem conhecer Node/TypeScript

> Documento de apoio interno (não faz parte da entrega, igual ao `PLANO-DE-TRABALHO.md`).
> Escrito para quem vem de **Java e Flutter/Dart** e precisa entender o código do OMS e o
> vocabulário dos design docs.
>
> **Criado em:** 2026-08-09 · **Pacote completo** — ADRs, RFC, FDD, PRD, Tracker e README do processo

---

## 1. A feature em uma frase

Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) hoje ficam **perguntando de minuto em
minuto** "meu pedido mudou?" para a nossa API. A feature inverte isso: **nós ligamos para eles**
quando o status muda.

Em Flutter você conhece a diferença: em vez de um `Timer.periodic` chamando a API toda hora
(*polling*), você registra um **listener** e é avisado quando algo muda. Um **webhook** é
exatamente isso, só que entre dois servidores: o cliente cadastra uma URL dele, e nós fazemos um
`POST` nessa URL quando o evento acontece. É um callback via HTTP.

**Outbound** (nosso caso) = nós enviamos para o cliente. *Inbound* seria o contrário, e ficou fora
de escopo (`[09:02]` da transcrição).

---

## 2. Como a solução funciona, em linguagem de gente

```
[1] Alguém muda o status de um pedido (PAID → SHIPPED) pela nossa API
         │
         │  tudo isso acontece dentro da MESMA transação de banco (@Transactional):
         ├─ atualiza a tabela orders
         ├─ grava o histórico em order_status_history
         ├─ movimenta estoque
         └─ GRAVA UMA LINHA numa tabela nova: webhook_outbox   ← o "evento"
         │
         ▼  (commit)
[2] Um segundo programa (o "worker"), rodando separado da API,
    olha a tabela webhook_outbox a cada 2 segundos: "tem algo pendente?"
         │
         ▼
[3] Achou → faz o POST na URL do cliente, assinado, com timeout de 10s
         │
         ├─ deu certo → marca a linha como "entregue"
         └─ deu errado → tenta de novo mais tarde: 1min, 5min, 30min, 2h, 12h
                          │
                          └─ falhou as 5 vezes → move para a tabela webhook_dead_letter
                                                  (alguém reprocessa manualmente depois)
```

**O truque central** (e a decisão mais importante do pacote) é o passo 1: gravar o evento **dentro
da mesma transação** que muda o pedido. Se a transação der rollback, o evento some junto; se ela
commitar, o evento existe com certeza. Nunca acontece de "o pedido mudou mas o cliente não foi
avisado" nem o contrário. Esse padrão tem nome: **Outbox**.

---

## 3. Glossário — os termos que aparecem nos documentos

| Termo | O que é | Equivalente que você já conhece |
| --- | --- | --- |
| **Webhook** | Uma URL do cliente que nós chamamos via HTTP quando algo acontece | Callback / listener, mas entre servidores |
| **Outbox** | Tabela onde o evento é gravado junto com a transação de negócio; outro processo envia depois | *Transactional outbox pattern* (o mesmo do mundo Java, ex.: Debezium) |
| **Worker** | Programa que roda em segundo plano, sem servir requisições HTTP | `@Scheduled(fixedDelay = 2000)` do Spring, mas em outro processo/JVM |
| **Polling** | Perguntar de tempos em tempos se há novidade | `Timer.periodic` no Flutter |
| **Backoff exponencial** | Esperar cada vez mais entre as tentativas (1min, 5min, 30min…) | Retry com espera crescente, igual ao `Retry` do Resilience4j |
| **DLQ (Dead Letter Queue)** | Onde vai o que falhou definitivamente, para não sumir | Mesma DLQ do JMS, RabbitMQ ou SQS |
| **HMAC-SHA256** | Assinatura do corpo da mensagem usando uma chave secreta compartilhada | `Mac.getInstance("HmacSHA256")` em Java |
| **At-least-once** | Garantimos que chega **pelo menos uma vez** — pode chegar repetido | Mesma semântica do JMS/Kafka |
| **Idempotência** | Processar duas vezes tem o mesmo efeito que processar uma | Aqui: o cliente ignora eventos com `event_id` já visto |
| **Snapshot do payload** | Congelar o JSON no momento em que o evento nasce | Como salvar um DTO imutável em vez de guardar só o ID |

---

## 4. O código do OMS traduzido para Java

A aplicação é **Node.js + TypeScript**, mas a arquitetura é a que você já conhece: controller →
service → repository, com MySQL atrás.

### Stack

| No projeto (Node/TS) | Equivalente Java |
| --- | --- |
| **Node.js** | A JVM (o runtime que executa) |
| **TypeScript** | Java: tipagem estática, mas compila para JavaScript |
| **`package.json`** | `pom.xml` — dependências e scripts (`npm run dev` ≈ `mvn spring-boot:run`) |
| **Express** | Spring MVC / Servlet — roteia requisições HTTP |
| **middleware** | `Filter` ou `HandlerInterceptor` — roda antes/depois do controller |
| **Prisma** | JPA/Hibernate **+ Flyway** juntos: ORM e migrations na mesma ferramenta |
| **`prisma/schema.prisma`** | Suas entidades `@Entity` + o schema do banco, num arquivo só |
| **`PrismaClient`** | `EntityManager` / `DataSource` |
| **`prisma.$transaction(async (tx) => …)`** | `@Transactional` — só que explícito, e o `tx` é passado adiante |
| **Zod** | Bean Validation (`@Valid`, `@NotNull`), só que declarado em código |
| **Pino** | SLF4J + Logback (log estruturado em JSON) |
| **Vitest** | JUnit |

> **Dica para quem vem de Flutter:** TypeScript é bem mais parecido com **Dart** do que com Java.
> `Promise<T>` é o `Future<T>`, e `async`/`await` funcionam igualzinho. Se você lê Dart, lê TS.

### Mapa das pastas

```
src/
├── server.ts                    ← o "main": sobe o servidor HTTP
├── app.ts                       ← monta o Express (≈ configuração do Spring)
├── config/
│   ├── database.ts              ← cria o PrismaClient (≈ DataSource)
│   └── env.ts                   ← variáveis de ambiente (≈ application.properties)
├── middlewares/
│   ├── auth.middleware.ts       ← authenticate (JWT) + requireRole('ADMIN')
│   ├── error.middleware.ts      ← @ControllerAdvice: transforma exceção em JSON de erro
│   └── validate.middleware.ts   ← valida body/params/query com Zod
├── modules/                     ← um pacote por domínio
│   ├── auth/  users/  customers/  products/
│   └── orders/
│       ├── order.controller.ts  ← @RestController
│       ├── order.service.ts     ← @Service  ← AQUI entra a mudança da feature
│       ├── order.repository.ts  ← @Repository
│       ├── order.routes.ts      ← mapeamento de rotas (@GetMapping etc.)
│       ├── order.schemas.ts     ← DTOs + validação
│       └── order.status.ts      ← a máquina de estados do pedido
├── routes/index.ts              ← junta todos os routers em /auth, /orders, …
└── shared/
    ├── errors/                  ← AppError e filhas (≈ suas exceptions de negócio)
    ├── logger/                  ← Pino configurado
    └── http/response.ts         ← formato padrão de resposta paginada
```

**O ponto que a feature toca:** `src/modules/orders/order.service.ts`, método `changeStatus`
(linha 126). Ele já abre uma transação que valida a transição, mexe no estoque, atualiza o pedido
e grava o histórico. A feature acrescenta **uma linha** ali dentro: publicar o evento na outbox.

**Detalhe de sintaxe que estranha no começo:** os imports terminam em `.js` mesmo apontando para
arquivos `.ts` (`import { ... } from './order.status.js'`). É exigência do sistema de módulos ESM
do Node — o arquivo compilado vira `.js`. Não é erro.

---

## 5. As 8 decisões que acabamos de documentar

Cada uma virou um arquivo em `docs/adrs/`. Em uma frase:

| ADR | Decisão | Por que, em uma linha |
| --- | --- | --- |
| **001** | Outbox no MySQL | Gravar o evento na mesma transação é a única forma de nunca perder nem inventar evento |
| **002** | Worker separado, polling de 2s | Processo próprio não morre junto com o deploy da API; 2s cabe no limite de 10s prometido |
| **003** | 5 tentativas com backoff + DLQ | Cobre uma queda de até ~15h do cliente, e o que falhar de vez fica guardado para reprocessar |
| **004** | HMAC-SHA256, secret por cliente | O cliente precisa provar que a chamada é nossa; chave por endpoint evita que um vazamento derrube todos |
| **005** | At-least-once com `X-Event-Id` | Preferimos entregar repetido a perder; o cliente ignora o ID que já viu |
| **006** | Reusar os padrões do projeto | Nenhuma biblioteca nova; webhooks vira mais um módulo igual a `orders` |
| **007** | Snapshot do payload | O JSON é congelado quando o evento nasce, senão um retry de 12h depois enviaria dados de outro momento |
| **008** | Filtrar na inserção | Se ninguém quer aquele status, o evento nem é gravado — poupa a tabela |

As três primeiras se encaixam: 001 cria a fila, 002 cria quem consome, 003 diz o que fazer quando
a entrega falha.

---

## 6. O que ficou escrito no RFC (Fase 2)

**O que é um RFC, na prática:** uma proposta técnica que circula para o time revisar **antes** de
virar tarefa. Não é uma decisão isolada como o ADR, nem o passo a passo da implementação como o
FDD — é o desenho geral da solução, com as alternativas que foram descartadas e o que ainda está
em aberto. Pense na proposta que você mandaria para o time comentar antes de abrir as issues.

O `docs/RFC.md` tem 8 seções, e o essencial de cada uma:

| Seção | O que diz |
| --- | --- |
| **1. TL;DR** | A solução inteira em três parágrafos, para quem só vai ler isso |
| **2. Contexto e problema** | Três clientes fazendo polling, Atlas ameaçando sair, limite de 10 segundos |
| **3. Proposta técnica** | O desenho: outbox → worker → assinatura → retry → DLQ, com um diagrama em texto dos dois processos |
| **4. Alternativas consideradas** | As 5 ideias que o time descartou, cada uma com o motivo exato |
| **5. Questões em aberto** | Os 4 pontos que ninguém decidiu na reunião |
| **6. Impacto e riscos** | O que muda no código e na operação, mais 6 riscos com mitigação |
| **7. Decisões relacionadas** | Tabela ligando cada ADR à seção do RFC onde ele aparece |
| **8. O que este documento não cobre** | Aponta para FDD, PRD e Tracker — a fronteira entre os documentos |

**Detalhes que valem sua atenção na revisão:**

- **Autor = Larissa.** Não inventei: em `[09:50]` ela diz *"Eu vou abrir o doc de design da feature
  e marcar uma sessão pro Bruno e o Diego revisarem"*. Por isso o status é "Em revisão" e os
  revisores são exatamente essas pessoas.
- **As 4 questões em aberto** são: rate limiting de envio, escala para vários workers, endurecer a
  permissão do CRUD, e como proteger as secrets no banco. As três primeiras vieram literalmente da
  reunião; a quarta é uma lacuna real — o time decidiu ter secrets, mas nunca disse se ficam
  cifradas, e a Sofia reservou dois dias para revisar justamente isso (`[09:46]`).
- **Uma tabela "Garantimos × Não garantimos"** na seção 3.6. É o tipo de coisa que evita discussão
  seis meses depois: deixa escrito que o evento não se perde, mas pode chegar duplicado, e que a
  ordem só vale por pedido e só enquanto houver um worker.
- **O RFC não repete o FDD.** Ele fala que existem "três famílias de endpoints" e para por aí. Os
  payloads de exemplo e os códigos de erro só aparecem no FDD. Se você vir detalhe de implementação
  no RFC na sua revisão, é conteúdo no lugar errado — é assim que o desafio é avaliado.

---

## 7. O que ficou escrito no FDD (Fase 3)

**O que é um FDD:** a especificação que o dev abre para começar a codar. É o documento mais técnico
do pacote — se o RFC diz "vamos assinar as requisições", o FDD diz qual header, qual algoritmo, o
que acontece se falhar e em que arquivo isso encosta. Ele tem 13 seções; as que mais importam:

| Seção | O que tem lá |
| --- | --- |
| **4. Modelo de dados** | As quatro tabelas novas, campo a campo, com os índices |
| **5. Fluxos** | Cinco fluxos em pseudocódigo comentado: publicação, processamento, retry, DLQ e rotação de secret |
| **6. Contratos** | **Sete endpoints** com JSON de request e response de verdade, mais o contrato de saída (o POST que nós fazemos no cliente) |
| **7. Matriz de erros** | Oito códigos `WEBHOOK_*`, cada um com HTTP, classe base e fonte |
| **9. Observabilidade** | Cinco métricas, os nomes dos logs e o que fazer sobre tracing |
| **10. Integração** | Tabela com **16 arquivos reais** do projeto e o que muda em cada um |
| **12. Critérios de aceite** | 14 verificações objetivas — serve de checklist de teste |

**Coisas que valem sua atenção na revisão** (é aqui que a IA mais inventa contrato, e foi onde tomei
mais cuidado):

- **Os formatos são os reais da API, não inventados.** Fui conferir no código: o prefixo é
  `/api/v1` (`src/app.ts:67`), listagem devolve `{ data, pagination }`
  (`src/shared/http/response.ts:22`), erro devolve `{ error: { code, message } }`
  (`src/middlewares/error.middleware.ts`), e `DELETE` responde `204` sem corpo, igual ao
  `OrderController` já faz. Um FDD com envelope inventado seria inconsistente com o próprio sistema.
- **Um código de erro foi deliberadamente removido.** O Bruno citou `WEBHOOK_SECRET_REQUIRED` como
  exemplo em `[09:28]`, mas ele não pode existir: a secret é **gerada por nós** (`[09:31]` Marcos),
  então não há requisição em que o cliente possa esquecer de mandá-la. Está documentado na seção 7
  o porquê da ausência — copiar a fala do Bruno sem pensar teria criado contradição interna.
- **O `403` do replay não é um código `WEBHOOK_`.** Como reusamos o `requireRole` que já existe, o
  erro que sai é o `FORBIDDEN` dele. Inventar um código próprio significaria duplicar lógica de
  autorização, contrariando o ADR-006.
- **Uma pergunta ficou aberta de propósito, endereçada à Sofia.** A reunião mandou assinar "o
  payload" e mandar um `X-Timestamp`, mas não disse se o timestamp entra na assinatura. Se ficar de
  fora, dá para reenviar uma requisição capturada mudando o header. A recomendação (assinar
  `timestamp + "." + corpo`) está na seção 6.9, marcada como decisão da revisão de segurança
  (`[09:46]`) — não como se a reunião tivesse decidido isso.
- **Dois ajustes obrigatórios em arquivos existentes** que ninguém tinha notado: acrescentar
  `*.secret` ao redaction do Pino, e novas variáveis no `env.ts`. Ambos estão na seção 10.

---

## 8. PRD, Tracker e README (Fases 4 a 6)

### O PRD — `docs/PRD.md`

É o documento de **produto**: por que a feature existe, para quem, o que fica de fora e como saber
se deu certo. Não fala de implementação. Tem 12 requisitos funcionais e 10 não funcionais, todos
com timestamp; quatro objetivos com métrica, sendo o principal a latência abaixo de 10 segundos; seis
itens explicitamente fora de escopo; e seis riscos com probabilidade, impacto e mitigação.

Dois pontos que valem sua leitura: a seção 5.2 (fora de escopo) existe justamente para que e-mail de
alerta e dashboard **não** virem requisito por descuido — cada linha tem a frase que descartou o
item; e a seção 12 (testes) foi ancorada no que o projeto já tem, `tests/orders.test.ts` com Vitest
e Supertest, em vez de propor ferramenta nova.

### O Tracker — `docs/TRACKER.md`

É a peça mais chata de fazer e a mais útil para você. Cada linha liga um item de um documento à sua
origem: um `[hh:mm] Nome` da transcrição ou um caminho de arquivo. **Se você duvidar de qualquer
afirmação em qualquer documento, procure o item aqui e vá conferir na fonte.**

São 210 itens: 155 (73%) vêm da transcrição e 55 (26%) do código, cobrindo 22 arquivos distintos. Há
ainda uma tabela final, "Itens deliberadamente ausentes", listando o que foi dito na reunião mas
**não** entrou em nenhum documento — para que a ausência fique verificável e não pareça esquecimento.

### O README — `README.md`

O enunciado do desafio foi substituído pela documentação do processo: as ferramentas usadas, o
workflow em quatro sessões, três prompts customizados em blocos de código, as nove iterações
concretas e o roteiro de navegação da entrega. O enunciado original continua acessível por link para
o repositório base.

---

## 9. Os tipos de documento (o "vocabulário" da entrega)

| Documento | Responde | Analogia |
| --- | --- | --- |
| **PRD** | *Por que e o quê?* Problema, público, escopo, métricas | O que o PO escreveria |
| **RFC** | *Como pretendemos resolver?* Proposta de arquitetura aberta para revisão do time | Uma proposta que circula antes de virar tarefa |
| **ADR** | *Por que decidimos exatamente assim?* Uma decisão por arquivo, com as alternativas descartadas | A ata da decisão — o "porquê" que ninguém lembra 6 meses depois |
| **FDD** | *Como construir, em detalhe?* Fluxos, endpoints, erros, integração com o código | A especificação que o dev abre para começar a codar |
| **Tracker** | *De onde veio cada coisa?* Tabela ligando cada item ao timestamp da reunião ou ao arquivo | Rastreabilidade — a defesa contra a IA inventar requisito |

A regra que evita retrabalho: **os documentos não se repetem**. O RFC propõe, o ADR registra a
decisão fechada, o FDD detalha a implementação. Se o mesmo conteúdo aparece em dois, algum está no
lugar errado.

---

## 10. Onde estamos e o que falta

| Fase | Entregável | Estado |
| --- | --- | --- |
| 1 | 8 ADRs em `docs/adrs/` | ✅ **Feito** |
| 2 | `docs/RFC.md` | ✅ **Feito** |
| 3 | `docs/FDD.md` | ✅ **Feito** |
| 4 | `docs/PRD.md` | ✅ **Feito** |
| 5 | `docs/TRACKER.md` | ✅ **Feito** |
| 6 | `README.md` do processo | ✅ **Feito** |
| 7 | Revisão automática de consistência | ✅ **Feita** — ver abaixo |
| 8 | **Sua revisão de conteúdo** | ⬜ **É o que falta** |
| 9 | Commit/push no fork público e envio do link | ⬜ |

### O que a revisão automática já garantiu

| Verificação | Resultado |
| --- | --- |
| Todos os arquivos de código citados existem no repositório | ✅ 22 caminhos conferidos (os únicos "inexistentes" são os arquivos **a criar**, marcados como novos) |
| Todos os links entre documentos funcionam | ✅ nenhum quebrado |
| Todos os timestamps citados existem na transcrição | ✅ 51 timestamps distintos |
| Cada fala está atribuída a quem realmente falou | ✅ 85 atribuições conferidas contra a transcrição (2 imprecisões encontradas e corrigidas) |
| Todas as seções obrigatórias de PRD, RFC, FDD, ADRs e README | ✅ presentes |
| 8 ADRs, todos com as 5 seções do formato MADR | ✅ |
| Nenhum arquivo de `src/`, `prisma/` ou `tests/` alterado | ✅ a entrega é 100% documental |

**Sugestão de ordem de leitura para se situar** (umas 3 horas se for com calma):

1. `docs/adrs/README.md` — o índice, com uma frase por decisão. 5 minutos e você já sabe o desenho.
2. `docs/RFC.md`, só o **TL;DR** e a **seção 3** — a solução inteira, em nível de arquitetura.
3. `docs/adrs/ADR-001-outbox-no-mysql.md` — o coração da solução, e o ADR do qual todos os outros
   dependem.
4. `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` — o que mais cita código real; funciona como
   mapa do OMS e conversa direto com a seção 4 deste guia.
5. `docs/FDD.md`, **seções 5, 6 e 10** — os fluxos, os contratos e o que encosta em cada arquivo.
   Se você só puder ler uma coisa técnica, leia a seção 10: ela é o resumo do impacto no código.
6. O resto dos ADRs e do FDD, quando quiser o porquê de cada peça.

**Onde olhar com desconfiança na revisão** (é para isso que serve a sua leitura):

- Todo número de linha citado nos documentos foi conferido no arquivo real, mas confira por
  amostragem — por exemplo, `changeStatus` está mesmo na linha 126 de
  `src/modules/orders/order.service.ts`?
- Nenhuma frase deveria existir sem fonte. Se achar uma afirmação sem `[hh:mm]` nem caminho de
  arquivo por perto, é candidata a alucinação — foi essa regra que guiou toda a produção.
- Confira se nada que a reunião descartou virou requisito (lista logo abaixo).

**Duas coisas que não podem entrar nos documentos** (a reunião descartou explicitamente): e-mail de
alerta quando o webhook falha, dashboard visual para o cliente, webhooks de entrada e arquivamento
de linhas antigas. Rate limiting e escala multi-worker ficam como *questões em aberto*, não como
requisitos.
