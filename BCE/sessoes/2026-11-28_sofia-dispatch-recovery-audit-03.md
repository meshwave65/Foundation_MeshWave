# Checkpoint — confirmação de estados reais e exposição do heartbeat

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 03 |
| Escopo | Estados reais Supabase e autenticação do heartbeat tRPC |
| Resultado | `DISPATCHED` ausente; heartbeat sem autenticação na camada da aplicação |
| Acesso | Somente leitura |

## 1. Estado real no Supabase de produção

Consulta read-only em `sofia.taskStatuses`, ordenada por ID, retornou exatamente:

| ID | Nome |
|---:|---|
| 1 | STAGED |
| 2 | PROGRESS |
| 3 | PAUSED |
| 4 | DONE |
| 5 | FAIL |

Não existe `DISPATCHED` no catálogo atual de produção. Isso confirma que o fluxo atual não pode representar esse estado como status de missão sem alteração controlada do catálogo/migration.

## 2. Autenticação da rota heartbeat

Leitura de `server/_core/trpc.ts` mostra `publicProcedure = t.procedure`, sem middleware de autenticação. `protectedProcedure` é que aplica `requireUser`.

Leitura de `server/_core/context.ts` mostra que `createContext` tenta autenticar Bearer/cookie, mas, se não houver credencial ou a autenticação falhar, retorna `user: null`; o comentário afirma que public procedures permanecem disponíveis.

Leitura de `server/_core/index.ts` mostra `/api/trpc` montado com `createExpressMiddleware({ router: appRouter, createContext })`, sem middleware de autenticação adicional nessa montagem.

Logo, na camada da aplicação SCP, a procedure `agents.heartbeat` (publicProcedure) pode ser chamada sem sessão de usuário e recebe somente o ID do agente. Ela atualiza `lastHeartbeat` sem provar identidade do agente. Não foi demonstrado um gateway externo que imponha autenticação; não se deve pressupor que exista.

## 3. Consequência operacional

O heartbeat atual não é uma confirmação confiável de saúde do agente. Para o protocolo de recuperação, a prova de saúde/aceite precisa ser vinculada a uma credencial de agente ou a uma sondagem ativa com resposta verificável, com associação a agente, missão e tentativa. O endpoint público atual não deve ser usado como sinal suficiente para liberar reenvio ou manter o agente elegível.

## 4. Segurança e limites

- Consulta SQL somente leitura; nenhuma alteração no banco.
- Leitura estática de `trpc.ts`, `context.ts`, `index.ts`, `routers.ts` e `db.ts`.
- Nenhum teste de exploração, chamada HTTP, heartbeat ou dispatch.
- Não foram alterados agentes, credenciais ou missões.

## 5. Próximo passo

Antes de implementar, mapear o contrato de comunicação/identidade dos agentes e a interface real disponível para receber missão/ack. Definir uma migration para `DISPATCHED` e metadados de tentativa/lease/aceite, com proteção contra chamadas públicas forjadas, e cobrir concorrência, timeout, retry e redispatch em testes controlados.