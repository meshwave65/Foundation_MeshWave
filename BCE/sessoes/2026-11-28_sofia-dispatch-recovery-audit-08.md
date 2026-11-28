# Checkpoint — descoberta do endpoint Manus v2 para registrar webhooks

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sequência | SCP dispatch/recovery — análise incremental 08 |
| Escopo | webhook.create / webhook.list e reconciliação de task.create |
| Resultado | Registro de webhook pode ser automatizado pela API v2 com API key |
| Estado | Pesquisa documental; nenhuma webhook criada |

## 1. Descoberta

A documentação oficial Manus v2 inclui `POST /v2/webhook.create`, autenticado por API key ou Trusted client, com body `{url}`. Resposta retorna webhook ID, URL, status e created_at. `GET /v2/webhook.list` lista webhooks existentes. Portanto, não é obrigatório depender somente do cadastro manual em Developers settings para integrar o webhook.

Fonte: https://open.manus.ai/docs/v2/webhook.create e https://open.manus.ai/docs/v2/webhook.list

## 2. Papel no protocolo

- Registrar um callback HTTPS do SCP por conta/API key Manus, com deduplicação para evitar várias inscrições para a mesma conta.
- O evento `task_created` fornece `task_id`, título e URL; pode recuperar uma criação que ocorreu no provedor mesmo quando a resposta HTTP de `task.create` se perdeu.
- `task_created` não prova que o agente iniciou o trabalho. A transição para `PROGRESS` continua dependendo de `task.detail`/`task.listMessages` confirmar `running`.
- Validar assinatura RSA-SHA256, timestamp com janela de cinco minutos, URL completa e hash do corpo; deduplicar por `event_id`.
- Webhook deve complementar polling e reconciliação; não substituir a consulta do estado atual.

## 3. Limites e segurança

Nenhuma chamada `webhook.create` ou `webhook.list` foi executada; nenhum webhook foi criado. Não foram lidas/alteradas credenciais Manus. A documentação indica que `webhook.create` aceita API key; a implementação deverá registrar uma única inscrição por conta, não expor a chave e não assumir que o webhook fornece evento de início.

## 4. Próximo passo

Na implementação, avaliar registro automático idempotente do webhook por conta/API key e fallback de reconciliação via `task.list` quando ainda não existir task_id. Guardar apenas metadados do webhook e hash/fingerprint de conta, nunca o segredo em texto.

## 5. Referências

- Checkpoint 07: `2026-11-28_sofia-dispatch-recovery-audit-07.md`.
- DOM-06 §19; SCP OR-20261128-0009.