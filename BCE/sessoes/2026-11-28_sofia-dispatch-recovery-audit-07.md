# Checkpoint — contrato atual da API Manus e recuperação de despacho

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 07 |
| Escopo | API Manus v2: task.create, task.detail, task.list e webhooks |
| Resultado | Criar tarefa é assíncrono; task_id não comprova início; webhook não informa start; reconciliação por list/detail é possível |
| Estado | Pesquisa documental + leitura de código; sem chamadas externas |

## 1. Evidência no SCP

`server/manusExecutionService.ts` usa `MANUS_API_BASE = https://api.manus.ai/v2`, timeout de 30 segundos, POST `/task.create`, e grava `manusStatus=running` assim que recebe `task_id`. O código não consulta `/task.detail` antes de tratar a execução como running.

O schema define `agentStatusEnum` somente com `online`, `offline`, `idle`, `paused`; não inclui `FAIL`. A decisão de colocar agente inacessível em FAIL exigirá alteração do enum e dos fluxos de UI/API ou mapeamento semântico formal, não apenas gravar uma string arbitrária.

## 2. Documentação oficial Manus consultada

- `task.create`: cria tarefa que executa assincronamente; resposta 200 retorna `task_id`, `request_id`, título e URL. A página não documenta parâmetro/cabeçalho de idempotência. https://open.manus.ai/docs/v2/task.create
- `task.detail`: consulta status atual; `running`, `stopped`, `waiting`, `error`. `running` é o sinal documentado de que o agente está trabalhando. https://open.manus.ai/docs/v2/task.detail
- `Task Lifecycle`: recomenda polling de `task.listMessages` para eventos `status_update` e uso de `task.detail`; para push, usar webhooks. https://open.manus.ai/docs/v2/task-lifecycle
- `task.list`: com API key, permite filtrar por keyword em título/conteúdo usando `sort=last_activity`; status `waiting` inclui tarefas recém-criadas. Pode apoiar reconciliação de um POST ambíguo se o SCP incluir um marcador único de missão/tentativa no conteúdo. https://open.manus.ai/docs/v2/task.list
- `Webhooks`: eventos documentados incluem `task_created` e `task_stopped`, não um evento específico de início/aceite. `task_created` confirma criação, não necessariamente que o agente já está `running`. https://open.manus.ai/docs/v2/webhooks-overview
- `Webhook Security`: assinatura RSA-SHA256 com headers `X-Webhook-Signature` e `X-Webhook-Timestamp`; validar URL+hash do corpo e rejeitar timestamp fora da janela de cinco minutos. https://open.manus.ai/docs/v2/webhooks-security

## 3. Consequências de desenho

1. O SCP deve registrar `DISPATCHED` após reservar o agente e antes do POST.
2. O retorno `task_id` deve ser persistido, mas não deve promover automaticamente a missão para `PROGRESS`; o SCP deve consultar `task.detail` ou `task.listMessages` e só confirmar `PROGRESS` quando receber status/evento `running`.
3. Webhook `task_created` pode preencher `manusTaskId` mesmo quando a resposta HTTP do POST se perde; não substitui a confirmação de `running`. Webhooks devem ter assinatura verificada e deduplicação por `event_id`.
4. Timeout de POST é ambíguo: pode significar que Manus não recebeu, ou que criou a tarefa e a resposta se perdeu. Não repetir `task.create` cegamente. Incluir um marcador estável/único de missão e tentativa no título/prompt e reconciliar via `task.list` antes de decidir retry. Se a reconciliação falhar, manter despacho pendente até evidência suficiente.
5. Não foi encontrada idempotency key documentada no contrato público de `task.create`; não afirmar entrega exactly-once sem suporte do provedor.
6. Como o SCP já tem endpoint interno protegido por `SOFIA_DISPATCH_SECRET`, webhook Manus deve ter autenticação própria por assinatura pública RSA; não reutilizar o segredo interno como assinatura de provedor.
7. Agente FAIL exige ampliar `agent_status` enum (atualmente quatro valores) e ajustar filtros, UI e API; preservar saldo conhecido independentemente do estado de conectividade.

## 4. Limites

Pesquisa documental em páginas oficiais e leitura estática. Nenhuma API Manus foi chamada, nenhuma webhook configurada, nenhuma missão criada e nenhum crédito consumido. A ausência de idempotency key foi constatada no contrato público consultado, não prova que o provedor não tenha recurso não documentado.

## 5. Próximo passo

Desenhar e revisar o fluxo de despacho com estados e eventos: reservar local → persistir lease/agent busy e DISPATCHED → task.create com marcador único → reconciliar task_id em resposta/webhook/task.list → task.detail running → PROGRESS. Definir timeout, retry, idempotência local, FAIL do agente e redispatch. Só então implementar migrations e testes, mantendo missões reais fora do teste.

## 6. Referências

- DOM-06 §19; DEC-BCE-014.
- SCP OR-20261128-0003 a OR-20261128-0008.