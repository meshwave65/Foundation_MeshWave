# Checkpoint — auditoria do heartbeat e do aceite do executor no SCP

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 02 |
| Escopo | Endpoint heartbeat, confirmação de vida e aceite do executor |
| Estado | Achados estáticos; sem alterações de aplicação ou chamadas externas |

## 1. Evidências

- `server/routers.ts` SHA `5b4b0080d16d698df41049227f11c0979fe2a6ab`.
- `server/db.ts` SHA `5ada06910af5eff70799bfd5af94e844edd82990`.
- `drizzle/schema.ts` SHA `6784ea6af2e46e579563a812ae181a9c6b68f502`.
- `server/manusExecutionService.ts` SHA `cbe4ac547c9632c40be3f2325adb6e2f9b5e13a9`.

## 2. Achados

### A06 — Heartbeat atual é um endpoint público de escrita sem prova de identidade do agente

A rota `agents.heartbeat` é declarada `publicProcedure`, recebe apenas `{ id: number }` e chama `db.updateAgentHeartbeat(id)`. A função apenas grava `lastHeartbeat = now()` para esse ID. No código examinado, não há token/assinatura de agente, segredo por agente, nonce, timestamp assinado ou vínculo autenticado com o agente que está enviando o heartbeat. Portanto, um chamador externo que conheça um ID pode renovar o timestamp sem demonstrar que o agente está saudável. Esse endpoint não serve como sondagem ativa confiável para decidir retry/FAIL sem autenticação adicional.

### A07 — Monitoramento atual é passivo e não confirma recebimento de uma missão

`checkAgentStatus` observa o timestamp persistido e marca offline somente quando `status=online`, `lastHeartbeat` não é nulo e a idade ultrapassa cinco minutos. Heartbeat ausente (`NULL`) não dispara timeout nesse caminho. Não há nessa rotina desafio/resposta iniciado pelo orquestrador para testar o agente específico vinculado a uma missão parada.

### A08 — O protocolo documental da Manus não é um callback de aceite

`createManusTask` faz POST `/task.create`, espera `task_id` e grava `manusStatus=running`. `persistMissionAgentUpdates` depois lê mensagens da execução Manus e processa blocos `SOFIA_MISSION_UPDATE` para persistir documentos. Esse mecanismo atualiza artefatos; não é um callback autenticado do agente para reservar/assumir a missão e promover status. A sincronização de execução depende de existir `manusTaskId` e consultar `/task.detail`.

### A09 — Schema não define lease/ack próprios na tabela de missão

`drizzle/schema.ts` modela `tasks.statusId`, `agentId`, `manusTaskId`, `manusStatus`, `lastSyncedAt` e `completedAt`, mas não apresenta campos explícitos de `dispatchedAt`, `acceptedAt`, `dispatchAttempt`, `leaseExpiresAt` ou `dispatchError`. A tabela de status é lookup (`taskStatuses`), não enum TypeScript; não se conclui somente pelo schema quais nomes existem no banco. A ausência de campos dedicados não impede usar metadados existentes, mas qualquer solução deve decidir como persistir tentativas, prazo de lease e aceite de forma idempotente e auditável.

## 3. Implicações

- O heartbeat público atual pode produzir falso positivo de liveness; não deve ser usado sozinho para marcar agente saudável após falha de entrega.
- A verificação de saúde deve autenticar o agente ou usar sondagem de saída do SCP com resposta verificável, associada ao agente reservado.
- O aceite da missão precisa ser uma transição explícita, autenticada e idempotente, vinculada a `taskId`, `agentId` e tentativa de despacho.
- O bloco documental SOFIA_MISSION_UPDATE deve continuar sendo tratado como canal de atualização documental, não confundido com confirmação de aceite.

## 4. Limites

Não foram feitos testes de rede, exploração do endpoint, chamadas de heartbeat, nem alterações de código/banco. A análise é estática e baseada nos SHAs acima. Não foi verificado se existe uma camada externa de gateway que autentique a rota antes do router; essa hipótese deve ser checada na configuração de middleware/deploy antes de fechar o risco.

## 5. Próximo passo

Auditar middleware HTTP/tRPC e configuração de autenticação global para confirmar a exposição efetiva da rota pública; mapear como agentes são executados/identificados no produto Manus e qual mecanismo suportado pode confirmar aceite. Só então definir o contrato mínimo autenticado de heartbeat/ack e o modelo de lease/retry.

## 6. Referências

- DOM-06 §19; DEC-BCE-014.
- Auditoria anterior: `2026-11-28_sofia-dispatch-recovery-audit-01.md`.
- SCP OR-20261128-0003.