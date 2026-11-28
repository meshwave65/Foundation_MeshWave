# Checkpoint — impacto e limites da API pública legada de agentes

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 05 |
| Escopo | Operações e dados acessíveis na API pública de agentes |
| Resultado | Escrita de status/mensagens e leitura de missões sem autenticação; credenciais Manus sanitizadas no GET de agente |
| Estado | Somente leitura |

## 1. Evidências

- `server/publicEndpoints.ts` SHA `161e0fc1900807e9fb7ebc4156b51a74fca17376`.
- `server/db.ts` SHA `5ada06910af5eff70799bfd5af94e844edd82990`.

## 2. Efeitos comprovados pelos handlers

- `POST /api/public/heartbeat` aceita `agentId` e `status`; além de atualizar `lastHeartbeat`, permite alterar status para `online`, `offline`, `idle` ou `paused` sem autenticação de agente visível.
- `POST /api/public/message` aceita `agentId`, `taskId`, tipo e conteúdo; grava a mensagem com `senderId` igual ao ID informado. O handler não valida vínculo entre o agente e a missão.
- `POST /api/public/activity` aceita IDs e registra atividade sem validar identidade do agente.
- `GET /api/public/tasks/:agentId` retorna tarefas vinculadas ao ID informado, sem autenticação visível.
- `GET /api/public/messages/:taskId` retorna mensagens da missão por ID, sem autenticação visível.
- `GET /api/public/subtasks/:parentTaskId` retorna subtarefas por ID, sem autenticação visível.
- `GET /api/public/agent/:agentId` chama `getAgentById`, que usa `toPublicAgent`; esse serializer remove `manusPassword` e `manusToken` e expõe somente `hasCredential`. Portanto, nesse handler específico, as credenciais Manus não são retornadas.

## 3. Implicações

A API pública não apenas permite heartbeat falso: permite alterar status operacional e forjar mensagens/atividade associadas a qualquer `agentId`/`taskId` conhecido, além de consultar dados de tarefas/mensagens. Isso pode corromper a trilha de auditoria e confundir o orquestrador/operadores. O endpoint GET de agente tem sanitização positiva das credenciais, que deve ser preservada.

## 4. Limites

Não houve requisições HTTP nem teste de exploração. As conclusões são derivadas da leitura estática dos handlers e funções DB. O uso atual por consumidores externos permanece não mapeado.

## 5. Próximo passo

Inventariar consumidores e substituir a confiança em IDs por autenticação de agente, escopo por proprietário e autorização por missão. Separar permissões de heartbeat, atualização de status, mensagens e leitura. Manter `toPublicAgent` como fronteira de sanitização e adicionar testes de autorização/IDOR.

## 6. Referências

- DOM-06 §19.9.
- Checkpoint `2026-11-28_sofia-dispatch-recovery-audit-04.md`.
- SCP OR-20261128-0006.