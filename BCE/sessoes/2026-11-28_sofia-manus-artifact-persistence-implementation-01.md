# Checkpoint — implementação SCP de persistência de artefatos Manus

| Campo | Valor |
|---|---|
| Data de registro | 2026-11-28 (UTC dos deploys: 2026-11-29) |
| Repositório de implementação | meshwave65/SofiaControlPanel |
| Branch | main |
| Repositório BCE | meshwave65/Foundation_MeshWave |
| Fonte temática | DOM-06 v0.3.15, §19.16 |
| Estado | Implementação inicial publicada; teste ponta a ponta pendente |

## Objetivo

Permitir que arquivos produzidos pelos agentes Manus sejam persistidos automaticamente nos diretórios privados das tarefas SCP, sem fornecer credenciais SCP ao agente nem exigir configuração adicional na conta Manus.

## Implementação

A primeira versão usa SCP pull, não push do agente:

1. O SCP consulta `task.listMessages` com a credencial Manus já cadastrada para o agente.
2. Durante a execução, lê até 200 mensagens recentes; em estado terminal, percorre as páginas até o fim (limite de 100 páginas).
3. Recupera somente `assistant_message.attachments[]`; não copia anexos de entrada do usuário.
4. Baixa `url` temporária do anexo. O caminho `path` é apenas referência à sandbox Manus e nunca é usado como URL.
5. Valida HTTPS e host `*.manuscdn.com`, limita redirecionamentos e tamanho de 20 MB.
6. Confere vínculo agente→proprietário da tarefa.
7. Persiste em bucket privado `sofia-controlpanel-artifacts`, path `users/{ownerId}/tasks/{taskId}/artifacts/`.
8. Usa file_uid/version_uid para idempotência, calcula SHA-256 e grava metadados de origem.
9. Expõe listagem protegida e URL assinada temporária na aba Arquivos da tarefa.
10. Falha de persistência impede DONE e mantém `artifact_sync_pending` para retry; pausa manual preserva `manual_pause_pending`.

## Código e deploy

- `19faae0fac04583b97ce133ec3c25243322358b0` — recuperação, upload e UI.
- `8202a7a292bc5b1ae5c5f0adc69f846693a73b23` — gate para estados ativos e preservação de pausa manual.
- `d0f9fb3d61cb844be09f01dde5ab6a313ac47234` — CI GitHub Actions habilitado para pushes na main.
- Render deploy `dep-dc5o5thaekrs73dficq0` chegou a `live` para o commit `8202a7a`.

## Storage

Bucket `sofia-controlpanel-artifacts`: privado (`public=false`), limite 20 MB, `allowed_mime_types=null`. Bucket `sofia_storage_user` não foi usado nem alterado. O bucket privado não tinha objetos nos diretórios `users/*/tasks/*/artifacts/*` após a implantação; nenhum teste sintético foi gravado.

## Limites e segurança

- Nenhum endpoint de upload direto agente→SCP foi criado. A recuperação por API Manus evita segredo SCP no contexto do agente.
- Nenhum webhook Manus foi configurado.
- O agente não escolhe ownerId, bucket ou caminho.
- O download é restrito à origem Manus e o Storage permanece privado.
- O build Render foi concluído; `pnpm check`, `pnpm test` e teste ponta a ponta ainda precisam de confirmação.

## Proteção das missões existentes

- Missão 63 não foi usada como teste; nenhum artefato foi persistido para ela. A nova rotina de artefatos é limitada a estados ativos de execução, não aos estados legados de reconciliação documental.
- Missão 64 não recebeu agente, tarefa Manus ou despacho nesta sessão; permanece pendente de correção/validação do TR.

## Próximo passo

Após correção e validação do TR da missão 64, despachar com autorização e executar teste controlado: gerar arquivo pequeno, confirmar objeto no caminho privado da missão, conferir tamanho/hash e baixar pela aba Arquivos. Não declarar ponta a ponta concluído antes dessa prova.
