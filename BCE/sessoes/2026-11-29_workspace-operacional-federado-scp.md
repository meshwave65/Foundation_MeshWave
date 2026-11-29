# Workspace Operacional Federado do SCP — checkpoint de curadoria

- **Data:** 2026-11-29
- **Repositório/branch:** `meshwave65/Foundation_MeshWave` / `main`
- **Escopo:** persistir a definição conceitual do Workspace Operacional Federado do SCP como atualização lateral da BCE, sem alterar a fila principal F3.3.
- **Fontes BCE consultadas:** `BCE/ORIENTACAO_AGENTES.md`, `BCE/CONTROLE_MESTRE.md`, `BCE/INDICE_CURATORIAL.md`, `BCE/REGISTRO_DECISOES.md`, `BCE/LOCKS.md`, `BCE/temas/_TEMPLATE.md`, DOM-06, DOM-07 e `skills/meshwave-bce-curation/SKILL.md`.
- **Estado operacional observado:** controle mestre mantém F3.3 bloqueada em `MISSION_0011/F3.3-COORD-008`, aguardando seleção/aprovação formal de um único caminho físico. Esta atualização lateral não abre fontes brutas, não cria claim e não altera a fila.
- **Definição consolidada:** o SCP deve montar logicamente, após autenticação, o Workspace Operacional do MeshWalker proprietário. O workspace agrega configurações e conexões aos recursos autorizados pelo proprietário: agentes, bancos de dados, storages/buckets, repositórios e infraestrutura. GitHub é uma integração/repositório opcional, não storage obrigatório nem identidade do workspace. Supabase, AWS, PostgreSQL/MySQL, S3, MinIO, servidor próprio/local e outros provedores são possibilidades de conexão, não dependências universais.
- **Separações obrigatórias:** banco de controle do SCP versus bancos de trabalho do proprietário; Workspace Operacional versus BCE/BBC; credenciais do proprietário por recurso versus credenciais/tokens dos agentes. A BCE continua individual por MeshWalker; o workspace fornece recursos operacionais e não cria compartilhamento de conhecimento.
- **Componentes conceituais:** Workspace Manager, Resource Registry, Credential Manager, Resource Adapters e SCP Core. Credenciais resolvidas somente no backend, segregadas por proprietário/recurso, com criptografia, escopo mínimo, rotação/revogação e auditoria. Recursos podem ser inicializados sob demanda; indisponibilidade de um recurso não deve pressupor indisponibilidade total do workspace.
- **Classificação:** definição conceitual/requisitos adotados pelo responsável; arquitetura de referência proposta. Não confirma implementação, schema, adaptadores, configuração de produção ou migração concluída.
- **Arquivos persistidos:** DOM-06 §19.17 v0.3.16; DOM-07 §13 v0.2.1; DEC-BCE-015; índice curatorial; controle mestre; este checkpoint.
- **Skill:** `meshwave-bce-curation`, versão/commit da fonte versionada consultada: blob `43a97884992e250159c463ea7b9a5142143e5e7b`.
- **Limitação de sincronização:** inspeção e gravação feitas pela GitHub API diretamente na branch `main`; não houve checkout local nem leitura de `git status`/log local.
- **Próximo passo:** auditar o conteúdo persistido nos arquivos DOM-06/DOM-07, índice, decisão e controle mestre; confirmar hashes/commits e preservar F3.3 como bloqueada no mesmo próximo passo registrado.
