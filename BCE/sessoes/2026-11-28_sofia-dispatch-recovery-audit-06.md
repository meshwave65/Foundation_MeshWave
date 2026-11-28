# Checkpoint — efeito do heartbeat público na elegibilidade e apresentação dos agentes

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 06 |
| Escopo | Como status/heartbeat afetam pool e UI |
| Resultado | Status `online` é suficiente para elegibilidade e precede frescor do heartbeat na UI |
| Estado | Somente leitura |

## 1. Evidências

- `server/sofiaOrchestrator.ts` SHA `ed2a4c3c511ac4963db05e4083ea4fe2a22b8de2`.
- `server/heartbeat.ts` SHA `b859d2600503ac76ddfb5a8992116c7e76ebcc61`.
- `server/publicEndpoints.ts` SHA `161e0fc1900807e9fb7ebc4156b51a74fca17376`.
- `client/src/pages/Agents.tsx` SHA `10960348fadfbb92355cfbd7063124b0b019e5d2`.

## 2. Achados

- O pool `refreshAgentEligibilityPool` considera agente elegível quando `agent.status === online`, conexão configurada/conectada, token presente e saldo positivo. Não exige heartbeat recente nem ausência de `connectionError`.
- `checkAgentStatus` só altera status para offline quando `status=online`, `lastHeartbeat` existe e passou de cinco minutos; heartbeat nulo não causa timeout.
- A rota pública `/api/public/heartbeat` pode atualizar o timestamp e, se enviado, também mudar o status para `online`/`offline`/`idle`/`paused` sem autenticação visível.
- A UI `Agents.tsx` considera o agente online imediatamente se `agent.status === online`; só usa a idade do heartbeat quando o status não é online.

## 3. Implicação direta no cenário descrito

Um agente com status online, 300 créditos persistidos e sem heartbeat confiável pode permanecer no pool e aparecer online mesmo sem prova recente de conectividade. Se a criação Manus falhar, o catch marca a missão FAIL, mas não marca o agente indisponível. Após refresh do pool, esse agente pode voltar a ser selecionado. Se um chamador puder forjar heartbeat/status pela API pública, pode ainda manter ou restaurar a aparência de online. Isso reproduz o risco operacional descrito pelo responsável.

## 4. Limites

Análise estática apenas; não houve alteração de estado, consulta de agente específico, chamada HTTP nem teste de execução. Não se conclui que algum agente de produção esteja atualmente nessa condição.

## 5. Próximo passo

Corrigir o conceito de elegibilidade para separar saldo conhecido de saúde/conectividade e ocupação. O saldo anterior permanece válido em falha de refresh; já a saúde após falha de entrega deve ser validada por mecanismo autenticado/observável. Falha de envio deve gerar lease/estado de despacho, retry controlado e só então FAIL do agente/redispatch, sem confundir saldo com saúde.

## 6. Referências

- DOM-06 §19.6–19.10.
- Checkpoints de auditoria 01–05.
- SCP OR-20261128-0003 a OR-20261128-0007.