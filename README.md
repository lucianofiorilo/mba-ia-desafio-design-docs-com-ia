# Da Reunião ao Documento — processo de produção

Este repositório é a minha entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por
IA"** do MBA Full Cycle. O README original, com o enunciado, está no
[repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia); aqui eu
documento **como** o pacote de documentação foi produzido.

---

## Sobre o desafio

O ponto de partida são dois artefatos e nada mais: a transcrição literal de uma reunião técnica de
55 minutos (`TRANSCRICAO.md`), onde cinco pessoas decidem como construir um sistema de webhooks de
notificação de pedidos, e o código de um Order Management System em Node.js + TypeScript que ainda
não tem nada disso. A tarefa é transformar essas duas coisas em um pacote de documentação técnica
completo — PRD, RFC, FDD, ADRs e um tracker de rastreabilidade — em nível acionável o bastante para
um time começar a codar, **sem escrever uma linha de código**.

O que torna o exercício interessante não é gerar texto: a IA faz isso rápido demais. É que nem tudo
que foi dito na reunião vira requisito. Algumas ideias foram descartadas na hora, outras adiadas
para uma fase futura, e uma delas — um código de erro citado de passagem — contradiz uma decisão
tomada dez minutos depois. Identificar o que **não** entra é tão importante quanto identificar o que
entra, e é exatamente onde a IA erra sozinha. Por isso a regra que guiou todo o trabalho foi: nenhuma
frase entra em nenhum documento sem uma fonte identificável — um timestamp com o nome de quem falou,
ou um caminho de arquivo do repositório.

---

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (modelos Fable 5 e Opus 5) | Ferramenta principal. Rodou com acesso direto ao repositório, o que foi determinante: em vez de eu colar trechos de código no chat, ela abriu os arquivos, conferiu números de linha e verificou se cada gancho citado existia mesmo |
| **Ferramentas de busca do próprio Claude Code** (Grep, Glob, leitura de arquivos) | Usadas em cada fase para validar afirmações contra o código antes de escrevê-las, e no fim para conferir que nenhum link interno estava quebrado e que as estatísticas do tracker eram reais |

Não usei outras ferramentas. A escolha por uma só, mas com acesso ao repositório, foi deliberada:
o critério de aceite mais difícil do desafio é "nenhum arquivo de código mencionado nos documentos é
inexistente", e isso se resolve deixando a IA ler o código, não descrevendo o código para ela.

---

## Workflow adotado

Trabalhei em **quatro sessões**, com um documento de trabalho (`PLANO-DE-TRABALHO.md`) servindo de
memória entre elas — ele guarda as decisões mapeadas com timestamp, os ganchos verificados no código
e o registro das iterações. Sem isso, cada nova sessão recomeçaria a análise do zero.

**Sessão 1 — contextualização.** Nenhum documento produzido. A IA leu a transcrição inteira e
explorou o código, e o resultado foi um mapa: as seis decisões principais com timestamp e falante,
os requisitos funcionais, a lista do que foi descartado ou adiado, e os pontos do código que a
feature toca. Essa sessão consumiu tempo sem gerar entregável e foi a que mais economizou depois.

**Sessões 2 a 4 — produção, na ordem recomendada pelo enunciado:**

1. **ADRs primeiro.** As decisões são o esqueleto de todo o resto — sem elas, o RFC e o FDD viram
   descrição genérica de arquitetura de webhooks.
2. **RFC**, consolidando as decisões em uma proposta de arquitetura, com as alternativas descartadas
   e as questões em aberto.
3. **FDD**, o detalhamento de implementação, que é onde o risco de a IA inventar contrato é maior.
4. **PRD** por último entre os grandes, porque com os outros três prontos ele é quase só
   consolidação.
5. **Tracker**, varrendo os documentos prontos.
6. **Este README**, quando o processo já estava completo.

A interação seguiu sempre o mesmo ciclo: **prompt dirigido → geração → revisão crítica → ajuste**.
Nunca pedi "gere um FDD"; cada prompt dizia o que verificar antes de escrever, o que era proibido
incluir, e o que fazer quando a informação não existisse. Foi essa última instrução que produziu os
resultados mais interessantes — em vez de preencher lacunas com invenção plausível, a IA passou a
marcá-las como perguntas em aberto.

Além dos documentos da entrega, mantive dois arquivos de apoio na raiz que **não fazem parte do
pacote avaliado**: `PLANO-DE-TRABALHO.md`, a memória entre sessões, e `GUIA-RAPIDO.md`, um resumo em
linguagem acessível que traduz a stack Node/TypeScript para os termos de quem vem de Java — feito
para eu conseguir revisar criticamente documentos sobre uma stack que não é a minha.

---

## Prompts customizados

### 1. Contextualização — separar o que entra do que não entra

O prompt mais importante de todos, porque define a fronteira do escopo antes de qualquer texto ser
escrito:

```
Leia TRANSCRICAO.md inteira e explore o código do repositório. Não produza documento
nenhum ainda. Devolva um mapa com quatro listas separadas:

1. DECISÕES FECHADAS — o que foi decidido, com timestamp e quem decidiu, mais a
   alternativa que foi descartada junto e o motivo do descarte.
2. REQUISITOS — o que precisa existir, com timestamp e quem pediu.
3. DESCARTADO OU ADIADO — o que foi levantado e NÃO vai ser feito, com a frase exata
   que descartou. Essa lista é a mais importante: qualquer item dela que aparecer como
   requisito num documento depois é erro grave.
4. GANCHOS NO CÓDIGO — arquivos reais que a feature vai tocar, com o número da linha e
   o que muda em cada um. Abra os arquivos; não deduza pelo nome.

Se algo foi mencionado mas não decidido, não classifique em nenhuma das quatro: liste
à parte como "questão em aberto".
```

### 2. FDD — impedir contrato inventado

A fase de maior risco. O prompt ataca especificamente a tendência de escrever exemplos de API
genéricos em vez dos formatos reais do sistema:

```
Escreva o FDD. Antes de inventar qualquer contrato, abra o código e descubra o formato
REAL da API: prefixo das rotas, envelope de sucesso, envelope de erro, formato de
paginação, código HTTP de cada verbo. Os exemplos de JSON têm que ser plausíveis nesse
sistema, não genéricos.

- Cada código WEBHOOK_* precisa dizer qual classe de erro existente ele estende e por quê.
- Se a transcrição sugerir um código que não faz sentido no desenho final, NÃO inclua —
  explique a ausência.
- Seção "Integração com o sistema existente": tabela arquivo por arquivo, dizendo também
  o que NÃO muda. Cite linha.
- Onde a reunião não decidiu algo que a implementação precisa saber, marque como pergunta
  aberta com recomendação, em vez de decidir por conta e apresentar como se fosse decidido.
```

### 3. ADRs — barrar alternativa fabricada

```
Formato MADR: Status, Contexto, Decisão, Alternativas Consideradas, Consequências
(positivas, negativas e um parágrafo de trade-off explícito).

Regra dura sobre alternativas: só vale como "considerada" se alguém realmente defendeu
ou levantou na reunião. Se você incluir uma alternativa plausível que não foi debatida,
marque explicitamente como não debatida. Não escreva diálogo que não aconteceu.

Toda afirmação precisa de fonte: timestamp [hh:mm] + falante, ou caminho:linha. Se não
conseguir citar a fonte, não escreva a frase.
```

---

## Iterações e ajustes

Foram **nove iterações principais**, distribuídas pelas quatro sessões. As mais representativas:

**1. Um ADR trocado por outro mais defensável.** O plano previa um ADR sobre "payload enxuto". Ao
reler a transcrição, percebi que o formato do payload (`[09:43]`) foi apenas enunciado pelo Diego,
sem ninguém propor alternativa — não é decisão arquitetural, é contrato, e o lugar disso é o FDD.
Troquei pelo **filtro de eventos na inserção** (`[09:34]`), que tem pergunta explícita, resposta,
alternativa real (filtrar no envio) e consequências arquiteturais concretas: acrescenta uma leitura
à transação de `changeStatus` e elimina backfill de eventos.

**2. Consequências tiradas do código, não da transcrição.** A primeira leva de ADRs apenas
reorganizava falas da reunião. Pedi que a IA cruzasse cada decisão com o código, e apareceram dois
achados que ninguém mencionou na call: o `redact.paths` do Pino
(`src/shared/logger/index.ts`) cobre `password`, `token` e `accessToken`, mas **não** `secret` — o
que é um risco direto do ADR-004, ainda mais depois de o Diego relatar em `[09:22]` um cliente que
vazou secret em log; e `src/config/database.ts` já separa a fábrica do client Prisma do singleton, o
que dá suporte concreto à decisão de o worker ter instância própria.

**3. Alternativa marcada como não debatida em vez de fabricada.** O ADR-004 tinha só uma alternativa
real na transcrição (secret global). A primeira versão inventou um debate sobre TLS mútuo que nunca
aconteceu. Corrigi: a segunda alternativa entrou como linha de base implícita, com a observação
explícita de que ninguém a defendeu na reunião.

**4. Autoria rastreável no RFC.** A primeira versão saiu com "Autor: Time de Engenharia". A
transcrição resolve melhor: em `[09:50]` a Larissa diz que vai abrir o doc de design e marcar uma
sessão para o Bruno e o Diego revisarem. Autor virou Larissa, status "Em revisão" e revisores Bruno
e Diego — metadado com fonte, em vez de preenchimento de formulário.

**5. Fronteira entre documentos.** O RFC começou a listar endpoints com verbo e path, o que é
conteúdo de FDD. Cortei para "três famílias de endpoints" mais um ponteiro, e acrescentei uma seção
final ("O que este documento não cobre") para tornar a fronteira explícita. Depois disso, cortei
mais uma rodada: o RFC estava com 2.740 palavras contra o limite de 2 a 4 páginas do enunciado.

**6. Contratos ancorados no código real.** A tentação natural era escrever respostas no envelope
genérico `{ success: true, data: {...} }`. Abrindo o código: as rotas ficam sob `/api/v1`
(`src/app.ts`), os controllers devolvem o objeto cru, listagens usam `{ data, pagination }`
(`src/shared/http/response.ts`), `DELETE` responde `204` sem corpo e erro é
`{ error: { code, message } }` (`src/middlewares/error.middleware.ts`). Todos os exemplos do FDD
foram reescritos nesses formatos — um FDD com envelope inventado seria inconsistente com o próprio
sistema que ele diz estender.

**7. Um código de erro citado na reunião foi removido de propósito.** O Bruno lista
`WEBHOOK_SECRET_REQUIRED` em `[09:28]` como exemplo de nomenclatura. Só que a secret é gerada pelo
sistema (`[09:31]` Marcos): não existe requisição em que o cliente possa omiti-la. Copiar a fala
teria criado uma contradição interna. O código foi excluído e a **ausência ficou documentada**, com
o motivo — assim como o `403` do replay, que sai como `FORBIDDEN` porque reusamos o `requireRole`
existente em vez de criar autorização paralela.

**8. Uma lacuna de segurança virou pergunta, não decisão.** A reunião mandou assinar "o payload"
(`[09:20]`) e enviar um `X-Timestamp` para o cliente detectar replay attack (`[09:44]`), mas nunca
disse se o timestamp entra no material assinado — e, se não entrar, o header é forjável. Em vez de
decidir sozinho e apresentar como se fosse da reunião, o FDD registra o problema, recomenda assinar
`timestamp + "." + corpo` e encaminha explicitamente para a revisão de segurança da Sofia
(`[09:46]`).

**9. Estatísticas do tracker conferidas, não estimadas.** A primeira versão do tracker declarava
"160 itens, 74% da transcrição, 19 arquivos de código" — números estimados durante a escrita.
Contando de fato: **210 itens, 73% e 22 arquivos**. Um tracker cujo próprio resumo está errado não
serve para o que existe.

---

## Como navegar a entrega

```
.
├── README.md                  ← este arquivo (processo de produção)
├── TRANSCRICAO.md             ← a fonte primária (não alterada)
├── docs/
│   ├── PRD.md                 ← por que e o quê (produto)
│   ├── RFC.md                 ← como pretendemos resolver (arquitetura)
│   ├── FDD.md                 ← como construir (implementação)
│   ├── TRACKER.md             ← de onde veio cada coisa (210 itens)
│   └── adrs/
│       ├── README.md          ← índice das decisões, com uma frase cada
│       └── ADR-001 … ADR-008  ← uma decisão por arquivo, formato MADR
├── PLANO-DE-TRABALHO.md       ← apoio interno: memória entre sessões
├── GUIA-RAPIDO.md             ← apoio interno: resumo em linguagem acessível
└── src/ prisma/ tests/        ← o OMS existente (não alterado)
```

**Ordem de leitura sugerida:**

1. **`docs/adrs/README.md`** — o índice. Cinco minutos e você já entende o desenho inteiro.
2. **`docs/PRD.md`** — o problema, quem pediu e o que fica de fora.
3. **`docs/RFC.md`** — a proposta de arquitetura, as alternativas descartadas e o que ficou em aberto.
4. **`docs/FDD.md`** — o detalhamento. Se for ler só uma seção, leia a **10 (Integração com o
   sistema existente)**: é o resumo do impacto no código, arquivo por arquivo.
5. **Os ADRs**, na ordem, quando quiser o porquê de cada peça. ADR-001 é a decisão-raiz; ADR-006 é o
   que mais cita código real.
6. **`docs/TRACKER.md`** — para auditar qualquer afirmação dos outros documentos.

**Números da entrega:** 8 ADRs · 12 requisitos funcionais e 10 não funcionais no PRD · 5 alternativas
descartadas e 4 questões em aberto no RFC · 7 contratos HTTP e 8 códigos de erro `WEBHOOK_*` no FDD ·
16 arquivos do código base na seção de integração · 210 itens rastreados, 73% deles com origem em um
timestamp da transcrição.
