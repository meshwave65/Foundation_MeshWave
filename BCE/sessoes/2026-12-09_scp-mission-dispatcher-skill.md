# Checkpoint — Skill de agente despachante de missões SCP

- **Data:** 2026-12-09
- **Tipo:** tarefa documental lateral — criação de skill reutilizável na BCE.
- **Repositório canônico:** `meshwave65/Foundation_MeshWave`, branch `main`.
- **Repositório normativo relacionado:** `meshwave65/SofiaControlPanel`, branch `main`.
- **Escopo autorizado:** criar uma skill na BCE para orientar qualquer IA autorizada a assumir temporariamente o papel de despachante de missões; registrar a skill no catálogo; adicionar roteamento em `AGENTS.md`. Não implementar agente residente, endpoint ou alteração no software do SCP.

## 1. Estrutura confirmada

O catálogo canônico de skills da BCE é `skills/`, conforme `AGENTS.md` e `skills/README.md`. Antes desta unidade, o catálogo listava `meshwave-bce-curation`.

A skill normativa específica do SCP já existe em:
- `meshwave65/SofiaControlPanel/governance/skills/mission-dispatch-orchestration/SKILL.md`
- URL: https://github.com/meshwave65/SofiaControlPanel/blob/main/governance/skills/mission-dispatch-orchestration/SKILL.md
- Versão consultada: 0.1.0
- Estado consultado: DRAFT — revisão Oracle pendente.

## 2. Entrega criada

Nova skill:
- Caminho: `skills/scp-mission-dispatcher/SKILL.md`
- Nome: `scp-mission-dispatcher`
- Versão: 0.1.0
- Estado: DRAFT.

A skill estabelece que a expressão “acesse o agente despachante” ativa a competência na IA da sessão, não um agente de software residente. Define verificação de identidade, ferramentas e permissões efetivas; carregamento obrigatório do protocolo normativo do SCP; fluxo de reconciliação, preparação, despacho e comprovação; separação entre responsável humano, IA despachante, despachante automático do SCP e agente executor; limites para ações externas; parada segura e handoff.

A skill não replica o procedimento completo do SCP. Mantém a skill `mission-dispatch-orchestration` do SCP como fonte normativa para operações específicas. Não concede permissões nem permite contornar autenticação, gates, locks, reservas, idempotência ou seleção automática de agentes.

## 3. Integração no repositório

Arquivos publicados:
1. `skills/scp-mission-dispatcher/SKILL.md` — nova skill.
2. `skills/README.md` — catálogo atualizado.
3. `AGENTS.md` — roteamento para carregar a skill quando o responsável pedir “acesse o agente despachante” ou solicitar despacho/início/encaminhamento de missão.

Os três arquivos foram relidos pela branch `main` após a publicação e o conteúdo foi confirmado.

## 4. Commits publicados

- Skill: `02a29566a499282376a1d67ebe4ecf3bfbfebf83`
- Catálogo: `2fcad81c9bfcc0a08524b3314a2ccabeb2d0d0b8`
- Roteamento: `1e94639f93fe67a85be06e1677143857be953f69`

HEAD confirmado em `main`: `1e94639f93fe67a85be06e1677143857be953f69`.

## 5. Validação e limitações

- A leitura e verificação de publicação dos três arquivos foram concluídas.
- Foram inspecionados os workflows em `.github/workflows/`; não foi identificado ali um workflow de validação de skills.
- A busca no repositório por referência a um validador também não retornou resultado.
- Portanto, **a validação pelo validador oficial não está confirmada**. Não declarar a skill validada estruturalmente pelo validador nem promovê-la a ACTIVE.
- A revisão Oracle da skill normativa do SCP também permanece pendente; esta skill da BCE herda essa dependência.

## 6. Estado e continuidade

- **Entrega documental:** publicada em `main`.
- **Estado da skill:** DRAFT.
- **Fila principal da BCE:** não alterada; esta foi uma tarefa documental lateral explicitamente solicitada.
- **Fontes brutas/KNOWLEDGE:** nenhuma foi aberta; não houve processamento de contato nem necessidade de claim/lock.
- **Software SCP:** nenhuma alteração realizada.
- **Agente residente ou endpoint:** nenhum criado.

## 7. Próximo passo exato

Localizar ou confirmar com o responsável qual é o validador oficial de skills do projeto; executar a validação da skill `skills/scp-mission-dispatcher/SKILL.md` e registrar o resultado. Em seguida, encaminhar a skill para revisão Oracle conforme a governança aplicável, sem promovê-la a ACTIVE antes da aprovação.
