# Checkpoint — Auditoria estática inicial do pipeline SCP

| Campo | Valor |
|---|---|
| Data | 2026-12-02 |
| Tipo | Diagnóstico técnico preliminar, somente leitura |
| Repositório de código | `meshwave65/SofiaControlPanel`, branch `main` |
| Repositório BCE | `meshwave65/Foundation_MeshWave`, branch `main` |
| Documento canônico | [DOM-06 §19.23](../temas/sofia-agentes-missoes-e-oraculo.md#1923-primeira-inspecao-estatica-do-pipeline-atual-em-main-2026-12-02) |
| Decisão de prioridade | [DEC-BCE-019](../REGISTRO_DECISOES.md#dec-bce-019--priorizar-a-estabilizacao-do-pipeline-de-missoes-ponta-a-ponta-antes-da-ui) |

## 1. Escopo executado

Leitura do código atual em `main`: criação de missão humana e sistêmica, validação de TR, trigger de despacho, endpoint interno, claim de agente, criação de tarefa Manus, heartbeat, sincronização de mensagens/artefatos e testes unitários relevantes. Nenhum banco, missão, agente, serviço, deployment ou código foi alterado.

## 2. Fluxo identificado

- Criação humana via conversa geral: cria solicitação original e TR; missão nasce PAUSED aguardando validação humana.
- Validação de TR: grava versão VALIDATED, move para STAGED e define `dispatch_pending`.
- Criação sistêmica: gera TR validado, cria FR inicial e promove a missão para STAGED dentro da transação; depois tenta espelhar no GitHub.
- Migration `0003_automatic_task_dispatch.sql`: trigger em INSERT/UPDATE de statusId/agentId quando STAGED; atualiza `dispatch_pending`, lê URL/segredo do Vault e chama `/api/internal/task-dispatch`.
- Endpoint interno: valida segredo e chama `SofiaOrchestrator.startTask`.
- `startTask`: valida autorização/TR, prepara prompt, chama claim transacional, e depois `createManusTask`.
- Heartbeat: atualiza pool, recupera tarefas em espera, faz polling Manus, sincroniza mensagens/anexos e tenta recuperar relatórios finais.

## 3. Divergência confirmada no código

O claim transacional em `server/db.ts` muda a missão de STAGED para PROGRESS e atribui agente **antes** de `createManusTask` fazer o POST à Manus e antes de `manusTaskId` existir. Os testes unitários de `SofiaOrchestrator` esperam esse comportamento e mockam a criação externa.

Isso conflita com o requisito operacional de que PROGRESS represente aceite/início real pelo executor (DOM-06 §19.3; DEC-BCE-019). É uma divergência estática confirmada, mas não se afirma que seja a causa única do insucesso ponta a ponta.

## 4. Lacunas de runtime ainda não verificadas

1. Trigger Supabase ativo e configuração efetiva de URL/segredo no Vault.
2. Callback HTTP recebido pelo serviço Render e resposta efetiva.
3. Ordem/corrida entre dispatch automático e sincronização GitHub na criação sistêmica.
4. POST Manus aceito e `manusTaskId` persistido.
5. Polling recupera mensagens, protocolo documental e anexos.
6. Artefatos são gravados, verificados e recuperáveis pela aplicação.
7. Execução ponta a ponta correlacionada; os testes examinados são unitários com mocks, não demonstram o encadeamento real.

## 5. Próximo passo exato

Continuar somente em leitura: reconciliar a definição/estado real do trigger Supabase e os logs do serviço Render para uma única tentativa identificável; correlacionar task ID, callback HTTP, logs do `startTask`, resposta Manus e persistência de `manusTaskId`. Não criar missão de teste nem alterar estados/dados antes de confirmar qual execução existente pode ser usada sem interferir em trabalho ativo. Não alterar código nesta etapa.

## 6. Evidência de código

Blobs consultados (branch `main` de SofiaControlPanel):

| Arquivo | Blob SHA |
|---|---|
| `server/routers.ts` | `68fc7e32d53fa933c2c51febcd6c9d6e8bf5e3db` |
| `server/db.ts` | `a35a54706b1018e211e00c74761a952501e9a2b1` |
| `server/sofiaOrchestrator.ts` | `07f1e4dfa9f8c0f0b4bf78549973b809b900670b` |
| `server/dispatchEndpoint.ts` | `6401930f7bb09f06af0f32e47f71e4289558d16f` |
| `server/heartbeat.ts` | `fddff6f07d13824d92ccc38d3ae4ef3c6254631d` |
| `server/manusExecutionService.ts` | `85903d4a4aeb856b242dff4f79599e420ebee31f` |
| `drizzle/0003_automatic_task_dispatch.sql` | `28a4379a51e32c13474097b33c57a575e69fb144` |
| `drizzle/0016_dispatch_after_validated_tr.sql` | `d41abf1f7ccd19f6031e5d76dec63d682f36e1de` |
| `drizzle/0017_mission_fr_and_agent_protocol_gate.sql` | `01798723b8be67f103f4c35b15e99b7a9b1af88f` |
| `server/sofiaOrchestrator.test.ts` | `da47689ef81e3b8312cefa6cfebc56654d79207e` |
| `server/manusExecutionService.test.ts` | `e4414d3981aaa319e253b2a0b7d980d0d6beee5a` |

Nenhuma correção foi aplicada; nenhum teste ou execução de produção foi iniciado nesta unidade.

## 7. Publicação BCE

- DOM-06 v0.3.23 / §19.23: commit `a2ecd82fea9fde73f959dc9aa3d3ddcf6887ae7a`.
- Índice curatorial: commit `da0e8c8c20cc6144a7aa9c36574695a2f4f24ec2`.
- Controle mestre: commit `6237779644bc0cff076889380c45cd2a92957bf4`.
- Checkpoint inicial: commit `ea43b45a53e19cfcf8307b559c8eda266e3d4fcb`.

A fila F3.3 e a MISSION_0030 não foram alteradas. Nenhum código SCP, banco, missão, agente ou deployment foi modificado.
