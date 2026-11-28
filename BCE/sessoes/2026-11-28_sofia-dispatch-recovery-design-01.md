# Checkpoint — proposta de correção mínima do ciclo de despacho SCP

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — desenho incremental 01 |
| Base | Auditorias 01–08; DEC-BCE-014; DOM-06 §19 |
| Estado | PROPOSTA TÉCNICA; ainda não implementada |
| Escopo | Despacho Manus, reserva, aceite, heartbeat, retry e redispatch |

## 1. Objetivo

Corrigir o fluxo para distinguir reserva, entrega, aceite e execução; preservar o saldo conhecido; impedir concorrência; detectar entrega não recebida; e recuperar a missão sem duplicar execuções externas.

## 2. Proposta de sequência

1. **Seleção:** obter o primeiro agente elegível do inventário em cache. O último saldo positivo conhecido permanece válido se o refresh falhar; a falha de refresh não zera nem invalida o saldo.
2. **Reserva local:** retirar imediatamente o agente do pool em memória e marcá-lo reservado, antes de qualquer chamada externa.
3. **Reserva persistida:** em transação, confirmar que a missão continua STAGED e o agente livre; atribuir `agentId`, marcar agente `busy`, incrementar tentativa, persistir identificador/horário/lease e mudar missão para `DISPATCHED`. Se a transação falhar, reconciliar/liberar a reserva local e tentar o próximo candidato.
4. **Entrega Manus:** criar tarefa com marcador estável e único da missão/tentativa no conteúdo. Persistir `task_id` assim que conhecido, sem ainda mudar para PROGRESS.
5. **Aceite:** consultar `task.detail`/`task.listMessages`; somente status/evento externo `running` confirma que o executor assumiu. Então registrar aceite e mudar a missão para `PROGRESS`. Estado `waiting` requer tratamento explícito, não deve ser confundido com falha de conexão.
6. **Reconciliação:** a cada ciclo, inspecionar todas as missões `DISPATCHED` sem aceite. Se houver `task_id`, consultar detalhe. Se o POST foi ambíguo sem `task_id`, reconciliar via webhook `task_created` e/ou `task.list` pelo marcador antes de repetir.
7. **Agente saudável:** se API de conta responde e não há tarefa criada para o marcador, repetir a entrega da mesma missão sem criar duplicata quando a reconciliação permitir.
8. **Agente inacessível:** após o limite de falha definido, marcar agente `FAIL`, retirá-lo do pool, liberar a missão para o próximo elegível e executar redispatch.
9. **Investigação posterior:** rotina separada tenta identificar a causa e recuperar o agente; se não resolver, encaminha para verificação humana.
10. **Liberação:** ao encerrar/pausar/falhar a execução, reconciliar status do agente e liberar `busy` somente quando não houver outra missão ativa/reservada.

## 3. Persistência proposta

- Adicionar status de missão `DISPATCHED` ao catálogo `sofia.taskStatuses`.
- Adicionar estados de agente `busy` e `fail` ao enum `sofia.agent_status`, mantendo estados existentes.
- Persistir tentativa atual, marcador, horário do despacho, lease/timeout, aceite e último erro. Avaliar se colunas em `tasks` bastam ou se tabela de tentativas é necessária; preferir menor estrutura que preserve rastreabilidade e reconciliação.
- Pool e SQL de claim devem considerar `STAGED`, `DISPATCHED` e `PROGRESS` como reservas para evitar seleção concorrente.
- Atualizar UI para distinguir reservado/em entrega, em execução, indisponível e falha.

## 4. Testes obrigatórios

- Consulta de créditos falha: último saldo permanece e agente elegível se saúde/estado operacional permitem.
- Reserva em memória precede persistência; duas missões concorrentes não recebem o mesmo agente.
- Claim SQL falha após reserva local: agente é recolocado/reconciliado sem ficar preso.
- `task.create` retorna task_id e detail running: somente então PROGRESS.
- `task.create` retorna task_id mas detail waiting: não marcar agente FAIL.
- Timeout do POST com tarefa criada: marcador/webhook/list recupera task_id sem segundo create.
- Timeout do POST sem tarefa criada, API saudável: retry da mesma missão.
- API key inválida/agente inacessível: agente FAIL, missão redispatch para outro agente.
- Lease expirada e heartbeat inconclusivo: missão não fica presa; encaminhamento controlado.
- Execução terminal: busy é liberado; missão e agente não são liberados duas vezes.
- Testes SQL de concorrência e migration em PostgreSQL CI.

## 5. Segurança da API pública legada — pendência de compatibilidade

A auditoria encontrou `/api/public/*` sem autenticação, com mutações de status/heartbeat e mensagens por ID. Não foi identificado consumidor dentro da UI SCP; `client/src/pages/Agents.tsx` usa tRPC protegido para a gestão. Ainda não foi possível provar que nenhum cliente externo usa a API pública. Não remover nem quebrar esses endpoints até inventariar consumidores; decidir entre autenticação por agente, versão nova e janela de migração.

## 6. Limites e decisões em aberto

- A regra de negócio já define a sequência; o desenho acima é uma proposta técnica para materializá-la.
- A janela/limite exato para declarar agente inacessível deve ser escolhido antes de codificar. A rotina atual usa 5 minutos para timeout passivo; isso é referência existente, não decisão nova.
- O estado Manus `waiting` precisa de semântica operacional acordada para o SCP; não deve ser automaticamente tratado como falha de entrega.
- A ausência de idempotency key documentada torna necessário marcador/reconciliação e uma política explícita para timeout ambíguo.

## 7. Referências

- DOM-06 §§19.1–19.13; DEC-BCE-014.
- Checkpoints de auditoria 01–08.
- SCP OR-20261128-0003 a OR-20261128-0010.