# ADR-004 — Assinatura HMAC-SHA256 com secret única por endpoint e rotação com grace period

- **Status:** Aceita
- **Origem:** Reunião técnica "Sistema de Webhooks de Notificação de Pedidos" (`TRANSCRICAO.md`, quinta-feira, 09:00–09:53)
- **Decisores:** Sofia (Eng. de Segurança), Larissa (Tech Lead), Bruno (Eng. Pleno de Pedidos), Diego (Eng. Sênior de Plataforma)
- **Trechos da transcrição:** `[09:19]`–`[09:23]`, `[09:31]`–`[09:32]`, `[09:44]`, `[09:46]`
- **Decisões relacionadas:** [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

A feature envia dados de pedidos para endpoints que estão fora da nossa infraestrutura. Sofia
enunciou o requisito de segurança que abre o bloco: *"o cliente tem que conseguir validar que a
requisição veio realmente da gente, e que ninguém adulterou o payload no meio"* (`[09:19]`).

São dois problemas em um: **autenticidade** (a requisição é nossa) e **integridade** (o corpo não
foi alterado em trânsito). Nenhum dos dois é resolvido por TLS sozinho, porque o cliente precisa
distinguir uma chamada nossa de uma chamada de qualquer outro emissor que conheça a URL dele — URLs
de webhook vazam com facilidade e não são segredo.

O sistema atual não tem nada equivalente: a autenticação existente é JWT de entrada
(`src/middlewares/auth.middleware.ts`), voltada para quem chama a nossa API, não para provar a
nossa identidade a terceiros.

## Decisão

Adotamos **HMAC-SHA256 sobre o corpo da requisição, com secret única por endpoint cadastrado e
suporte a rotação com grace period de 24 horas** (`[09:22]` Sofia).

- **Algoritmo:** HMAC-SHA256. Sofia: *"HMAC-SHA256 é o padrão de mercado, todo cliente sério tem
  biblioteca pra isso"* (`[09:20]`).
- **Transporte da assinatura:** header `X-Signature` (`[09:20]` Sofia), acompanhando os demais
  headers definidos em `[09:44]` — `X-Event-Id`, `X-Timestamp` (que permite ao cliente detectar
  replay attack) e `X-Webhook-Id` (sugerido por Sofia para o cliente saber qual dos cadastros dele
  originou o envio).
- **Uma secret por endpoint, não uma secret global da plataforma.** Sofia: *"Senão se vaza uma, vaza
  tudo"* (`[09:21]`).
- **A secret é gerada pelo sistema** e devolvida ao cliente na criação do webhook (`[09:31]`
  Marcos), não informada por ele.
- **Armazenamento:** o cadastro do webhook guarda url + secret + `customer_id` + estado ativo
  (`[09:21]` Bruno, confirmado por Sofia).
- **Rotação via API, com grace period de 24 horas.** Ao rotacionar, a secret antiga continua válida
  em paralelo por 24 horas para o cliente migrar os sistemas dele; depois disso, morre (`[09:21]`
  Sofia). Diego justificou a necessidade com um caso real: *"A gente já teve cliente que vazou
  secret em log de aplicação dele uma vez"* (`[09:22]`).

Duas medidas correlatas foram decididas no mesmo bloco, mas **não** constituem decisão arquitetural
separada — Sofia e Larissa as classificaram como validação de schema e requisito não funcional,
e o detalhamento delas pertence ao FDD:

- **HTTPS obrigatório** na URL do webhook; cadastro com `http` é recusado com erro de validação
  (`[09:23]` Sofia: *"isso na verdade nem é decisão arquitetural, é só uma validação no schema
  Zod"*).
- **Limite de 64KB de payload**, com erro em vez de truncamento (`[09:23]`–`[09:24]` Sofia, Diego e
  Larissa: *"não vejo como decisão arquitetural separada, é só requisito não funcional"*).

## Alternativas Consideradas

### 1. Secret global da plataforma

Uma única chave compartilhada, usada para assinar os envios de todos os clientes.

**Descartada.** Concentra o raio de explosão: um vazamento em qualquer cliente comprometeria a
assinatura de todos, sem que houvesse qualquer forma de revogar apenas o afetado (`[09:21]` Sofia).
O caso concreto de vazamento em log de aplicação relatado por Diego (`[09:22]`) mostra que isso não
é hipotético, e a rotação — que é a resposta ao vazamento — seria inviável em escopo global, pois
obrigaria todos os clientes a migrarem simultaneamente.

### 2. Confiar apenas no TLS, sem assinatura de payload

Linha de base implícita, descartada na própria formulação do problema por Sofia (`[09:19]`); não
chegou a ser defendida por ninguém na reunião.

**Descartada.** TLS garante que o canal não foi grampeado, mas não diz ao cliente *quem* está do
outro lado da conexão que ele recebeu: qualquer pessoa que descubra a URL do webhook pode fazer um
`POST` válido com dados forjados. Sem assinatura, o cliente não tem como distinguir um evento nosso
de um evento injetado.

## Consequências

### Positivas

- **Autenticidade e integridade verificáveis pelo cliente**, com um mecanismo que ele
  provavelmente já implementa para outros fornecedores — é o mesmo padrão de mercado usado por
  Stripe e GitHub, referência que o time já adota em outra decisão ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **Raio de explosão contido.** Um vazamento afeta um único endpoint e se resolve com uma rotação,
  sem tocar nos demais clientes.
- **Rotação sem downtime para o cliente.** As 24 horas de sobreposição permitem migrar o
  verificador sem coordenar uma janela de manutenção conjunta.
- **Custo computacional desprezível.** HMAC-SHA256 sobre payloads de no máximo 64KB não pesa no
  worker.

### Negativas

- **Passa a existir material secreto no banco de dados.** A tabela de configuração de webhooks
  guarda secrets em uma base que hoje só tem hash de senha (`passwordHash` no modelo `User` de
  `prisma/schema.prisma`, linha 28). Não foi decidido na reunião se e como essas secrets serão
  cifradas em repouso — ponto a levantar na revisão de segurança que Sofia reservou: *"pelo menos
  dois dias úteis pra eu revisar o código de segurança antes do deploy. HMAC e geração de secret eu
  quero olhar com calma"* (`[09:46]`).
- **Risco de vazamento em log.** A configuração de redaction do Pino em
  `src/shared/logger/index.ts` (linhas 4–11) cobre `authorization`, `cookie`, `*.password`,
  `*.passwordHash`, `*.token` e `*.accessToken` — **não** cobre `secret`. Logar o objeto de
  configuração de webhook sem cuidado exporia a chave, exatamente o acidente relatado por Diego em
  `[09:22]`. O módulo precisa tratar isso.
- **Complexidade de estado durante a rotação.** Durante 24 horas um endpoint tem duas secrets
  válidas, o que exige guardar a secret antiga e o instante de expiração, e decidir com qual
  assinar os envios do período.
- **Suporte ao cliente.** Erros de verificação do lado do cliente (encoding, corpo re-serializado,
  header truncado) são uma fonte clássica de chamados; a documentação no portal do desenvolvedor
  (`[09:40]` Marcos) passa a ser parte do entregável.

### Trade-off explícito

Aceitamos **guardar e operar segredos por cliente** — com a carga de rotação, expiração e proteção
em repouso que isso traz — em troca de **isolamento de comprometimento** e de um contrato de
verificação que o cliente reconhece de imediato. A alternativa mais simples de operar (secret
global) transformaria qualquer incidente isolado em incidente de plataforma.
