# ADR-003 — Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Diego (Eng. Sênior de Plataforma), Larissa (Tech Lead), Bruno (Eng. Pleno de Pedidos), Marcos (PM), Sofia (Eng. de Segurança)
- **Trechos da transcrição:** `[09:14]`–`[09:19]`, `[09:35]`–`[09:36]`, `[09:42]`
- **Decisões relacionadas:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)

## Contexto

O endpoint de destino está fora da nossa infraestrutura e pode estar indisponível no momento em que
o evento é processado. Larissa colocou a questão diretamente: *"Vamos pra retry. Se o cliente tá
offline, o que a gente faz?"* (`[09:14]`).

Duas restrições enquadram a resposta. A primeira é empírica: o time já teve cliente com
indisponibilidade de **duas horas** em manutenção planejada (`[09:16]` Diego). A segunda é de
higiene do sistema: um evento não pode ficar pendurado indefinidamente na outbox se o destino
simplesmente sumiu (`[09:15]` Diego).

Existe ainda a definição do que conta como falha. Sofia perguntou pelo timeout da chamada HTTP e
Diego fixou em **10 segundos**: *"Cliente lento que não responde em 10s a gente trata como falha e
marca pra retry"* (`[09:42]`).

## Decisão

Adotamos **retry com backoff exponencial, teto de 5 tentativas, seguido de Dead Letter Queue em
tabela própria**.

- **Progressão do backoff:** 1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas — cerca de 15 horas
  entre a primeira falha e a última tentativa (`[09:17]` Diego; decisão confirmada por Larissa no
  mesmo minuto e repetida no resumo final em `[09:48]`).
- **Critério de falha:** resposta de erro do destino ou estouro do timeout de 10 segundos
  (`[09:42]` Diego).
- **Esgotadas as 5 tentativas**, o evento é movido para uma tabela separada `webhook_dead_letter`,
  guardando o payload, o motivo da falha e o timestamp (`[09:18]` Diego). A outbox principal fica
  limpa e a DLQ serve de evidência para debug e reprocessamento.
- **Replay manual via endpoint admin:** `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca
  o evento na outbox como pendente (`[09:18]`, `[09:35]` Diego).
- **O replay exige role `ADMIN`** e registra em log quem executou, para auditoria. Sofia: *"Mexer em
  fila de entrega de notificação não é coisa de operador"* (`[09:36]`). Larissa determinou reaproveitar
  o `requireRole` já existente (`[09:36]`) — implementado em
  `src/middlewares/auth.middleware.ts:49`, que valida o papel do JWT contra `'ADMIN' | 'OPERATOR'`
  e lança `ForbiddenError` quando não bate.

O retry só é seguro porque a entrega é assumidamente **at-least-once** ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)) e porque o payload
é um snapshot imutável tirado na inserção ([ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)) — uma tentativa feita 12 horas depois
entrega exatamente o mesmo conteúdo da primeira.

## Alternativas Consideradas

### 1. Três tentativas em vez de cinco

Proposta de Bruno: *"3 não é melhor? Mais agressivo"* (`[09:16]`).

**Descartada.** Com backoff, três tentativas cobrem uma janela curta demais: *"Se o cliente teve
indisponibilidade de manhã, a gente retentaria três vezes em 30 minutos e mataria. Já tinha cliente
nosso com indisponibilidade de duas horas em manutenção planejada"* (`[09:16]` Diego). O limite
mataria eventos recuperáveis, empurrando para a DLQ trabalho que o próprio sistema resolveria
sozinho.

### 2. Retry indefinido com backoff

Nunca desistir, apenas espaçar cada vez mais as tentativas.

**Descartada.** *"Isso traz o problema de evento ficar pendurado pra sempre se o cliente sumiu"*
(`[09:15]` Diego). Sem um estado terminal, a outbox nunca esvazia, o volume de trabalho do worker
cresce de forma monotônica e não existe momento definido em que alguém é obrigado a olhar o
problema.

### 3. Marcar o evento como `failed` na própria outbox, sem tabela de DLQ

Alternativa levantada por Larissa: *"Faz numa tabela separada ou marca como 'failed' na própria
outbox?"* (`[09:17]`).

**Descartada.** Diego preferiu a tabela separada porque *"mais limpa a leitura da outbox principal,
e fica como evidence pra debug e reprocessamento"* (`[09:18]`). Misturar eventos mortos com eventos
em trânsito polui as consultas quentes do worker, que varrem a outbox a cada 2 segundos
([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).

## Consequências

### Positivas

- **Tolerância a indisponibilidades longas.** A janela de ~15 horas cobre com folga o pior caso
  conhecido (2 horas). Marcos considerou o limite razoável: *"Se um cliente meu cair por 15 horas,
  ele já tá com problema sério dele"* (`[09:17]`).
- **Estado terminal explícito.** Todo evento termina em `entregue` ou na DLQ; não existe limbo.
- **Outbox enxuta.** A consulta de pendentes do worker não compete com o histórico de fracassos.
- **Recuperação sem intervenção em banco.** O replay é um endpoint autenticado e auditável, não um
  `UPDATE` manual em produção.

### Negativas

- **Entrega pode demorar até ~15 horas** em caso de indisponibilidade prolongada do destino. O
  requisito de 10 segundos vale para o caminho feliz; degradações ficam ordens de grandeza acima.
- **A descoberta de eventos na DLQ depende de monitoramento ativo.** O alerta por e-mail quando um
  webhook falha foi explicitamente adiado para uma fase futura (`[09:37]` Larissa: *"Email tá fora
  de escopo dessa fase"*), e o dashboard visual ficou fora de escopo (`[09:40]` Larissa).
  Sem nenhum dos dois, eventos podem ficar parados na DLQ até que alguém os procure — risco a
  registrar no PRD e cobrir com métricas/logs no FDD.
- **Replay é operação manual.** Um incidente que jogue muitos eventos na DLQ ao mesmo tempo exigirá
  uma chamada por evento, já que não foi decidido nenhum replay em lote.
- **Agendamento precisa ser persistido.** Como o worker pode reiniciar entre tentativas, o horário
  da próxima tentativa e o contador de tentativas têm de viver na linha da outbox, não em memória.

### Trade-off explícito

Trocamos **entrega rápida garantida** por **resiliência a falhas de terceiros**, e **automação
completa da recuperação** por **simplicidade operacional**. Cinco tentativas é o ponto de equilíbrio
achado na reunião entre desistir cedo demais (3 tentativas) e nunca desistir (retry infinito); a
DLQ manual é aceitável nesta fase porque o volume esperado de falhas permanentes é baixo, e o custo
de errar para o lado da simplicidade é uma chamada de replay, não perda de dado.
