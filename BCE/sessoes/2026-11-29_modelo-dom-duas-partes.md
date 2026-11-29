# Checkpoint — modelo de DOM em duas partes: realidade e visões

| Campo | Valor |
|---|---|
| Data | 2026-11-29 |
| Tema | Estrutura epistemológica dos Documentos Vivos (DOMs) |
| Fonte metodológica | `BCE/ORIENTACAO_AGENTES.md`, seção 7.2 |
| Template | `BCE/temas/_TEMPLATE.md` |
| Aplicação inicial | DOM-06 — SOFIA, agentes, missões e orquestração |
| Classificação | Diretriz estrutural proposta pelo responsável e incorporada à orientação/template; revisar gradualmente os DOMs existentes |

## Formulação do responsável

Um DOM deve apresentar o conhecimento integral sobre determinado tema em duas partes distintas e relacionadas:

1. **Realidade constatada (AS-IS):** o que foi/está implementado, implantado, executado, testado ou validado, além de protótipos, limitações e fatos observados, sempre com evidências e grau de confirmação.
2. **Visões, propostas e evolução (TO-BE):** todas as visões sobre a estrutura atual e futura, propostas, hipóteses, alternativas e decisões conceituais, inclusive quando conflitantes entre si.

O DOM é um documento vivo abrangente do tema, não apenas um inventário de código nem apenas uma arquitetura desejada. A separação serve para impedir que propostas sejam confundidas com implementação e para não limitar a visão futura ao que já existe.

## Regras de preservação das visões

- Visões conflitantes devem permanecer registradas separadamente, com origem, autoria quando conhecida, data, pressupostos, motivação, estado, impactos e relação com o AS-IS.
- Não criar consenso artificial, não fundir propostas incompatíveis e não escolher silenciosamente uma visão.
- A resolução de divergência exige decisão explícita e rastreável, preservando alternativas rejeitadas, suspensas ou superadas e as razões.
- Uma decisão conceitual não prova implementação; uma implementação existente não significa que seja a arquitetura desejada.
- Evidências, história arqueológica, decisões, alternativas, conflitos e lacunas são elementos transversais que sustentam as duas partes.
- Não criar um DOM para cada proposta. Um DOM reúne as visões de seu domínio; novo DOM só se justifica por domínio coeso e conteúdo próprio.

## Alterações realizadas

- `BCE/ORIENTACAO_AGENTES.md`: adicionada a seção 7.2, definindo o modelo em duas partes e suas regras.
- `BCE/temas/_TEMPLATE.md`: incluídas as partes AS-IS e TO-BE, com registro estruturado de visões/propostas e conflitos.
- `BCE/temas/sofia-agentes-missoes-e-oraculo.md` (DOM-06): adicionados os marcadores das duas partes como aplicação inicial.
- A estrutura não transforma o conteúdo histórico em implementação confirmada e não elimina as ressalvas de evidência existentes.

## Estado e trabalho futuro

A diretriz foi incorporada à orientação e ao template. A aplicação aos demais DOMs deve ocorrer gradualmente, conforme cada documento for revisado, sem reescrita em massa ou alteração sem análise de seu conteúdo. Os conflitos existentes devem ser preservados e explicitados; não se deve inventar visões ausentes.

Esta atualização é documental. Não altera código, serviços, bancos, configurações ou deployments.
