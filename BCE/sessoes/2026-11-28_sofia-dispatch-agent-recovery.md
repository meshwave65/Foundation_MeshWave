# Checkpoint — protocolo de despacho, preservação de créditos e recuperação de agentes

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Repositório | meshwave65/Foundation_MeshWave |
| Natureza | Checkpoint lateral de decisões e continuidade |
| Tema | DOM-06 — SOFIA, agentes, missões e orquestração |
| Estado | DECISÕES REGISTRADAS; implementação integral pendente de auditoria |
| Referências SCP | SofiaControlPanel, PR #39, commit fbccbe4, OR-20261128-0002 |

## 1. Motivo

O responsável reforçou que decisões e ações produzidas nas conversas devem ser persistidas em relatórios e na BCE para que a continuidade não dependa do histórico do chat. Aplica-se DEC-BCE-011 e BCE/ORIENTACAO_AGENTES.md §3.3. Este checkpoint não cria missão artificial nem altera a fila principal de curadoria.

## 2. Decisões explícitas

### 2.1 Falha de consulta de créditos não apaga o último saldo

Se a consulta/atualização falhar, o sistema conserva e reutiliza o último valor conhecido como válido. Não deixa o campo vazio/nulo, não converte a falha em saldo zero e não exclui o agente somente porque o snapshot envelheceu. Exemplo: agente saudável, livre e com 300 créditos registrados continua elegível quando o refresh falha. Como missões são acionadas pelo sistema, não se presume consumo externo sem evidência.

A ausência total de qualquer registro histórico é distinta de falha ao atualizar um valor anteriormente conhecido e não deve ser confundida com apagamento do último saldo.

### 2.2 Reserva do agente antes do envio

1. Selecionar o primeiro agente elegível disponível na lista atualizada.
2. Antes de qualquer chamada externa, alterar imediatamente o estado do agente na lista em memória para ocupado/reservado e removê-lo do pool elegível, evitando seleção concorrente.
3. Persistir em seguida a reserva/estado ocupado no banco.
4. Só então enviar o input da missão ao agente.

### 2.3 Estados da missão

- STAGED: autorizada, aguardando seleção/despacho.
- DISPATCHED: agente selecionado e input enviado/em entrega; ainda não confirma recebimento ou início.
- PROGRESS: somente o agente executor, depois de receber e assumir a missão, pode efetuar a transição.
- Missão parada em DISPATCHED é alerta de falha de entrega/recebimento.

### 2.4 Heartbeat e recuperação

A reconciliação verifica todas as missões, especialmente as DISPATCHED sem avanço. Ao detectar uma parada:

1. tenta heartbeat/contato com o agente;
2. se saudável, tenta entregar novamente a mesma missão;
3. se inacessível/não saudável, marca o agente FAIL, retira-o da elegibilidade e redistribui a missão ao próximo agente elegível;
4. rotina separada investiga a causa; se não conseguir identificar/recuperar, encaminha para verificação humana.

A recuperação da missão não deve aguardar a conclusão da investigação causal do agente.

## 3. Relação com o estado implementado no SCP

PR #39 foi integrado e implantado em produção (fbccbe4, deploy LIVE). Foram implementados pool periódico, remoção do veto arbitrário de 60 segundos para saldo conhecido, claim/reserva atômica no banco, FR automático e despacho após TR aprovado sem BP prévio.

Isso não prova que o código já execute todo o protocolo de reserva em memória antes do envio, persistência de ocupado, semântica estrita de DISPATCHED/PROGRESS, varredura de missões paradas, heartbeat de recuperação, reenvio ao agente saudável, marcação FAIL, redispatch e investigação posterior. Esses pontos devem ser auditados separadamente antes de declarar conformidade.

Nenhuma missão real (#46 ou #63) foi reprocessada nesta atualização. Nenhuma credencial foi alterada.

## 4. Persistência e referências

- Fonte canônica: DOM-06 §19 em ../temas/sofia-agentes-missoes-e-oraculo.md.
- Decisão formal: DEC-BCE-014 em ../REGISTRO_DECISOES.md.
- Regra de persistência: DEC-BCE-011 e BCE/ORIENTACAO_AGENTES.md §3.3.
- SCP: OR-20261128-0002 e PR #39.

## 5. Próximo passo inequívoco

Auditar o fluxo efetivo no código SCP e reconciliar cada etapa com a regra canônica: reserva em memória antes do envio; persistência de ocupado; status DISPATCHED; aceite pelo agente como único caminho a PROGRESS; monitoramento de todas as missões paradas; heartbeat; reenvio se saudável; FAIL e redispatch se inacessível; diagnóstico separado e encaminhamento humano. Criar testes controlados sem reprocessar missões reais.