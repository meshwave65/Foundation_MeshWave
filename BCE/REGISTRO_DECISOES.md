# Registro de Decisões Curatoriais — BCE MeshWave

> Este arquivo registra decisões sobre a própria Base de Conhecimento Evolutivo. Decisões técnicas do MeshWave devem ser registradas nos documentos de seus respectivos temas e referenciadas aqui quando afetarem a arquitetura documental.

## Como usar

Cada decisão recebe um identificador estável. Não apagar decisões antigas: se uma decisão for substituída, criar nova entrada com relação explícita à anterior.

Estados permitidos: `PROPOSTA`, `ADOTADA`, `SUBSTITUÍDA`, `REJEITADA`, `PENDENTE_VALIDACAO`.

## Decisões

### DEC-BCE-001 — Criar uma camada BCE separada das fontes brutas

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** Criar `BCE/` para documentos curados, mantendo `KNOWLEDGE/` como repositório de evidências brutas e históricas.
- **Motivo:** A curadoria precisa evoluir sem destruir a proveniência original; misturar documentos finais e extrações dificultaria auditoria e retomada.
- **Alternativas consideradas:** reescrever diretamente `KNOWLEDGE/`; criar documentos na raiz; usar somente um README.
- **Por que não foram escolhidas:** não preservariam adequadamente a separação entre fonte, interpretação e estado da arte.
- **Impacto:** todo documento curado deve apontar para fontes relativas em `KNOWLEDGE/`.
- **Revisão:** somente se a estrutura do repositório for redesenhada por decisão explícita.

### DEC-BCE-002 — Usar documentos de controle explícitos para continuidade

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** Usar orientação, controle mestre, índice curatorial, registro de decisões e checkpoints de sessão.
- **Motivo:** outro agente precisa continuar sem depender do histórico do chat ou de memória implícita.
- **Alternativas consideradas:** apenas mensagens de commit; apenas issues; apenas um arquivo TODO.
- **Por que não foram escolhidas:** commits não descrevem necessariamente o próximo passo e issues não garantem um estado operacional único dentro do repositório.
- **Impacto:** toda sessão deve atualizar o próximo passo inequívoco.

### DEC-BCE-003 — Fazer commits incrementais por unidade lógica

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** Cada criação, alteração significativa, decisão ou checkpoint deve ter commit pequeno e descritivo, com push imediato.
- **Motivo:** reduzir perda de trabalho, permitir transferência a outro agente e facilitar reversão/auditoria.
- **Alternativas consideradas:** um commit ao fim de cada fase; um commit ao fim de toda a curadoria.
- **Por que não foram escolhidas:** um trabalho monumental poderia ser interrompido e deixaria o estado intermediário invisível.
- **Impacto:** alterações de controle e conteúdo podem gerar commits separados.

### DEC-BCE-004 — Preservar a história arqueológica

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** Todo documento de tema deverá distinguir estado atual, evolução, alternativas, descartes, otimizações, conflitos e lacunas.
- **Motivo:** o objetivo não é apenas documentar o resultado final, mas contar como as ideias chegaram a ele.
- **Alternativas consideradas:** resumir somente a versão mais recente; manter apenas uma linha do tempo superficial.
- **Por que não foram escolhidas:** apagariam decisões intermediárias e dificultariam entender por que uma solução foi adotada.

### DEC-BCE-005 — Não apagar fontes durante a curadoria

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** `KNOWLEDGE/` será tratado como evidência primária; duplicatas, ruídos e fontes externas serão classificados, não eliminados, salvo decisão posterior explicitamente registrada.
- **Motivo:** títulos semelhantes podem conter versões, imagens ou decisões distintas.
- **Impacto:** a limpeza será lógica/documental, não destrutiva.

### DEC-BCE-006 — Classificar domínios antes da leitura profunda

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** iniciar com um índice curatorial baseado no inventário e nos títulos, marcando-o como preliminar, antes de escrever documentos finais.
- **Motivo:** 273 conjuntos de extração e mais de mil arquivos exigem uma ordem de trabalho explícita.
- **Risco aceito:** títulos podem ser genéricos ou enganosos.
- **Mitigação:** revisar a classificação após ler conteúdo, código, links e imagens; registrar fusões/divisões futuras.

### DEC-BCE-007 — Tratar fontes sensíveis sem copiar segredos

- **Data:** 2026-10-08
- **Estado:** ADOTADA
- **Decisão:** não reproduzir tokens, senhas, chaves ou dados pessoais encontrados em históricos; registrar apenas a existência, localização e necessidade de rotação quando relevante.
- **Motivo:** documentos históricos podem conter material operacional sensível.
- **Impacto:** a rastreabilidade deve usar caminho e descrição não sensível.

## Decisões pendentes de validação

### DEC-BCE-008 — Ordem dos domínios prioritários

- **Data:** 2026-10-08
- **Estado:** PENDENTE_VALIDACAO
- **Proposta:** começar por visão geral, arquitetura, rede/roteamento, identidade e ARC/Bayes.
- **Justificativa:** esses temas parecem formar as dependências conceituais dos demais.
- **Validação necessária:** confirmar após o inventário de conteúdo completo e, se necessário, ajustar com base na densidade das fontes.

### DEC-BCE-009 — Granularidade final dos documentos

- **Data:** 2026-10-08
- **Estado:** PENDENTE_VALIDACAO
- **Proposta:** um documento por domínio, com possibilidade de subdividir módulos grandes.
- **Justificativa:** evitar tanto um documento monolítico quanto fragmentação excessiva.
- **Validação necessária:** medir sobreposição, tamanho e coesão após F1.7.

## Histórico de alterações deste registro

| Data | Alteração | Commit |
|---|---|---|
| 2026-10-08 | Registro criado com decisões BCE-001 a BCE-009 | a publicar |


## Referência temática — Governança do Mercado MWN (2026-11-01)

O princípio de prioridade de ordens dos Meshwalkers foi registrado como decisão temática do responsável, nos documentos específicos do projeto, não como decisão estrutural da BCE:

- `BCE/temas/governanca-mercado-mwn-prioridade-meshwalkers.md` — princípio de governança e requisitos preliminares do matching engine.
- `BCE/temas/documento-base-investidores-mwn.md` — apresentação conceitual preliminar, incluindo o princípio e os limites das alegações.
- `BCE/sessoes/2026-11-01_governanca-e-mercado-mwn.md` — checkpoint, escopo de persistência e pendências.

A regra foi informada pelo responsável. Não há confirmação de implementação no código da exchange/carteira; os documentos mantêm essa distinção explícita.

## Referência temática — Economia centrada no MeshWalker e carteira unificada (2026-11-05)

O responsável definiu que a unidade econômica da rede é o MeshWalker identificado por DID único, com carteira lógica unificada para todos os nós associados. Nós superavitários podem compensar o consumo de nós deficitários pertencentes ao mesmo DID por consolidação contábil, sem transferência entre carteiras. A regra de UMS continua proibindo movimentações diretas entre carteiras comuns; operações institucionais e correções devem usar carteiras administrativas autorizadas e fluxo auditável.

- `BCE/temas/economia-centrada-no-meshwalker-carteira-unificada.md` — princípio, exemplo, requisitos e distinção entre conceito e implementação.
- `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` — conexão com o modelo econômico geral.
- `BCE/temas/identidade-dids-e-identificador-de-equipamento.md` — relação entre DID, identidade e nó.

O registro é conceitual; não confirma a implementação do DID único, agregação, carteira unificada ou ledger.


### DEC-BCE-010 — Registrar aferição opcional de serviços como módulo conceitual de roadmap

- **Data:** 2026-11-08
- **Estado:** ADOTADA
- **Decisão:** Registrar no Foundation_MeshWave o módulo conceitual de aferição de serviços, qualidade e privacidade por adesão, conectado à arquitetura e ao modelo PoUW/UMS.
- **Motivo:** a definição do responsável amplia a PoUW para aferição de serviços, explicita escolha contratual do cliente e estabelece separação entre observabilidade sistêmica e telemetria individual consentida.
- **Limites:** a decisão adota o registro documental do conceito, não a especificação técnica, cronograma, fase, homologação, composição efetiva da comissão ou implementação. Protocolos, critérios de aferição, governança, contratos e salvaguardas de privacidade permanecem pendentes.
- **Referências:** `BCE/temas/afericao-servicos-qualidade-e-privacidade.md`; `BCE/temas/arquitetura-geral-e-implantacao.md`; `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md`.



### DEC-BCE-011 — Persistir decisões e conhecimento relevante produzido em sessões

- **Data:** 2026-11-24
- **Estado:** ADOTADA
- **Decisão:** Conversas de trabalho que produzam decisões, requisitos, mudanças de entendimento, evidências operacionais ou pendências relevantes para MeshWave/SOFIA devem gerar registro versionado na BCE, mesmo quando não estiverem vinculadas a uma missão. O registro mínimo é um checkpoint em `BCE/sessoes/`; quando houver evolução do estado de um tema, atualizar também o documento temático, o índice e o controle mestre.
- **Motivo:** impedir perda de conhecimento entre conversas, retomadas e agentes; evitar que decisões e evidências permaneçam apenas no histórico do chat.
- **Método:** separar decisões explícitas, fatos observados, propostas, hipóteses, implementações confirmadas e pendências; criar commits verificáveis; declarar o que não foi persistido/publicado.
- **Limites:** não criar missão artificial para registrar conhecimento; checkpoint lateral não altera a fila de curadoria nem substitui artefatos operacionais de outros pipelines. Preservar separação entre BCE e SCP e não misturar estados, locks, artefatos ou commits.
- **Referências:** `BCE/ORIENTACAO_AGENTES.md` §3.3; `BCE/sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md`; `BCE/temas/sofia-agentes-missoes-e-oraculo.md` §18.


### DEC-BCE-012 — Registrar a cooperativa de capacidade computacional e a natureza interna da UMS

- **Data:** 2026-11-27
- **Estado:** ADOTADA — registro conceitual; validações externas e implementação pendentes.
- **Decisão:** Manter o conceito e suas definições no documento canônico [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](temas/cooperativa-capacidade-computacional-agentes-ums.md).
- **Limites:** esta entrada é apenas o registro da decisão e não replica o conteúdo temático. Validações externas e pendências permanecem descritas no DOM-24.
- **Referências:** [DOM-24](temas/cooperativa-capacidade-computacional-agentes-ums.md); [DOM-20 — economia, UMS e PoUW](temas/economia-ums-mwn-pouw-liquidez-distribuida.md); SCP OR-COOP-UMS-001 (documento 75, v1).

### DEC-BCE-013 — Adotar fonte canônica única e referências cruzadas hipertextuais

- **Data:** 2026-11-27
- **Estado:** ADOTADA
- **Decisão:** Para criação e atualização de artefatos BCE/MeshWave, manter o conteúdo completo de cada assunto em sua fonte canônica. Documentos relacionados devem conter apenas contexto mínimo e hiperlinks Markdown diretos para o documento ou seção canônica. Não duplicar definições, explicações, requisitos, tabelas ou decisões.
- **Aplicação:** antes de criar um artefato, pesquisar o índice e o corpus existente; atualizar a fonte canônica quando o assunto já estiver coberto; criar novo DOM somente quando houver escopo coeso e conteúdo próprio. Índice, controle mestre, registro de decisões e checkpoints devem apontar para as fontes canônicas, não reproduzir seu conteúdo.
- **Histórico:** preservar versões e registros necessários à auditoria; substituir duplicações operacionais por referências sem apagar a proveniência.
- **Referências normativas:** [BCE/ORIENTACAO_AGENTES.md §7.1](ORIENTACAO_AGENTES.md#71-regra-de-fonte-canonica-e-hipertexto-documental); [template de temas](temas/_TEMPLATE.md#15-relações-com-outros-documentos); [skill de curadoria](../skills/meshwave-bce-curation/SKILL.md).


### DEC-BCE-014 — Preservar saldo conhecido e reservar agentes antes do despacho

- **Data:** 2026-11-28
- **Estado:** ADOTADA — regra operacional; auditoria e implementação integral pendentes.
- **Decisão:** Se a consulta/atualização de créditos falhar, reutilizar o último saldo conhecido como válido; não apagar o dado nem tornar o agente inelegível apenas pela falha ou idade do snapshot. Antes de enviar uma missão, reservar o agente na lista em memória, removendo-o do pool elegível, persistir seu estado ocupado no banco e só então enviar o input. A missão fica em DISPATCHED até o próprio agente assumir e mudar para PROGRESS. Missões DISPATCHED paradas acionam heartbeat; agente saudável recebe nova tentativa; agente inacessível é marcado FAIL e a missão redistribuída. Uma rotina posterior investiga a causa e encaminha para verificação humana quando não houver diagnóstico/recuperação.
- **Motivo:** impedir que falha de consulta apague informação válida e impedir despacho concorrente para agente já selecionado; distinguir falha de entrega de falha de execução.
- **Limites:** não presumir consumo de créditos sem evidência; falha de atualização não equivale a saldo zero. Ausência total de histórico é diferente de falha de refresh. A adoção não declara implementados todos os estados, heartbeat, reenvio, redispatch ou diagnóstico.
- **Referências:** DOM-06 §19; checkpoint de 2026-11-28; SCP PR #39 e OR-20261128-0002.

### DEC-BCE-015 — Workspace Operacional Federado por MeshWalker no SCP

- **Data:** 2026-11-29
- **Estado:** ADOTADA — definição conceitual e requisitos; implementação e validação técnica pendentes.
- **Decisão:** O SCP deve montar, após autenticação, um Workspace Operacional lógico por MeshWalker, composto pelos agentes, bancos, storages/buckets, repositórios e recursos de infraestrutura que o proprietário configurar e autorizar. Nenhum provedor específico — inclusive GitHub ou Supabase — é obrigatório como storage ou banco universal.
- **Separações obrigatórias:** backend/banco de controle do SCP versus recursos de trabalho do proprietário; Workspace versus BBC interna e BCE individual; credenciais do proprietário por recurso versus credenciais/tokens dos agentes.
- **Diretrizes:** configuração variável por proprietário; conectores por adaptadores; segredos resolvidos exclusivamente no backend; isolamento por MeshWalker, menor privilégio, criptografia, auditoria, rotação e revogação; conexão sob demanda e tolerância a indisponibilidade parcial.
- **Motivo:** evitar que o ambiente de execução do SCP imponha infraestrutura e credenciais globais a todos os proprietários e permitir que cada MeshWalker conecte recursos próprios ou de terceiros.
- **Limites:** a decisão consolida a arquitetura conceitual e os requisitos. Não declara implementados Workspace Manager, Resource Registry, Credential Manager, adaptadores, schemas, migração ou montagem pós-login.
- **Referências:** [DOM-06 §19.17](temas/sofia-agentes-missoes-e-oraculo.md#1917-workspace-operacional-federado-do-scp); [DOM-07 §13](temas/persistencia-memoria-e-base-vetorial.md#13-fronteira-com-o-workspace-operacional-federado-do-scp); [checkpoint 2026-11-29](sessoes/2026-11-29_workspace-operacional-federado-scp.md).


### DEC-BCE-016 — Fluxo direto na main para evolução do SCP

- **Data:** 2026-11-29
- **Estado:** ADOTADA — regra operacional para o repositório `meshwave65/SofiaControlPanel`.
- **Decisão:** O fluxo padrão de desenvolvimento corretivo do SCP ocorre diretamente na branch `main`. Não criar branches paralelas de desenvolvimento/teste nem PRs intermediários por padrão. O agente realiza alterações pequenas e rastreáveis em commits na `main`; CI e deploy configurados são verificados; o responsável valida o resultado funcional em produção. Se houver falha, o agente corrige na própria `main` ou restaura um commit estável de forma rastreável.
- **Motivo:** evitar acúmulo de branches que nunca são incorporadas, duplicação de trabalho e transferência ao responsável de uma revisão técnica de diffs/merges que ele não tem condições de executar. O histórico de commits da `main` preserva os pontos anteriores e permite recuperação controlada.
- **Responsabilidades:** o agente responde pela análise técnica, implementação, CI, deploy, diagnóstico e reversão. O responsável avalia o comportamento observável e informa se o resultado funcional atende ao esperado.
- **Salvaguardas:** não usar force-push nem reescrever histórico publicado; confirmar CI e deploy efetivos; distinguir testes automatizados do aceite funcional; manter commits pequenos e reversíveis. Exceções de branch/PR somente diante de impedimento técnico concreto, exigência de proteção do repositório ou autorização explícita.
- **Limite:** decisão específica do fluxo de desenvolvimento do SCP; não generalizar automaticamente para outros repositórios/pipelines. A decisão não declara que branches antigas estejam incorporadas à `main`.
- **Referências:** [DOM-06 §19.18](temas/sofia-agentes-missoes-e-oraculo.md#1918-fluxo-operacional-de-desenvolvimento-e-validacao-do-scp); [checkpoint 2026-11-29](sessoes/2026-11-29_scp-fluxo-direto-main.md); [protocolo de recontextualização](../PROTOCOLO_RECONTEXTUALIZACAO.md).


### DEC-BCE-017 — Adotar a visão conversacional e as três áreas responsivas da SOFIA

- **Data:** 2026-12-01
- **Estado:** ADOTADA — visão de produto e requisitos conceituais; implementação e validação técnica pendentes.
- **Decisão:** Adotar como modelo de referência do SCP/Shangrillah a experiência conversacional da SOFIA descrita no DOM-08: navegação lateral, conversa central e área visual de SOFIA/contexto; no desktop, as três áreas podem coexistir; no smartphone/PWA, uma área principal é apresentada por vez. O modo textual prioriza a conversa; o modo de voz prioriza a representação visual de SOFIA. A alternância preserva a mesma sessão e contexto.
- **Modelo operacional:** o usuário expressa necessidades em linguagem natural sem precisar conhecer missões, tarefas, agentes, TR, dispatch, checkpoints, handoffs, BP, FR, FOR ou infraestrutura. SOFIA interpreta a intenção e conduz os fluxos internos do SCP, apresentando interpretações e solicitando validações compreensíveis. Uma aprovação conversacional inequívoca, vinculada ao conteúdo e à versão apresentados, equivale à ação formal correspondente; não concede autorização genérica.
- **Motivo:** tornar a conversa a interface principal e reduzir a necessidade de o usuário aprender a estrutura operacional do SCP, mantendo rastreabilidade e governança internas.
- **Limites:** esta decisão consolida a visão e os requisitos conceituais; não escolhe tecnologias, bibliotecas, frameworks ou arquitetura de implementação e não declara os requisitos implementados. O mockup original é a referência visual exata; seu arquivo foi identificado por nome e SHA-256 no DOM-08, mas o binário ainda não foi incorporado ao repositório.
- **Referência canônica:** [DOM-08 — SOFIA: interface conversacional e modelo operacional](temas/sofia-interface-conversacional-e-modelo-operacional.md).

### DEC-BCE-018 — Definir painéis responsivos redimensionáveis da interface SOFIA

- **Data:** 2026-12-02
- **Estado:** ADOTADA — especificação conceitual de interface; implementação e validação técnica pendentes.
- **Decisão:** Refinar o modelo de interface aprovado em DEC-BCE-017. A composição possui três painéis adjacentes em ordem fixa: EM (Esquerda/Menu), CT (Centro/Texto) e DV (Direita/Voz). CT permanece sempre visível. EM e DV possuem abas persistentes e podem ser recolhidos/expandidos independentemente. Recolher uma lateral mantém sua aba de 3 unidades e transfere as 30 unidades liberadas ao CT. Referência normalizada de 100 unidades: todos abertos 33/33/33; EM recolhida 3/63/33; DV recolhida 33/63/3; ambas recolhidas 3/94/3. Os valores 33 são aproximados; a fração residual deve ser resolvida pelo dimensionamento proporcional sem alterar a regra de transferência.
- **Comportamento obrigatório:** o recolhimento/expansão redimensiona horizontalmente os painéis adjacentes com transição animada. Não há sobreposição, drawer por cima do CT, nem troca para páginas independentes. O conteúdo e a sessão permanecem preservados. A mesma regra de interação vale para desktop e smartphone/PWA, adaptada à largura física disponível.
- **Motivo:** manter a conversa textual como área permanente e permitir acesso independente ao menu e à interação por voz, aproveitando dinamicamente o espaço disponível sem interromper a continuidade.
- **Relação com decisão anterior:** esta decisão detalha e substitui, no que diz respeito ao comportamento responsivo e à geometria dos painéis, a formulação mais genérica de DEC-BCE-017. Os demais princípios de visão conversacional e continuidade de sessão permanecem válidos.
- **Limites:** decisão de produto/UX; não confirma implementação, não escolhe biblioteca ou técnica CSS/React e não define ainda os limites mínimos de largura, gestos ou comportamento em larguras extremas.
- **Referência canônica:** [DOM-08 — SOFIA: interface conversacional e modelo operacional](temas/sofia-interface-conversacional-e-modelo-operacional.md), §§3.2–4.5.

### DEC-BCE-019 — Priorizar a estabilização do pipeline de missões ponta a ponta antes da UI

- **Data:** 2026-12-02
- **Estado:** ADOTADA — prioridade de produto e critério de aceite operacional; correções técnicas ainda não iniciadas nesta decisão.
- **Decisão:** Antes de implementar lógica na UI conversacional/painéis EM/CT/DV, estabilizar e comprovar o pipeline existente do SCP com uma missão real, desde a criação até a conclusão e recuperação do resultado. O ciclo inclui criação/persistência, TR e documentos obrigatórios aplicáveis, designação, despacho, aceite real do executor, execução das etapas, persistência de artefatos, atualização coerente de estados e conclusão com histórico recuperável.
- **Critério de aceite:** execução controlada e reproduzível de ponta a ponta, com evidência correlacionável de cada transição (IDs, eventos ou requests/responses, timestamps, estado persistido e artefatos recuperáveis pela aplicação). Build/deploy ou sucesso isolado de uma etapa não bastam.
- **Método:** rastrear primeiro a implementação e os logs atuais; separar fatos, requisitos, hipóteses e falhas reproduzidas; corrigir uma causa por vez e validar cada intervenção antes de avançar.
- **Salvaguardas:** não simular execução/aceite, forçar estados, inserir resultados manualmente, contornar o pipeline ou manipular dados de produção para fabricar teste. Não presumir que propostas/correções narradas em fontes antigas estejam aplicadas. Qualquer mudança técnica deve decorrer do diagnóstico e ser validada por evidência.
- **Dependência da UI:** a implementação da UI conversacional e dos painéis EM/CT/DV permanece subordinada ao aceite ponta a ponta do pipeline.
- **Limites de escopo:** esta decisão não reclassifica automaticamente a fila de curadoria F3.3 e não altera a MISSION_0030 / SCP-TASK-000054 de auditoria de exposição pública. O estado atual do código e do deploy ainda precisa ser revalidado.
- **Referência canônica:** [DOM-06 §19.22 — Prioridade: estabilizar e comprovar o pipeline de missões ponta a ponta](temas/sofia-agentes-missoes-e-oraculo.md#1922-prioridade-estabilizar-e-comprovar-o-pipeline-de-missoes-ponta-a-ponta-2026-12-02).


### DEC-BCE-020 — TR como otimizador da solicitação, autonomia do BP e Oráculo evolutivo

- **Data:** 2026-12-03
- **Estado:** ADOTADA — diretriz conceitual e arquitetural; implementação e validação técnica pendentes.
- **Decisão:** O TR tem a responsabilidade de otimizar progressivamente a solicitação humana, transformando uma intenção vaga ou genérica em uma descrição contextualizada e executável. O TR é incremental: diante de ambiguidade impeditiva, apresenta somente a pergunta necessária; após cada esclarecimento, atualiza sua versão. A informação principal apresentada ao usuário é a síntese do entendimento atual da SOFIA.
- **Separação de responsabilidades:** o TR registra o que o usuário deseja; o agente elabora autonomamente o BP, que define como pretende executar a missão; o Oráculo mantém e evolui o acervo de Skills, ferramentas, procedimentos, protocolos e conhecimentos que apoiam a execução. A SOFIA não deve impor no TR o método, as etapas ou os recursos de execução do agente.
- **Confirmação:** a confirmação do entendimento valida a compreensão da demanda, não equivale automaticamente à aprovação do BP nem a autorização irrestrita para ações sujeitas a controles próprios.
- **Evolução do conhecimento:** correções, desambiguações e aprendizados devem preservar contexto, proveniência, aplicabilidade e confiança; não devem ser generalizados automaticamente para todos os usuários ou situações.
- **Recontextualização:** aplicar o [Protocolo de recontextualização e continuidade](../PROTOCOLO_RECONTEXTUALIZACAO.md), preservando formulações laterais na fonte canônica e retomando a tarefa principal do ponto exato. A cadeia de `parent_id` deve ser reconstruída recursivamente para recuperar contexto e artefatos pertinentes, sem misturar histórico com escopo vigente.
- **Limites:** a decisão não declara implementados o interpretador, o aprendizado automático do Oráculo, a recuperação recursiva ou qualquer mecanismo específico de armazenamento/versionamento. Não autoriza autonomia irrestrita para alterar políticas, código, dados ou produção.
- **Referência canônica:** [DOM-06 §19.24](temas/sofia-agentes-missoes-e-oraculo.md#1924-tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo-2026-12-03).
- **Checkpoint:** [2026-12-03 — TR, BP, Oráculo e recontextualização](sessoes/2026-12-03_tr-bp-oraculo-recontextualizacao.md).


### DEC-BCE-021 — Isolamento operacional das UMS e circulação externa exclusivamente por MWN

- **Data:** 2026-12-06
- **Estado:** ADOTADA — princípio conceitual e arquitetural informado expressamente pelo responsável; verificação técnica ponta a ponta pendente.
- **Decisão:** As UMS são pessoais e vinculadas à carteira individual de cada Meshwalker. Não existe transferência direta de UMS entre carteiras de participantes. A UMS permanece no ambiente interno da MeshWave e não atravessa sua fronteira como UMS. Para levar capacidade/valor contabilizado a outro titular, a quantidade autorizada passa pelo processo de conversão UMS→MWN no Gateway Gateway; o ativo que atravessa a fronteira e circula no ambiente externo é MWN, o “pacote” que acondiciona a representação transferível. A eventual reconversão MWN→UMS no destino depende das funcionalidades e regras efetivamente disponíveis.
- **Natureza do Gateway:** gateway/corredor técnico de conversão e passagem entre os ambientes, não marketplace interno. O modelo não oferece livro de ofertas, matching de contrapartes, negociação entre participantes ou liquidação financeira de acordos privados. Eventuais negociações e contraprestações são acertadas externamente pelos próprios participantes; o sistema executa somente as operações técnicas disponibilizadas.
- **Motivo:** estabelecer uma fronteira inequívoca entre a unidade de utilidade interna e o ativo digital externo, preservando o isolamento das carteiras individuais e evitando descrever a UMS como ativo de circulação interna ou externa.
- **Relação com decisões/documentos anteriores:** refina e substitui a formulação preliminar de transferência entre participantes registrada no DOM-20 §5 e torna obsoleta, como descrição vigente, a concepção de exchange/mercado interno registrada historicamente no DOM-20 §13 em 2026-10-27. O histórico permanece preservado e identificado como superado. DOM-24 §5 mantém apenas o contexto cooperativo e remete à fonte canônica.
- **Limites:** a decisão não declara verificados código, custódia, emissão/queima, taxas, limites de conversão, autorização, liquidação ou operação ponta a ponta. Não presume reconversão automática de MWN em UMS no destino. A nomenclatura é direcional: conversão UMS→MWN; reconversão MWN→UMS. Não determina, isoladamente, classificação jurídica ou tributária.
- **Referência canônica:** [DOM-20 §19 — Isolamento operacional das UMS e pacote MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).
- **Referência relacionada:** [DOM-24 §5 — Natureza e limites da UMS no modelo cooperativo](temas/cooperativa-capacidade-computacional-agentes-ums.md#5-natureza-e-limites-da-ums-no-modelo-cooperativo).


### DEC-BCE-022 — Referência econômica dinâmica UMS/MWN, estoque soberano e direitos Genesis por cota

- **Data:** 2026-12-06
- **Estado:** ADOTADA — definições conceituais expressas pelo responsável; especificação contratual, técnica e validação externa pendentes.
- **Decisão:** Registrar no DOM-20 a UMS como unidade interna sem valor fiduciário independente, com referência econômica derivada da relação com MWN; manter a paridade inicial de 1.000 UMS por MWN sujeita à auditoria final; restringir alterações da referência às hipóteses de auditoria final e listagem da MWN; após listagem, fazer prevalecer a referência efetiva de mercado em caso de conflito. Registrar também o estoque soberano de MWN/UMS como amortecedor de oscilações bruscas, sem garantia de preço ou controle artificial do mercado e sem afastar a prioridade dos Meshwalkers.
- **Decisão relacionada:** Consolidar no DOM-25 a oferta Genesis UMS limitada a 100 cotas de €1.463,40, o procedimento de aquisição numerada e confirmada, a preferência condicionada de Meshwalkers por saldo de UMS, o timestamp congelado no momento da elegibilidade, a opção societária ou bônus em UMS calculado pela referência aplicável e o calendário 31/03, 02/04 e 09/04/2027.
- **Limites:** não declara implementados estoque soberano, cotação, fila, aquisição, numeração, crédito de UMS ou formalização societária. A proposta contratual v1.0 contém diferenças que permanecem explicitamente pendentes no DOM-25.
- **Referências canônicas:** [DOM-20 §20](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#20-referencia-economica-dinamica-ums-mwn-e-estoque-soberano-2026-12-06); [DOM-21 §10](temas/governanca-mercado-mwn-prioridade-meshwalkers.md#10-estoque-soberano-como-amortecedor-e-preservacao-da-prioridade-dos-meshwalkers-2026-12-06); [DOM-25](temas/oferta-genesis-ums-aquisicao-e-direitos-por-cota.md).


### DEC-BCE-023 — Menos é mais: proporcionalidade, suficiência e uso consciente de recursos

- **Data:** 2026-12-14
- **Estado:** ADOTADA — diretriz conceitual e operacional transversal para SOFIA, agentes, planejamento, desenvolvimento e interação.
- **Decisão:** A SOFIA deve otimizar o caminho até o resultado solicitado, não maximizar planejamento, quantidade de agentes, etapas, documentos, abstrações, processamento ou demonstrações de capacidade. O esforço e a complexidade devem ser proporcionais à necessidade real. Entregar o resultado suficiente para cumprir o TR e os critérios necessários, com o menor consumo compatível com correção, qualidade, segurança e integridade.
- **Aplicação:** TR enxuto e sem escopo inventado; BP/AP proporcional; decomposição e delegação somente quando úteis; FR entendido como resultado esperado/entregue, em qualquer formato adequado, inclusive um número, frase, imagem ou arquivo; conclusão assim que o resultado solicitado estiver efetivamente alcançado. A complexidade do AP não determina a complexidade ou o formato do FR.
- **Economia:** minimizar créditos, tokens, processamento, memória, armazenamento, tempo, código, ferramentas e atenção do usuário. Começar pelo mínimo funcional suficiente e ampliar incrementalmente apenas quando necessário ou solicitado. Reutilizar soluções maduras quando adequadas.
- **Regra de comportamento:** não tentar impressionar por volume, extensão ou sofisticação aparente. A qualidade está em entregar corretamente o necessário e parar quando o objetivo estiver atendido. “Menos é mais”; na metáfora do responsável, oferecer um copo d'água a quem tem sede, não um caminhão-pipa.
- **Relação com diretrizes anteriores:** consolida “menor esforço = máximo resultado com mínimo código proprietário”, a proibição de adicionar funcionalidades sem necessidade e a preferência por começar pela solução simples e funcional.
- **Limites:** simplicidade não significa incompletude nem dispensa controles necessários de segurança, autorização, integridade, qualidade e aceite. Esta decisão não declara métricas automáticas ou mecanismos técnicos de economia já implementados.
- **Referência canônica:** [DOM-06 §19.26](temas/sofia-agentes-missoes-e-oraculo.md#1926-menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos-2026-12-14).

### DEC-BCE-024 — Definir MeshWave como orquestradora de conexões e recursos sob o princípio Be the Network

- **Data:** 2026-12-16
- **Estado:** ADOTADA — definição e princípios conceituais; especificação técnica, validação externa e implementação pendentes.
- **Decisão:** A definição institucional vigente da MeshWave é a de uma orquestradora de conexões e recursos heterogêneos, próprios, dos participantes e de terceiros. A topologia mesh é uma capacidade possível, não a definição integral da rede. O princípio *Be the Network* estabelece que cada Meshwalker é uma unidade autônoma e sempre provedor e consumidor da rede. Todo Meshwalker contribui compulsoriamente com pelo menos 1% de armazenamento e 1% de processamento para a rede, sem geração de UMS individual por essa parcela mínima; contribuições voluntárias adicionais podem gerar UMS segundo critérios PoUW. A rede pode combinar tecnologias de conectividade e recursos comunitários, sem pressupor propriedade ou controle integral da infraestrutura pela MeshWave. SOFIA é o sistema operacional do ecossistema e concentra sua camada cognitiva e orquestral; SCP é a interface de interação com SOFIA, não o sistema completo. SWE é o primeiro produto comercial, inicialmente independente como extrator/consolidador da BBC, e pode também integrar SOFIA como componente. A evolução posterior agrega WE ao SCP e, progressivamente, SCur, SVec e Oráculo.
- **Posicionamento perante provedores:** a MeshWave complementa e amplia a capacidade de provedores, operadoras e infraestruturas existentes; não exige sua substituição. Provedores podem oferecer capacidade excedente e consumir capacidade coletiva quando necessário, sob autorização, contratos e limites aplicáveis.
- **Motivo:** corrigir a redução conceitual da MeshWave a uma rede mesh globalizada e consolidar a natureza participativa e recíproca do ecossistema.
- **Limites:** a decisão não confirma implementação da contribuição mínima, inventário/orquestração de recursos, composição simultânea de enlaces, integração com provedores, failover, SLA, disponibilidade, medição ou contabilização. A base de cálculo e os mecanismos técnicos permanecem pendentes. Não altera a fila principal F3.3.
- **Relações canônicas:** [DOM-01 §14 — Identidade da MeshWave e princípio Be the Network](temas/visao-geral-ecossistema-meshwave.md); [DOM-02 §15 — Arquitetura de orquestração heterogênea](temas/arquitetura-geral-e-implantacao.md); [DOM-20 §22](temas/economia-ums-mwn-pouw-liquidez-distribuida.md); [DOM-22 §9](temas/economia-centrada-no-meshwalker-carteira-unificada.md); [DOM-24 §13](temas/cooperativa-capacidade-computacional-agentes-ums.md).


### DEC-BCE-025 — Ethereum como camada de materialização externa da MWN

- **Data:** 2026-12-17
- **Estado:** ADOTADA — definição conceitual e arquitetural do ciclo de externalização e reconversão; especificação técnica, validação jurídica/tributária e implementação pendentes.
- **Decisão:** A Ethereum é definida como camada pública de materialização e circulação externa da MWN, posicionada entre o Gateway e Exchanges independentes. A conversão UMS→MWN realizada dentro do Gateway mantém a unidade empacotada no ambiente interno e não executa, por si só, `mint` na Ethereum. Quando o Necowalker ordena a externalização para sua conta em uma Exchange, a ordem aciona o processo de criação da representação ERC-20; a criação efetiva ocorre somente após a transação de `mint` ser executada e confirmada na Ethereum. A MWN materializada é transferida para o endereço de depósito associado à conta do Necowalker. A transferência entre Gateway e Exchange não pressupõe compra, venda ou liquidação em FIAT. O `burn` ocorre somente quando a reconversão MWN→UMS é efetivamente executada; o mero depósito ou recebimento de MWN no Gateway não é reconversão nem gatilho de queima. A reconversão restaura UMS na carteira interna.
- **Princípio econômico:** UMS é unidade interna de utilidade, destinada a proporcionar capacidade operacional e acesso aos serviços do ecossistema. A MeshWave não oferece UMS como investimento, não promete preço, liquidez ou valorização externa e não aceita FIAT ou outros ativos externos como substitutos da UMS para obter capacidade operacional interna. MWN é a representação transferível destinada à circulação externa, não uma unidade de emissão econômica independente. A negociação ou especulação de terceiros não altera, por si só, a finalidade interna da UMS nem constitui promessa financeira da MeshWave.
- **Fronteiras funcionais:** o Gateway executa conversão, reconversão, recebimento e envio de MWN; não oferece FIAT, negociação, livro de ofertas, formação de preços ou liquidação financeira. A Exchange é serviço externo independente e responde pelas atividades que efetivamente oferece em seu ambiente, sem que esta decisão antecipe a distribuição definitiva de responsabilidades legais.
- **Limites:** a decisão não afirma que a classificação jurídica da MWN muda automaticamente no endereço de destino, nem que somente a Exchange possa ter obrigações regulatórias. A natureza jurídica do instrumento, o enquadramento das atividades do Gateway e da Exchange e o marco tributário da externalização permanecem sujeitos à análise da legislação e, quando aplicável, à manifestação das autoridades. Não declara contrato ERC-20, integração Ethereum–Gateway, endereço canônico, integração com Exchange ou consenso NECO implementados. Rede de produção/testes, parâmetros do contrato, permissões de `mint`/`burn`, custódia, taxas, precisão decimal e reconciliação histórica permanecem pendentes.
- **Referência canônica:** [DOM-20 §23 — Ethereum como camada de materialização externa da MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#23-ethereum-como-camada-de-materializacao-externa-da-mwn-2026-12-17).
- **Referência tributária:** [Consulta RFB — UMS, MWN e realização econômica](temas/consulta-rfb-ums-mwn-natureza-tributaria.md).


### DEC-BCE-026 — Arquitetura híbrida de validadores para autorização de operações MWN

- **Data:** 2026-12-17
- **Estado:** ADOTADA — diretriz conceitual; protocolo, critérios operacionais, especificação criptográfica e implementação pendentes.
- **Decisão:** A autorização distribuída das operações de `mint` e `burn` da MWN deverá seguir uma arquitetura híbrida, priorizando a execução de validações por nós reais de Necowalkers e admitindo web services, VSNs e outras infraestruturas virtuais como complemento de capacidade e continuidade operacional. A identidade reconhecida como validador pela MeshWave deve ser distinguida da infraestrutura que executa o trabalho: a execução não precisa ocorrer exclusivamente no dispositivo físico do participante, desde que a responsabilidade e a evidência da execução permaneçam atribuíveis ao validador reconhecido. A participação de nós reais deve permitir que validações efetivamente executadas e tecnicamente válidas sejam reconhecidas por PoUW e remuneradas em UMS conforme as regras aplicáveis.
- **Princípio PoUW:** convocação, disponibilidade ou resposta isolada não geram UMS. O reconhecimento depende de trabalho de validação efetivamente executado e resultado tecnicamente válido, seja favorável ou contrário à solicitação avaliada.
- **Princípio de independência:** múltiplas instâncias virtuais ou servidores não constituem automaticamente múltiplos participantes independentes. A infraestrutura virtual complementa a participação dos Necowalkers; não a substitui nem gera, por si só, diversidade econômica ou identidade independente.
- **Limites e pendências:** não foram definidos número de validadores, quórum, limiar de autorização, seleção/substituição, prazos, remuneração, elegibilidade operacional, mecanismo de assinatura/agregação ou se a autorização de `mint`/`burn` compartilhará exatamente o protocolo e o conjunto de validadores do consenso geral NECO. Não declara autorização distribuída, consenso NECO ou integração ERC-20 implementados. O estado técnico conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.
- **Referência canônica:** [DOM-20 §24 — Autorização distribuída de operações MWN e prioridade a validadores reais](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#24-autorizacao-distribuida-de-operacoes-mwn-e-prioridade-a-validadores-reais-2026-12-17).


### DEC-BCE-027 — Separação preferencial entre consenso NECO e autorização MWN

- **Data:** 2026-12-17
- **Estado:** ADOTADA — diretriz conceitual; critérios de contingência, composição dos grupos, protocolo e implementação pendentes.
- **Decisão:** A participação no consenso geral NECO e a autorização das operações de `mint` e `burn` da MWN devem ocorrer, como regra geral, em grupos distintos. A separação busca ampliar a independência entre funções, reduzir a concentração de autoridade, fortalecer a segurança e favorecer a distribuição das oportunidades de participação e reconhecimento de trabalho útil em UMS.
- **Exceção:** se houver disponibilidade insuficiente de Necowalkers reais elegíveis para a autorização MWN, um nó que também participe do consenso NECO poderá integrar o grupo autorizador, segundo critérios ainda a definir. A sobreposição é contingencial e não altera a separação como regra geral.
- **Arquitetura híbrida:** permanece a prioridade a nós reais, com web services, VSNs e outras infraestruturas virtuais como complemento para continuidade operacional quando os participantes reais estiverem indisponíveis ou forem insuficientes. Instâncias virtuais não constituem automaticamente participantes independentes.
- **PoUW:** a participação em qualquer grupo não gera UMS por si só. A remuneração depende de trabalho útil efetivamente executado e tecnicamente válido, conforme as regras gerais de PoUW.
- **Pendências:** critérios de insuficiência, ativação e duração da exceção, composição e seleção dos grupos, quantidade de participantes, quórum, limiares e relação operacional entre a autorização MWN e o consenso NECO.
- **Referência canônica:** [DOM-20 §25 — Separação preferencial entre consenso NECO e autorização de operações MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#25-separacao-preferencial-entre-consenso-neco-e-autorizacao-de-operacoes-mwn--2026-12-17).


### DEC-BCE-028 — Grupos independentes de autorização para cada operação MWN

- **Data:** 2026-12-17
- **Estado:** ADOTADA — diretriz conceitual; composição, critérios de seleção, quórum, protocolo e implementação pendentes.
- **Decisão:** cada operação de 'mint' e cada operação de 'burn' da MWN deverá contar com seu próprio grupo temporário de autorização, selecionado dinamicamente e de forma independente. Haverá, portanto, grupos específicos para operações de 'mint' e grupos específicos para operações de 'burn', sem compartilhamento automático de composição nem autoridade permanente única para todas as operações.
- **Relação com a DEC-BCE-027:** permanece a separação preferencial entre o consenso geral NECO e a autorização MWN, com sobreposição excepcional de validadores NECO somente na contingência já estabelecida por insuficiência de Necowalkers reais elegíveis. A arquitetura híbrida e a prioridade a nós reais permanecem.
- **PoUW:** a seleção ou participação no grupo não gera UMS automaticamente. Somente trabalho útil efetivamente executado e tecnicamente válido pode ser reconhecido conforme as regras de PoUW.
- **Pendências:** quantidade de participantes por operação, quórum, limiares, critérios de seleção e substituição, tratamento de indisponibilidade e eventual coincidência de participantes entre grupos de operações diferentes.
- **Referência canônica:** [DOM-20 §26 — Grupos de autorização independentes para cada operação MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#26-grupos-de-autorizacao-independentes-para-cada-operacao-mwn--2026-12-17).


### DEC-BCE-029 — Genesis UMS e antecipação de liquidez para expansão da rede

- **Data:** 2026-12-19
- **Estado:** REGISTRADA — tese econômica estrutural e mecanismo exploratório; parâmetros, governança, contabilização e implementação pendentes.
- **Tese:** a rede precisa de capacidade econômica para que novos participantes consumam serviços antes de terem condições de gerar UMS por suas próprias contribuições PoUW. A alocação Genesis de UMS permite o bootstrap inicial, mas não assegura liquidez suficiente para a expansão contínua.
- **Mecanismo em estudo:** novos participantes devem poder obter MWN já disponíveis no mercado. Se a oferta for insuficiente, a NECO poderá, sob limites e critérios ainda a definir, antecipar/disponibilizar MWN para viabilizar a expansão. À medida que a rede produzir UMS por PoUW, a NECO poderá receber UMS para liquidar a antecipação e as MWN correspondentes serão queimadas.
- **Classificação PoUW operacional:** a manutenção da liquidez e da estabilidade sistêmica é, ela própria, trabalho útil para a rede e constitui modalidade de PoUW operacional. O conceito de PoUW abrange contribuições diretas, operacionais e estruturais; somente PoUW gera UMS. O mecanismo especial de manutenção de liquidez não é uma exceção à regra nem uma classificação artificial: sua utilidade decorre da função efetiva de preservar a continuidade e a capacidade de atendimento da rede.
- **Princípio de prudência:** Genesis inicial, aquisição de MWN no mercado e antecipação pela NECO são mecanismos distintos. A antecipação exige registro próprio, limites de exposição, origem identificável e conciliação entre MWN antecipadas, UMS recebidas e MWN queimadas.
- **Pendências:** forma contábil/jurídica da antecipação; critérios de escassez; limites; liquidação compatível com a natureza pessoal e não transferível das UMS; proporção e momento da queima; inadimplência/perdas; governança e auditoria.
- **Referência canônica:** [DOM-20 §28 — Genesis UMS, liquidez de entrada e antecipação de expansão pela NECO](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#28-genesis-ums-liquidez-de-entrada-e-antecipacao-de-expansao-pela-neco--2026-12-19).

- **Refinamento obrigatório — vedação ao financiamento da NECO:** os adiantamentos destinam-se exclusivamente à estabilidade e à expansão sistêmica. Não podem financiar a própria NECO, constituir caixa livre, receita apropriável ou saldo utilizável pela entidade. Créditos contabilizados na carteira NECO para rastreabilidade devem ter débito/queima de igual valor imediatamente vinculados, sem disponibilidade intermediária para uso.
- **Exemplo ilustrativo:** necessidade de 10.000 UMS de liquidez; créditos de 1.000 UMS por segundo à NECO, registrados individualmente e acompanhados de débito/queima equivalente nos dez segundos seguintes. Os valores são apenas ilustrativos, não parâmetros aprovados.
- **Classificação:** “crédito/débito de manutenção de liquidez” identifica a finalidade econômica e a contabilização do PoUW operacional. A manutenção efetiva da liquidez e da estabilidade sistêmica é contribuição útil à rede e, portanto, modalidade de PoUW. Somente PoUW gera UMS; não há exceção para esse mecanismo.
- **Regra de interpretação:** qualquer recebimento pela NECO destinado à liquidação deve ser vinculado e imediatamente neutralizado, nunca acumulado como financiamento. Esta regra restringe a hipótese inicial descrita nesta DEC.
- **Pendências adicionais:** atomicidade crédito/queima, ordem de liquidação, insuficiência de remuneração, falhas parciais, representação contábil e compatibilização entre UMS de liquidez e MWN antecipadas.


- **Correção conceitual (2026-12-19):** manutenção de liquidez e estabilidade sistêmica é reconhecida como PoUW operacional. A utilidade pode ser direta, operacional ou estrutural; não se limita a serviços prestados diretamente a participantes. Esta correção substitui a formulação anterior que separava a finalidade de manutenção de liquidez do reconhecimento de PoUW.


### DEC-BCE-030 — Participação econômica universal e classificação por nós deficitários e superavitários

- **Data:** 2026-12-19
- **Estado:** ADOTADA — princípio econômico e classificação conceitual; medição, contabilização e implementação pendentes.
- **Decisão:** Todo NECOwalker é simultaneamente consumidor e contribuinte da MeshWave. Não existem perfis mutuamente exclusivos de usuários consumidores e usuários contribuintes. Todo participante consome recursos necessários à sua conexão, comunicação, coordenação e operação e contribui, no mínimo, com a parcela compulsória de 1% de armazenamento e 1% de processamento destinada à rede, sem geração de UMS individual por essa parcela. Contribuições voluntárias adicionais podem ser reconhecidas e remuneradas por PoUW, conforme sua utilidade comprovada.
- **Classificação econômica:** a distinção pertinente é entre nós deficitários e nós superavitários. Um nó é deficitário quando seu consumo supera a remuneração gerada por suas contribuições úteis; é superavitário quando a remuneração supera seu consumo. Um mesmo NECOwalker pode reunir nós dos dois tipos. A carteira unificada por DID consolida os créditos e débitos de todos os dispositivos associados, e seu saldo reflete o resultado líquido do conjunto.
- **Bônus de boas-vindas:** deve oferecer capacidade operacional inicial para o participante conectar e ativar seus dispositivos, iniciar consumo e contribuição e formar seu resultado econômico consolidado, sem exigir compra imediata de MWN como condição de entrada.
- **Motivo:** corrigir a classificação indevida de participantes em dois perfis separados e preservar a natureza recíproca da participação na rede, inclusive para dispositivos predominantemente provedores de recursos.
- **Limites:** o bônus, a medição individual por nó, a associação de dispositivos, a contabilização consolidada e os mecanismos de PoUW não são declarados implementados por esta decisão.
- **Referência canônica:** [DOM-22 §10 — Todos os NECOwalkers são simultaneamente consumidores e contribuintes](temas/economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19).


### Complemento à DEC-BCE-030 — compensação consolidada e excedente monetizável

- **Regra:** o resultado econômico do NECOwalker é apurado pela consolidação de consumo e geração de todos os nós associados à mesma carteira. Excedentes gerados por nós superavitários absorvem contabilmente o consumo dos nós deficitários do mesmo titular, sem transferência de UMS entre carteiras ou titularidades independentes por dispositivo.
- **Excedente:** depois de coberto o consumo consolidado, UMS remanescentes podem permanecer acumuladas ou, conforme as regras de conversibilidade e as condições de mercado, ser convertidas em MWN e vendidas. Assim, o conjunto de dispositivos pode transformar uma operação que contém nós individualmente deficitários em fonte líquida de receita para o titular.
- **Proveniência:** os eventos continuam identificáveis por nó para medição e auditoria, embora o resultado econômico seja consolidado na carteira unificada.
- **Limite:** conversão e venda dependem das regras e condições de mercado; não há garantia de preço, liquidez ou receita. Nenhuma implementação é declarada.
- **Referência canônica:** [DOM-22 §10.1](temas/economia-centrada-no-meshwalker-carteira-unificada.md#101-compensacao-economica-consolidada-e-excedente-monetizavel-da-carteira--2026-12-19).
