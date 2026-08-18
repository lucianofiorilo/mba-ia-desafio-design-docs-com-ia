# Tracker de Rastreabilidade

Referência cruzada entre cada item registrado nos documentos e sua origem — um timestamp da
transcrição (`TRANSCRICAO.md`) ou um arquivo do código. Serve a dois propósitos: permitir que
qualquer leitor descubra de onde veio uma decisão, e funcionar como defesa contra alucinação. **Item
sem localização preenchida não entra na documentação.**

- **Fonte `TRANSCRICAO`** → timestamp e falante, no formato `[hh:mm] Nome`
- **Fonte `CODIGO`** → caminho de arquivo real do repositório

Resumo de cobertura ao final, na seção "Estatísticas".

---

## PRD — `docs/PRD.md`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Demanda formal de três clientes B2B: Atlas Comercial, MaxDistribuição e Nova Cargo | TRANSCRICAO | `[09:00] Marcos` |
| PRD-CTX-02 | docs/PRD.md | Contexto | Clientes hoje fazem polling no `GET /orders`; integração lenta e cara para eles | TRANSCRICAO | `[09:00] Marcos` |
| PRD-CTX-03 | docs/PRD.md | Restrição | Escopo é outbound apenas — clientes recebem, não enviam | TRANSCRICAO | `[09:02] Marcos` |
| PRD-CTX-04 | docs/PRD.md | Contexto | Confirmação de que outbound simplifica o desenho | TRANSCRICAO | `[09:03] Sofia` |
| PRD-CTX-05 | docs/PRD.md | Contexto | Sistema atual não possui nenhum mecanismo de notificação, evento ou fila | CODIGO | `src/routes/index.ts` |
| PRD-OBJ-01 | docs/PRD.md | Métrica | Meta de latência: entrega abaixo de 10 segundos ("tempo real" para os clientes) | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OBJ-02 | docs/PRD.md | Métrica | Piso técnico de 2 segundos, decorrente do ciclo de verificação | TRANSCRICAO | `[09:09] Diego` |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Três clientes integrados até o fim do trimestre; Atlas quer para o fim de novembro | TRANSCRICAO | `[09:45] Marcos` |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Zero eventos perdidos após o commit da mudança de status | TRANSCRICAO | `[09:40] Bruno` |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Entrega em três sprints, com a revisão de segurança incluída | TRANSCRICAO | `[09:46] Larissa` |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL, cliente e lista de status; secret gerada pelo sistema e devolvida na criação | TRANSCRICAO | `[09:31] Marcos` |
| PRD-FR-01b | docs/PRD.md | Requisito Funcional | `customer_id` vai no corpo ou no path, não é lido do JWT | TRANSCRICAO | `[09:32] Larissa` |
| PRD-FR-01c | docs/PRD.md | Restrição | JWT atual representa o usuário operador, não o cliente | TRANSCRICAO | `[09:32] Bruno` |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar webhook via `PATCH` | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remover webhook via `DELETE` | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente via `GET` | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro de eventos por endpoint, como lista de status ouvidos | TRANSCRICAO | `[09:33] Marcos` |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Histórico de entregas: sucesso/falha, payload, resposta e tempo de resposta | TRANSCRICAO | `[09:34] Marcos` |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Replay manual de dead letter por endpoint administrativo | TRANSCRICAO | `[09:18] Diego` |
| PRD-FR-07b | docs/PRD.md | Restrição | Replay exige role `ADMIN` e registra quem executou, para auditoria | TRANSCRICAO | `[09:36] Sofia` |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotação de secret pela API, com a anterior válida por 24h | TRANSCRICAO | `[09:21] Sofia` |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Notificar a cada mudança de status ouvida pelo endpoint | TRANSCRICAO | `[09:02] Marcos` |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Reentrega automática com até cinco tentativas, depois arquivamento | TRANSCRICAO | `[09:15] Diego` |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Entrega assinada, verificável pelo cliente | TRANSCRICAO | `[09:19] Sofia` |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | CRUD de configuração acessível a qualquer role autenticada | TRANSCRICAO | `[09:37] Sofia` |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10s; ciclo de verificação de 2s | TRANSCRICAO | `[09:09] Diego` |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Evento gravado na mesma transação da mudança de status | TRANSCRICAO | `[09:40] Bruno` |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once; cliente deduplica | TRANSCRICAO | `[09:24] Diego` |
| PRD-NFR-04 | docs/PRD.md | Restrição | Ordering garantido só por pedido e só com worker único | TRANSCRICAO | `[09:12] Diego` |
| PRD-NFR-04b | docs/PRD.md | Restrição | Limitação de ordering registrada como conhecida | TRANSCRICAO | `[09:13] Larissa` |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos na chamada ao cliente | TRANSCRICAO | `[09:42] Diego` |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint, nunca global | TRANSCRICAO | `[09:21] Sofia` |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | URL do webhook deve ser HTTPS; `http` é recusado | TRANSCRICAO | `[09:23] Sofia` |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB de payload, com erro em vez de truncamento | TRANSCRICAO | `[09:24] Diego` |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Replay auditável | TRANSCRICAO | `[09:36] Sofia` |
| PRD-NFR-10 | docs/PRD.md | Restrição | Nenhuma tecnologia ou infraestrutura nova | TRANSCRICAO | `[09:29] Bruno` |
| PRD-ESCOPO-01 | docs/PRD.md | Fora de Escopo | E-mail de alerta ao cliente quando o webhook falha — adiado | TRANSCRICAO | `[09:37] Larissa` |
| PRD-ESCOPO-02 | docs/PRD.md | Fora de Escopo | Dashboard visual para o cliente — projeto do time de frontend | TRANSCRICAO | `[09:40] Larissa` |
| PRD-ESCOPO-03 | docs/PRD.md | Fora de Escopo | Webhooks de entrada (inbound) | TRANSCRICAO | `[09:02] Marcos` |
| PRD-ESCOPO-04 | docs/PRD.md | Fora de Escopo | Arquivamento de linhas entregues após ~30 dias | TRANSCRICAO | `[09:08] Diego` |
| PRD-ESCOPO-05 | docs/PRD.md | Fora de Escopo | Rate limiting de envio — observar e decidir depois | TRANSCRICAO | `[09:39] Diego` |
| PRD-ESCOPO-06 | docs/PRD.md | Fora de Escopo | Escala multi-worker e ordering global — problema do futuro | TRANSCRICAO | `[09:13] Diego` |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atraso leva a Atlas ao concorrente | TRANSCRICAO | `[09:00] Marcos` |
| PRD-RISCO-02 | docs/PRD.md | Risco | Vazamento de secret — já ocorreu em log de aplicação de um cliente | TRANSCRICAO | `[09:22] Diego` |
| PRD-RISCO-03 | docs/PRD.md | Risco | Eventos parados na dead letter sem alerta (sem e-mail nem painel) | TRANSCRICAO | `[09:38] Marcos` |
| PRD-RISCO-04 | docs/PRD.md | Risco | Cliente indisponível por mais de ~15h perde a entrega automática | TRANSCRICAO | `[09:17] Marcos` |
| PRD-RISCO-05 | docs/PRD.md | Risco | Cliente que não deduplica processa evento repetido | TRANSCRICAO | `[09:25] Sofia` |
| PRD-RISCO-06 | docs/PRD.md | Risco | Transação de `changeStatus` fica mais lenta, afetando o fluxo central de pedidos | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança de Sofia (2 dias úteis) é bloqueante para o deploy | TRANSCRICAO | `[09:46] Sofia` |
| PRD-DEP-02 | docs/PRD.md | Dependência | Marcos documenta a integração no portal do desenvolvedor | TRANSCRICAO | `[09:26] Marcos` |
| PRD-DEP-03 | docs/PRD.md | Dependência | Depende da máquina de estados do pedido para definir os eventos possíveis | CODIGO | `src/modules/orders/order.status.ts` |
| PRD-ACEITE-01 | docs/PRD.md | Critério de Aceitação | Revisão de segurança concluída antes de subir | TRANSCRICAO | `[09:49] Sofia` |
| PRD-TESTE-01 | docs/PRD.md | Estratégia de Teste | Testes de integração de API no padrão já existente no projeto (Vitest + Supertest) | CODIGO | `tests/orders.test.ts` |
| PRD-TESTE-02 | docs/PRD.md | Estratégia de Teste | Infraestrutura de teste já disponível: setup e factories | CODIGO | `tests/helpers/factories.ts` |
| PRD-TESTE-03 | docs/PRD.md | Estratégia de Teste | Testes ponta a ponta previstos na estimativa das sprints | TRANSCRICAO | `[09:46] Larissa` |

---

## RFC — `docs/RFC.md`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-META-01 | docs/RFC.md | Metadado | Larissa é a autora do documento de design da feature | TRANSCRICAO | `[09:50] Larissa` |
| RFC-META-02 | docs/RFC.md | Metadado | Bruno e Diego são os revisores convocados | TRANSCRICAO | `[09:50] Larissa` |
| RFC-PROP-01 | docs/RFC.md | Decisão | Padrão outbox: evento gravado na mesma transação da mudança de status | TRANSCRICAO | `[09:06] Diego` |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker em processo separado, polling de 2 segundos | TRANSCRICAO | `[09:09] Diego` |
| RFC-PROP-03 | docs/RFC.md | Decisão | Assinatura HMAC-SHA256 com secret por endpoint | TRANSCRICAO | `[09:22] Sofia` |
| RFC-PROP-04 | docs/RFC.md | Decisão | Retry com backoff e dead letter em tabela separada | TRANSCRICAO | `[09:17] Larissa` |
| RFC-PROP-05 | docs/RFC.md | Decisão | Filtro de eventos aplicado na inserção | TRANSCRICAO | `[09:34] Bruno` |
| RFC-PROP-06 | docs/RFC.md | Decisão | Snapshot do payload gravado na inserção | TRANSCRICAO | `[09:52] Larissa` |
| RFC-PROP-07 | docs/RFC.md | Decisão | Publicação via função que recebe o client transacional | TRANSCRICAO | `[09:41] Bruno` |
| RFC-PROP-08 | docs/RFC.md | Trade-off | Garantias e limites: sem perda de evento, mas sem entrega única | TRANSCRICAO | `[09:24] Diego` |
| RFC-ALT-01 | docs/RFC.md | Trade-off | Disparo síncrono descartado: cliente lento trava mudança de status de outros pedidos | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-01b | docs/RFC.md | Trade-off | Síncrono também impossibilita resposta correta quando o cliente está fora do ar | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-02 | docs/RFC.md | Trade-off | Redis Streams descartado: infraestrutura nova, overengineering para time pequeno | TRANSCRICAO | `[09:07] Diego` |
| RFC-ALT-02b | docs/RFC.md | Trade-off | Broker externo foi cogitado por Larissa antes do descarte | TRANSCRICAO | `[09:07] Larissa` |
| RFC-ALT-03 | docs/RFC.md | Trade-off | Trigger de banco descartada: MySQL não tem NOTIFY/LISTEN nem notifica processo externo | TRANSCRICAO | `[09:09] Diego` |
| RFC-ALT-03b | docs/RFC.md | Trade-off | Trigger foi proposta por Bruno como alternativa mais reativa | TRANSCRICAO | `[09:09] Bruno` |
| RFC-ALT-04 | docs/RFC.md | Trade-off | Exactly-once descartado: exigiria coordenação dos dois lados | TRANSCRICAO | `[09:25] Diego` |
| RFC-ALT-05 | docs/RFC.md | Trade-off | Três tentativas descartadas: janela curta demais para manutenção de duas horas | TRANSCRICAO | `[09:16] Diego` |
| RFC-ALT-05b | docs/RFC.md | Trade-off | Três tentativas foi proposta de Bruno, por ser mais agressiva | TRANSCRICAO | `[09:16] Bruno` |
| RFC-ABERTO-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | `[09:39] Larissa` |
| RFC-ABERTO-01b | docs/RFC.md | Questão em Aberto | Cenário que originou a dúvida: 50 pedidos mudando em um minuto | TRANSCRICAO | `[09:38] Diego` |
| RFC-ABERTO-02 | docs/RFC.md | Questão em Aberto | Escala multi-worker: particionar por `order_id` ou lock pessimista, no futuro | TRANSCRICAO | `[09:13] Diego` |
| RFC-ABERTO-03 | docs/RFC.md | Questão em Aberto | Endurecimento futuro da autorização no CRUD de configuração | TRANSCRICAO | `[09:37] Sofia` |
| RFC-ABERTO-04 | docs/RFC.md | Questão em Aberto | Proteção das secrets em repouso, a decidir na revisão de segurança | TRANSCRICAO | `[09:46] Sofia` |
| RFC-IMP-01 | docs/RFC.md | Impacto | Transação de `changeStatus` ganha uma leitura e uma escrita | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-IMP-02 | docs/RFC.md | Impacto | Quatro tabelas novas e uma migration, seguindo as convenções existentes | CODIGO | `prisma/schema.prisma` |
| RFC-IMP-03 | docs/RFC.md | Impacto | Segunda unidade de deploy: o processo do worker | TRANSCRICAO | `[09:11] Diego` |
| RFC-PLANO-01 | docs/RFC.md | Restrição | Três sprints estimados, distribuídos entre as frentes de trabalho | TRANSCRICAO | `[09:46] Larissa` |

---

## FDD — `docs/FDD.md`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-CTX-01 | docs/FDD.md | Contexto | Transação de `changeStatus` já faz update, histórico e estoque | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-01 | docs/FDD.md | Decisão | `webhook_endpoints` guarda url, secret, `customer_id` e estado ativo | TRANSCRICAO | `[09:21] Bruno` |
| FDD-DADOS-02 | docs/FDD.md | Decisão | Campos de rotação: secret anterior e prazo de expiração de 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-DADOS-03 | docs/FDD.md | Decisão | `webhook_outbox` com índice em status e em `created_at`, lida em batch pequeno | TRANSCRICAO | `[09:08] Diego` |
| FDD-DADOS-04 | docs/FDD.md | Decisão | Chave primária UUID, seguindo o padrão do projeto | TRANSCRICAO | `[09:51] Larissa` |
| FDD-DADOS-04b | docs/FDD.md | Restrição | Convenções de modelo: UUID `@db.Char(36)`, `@@map` snake_case, `@@index` | CODIGO | `prisma/schema.prisma` |
| FDD-DADOS-05 | docs/FDD.md | Decisão | `webhook_dead_letter` guarda payload, motivo da falha e timestamp | TRANSCRICAO | `[09:18] Diego` |
| FDD-DADOS-06 | docs/FDD.md | Decisão | `webhook_deliveries` guarda resultado, payload, resposta e tempo de resposta | TRANSCRICAO | `[09:34] Marcos` |
| FDD-FLUXO-01 | docs/FDD.md | Decisão | Publicação dentro da transação; falha ao inserir derruba a transação | TRANSCRICAO | `[09:40] Bruno` |
| FDD-FLUXO-02 | docs/FDD.md | Decisão | `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebe o tx, sem injetar repositório | TRANSCRICAO | `[09:41] Bruno` |
| FDD-FLUXO-02b | docs/FDD.md | Decisão | Aprovação da forma: função pura recebendo o tx | TRANSCRICAO | `[09:41] Diego` |
| FDD-FLUXO-03 | docs/FDD.md | Decisão | Se nenhum endpoint do cliente ouve o status, nada é gravado | TRANSCRICAO | `[09:34] Bruno` |
| FDD-FLUXO-04 | docs/FDD.md | Decisão | Worker lê os pendentes mais antigos a cada 2 segundos e marca o resultado | TRANSCRICAO | `[09:09] Diego` |
| FDD-FLUXO-05 | docs/FDD.md | Decisão | Ordem de processamento por `created_at`, o que dá ordering por pedido | TRANSCRICAO | `[09:12] Diego` |
| FDD-FLUXO-06 | docs/FDD.md | Decisão | Backoff 1m/5m/30m/2h/12h, cinco tentativas | TRANSCRICAO | `[09:17] Diego` |
| FDD-FLUXO-07 | docs/FDD.md | Decisão | Replay recoloca o evento na outbox como pendente | TRANSCRICAO | `[09:18] Diego` |
| FDD-FLUXO-08 | docs/FDD.md | Decisão | Rotação: secret nova imediata, antiga válida por 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Payload com event_id, event_type, timestamp, order_id, order_number, from/to_status, customer_id, total_cents | TRANSCRICAO | `[09:43] Diego` |
| FDD-PAYLOAD-02 | docs/FDD.md | Decisão | Sem os itens do pedido, para não inflar; cliente busca em `GET /orders/:id` | TRANSCRICAO | `[09:43] Diego` |
| FDD-PAYLOAD-03 | docs/FDD.md | Decisão | Payload enxuto confirmado | TRANSCRICAO | `[09:44] Bruno` |
| FDD-PAYLOAD-04 | docs/FDD.md | Restrição | Valores de status vêm do enum `OrderStatus` | CODIGO | `prisma/schema.prisma` |
| FDD-PAYLOAD-05 | docs/FDD.md | Decisão | Snapshot renderizado na inserção, não no envio | TRANSCRICAO | `[09:52] Larissa` |
| FDD-HEADER-01 | docs/FDD.md | Contrato | Headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `Content-Type` | TRANSCRICAO | `[09:44] Diego` |
| FDD-HEADER-02 | docs/FDD.md | Contrato | Header `X-Webhook-Id` para o cliente identificar qual cadastro originou o envio | TRANSCRICAO | `[09:44] Sofia` |
| FDD-HEADER-03 | docs/FDD.md | Contrato | `X-Event-Id` é UUID gerado na entrada do evento na outbox | TRANSCRICAO | `[09:25] Diego` |
| FDD-CONV-01 | docs/FDD.md | Contrato | Rotas sob o prefixo `/api/v1` | CODIGO | `src/app.ts` |
| FDD-CONV-02 | docs/FDD.md | Contrato | Envelope de erro `{ error: { code, message, details? } }` | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CONV-03 | docs/FDD.md | Contrato | Listagens no formato `{ data, pagination }` | CODIGO | `src/shared/http/response.ts` |
| FDD-CONV-04 | docs/FDD.md | Contrato | `pageSize` máximo de 100, como nas demais listagens | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-CONV-05 | docs/FDD.md | Contrato | Toda resposta traz `X-Request-Id` | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | `POST /api/v1/webhooks` — cadastro, com secret devolvida uma única vez | TRANSCRICAO | `[09:31] Marcos` |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | `GET /api/v1/webhooks` — listagem por cliente | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | `PATCH /api/v1/webhooks/:id` — edição | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | `DELETE /api/v1/webhooks/:id` — remoção, `204` sem corpo | CODIGO | `src/modules/orders/order.controller.ts` |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | `POST /api/v1/webhooks/:id/secret/rotate` — rotação com grace de 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas | TRANSCRICAO | `[09:34] Marcos` |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — reprocessamento | TRANSCRICAO | `[09:35] Diego` |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Semântica de sucesso na entrega: qualquer 2xx; timeout de 10s é falha | TRANSCRICAO | `[09:42] Diego` |
| FDD-ERRO-01 | docs/FDD.md | Restrição | Prefixo `WEBHOOK_` em todos os códigos de erro do módulo | TRANSCRICAO | `[09:29] Larissa` |
| FDD-ERRO-02 | docs/FDD.md | Restrição | Padrão de nomenclatura seguindo `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION` | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERRO-03 | docs/FDD.md | Restrição | Erros estendem `AppError(message, statusCode, errorCode, details)` | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-ERRO-04 | docs/FDD.md | Erro | `WEBHOOK_NOT_FOUND` e demais códigos do módulo | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERRO-05 | docs/FDD.md | Erro | `WEBHOOK_INVALID_URL` para URL não-HTTPS, validada no schema | TRANSCRICAO | `[09:23] Sofia` |
| FDD-ERRO-06 | docs/FDD.md | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE` acima de 64KB, sem truncamento | TRANSCRICAO | `[09:24] Larissa` |
| FDD-ERRO-07 | docs/FDD.md | Erro | `WEBHOOK_DELIVERY_TIMEOUT` após 10 segundos sem resposta | TRANSCRICAO | `[09:42] Diego` |
| FDD-ERRO-08 | docs/FDD.md | Decisão | `403` do replay usa `FORBIDDEN`, do middleware reusado, e não um código `WEBHOOK_*` | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-RESIL-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 segundos por tentativa | TRANSCRICAO | `[09:42] Diego` |
| FDD-RESIL-02 | docs/FDD.md | Requisito Não Funcional | Cinco tentativas no total | TRANSCRICAO | `[09:15] Diego` |
| FDD-RESIL-03 | docs/FDD.md | Requisito Não Funcional | Estado terminal em tabela de dead letter separada | TRANSCRICAO | `[09:18] Diego` |
| FDD-RESIL-04 | docs/FDD.md | Restrição | Não há canal alternativo de notificação de falha (e-mail fora de escopo) | TRANSCRICAO | `[09:37] Larissa` |
| FDD-RESIL-05 | docs/FDD.md | Decisão | Shutdown gracioso no worker, no padrão do servidor atual | CODIGO | `src/server.ts` |
| FDD-OBS-01 | docs/FDD.md | Requisito Não Funcional | Métrica de latência do evento, medindo a meta de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| FDD-OBS-02 | docs/FDD.md | Requisito Não Funcional | Log de auditoria do replay, com o usuário que executou | TRANSCRICAO | `[09:36] Sofia` |
| FDD-OBS-03 | docs/FDD.md | Restrição | Logging estruturado com Pino, já usado em todo o projeto | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-04 | docs/FDD.md | Restrição | Nomes de evento de log em snake_case, seguindo `http_request` | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-05 | docs/FDD.md | Risco | `redact.paths` do logger não cobre `secret` — precisa ser acrescentado | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-06 | docs/FDD.md | Decisão | Sem stack de tracing distribuído: correlação via `X-Request-Id` propagado ao worker | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | docs/FDD.md | Integração | `changeStatus` é o ponto de extensão; publicação entra dentro da transação existente | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Integração | Máquina de estados define os eventos possíveis e os status terminais | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | docs/FDD.md | Integração | `AppError` é a classe base dos erros do módulo | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-04 | docs/FDD.md | Integração | Erros específicos existentes servem de molde para os `WEBHOOK_*` | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | docs/FDD.md | Integração | Error middleware trata os erros novos sem nenhuma alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-05b | docs/FDD.md | Decisão | Confirmação de que o middleware central pega os erros novos sem mudança | TRANSCRICAO | `[09:29] Bruno` |
| FDD-INT-06 | docs/FDD.md | Integração | `authenticate` em todas as rotas e `requireRole('ADMIN')` no replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06b | docs/FDD.md | Decisão | Reaproveitar o `requireRole` existente | TRANSCRICAO | `[09:36] Larissa` |
| FDD-INT-07 | docs/FDD.md | Integração | Validação declarativa com Zod via middleware `validate` | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | docs/FDD.md | Integração | Registro do router novo no router raiz da API | CODIGO | `src/routes/index.ts` |
| FDD-INT-09 | docs/FDD.md | Integração | Instanciação do controller no builder de dependências | CODIGO | `src/app.ts` |
| FDD-INT-10 | docs/FDD.md | Integração | Resposta paginada reusada no histórico de entregas | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-11 | docs/FDD.md | Integração | Worker usa `createPrismaClient()` em vez do singleton, por ser outro processo | CODIGO | `src/config/database.ts` |
| FDD-INT-11b | docs/FDD.md | Decisão | `PrismaClient` é por processo; mesma `DATABASE_URL`, instância nova | TRANSCRICAO | `[09:30] Bruno` |
| FDD-INT-12 | docs/FDD.md | Integração | Novas variáveis de ambiente validadas no schema existente, que falha rápido | CODIGO | `src/config/env.ts` |
| FDD-INT-13 | docs/FDD.md | Integração | `src/server.ts` é o modelo para a nova entry-point do worker | CODIGO | `src/server.ts` |
| FDD-INT-13b | docs/FDD.md | Decisão | Criar `src/worker.ts` e um script `npm run worker` | TRANSCRICAO | `[09:11] Larissa` |
| FDD-INT-14 | docs/FDD.md | Integração | Script `worker` novo ao lado de `dev` e `start`; nenhuma dependência nova | CODIGO | `package.json` |
| FDD-INT-15 | docs/FDD.md | Integração | Estrutura do módulo novo espelha o padrão dos módulos existentes | CODIGO | `src/modules/orders/order.routes.ts` |
| FDD-INT-15b | docs/FDD.md | Decisão | Pasta `src/modules/webhooks` com controller, service, repository, routes e schemas | TRANSCRICAO | `[09:27] Bruno` |
| FDD-INT-16 | docs/FDD.md | Decisão | Lógica de processamento em arquivo do módulo, com entry-point separada | TRANSCRICAO | `[09:28] Bruno` |
| FDD-DEP-01 | docs/FDD.md | Restrição | Node ≥ 20 permite `fetch` nativo com timeout, sem cliente HTTP novo | CODIGO | `package.json` |
| FDD-DEP-02 | docs/FDD.md | Restrição | `uuid` já é dependência do projeto e já é usada | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-ACEITE-01 | docs/FDD.md | Critério de Aceite | Rollback da transação não deixa evento na outbox | TRANSCRICAO | `[09:06] Diego` |
| FDD-ACEITE-02 | docs/FDD.md | Critério de Aceite | Mesmo `X-Event-Id` em todas as tentativas, inclusive após replay | TRANSCRICAO | `[09:25] Diego` |
| FDD-ACEITE-03 | docs/FDD.md | Critério de Aceite | `403` para role `OPERATOR` no replay | TRANSCRICAO | `[09:36] Sofia` |
| FDD-ACEITE-04 | docs/FDD.md | Critério de Aceite | Cadastro com `http://` recusado | TRANSCRICAO | `[09:23] Sofia` |
| FDD-RISCO-01 | docs/FDD.md | Risco | Linha travada em `PROCESSING` após queda do worker precisa ser recuperada | TRANSCRICAO | `[09:11] Diego` |
| FDD-RISCO-02 | docs/FDD.md | Risco | Cliente lento consome o ciclo do worker e atrasa os demais | TRANSCRICAO | `[09:38] Diego` |
| FDD-RISCO-03 | docs/FDD.md | Risco | Crescimento indefinido das tabelas, sem arquivamento | TRANSCRICAO | `[09:08] Diego` |

---

## ADRs — `docs/adrs/`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão outbox no MySQL, evento na mesma transação | TRANSCRICAO | `[09:06] Diego` |
| ADR-001-ALT1 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Alternativa descartada: disparo síncrono | TRANSCRICAO | `[09:04] Bruno` |
| ADR-001-ALT2 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Alternativa descartada: Redis Streams | TRANSCRICAO | `[09:07] Diego` |
| ADR-001-CONS | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Transação de `changeStatus` cresce; índices seguem o padrão dos modelos existentes | CODIGO | `prisma/schema.prisma` |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em processo separado, polling de 2s | TRANSCRICAO | `[09:11] Diego` |
| ADR-002-ALT1 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Alternativa descartada: trigger de banco | TRANSCRICAO | `[09:09] Diego` |
| ADR-002-ALT2 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Alternativa descartada: worker embutido na API | TRANSCRICAO | `[09:11] Diego` |
| ADR-002-CONS | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Consequência | Latência mínima de 2 segundos, aceita explicitamente | TRANSCRICAO | `[09:10] Larissa` |
| ADR-002-COD | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Restrição | Projeto tem hoje uma única entry-point de processo | CODIGO | `src/server.ts` |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Cinco tentativas com backoff 1m/5m/30m/2h/12h e DLQ | TRANSCRICAO | `[09:17] Diego` |
| ADR-003-ALT1 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Alternativa descartada: três tentativas | TRANSCRICAO | `[09:16] Diego` |
| ADR-003-ALT2 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Alternativa descartada: retry indefinido | TRANSCRICAO | `[09:15] Diego` |
| ADR-003-ALT3 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Alternativa descartada: marcar `failed` na própria outbox | TRANSCRICAO | `[09:17] Larissa` |
| ADR-003-CONS | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Consequência | Descoberta de eventos na DLQ depende de monitoramento, sem e-mail nem painel | TRANSCRICAO | `[09:37] Larissa` |
| ADR-003-COD | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Restrição | Autorização do replay usa o `requireRole` existente | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação com grace de 24h | TRANSCRICAO | `[09:22] Sofia` |
| ADR-004-ALT1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Alternativa descartada: secret global da plataforma | TRANSCRICAO | `[09:21] Sofia` |
| ADR-004-CONS1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Consequência | Passa a existir material secreto no banco, que hoje só guarda hash de senha | CODIGO | `prisma/schema.prisma` |
| ADR-004-CONS2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Risco | Redaction do logger não cobre `secret`; risco concreto de vazamento em log | CODIGO | `src/shared/logger/index.ts` |
| ADR-004-CONS3 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Risco | Caso real de cliente que vazou secret em log de aplicação | TRANSCRICAO | `[09:22] Diego` |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once, com dedup pelo `X-Event-Id` no cliente | TRANSCRICAO | `[09:26] Larissa` |
| ADR-005-ALT1 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Alternativa descartada: exactly-once | TRANSCRICAO | `[09:25] Diego` |
| ADR-005-CONS | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Responsabilidade de deduplicar recai sobre o cliente | TRANSCRICAO | `[09:25] Sofia` |
| ADR-005-COD | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Restrição | UUID é o padrão de identificador em todo o projeto | CODIGO | `prisma/schema.prisma` |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes; nada de tecnologia nova | TRANSCRICAO | `[09:30] Larissa` |
| ADR-006-ALT1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Alternativa descartada: biblioteca de fila/agendamento | TRANSCRICAO | `[09:29] Bruno` |
| ADR-006-COD1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Padrão de módulo por domínio, com router construído por função | CODIGO | `src/modules/orders/order.routes.ts` |
| ADR-006-COD2 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Router raiz onde o módulo novo é registrado | CODIGO | `src/routes/index.ts` |
| ADR-006-COD3 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Middleware de validação Zod reutilizado | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-COD4 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Fábrica de client Prisma separada do singleton | CODIGO | `src/config/database.ts` |
| ADR-006-CONS | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Consequência | CRUD nasce com autorização frouxa, a endurecer depois | TRANSCRICAO | `[09:37] Sofia` |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Snapshot do payload renderizado na inserção | TRANSCRICAO | `[09:52] Larissa` |
| ADR-007-ALT1 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Trade-off | Alternativa descartada: guardar só o `order_id` e renderizar no envio | TRANSCRICAO | `[09:51] Bruno` |
| ADR-007-CONS | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Snapshot é o que torna correto o retry de até 15 horas | TRANSCRICAO | `[09:52] Diego` |
| ADR-007-COD | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Restrição | Cadeia de transições que pode ocorrer entre inserção e entrega | CODIGO | `src/modules/orders/order.status.ts` |
| ADR-008 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao.md | Decisão | Filtro de eventos aplicado na inserção, não no envio | TRANSCRICAO | `[09:34] Bruno` |
| ADR-008-ALT1 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao.md | Trade-off | Alternativa levantada: filtrar no momento do envio | TRANSCRICAO | `[09:34] Diego` |
| ADR-008-CONS1 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao.md | Consequência | Transação de `changeStatus` ganha uma leitura na configuração | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-008-CONS2 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao.md | Consequência | Histórico completo de transições continua em `order_status_history` | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-008-COD | docs/adrs/ADR-008-filtro-de-eventos-na-insercao.md | Restrição | Valores válidos do filtro vêm do enum `OrderStatus` | CODIGO | `prisma/schema.prisma` |

---

## Estatísticas

| Métrica | Valor | Exigência do desafio |
| --- | --- | --- |
| Total de itens rastreados | **210** | — |
| Fonte `TRANSCRICAO` | **155 (73%)** | ≥ 70% |
| Fonte `CODIGO` | **55 (26%)** | ≥ 5 linhas |
| Arquivos de código distintos citados | **22** | — |
| Documentos cobertos | PRD, RFC, FDD e os 8 ADRs | — |

### Arquivos de código citados

`src/modules/orders/order.service.ts` · `src/modules/orders/order.status.ts` ·
`src/modules/orders/order.controller.ts` · `src/modules/orders/order.routes.ts` ·
`src/modules/orders/order.schemas.ts` · `src/shared/errors/app-error.ts` ·
`src/shared/errors/http-errors.ts` · `src/shared/logger/index.ts` · `src/shared/http/response.ts` ·
`src/middlewares/auth.middleware.ts` · `src/middlewares/error.middleware.ts` ·
`src/middlewares/validate.middleware.ts` · `src/middlewares/request-logger.middleware.ts` ·
`src/config/database.ts` · `src/config/env.ts` · `src/server.ts` · `src/app.ts` ·
`src/routes/index.ts` · `prisma/schema.prisma` · `package.json` · `tests/orders.test.ts` ·
`tests/helpers/factories.ts`

### Itens deliberadamente ausentes

Estes pontos aparecem na transcrição, mas **não** foram registrados como requisito ou decisão em
nenhum documento — por terem sido descartados, adiados, ou por contradizerem o desenho final. Estão
listados aqui para que a ausência seja intencional e verificável, e não pareça esquecimento.

| Item | Por que não entrou | Localização |
| --- | --- | --- |
| E-mail de alerta ao cliente após falhas | Descartado nesta fase; consta apenas como item fora de escopo no PRD | `[09:37] Larissa` |
| Dashboard visual | Fora de escopo; projeto de outro time | `[09:40] Larissa` |
| Webhooks inbound | Fora de escopo desde a definição inicial | `[09:02] Marcos` |
| Arquivamento de linhas após 30 dias | Explicitamente fora do escopo da feature | `[09:08] Diego` |
| Rate limiting de envio | Não decidido; registrado como questão em aberto no RFC | `[09:39] Diego` |
| Multi-worker e ordering global | Adiado; registrado como questão em aberto no RFC | `[09:13] Diego` |
| Código `WEBHOOK_SECRET_REQUIRED` | Citado como exemplo de nomenclatura, mas incompatível com a secret ser gerada pelo sistema (`[09:31] Marcos`) | `[09:28] Bruno` |
