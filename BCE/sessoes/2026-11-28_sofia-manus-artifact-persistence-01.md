# Checkpoint — identidade Manus–SCP e persistência automatizada de artefatos

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sessão | sofia-manus-artifact-persistence-01 |
| Repositório | meshwave65/Foundation_MeshWave |
| Branch | main |
| Base documental | DOM-06 §§19.12–19.16 |
| Estado | Descobertas documentadas; arquitetura proposta, não implementada |

## Objetivo

Persistir as descobertas sobre autenticação de notificações Manus, recuperação de anexos gerados por agentes e armazenamento no destino privado correto, sem expor credenciais ou infraestrutura ao agente.

## Fatos confirmados na documentação Manus v2

1. Webhooks são assinados com RSA-SHA256. O SCP deve validar X-Webhook-Signature, X-Webhook-Timestamp, URL integral e hash SHA-256 do corpo bruto; rejeitar timestamps fora da janela de cinco minutos.
2. task_stopped pode incluir anexos com nome, URL segura e tamanho. O evento pode representar conclusão ou pausa aguardando input.
3. task.listMessages fornece eventos paginados e anexos com URL, MIME, caminho de sandbox e UIDs. O caminho local não é baixável; a URL é temporária e deve ser renovada por nova consulta.
4. API key, OAuth standard e Trusted client têm escopos distintos.
5. task_id confirma criação, não início. O ciclo deve ser acompanhado por eventos/status e task.detail.

Fontes:
- https://open.manus.im/docs/v2/webhooks-security
- https://open.manus.ai/docs/v2/webhooks-overview
- https://open.manus.ai/docs/v2/task.listMessages
- https://open.manus.im/docs/v2/attachments
- https://open.manus.ai/docs/v2/task-lifecycle

## Arquitetura proposta

O SCP persiste a relação task_id → agente → usuário → missão → conta Manus. Ao receber webhook assinado, valida origem, timestamp e integridade; deduplica event_id; resolve a tarefa pela associação interna; verifica autorização; baixa anexos e grava no Storage privado configurado para o usuário. Para anexos durante a execução, consulta task.listMessages.

A assinatura autentica a notificação Manus, não qualquer chamada HTTP do agente. UUID, agentId e task_id não são credenciais. O destino é resolvido internamente.

Também foi registrada a proposta de endpoint genérico com autorização/token temporário para upload progressivo por agentes multiplataforma. A escolha entre upload intermediado e URL assinada permanece aberta. Não há evidência de callback por arquivo ou de credencial SCP entregue ao agente.

## Classificação e limites

- **Documentado:** assinatura de webhooks, eventos, anexos, URLs temporárias e consulta paginada.
- **Observado:** infográfico da missão 63 gerado na sandbox Manus e exibido como anexo na conversa.
- **Proposto:** ingestão controlada pelo SCP e persistência privada.
- **Não confirmado:** código SCP para recuperar e persistir anexos, upload progressivo e reutilização direta do mecanismo SWE.

## Próximas verificações

1. Inspecionar criação de tarefas, task.listMessages, anexos e Storage no SCP.
2. Inspecionar o upload do SWE e identificar o que pode ser reutilizado.
3. Confirmar bucket, caminho, credencial e políticas privadas por usuário.
4. Testar geração, download via API, upload privado e integridade por hash.
5. Só depois decidir webhook, polling, endpoint progressivo ou combinação.

## Limites

Nenhum código, configuração Manus, credencial, banco, Storage, agente ou missão foi alterado. Nenhum upload foi executado. A fila principal F3.3 permanece intacta; esta é atualização lateral de conhecimento.
