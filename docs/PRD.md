# PRD — Sistema de Webhooks de Notificação de Pedidos

| | |
| --- | --- |
| **Autor** | Marcos (Product Manager), com a definição técnica fechada por Larissa (Tech Lead) |
| **Status** | Aprovado para implementação — três sprints (`[09:47]` Larissa) |
| **Data** | 2026-08-09 (consolidado a partir da reunião técnica de quinta-feira, 09:00–09:53 — `TRANSCRICAO.md`) |
| **Documentos relacionados** | [RFC](RFC.md) (arquitetura) · [FDD](FDD.md) (implementação) · [ADRs](adrs/README.md) (decisões) |

---

## 1. Resumo e contexto

Clientes B2B integrados à nossa plataforma precisam saber quando o status de um pedido muda. Hoje
eles descobrem isso perguntando: chamam o `GET /orders` repetidamente até notar a diferença. Esta
feature inverte o fluxo — a plataforma passa a **notificar ativamente** o cliente, via `POST` HTTP
em uma URL que ele cadastra, sempre que um pedido dele muda de status.

O cliente escolhe quais status quer ouvir, recebe cada notificação assinada para poder verificar a
origem, consulta o histórico do que foi enviado e pode rotacionar a chave de assinatura quando
precisar. Do nosso lado, a entrega é resiliente: se o endereço dele estiver fora do ar, o sistema
reentrega automaticamente ao longo de aproximadamente 15 horas antes de considerar a falha
definitiva.

O escopo é **outbound apenas** — nós notificamos o cliente, ele não envia nada para nós. Sofia
delimitou isso logo no início e Marcos confirmou: *"Só saindo da gente pra eles. Eles querem
receber, não mandar"* (`[09:02]`).

---

## 2. Problema e motivação

**A demanda é formal e tem três clientes com nome.** Atlas Comercial, MaxDistribuição e Nova Cargo
pediram na semana anterior à reunião para serem notificados em tempo real (`[09:00]` Marcos).

**O modelo atual custa caro para os dois lados.** Marcos descreveu a integração por polling como
"lenta e cara" para o cliente (`[09:00]`). Para nós, o custo é simétrico e pior conforme crescemos:
a carga de leitura no `GET /orders` é proporcional ao número de clientes e à frequência com que eles
perguntam, não ao número de mudanças que realmente acontecem. É trabalho que na maior parte das
vezes responde "nada mudou".

**Há risco comercial imediato.** A Atlas sinalizou que pode migrar para um concorrente se a entrega
não sair até o fim do trimestre (`[09:00]` Marcos), e o prazo foi reafirmado como fim de novembro
em `[09:45]`.

**A plataforma não tem nada parecido.** Não existe hoje nenhum mecanismo de notificação externa,
evento ou fila — a feature cria essa capacidade do zero.

---

## 3. Público-alvo e cenários de uso

| Público | Interesse na feature |
| --- | --- |
| **Clientes B2B integradores** (Atlas, MaxDistribuição, Nova Cargo) | Reagir a mudanças de status sem polling — o público que pediu a feature (`[09:00]`) |
| **Usuários da nossa plataforma que representam o cliente** | Cadastram e mantêm os webhooks pela nossa API, autenticados com o JWT do nosso sistema (`[09:32]` Marcos) |
| **Time de operação e suporte** | Investiga entregas falhas pelo histórico e reprocessa o que caiu na dead letter — restrito a `ADMIN` (`[09:36]` Sofia) |
| **Produto (Marcos)** | Documenta a integração no portal do desenvolvedor (`[09:26]`, `[09:40]`) |

### Cenários

**Cenário 1 — integração ativa.** A Atlas cadastra uma URL informando que quer ouvir apenas `SHIPPED`
e `DELIVERED`. Recebe a chave de assinatura na resposta do cadastro. A partir daí, sempre que um
pedido dela chega a esses status, o sistema dela é chamado em menos de 10 segundos e dá baixa
automática no ERP, sem ninguém consultar nada.

**Cenário 2 — indisponibilidade do cliente.** A MaxDistribuição entra em manutenção planejada de duas
horas. As notificações do período falham, são reagendadas automaticamente e chegam quando o sistema
dela volta, sem que ninguém dos dois lados precise agir — o cenário exato que motivou cinco
tentativas em vez de três (`[09:16]` Diego).

**Cenário 3 — falha permanente e recuperação manual.** A Nova Cargo fica fora do ar por mais de um
dia. Os eventos esgotam as tentativas e vão para a dead letter. Quando o cliente avisa que voltou,
um usuário `ADMIN` reprocessa os eventos, e a ação fica registrada com o nome de quem a executou.

**Cenário 4 — rotação de chave.** A Atlas descobre que expôs a chave de assinatura em um log
interno. Ela pede uma nova pela API; a antiga continua funcionando por 24 horas enquanto ela migra
os serviços dela, e depois deixa de valer. É a resposta ao incidente real relatado por Diego em
`[09:22]`.

---

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| **O1** | Notificar o cliente quase imediatamente após a mudança de status | Tempo entre o commit da mudança e a entrega aceita pelo cliente (`webhook_event_lag_seconds`) | **Abaixo de 10 segundos** no caminho feliz (`[09:02]` Marcos). O polling de 2 segundos coloca o piso técnico em 2s (`[09:09]` Diego) |
| **O2** | Eliminar a necessidade de polling para os clientes que pediram a feature | Clientes com webhook ativo em produção | **Atlas, MaxDistribuição e Nova Cargo** integrados até o fim do trimestre (`[09:00]`, `[09:45]`) |
| **O3** | Não perder eventos | Eventos publicados versus entregues ou em dead letter | **Zero eventos perdidos** após o commit da mudança de status (`[09:40]` Bruno: *"Não pode ter caso de status mudar e evento não sair"*) |
| **O4** | Entregar dentro do prazo comercial | Sprints consumidos | **Três sprints**, com os dois dias úteis de revisão de segurança incluídos (`[09:46]` Larissa e Sofia) |

O1 é a métrica quantitativa principal: veio de uma pergunta direta de Marcos aos clientes — *"Pra
eles, qualquer coisa abaixo de 10 segundos já é 'tempo real'"* (`[09:02]`).

> Metas de taxa de sucesso de entrega e de volume não foram definidas na reunião. Ficam para a
> primeira medição em produção, junto da discussão de rate limiting (`[09:39]`).

---

## 5. Escopo

### 5.1 Incluso

Cadastro e manutenção de endpoints de webhook por cliente, com filtro dos status que cada endpoint
quer ouvir; entrega automática das mudanças de status; assinatura de cada envio; reentrega
automática em caso de falha e arquivamento das falhas permanentes; consulta ao histórico de
entregas; reprocessamento administrativo; rotação da chave de assinatura.

### 5.2 Fora de escopo

Estes itens foram levantados na reunião e **explicitamente descartados ou adiados**. Não devem
aparecer como requisito em nenhum documento nem no planejamento das sprints.

| Item | Situação | Justificativa registrada |
| --- | --- | --- |
| **E-mail de alerta ao cliente quando o webhook falha** | Adiado para uma fase futura | Marcos propôs avisar após três falhas seguidas; Larissa: *"Não. Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto"* (`[09:37]`–`[09:38]`) |
| **Dashboard visual para o cliente** | Fora de escopo | *"Não, agora não. Só endpoints. Painel é projeto separado do time de frontend"* (`[09:40]` Larissa) |
| **Webhooks de entrada (cliente → nós)** | Fora de escopo | *"Só saindo da gente pra eles"* (`[09:02]` Marcos) |
| **Arquivamento das linhas já entregues (~30 dias)** | Fora do escopo desta feature | *"Linhas entregues a gente arquiva depois de 30 dias ou assim, fora do escopo dessa feature"* (`[09:08]` Diego) |
| **Rate limiting de envio por cliente** | Em aberto, não implementado agora | *"A gente observa e implementa se virar problema"* (`[09:39]` Diego); Larissa: *"Fica como 'observar e decidir depois'"* |
| **Escala com múltiplos workers e ordering global** | Em aberto | *"Isso é problema do futuro, não agora"* (`[09:13]` Diego) |

---

## 6. Requisitos funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| **RF-01** | Cadastrar um webhook informando URL, o cliente ao qual pertence e a lista de status que deseja receber. A chave de assinatura é **gerada pelo sistema** e devolvida uma única vez, na resposta da criação | `[09:31]` Marcos, `[09:32]` Larissa |
| **RF-02** | Editar um webhook já cadastrado (URL, lista de status, ativo/inativo) | `[09:33]` Bruno |
| **RF-03** | Remover um webhook | `[09:33]` Bruno |
| **RF-04** | Listar os webhooks de um cliente | `[09:33]` Bruno |
| **RF-05** | Filtrar quais eventos cada endpoint recebe, por lista de status — *"só quero saber quando vira SHIPPED e DELIVERED"* | `[09:33]` Marcos, `[09:34]` Bruno |
| **RF-06** | Consultar o histórico de entregas de um endpoint, com sucesso ou falha, payload enviado, resposta recebida e tempo de resposta | `[09:34]` Marcos |
| **RF-07** | Reprocessar manualmente um evento que falhou em definitivo, **restrito à role `ADMIN`**, com registro de quem executou | `[09:18]`, `[09:35]` Diego; `[09:36]` Sofia |
| **RF-08** | Rotacionar a chave de assinatura pela API, com a chave anterior permanecendo válida por 24 horas | `[09:21]` Sofia |
| **RF-09** | Notificar o cliente a cada mudança de status de pedido que ele tenha escolhido ouvir, em menos de 10 segundos | `[09:02]` Marcos, `[09:09]` Diego |
| **RF-10** | Reentregar automaticamente as notificações que falharem, até cinco tentativas, e arquivar as que falharem em definitivo | `[09:15]`–`[09:18]` Diego |
| **RF-11** | Entregar cada notificação assinada, de modo que o cliente possa verificar origem e integridade | `[09:19]`–`[09:22]` Sofia |
| **RF-12** | Permitir que qualquer usuário autenticado gerencie a configuração de webhooks; apenas o reprocessamento exige `ADMIN` | `[09:36]`–`[09:37]` Marcos e Sofia |

> **RF-12 é deliberadamente permissivo por ora.** Sofia aceitou com ressalva — *"Por enquanto sim.
> Mais pra frente a gente pode endurecer"* (`[09:37]`) —, e o endurecimento consta como questão em
> aberto no [RFC](RFC.md).

---

## 7. Requisitos não funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| **RNF-01** | Latência de entrega abaixo de 10 segundos no caminho feliz; ciclo de verificação a cada 2 segundos | `[09:02]`, `[09:09]` |
| **RNF-02** | A notificação é registrada na mesma transação que muda o status: se a transação falhar, o evento não existe; se commitar, o evento existe | `[09:40]` Bruno, `[09:41]` Diego |
| **RNF-03** | Entrega **at-least-once** — o mesmo evento pode chegar mais de uma vez, e o cliente deduplica pelo identificador enviado | `[09:24]`–`[09:25]` Diego |
| **RNF-04** | Ordem de entrega garantida **por pedido**, não globalmente, e apenas enquanto houver um único processador — limitação conhecida e documentada | `[09:12]`–`[09:14]` Diego e Larissa |
| **RNF-05** | Chamada ao cliente com timeout de 10 segundos; ultrapassado, é tratada como falha | `[09:42]` Diego |
| **RNF-06** | Chave de assinatura **única por endpoint**, nunca global | `[09:21]` Sofia |
| **RNF-07** | A URL cadastrada deve ser HTTPS; `http` é recusado na validação | `[09:23]` Sofia |
| **RNF-08** | Payload limitado a 64KB; acima disso a entrega falha, sem truncamento | `[09:23]`–`[09:24]` Sofia, Diego e Larissa |
| **RNF-09** | O reprocessamento administrativo é auditável — fica registrado quem executou | `[09:36]` Sofia |
| **RNF-10** | Nenhuma tecnologia ou infraestrutura nova: a feature roda sobre o banco, o runtime e as bibliotecas já usados | `[09:07]`, `[09:29]`–`[09:30]` |

---

## 8. Decisões e trade-offs principais

Resumo em nível de produto; cada linha tem um ADR com contexto e alternativas completas.

| Decisão | O que ganhamos | O que aceitamos perder |
| --- | --- | --- |
| Registrar o evento no banco na mesma transação da mudança de status ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)) | Nenhum evento perdido, nenhuma infraestrutura nova | A entrega não é instantânea |
| Um processo separado verificando a cada 2 segundos ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) | Falhas isoladas da API; deploy da API não interrompe entregas | Até 2 segundos de latência e um processo a mais para operar |
| Cinco tentativas ao longo de ~15h, depois dead letter ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)) | Cliente sobrevive a manutenções longas sem perder evento | Recuperação após a dead letter é manual |
| Chave de assinatura por endpoint, rotacionável ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)) | Vazamento afeta um cliente só e se resolve sem downtime | Passamos a guardar e operar segredos por cliente |
| Entrega at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) | Nunca perdemos evento; retry agressivo é seguro | O cliente precisa deduplicar do lado dele |
| Reusar os padrões do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) | Time produtivo desde o primeiro dia; cabe em três sprints | Escrevemos à mão o que uma biblioteca de fila daria pronto |

---

## 9. Dependências

**Internas.** A feature depende do domínio de pedidos: é a mudança de status que origina o evento, e
os status disponíveis são os da máquina de estados existente. Depende também do sistema de
autenticação atual, tanto para o acesso à configuração quanto para a restrição do reprocessamento a
`ADMIN`.

**De equipe.** Bruno faz a integração no domínio de pedidos e Diego a plataforma de entrega
(`[09:40]`–`[09:41]`). **Sofia é bloqueante para o deploy**: reservou dois dias úteis para revisar
o código de segurança antes da subida — *"HMAC e geração de secret eu quero olhar com calma"*
(`[09:46]`), reforçado no encerramento (`[09:49]`). Marcos documenta a integração no portal do
desenvolvedor, com a exigência de deduplicação em destaque (`[09:26]`, `[09:40]`).

**Externas.** A entrega depende da disponibilidade do endpoint de cada cliente — fora do nosso
controle — e de o cliente implementar a verificação de assinatura e a deduplicação por
identificador de evento. Nenhuma dependência de serviço ou fornecedor novo (`[09:07]`).

---

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Atraso na entrega leva a Atlas ao concorrente** (`[09:00]` Marcos) | Média — o prazo é apertado e há três frentes de trabalho em paralelo | **Alto** — perda de cliente e efeito de referência sobre os outros dois | Estimativa de três sprints validada com a revisão de segurança incluída (`[09:46]`); desenho sem infraestrutura nova, justamente para não adicionar incerteza; Marcos confirma o prazo com os clientes (`[09:47]`) |
| **Vazamento de uma chave de assinatura** — já ocorreu, em log de aplicação do próprio cliente (`[09:22]` Diego) | Baixa por incidente, mas **alta ao longo do tempo**, com muitos clientes | **Alto** — um terceiro poderia forjar notificações válidas para aquele cliente | Chave única por endpoint limita o dano a um cadastro (`[09:21]`); rotação com 24h de sobreposição resolve sem downtime; a revisão de segurança de Sofia é pré-requisito do deploy (`[09:46]`) |
| **Eventos parados na dead letter sem ninguém perceber** — não há alerta por e-mail (`[09:37]`) nem painel (`[09:40]`) | Média — depende inteiramente de alguém olhar | **Médio a alto** — o cliente descobre antes de nós, e a confiança na integração cai | Métricas de profundidade da dead letter e taxa de falha desde o primeiro dia ([FDD](FDD.md), seção 9); o alerta por e-mail é a primeira candidata natural da próxima fase |
| **Cliente indisponível por mais de ~15 horas** perde a entrega automática | Baixa — o pior caso conhecido foi de duas horas (`[09:16]`) | **Médio** — recuperável, mas exige ação manual nossa | Janela de retry dimensionada bem acima do pior caso conhecido; reprocessamento administrativo disponível (`[09:18]`) |
| **Cliente não implementa a deduplicação** e processa o mesmo evento duas vezes | Média — depende da disciplina de cada integrador | **Médio** — efeito colateral duplicado no sistema dele, com chamado aberto para nós | Identificador enviado em todo request; documentação destacada no portal do desenvolvedor, assumida por Marcos (`[09:26]`) |
| **A transação de mudança de status fica mais lenta**, afetando toda a operação de pedidos | Baixa — é uma leitura indexada e uma escrita a mais | **Alto se ocorrer** — atinge o fluxo central do produto, não só os webhooks | Medir a duração da transação antes e depois; índices definidos no [FDD](FDD.md), seção 4; o filtro na inserção evita gravar eventos que ninguém quer ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao.md)) |

---

## 11. Critérios de aceitação

A feature é considerada pronta para produção quando:

1. Um cliente consegue cadastrar um webhook, escolher os status que quer ouvir e receber a chave de
   assinatura na resposta (RF-01, RF-05).
2. Uma mudança de status em um pedido desse cliente resulta em notificação entregue **em menos de 10
   segundos** (O1, RF-09).
3. A notificação chega assinada e o cliente consegue validar a assinatura com a chave que recebeu
   (RF-11).
4. Uma indisponibilidade temporária do endpoint não perde o evento: ele é reentregue quando o
   destino volta (RF-10).
5. Um evento que falha em definitivo aparece na dead letter e pode ser reprocessado por um usuário
   `ADMIN` — e **não** por um usuário comum (RF-07).
6. O cliente consegue consultar o histórico do que recebeu, com resultado e tempo de resposta
   (RF-06).
7. A rotação de chave funciona com as duas chaves válidas em paralelo durante 24 horas (RF-08).
8. Nenhuma mudança de status é registrada sem o evento correspondente, e nenhum evento existe sem a
   mudança de status ter sido efetivada (RNF-02).
9. **A revisão de segurança de Sofia foi concluída** (`[09:46]`).
10. A integração está documentada no portal do desenvolvedor, com a exigência de deduplicação em
    destaque (`[09:26]`, `[09:40]`).
11. Nenhum item da seção 5.2 foi implementado.

---

## 12. Estratégia de testes e validação

O projeto já tem uma base de testes com **Vitest** e **Supertest** (`package.json:52`), com testes
de integração que sobem a aplicação e exercitam a API de ponta a ponta — `tests/orders.test.ts`
cobre o `PATCH /api/v1/orders/:id/status`, incluindo transição inválida, estoque insuficiente e
cancelamento, apoiado por `tests/setup.ts` e `tests/helpers/factories.ts`. A feature segue o mesmo
padrão, sem ferramenta nova.

| Camada | O que valida |
| --- | --- |
| **Unitário** | Cálculo da assinatura, progressão do backoff, filtro de status, montagem do payload |
| **Integração (banco)** | O comportamento transacional: mudança de status que falha não deixa evento; mudança bem-sucedida deixa exatamente um evento por endpoint interessado; nenhum evento quando ninguém ouve aquele status |
| **Integração (API)** | Os endpoints de configuração, histórico e reprocessamento, no mesmo estilo de `tests/orders.test.ts`, incluindo o `403` para usuário sem `ADMIN` |
| **Ponta a ponta** | Mudança de status → entrega efetiva em um receptor de teste, medindo o tempo total contra a meta de 10 segundos. Larissa previu essa frente ao estimar as sprints (`[09:46]`) |
| **Falha e recuperação** | Receptor que responde erro, que demora mais que o timeout e que fica indisponível: verifica as cinco tentativas, a ida para a dead letter e o reprocessamento |
| **Segurança** | Revisão dedicada de Sofia sobre HMAC e geração de chave, dois dias úteis antes do deploy (`[09:46]`); verificação de que nenhuma chave aparece em log |

Os critérios técnicos correspondentes, em formato verificável, estão no [FDD](FDD.md), seção 12.

> **Proposta não decidida na reunião:** ativar a feature primeiro com um único cliente, antes de
> liberar para os três. A reunião não discutiu rollout faseado — fica como sugestão para Marcos, que
> ficou de atualizar os clientes (`[09:49]`).
