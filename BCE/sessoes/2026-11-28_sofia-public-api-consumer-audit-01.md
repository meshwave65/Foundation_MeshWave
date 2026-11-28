# Checkpoint — consolidação da auditoria de consumidores da API pública SCP na BCE
| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Sessão | sofia-public-api-consumer-audit-01 |
| Repositório | `meshwave65/Foundation_MeshWave` |
| Branch | `main` |
| Base documental | DOM-06 §§19.6–19.14; DEC-BCE-011 e DEC-BCE-014 |
| Estado | Auditoria parcial registrada; consumidores externos ainda desconhecidos |

## Correção de localização e autoridade da BCE
O responsável esclareceu que BCE significa a Base de Conhecimento Evolutivo como conjunto da base de conhecimento MeshWave, com os repositórios como fonte central, e que existe o diretório canônico `BCE/` em `meshwave65/Foundation_MeshWave`. A BCE não é um diretório interno do SCP nem deve ser procurada exclusivamente dentro do repositório SCP.

A inspeção confirmou o repositório `Foundation_MeshWave`, o diretório `BCE/`, sua orientação operacional, controle mestre, índice, registro de decisões e skill `meshwave-bce-curation`. A orientação §3.3 determina que decisões e evidências laterais relevantes sejam persistidas na BCE, com atualização do documento temático pertinente, índice e controle mestre. A skill determina manter separado o pipeline documental BCE e os Operational Reports do SCP.

## Escopo da auditoria pública
- O SCP monta `publicRouter` sob `/api/public`.
- A documentação de `server/publicEndpoints.ts` declara a API como interface de agentes externos sem OAuth, identificando agentes por `agentId`.
- Buscas no código do repositório SCP e no repositório `meshwave65/engines` não identificaram consumidores internos.
- A consulta disponível aos logs de requisição do Render não retornou chamadas para esses caminhos no período consultável. Isso não prova ausência de tráfego, pois cobertura e retenção dos logs não foram comprovadas.
- O responsável declarou desconhecer se existem consumidores externos.

## Conclusão
Estado de consumidores externos: **DESCONHECIDO / NÃO INVENTARIADO COMPLETAMENTE**. Preservar as rotas e sua compatibilidade enquanto a investigação continuar. Não remover, desativar nem exigir autenticação incompatível com clientes existentes. O uso de `agentId` sem autenticação continua sendo risco de identidade/autorização já documentado; preservar a rota temporariamente não equivale a aprovar o desenho de segurança.

## Próximos passos
1. Pesquisar os repositórios MeshWave acessíveis e documentação de clientes/agentes por referências a `/api/public`, paths específicos e host SCP.
2. Examinar a cobertura real de access/request logs e, se insuficiente, considerar telemetria observacional sem payloads, tokens ou dados pessoais.
3. Depois de mapear consumidores, desenhar autenticação individual de agente e autorização agente–missão, com transição versionada/compatível e janela de migração.

## Arquivos
- Fonte temática canônica: `BCE/temas/sofia-agentes-missoes-e-oraculo.md` §19.15.
- Índice: `BCE/INDICE_CURATORIAL.md`.
- Controle: `BCE/CONTROLE_MESTRE.md`.
- Relatório operacional complementar: `SofiaControlPanel/governance/operational_reports/OR-20261128-0012.md`.

## Limites
Nenhuma alteração funcional no SCP, endpoint, migration, banco, agente, missão, credencial ou configuração Render. Nenhuma fonte bruta em `KNOWLEDGE/` foi aberta ou modificada. Esta unidade é atualização lateral de conhecimento e não altera a fila principal F3.3 da BCE.
