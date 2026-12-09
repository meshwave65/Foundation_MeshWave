# Skills do projeto

Este diretório é o armazenamento canônico das skills reutilizáveis específicas do repositório `Foundation_MeshWave`. Cada skill deve ter seu próprio subdiretório, contendo um `SKILL.md` com frontmatter YAML (`name` e `description`) e instruções focadas; inclua `scripts/`, `references/` ou `templates/` somente quando forem necessários. Valide skills novas ou alteradas com o validador oficial antes de publicar.

## Catálogo

| Skill | Caminho | Uso |
|---|---|---|
| `meshwave-bce-curation` | [`skills/meshwave-bce-curation/SKILL.md`](meshwave-bce-curation/SKILL.md) | Retomada da BCE, auditoria de fontes, resumo verificável de commits recentes, reconciliação de itens pedidos com a fila publicada, atualização de documentos e checkpoints. |
| `scp-mission-dispatcher` | [`skills/scp-mission-dispatcher/SKILL.md`](scp-mission-dispatcher/SKILL.md) | Ativação de uma IA como despachante de missões, verificação de permissões, carregamento do protocolo normativo do SCP, coordenação do despacho e comprovação do resultado. |

Os agentes encontram a skill de curadoria pela instrução raiz [`AGENTS.md`](../AGENTS.md) e pela orientação da BCE. A skill de despacho é ativada quando o responsável solicitar acesso ao agente despachante ou pedir o despacho/encaminhamento de uma missão no SofiaControlPanel.

Mantenha cada skill em apenas uma cópia canônica; não duplique o conteúdo em caminhos de compatibilidade, para evitar divergência. A skill `scp-mission-dispatcher` é uma camada de ativação e coordenação: o procedimento operacional específico continua canônico no repositório SofiaControlPanel.
