# Checkpoint — Fundamentos MeshWave e princípio Be the Network

**Data:** 2026-12-16  
**Tipo:** atualização conceitual lateral da BCE — identidade MeshWave, arquitetura de orquestração e economia do Meshwalker  
**Branch:** `main`  
**Commit-base observado:** `ca66e960a2aa3e35596ca894047becfc6fd55a26`

## Objetivo

Persistir as definições conceituais expressas pelo responsável sobre a identidade da MeshWave, o princípio *Be the Network*, a orquestração de conectividade e recursos heterogêneos, a relação com provedores e a natureza econômica do Meshwalker.

## Fontes de governança e contexto consultadas

- `BCE/ORIENTACAO_AGENTES.md` e `skills/meshwave-bce-curation/SKILL.md`.
- `BCE/CONTROLE_MESTRE.md`, `BCE/INDICE_CURATORIAL.md` e `BCE/REGISTRO_DECISOES.md`.
- DOM-01, DOM-02, DOM-20, DOM-22 e DOM-24.
- Checkpoint anterior `BCE/sessoes/2026-12-14_diretriz-menos-e-mais.md`.
- Últimos commits da `main` no início da sessão: `ca66e960`, `a2141e9c`, `16e5f8b5`, `1e3977cb`, `5287e066`.

Nenhuma fonte bruta em `KNOWLEDGE/` foi aberta; portanto, não houve necessidade de claim/lock. Esta foi uma atualização lateral conceitual, não uma unidade da fila de fontes.

## Decisões e definições persistidas

1. MeshWave é uma orquestradora de conexões e recursos heterogêneos; a topologia mesh é uma capacidade possível, não a definição integral.
2. A rede pode combinar tecnologias e enlaces simultaneamente e integrar infraestrutura própria, de participantes, open source e de terceiros.
3. Provedores, operadoras e empresas de infraestrutura podem oferecer capacidade excedente e consumir capacidade coletiva; MeshWave amplia a infraestrutura existente, sem pressupor substituição, propriedade ou controle irrestrito.
4. *Be the Network*: cada Meshwalker é uma unidade autônoma, sempre provedor e consumidor.
5. Todo Meshwalker contribui compulsoriamente com pelo menos 1% de armazenamento e 1% de processamento; essa parcela pertence à rede e não gera UMS individual.
6. Capacidades voluntárias adicionais podem gerar UMS conforme critérios PoUW, utilidade, qualidade, disponibilidade e integridade.
7. Acesso à capacidade coletiva pode ampliar a capacidade funcional disponível ao usuário, sujeito a conectividade, disponibilidade, latência, compatibilidade, autorização, segurança, privacidade, custo e políticas.
8. SOFIA, SCP e SWE foram distinguidos em relação à visão do ecossistema, sem declarar suas etapas futuras implementadas.

## Arquivos alterados

| Arquivo | Alteração | Commit |
|---|---|---|
| `BCE/temas/visao-geral-ecossistema-meshwave.md` | DOM-01 v0.3.8; identidade atual, *Be the Network*, contribuição e relação com provedores | `51bcaab25386b638a6e0c06de0fd60fec3bb89ba` |
| `BCE/temas/arquitetura-geral-e-implantacao.md` | DOM-02 v0.1.5; arquitetura-alvo heterogênea e reconciliação de C08 | `153df66f51d1e85a07477de6b9ac3a19a69ff1d1` |
| `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` | DOM-20 §22; parcela mínima sem UMS e contribuição voluntária | `8c8b36fda81567add980b9be86be2326d8b1509c` |
| `BCE/temas/economia-centrada-no-meshwalker-carteira-unificada.md` | DOM-22 §9; Meshwalker provedor-consumidor permanente | `8399659e5db80f68ace576dcda082e9b80f08986` |
| `BCE/temas/cooperativa-capacidade-computacional-agentes-ums.md` | DOM-24 §13; delimitação do escopo de agentes | `5fd36bb2eaac4b92ec45dbf0344fcd7b5e20554e` |
| `BCE/REGISTRO_DECISOES.md` | DEC-BCE-024 | `729a8df1a4c7b49e68912c794c92b43a3bfbb1d0` |
| `BCE/INDICE_CURATORIAL.md` | Índice e referências cruzadas atualizados | `d3de4efee76a86cac992304990445a09d12d327d` |

## Correção de referências internas

Após a persistência inicial, os links cruzados desta atualização foram normalizados para apontar aos arquivos canônicos sem âncoras dependentes de acentuação. Commits corretivos:
- DOM-02: `c9dbbaddd4677b9d76ba7608342cab2a42542124`
- DOM-20: `db30eff7179c013c4998f021ccf3e7307801309b`
- DOM-22: `1433870af40f43b0eaaa6718506496dddb8106a5`
- DOM-24: `6c5da70e09fd33ad6d4cdee28bd770213eab6b76`
- Registro de decisões: `ec339570c610004d53bf4417cffcc0663ef194ef`
- Índice: `7c7909d00cb326a9d4bd3d521ab1e44edb7bc317`

## Atualização complementar — fronteira SOFIA/SCP e evolução de produto

A conferência de consistência revelou que o DOM-08 ainda descrevia SOFIA como interface do SCP e DOM-06 a descrevia de forma mais restrita como serviço/oráculo. A definição vigente foi corrigida nos documentos canônicos:

- DOM-06 v0.3.27, §19.27: SOFIA é o sistema operacional do ecossistema MeshWave; SCP é a interface; SWE é o primeiro produto comercial e os módulos são agregados progressivamente. Commit `50b59e7fbd23cf920708264d87c5243ddc0d4589`.
- DOM-08 v0.2.1: a experiência conversacional e os painéis EM/CT/DV são a interface provida pelo SCP, não a totalidade de SOFIA. Commit `048b6d97c7dbe12aca86353ba02b0be8501cdeae`.
- DEC-BCE-024 complementada para registrar a relação SOFIA/SCP/SWE. Commit `578dea7db0c0bb7e9c60733be2f152678c236b6d`.
- Índice atualizado para refletir as versões e fronteiras atuais. Commit `71057f46273336fd28b3ed197a64bac80e5d31d4`.

## Limites e pendências

- Os conceitos foram registrados como decisões conceituais; não houve auditoria de código, rede, dispositivos, infraestrutura, serviços de terceiros ou contratos.
- A base de cálculo do percentual mínimo, medição, inventário, descoberta, autorização, alocação, seleção simultânea de enlaces, roteamento, fallback/failover, QoS, segurança, privacidade, custos e contabilização permanecem pendentes.
- Não foi criada nova numeração DOM: DOM-01 e DOM-02 cobrem identidade/arquitetura; DOM-20 e DOM-22 cobrem economia/participante; DOM-24 permanece restrito a agentes/serviços de IA.
- Os arquivos conceituais criados anteriormente na Biblioteca do ChatGPT não foram copiados para o repositório. DOM-16 não foi reutilizado, pois já identifica outro domínio.
- Nenhuma fonte bruta foi modificada. Nenhum código, banco, serviço, contrato, deployment ou configuração foi alterado.

## Continuidade

- A atualização lateral está concluída documentalmente.
- A fila principal F3.3 permanece inalterada: `MISSION_0011/F3.3-COORD-008` continua bloqueada aguardando seleção/aprovação formal de um único caminho físico. Não criar claim nem abrir fonte bruta antes dessa designação.
- Próxima ação desta fila: obter a seleção formal do caminho físico único, conforme controle mestre e checkpoint anterior.
- Branch: `main`; o controle mestre será atualizado em commit subsequente.
