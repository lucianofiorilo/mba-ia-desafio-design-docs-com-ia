# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto. Cada decisão
arquitetural relevante é registrada em um arquivo individual, nomeado sequencialmente no formato
`ADR-NNN-titulo-em-kebab-case.md`, seguindo o formato MADR: **Status**, **Contexto**, **Decisão**,
**Alternativas Consideradas** e **Consequências** (positivas, negativas e trade-off explícito).

Todos os ADRs abaixo registram decisões tomadas na reunião técnica do Sistema de Webhooks de
Notificação de Pedidos, transcrita em [`TRANSCRICAO.md`](../../TRANSCRICAO.md). Cada afirmação é
rastreável a um timestamp da transcrição ou a um caminho de arquivo do código.

## Índice

| ADR | Decisão | Em uma frase |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL | O evento é gravado na mesma transação que muda o status do pedido, em vez de disparado por HTTP na hora |
| [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado com polling de 2s | Um processo próprio lê a outbox a cada 2 segundos e faz as chamadas HTTP |
| [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ | 5 tentativas (1m/5m/30m/2h/12h) e, esgotadas, o evento vai para uma tabela de dead letter com replay manual |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint | Cada envio é assinado com uma chave exclusiva do endpoint, rotacionável com 24h de sobreposição |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` | Podemos entregar duplicado; o cliente deduplica pelo UUID do evento |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto | Webhooks vira mais um módulo convencional; nenhuma tecnologia nova entra |
| [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload na inserção | O corpo do evento é congelado quando o evento nasce, não montado na hora do envio |
| [ADR-008](ADR-008-filtro-de-eventos-na-insercao.md) | Filtro de eventos na inserção | Se nenhum endpoint quer aquele status, o evento nem chega a ser gravado |

## Como os ADRs se relacionam

ADR-001 é a decisão-raiz: escolher a outbox obriga a existir um consumidor (ADR-002), e um
consumidor assíncrono obriga a definir o que fazer quando a entrega falha (ADR-003). O retry, por
sua vez, só é seguro porque a duplicata é assumida (ADR-005) e porque o corpo enviado é imutável
(ADR-007). ADR-004 cobre a fronteira de segurança com o mundo externo, ADR-008 delimita o que entra
na fila e ADR-006 amarra tudo às convenções do código existente.

## Decisões secundárias registradas fora daqui

Alguns pontos foram fechados na reunião, mas o próprio time os classificou como detalhe de
implementação ou requisito não funcional, e não como decisão arquitetural. Eles são detalhados no
[FDD](../FDD.md):

- Formato do payload (campos enviados, sem os itens do pedido) — `[09:43]` Diego
- Headers do request: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` — `[09:44]` Diego e Sofia
- Timeout de 10 segundos na chamada HTTP do worker — `[09:42]` Diego
- HTTPS obrigatório na URL cadastrada, validado no schema Zod — `[09:23]` Sofia
- Limite de 64KB de payload, com erro em vez de truncamento — `[09:23]`–`[09:24]` Sofia, Diego e Larissa
