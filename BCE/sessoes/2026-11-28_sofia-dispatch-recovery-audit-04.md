# Checkpoint — auditoria das interfaces públicas de agentes e dispatch interno

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 04 |
| Escopo | APIs públicas de agentes e endpoint interno de despacho |
| Resultado | API pública baseada apenas em IDs; dispatch interno protegido por segredo |
| Estado | Somente leitura |

## 1. Evidências

- `server/publicEndpoints.ts` SHA `161e0fc1900807e9fb7ebc4156b51a74fca17376`.
- `server/dispatchEndpoint.ts` SHA `6401930f7bb09f06af0f32e47f71e4289558d16f`.
- `server/_core/index.ts` SHA `a6bffd514a12d497ea6cccb357c3beb0ffa98499`.
- `server/_core/trpc.ts` SHA `07dfb7578ff35177cab7ed86b076dafec93db10e`.

## 2. API pública de agentes

`server/_core/index.ts` monta `publicRouter` em `/api/public` sem middleware de autenticação. O cabeçalho do próprio `publicEndpoints.ts` afirma que os endpoints comunicam com agentes externos sem OAuth, usando apenas `agentId` como identificador.

Endpoints examinados:
- `POST /api/public/heartbeat`: recebe `agentId` e opcionalmente `status`; atualiza `lastHeartbeat` e pode alterar o status do agente (`online`, `offline`, `idle`, `paused`) sem prova de posse de credencial do agente.
- `POST /api/public/activity`: aceita `agentId`, `eventType`, `taskId` e dados de atividade, sem autenticação de agente visível.
- `POST /api/public/message`: aceita `agentId`, `taskId`, `messageType` e `content`; grava mensagem usando o ID recebido como `senderId`.
- `GET /api/public/messages/:taskId`, `GET /api/public/agent/:agentId`, `GET /api/public/tasks/:agentId` e `GET /api/public/subtasks/:parentTaskId`: disponibilizam dados por identificadores sem autenticação visível no router.

Isso confirma que o heartbeat ID-only não é uma prova de saúde e que a superfície pública de integração de agentes é mais ampla que a rota heartbeat. O risco deve ser tratado como falha de autenticação/autorização da interface de agentes, não como simples detalhe de monitoramento.

## 3. Endpoint interno de despacho

`server/dispatchEndpoint.ts` monta `POST /api/internal/task-dispatch`, exige `SOFIA_DISPATCH_SECRET` e compara `x-sofia-dispatch-secret` com comparação de tempo constante. A rota valida taskId e chave de idempotência opcional antes de chamar `SofiaOrchestrator.startTask`. Portanto, o gatilho interno do dispatch tem proteção por segredo, em contraste com as rotas públicas de agentes.

## 4. Implicações para a solução

- Não reutilizar `agentId` como autenticação. Identificador não é credencial.
- Projetar autenticação de agente independente da API key Manus (que é segredo de acesso ao provedor e não deve ser exposta ao agente nem usada como bearer da API SCP).
- Limitar cada agente às próprias operações e às missões que lhe foram atribuídas; validar vínculo agente–missão em cada ack/mensagem.
- Separar heartbeat de liveness, aceite de missão e atividade documental. São sinais diferentes e precisam de semântica e autorização distintas.
- Preservar a proteção existente de `SOFIA_DISPATCH_SECRET` no endpoint interno.

## 5. Limites

Somente leitura estática. Não foram chamados endpoints públicos, não houve tentativa de acesso não autorizado, nem alterações de código, dados ou credenciais. Não foi executado teste externo de exposição.

## 6. Próximo passo

Definir contrato mínimo de agente autenticado e modelo de aceitação de missão; avaliar migração gradual dos endpoints legados sem quebrar integrações existentes. Antes do patch, mapear consumidores atuais de `/api/public/*` e eventual documentação/clients.

## 7. Referências

- DOM-06 §19; checkpoints de auditoria 01–03.
- SCP OR-20261128-0003, OR-20261128-0004 e OR-20261128-0005.