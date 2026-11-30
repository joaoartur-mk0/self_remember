# GEMINI.md — Self Remember

Sistema self-hosted de cobrança ativa de compromissos pessoais: materializa **Compromissos** em **Ocorrências** datadas e cobra o usuário por **Canais** externos (WhatsApp via EvolutionAPI e e-mail via SMTP) com insistência crescente, até que haja **Reconhecimento** (Conclusão, Adiamento ou Desistência) ou **Abandono**. Backend em Go 1.26 (Gin, GORM, PostgreSQL 16, River Queue sobre `pgx/v5`, migrations com goose, Swagger via swaggo) e frontend SPA em React 19 + TypeScript + Vite + Tailwind CSS v4 (servido por nginx). Roda localmente via `docker-compose.local.yml` (Postgres, API, Worker, Web e EvolutionAPI; CLI `cmd/admin` sob perfil `tools`) e tem deploy de produção planejado em `docker-compose.prod.yml` atrás de Traefik, sem portas publicadas.

Documentos de referência (fonte da verdade em caso de divergência):
- `CONTEXT.md` — glossário **normativo** do domínio (termos em português e identificadores em inglês obrigatórios no código)
- `ARCHITECTURE.md` — arquitetura, motor de cobrança, modelo de dados, camadas, frontend e deploy
- `docs/adr/` (`0001`–`0008`) — decisões arquiteturais (ADRs) e justificativas técnicas e de produto
- `README.md` e `SELF_REMEMBER.md` — visão do produto, escopo, concepção original e ordem de construção
- `backend/docs/swagger.yaml` e `backend/internal/adapters/http/router.go` — contratos da API `/api/v1` e integrações
- `CHANGELOG.md` — histórico de mudanças (seção `[Não lançado]`)

Se este arquivo e os documentos divergirem, pare e pergunte qual vale.

## 1. Fluxo de trabalho

Siga as etapas na ordem. Tarefas triviais (correções de digitação, ajustes pontuais de texto ou dúvidas) dispensam plano e consulta a MCPs.

### Etapa 0 — Contexto do projeto (sob demanda)

- **mempalace:** consulte apenas ao iniciar uma nova feature, decisão arquitetural ou quando precisar de histórico de decisões passadas.
- **graphify:** consulte apenas para entender impacto transversal, refatorações amplas ou módulos desconhecidos (`graphify-out/GRAPH_REPORT.md` e `graphify query`). Para edições pontuais em arquivos conhecidos, use busca nativa (`grep`/`glob`).
- Se `mempalace` ou `graphify` não estiverem inicializados quando forem necessários, inicialize no diretório do projeto e garanta que seus arquivos fiquem no `.gitignore`. Se não estiverem instalados, avise e siga sem instalar nada sem aprovação.

### Etapa 1 — Plano em fases e aprovação

Antes de escrever código, migrations ou mudar contratos, apresente um plano e **aguarde aprovação explícita** (não execute no mesmo turno). O plano deve conter:
- **Objetivo:** resumo em uma frase e referência à tarefa/roadmap, se houver.
- **Contexto relevante:** o que os docs, `mempalace` ou `graphify` apontaram.
- **Fases:** fases pequenas e revisáveis isoladamente, com arquivos/tabelas tocados, o que muda, como será validado e o que fica de fora.
- **Testes:** testes novos ou alterados (incluindo testes de regras críticas).
- **Bibliotecas:** quais APIs novas ou duvidosas serão consultadas no `context7`.
- **Riscos e dúvidas:** pontos ambíguos na especificação.

Se durante a execução o plano precisar mudar de forma relevante, pare e peça nova aprovação.

### Etapa 2 — Documentação das bibliotecas (sob demanda)

- Siga primeiro os padrões já estabelecidos no próprio repositório.
- Consulte o MCP **context7** (na versão declarada em `go.mod` e `frontend/package.json`) apenas quando for usar uma API nova no projeto, recurso específico de versão ou quando houver dúvida real/erro de compilação.
- Se o `context7` estiver indisponível, consulte a documentação local da linguagem/dependência e avise no resumo. Nunca invente uma API.

### Etapa 3 — Implementação

- Implemente uma fase por vez, na ordem aprovada, mantendo o escopo estrito (não refatore o que não foi pedido).
- Ao fim de cada fase, rode a verificação local (`go vet ./... && go test ./...` no backend e, quando houver alteração no frontend, `npm --prefix frontend run lint && npm --prefix frontend run build`). Só avance se passar.
- Para regras do domínio puro (`backend/internal/domain/` — recorrência com fuso, máquina de estados da Ocorrência, escada de Degraus e Janela de Silêncio), escreva testes unitários determinísticos com relógio injetado, sem dependência de banco ou rede.

### Etapa 4 — Revisão com `/code-review`

Ao concluir a feature:
- Rode `/code-review` sobre a mudança. Reserve `/code-review high` para mudanças que toquem autenticação/refresh tokens, segurança, isolamento por `user_id`, verificação de Canais, motor de cobrança (`Materializador`, `Scanner`, `Entregador`, `Guardião`, `VerificadorCanal`), migrations críticas ou regras inegociáveis.
- Corrija todos os problemas de correção e segurança apontados. Se discordar de algum, explique o motivo e peça decisão.
- Rode a verificação local novamente. Só rode uma segunda revisão se a correção alterar lógica sensível; caso contrário, siga para o commit.
- Sugestões de estilo ou simplificação: aplique as claramente melhores e liste as ignoradas no resumo com o motivo.

### Etapa 5 — Commit

- Um commit por feature (ou por fase coerente do plano), somente após revisão e verificação.
- Formato:
```text
<tipo>(<escopo>): <resumo no imperativo, em português, até 72 caracteres>

<o que foi feito e por quê, no contexto do projeto, em 2 a 5 linhas>
```
- Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `build`, `chore`.
- **Sem nenhuma referência a IA:** proibido `Co-Authored-By` de ferramentas, `"Generated with ..."`, emojis ou menções a assistentes em commits, PRs, comentários ou docs.
- Autor: `joaoartur-mk0` (não altere a configuração global do git).
- Nunca faça commit direto na `main`, nunca reescreva histórico já enviado e confira com `git diff --staged` que não há segredos, binários ou saídas locais (`graphify-out/`, dados do `mempalace`).

### Etapa 6 — Push e acompanhamento de CI

- Após qualquer `git push`, acompanhe a esteira em uma única chamada bloqueante (`gh run watch --exit-status` ou `gh pr checks --watch`). Nunca faça polling em múltiplos turnos.
- Se falhar, leia **apenas** o log do passo que quebrou (`gh run view <run-id> --log-failed | tail -n 150`), sem carregar o log inteiro do workflow.
- Corrija a causa raiz, valide localmente, faça um novo commit (sem `amend`/force-push em histórico enviado), envie novamente e valide a nova execução.
- Limite de até **2 tentativas automáticas** por push. Se continuar falhando (ou for erro de infraestrutura/flaky), pare e reporte o diagnóstico.
- Se o `gh` não estiver disponível ou autenticado, avise no resumo e não tente contornar via scraping.

### Etapa 7 — Memória e documentação

- Atualize `ARCHITECTURE.md`, `CONTEXT.md`, `docs/adr/` (quando aplicável) e `CHANGELOG.md` (em `[Não lançado]`) no mesmo commit quando o comportamento mudar.
- Depois do commit, registre decisões relevantes no `mempalace` e rode `/graphify .` apenas quando a mudança alterar a estrutura de pacotes ou dependências.

## 2. Regras de domínio (inegociáveis)

- **R1 — Glossário normativo (`CONTEXT.md`):** use exatamente os termos em português e os identificadores em inglês definidos em `CONTEXT.md` (`Commitment`, `Occurrence`, `Area`, `Label`, `Nag`, `Delivery`, `Channel`, `NagProfile`, `NagStep`, `QuietHours`, `Escalation`, `Ack`, `Completion`, `Snooze`, `Dismissal`, `Abandonment`, `CarryOverPolicy`, `Backlog`). Nunca invente sinônimos (`task`, `notification`, `tag`, `reminder`, etc.); conceitos novos entram em `CONTEXT.md` antes do código.
- **R2 — Domínio puro e fuso horário (`ARCHITECTURE.md` §3.1 e §5):** `backend/internal/domain/` não importa Gin, GORM, `pgx`, River, JWT nem acessa rede. Relógio é sempre injetado. Recorrências e agrupamentos diários são calculados no fuso IANA do usuário (`wallClockIn` / `user_settings.timezone`), nunca em UTC puro nem convertidos pelo fuso do navegador.
- **R3 — Scanner como único produtor de jobs de Entrega (ADR-0003):** nenhum handler HTTP enfileira jobs no River. O Postgres é a única fonte de verdade sobre o que deve ser cobrado; somente `Scanner` (`backend/internal/jobs/scanner.go`) seleciona Ocorrências elegíveis (`FOR UPDATE SKIP LOCKED`) e enfileira Entregas com `river.InsertTx` na mesma transação.
- **R4 — Idempotência no banco antes de qualquer chamada externa (ADR-0002, `ARCHITECTURE.md` §3):** a materialização garante unicidade em `occurrences(commitment_id, due_at)` e o `Entregador` garante unicidade em `deliveries(occurrence_id, step_index, channel_id)` **antes** de chamar SMTP ou EvolutionAPI, impedindo cobranças duplicadas em retentativas.
- **R5 — Ciclo de vida, Janela de Silêncio e Horizonte de Relevância (ADR-0004, `CONTEXT.md`):** nenhum Perfil de Insistência (nem `implacavel`) atravessa a `QuietHours`; Ocorrências vencidas há mais de 7 dias (Horizonte de Relevância) são Abandonadas sem entrega; `Snooze` preserva `current_step` (nunca reinicia a escada); estados terminais (`done`, `dismissed`, `abandoned`) são definitivos e nunca têm linhas apagadas; `acks` é estritamente append-only (só `INSERT`); Compromissos arquivados nunca são cobrados nem aparecem como ativos.
- **R6 — Verificação de Canal, fallback e mitigações da EvolutionAPI (ADR-0005, `ARCHITECTURE.md` §7):** um Canal só recebe Entregas reais após verificação (`verified_at IS NOT NULL`); falha definitiva de Entrega escala para o próximo Canal verificado na cadeia de fallback; a EvolutionAPI mantém health check a cada 1 minuto (com alerta via SMTP) e teto de mensagens/min com espaçamento aleatório; `HealthCheck` nunca provisiona instância automaticamente.
- **R7 — Migrations versionadas e `gorm.AutoMigrate` proibido (ADR-0007):** toda alteração de schema entra em SQL versionado em `backend/migrations/` (goose), separado das migrations do River (`rivermigrate`). `gorm.AutoMigrate` é proibido em qualquer ambiente, inclusive local.
- **R8 — Isolamento por `user_id`, cadastro fechado e proteção de segredos (ADR-0001, ADR-0008):** todo dado pertence a um `user_id` (sem `tenant_id`, sem vazar existência de recursos de terceiros); cadastro é fechado por padrão (usuários criados via `cmd/admin create-user`); refresh tokens são rotativos, persistidos apenas como hash e revogam toda a sessão do usuário em caso de reuso; segredos e conteúdos de mensagens nunca são expostos em logs, respostas HTTP ou Git.
- **R9 — Produto anti-Kanban e Desistência de primeira classe (`ARCHITECTURE.md` §6, `CONTEXT.md`):** na tela `Hoje`, Desistência (`Dismissal`) tem exatamente o mesmo peso visual que Conclusão (`Completion`); o `Painel` (`/`) é somente leitura (reconhecimento é exclusivo de `Hoje`); não introduzir Kanban.

Se uma tarefa parecer exigir quebrar qualquer regra acima, pare e pergunte.

## 3. Ambiente e segurança

- Desenvolvimento nunca acessa ambientes ou credenciais de produção.
- Não leia, imprima, copie nem indexe: `.env*` (exceto `.env.example`), `secrets*`, chaves privadas, dumps de banco, credenciais SMTP/EvolutionAPI, `SELF_REMEMBER_JWT_SECRET` ou arquivos de sessão do WhatsApp.
- Não execute comandos de deploy ou rollback sem pedido explícito.
- Não instale dependências novas (`go get`, `npm install`) sem aprovação prévia no plano.
- Fixtures e dados de teste devem ser sempre anonimizados (sem números de telefone ou e-mails reais).

## 4. Comandos

| Comando | Uso |
| --- | --- |
| `go vet ./... && go test ./...` | análise estática e suíte de testes do backend (verificação obrigatória antes do commit) |
| `go test -race ./...` | suíte de testes Go com detector de race conditions |
| `npm --prefix frontend run lint && npm --prefix frontend run build` | lint (`oxlint`), typecheck (`tsc -b`) e build do frontend (verificação obrigatória quando tocar `frontend/`) |
| `npm --prefix frontend run lint` | linter do frontend (`oxlint`) |
| `swag init -g backend/cmd/api/main.go -o backend/docs` | regenera documentação Swagger (`backend/docs/`) a partir das anotações Go |
| `go build ./backend/cmd/api ./backend/cmd/worker ./backend/cmd/admin` | compila os três binários do backend |
| `docker compose -f docker-compose.local.yml up -d --build` | sobe o ambiente local completo (Postgres, API, Worker, Web/nginx e EvolutionAPI) |
| `docker compose --profile tools -f docker-compose.local.yml run --rm admin create-user --email <email> --name "<nome>" --timezone America/Sao_Paulo` | cria usuário localmente (cadastro fechado por padrão, ADR-0001) |
| `npm --prefix frontend run dev` | sobe o dev server do frontend (`vite`) |

## 5. Onde fica cada coisa

- `backend/cmd/` — pontos de entrada dos processos (`api/` servidor HTTP Gin, `worker/` runtime River, `admin/` CLI administrativa)
- `backend/internal/domain/` — entidades e regras puras de domínio (`commitment/`, `occurrence/`, `channel/`, `user/`)
- `backend/internal/app/` — casos de uso da aplicação (`auth/`, `channel/`, `commitment/`, `occurrence/`)
- `backend/internal/adapters/` — adaptadores de infraestrutura (`http/` handlers Gin/DTOs/rotas/Swagger, `postgres/` repositórios GORM, `evolution/` WhatsApp, `smtp/` e-mail)
- `backend/internal/jobs/` — motor de cobrança sobre River (`materializador.go`, `scanner.go`, `entregador.go`, `guardiao.go`, `verificador_canal.go`)
- `backend/internal/platform/` — configuração (`SELF_REMEMBER_*`), conexão/migrations (`database/`) e logger JSON (`logging/`)
- `backend/migrations/` — migrations SQL versionadas com goose (`0001_users.sql` em diante), embutidas via `go:embed`
- `backend/docs/` — artefatos Swagger gerados pelo `swaggo/swag` (`docs.go`, `swagger.json`, `swagger.yaml`)
- `frontend/` — SPA React + TypeScript + Vite + Tailwind v4 (`src/pages/`, `src/components/`, `src/lib/`, `src/routes.tsx`, `nginx.conf`)
- `docs/adr/` — Architecture Decision Records (`0001`–`0008`)
- `docker/` e `docker-compose.local.yml` — scripts de inicialização do Postgres (`docker/postgres-init/`) e composição Docker local

## 6. Convenções de código e testes

- **Idioma:** documentação, commits, comentários de código, mensagens de erro de domínio/validação e textos de UI em português; identificadores Go (pacotes, tipos, funções, métodos e campos) em inglês seguindo exatamente `CONTEXT.md` (mantendo nomes em português onde o pacote já adota o padrão, como `internal/jobs/entregador.go`, `guardiao.go`, `materializador.go`, `verificador_canal.go` e páginas/rotas do frontend).
- **Logs e erros:** logs estruturados em JSON com `log/slog` (`backend/internal/platform/logging`), propagando `user_id`, `occurrence_id` e `correlation_id` (sem dados sensíveis, credenciais ou conteúdo de mensagens); erros sempre com contexto claro (`%w`) e status HTTP coerentes (`409` em conflitos/transições inválidas, `400` sem vazar recursos de outro usuário).
- **Código gerado:** nunca edite `backend/docs/` à mão; altere as anotações Swagger nos handlers ou em `backend/cmd/api/main.go` e rode `swag init -g backend/cmd/api/main.go -o backend/docs`.
- **Banco:** nunca edite uma migration já aplicada em `backend/migrations/`; crie uma nova numerada sequencialmente. `gorm.AutoMigrate` é proibido; tabelas da fila pertencem ao `rivermigrate`.
- **Testes:** toda regra crítica deve ter teste dedicado (com relógio injetado no domínio e fusos reais para recorrência/Painel); nunca enfraqueça ou pule um teste para fazê-lo passar. Se algo não puder ser verificado no ambiente (ex.: Docker, EvolutionAPI ou SMTP reais), informe explicitamente no resumo.

## 7. Quando parar e perguntar

- A especificação é ambígua ou não cobre o caso.
- Alguma regra de domínio parece impedir a tarefa.
- O plano aprovado precisa mudar de forma relevante.
- `/code-review` aponta algo com que você não concorda.
- A CI falha após 2 tentativas automáticas ou por erro de infraestrutura.

## 8. Definição de pronto

- Plano aprovado e seguido.
- Contexto e bibliotecas consultados quando aplicável (`mempalace`, `graphify`, `context7`).
- Testes novos/ajustados e verificação local (`go vet ./... && go test ./...` e, se houver alteração em `frontend/`, `npm --prefix frontend run lint && npm --prefix frontend run build`) verdes.
- `/code-review` sem problemas pendentes.
- `ARCHITECTURE.md`, `CONTEXT.md`, `docs/adr/`, `backend/docs/` (Swagger) e `CHANGELOG.md` atualizados, se aplicável.
- Commit no padrão da etapa 5, sem referências a IA.
- CI verde após o push (etapa 6), quando aplicável.
- `mempalace` e `graphify` atualizados quando houver decisões relevantes ou mudança estrutural.
