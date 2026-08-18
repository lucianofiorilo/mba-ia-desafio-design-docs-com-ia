# Plano de Trabalho — Desafio Design Docs com IA

> Documento de trabalho interno (não faz parte da entrega). Consolida o entendimento do desafio
> e os passos para retomar a produção dos documentos em outra sessão.
>
> **Última atualização:** 2026-08-09 · **Status:** ✅ **pacote completo e revisado automaticamente** —
> falta a revisão de conteúdo do autor e o push no fork

---

## 1. O desafio em uma frase

Transformar a transcrição da reunião técnica (`TRANSCRICAO.md`) + o código do OMS existente em um
pacote de design docs (PRD, RFC, FDD, 5–8 ADRs, Tracker e README do processo) para a feature
**Sistema de Webhooks de Notificação de Pedidos** — sem alterar nenhuma linha de código.

- Enunciado completo: `README.md` (idêntico ao PDF `Desafio PDF.pdf` e à página da plataforma)
- Entrega: fork público no GitHub do repo base `devfullcycle/mba-ia-desafio-design-docs-com-ia`,
  link submetido na plataforma FullCycle
- Regra de ouro: **toda informação deve ser rastreável** à transcrição (timestamp + falante) ou ao
  código (caminho de arquivo). Nada inventado.

## 2. Estado atual

| Entregável | Arquivo | Estado |
| --- | --- | --- |
| ADRs (5–8) | `docs/adrs/ADR-NNN-*.md` | ✅ **8 ADRs escritos** (+ índice em `docs/adrs/README.md`) |
| RFC | `docs/RFC.md` | ✅ **escrito** (8 seções, 5 alternativas, 4 questões em aberto, 8 ADRs linkados) |
| FDD | `docs/FDD.md` | ✅ **escrito** (13 seções, 7 endpoints, 8 códigos `WEBHOOK_*`, 16 arquivos na integração) |
| PRD | `docs/PRD.md` | ✅ **escrito** (12 RFs, 10 RNFs, 4 objetivos com métrica, 6 itens fora de escopo, 6 riscos) |
| Tracker | `docs/TRACKER.md` | ✅ **escrito** (210 itens · 73% TRANSCRICAO · 55 CODIGO · 22 arquivos) |
| README do processo | `README.md` | ✅ **substituído** (3 prompts em bloco de código, 9 iterações) |

Contextualização (transcrição + código) **concluída** — resultado nas seções 3 a 6 abaixo.
Apoio de leitura para stack Node/TS: `GUIA-RAPIDO.md` (interno, não faz parte da entrega).

### ADRs produzidos (Fase 1)

| Arquivo | Decisão | Trechos-fonte |
| --- | --- | --- |
| `ADR-001-outbox-no-mysql.md` | Padrão Outbox no MySQL | `[09:03]`–`[09:08]`, `[09:40]`–`[09:41]`, `[09:51]` |
| `ADR-002-worker-em-processo-separado-com-polling.md` | Worker separado, polling 2s | `[09:08]`–`[09:14]`, `[09:28]`–`[09:30]` |
| `ADR-003-retry-com-backoff-exponencial-e-dlq.md` | 5 tentativas 1m/5m/30m/2h/12h + DLQ | `[09:14]`–`[09:19]`, `[09:35]`–`[09:36]`, `[09:42]` |
| `ADR-004-hmac-sha256-com-secret-por-endpoint.md` | HMAC-SHA256, secret por endpoint, rotação 24h | `[09:19]`–`[09:23]`, `[09:31]`–`[09:32]`, `[09:44]`, `[09:46]` |
| `ADR-005-entrega-at-least-once-com-x-event-id.md` | At-least-once com `X-Event-Id` | `[09:24]`–`[09:26]`, `[09:43]`–`[09:44]`, `[09:51]` |
| `ADR-006-reuso-dos-padroes-do-projeto.md` | Módulo convencional, reuso dos padrões | `[09:27]`–`[09:30]`, `[09:36]`, `[09:40]`–`[09:41]` |
| `ADR-007-snapshot-do-payload-na-insercao.md` | Snapshot do payload na inserção | `[09:51]`–`[09:52]`, `[09:43]` |
| `ADR-008-filtro-de-eventos-na-insercao.md` | Filtro de eventos aplicado na inserção | `[09:33]`–`[09:34]` |

**Desvio consciente do plano original:** o ADR-008 previsto era "payload enxuto"; virou "filtro de
eventos na inserção". Motivo: o formato do payload (`[09:43]`) foi enunciado por Diego sem
alternativa real em debate — é contrato, cabe no FDD. Já o filtro teve pergunta e resposta explícitas
(`[09:34]` Diego × Bruno), tem alternativa concreta (filtrar no envio) e gera consequências
arquiteturais reais: acrescenta uma leitura à transação de `changeStatus` e elimina backfill.

**Cobertura dos critérios de aceite dos ADRs:** 8 arquivos (limite é 5–8) · todos com Status,
Contexto, Decisão, Alternativas Consideradas e Consequências (com trade-off explícito) · as 6
decisões principais do enunciado estão cobertas por ADR-001 a ADR-006 · ADR-006 é o que mais cita
código real (12 arquivos com linha), e ADR-001/002/003/004/008 também citam arquivos.

## 3. As 6 decisões principais da reunião (esqueleto dos ADRs)

| # | Decisão | Alternativa descartada | Fonte |
| --- | --- | --- | --- |
| 1 | **Padrão Outbox no MySQL** — evento inserido na `webhook_outbox` dentro da mesma transação do `changeStatus`; índices em status + created_at | Disparo síncrono no service (trava transação, sem rollback possível); Redis Streams (overengineering p/ time pequeno) | `[09:03]–[09:08]` Bruno/Diego/Larissa |
| 2 | **Worker em processo separado, polling 2s** — entry nova `src/worker.ts`, `npm run worker`, mesmo banco, PrismaClient próprio (instância por processo) | Trigger de banco (MySQL não tem NOTIFY/LISTEN; não notifica processo externo) | `[09:09]–[09:11]`, `[09:30]` Diego/Larissa/Bruno |
| 3 | **Retry backoff exponencial + DLQ** — 5 tentativas: 1m/5m/30m/2h/12h (~15h de janela); DLQ em tabela separada `webhook_dead_letter` (payload, motivo, timestamp); replay manual via endpoint admin | 3 tentativas (agressivo demais — houve cliente com manutenção de 2h); retry indefinido (evento pendurado p/ sempre); marcar "failed" na própria outbox | `[09:14]–[09:18]` Diego/Bruno/Larissa |
| 4 | **HMAC-SHA256 com secret por endpoint** — assinatura do corpo em `X-Signature`; secret única por endpoint (não global); rotação via API com grace period de 24h da secret antiga | Secret global da plataforma ("se vaza uma, vaza tudo") | `[09:19]–[09:22]` Sofia |
| 5 | **At-least-once com `X-Event-Id`** — UUID gerado na inserção na outbox; dedup é responsabilidade do cliente (padrão Stripe/GitHub) | Exactly-once (exigiria coordenação dos dois lados, complexidade alta) | `[09:24]–[09:26]` Diego/Sofia/Larissa |
| 6 | **Reuso dos padrões do projeto** — módulo `src/modules/webhooks` (controller/service/repository/routes/schemas), `AppError` + códigos `WEBHOOK_*`, Pino, error middleware, `requireRole`, Zod, UUID | Introduzir libs/padrões novos | `[09:27]–[09:30]`, `[09:51]` Bruno/Larissa |

### Decisões secundárias (podem ficar só no FDD ou virar ADR extra)

- **Snapshot do payload na inserção** da outbox (não renderizar no envio) — `[09:51]–[09:52]` Bruno/Larissa/Diego
- **Timeout HTTP do worker: 10s** → falha e retry — `[09:42]` Diego
- **Payload enxuto**: event_id, event_type `order.status_changed`, timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id, total_cents; **sem items** (cliente busca `GET /orders/:id`) — `[09:43]` Diego
- **Headers**: `X-Event-Id`, `X-Signature`, `X-Timestamp` (detecção de replay attack), `X-Webhook-Id`, `Content-Type: application/json` — `[09:44]` Diego/Sofia
- **Filtro de eventos na inserção** da outbox (não no envio; se ninguém escuta o status, nem insere) — `[09:34]` Bruno/Diego
- **Limite de payload 64KB** → erro (não trunca) — `[09:23]–[09:24]` Sofia/Diego/Larissa
- **HTTPS obrigatório** na URL do webhook — validação Zod, recusa http — `[09:23]` Sofia
- **Ordering**: garantido só por order_id enquanto single-worker; limitação documentada — `[09:12]–[09:14]` Diego/Larissa

## 4. Requisitos funcionais (PRD exige mínimo 8)

1. Cadastro de webhook — `POST` com url, lista de status a ouvir, customer_id no body/path (não do JWT); **secret gerada pelo sistema** e devolvida na criação — `[09:31]–[09:32]` Marcos/Larissa
2. Edição — `PATCH` — `[09:33]` Bruno
3. Remoção — `DELETE` — `[09:33]` Bruno
4. Listagem por customer — `GET` — `[09:33]` Bruno
5. Filtro de eventos por endpoint (lista de status) — `[09:33]–[09:34]` Marcos/Bruno
6. Histórico de entregas — `GET /webhooks/:id/deliveries` (últimos 100, sucesso/falha, payload, response, tempo de resposta) — `[09:34]` Marcos
7. Replay de DLQ — `POST /admin/webhooks/dead-letter/:id/replay`, **role ADMIN** obrigatória + log de auditoria de quem fez — `[09:18]`, `[09:35]–[09:36]` Diego/Sofia/Larissa
8. Rotação de secret via API (grace 24h) — `[09:21]` Sofia
9. Notificação de mudança de status em <10s (polling 2s cobre) — `[09:02]`, `[09:09]` Marcos/Diego
10. CRUD de configuração com qualquer role autenticada (endurecer depois) — `[09:36]–[09:37]` Marcos/Sofia

## 5. Fora de escopo / adiado / questões em aberto

**NUNCA deixar estes itens virarem requisito nos documentos** — a reunião descartou ou adiou:

| Item | Destino | Fonte |
| --- | --- | --- |
| Email de alerta quando webhook falha | Adiado p/ próxima fase | `[09:37]–[09:38]` Larissa: "Não. Email tá fora de escopo dessa fase" |
| Dashboard visual p/ cliente | Fora de escopo (projeto do time de frontend) | `[09:39]–[09:40]` Larissa |
| Rate limiting de envio | Questão em aberto — "observar e decidir depois" | `[09:38]–[09:39]` Diego/Larissa |
| Escala multi-worker / ordering global | Questão em aberto — "problema do futuro" (particionar por order_id ou lock pessimista) | `[09:13]` Diego |
| Arquivamento de linhas entregues (~30 dias) | Fora do escopo da feature | `[09:08]` Diego |
| Webhooks inbound (cliente → nós) | Fora de escopo — só outbound | `[09:02]` Marcos/Sofia |

Uso nos docs: PRD "Fora de escopo" (exige ≥2) → email, dashboard, inbound, arquivamento.
RFC "Questões em aberto" (exige ≥2) → rate limiting, escala multi-worker; citar também endurecimento
de roles do CRUD (`[09:37]` Sofia: "Por enquanto sim. Mais pra frente a gente pode endurecer").

## 6. Ganchos verificados no código (FDD "Integração com o sistema existente" exige ≥4)

| Arquivo | Papel na feature |
| --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus()` (linha 126) — ponto de extensão crítico: transação já faz update + history + estoque; entra a chamada `publishWebhookEvent(tx, order, fromStatus, toStatus)` (função pura recebendo o tx, proposta do Bruno `[09:40]–[09:41]`) |
| `src/modules/orders/order.status.ts` | Máquina de estados: PENDING→PAID→PROCESSING→SHIPPED→DELIVERED (+CANCELLED) — define os event_types possíveis |
| `src/shared/errors/app-error.ts` | Classe base `AppError` (statusCode, errorCode, details) a estender |
| `src/shared/errors/http-errors.ts` | Modelo de erros específicos (`InsufficientStockError` etc.) — replicar como `WebhookNotFoundError` etc. com códigos `WEBHOOK_*` |
| `src/middlewares/auth.middleware.ts` | `authenticate` + `requireRole('ADMIN')` — reuso direto no replay de DLQ |
| `src/middlewares/error.middleware.ts` | Já trata AppError/Zod/Prisma — pega os erros novos sem mudança (`[09:29]` Bruno) |
| `src/shared/logger/index.ts` | Logger Pino — reuso no worker |
| `prisma/schema.prisma` | Padrões a seguir nas tabelas novas: UUID `@db.Char(36)`, `@@map` snake_case, `@@index`; enum `OrderStatus` referenciado pelo filtro de eventos |
| `src/server.ts` | Modelo para a entry nova `src/worker.ts` (`[09:11]` Larissa) |

Tabelas novas (só documentar, não criar): `webhook_endpoints` (url, secret, customer_id, ativo, lista de status), `webhook_outbox` (payload snapshot, status pendente/processando/falhou/entregue, tentativas), `webhook_dead_letter`, entregas p/ o histórico.

## 7. Contexto de negócio (PRD)

- Demanda formal de 3 clientes B2B: **Atlas Comercial, MaxDistribuição e Nova Cargo** — hoje fazem polling no `GET /orders` (integração lenta e cara) — `[09:00]` Marcos
- **Risco de churn**: Atlas ameaça migrar p/ concorrente se não entregar até fim do trimestre — `[09:00]` Marcos
- "Tempo real" = **<10 segundos** — `[09:02]` Marcos (métrica quantitativa p/ o PRD)
- Prazo: **3 sprints**, incluindo **2 dias úteis de revisão de segurança da Sofia** antes do deploy — `[09:45]–[09:47]` Larissa/Sofia
- Marcos documenta integração no portal do desenvolvedor (dedup por event_id destacado) — `[09:26]`, `[09:40]`

## 8. Passos para retomar (ordem de produção)

Abrir o Claude Code neste diretório e seguir:

1. ~~**ADRs primeiro** (`docs/adrs/`)~~ — ✅ **concluído em 2026-08-09**: 8 ADRs em formato MADR
   mais o índice em `docs/adrs/README.md`. Ver tabela na seção 2.
2. ~~**RFC** (`docs/RFC.md`)~~ — ✅ **concluído em 2026-08-09**: autor Larissa (`[09:50]`), status
   "Em revisão", 5 alternativas descartadas com trade-off, 4 questões em aberto, 8 ADRs linkados.
3. ~~**FDD** (`docs/FDD.md`)~~ — ✅ **concluído em 2026-08-09**: 13 seções, 5 fluxos, 7 endpoints com
   request/response reais, 8 códigos `WEBHOOK_*`, observabilidade completa e a seção obrigatória de
   integração com 16 arquivos do código (exigência era ≥4).
4. **PRD** (`docs/PRD.md`) — consolidação de alto nível. ≥8 RFs (seção 4), ≥1 métrica quantitativa
   (latência <10s; polling 2s), "Fora de escopo" ≥2 itens (seção 5), ≥2 riscos com
   probabilidade/impacto/mitigação (churn Atlas; vazamento de secret; cliente indisponível >15h).
5. ~~**Tracker** (`docs/TRACKER.md`)~~ — ✅ **concluído em 2026-08-09**: 210 itens, 73% com fonte na
   transcrição, 55 no código, 22 arquivos distintos, mais a tabela de itens deliberadamente ausentes.
6. ~~**README do processo** (`README.md`)~~ — ✅ **concluído em 2026-08-09**: 3 prompts em bloco de
   código, 9 iterações concretas, roteiro de navegação; enunciado original preservado por link.
7. ~~**Revisão final automática**~~ — ✅ **concluída em 2026-08-09**. Resultados:
   - 22 caminhos de código citados conferidos: todos existem (os únicos ausentes são os arquivos
     **a criar**, e cada menção está marcada como nova).
   - Nenhum link markdown quebrado entre os documentos.
   - 51 timestamps distintos citados: todos existem em `TRANSCRICAO.md`.
   - 85 atribuições `[hh:mm] Nome` conferidas falante a falante; **2 imprecisões encontradas e
     corrigidas** (RNF-03 do PRD e uma citação de intervalo no ADR-003, ambas com o falante ausente
     no minuto final do intervalo).
   - Estatísticas do tracker recontadas: a primeira versão declarava 160/74%/19, os números reais
     são 210/73%/22 — corrigido.
   - Todas as seções obrigatórias de PRD, RFC, FDD, ADRs e README presentes; 8 ADRs, todos com as 5
     seções MADR.
   - Nenhum arquivo de `src/`, `prisma/` ou `tests/` foi alterado.
8. **Revisão de conteúdo pelo autor** — ⬜ pendente. A revisão automática cobre consistência formal,
   não julgamento: continua sendo necessário ler os documentos e discordar do que for o caso.
9. **Entrega** — ⬜ commit/push no fork público e submeter a URL na "Área de entrega" da plataforma.

## 9. Registro de iterações (matéria-prima para o README do processo)

O README final exige ≥2 prompts customizados e ≥2 iterações concretas. Registrar aqui **enquanto
acontecem**, senão some.

### Fase 1 — ADRs (2026-08-09)

**Prompt usado (Claude Code, com o repo aberto):**

```
Fase 1: produza os ADRs. Antes de escrever qualquer coisa, releia TRANSCRICAO.md inteira e
abra os arquivos de código que o PLANO-DE-TRABALHO.md aponta como ganchos — não confie no
resumo do plano, confirme cada gancho no arquivo real e anote o número da linha.

Regras:
- Formato MADR: Status, Contexto, Decisão, Alternativas Consideradas, Consequências
  (positivas, negativas e um parágrafo de trade-off explícito).
- Toda afirmação precisa de fonte: timestamp [hh:mm] + falante, ou caminho de arquivo:linha.
  Se não conseguir citar a fonte, não escreva a frase.
- Alternativa "considerada" só vale se alguém realmente defendeu ou levantou na reunião. Se
  incluir uma alternativa plausível não debatida, marque explicitamente como tal.
- Não transforme em requisito nada que a reunião descartou ou adiou.
```

**Iteração 1 — conjunto de ADRs ajustado.** O plano previa `ADR-008 = payload enxuto`. Ao reler a
transcrição, `[09:43]` é Diego enunciando o formato do payload sem que ninguém proponha alternativa
— é contrato, não decisão arquitetural, e o lugar disso é o FDD. Trocado por **filtro de eventos na
inserção** (`[09:34]`), que tem pergunta explícita de Diego, resposta de Bruno, alternativa real
(filtrar no envio) e consequência arquitetural concreta: acrescenta uma leitura à transação de
`changeStatus` e elimina backfill de eventos.

**Iteração 2 — consequências vindas do código, não da transcrição.** A primeira leitura produziria
ADRs que só reorganizam falas da reunião. Abrindo os arquivos, apareceram dois achados que ninguém
mencionou na call e que valem como consequência documentada: (a) `src/shared/logger/index.ts:4-11`
tem redaction para `password`, `token` e `accessToken`, mas **não** para `secret` — risco direto
para o ADR-004, que introduz secrets no banco, ainda mais depois de Diego relatar em `[09:22]` um
cliente que vazou secret em log; (b) `src/config/database.ts` já separa `createPrismaClient()` do
singleton `prisma`, o que dá suporte concreto à decisão do worker ter client próprio (`[09:30]`).

**Iteração 3 — evitar alternativa inventada.** O ADR-004 tinha só uma alternativa real na
transcrição (secret global). Em vez de fabricar um debate, a segunda alternativa ("confiar só no
TLS") entrou marcada como linha de base implícita, com a observação de que ninguém a defendeu na
reunião.

### Fase 2 — RFC (2026-08-09)

**Prompt usado:**

```
Fase 2: escreva o RFC. Nível ARQUITETURA — se uma frase couber no FDD, ela não entra aqui.
Nada de payload de exemplo, código de erro ou schema de tabela; endpoints só como famílias.

- Autor e revisores: tire da transcrição, não invente papéis.
- Alternativas: reaproveite as que já estão nos ADRs 001-005, mas escreva o trade-off do
  ponto de vista de "por que não seguimos por aqui", não repita o texto do ADR.
- Questões em aberto: só o que a reunião levantou e NÃO decidiu. Adiado conta; descartado
  não conta (email e dashboard foram descartados, vão para "fora de escopo" do PRD).
- Termine com uma seção dizendo o que o documento não cobre e para onde ir.
```

**Iteração 4 — autoria rastreável em vez de genérica.** A primeira versão ia sair com "Autor: Time
de Engenharia". A transcrição resolve isso melhor: em `[09:50]` Larissa diz *"Eu vou abrir o doc de
design da feature e marcar uma sessão pro Bruno e o Diego revisarem comigo"*. Autor virou Larissa,
status "Em revisão" e revisores Bruno e Diego — tudo com fonte, e o metadado deixa de ser
preenchimento de formulário.

**Iteração 5 — a quarta questão em aberto.** A reunião oferece três pontos adiados prontos (rate
limiting `[09:39]`, multi-worker `[09:13]`, endurecer roles `[09:37]`). Cruzando ADR-004 com o
código, apareceu uma quarta lacuna real: decidiu-se ter secret por endpoint, mas ninguém disse se
ela fica cifrada em repouso — e Sofia reservou dois dias justamente para olhar "HMAC e geração de
secret" (`[09:46]`). Entrou como questão em aberto nº 4, explicitamente endereçada a essa revisão.

**Iteração 6 — fronteira entre documentos.** Na primeira passada o RFC começou a listar os endpoints
com verbos e paths, o que é FDD. Cortado para "três famílias de endpoints" mais um ponteiro. Foi
acrescentada a seção 8 ("O que este documento não cobre") para tornar a fronteira explícita, já que
duplicação entre documentos é critério de avaliação do desafio.

### Fase 3 — FDD (2026-08-09)

**Prompt usado:**

```
Fase 3: escreva o FDD. Antes de inventar qualquer contrato, abra o código e descubra o
formato REAL da API: prefixo das rotas, envelope de sucesso, envelope de erro, formato de
paginação, código HTTP de cada verbo. Os exemplos de JSON têm que ser plausíveis nesse
sistema, não genéricos.

- Cada código WEBHOOK_* precisa dizer qual classe de erro existente ele estende e por quê.
- Se a transcrição sugerir um código que não faz sentido no desenho final, NÃO inclua —
  explique a ausência.
- Seção "Integração com o sistema existente": tabela arquivo por arquivo, dizendo também o
  que NÃO muda. Cite linha.
- Onde a reunião não decidiu algo que a implementação precisa saber, marque como pergunta
  aberta com recomendação, em vez de decidir por conta e apresentar como se fosse decidido.
```

**Iteração 7 — contratos ancorados no código, não no formato "de livro".** A primeira tentação era
escrever respostas no envelope `{ success: true, data: {...} }`, que é o padrão genérico. Abrindo o
código: `src/app.ts:67` monta tudo sob `/api/v1`; os controllers devolvem o objeto cru
(`order.controller.ts:22`); listagens usam `{ data, pagination }` de `paginated()`
(`src/shared/http/response.ts:22`); `DELETE` responde `204` sem corpo (`order.controller.ts:51`); e
erro é `{ error: { code, message, details? } }` (`error.middleware.ts:15`). Todos os exemplos do FDD
foram reescritos nesses formatos — um FDD com envelope inventado seria inconsistente com o próprio
sistema que ele diz estender.

**Iteração 8 — remoção de um código de erro citado na reunião.** Bruno lista
`WEBHOOK_SECRET_REQUIRED` em `[09:28]` como exemplo de nomenclatura. Só que a secret é gerada pelo
sistema (`[09:31]` Marcos): não existe requisição em que o cliente possa omiti-la. Copiar a fala
teria criado contradição interna. O código foi excluído e a ausência ficou documentada na seção 7,
junto com o caso do `403` do replay, que sai como `FORBIDDEN` porque reusamos o `requireRole`
(`http-errors.ts:21`) em vez de criar autorização paralela.

**Iteração 9 — lacuna de segurança transformada em pergunta, não em decisão.** A reunião mandou
assinar "o payload" (`[09:20]`) e enviar `X-Timestamp` para o cliente detectar replay attack
(`[09:44]`), mas nunca disse se o timestamp entra no material assinado — e, se não entrar, o header
é forjável. Em vez de decidir sozinho e apresentar como se fosse da reunião, a seção 6.9 registra o
problema, recomenda assinar `timestamp + "." + corpo` e encaminha explicitamente para a revisão de
segurança da Sofia (`[09:46]`).

### Regras permanentes

- **Não alterar** `src/`, `prisma/`, `tests/`, configs, `TRANSCRICAO.md` — entrega 100% documental.
- Todo item novo nos docs nasce com fonte identificada (timestamp ou caminho de arquivo).
- Documentos não se repetem: RFC propõe (arquitetura), ADR registra decisão, FDD detalha implementação,
  PRD consolida produto. Duplicação = conteúdo no lugar errado.
- Esperado iterar 3–5 ciclos de geração → revisão crítica → ajuste. Registrar os ajustes p/ o README.
