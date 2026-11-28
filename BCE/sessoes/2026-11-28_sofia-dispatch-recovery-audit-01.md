# Checkpoint — auditoria inicial do despacho e recuperação no SCP

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 01 |
| Escopo | Pool, reserva, despacho Manus, estados e heartbeat |
| Repositório auditado | meshwave65/SofiaControlPanel — main |
| Base de comparação | DEC-BCE-014; DOM-06 §19; PR #39 |
| Resultado | Lacunas comprovadas em código; sem alterações de aplicação |

## 1. Evidências consultadas

- `server/sofiaOrchestrator.ts` — SHA `ed2a4c3c511ac4963db05e4083ea4fe2a22b8de2`.
- `server/db.ts` — SHA `5ada06910af5eff70799bfd5af94e844edd82990`.
- `server/heartbeat.ts` — SHA `b859d2600503ac76ddfb5a8992116c7e76ebcc61`.
- `server/manusExecutionService.ts` — SHA `cbe4ac547c9632c40be3f2325adb6e2f9b5e13a9`.
- `server/sofiaOrchestrator.test.ts` — SHA `a4a99806f6d0c17b020a68595fe917e433b551ec`.
- `drizzle/0017_mission_fr_and_agent_protocol_gate.sql` — migration presente em main.

## 2. Achados confirmados

### A01 — Último saldo conhecido é preservado quando a consulta falha

`syncAgentCredits` só chama `updateAgentCredits` depois de receber `total_credits` numérico. `syncAllAgentCredits` captura erro e registra resultado `ok:false`, sem gravar zero/nulo. `refreshAgentEligibilityPool` usa `creditsRemaining` persistido e não aplica veto pela idade de `creditsUpdatedAt`. Portanto, para agente com saldo anterior conhecido positivo, uma falha de refresh não apaga esse saldo e o pool pode continuar considerando-o elegível, desde que os demais critérios estejam satisfeitos. A regra está parcialmente confirmada no código; não houve chamada real à API Manus.

### A02 — Reserva atômica existe no banco, mas a ordem em memória não segue a decisão

`startTask` chama `db.claimStagedTaskWithAvailableAgent` primeiro. Somente depois de receber `claimedTask` chama `markAgentUnavailable`, que remove o agente do pool em memória. Portanto, a ordem implementada é banco/claim → remoção do pool local, e não remoção local → persistência `busy` → envio. O claim SQL usa transação, `FOR UPDATE ... SKIP LOCKED` e atualiza a missão diretamente de `STAGED` para `PROGRESS`, atribuindo agente. Isso oferece proteção concorrente no banco, mas não implementa a sequência operacional definida na DEC-BCE-014.

### A03 — O código usa PROGRESS antes de confirmação de recebimento pelo agente

`claimStagedTaskWithAvailableAgent` atualiza `tasks.statusId` para o ID de `PROGRESS` antes de chamar `createManusTask` e antes de a API Manus retornar `task_id`. `createManusTask` só depois do POST bem-sucedido persiste `manusTaskId` e `manusStatus: running`. Assim, o estado `PROGRESS` representa atualmente claim/atribuição anterior ao aceite do agente, contrariando a semântica definida pelo responsável: a missão deveria permanecer `DISPATCHED` até o agente efetivamente receber e assumir; só o agente pode promover para `PROGRESS`.

### A04 — Falha de criação externa encerra a missão, sem heartbeat/reenvio/redispatch

Se `createManusTask` lança erro, `startTask` grava `manusStatus: dispatch_failed` e muda a missão para `FAIL`, além de criar activity log. O catch não tenta heartbeat do agente, não repete o envio ao mesmo agente saudável, não marca o agente `FAIL`, não o retira por estado persistente de elegibilidade e não redistribui a missão para outro agente. O agente pode voltar ao pool após refresh porque a missão em `FAIL` deixa de contar como PROGRESS/STAGED.

### A05 — Heartbeat atual não reconcilia missões DISPATCHED paradas

`startHeartbeatSystem` executa `checkAgentStatus` e `dispatchWaitingTasks` a cada 30 segundos. `checkAgentStatus` só marca agente `offline` quando existe `lastHeartbeat` com mais de cinco minutos; não examina missões atribuídas paradas nem envia heartbeat ativo para validar o recebimento da missão. `dispatchWaitingTasks` reabre apenas tarefas `STAGED` com `dispatch_pending`, `waiting_for_available_agent` ou `waiting_for_pinned_agent`. A sincronização Manus a cada cinco minutos seleciona tarefas que já têm `manusTaskId`; portanto, não alcança o caso de missão atribuída cujo POST não foi recebido/concluído e não gerou `manusTaskId`.

## 3. O que não foi concluído

- Não foi verificado o endpoint/contrato do heartbeat do agente para uma sondagem ativa específica.
- Não foi executado teste de integração com Manus nem despacho de missão real.
- Não foi feita consulta ao banco de produção nesta etapa; achados derivam do código da branch `main`.
- Não foi testada a sincronização em runtime entre pool local, claim no banco e processos concorrentes.
- Não foi alterado código, migration, banco, credenciais, agentes ou missões.

## 4. Conclusão provisória

A preservação do saldo conhecido está implementada no caminho de sincronização examinado. A prevenção de dupla seleção possui claim atômico no banco, mas a ordem local exigida não está implementada. A semântica atual de status e o caminho de falha de criação externa divergem materialmente do protocolo decidido: `PROGRESS` é gravado antes do recebimento, e uma falha de entrega encerra a missão em `FAIL` sem tentativa de recuperação ou redispatch. O heartbeat atual não monitora esse tipo de missão parada.

## 5. Próxima etapa

Auditar a modelagem/statuses no schema, rotas/callbacks do agente e todos os pontos que escrevem `PROGRESS`, `STAGED`, `FAIL` e `manusStatus`. Em seguida desenhar a menor alteração coerente: estado `DISPATCHED` explícito, lease/reserva persistida e local ordenada, aceite autenticado do agente para `PROGRESS`, timeout de entrega, heartbeat ativo/retry e redispatch seguro/idempotente. Criar testes unitários e SQL de concorrência/recuperação com fixtures; não usar missão real nem créditos reais.

## 6. Referências

- BCE: DOM-06 §19 e DEC-BCE-014.
- BCE checkpoint anterior: `2026-11-28_sofia-dispatch-agent-recovery.md`.
- SCP PR #39: https://github.com/meshwave65/SofiaControlPanel/pull/39.
- SCP Operational Report: OR-20261128-0002.