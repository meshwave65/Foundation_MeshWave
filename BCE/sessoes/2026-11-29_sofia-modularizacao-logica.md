# Checkpoint — modularização lógica interna da SOFIA

| Campo | Valor |
|---|---|
| Data | 2026-11-29 |
| Tema | Modularização lógica interna da SOFIA |
| Repositório | `meshwave65/Foundation_MeshWave` |
| Branch | `main` |
| Fonte canônica | [DOM-06 — SOFIA, agentes, missões e orquestração](../temas/sofia-agentes-missoes-e-oraculo.md#1919-modularizacao-logica-interna-da-sofia) |
| Relação arquitetural | [DOM-02 — Arquitetura geral e implantação](../temas/arquitetura-geral-e-implantacao.md) |
| Classificação | Proposta conceitual em discussão; não é decisão de implementação |

## Origem e objetivo

Em conversa de 2026-11-29, o responsável esclareceu que SWE e SCP não são sistemas ou produtos independentes: são componentes do mesmo SOFIA. A discussão trata da organização interna do sistema, não de uma autorização para refatorar o código atual.

O objetivo conceitual é maximizar a modularização lógica, atribuindo responsabilidades coesas a módulos especializados, com interfaces e contratos explícitos, baixo acoplamento, evolução isolada e menor risco de alterações em um componente afetarem os demais.

## Formulação registrada

- O SCP é o core operacional/controlador/orquestrador do SOFIA. Não deve ser definido como executor de missões.
- A execução hoje acoplada ao SCP deverá ser considerada na futura decomposição de responsabilidades.
- Foi proposto provisoriamente um módulo denominado `SExc` (Executor), responsável por compor/agregar agentes e executar missões. O nome, a fronteira e o contrato ainda não foram aprovados.
- Outros módulos especializados poderão ser fatorados quando houver responsabilidade coesa que justifique sua separação. Autenticação foi citada como exemplo de domínio que pode merecer módulo próprio; `SAuth` foi apenas um nome ilustrativo, não aprovado.
- A separação lógica não exige, por si só, microsserviços, processos separados, runtimes independentes ou deployments distintos. Essas decisões ficam em aberto e dependem de justificativa técnica posterior.
- SWE e SCP permanecem componentes do mesmo sistema SOFIA, ainda que tenham responsabilidades e ciclos de execução distintos.

## Distinções e limites

1. A conversa estabelece uma direção arquitetural desejada, não um desenho técnico fechado.
2. `SExc`, `SAuth` e quaisquer outras siglas citadas não são nomenclaturas oficiais aprovadas.
3. Não foram definidos contratos, APIs, schemas, eventos, dependências, fronteiras finais ou topologia de implantação.
4. Não foi comprovado que a arquitetura modular proposta já exista no código ou na produção.
5. Não há autorização para refatoração, extração de módulos, criação de serviços, mudanças de repositório, deploy ou alteração da tarefa principal em andamento.
6. Evidências históricas sobre Genesis, RH, Gestor, Especialista, Worker e AgentExecutor podem informar a análise futura, mas não comprovam a arquitetura atual.

## Impactos documentais

- **DOM-06:** fonte canônica da formulação, dos papéis e dos limites da modularização.
- **DOM-02:** referência cruzada para a decomposição lógica interna do SOFIA, sem replicar a definição.
- **DOM-15:** contratos e integrações só deverão ser atualizados quando interfaces e responsabilidades forem especificadas; nenhum contrato foi definido nesta conversa.
- **Índice curatorial e controle mestre:** atualizados para apontar para a fonte canônica e este checkpoint.

## Estado e continuidade

A atualização é documental. Não houve alteração em SofiaControlPanel, SofiaWebExtractor, SWE, SCP, banco de dados, configuração, infraestrutura ou deploy.

A discussão pode evoluir posteriormente para uma especificação arquitetural, mas isso exige delimitar responsabilidades, interfaces, dependências e critérios de implantação. Até lá, preservar esta formulação como proposta conceitual não aprovada para implementação.

**Próximo passo da tarefa prioritária anterior:** retomar a investigação read-only da persistência de artefatos da missão SCP 64, identificando o fluxo efetivo de upload do SWE e a credencial realmente utilizada, sem alterações ou consumo de créditos.
