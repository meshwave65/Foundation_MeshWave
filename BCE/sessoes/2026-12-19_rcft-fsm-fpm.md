# RCFT — FSM/FPM: capacidade federada de armazenamento e processamento

## Identificação

- **ID da frente:** RCFT-NECO-FSM-FPM-2026-12-19
- **Projeto:** NECO Network Ecosystem (NECO; referências históricas MeshWave/Meshwalker permanecem conforme a fonte)
- **Repositório de conhecimento:** `meshwave65/Foundation_MeshWave`
- **Branch / commit inicial:** `main` / `c73c4f6d795e051022fed366c669146670e9a37c`
- **RCFT inicial publicado:** `9004654901a75d420ed96244bf33abfa9e60705c` (commit `9004654`).
- **Publicação da curadoria BCE:** commit `df3e7f52287793e9cf8aad4bf3e4b7bcc071c56f` (`df3e7f5`), publicado em `origin/main`; árvore limpa após o push.
- **Ambiente:** Manus Sandbox; clone em `/home/ubuntu/projects/foundation`
- **Missão relacionada:** SCP MISSION_0035 / `SCP-TASK-000162`, rascunho local; não foi despachada no Supabase porque o gate exige TR atual validado. Estado remoto deve ser consultado novamente antes de qualquer tentativa futura.
- **Data/hora de abertura:** 2026-12-19, 18:24 (UTC−03)

## Tarefa principal e exclusões

A frente principal é persistir conhecimento durável e rastreável sobre os módulos FSM (Federated Storage Module) e FPM (Federated Processing Module), incluindo o modelo de contribuição e a sandbox local, usando o DOM canônico apropriado no Foundation_MeshWave. O pedido também contempla dois repositórios GitHub independentes, READMEs iniciais e registro da missão no Sofia Control Panel.

Esta atualização lateral da BCE **não** altera a fila principal F3.3, que permanece bloqueada em `MISSION_0011/F3.3-COORD-008` aguardando designação formal de um caminho físico único. Não abrir nem processar arquivos brutos em `KNOWLEDGE/`. Não registrar a missão no banco nem contornar o gate de TR validado.

## Escopo e critérios de aceite desta unidade BCE

1. Determinar, após auditoria documental restrita à BCE, se o domínio cabe em DOM existente ou exige novo DOM coeso; verificar índice, decisões e IDs atuais.
2. Persistir requisitos e distinções como conceituais/propostos, não como implementação: módulos para telefones/computadores; ambiente sandbox no equipamento participante; contribuição compulsória mínima de 1% de armazenamento e 1% de processamento; adicionais voluntários com quantidade e horários escolhidos pelo participante; remuneração em UMS somente se a rede efetivamente usar recursos adicionais.
3. Registrar explicitamente que a base de cálculo do 1%, medição, limites, segurança/isolamento da sandbox, arquitetura, interfaces, execução, prova de utilidade e critérios de remuneração permanecem sem especificação ou validação quando assim confirmado.
4. Manter referências canônicas a DOM-01, DOM-02, DOM-20, DOM-22, DOM-24 e, se pertinente, DOM-07; não duplicar conceitos já definidos.
5. Atualizar índice, controle mestre e checkpoint, sem reordenar nem desbloquear F3.3; documentar proveniência e próximos passos.
6. Publicar commits pequenos em `main` quando autorizados/disponíveis; confirmar estado remoto.

## Estado verificado em 2026-12-19

- Clone `Foundation_MeshWave`: `main` sincronizada com `origin/main`, árvore limpa, HEAD `c73c4f6d795e051022fed366c669146670e9a37c` (`docs: define consolidated node economics and monetizable surplus`); remoto GitHub `meshwave65/Foundation_MeshWave`.
- Governança lida: `AGENTS.md`, `BCE/ORIENTACAO_AGENTES.md`, `BCE/PROTOCOLO_MISSOES_E_HANDOFF.md`, `PROTOCOLO_RECONTEXTUALIZACAO.md`, `skills/meshwave-bce-curation/SKILL.md`, `BCE/INDICE_CURATORIAL.md`, `BCE/CONTROLE_MESTRE.md`, `BCE/REGISTRO_DECISOES.md` e `BCE/temas/_TEMPLATE.md`.
- Temas consultados em nível documental: DOM-01, DOM-02, DOM-07, DOM-20, DOM-22 e DOM-24. O índice distingue DOM-24 (agentes/serviços de IA) da contribuição geral de armazenamento/processamento; DOM-01/20/22 registram fundamentos de contribuição mínima, remuneração PoUW e consolidação por participante.
- A verificação atual confirmou DOM-25 como maior ID existente e ausência de DOM-26/DEC-BCE-031 antes desta atualização.
- Decisão curatorial desta unidade: FSM/FPM justificam um domínio técnico coeso; criado DOM-26 integrado, com a sandbox como seção interna e remissões às fontes econômicas/arquiteturais existentes.
- Não foram lidas fontes brutas em `KNOWLEDGE/`; não foi criado lock/claim para fontes. Nenhum código, banco, serviço ou infraestrutura foi alterado.
- A tarefa SCP tem arquivos de missão/índice locais não publicados; READMEs corrigidos locais em `/home/ubuntu/projects/neco-fsm/` e `/home/ubuntu/projects/neco-fpm/` também aguardam publicação. Esses pipelines não fazem parte do escopo de edição desta unidade BCE.

## Requisitos e decisões classificados

### Requisitos explícitos do responsável

- Dois módulos independentes: FSM para armazenamento federado e FPM para processamento federado, mesmo que inicialmente rudimentares, utilizáveis em telefones ou computadores.
- Criar uma sandbox no equipamento do participante para uso dos módulos.
- Cada participante contribui compulsoriamente com 1% da capacidade de armazenamento e 1% da capacidade de processamento para a rede.
- O participante pode oferecer capacidade adicional voluntária, escolhendo quantidade e horários; se a rede usar esses recursos adicionais, deve haver remuneração em UMS.
- O nome atual da organização é NECO Network Ecosystem; “MeshWave” e “Meshwalker” aparecem em documentos históricos/canônicos anteriores e não devem ser silenciosamente reescritos.

### Fatos operacionais confirmados nesta frente

- Repositórios privados independentes criados: `meshwave65/fsm` e `meshwave65/fpm`; cada um tem README inicial remoto.
- Versões corrigidas dos READMEs estão locais e ainda não publicadas; esclarecem que a base de cálculo do 1% está pendente.
- No SCP, existe rascunho local `MISSION_0035` e atualização local do `MISSIONS_INDEX.md`; nenhuma publicação foi confirmada.
- A tentativa de inserir a missão no Supabase foi recusada pelo gate `mission 162 requires a validated current TR before dispatch`; não há confirmação de inserção. Não contornar o gate.

### Questões abertas

- Base de cálculo e janela de medição do 1% de armazenamento e processamento.
- Como definir capacidade elegível, consentimento, sandbox, limites de acesso e isolamento, segurança, privacidade e retirada.
- Protocolo de descoberta/alocação, execução e verificação de uso útil; medição e contabilização de UMS; regras de falha e disputa.
- Contratos, versões e requisitos de instalação em sistemas móveis/desktop; suporte a dispositivos e limites de bateria, rede e recursos.
- Interfaces FSM/FPM e relacionamento com SOFIA/SCP, identidade/DID, economia/PoUW e ambiente operacional do participante.
- Validação do TR da MISSION_0035 permanece necessária antes de qualquer despacho SCP.

## Restrições e autorizações

- Persistência na BCE e uso de referências canônicas solicitados expressamente; push GitHub é parte da finalidade de conhecimento durável, sujeito às proteções normais do repositório.
- Preservar a distinção entre conceito, requisito, proposta, código, teste e operação validada.
- Não inventar cálculo do 1%, critérios técnicos, implementação, remuneração ou permissões.
- Não editar fontes brutas, não contornar trigger Supabase e não marcar TR como validado sem confirmação humana.
- Não alterar a fila F3.3 nem criar locks sem caminho de fonte bruta explicitamente designado.

## Ponto exato de parada e próximo passo único

RCFT inicial persistido antes da curadoria temática. A auditoria documental concluiu que DOM-24 tem escopo restrito a agentes/serviços de IA e que DOM-01/20/22 são fontes canônicas das regras econômicas gerais. **DOM-26 integrado FSM/FPM foi criado** (v0.1.0), com sandbox incluída e requisitos/estado separados entre AS-IS e TO-BE.

**Próximo passo único:** verificar estado remoto atual de `meshwave65/fsm` e `meshwave65/fpm`, então atualizar/publicar os READMEs corrigidos com referência a DOM-26; antes de especificar a implementação, obter definição da base e janela de cálculo do 1% e das plataformas iniciais. A missão SCP continua bloqueada até validação humana do TR v1.0.

## Mapa de persistência BCE

- RCFT inicial: este arquivo, commit `9004654`, publicado em `main` antes de qualquer edição temática.
- DOM-26 v0.1.0: `BCE/temas/modulos-federados-fsm-fpm.md`, criado nesta unidade.
- Índice: `BCE/INDICE_CURATORIAL.md`, DOM-26 adicionado e registro lateral criado.
- Controle mestre: `BCE/CONTROLE_MESTRE.md`, atualização lateral adicionada sem alterar a fila F3.3.
- Registro de decisões: não alterado; nenhum desenho técnico foi aprovado e não foi necessário criar decisão formal de arquitetura.

## Histórico de atualização do RCFT

| Data | Alteração | Estado |
|---|---|---|
| 2026-12-19 | Criação do pacote inicial de contexto da frente FSM/FPM, antes de qualquer curadoria temática. | Commit `9004654`, publicado em `main`. |
| 2026-12-19 | Curadoria documental lateral: criado DOM-26 v0.1.0, índice e controle atualizados; fontes brutas e pipeline SCP não alterados. | Commit `df3e7f5`, publicado em `main`; verificação em `origin/main` confirmada. |
