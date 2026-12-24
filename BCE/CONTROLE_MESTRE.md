# BCE MeshWave — Controle Mestre de Continuidade

> **Documento operacional.** Atualizar este arquivo em todo checkpoint relevante e fazer commit imediatamente. Um agente que retome a tarefa deve conseguir continuar sem ler o histórico do chat.

## Estado atual

| Campo | Valor |
|---|---|
| Status global | `EM_ANDAMENTO — FASE 3: Curadoria profunda` |
| Prioridade de produto/execução 2026-12-02 | Estabilizar e comprovar o pipeline do SCP com uma missão real ponta a ponta antes de implementar lógica na UI SOFIA. Primeiro auditar fluxo, contratos, eventos, persistência e logs atuais; corrigir uma causa por vez, sem simular estados ou contornar o processo. Critério e salvaguardas: DOM-06 §19.22 / DEC-BCE-019. Isto não altera a fila de curadoria F3.3 nem o escopo de MISSION_0030. |
| Auditoria read-only do pipeline 2026-12-02 | Primeira leitura de `main` em SofiaControlPanel; DOM-06 §19.23 / checkpoint `2026-12-02_auditoria-estatica-inicial-pipeline-scp.md`. Confirmado no código: claim transacional muda STAGED→PROGRESS antes do POST Manus e da persistência do `manusTaskId`; testes examinados usam mocks. Próximo passo é reconciliar trigger Supabase e logs Render para uma tentativa identificável. Nenhum código/banco/serviço alterado. |
| Atualização lateral 2026-12-19 — FSM/FPM e SCP | DOM-26 permanece conceito v0.1.0; READMEs publicados (FSM `1444db3`, FPM `98c4b2d`); MISSION_0035, HANDOFF e OR `OR-20261219-0001` publicados em SCP `33f8397`, status documental STAGED / OR SUBMITTED-PENDING. Nenhum registro `sofia.tasks` ou dispatch confirmado; TR v1.0 aguarda validação humana. F3.3 inalterada. |
| Atualização lateral 2026-12-19 — validação TR FSM/FPM | Operador validou TR v1.0 em `2026-12-19T18:55:34-03:00` e autorizou início limitado a protótipos sintéticos não produtivos. Consultas read-only não localizaram raiz/documento MISSION_0035 no Supabase (maior ID observado 161); nenhuma escrita, tarefa filha, atribuição ou dispatch. Skill de despacho permanece DRAFT; F3.3 inalterada. RCFT 1.03 e checkpoint `BCE/sessoes/2026-12-19_validacao-tr-fsm-fpm.md`. |
| Atualização anterior | 2026-12-18 — atualização lateral exploratória MWN/Gateway: DOM-20 §27 registra hipóteses sobre pool reutilizável de identificadores internos, liberação na externalização, reatribuição no retorno, histórico separado e possível conciliação de movimentações públicas. RCFT criado antes da atualização; nenhuma decisão formal ou implementação aprovada. Tarefa principal do simulador preservada. |
| Atualização anterior | 2026-12-16 — atualização lateral MeshWave/SOFIA: DOM-01 v0.3.8 / DOM-02 v0.1.5 definem a orquestração heterogênea e Be the Network; DOM-20 §22 / DOM-22 §9 registram contribuição mínima e Meshwalker provedor-consumidor; DOM-24 §13 delimita agentes; DOM-06 v0.3.27 define SOFIA como sistema operacional e DOM-08 v0.2.1 SCP como interface; DEC-BCE-024, índice e checkpoint atualizados. Fila principal F3.3 e pipeline operacional SCP não alterados. |
| Atualização lateral 2026-12-09 — SOFIA | DOM-06 v0.3.25 §19.25: proposta de capacidade coletiva distribuída; inventário de capacidades e provedores; separação entre delegação de missão e delegação de operação; avaliação de especialização por evidências; OR/FOR próprios dos provedores e do agente responsável; feedback contextual do operador; ciclo de aprimoramento orientado pelo Oráculo/BCE. Checkpoint `BCE/sessoes/2026-12-09_orquestracao-federada-capacidades-evolucao.md`; índice atualizado. Classificado como proposta, não implementação. Nenhuma alteração no SCP, banco, despacho, permissões ou produção; prioridade da tarefa SCP e fila F3.3 preservadas. |
| Atualização lateral 2026-11-08 | DOM-23 — módulo conceitual de aferição opcional de serviços, qualidade e privacidade por adesão documentado e indexado; integração ao roadmap e PoUW/UMS; nenhuma fonte bruta aberta e fila F3.3 preservada. Checkpoint `BCE/sessoes/2026-11-08_dom23-afericao-servicos.md`. |
| Atualização lateral 2026-12-01 | Modelo operacional SOFIA: Worker generalista assume Persona por missão e carrega Skills/ferramentas contextuais; agentes como abstração de visualização; ciclo OR/FOR/Oráculo. DOM-06 §19.21, DOM-02 v0.1.4, índice e checkpoint `BCE/sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md` publicados. Comparação com Anthropic permanece hipótese; arquivos da skill operacional referida continuam locais/não inspecionados. Tarefa principal MISSION_0030 / SCP-TASK-000054 — auditoria da exposição pública — registrada no checkpoint; F3.3 e seu próximo passo não foram alterados. |
| Atualização lateral 2026-12-01 — SOFIA | Visão conversacional e interface responsiva: DOM-08 v0.1.0, DEC-BCE-017, índice e checkpoint `BCE/sessoes/2026-12-01_sofia-interface-conversacional-e-modelo-operacional.md` publicados. Mockup original identificado por nome e SHA-256 no DOM-08; binário não incorporado nesta atualização. Auditoria do frontend e implementação permanecem pendentes; fila F3.3 inalterada. |
| Atualização lateral 2026-12-02 — SOFIA | Refinamento aprovado da composição responsiva: EM/CT/DV em painéis adjacentes, abas laterais independentes de 3 unidades, CT sempre visível e redistribuição do espaço liberado ao CT, sem sobreposição. DOM-08 v0.2.0 (commit `9d5e5e2`), DEC-BCE-018 (`e5e1f13`), índice (`1e682eb`) e checkpoint (`32ce7da`) publicados na `main`. Implementação ainda pendente; nenhum código SCP alterado; fila F3.3 inalterada. |
| Publicação de F2.6-07 | Os cinco commits da unidade (`c55e31d`, `b3c8864`, `8870caa`, `290895f`, `629125a`) foram publicados em `main`; a correção factual posterior foi registrada em `f8649ba`. |
| Publicação de F2.6-08 | DOM-06 `74eba5f`; índice `14e2768` (cobertura) e `aec133d` (linha principal DOM-06); checkpoint de fechamento `6f99eaa`, todos publicados em `main`. |
| Publicação de F2.6-09 | DOM-06 `97dea42`; índice `a39441b`; pré-registro `56c5ff8`; fechamento `f186adc`; controle `b79cf1d`, publicados em `main`.
| Publicação de F2.6-10 | DOM-06 `734577e`; índice `ecc5b56`; pré-registro/fechamento F2.6-10 e abertura F2.6-11 `0fa447e`, publicados em `main`. |
| Publicação de F2.6-11 | DOM-06 `c463af9`; índice `1737039`; fechamento e abertura F2.6-12 `ec2bbcf`, publicados em `main`. |
| Publicação de F2.6-12 | DOM-06 `252c8c4`; índice `b51cbeb`; controle `1adf0d9`; checkpoint `b0706b1`, publicados em `main`. |
| Publicação de F2.6-13 | Pré-registro `b8132e9`; DOM-06 `ca64cca`; índice `3b26fe0`; fechamento e abertura serão publicados após esta atualização. |
| Publicação de F2.6-14 | Pré-registro `0ebf77a`; DOM-06 `6001255`/`25c1768`; índice `afa3ec2`; fechamento e abertura serão publicados após esta atualização. |
| Publicação de F2.6-15 | Pré-registro `12973d0`; DOM-06 `272a10c`; índice `1548201`; fechamento e checkpoint serão publicados após esta atualização. |
| Publicação de F3.1/E003 | Pré-registro `c839662`; classificação `e0182a1`; DOM-01 v0.3.2 `54a5a96`; DOM-02 v0.1.1 `c915e1c`; índice `1330b49`; checkpoint `445b222`; publicados em `main`. |
| Publicação de F3.1/E004 | Pré-registro `22c83ac`; correção de continuidade `4a5668c`; classificação `f8801bb`; DOM-01 v0.3.3 `bf632be`; DOM-05 v0.1.1 `be58d70`; índice `b2a3649`; fechamento `c76aec3`, publicados em `main`. |
| Publicação de F3.1/E005 | Pré-registro `a50d277`; classificação `b1ff9a0`; DOM-01 v0.3.4 `b03c6ea`; índice `4c9dafd` e correção histórica `1d56ae1`; fechamento `d8c597f`; referência do fechamento no índice `c9cb35a`, publicados em `main`. |
| Publicação de F3.1/E006 | Pré-registro `d6d6db1`; classificação `5ba3e9f`; DOM-01 v0.3.5 `84fe537`; índice `ecbbb19`; checkpoint `b934e53`; controle `98ca271`, publicados em `main`; hashes 5/5 conferidos. |
| Publicação de F3.1/E007 | Pré-registro `a2475e0`; classificação `411671a`; controle após classificação `d164694`; DOM-01 v0.3.6 `17869b4`; índice `3940767`/`8fba35b`; correção `93916a6`; fechamento `f4df418`; publicados em `main`. |
| Publicação de F3.3/ID-229 | Claim `edd2262`; pré-registro `38876c9`; classificação `38ea48a`; DOM-03 v0.1.1 `623d911`; índice `593a497`; controle pré-fechamento `5bf470e`; checkpoint e estado `CONCLUÍDO` do claim publicados conjuntamente no commit de fechamento. Hashes 4/4 conferidos. |
| Estado local/remoto | `main` e `origin/main` sincronizadas em `55431c0`; intervenções remotas posteriores a `9a130a1` foram revisadas e são laterais à fila F3.3. Nenhum lock F3.3 está ativo. |
| Branch de trabalho | `main` |
| Último item concluído | F3.3/ID-248 — quatro artefatos auditados, hashes 4/4; classificação `1722b70`, DOM-03 v0.1.9 `4b36ea8`, índice `97cafff`; diagnóstico de build Android, sem APK ou simulador verificável. DOM-03 §14.12 continua aberto. |
| Item em andamento | `MISSION_0011` / F3.3 — ID-248 concluído; F3.3-COORD-008 bloqueada após reconciliação sem próximo caminho físico único. |
| Último caminho processado | `KNOWLEDGE/natalia/20260422_172140_Desenvolvimento de Simuladores Integrados em Página Web - Manus/` — ID-248; quatro artefatos, hashes 4/4 revalidados; lock encerrado após integração. |
| Fontes de governança/contexto lidas nesta unidade | Estado remoto, locks F3.3, controle, MISSION_0011, blueprint F3.3, inventário/metadados e reauditoria ID-117-R1. Não houve intervenção concorrente; nenhum artefato bruto de ID-245 foi aberto antes do claim. |
| Arquivos curatoriais alterados | Classificação `BCE/fontes/CLASSIFICACAO_F3_3_ID248.md`; DOM-03 v0.1.9; índice; fechamento `BCE/sessoes/2026-11-03_f3-3-id248-fechamento.md`; lock encerrado. Fontes brutas preservadas. |
| Próximo item | `MISSION_0011/F3.3-COORD-008`: obter seleção/aprovação formal de um único caminho físico; não criar claim nem abrir `KNOWLEDGE/` antes disso. |
| Conflitos, lacunas e impedimentos | DOM-03 §14.12 permanece aberto: faltam implementação de simulador, versão/commit, dependências, testes, logs e resultados de encaminhamento. ID-245 foi escolhido por ordem de fila entre candidatos web não processados. |
| Responsável pela sessão | Manus — reconciliação concluída em `55431c0`; próximo agente deve preservar o bloqueio e somente prosseguir após caminho físico único formalmente designado. |
| Atualização lateral 2026-10-27 | Clarificação do Mercado como exchange/integrador de fronteira registrada em DOM-20; conteúdo `31cde69`, índice `1418103`, checkpoint `71b9ed0`, publicados em `main`. Não abriu fontes brutas e não substitui o próximo passo F3.3. |

## Atualização lateral — 2026-12-06 — Genesis UMS e referência econômica

- DOM-20 §20: referência econômica dinâmica UMS/MWN e estoque soberano.
- DOM-21 §10: amortecimento soberano preservando prioridade dos Meshwalkers.
- DOM-25: oferta Genesis UMS, aquisição numerada, preferência por UMS, fila, opção societária/bônus e prazos.
- DEC-BCE-022, índice e checkpoint `BCE/sessoes/2026-12-06_oferta-genesis-ums-e-referencia-economica.md` publicados.
- Tarefa principal a retomar: apresentação da oferta no início da aba Investidores em `meshwave65/newsite`; nenhuma alteração no site nesta atualização.


## Atualização lateral — 2026-12-16 — fundamentos MeshWave e *Be the Network*

- DOM-01 v0.3.8: definição institucional atualizada para orquestração de conexões e recursos heterogêneos; princípio *Be the Network*; Meshwalker como unidade autônoma, sempre provedor e consumidor; contribuição mínima, contribuição voluntária, acesso à capacidade coletiva e relação complementar com provedores.
- DOM-06 v0.3.27 / §19.27: SOFIA é o sistema operacional do ecossistema e concentra a camada cognitiva/orquestral; SCP é sua interface; SWE é o primeiro produto comercial, com integração progressiva de módulos.
- DOM-08 v0.2.1: corrigida a definição da interface conversacional para explicitar SCP como interface de SOFIA, não o sistema completo.
- DOM-02 v0.1.5: arquitetura-alvo alinhada à orquestração de conectividade e recursos heterogêneos; C08 reconciliado conceitualmente. Seleção, roteamento, fallback/failover, QoS, contratos e integração permanecem sem especificação/validação.
- DOM-20 §22: parcela mínima compulsória de 1% de armazenamento e 1% de processamento sem geração de UMS individual; capacidades voluntárias adicionais podem ser reconhecidas por PoUW.
- DOM-22 §9: provedor-consumidor permanente e consolidação econômica por DID.
- DOM-24 §13: escopo de agentes/serviços de IA preservado como categoria voluntária adicional.
- DEC-BCE-024 e índice atualizados.
- Commits de conteúdo e correções: DOM-01 `51bcaab25386b638a6e0c06de0fd60fec3bb89ba`; DOM-02 `c9dbbaddd4677b9d76ba7608342cab2a42542124`; DOM-20 `db30eff7179c013c4998f021ccf3e7307801309b`; DOM-22 `1433870af40f43b0eaaa6718506496dddb8106a5`; DOM-24 `6c5da70e09fd33ad6d4cdee28bd770213eab6b76`; DOM-06 `50b59e7fbd23cf920708264d87c5243ddc0d4589`; DOM-08 `048b6d97c7dbe12aca86353ba02b0be8501cdeae`; DEC-BCE-024 `578dea7db0c0bb7e9c60733be2f152678c236b6d`; índice `71057f46273336fd28b3ed197a64bac80e5d31d4`; checkpoint `efc37eb14db813f2e8604a74238e947b15355917`. Os commits de normalização de links e os commits iniciais estão registrados no checkpoint.
- Checkpoint: `BCE/sessoes/2026-12-16_fundamentos-meshwave-be-the-network.md`.
- Nenhuma fonte bruta foi aberta ou alterada; nenhum código, serviço ou infraestrutura foi modificado.
- A fila F3.3 permanece bloqueada em `MISSION_0011/F3.3-COORD-008`, aguardando seleção/aprovação formal de um único caminho físico. Esta atualização lateral não altera o próximo passo operacional.

## Atualização lateral — 2026-12-19 — FSM/FPM e MISSION_0035

- Continuidade canônica: [`BCE/sessoes/2026-12-19_rcft-fsm-fpm.md`](sessoes/2026-12-19_rcft-fsm-fpm.md), revisão 1.02.
- DOM-26 FSM/FPM continua conceitual, v0.1.0; nenhuma implementação, sandbox ou validação operacional foi feita.
- READMEs corrigidos e sincronizados: FSM `meshwave65/fsm` commit `1444db38a1c95911710cba7e7e225f95d22ceb56`; FPM `meshwave65/fpm` commit `98c4b2dda7e5d75957f20dcea70c3e39da45e0de`.
- MISSION_0035, `MISSIONS_INDEX.md`, handoff e OR `OR-20261219-0001` publicados em `meshwave65/SofiaControlPanel`, commit `33f839726ac60265384d287d99747821edb4a703`. O OR está `SUBMITTED`, `oracle_status: PENDING`.
- A publicação é documental: não confirma registro em `sofia.tasks` nem despacho. O TR v1.0 aguarda validação explícita humana; a chave 162 não deve ser presumida como livre. Próximo passo: solicitar ao operador validação/correções do TR; depois, consultar novamente o estado operacional antes de qualquer registro autorizado.
- Fila principal `MISSION_0011/F3.3-COORD-008` permanece `BLOQUEADA`, aguardando seleção/aprovação formal de um único caminho físico. Nenhuma fonte `KNOWLEDGE/` foi aberta, nenhum claim foi criado e nenhum serviço/código/infraestrutura foi alterado nesta atualização.

## Como retomar em cinco minutos

## Como retomar em cinco minutos

1. `git checkout main`; verificar `git status --short --branch` e `git log --oneline -10` antes de sincronizar;
2. preservar e revisar quaisquer commits/alterações locais não publicados; não descartar, puxar sobre ou publicar trabalho sem verificar o escopo e a autorização atuais;
3. ler `BCE/ORIENTACAO_AGENTES.md`;
4. ler esta tabela e localizar o item `EM_ANDAMENTO` e seu próximo caminho exato;
5. ler o checkpoint mais recente em `BCE/sessoes/` e os documentos BCE pertinentes;
6. executar apenas o próximo passo descrito no item;
7. atualizar esta tabela antes de encerrar;
8. fazer commits separados por unidade lógica; fazer push somente quando a solicitação e as permissões atuais autorizarem, registrando o estado local quando não publicado.

## Regras de status

- `PENDENTE`: ainda não iniciado.
- `EM_ANDAMENTO`: o próximo agente deve continuar este item.
- `BLOQUEADO`: existe dependência explícita registrada na coluna de impedimento.
- `CONCLUÍDO`: evidências, fontes, documentos, referências, commit e próximo passo foram registrados.
- `REVISÃO`: existe uma versão utilizável, mas requer conferência contra fontes novas ou conflitantes.

## Backlog operacional

### Fase 0 — Fundação da BCE

| ID | Prioridade | Entrega | Status | Evidência/commit | Próxima ação exata |
|---|---:|---|---|---|---|
| F0.1 | P0 | Orientação de agentes | CONCLUÍDO | `1402184` | Nenhuma |
| F0.2 | P0 | Controle mestre | CONCLUÍDO | `2e6a935` | Atualizado por este checkpoint |
| F0.3 | P0 | Índice curatorial inicial | CONCLUÍDO | `849a31b` | Revisar após inventário de conteúdo |
| F0.4 | P0 | Registro de decisões | CONCLUÍDO | `4a0b1e3` | Registrar decisões técnicas nos documentos de tema |
| F0.5 | P0 | Inventário técnico de `KNOWLEDGE` | CONCLUÍDO | `c6d0ad1`, `a67c36f` | Classificar conjuntos e iniciar leitura semântica |
| F0.6 | P1 | Modelo/template de documento de tema | CONCLUÍDO | `53a9523` | Usar template no primeiro documento curado |
| F0.7 | P1 | Primeiro checkpoint de sessão | CONCLUÍDO | `be68214` | Iniciar F1.1 pelo lote prioritário |

### Fase 1 — Inventário e classificação das fontes

| ID | Entrega | Status | Evidência/commit | Próxima ação exata |
|---|---|---|---|---|
| F1.1 | Catálogo de todos os conjuntos de extração | CONCLUÍDO | `c6d0ad1`, `a67c36f`, `95dae8a` | Classificação semântica inicial cobriu seis fontes prioritárias |
| F1.2 | Classificação por conta, tema e tipo de artefato | CONCLUÍDO | `3eb1601`, `f5d5cde`, `b611a6f` | Aprofundar fontes conforme F1.3–F1.7 |
| F1.3 | Detecção de títulos genéricos, duplicatas e fontes vazias/ruidosas | CONCLUÍDO | `705645d` relatório; `daa3308` índice; `7ad5404` checkpoint | Duplicação interna registrada; nenhuma duplicata entre fontes comprovada; prosseguir com F1.4 |
| F1.4 | Catálogo de imagens e relação com textos | CONCLUÍDO | `1340fc8` catálogo; `693b2ff` índice; `764d9e6` checkpoint | 35 imagens de 19 fontes; sem SHA-256 duplicado; origem/licença e OCR permanecem lacunas onde não confirmados; prosseguir F1.5 |
| F1.5 | Catálogo de códigos e evidências de implementação | CONCLUÍDO | `cae17ce` registro prévio; `53f32ca` catálogo; `75f4af5` índice | 29 diretórios físicos únicos; 0 código executável anexado confirmado; 0/29 fontes com sucesso verificável de build/teste/execução/upload/produção. Uma leitura de transcrição longa ficou limitada e está marcada no catálogo como lacuna, sem impedir o inventário da evidência disponível. F1.6 encontrou 13/29 `links.txt` não vazios e 27 URLs, corrigindo estimativas anteriores aproximadas. |
| F1.6 | Mapa de links e referências externas | CONCLUÍDO | `e256d43` pré-registro; `c323b74` catálogo; `381391b` índice; `d59ea96` correção de caminho; `b935cc0`, `872b27c` reconciliações; `95a5dfd` checkpoint | Catálogo cobre 29 diretórios físicos: 13 `links.txt` não vazios, 16 vazios, 27 URLs e 18 referências distintas. 11 destinos HEAD sem autenticação; conteúdo remoto não validado. Redirecionadores opacos, links de ação e localhost não seguidos. F1.7 pendente. |
| F1.7 | Relatório de lacunas e qualidade das fontes | CONCLUÍDO | `2c8f3d5` relatório; `5536213` índice; `b9d1539` checkpoint | 29/273 conjuntos (10,62%) na amostra semântica integrada; 244 fora da amostra. 0/29 com implementação verificável nos artefatos revisados. Ver relatório para lacunas priorizadas; iniciar F2.1 sem alegar que lacunas estão resolvidas. |

### Fase 2 — Mapa curatorial e documentos de domínio

| ID | Entrega | Status | Dependência |
|---|---|---|---|
| F2.1 | Documento de visão geral do ecossistema MeshWave | REVISÃO — v0.2.1 provisória (`d0f61f5`; referência cruzada F2.2 `be965f6`; índice `507f6f5`/`eccf754`; checkpoint `bdeec49`) | F1.7; ampliar fontes e validar relações; mantém-se a distinção entre visão e implementação |
| F2.2 | Arquitetura geral e implantação | REVISÃO — DOM-02 v0.1.0 (`864d357`); índice `eccf754`; checkpoint `e47c1a6` | Primeira síntese das quatro fontes; confirmar especificação/versão, localizar alegado protótipo e roteiros, e validar deployment antes de elevar status |
| F2.3 | Mesh networking, comunicação e roteamento | REVISÃO — DOM-03 v0.1.0; lote de 12 fontes processado; sem implementação verificável | F1.7; DOM-01/DOM-02; consultar DOM-03 para evidências, conflitos, hipóteses e lacunas |
| F2.4 | Identidade, identificação de equipamento e DIDs | CONCLUÍDO — DOM-04 v0.2.0 (`4f7465e`); sete fontes e 12 imagens conferidas; documento permanece `REVISÃO` por ausência de método DID/implementação verificável | F1.7; DOM-01/DOM-03; DOM-05; próximo F2.6 |
| F2.5 | ARC, autenticação contextual e inferência bayesiana | REVISÃO — DOM-05 v0.1.0 (`e349070`); executada em paralelo por orientação explícita; sem implementação, calibração ou teste verificável | F1.7; DOM-04; revisar após fechamento da F2.4 |
| F2.6 | SOFIA, agentes, missões e persistência de conhecimento | CONCLUÍDA — DOM-06 v0.3.5 (`272a10c`); auditoria profunda 23/23; estado implantado, contratos e persistência permanecem não confirmados; transição para F3.1 | F1.7; DOM-06; DOM-07; DOM-13 |
| F2.7 | Aplicações, simuladores e interfaces | PENDENTE | F1.7 |
| F2.8 | Hardware, dispositivos e infraestrutura | PENDENTE | F1.7 |
| F2.9 | Segurança, privacidade, LGPD e governança | PENDENTE | F1.7 |
| F2.10 | Estratégia, parceiros, patentes e implantação | PENDENTE | F1.7 |
| F2.11 | Desenvolvimento, versionamento e operações | PENDENTE | F1.7 |

### Fase 3 — Curadoria profunda

| ID | Entrega | Status | Dependência |
|---|---|---|---|
| F3.1 | Consolidar fontes do domínio prioritário 1 | CONCLUÍDO ADMINISTRATIVAMENTE — E001–E007 e L002-01/L002-03/L002-05 processados; DOM-01 v0.3.7 e destinos atualizados; fontes permanecem heterogêneas e em `REVISÃO`, sem implementação global confirmada. | F2; DOM-01/P0 |
| F3.2 | Reconstruir arqueologia das decisões | CONCLUÍDA DOCUMENTALMENTE — matriz v0.2.0, A-01–A-17, comparação DOM-01–DOM-06; fontes primárias não reabertas e referências marcadas como mediadas | F3.1 |
| F3.3 | Validar estado da arte contra código e imagens | EM_ANDAMENTO — ID-229 concluída e documentada; próxima unidade depende de reconciliação da fila; lacuna DOM-03 §14.12 aberta. | F3.1 |
| F3.4 | Registrar conflitos, descartes e hipóteses | PENDENTE | F3.1 |
| F3.5 | Publicar revisão do domínio | PENDENTE | F3.2–F3.4 |
| F3.6 | Repetir para cada domínio | PENDENTE | F3.5 |

### Fase 4 — Integração e manutenção evolutiva

| ID | Entrega | Status | Dependência |
|---|---|---|---|
| F4.1 | Mapa de relações entre documentos | PENDENTE | F3 |
| F4.2 | Índice navegável e referências cruzadas | PENDENTE | F4.1 |
| F4.3 | Auditoria de cobertura de fontes | PENDENTE | F3–F4 |
| F4.4 | Auditoria de rastreabilidade e conflitos | PENDENTE | F3–F4 |
| F4.5 | Procedimento de atualização contínua | PENDENTE | F4.1–F4.4 |

## Inventário inicial conhecido

Levantamento preliminar do clone em 2026-10-08:

- `KNOWLEDGE/`: aproximadamente **1.364 arquivos**;
- aproximadamente **286 diretórios**;
- aproximadamente **123 MB**;
- **273** conjuntos contendo `content.txt`, `code_blocks.txt` e `links.txt`;
- **273 PNGs** e **268 JPGs**;
- **2 scripts Python** de extração;
- não foram encontrados arquivos chamados `context.txt` ou `link.txt` no levantamento inicial;
- a estrutura observada usa diretórios por conta e nomes de tarefas com timestamp;
- existem fontes potencialmente alheias ao escopo MeshWave, que deverão ser classificadas como fora de escopo, contexto externo ou ruído — nunca apagadas sem decisão registrada.

Esses números são uma fotografia inicial, não um inventário definitivo. F0.5 deve gerar a contagem reproduzível e versionada.

## Lote F1.3 registrado

Registrado em 2026-10-08 antes da leitura dos conteúdos. Comparar duplicatas, títulos genéricos, qualidade e classificação semântica somente nestes conjuntos, além dos cinco já processados no Lote 002:

1. `KNOWLEDGE/andressa/20260422_162449_Desenvolvimento do Aplicativo MeshWave para Android - Manus`
2. `KNOWLEDGE/andressa/20260422_161744_Title unclear without content - Manus`
3. `KNOWLEDGE/andressa/20260422_161931_Como acessar e concluir missões na API Sofia - Manus`
4. `KNOWLEDGE/dinecy/20260422_171255_Diretrizes para execução da tarefa no Sofia API - Manus`
5. `KNOWLEDGE/dinelson/20260422_154208_Sistema de Persistência e Sincronização para Agentes Manus - Manus`
6. `KNOWLEDGE/filipe/20260422_164903_Instruções para a missão via Sofia API - Manus`
7. `KNOWLEDGE/filipe/20260422_165238_Criar interface para projeto no Android Studio - Manus`
8. `KNOWLEDGE/info/20260422_170852_Prosseguimento no Projeto Android Bluetooth - Manus`
9. `KNOWLEDGE/info/20260422_172056_Análise e continuidade sobre dispositivos Android antigos - Manus`
10. `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus`
11. `KNOWLEDGE/iury/20260422_161704_Access Sofia API to Receive and Complete Missions - Manus`
12. `KNOWLEDGE/iury/20260422_161913_Instruções para a Tarefa no Sofia API Oráculo - Manus`
13. `KNOWLEDGE/iury/20260422_162213_Resource Not Found Error in Android Build - Manus`
14. `KNOWLEDGE/iury/20260422_162301_Resource Not Found Error in Android Build Process - Manus`
15. `KNOWLEDGE/omaci2008/20260422_173034_Melhor forma de criar DIDs para rede mesh global - Manus` — caminho físico confirmado; registro anterior usava `nadir/`.
16. `KNOWLEDGE/natalia/20260422_171420_Instruções para Missão via Sofia API Manual - Manus`
17. `KNOWLEDGE/natalia/20260422_171728_Erro no Prototipo Android_ Análise dos Arquivos - Manus`
18. `KNOWLEDGE/meshwave65/20260422_Analise do erro com arquivos do projeto Android - Manus`
19. `KNOWLEDGE/iury/20260422_161432_Como sincronizar repositório local com GitHub via SSH - Manus` — candidato a ruído/contexto operacional, confirmar pelo conteúdo

Para cada conjunto, ler `content.txt`, `code_blocks.txt`, `links.txt` e todas as imagens associadas. Os caminhos acima foram selecionados pelo índice de inventário; títulos ainda não são evidência de conteúdo.

## Protocolo de checkpoint da sessão

Ao iniciar uma sessão, copiar e preencher:

```markdown
### Sessão YYYY-MM-DD — agente/identificador
- Início:
- Commit inicial:
- Item assumido:
- Objetivo desta sessão:
- Fontes previstas:
- Resultado esperado:
```

Ao terminar:

```markdown
- Fim:
- Commit(s) publicados:
- Fontes lidas:
- Arquivos criados/alterados:
- Decisões registradas:
- Conflitos/lacunas:
- Último ponto concluído:
- Próximo passo exato:
- Impedimentos:
```

O checkpoint detalhado deve ser salvo em `BCE/sessoes/AAAA-MM-DD_<identificador>.md` quando a sessão ultrapassar uma alteração simples.

## Critério de passagem entre agentes

O agente atual só deve declarar a tarefa transferível quando:

- o `Estado atual` estiver atualizado;
- houver um único próximo passo inequívoco;
- os commits estiverem publicados quando autorizados, ou identificados explicitamente como locais/não publicados;
- fontes parcialmente processadas estiverem marcadas;
- nenhum trabalho não publicado estiver implícito no chat;
- eventuais bloqueios estiverem escritos neste documento.

## Histórico de checkpoints

| Data | Agente | Evento | Commit | Próximo passo |
|---|---|---|---|---|
| 2026-10-27 | Manus — atualização documental lateral de DOM-20 | Clarificação do Mercado como exchange de fronteira, distinção UMS interna/MWN externo e estados de execução/liquidação; código do simulador não confirmado. | `31cde69` conteúdo; `1418103` índice; `71b9ed0` checkpoint; este controle em commit próprio | Retomar o próximo passo já registrado para F3.3; confirmar o fluxo no código do simulador somente após delimitação e claim correspondente |
| 2026-10-08 | Agente BCE MeshWave | Criada orientação operacional | `1402184` | Criar controle mestre |
| 2026-10-08 | Agente BCE MeshWave | Criado controle mestre | `2e6a935` | Criar índice curatorial |
| 2026-10-08 | Agente BCE MeshWave | Criado índice curatorial | `849a31b` | Criar registro de decisões |
| 2026-10-08 | Agente BCE MeshWave | Criado registro de decisões | `4a0b1e3` | Iniciar inventário técnico de `KNOWLEDGE` |
| 2026-10-08 | Agente BCE MeshWave | Criado template de tema | `53a9523` | Gerar inventário técnico |
| 2026-10-08 | Agente BCE MeshWave | Publicados inventários Markdown e CSV | `c6d0ad1`, `a67c36f` | Criar checkpoint e iniciar F1.1 |
| 2026-10-08 | Agente BCE MeshWave | Publicado checkpoint detalhado da sessão | `be68214` | Processar primeiro lote prioritário de F1.1 |
| 2026-10-08 | Agente BCE MeshWave | Criado prompt reutilizável de retomada | `9636e47` | Usar o prompt para iniciar agentes sucessores |
| 2026-10-08 | Agente BCE MeshWave | Classificado Lote 001 | `95dae8a` | Criar/atualizar documento DOM-01 |
| 2026-10-08 | Agente BCE MeshWave | Criado primeiro documento curado DOM-01 | `854f90d` | Processar Lote 002 e continuar F1.2 |
| 2026-10-08 | Agente BCE MeshWave | Classificado Lote 002 | `3eb1601` | Criar documentos DOM-04 e DOM-06 |
| 2026-10-08 | Agente BCE MeshWave | Criado documento preliminar DOM-04 | `f5d5cde` | Criar documento preliminar DOM-06 |
| 2026-10-08 | Agente BCE MeshWave | Criado documento preliminar DOM-06 | `b611a6f` | Processar fontes adicionais e detectar duplicatas |
| 2026-10-08 | Manus — retomada F1.3 | Reconciliado commit apontado e registrados 19 caminhos antes da leitura; push inicialmente bloqueado, depois resolvido e commits publicados | `e03134e`, `ed855ca`, `fb0f995` (publicados em seguida) | Processar os 19 caminhos registrados |
| 2026-10-08 | Manus — Lote 003 | Concluída classificação de 19 fontes; índice e checkpoint publicados; conector GitHub reabilitado | `705645d`, `daa3308`, `7ad5404` | Criar o catálogo de imagens F1.4 para os 19 caminhos do Lote 003 |
| 2026-10-08 | Manus — F1.4 | Catalogadas 35 imagens dos 19 conjuntos; nenhuma duplicata exata; índice, checkpoint e controle publicados | `1340fc8`, `693b2ff`, `764d9e6` | Iniciar F1.5: catalogar código e evidências de implementação |
| 2026-10-08 | Manus — F1.5 | Registradas 30 referências (29 diretórios físicos únicos, um repetido entre L001/L003); catálogo, índice, controle e checkpoint publicados | `cae17ce` registro; `53f32ca` catálogo; `75f4af5` índice; `894a61d` controle; `5e56a8a` checkpoint | Iniciar F1.6 nos `links.txt` dos mesmos 29 diretórios físicos e catalogar links sem tratar presença como validação |
| 2026-10-08 | Manus — F1.6 | Catálogo de links em 29 diretórios; contagens HEAD e proveniência DID reconciliadas; controle e checkpoint publicados | `e256d43`, `c323b74`, `381391b`, `d59ea96`, `b935cc0`, `872b27c`, `95a5dfd`, `f4490e0` | Consolidar lacunas/qualidade F1.2–F1.6 na F1.7 |
| 2026-10-08 | Manus — F1.7 | Relatório consolidado publicado e indexado; controle e checkpoint atualizados | `2c8f3d5` relatório; `5536213` índice; `b9d1539` checkpoint; `bf59e02` controle | Revisar/aprofundar o DOM-01 existente em F2.1; não extrapolar a amostra de 29/273 |
| 2026-10-08 | Manus — F2.1 | DOM-01 revisado para v0.2.0 provisória; índice, checkpoint e controle atualizados | `d0f61f5` conteúdo; `507f6f5` índice; `bdeec49` checkpoint | Iniciar F2.2 com as três fontes e os critérios listados em DOM-01 §13; manter DOM-01 em revisão |
| 2026-10-08 | Manus — F2.2 | DOM-02 v0.1.0 publicado; DOM-01 atualizado para v0.2.1; índice e checkpoint publicados; roadmap/arquitetura mantidos como propostas não verificadas | `864d357` DOM-02; `be965f6` DOM-01; `eccf754` índice; `e47c1a6` checkpoint | Iniciar F2.3 — rede mesh, comunicação e roteamento; continuar DOM-02 em revisão |
| 2026-10-08 | Manus — F2.3 | DOM-03 v0.1.0 criado a partir das 12 fontes do lote; índice, controle e checkpoint publicados; propostas, protótipos alegados, hipóteses GSM/LTE e lacunas separados | `86c5cda` conteúdo; `e47275a` fechamento operacional | Iniciar F2.4 — identidade, identificação de equipamento e DIDs; manter DOM-03 em revisão |
| 2026-10-08 | Manus — F2.4 | Lote de sete fontes fechado e checkpoint inicial criado antes da leitura | A publicar nesta unidade | Ler o lote e produzir DOM-04; manter distinção entre DID normativo, identificador interno, GeoID e identidade de hardware |
| 2026-10-08 | Manus — F2.5 paralela | Lote ARC/PGC/Bayes fechado, lido e DOM-05 publicado em revisão sem alterar F2.4 `EM_ANDAMENTO` | `d6c6108`, `e349070` | Retomar e fechar explicitamente F2.4 antes de avançar para F2.6 |
| 2026-10-08 | Agente BCE MeshWave — fechamento F2.4 | Sete fontes e 12 imagens conferidas; DOM-04 v0.2.0 publicado; F2.4 concluída como unidade de curadoria e F2.6 aberta como próximo passo | `4f7465e`, `6ec80a9` | Iniciar escopo físico da F2.6 |
| 2026-10-08 | Agente BCE MeshWave — abertura F2.6 | Escopo físico fechado; 23 diretórios prioritários e 9 relacionados validados; leitura profunda pendente | `BCE/fontes/ESCOPO_F2_6_SOFIA_AGENTES_MISSOES.md`; checkpoint de abertura | Ler as 23 fontes prioritárias e produzir DOM-06 |
| 2026-10-08 | Agente BCE MeshWave — revisão parcial F2.6 | Lidos integralmente `content.txt`, `code_blocks.txt`, `links.txt` e imagens dos caminhos 16–23; DOM-06 v0.2.0 e índice publicados; fontes 1–15 permanecem com primeira passagem textual apenas | `74a1e7f` DOM-06; `435397e` índice; `884bdfc` cabeçalho/timestamp; `0e73184` checkpoint/controle | Iniciar em `KNOWLEDGE/johann/20260422_175016_SOFIA and MeshWave Ecosystem Overview - Manus/`; auditar artefatos e depois itens 2–15 |
| 2026-10-08 | Agente BCE MeshWave — abertura da auditoria canônica F2.6-01 | Caminhos/tamanhos/SHA-256 do item 1 registrados antes de ler seus conteúdos; usuário confirmou manter sequência oficial | Checkpoint `BCE/sessoes/2026-10-08_f2-6-item01-abertura.md`, commit `6fc0407` | Ler os quatro artefatos do item 1; comparar com DOM-06; depois avançar ao item 2 |
| 2026-10-08 | Agente BCE MeshWave — fechamento F2.6-01 | Texto, blocos, links e imagem auditados; extrações com truncamento/repetição; DOM-06 v0.2.1 e índice atualizados; cobertura profunda 9/23; fontes brutas intactas | `b06ba55` DOM-06; `98b671f` índice; `243ec62` checkpoint de fechamento | Pré-registrar os artefatos de `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/` e continuar item 2 |
| 2026-10-08 | Agente BCE MeshWave — skill reutilizável de curadoria | Skill validada, publicada e ligada à descoberta dos agentes; a fila F2.6 e o próximo caminho foram preservados | `6a54709` skill e integração; controle/checkpoint nesta unidade | Continuar F2.6: pré-registrar os artefatos de `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/` |
| 2026-10-08 | Agente BCE MeshWave — centralização do diretório de skills | Criado `skills/` como armazenamento canônico; skill de curadoria movida sem cópia duplicada; referências atualizadas | `a0dfbb5` centralização; controle/checkpoint nesta unidade | Continuar F2.6: pré-registrar os artefatos de `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/` |
| 2026-10-08 | Agente BCE MeshWave — atualização do prompt de retomada | Prompt inclui `AGENTS.md` e a skill canônica, define limites para pedidos fora da fila e reforça tratamento seguro das fontes | `ddda1d5` prompt; controle/checkpoint nesta unidade | Continuar F2.6: pré-registrar os artefatos de `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/` |
| 2026-10-08 | Agente BCE MeshWave — abertura de F2.6-02 | Arquivos, tamanhos e SHA-256 registrados antes de ler conteúdo; conjunto corresponde ao inventário; fontes brutas intactas | Checkpoint `BCE/sessoes/2026-10-08_f2-6-item02-abertura.md`, commit `e65ecdf` | Ler os quatro artefatos registrados, comparar com DOM-06 e atualizar evidência/cobertura |
| 2026-10-08 | Manus — fechamento F2.6-02 / teste da skill | Transcript, blocos, links e imagem auditados; DOM-06 v0.2.2 e índice atualizados; cobertura profunda 10/23; item 3 pré-registrado sem leitura semântica | `ef063e4` DOM-06; `a96ab7b` índice; controle/checkpoint publicados juntos nesta unidade | Confirmar o pré-registro e processar F2.6-03 em `KNOWLEDGE/johann/20260422_175351_Uploaded Documents Related to SOFIA and MeshWave Ecosystem - Manus/` |
| 2026-10-08 | Manus — fechamento F2.6-03 | Texto, blocos, link e imagem auditados; DOM-06 v0.2.3 e índice publicados; cobertura profunda 11/23; F2.6-04 pré-registrada sem leitura semântica | `c61df62` DOM-06; `04a073a` índice; controle/checkpoint neste commit | Ler os quatro artefatos de `KNOWLEDGE/johann/20260422_171657_Relatório de Passagem de Contexto Sistema SOFIA - Manus/` |
| 2026-10-08 | Manus — fechamento F2.6-04 | Transcript, fragmentos HTML/Vue/CSS, link e imagem auditados; DOM-06 v0.2.4 e índice publicados; cobertura profunda 12/23; F2.6-05 pré-registrada sem leitura semântica | `2944243` DOM-06; `9fdf832` índice; `f84c117` controle/checkpoint publicados | Ler os cinco artefatos de `KNOWLEDGE/meshwave65/20260422_Reabilitação do Sistema SOFIA - Manus/` |
| 2026-10-08 | Manus — fechamento F2.6-05 | Transcript, blocos, links e duas imagens auditados; DOM-06 v0.2.5 e índice publicados; cobertura profunda 13/23; F2.6-06 pré-registrada sem leitura semântica | `7abe9f0` DOM-06; `89aa4bf` correção de precisão; `0ef21ba` índice; controle/checkpoint publicados juntos nesta unidade | Ler os quatro artefatos de `KNOWLEDGE/andressa/20260422_162534_Automatização e Estruturação de Agentes no Projeto Mesh Wave - Manus/` |
| 2026-10-09 | Manus — iteração da skill e reconciliação da fila | Skill ampliada para resumir commits e evitar reprocessar itens já publicados; F2.6-03 confirmado concluído em `main`; backlog corrigido para DOM-06 v0.2.5/13/23; F2.6-06 preservada como próxima | `d9e9ba4` skill; controle atualizado nesta unidade | Conferir o pré-registro e processar `KNOWLEDGE/andressa/20260422_162534_Automatização e Estruturação de Agentes no Projeto Mesh Wave - Manus/` (F2.6-06) |
| 2026-10-09 | Manus — fechamento F2.6-06 | Auditoria dos quatro artefatos; DOM-06 v0.2.6 e índice atualizados; cobertura profunda 14/23; F2.6-07 pré-registrada com hashes antes da leitura semântica | `b222fcc` DOM-06; `b8deb3a` índice; controle/checkpoint no commit operacional desta unidade | Confirmar os hashes e processar `KNOWLEDGE/johann/20260422_174331_Conhecimento sobre Meshwave, Sofia e módulos ARC-Bayes_ - Manus/` (F2.6-07) |
| 2026-10-09 | Manus — fechamento F2.6-06 | Auditoria dos quatro artefatos; DOM-06 v0.2.6 e índice atualizados; cobertura profunda 14/23; F2.6-07 pré-registrada com hashes antes da leitura semântica | `b222fcc` DOM-06; `b8deb3a` índice; controle/checkpoint no commit operacional desta unidade | Confirmar os hashes e processar `KNOWLEDGE/johann/20260422_174331_Conhecimento sobre Meshwave, Sofia e módulos ARC-Bayes_ - Manus/` (F2.6-07) |
| 2026-10-09 | Manus — fechamento local F2.6-07 e revisão das orientações | DOM-06 v0.2.7; índice atualizado; AGENTS/orientação/prompt/skill alinhados para o corpus BCE e Google Docs selecionados; nenhum Doc externo lido; quatro commits locais de conteúdo/orientação e um commit operacional, sem push | `c55e31d` DOM-06; `b3c8864` orientações; `8870caa` índice; `290895f` sincronização/publicação condicional; controle/checkpoint no commit operacional local | Pré-registrar F2.6-08: `KNOWLEDGE/mateus/20260422_173923_Files Related to Mission Report and AI Agent Manual - Manus/` |
| 2026-10-13 | Manus — fechamento F2.6-08 | Conteúdo, blocos, links e 13 imagens auditados; hashes 16/16 confirmados; DOM-06 v0.2.8 e índice atualizados; cobertura 16/23; conflitos C06-16–18 e limites de execução/persistência registrados | `74eba5f` DOM-06; `14e2768`, `aec133d` índice; `6f99eaa` checkpoint | Pré-registrar tamanho e SHA-256 de `KNOWLEDGE/johann/20260422_174105_Diretrizes para a missão e solução de dúvidas - Manus/` (F2.6-09) |
| 2026-10-13 | Manus — abertura F2.6-09 | Quatro arquivos (249.203 bytes) enumerados e pré-registrados com SHA-256 antes da leitura semântica; item 9 ainda não lido; fontes brutas intactas | `56c5ff8` checkpoint de abertura | Ler `content.txt`, `code_blocks.txt`, `links.txt` e `FULL.png` em `KNOWLEDGE/johann/20260422_174105_Diretrizes para a missão e solução de dúvidas - Manus/` |
| 2026-10-13 | Manus — fechamento F2.6-09 | Quatro artefatos auditados e hashes 4/4 confirmados; DOM-06 v0.2.9/índice atualizados; cobertura 17/23; conflitos C06-19/20; fontes brutas intactas | `97dea42` conteúdo; `a39441b` índice; `f186adc` checkpoint; este controle em commit próprio | Pré-registrar F2.6-10 em `KNOWLEDGE/dinelson/20260422_154718_Instruções para Execução da Missão com Sistema Remoto - Manus/` antes da leitura semântica
| 2026-10-19 | Manus — fechamento F2.6-10 e abertura F2.6-11 | F2.6-10 auditada; DOM-06 v0.3.0/índice atualizados; cobertura 18/23; 4 hashes confirmados; F2.6-11 pré-registrada com 18 arquivos/834.075 bytes antes da leitura semântica | `734577e` DOM-06; `ecc5b56` índice; `0fa447e` checkpoint; controle nesta unidade | Ler os quatro artefatos textuais e inspecionar 15 imagens de `KNOWLEDGE/andressa/20260422_161931_Como acessar e concluir missões na API Sofia - Manus/`; comparar com DOM-06 |
| 2026-10-19 | Manus — fechamento F2.6-11 e abertura F2.6-12 | F2.6-11 auditada; DOM-06 v0.3.1/índice atualizados; cobertura 19/23; F2.6-12 pré-registrada com 4 arquivos/247.235 bytes antes da leitura semântica | `c463af9` DOM-06; `1737039` índice; `ec2bbcf` checkpoint | Auditar `KNOWLEDGE/dinecy/20260422_171255_Diretrizes para execução da tarefa no Sofia API - Manus/` |
| 2026-10-19 | Manus — reconciliação e fechamento F2.6-12 | Controle mestre reconciliado; F2.6-12 auditada; DOM-06 v0.3.2/índice atualizados; cobertura 20/23; F2.6-13 aberta | `5a6dd54` controle; `252c8c4` DOM-06; `b51cbeb` índice; checkpoint desta unidade será publicado separadamente | Pré-registrar e auditar `KNOWLEDGE/filipe/20260422_164903_Instruções para a missão via Sofia API - Manus/` |
| 2026-10-19 | Manus — fechamento F2.6-13 e abertura F2.6-14 | F2.6-13 auditada; DOM-06 v0.3.3/índice atualizados; cobertura 21/23; F2.6-14 aberta | `b8132e9` pré-registro; `ca64cca` DOM-06; `3b26fe0` índice; controle e checkpoint desta unidade serão publicados separadamente | Localizar item 14 no escopo físico, pré-registrar arquivos e auditar a próxima fonte |
| 2026-10-19 | Manus — fechamento F2.6-14 e abertura F2.6-15 | F2.6-14 auditada; DOM-06 v0.3.4/índice atualizados; cobertura 22/23; F2.6-15 aberta | `0ebf77a` pré-registro; `6001255`/`25c1768` DOM-06; `afa3ec2` índice; controle e checkpoint desta unidade serão publicados separadamente | Localizar item 15 no escopo físico, pré-registrar arquivos e auditar a última fonte pendente |
| 2026-10-19 | Manus — fechamento F2.6-15 e transição para F3.1 | F2.6-15 auditada; DOM-06 v0.3.5/índice atualizados; cobertura 23/23; F2.6 encerrada como auditoria de fontes | `12973d0` pré-registro; `272a10c` DOM-06; `1548201` índice; controle e checkpoint desta unidade serão publicados separadamente | Iniciar F3.1: consolidar fontes do domínio prioritário 1 |
| 2026-10-19 | Manus — fechamento F3.1/DOM-01/E002 | Cinco artefatos L001-02 auditados; hashes 5/5; DOM-01 v0.3.1 e índice atualizados; alegação de POC mantida como não verificada; fontes brutas intactas | `e268a19` pré-registro; `ca27fd1` classificação; `2aa36f6` DOM-01; `b61fda9` índice; `337dff6` checkpoint; controle `f69f99a` | E003/L001-03 foi pré-registrada e auditada; ver a linha seguinte |
| 2026-10-19 | Manus — fechamento F3.1/DOM-01/E003 | Cinco artefatos L001-03 auditados; hashes 5/5; grade visual mantida como conceito/referência relatada, sem algoritmo/CRS; DOM-01 v0.3.2, DOM-02 v0.1.1 e índice atualizados; fontes brutas intactas | `c839662` pré-registro; `e0182a1` classificação; `54a5a96` DOM-01; `c915e1c` DOM-02; `1330b49` índice; `445b222` fechamento; este controle em commit próprio | Pré-registrar `KNOWLEDGE/info/20260422_165745_ARC - Autenticação Recessiva Contextual com inferência Bayesiana - Manus/` como E004/L001-04 antes de ler conteúdo |
| 2026-10-20 | Manus — fechamento F3.1/DOM-01/E004 | Quatro artefatos L001-04 auditados; hashes 4/4; ARC/Bayes, simulador Ktor/Vue e integração Android mantidos como proposta/código transcrito; literais sensíveis redigidos; fontes brutas intactas | `22c83ac` pré-registro; `4a5668c` correção de continuidade; `f8801bb` classificação; `bf632be` DOM-01; `be58d70` DOM-05; `b2a3649` índice; `c76aec3` fechamento | Pré-registrar `KNOWLEDGE/johann/20260422_174331_Conhecimento sobre Meshwave, Sofia e módulos ARC-Bayes_ - Manus/` como E005/L001-06 antes de ler conteúdo |

| 2026-10-26 | Manus — fechamento F3.1/DOM-01/E006 | Cinco artefatos L002-02 auditados; hashes 5/5; identificador composto, Geohash/CPA/CLA/cache classificados como plano visual sem schema ou implementação; DOM-01 v0.3.5 e índice atualizados; fontes brutas intactas | `5ba3e9f` classificação; `84fe537` DOM-01; `ecbbb19` índice; `b934e53` checkpoint de fechamento | Pré-registrar `KNOWLEDGE/johann/20260422_175016_SOFIA and MeshWave Ecosystem Overview - Manus/` como E007/L002-04 antes de ler conteúdo |
| 2026-10-26 | Manus — fechamento F3.1/DOM-01/E007 | Quatro artefatos L002-04 auditados, hashes 4/4; reauditoria F2.6-01, sem evidência independente; DOM-01 v0.3.6/índice atualizados; truncamento e ausência de API/teste/integração preservados; fontes brutas intactas | `411671a` classificação; `17869b4` DOM-01; `3940767`/`8fba35b` índice; `93916a6` correção; `f4df418` checkpoint; governança nova `a32cd3e` chegou após a leitura; este controle em commit próprio | Reconciliar a fila F3.1 e definir próximo contato ID/caminho; depois claim exclusivo e pré-registro antes de ler |
| 2026-10-26 | Manus — fechamento documental F3.2 | Matriz arqueológica v0.2.0 (A-01–A-17), comparação de DOM-01–DOM-06; fontes primárias não reabertas; F3.2 concluída sem validação técnica global | `e504150` matriz; `f43dedc`, `1aaf728`, `b633258` índice; `a1d0f29` controle/fechamento | Delimitar um escopo de código/imagem F3.3 com DOM-03 e escopo F2.3; exigir claim e pré-registro antes de abrir fonte |
| 2026-10-27 | Manus — abertura F3.3/ID-229 | Contato ID 229 selecionado para investigar DOM-03 §14.12; quatro artefatos pré-registrados, 133.621 bytes, hashes SHA-256 4/4; leitura semântica pendente | `edd2262` claim exclusivo ativo; `38876c9` pré-registro; este controle em commit próprio | Auditar somente os quatro artefatos reivindicados; não executar código nem seguir links |
| 2026-10-27 | Manus — fechamento F3.3/ID-229 | Quatro artefatos auditados e hashes 4/4 revalidados; classificação/DOM-03/índice atualizados; script completo, versão, teste e encaminhamento não confirmados; claim encerrado; DOM-03 §14.12 continua aberto | `38ea48a` classificação; `623d911` DOM-03; `593a497` índice; `5bf470e` controle pré-fechamento; checkpoint, índice final, controle e claim neste commit | Reconciliar `BCE/fontes/INVENTARIO_FONTES.md`/`.csv` e DOM-03 §14.12; selecionar um único próximo caminho e publicar claim/pré-registro antes de ler |
| 2026-10-28 | Manus — retomada e reconciliação F3.3 | `origin/main` sem commits após `c92ea04`; nenhum claim ativo; 12/12 caminhos do escopo F2.3 já processados; ID-229 concluído; não há próximo contato único designado; nenhuma fonte bruta aberta | Checkpoint de reconciliação e atualização do controle neste commit | Aguardar seleção/aprovação de um caminho físico novo para DOM-03 §14.12; só então publicar claim e pré-registro |


## Lote F1.5 registrado antes da leitura — catálogo de código

Registro prévio realizado em 2026-10-08, antes da leitura dos `content.txt`, `code_blocks.txt`, `links.txt` e imagens brutas para esta unidade. Escopo fechado: fontes dos Lotes 001–003 nas classificações existentes. A fonte `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus` aparece em L001-05 e L003-10; será analisada uma vez como fonte física e relacionada às duas entradas históricas.

### Lote 001
1. `KNOWLEDGE/info/20260422_171119_O que é o projeto Meshwave_ - Manus`
2. `KNOWLEDGE/info/20260422_165052_Fonte para Arquitetura e Operação da Rede MeshWave - Manus`
3. `KNOWLEDGE/info/20260422_165701_Hierarquia de CLA Continental e Roteamento - Manus`
4. `KNOWLEDGE/info/20260422_165745_ARC - Autenticação Recessiva Contextual com inferência Bayesiana - Manus`
5. `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus`
6. `KNOWLEDGE/johann/20260422_174331_Conhecimento sobre Meshwave, Sofia e módulos ARC-Bayes_ - Manus`

### Lote 002
1. `KNOWLEDGE/info/20260422_173855_Identificador Único do Equipamento na Rede - Manus`
2. `KNOWLEDGE/info/20260422_174130_Definição do identificador único do equipamento na rede - Manus`
3. `KNOWLEDGE/info/20260422_174348_Complementar Módulos Faltantes do Diagrama de Implantação - Manus`
4. `KNOWLEDGE/johann/20260422_175016_SOFIA and MeshWave Ecosystem Overview - Manus`
5. `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus`

### Lote 003
1. `KNOWLEDGE/andressa/20260422_162449_Desenvolvimento do Aplicativo MeshWave para Android - Manus`
2. `KNOWLEDGE/andressa/20260422_161744_Title unclear without content - Manus`
3. `KNOWLEDGE/andressa/20260422_161931_Como acessar e concluir missões na API Sofia - Manus`
4. `KNOWLEDGE/dinecy/20260422_171255_Diretrizes para execução da tarefa no Sofia API - Manus`
5. `KNOWLEDGE/dinelson/20260422_154208_Sistema de Persistência e Sincronização para Agentes Manus - Manus`
6. `KNOWLEDGE/filipe/20260422_164903_Instruções para a missão via Sofia API - Manus`
7. `KNOWLEDGE/filipe/20260422_165238_Criar interface para projeto no Android Studio - Manus`
8. `KNOWLEDGE/info/20260422_170852_Prosseguimento no Projeto Android Bluetooth - Manus`
9. `KNOWLEDGE/info/20260422_172056_Análise e continuidade sobre dispositivos Android antigos - Manus`
10. `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus` — mesma fonte física de L001-05
11. `KNOWLEDGE/iury/20260422_161704_Access Sofia API to Receive and Complete Missions - Manus`
12. `KNOWLEDGE/iury/20260422_161913_Instruções para a Tarefa no Sofia API Oráculo - Manus`
13. `KNOWLEDGE/iury/20260422_162213_Resource Not Found Error in Android Build - Manus`
14. `KNOWLEDGE/iury/20260422_162301_Resource Not Found Error in Android Build Process - Manus`
15. `KNOWLEDGE/omaci2008/20260422_173034_Melhor forma de criar DIDs para rede mesh global - Manus` — caminho físico confirmado; registro anterior usava `nadir/`.
16. `KNOWLEDGE/natalia/20260422_171420_Instruções para Missão via Sofia API Manual - Manus`
17. `KNOWLEDGE/natalia/20260422_171728_Erro no Prototipo Android_ Análise dos Arquivos - Manus`
18. `KNOWLEDGE/meshwave65/20260422_Analise do erro com arquivos do projeto Android - Manus`
19. `KNOWLEDGE/iury/20260422_161432_Como sincronizar repositório local com GitHub via SSH - Manus`

Nenhum conteúdo bruto foi lido ao criar este registro. Próxima ação: processar os artefatos listados sem modificá-los; descrever códigos e arquivos anexos por evidência, nunca copiar segredos.


## Resultado da unidade F1.5 — catálogo de código

- **Escopo concluído:** 30 referências dos Lotes 001–003, correspondentes a **29 diretórios físicos únicos**; `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus` aparece em L001-05 e L003-10 e foi analisada uma única vez.
- **Resultado:** nenhum código executável anexado foi confirmado; nenhuma das 29 fontes demonstrou de forma verificável build, teste, execução bem-sucedida, upload ou produção. Em 15/29 há material code-like em transcrição (inclui comandos e fragmentos); três fontes contêm blocos relativamente substanciais, ainda sem comprovação de aplicação/compilação/execução. Uma fonte tem captura explícita de build Android falho com 16 erros.
- **Limitação explícita:** no conjunto `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus`, o agente de análise reportou não conseguir ler integralmente os arquivos longos `content.txt`/`code_blocks.txt` devido a limites de leitura. A classificação é parcial nessa fonte, indicada como lacuna no catálogo; não se inferiu conteúdo ausente.
- **Conflitos:** cartões de interface/declarações de conclusão versus falta de evidência técnica; alegações de protótipo funcional versus erros, trechos incompletos e testes futuros; versões divergentes de launcher/worker Python, AGP Android, formato de DID e fluxo de API/upload.
- **Material sensível:** duas fontes sinalizaram referências a identificador de conta/host/caminho local com nome de usuário e a identificador pessoal de contato. Nenhum valor foi copiado; os resultados não indicaram token, senha ou chave privada reproduzidos. Tratar dados pessoais com restrição e, caso credenciais reais sejam encontradas em outra revisão, promover rotação/revogação sem reproduzir valores.
- **Fontes lidas:** documentos mandatórios `ORIENTACAO_AGENTES.md`, `CONTROLE_MESTRE.md`, `INDICE_CURATORIAL.md`, `REGISTRO_DECISOES.md`; checkpoint mais recente `BCE/sessoes/2026-10-08_f1-4.md`; inventários `BCE/fontes/INVENTARIO_FONTES.csv` e `.md`; template `BCE/temas/_TEMPLATE.md`; classificações `CLASSIFICACAO_LOTE_001.md` a `_003.md`; nos 29 diretórios físicos, `content.txt`, `code_blocks.txt`, `links.txt` e imagens associadas, observada a limitação explicitada acima.
- **Arquivos alterados/criados nesta unidade:** `BCE/CONTROLE_MESTRE.md`, `BCE/fontes/CATALOGO_CODIGO_E_IMPLEMENTACAO_LOTES_001_003.md`, `BCE/INDICE_CURATORIAL.md` e checkpoint próprio em `BCE/sessoes/2026-10-08_f1-5.md`.
- **Commits de conteúdo/índice já publicados:** `cae17ce` (registro prévio dos caminhos), `53f32ca` (catálogo F1.5), `75f4af5` (índice). O controle e o checkpoint desta sessão serão publicados em commits próprios imediatamente após esta atualização.
- **Impedimentos:** nenhum para iniciar F1.6; a leitura incompleta da fonte longa permanece registrada como lacuna do F1.5 e deve ser retomada em validação de proveniência/reprodução se esse conjunto se tornar prioritário.
- **Próximo passo inequívoco:** iniciar F1.6 examinando `links.txt` dos 29 diretórios físicos únicos já listados no registro prévio desta unidade; criar o mapa de URLs/referências com repetição, tipo, origem, destino textual e estado de verificação, sem assumir que presença de URL valida seu conteúdo; atualizar `BCE/INDICE_CURATORIAL.md` e o controle mestre.


## Lote F1.6 registrado antes da leitura — mapa de links

Registro prévio em 2026-10-08. O escopo de F1.6 reutiliza, sem ampliação, os mesmos **29 diretórios físicos únicos** enumerados individualmente nas seções de Lote 001, Lote 002 e Lote 003 sob `Lote F1.5 registrado antes da leitura` (linhas imediatamente anteriores neste arquivo). Cada diretório será avaliado pelo seu `links.txt`; arquivos ausentes/vazios serão registrados como tal. Nenhum `links.txt` bruto foi aberto ao realizar este registro.

Critérios: registrar a referência exatamente sem reproduzir credenciais ou dados pessoais; distinguir URL literal, texto de URL truncado, redirecionador, link interno e arquivo local; detectar ocorrências repetidas entre fontes; classificar destino/tipo e estado de verificação (não verificado, acessível, redirecionamento identificado, falha, bloqueado por risco/credencial ou não confirmado). Para links web, só fazer requisições de leitura sem autenticação a endereços públicos; não seguir URLs contendo tokens, assinaturas, identificadores pessoais ou parâmetros de acesso, e não enviar dados a formulários/endpoints. Presença do link ou miniatura/captura não valida o conteúdo do destino.

## Resultado da unidade F1.6 — mapa de links

- **Escopo concluído:** 29 diretórios físicos únicos pré-registrados em `BCE/fontes/ESCOPO_LINKS_F1_6.md`; 30 referências de lote, com a fonte repetida contada uma vez.
- **Resultado:** 13 `links.txt` não vazios, 16 vazios, nenhum ausente; 27 ocorrências de URL e 18 referências distintas. A estimativa F1.5 anterior (14 fontes/≈28 URLs) foi reconciliada por contagem direta.
- **Verificação:** 11 destinos receberam HEAD público sem autenticação: 6 respostas 200, 2 respostas 301/302, 2 respostas 403/404 e 1 falha de rede. Os códigos HTTP não validam conteúdo. Quatro redirecionadores Google com IDs opacos, seis links de ação de subscrição, localhost e o caminho GitHub truncado não foram seguidos/consultados; nenhum dado foi enviado.
- **Conflito de proveniência resolvido documentalmente:** `nadir/` não existe no checkout; inventário CSV, catálogo F1.5 e checkout confirmam `KNOWLEDGE/omaci2008/20260422_173034_Melhor forma de criar DIDs para rede mesh global - Manus`. Controle e classificação L003 corrigidos; fonte bruta intacta.
- **Fontes lidas nesta retomada:** orientações, controle, índice, registro de decisões, checkpoint F1.5, inventários `.csv`/`.md`, catálogo F1.5, classificação L003 e os 29 `links.txt`. Outros artefatos brutos foram cobertos pela F1.5 e consultados apenas via inventários curatoriais.
- **Arquivos criados/alterados:** `BCE/fontes/ESCOPO_LINKS_F1_6.md`, `BCE/fontes/CATALOGO_LINKS_LOTES_001_003.md`, `BCE/INDICE_CURATORIAL.md`, `BCE/fontes/CLASSIFICACAO_LOTE_003.md`, `BCE/fontes/CATALOGO_CODIGO_E_IMPLEMENTACAO_LOTES_001_003.md`, `BCE/sessoes/2026-10-08_f1-6.md` e este controle. Nenhum arquivo em `KNOWLEDGE/` foi alterado.
- **Commits publicados antes deste controle:** `e256d43`, `c323b74`, `381391b`, `d59ea96`, `b935cc0`, `872b27c`, `95a5dfd`; este controle será commitado/push em unidade própria.
- **Último ponto concluído:** F1.6. **Próximo passo exato:** iniciar F1.7 com os artefatos indicados na tabela de estado atual; sintetizar relatório de lacunas/qualidade com evidências e prioridades, indexar e atualizar controle antes de considerar F1.7 concluída.
- **Impedimentos:** nenhum operacional. A leitura parcial da transcrição Johann na F1.5 permanece explicitada nos catálogos/checkpoints.

## Resultado da unidade F1.7 — lacunas e qualidade

- **Escopo:** síntese dos documentos `BCE/fontes/CLASSIFICACAO_LOTE_001.md`–`_003.md`, `BCE/artefatos/INDICE_IMAGENS_E_DIAGRAMAS.md`, catálogos F1.5/F1.6, inventários `.md`/`.csv`, orientação, índice, decisões, template e checkpoint F1.6. Não foram reabertos os arquivos brutos dos 273 conjuntos.
- **Cobertura:** 30 referências dos lotes correspondem a 29 caminhos físicos únicos, de 273 conjuntos no inventário (10,62%); 244 não receberam a mesma análise semântica. A amostra prioritária não é estatística nem permite generalizar qualidade ou funcionamento.
- **Qualidade:** 0/29 fontes do catálogo F1.5 demonstram código executável anexado ou resultado positivo verificável de build/teste/execução/upload/produção; a conclusão vale somente para os artefatos revisados. F1.4 cobre 35 imagens em 19 fontes e não confirma OCR/licenças em geral; o ≈52 estimado pela F1.5 abrange outra população e não foi reconciliado. F1.6 registra 27 ocorrências de URL, mas respostas HEAD não validam conteúdo.
- **Lacunas prioritárias registradas:** cobertura; proveniência/reprodutibilidade; contratos/API SOFIA; identidade/roteamento; segurança/privacidade; Android; imagens/licenças/OCR; links; duplicação/cronologia; separação de contexto externo. O relatório fornece evidência, impacto, ação verificável e estado para cada uma.
- **Conflitos preservados:** rótulos de conclusão versus erros/créditos/artefatos ausentes; código de transcript versus execução não demonstrada; divergências de versão/endpoints/DID; sobreposição temática sem duplicata comprovada. O caminho DID `omaci2008/` permanece como o caminho físico corrigido. DEC-BCE-008 e DEC-BCE-009 permanecem pendentes de validação.
- **Arquivos criados/alterados:** `BCE/fontes/RELATORIO_LACUNAS_E_QUALIDADE_F1_7.md`, `BCE/INDICE_CURATORIAL.md`, `BCE/sessoes/2026-10-08_f1-7.md` e este controle. Nenhum arquivo em `KNOWLEDGE/` foi alterado.
- **Commits de conteúdo/índice/checkpoint já publicados:** `2c8f3d5` relatório; `5536213` índice; `b9d1539` checkpoint. Este controle mestre será commitado e enviado em unidade própria.
- **Próximo passo inequívoco:** F2.1 — revisar e aprofundar o documento DOM-01 já existente em `BCE/temas/visao-geral-ecossistema-meshwave.md`, confrontando-o com o relatório F1.7, classificações e fontes primárias selecionadas. Manter DOM-01 provisório até ampliar a cobertura relevante; não declarar as lacunas F1.7 resolvidas pelo início de F2.
- **Impedimentos:** nenhum operacional; lacunas de cobertura e validação técnica continuam abertas conforme o relatório.

## Resultado da unidade F2.6-09 — auditoria canônica

- **Escopo e evidência:** leitura integral dos artefatos do item 9, com cópias temporárias sanitizadas/agrupadas para análise textual e inspeção de `FULL.png`. Quatro arquivos, 249.203 bytes; hashes 4/4 iguais ao pré-registro. Nenhum link seguido, código executado, API chamada ou arquivo bruto alterado.
- **Achados:** transcript narra travessia de `00_Consolidated_Reports` e início de `01_MESH WAVE`, com alegações de criação/renomeação de registros no SOFIA DB. A captura mostra créditos esgotados/parada em 3/4 e também reprodução concluída. Nenhuma gravação, renomeação, conclusão ou implementação foi confirmada; “CPA” é apenas rótulo no material.
- **Sensibilidade:** nenhuma chave rotulada ou prefixo conhecido de token foi detectado; 80 strings longas não rotuladas foram mascaradas em cópias temporárias, sem classificação individual e sem reproduzir valores. A fonte não foi declarada livre de segredos.
- **Arquivos/commits:** DOM-06 v0.2.9 (`97dea42`), índice (`a39441b`), checkpoint de fechamento F2.6-09 (`f186adc`) e este controle. Nenhum arquivo de `KNOWLEDGE/` foi modificado.
- **Próximo passo inequívoco:** pré-registrar F2.6-10 em `KNOWLEDGE/dinelson/20260422_154718_Instruções para Execução da Missão com Sistema Remoto - Manus/`, publicar o checkpoint de abertura e atualizar o controle antes de ler o conteúdo.
- **Conflitos/lacunas/impedimentos:** C06-19/20; conclusão e persistência não confirmadas; itens 10–15 ainda aguardam auditoria canônica. Sem impedimento operacional.


## Atualização lateral — SOFIA/SCP (2026-11-24)

- **Registro:** `BCE/sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md`.
- **Documento temático atualizado:** `BCE/temas/sofia-agentes-missoes-e-oraculo.md`, DOM-06 v0.3.7, seção 18.
- **Conteúdo:** princípio de seleção oportunista por menor custo suficiente; planos com provedores/conectores configuráveis; candidatos de automação de navegador ainda não homologados; TinyFish não adotado; SCP original como fonte de verdade dos agentes; Sandbox como espelho read-only sem credenciais; elegibilidade por saldo conhecido sem corte arbitrário de 60 segundos; objetivo de duas provas de execução automática.
- **Estado:** decisões e requisitos registrados; implementação e duas provas permanecem pendentes. A consulta ao banco Sandbox expirou. Nenhuma missão foi declarada concluída.
- **Limite:** esta atualização é documental e lateral; não altera o próximo item nem a fila principal de curadoria BCE, e não substitui OR/FOR/TR/Blueprint/Checkpoint/Handoff canônicos do SCP.
- **Commits desta unidade:** checkpoint inicial `2bacedad`; DOM-06 §18 `170cb891`; índice `1aad4287`; controle mestre `4dcab4ef`. Correções de contagem/histórico/índice foram registradas em commits subsequentes; consultar o histórico Git para a cadeia completa.

- **Regra de continuidade adotada:** DEC-BCE-011 determina persistir conversas relevantes fora de missões por checkpoint BCE, com atualização do tema, índice e controle quando aplicável; orientação em `BCE/ORIENTACAO_AGENTES.md` §3.3.


## Atualização lateral — DOM-17: expansão por aquisição e integração de ativos digitais (2026-11-26)

- **Documento criado:** `BCE/temas/estrategia-expansao-aquisicao-integracao-ativos-digitais-comunidades.md`, DOM-17 v0.1.0, status `EM_CURADORIA`.
- **Escopo:** estratégia MeshWave de aquisição, licenciamento, parceria, reativação e integração de produtos digitais e comunidades preexistentes, visando incorporar nós operacionais. A métrica central é custo por nó operacional efetivamente incorporado.
- **Jardim do Éden:** registrado como caso estratégico, não como finalidade comercial isolada. A referência histórica superior a 15 milhões de downloads foi marcada como informada pelo responsável e ainda não auditada. Relações com MIA-D e UMS registradas com limites explícitos.
- **Exemplo de comunidade persistente:** Commandos: Behind Enemy Lines, citado pelo responsável; exemplo ilustrativo, não oportunidade de aquisição avaliada.
- **Limites:** 1% de processamento e 1% de armazenamento permanecem hipótese inicial de modelagem. Participação em recursos deve ser autorizada, configurável e revogável. Nenhuma fonte bruta, licença, contrato, código ou métrica histórica foi auditada nesta atualização.
- **Arquivos:** DOM-17, índice curatorial e checkpoint `BCE/sessoes/2026-11-26_dom17-estrategia-expansao-ativos-digitais.md`.
- **Commits:** DOM-17 `e94de26818562d16f0eefdb175733cb80bbb65b9`; índice `e40d6d43f51f138fce8f74a2c1f7b8a7bb147fe6`; checkpoint `3844429a7e9bbef08dc0c43a7ef97ffaa8594cae`; este controle mestre será commitado em unidade própria.
- **Próximo passo lateral:** pesquisar o corpus BCE e inventário `KNOWLEDGE/` por Jardim do Éden, SimCity, MIA-D, jogos, comunidades, aquisição, parcerias e distribuição; identificar caminhos físicos antes de abrir fontes.
- **Continuidade:** esta atualização não altera o item principal F3.3-COORD-008 nem a fila/locks da curadoria profunda.



- **Ajustes de referências cruzadas:** DOM-20 §18 (`9c277df`), DOM-22 (`40ce64e`, `8b9edc9`) e DOM-23 (`157d841`) apontam para o conteúdo canônico do DOM-24; detalhes permanecem concentrados no DOM-24.
- **Regra documental vigente:** [DEC-BCE-013](REGISTRO_DECISOES.md#dec-bce-013-adotar-fonte-canônica-única-e-referências-cruzadas-hipertextuais), operacionalizada em [ORIENTACAO_AGENTES.md §7.1](ORIENTACAO_AGENTES.md#71-regra-de-fonte-canonica-e-hipertexto-documental), no [_TEMPLATE.md §15](temas/_TEMPLATE.md#15-relações-com-outros-documentos) e na [skill de curadoria](../skills/meshwave-bce-curation/SKILL.md).

## Atualização lateral — DOM-24 (2026-11-27)

- **Fonte canônica:** [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](temas/cooperativa-capacidade-computacional-agentes-ums.md).
- **Referências relacionadas:** [DOM-20 §18 — UMS e cooperativa](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#18-cooperativa-de-capacidade-computacional-e-natureza-interna-da-ums-2026-11-27); [DOM-22 — economia por MeshWalker](temas/economia-centrada-no-meshwalker-carteira-unificada.md#8-documentos-relacionados); [DOM-23 — aferição de serviços](temas/afericao-servicos-qualidade-e-privacidade.md#10-estado-e-próximos-passos).
- **Registro operacional:** SCP-TASK-000007 / PoUW-01; OR-COOP-UMS-001, documento 75, v1. A BCE e o SCP mantêm registros complementares.
- **Checkpoint:** [sessão DOM-24 de 2026-11-27](sessoes/2026-11-27_dom24-cooperativa-capacidade-computacional.md).
- **Regra documental:** [DEC-BCE-013 — fonte canônica única e referências cruzadas](REGISTRO_DECISOES.md#dec-bce-013-adotar-fonte-canônica-única-e-referências-cruzadas-hipertextuais).
- **Continuidade principal:** F3.3-COORD-008 permanece bloqueada após reconciliação sem próximo caminho físico único. Esta atualização lateral não altera a fila nem autoriza leitura de KNOWLEDGE/.


## Atualização lateral — protocolo de despacho e recuperação de agentes (2026-11-28)

- **Checkpoint:** sessão de 2026-11-28 em sessoes/2026-11-28_sofia-dispatch-agent-recovery.md.
- **Fonte canônica:** DOM-06 §19 — reserva, despacho e recuperação.
- **Decisão:** DEC-BCE-014.
- **Escopo:** preservar último saldo conhecido quando refresh falha; reservar agente em memória antes de persistir ocupado e enviar; manter missão DISPATCHED até o próprio agente assumir PROGRESS; reconciliar missões paradas por heartbeat; reenviar ao agente saudável ou marcar agente inacessível FAIL e redistribuir; investigar causa separadamente e encaminhar à verificação humana quando necessário.
- **Implementação:** PR #39 (fbccbe4) integrado e deploy LIVE. Pool periódico e remoção do veto de 60 segundos para snapshots conhecidos estão no código; protocolo integral de reserva pré-envio, DISPATCHED/PROGRESS, heartbeat, reenvio, FAIL e redispatch ainda precisa de auditoria e teste. Não reprocessar missões #46 ou #63 como validação implícita.
- **Continuidade:** atualização lateral; não altera fila principal F3.3-COORD-008 nem locks de curadoria.

## Continuidade — auditoria estática do despacho SCP (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-01.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0003.md`.
- Evidência: preservação do saldo conhecido confirmada no código; divergências estáticas no ciclo de reserva, `DISPATCHED`/`PROGRESS`, tratamento de erro externo e reconciliação heartbeat. Nenhum teste real/dispatch foi realizado.
- Próximo passo: auditar schema, rotas/callbacks e todos os escritores de status; depois definir patch mínimo e testes de concorrência/recuperação.


## Continuidade — heartbeat e aceite autenticado (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-02.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0004.md`.
- Achados: rota heartbeat pública no router sem autenticação de agente visível; monitoramento passivo; atualização documental Manus não é aceite; schema sem lease/ack/tentativas dedicados. Confirmar middleware externo antes de classificar exposição como explorável.
- Próximo passo: verificar autenticação global/middleware e mecanismo de aceite real do executor antes de propor alteração.


## Continuidade — catálogo de status e autenticação do heartbeat (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-03.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0005.md`.
- Produção Supabase: catálogo real sem `DISPATCHED`.
- Código SCP: heartbeat é `publicProcedure`, sem autenticação de usuário/agente na camada tRPC; atualiza timestamp por ID. Não usar como prova de saúde até substituir por mecanismo autenticado/verificável.


## Continuidade — interface pública de agentes (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-04.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0006.md`.
- Achado: `/api/public/*` é deliberadamente sem OAuth e usa IDs como identificadores; handlers de heartbeat/status/mensagem não autenticam o agente. Não usar como prova de aceite ou saúde. `/api/internal/task-dispatch` permanece protegido por `SOFIA_DISPATCH_SECRET`.
- Próximo passo: mapear consumidores da API pública e desenhar autenticação por agente + autorização por missão antes de migração compatível.


## Continuidade — impacto da API pública legada (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-05.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0007.md`.
- Achados: API pública permite heartbeat/status por ID, mensagens com senderId forjado e leitura de tarefas/mensagens/subtarefas; GET de agente sanitiza tokens Manus corretamente. Consumidores atuais ainda não mapeados.
- Próximo passo: inventariar clients e projetar migração autenticada com autorização por agente/missão e testes IDOR.


## Continuidade — elegibilidade versus saúde de conexão (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-06.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0008.md`.
- Achado: pool/UI confiam no status online sem heartbeat recente; API pública pode forjar heartbeat/status; erro de criação externa não torna agente indisponível. O cenário relatado é estruturalmente possível.
- Próximo passo: separar saldo conhecido, saúde verificada, conexão e ocupação/lease na elegibilidade.


## Continuidade — contrato Manus v2 e aceite do executor (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-07.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0009.md`.
- Decisão técnica derivada: `task_id` não é aceite; aguardar `running` confirmado via detail/status_update. `task_created` webhook só confirma criação. Timeout de POST requer reconciliação por marcador único antes de retry; não repetir cegamente.
- Webhooks Manus exigem RSA-SHA256, timestamp de 5 minutos e deduplicação.
- Schema atual de agente não tem FAIL; exige migration do enum.
- Próximo passo: fechar contrato/estados/lease e testes antes de editar o fluxo.


## Continuidade — registro automático de webhooks Manus v2 (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-08.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0010.md`.
- `webhook.create`/`webhook.list` permitem automatizar registro e evitar dependência exclusiva de cadastro manual. Evento `task_created` recupera task_id, mas `running` deve ser confirmado separadamente. Nenhuma webhook criada.


## Continuidade — proposta técnica do ciclo de despacho (2026-11-28)

- Checkpoint: `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-design-01.md`.
- Operational Report: `SofiaControlPanel/governance/operational_reports/OR-20261128-0011.md`.
- Estado: proposta técnica, sem alteração de código/migration/banco.
- Pendências antes de implementar: limiar de inacessibilidade, semântica de Manus `waiting` e consumidores externos de `/api/public/*`.


## Continuidade lateral — inventário de consumidores da API pública SCP (2026-11-28)

- Fonte temática canônica: `BCE/temas/sofia-agentes-missoes-e-oraculo.md` §19.15, DOM-06 v0.3.13.
- Checkpoint: `BCE/sessoes/2026-11-28_sofia-public-api-consumer-audit-01.md`.
- Evidência: API pública montada em `/api/public`, concebida para agentes externos sem OAuth; buscas SCP/engines não identificaram consumidores internos; logs Render disponíveis sem linhas para os paths, com cobertura/retensão não comprovadas.
- Estado: consumidores externos DESCONHECIDOS; nenhuma conclusão de ausência de uso.
- Decisão operacional: preservar as rotas até inventário mais amplo e plano de migração compatível; nenhuma mudança funcional executada.
- Próximo passo: buscar referências em outros repositórios MeshWave/documentação de clientes e avaliar cobertura de access logs. Esta atualização lateral não altera a fila principal F3.3.


## Continuidade lateral — identidade Manus–SCP e persistência de artefatos (2026-11-28)

- Fonte temática canônica: `BCE/temas/sofia-agentes-missoes-e-oraculo.md` §19.16, DOM-06 v0.3.14.
- Checkpoint: `BCE/sessoes/2026-11-28_sofia-manus-artifact-persistence-01.md`.
- Fatos documentados: webhooks Manus v2 assinados RSA-SHA256; task_stopped pode incluir anexos; task.listMessages expõe anexos durante o ciclo e URLs temporárias; caminho da sandbox não é endereço baixável.
- Proposta: SCP associa previamente task_id a agente/usuário/missão/conta Manus, valida webhook, deduplica evento, recupera anexos e grava no Storage privado do usuário.
- Limites: assinatura autentica webhook Manus, não chamadas arbitrárias do agente; endpoint de upload progressivo, mecanismo de callback por arquivo e integração de Storage existente no SCP ainda não foram confirmados.
- Próximo passo: inspecionar código SCP e SWE para localizar consulta de anexos e upload já existente; depois testar geração, download via API, gravação privada e integridade. Nenhuma configuração, código, credencial, Storage ou missão foi alterada. Fila principal F3.3 permanece intacta.


## Continuidade lateral — implementação de persistência de artefatos Manus (29/11/2026 UTC)

- Fonte temática canônica: `BCE/temas/sofia-agentes-missoes-e-oraculo.md` §19.16, DOM-06 v0.3.15.
- Checkpoint: `BCE/sessoes/2026-11-28_sofia-manus-artifact-persistence-implementation-01.md`.
- SCP implementa recuperação de `assistant_message.attachments[]` via `task.listMessages` e gravação no bucket privado `sofia-controlpanel-artifacts`, path `users/{ownerId}/tasks/{taskId}/artifacts/`.
- O agente não recebe credencial SCP nem escolhe bucket/diretório. SCP deriva proprietário/agente/tarefa do registro local, baixa URL Manus temporária, calcula SHA-256, deduplica por UIDs e oferece download por URL assinada.
- Bucket verificado privado, MIME sem restrição, limite 20 MB. Nenhum objeto de artefato foi criado ainda; missão 63 não foi usada como teste e missão 64 não foi despachada.
- Código: commits `19faae0`, `8202a7a`; workflow GitHub ajustado no commit `d0f9fb3` para pushes diretos na main. Deploy Render do commit `8202a7a` chegou a live; teste ponta a ponta e confirmação dos testes GitHub ainda pendentes.
- Próximo passo: após TR correto e validado da missão 64, executar teste controlado e verificar objeto, tamanho, hash e download privado. Fila principal F3.3 preservada.


## Registro lateral — Workspace Operacional Federado do SCP (2026-11-29)

- **Fonte canônica:** `BCE/temas/sofia-agentes-missoes-e-oraculo.md`, DOM-06 v0.3.16, §19.17.
- **Fronteira de conhecimento:** `BCE/temas/persistencia-memoria-e-base-vetorial.md`, DOM-07, §13.
- **Decisão:** `BCE/REGISTRO_DECISOES.md`, DEC-BCE-015 — adotada como definição conceitual/requisitos; implementação e validação técnica pendentes.
- **Índice:** registro lateral em `BCE/INDICE_CURATORIAL.md`.
- **Checkpoint:** `BCE/sessoes/2026-11-29_workspace-operacional-federado-scp.md`.
- **Commits desta unidade:** checkpoint inicial `de7152d` e fechamento `9c4e853`; DOM-06 conteúdo `11457ca` e metadados `b97fcf0`; DOM-07 conteúdo `0a42c57` e versão `487b7fa`; decisão `05ccdc4`; índice `f447569`.
- **Classificação:** arquitetura conceitual; não confirma implementação de Workspace Manager, Resource Registry, Credential Manager, adaptadores, schemas ou montagem pós-login.
- **Fila principal:** F3.3 permanece bloqueada em `MISSION_0011/F3.3-COORD-008`, aguardando seleção/aprovação formal de um único caminho físico. Nenhuma fonte bruta foi aberta e nenhum lock foi criado.
- **Verificação desta atualização lateral:** read-back confirmou DOM-06 v0.3.16, DOM-07 v0.2.1, DEC-BCE-015, índice, controle e checkpoint; hashes finais constam no checkpoint. Atualização lateral concluída. Não avançar a fila F3.3 sem a seleção formal do caminho único.


## Continuidade lateral — fluxo direto na main para o SCP (2026-11-29)

- **Fonte temática:** [DOM-06 §19.18](temas/sofia-agentes-missoes-e-oraculo.md#1918-fluxo-operacional-de-desenvolvimento-e-validacao-do-scp), v0.3.17.
- **Decisão:** [DEC-BCE-016](REGISTRO_DECISOES.md#dec-bce-016--fluxo-direto-na-main-para-evolucao-do-scp) — evolução do repositório `meshwave65/SofiaControlPanel` diretamente na `main`, sem branches/PRs intermediários por padrão; commits pequenos e reversíveis; CI/deploy verificados; aceite funcional pelo responsável.
- **Motivo:** evitar branches não incorporadas e transferir ao responsável revisão técnica que não pode executar; o histórico da `main` preserva pontos estáveis para recuperação.
- **Checkpoint:** [2026-11-29 — fluxo direto na main](sessoes/2026-11-29_scp-fluxo-direto-main.md).
- **Estado:** decisão persistida; não altera a fila de curadoria F3.3.
- **Execução SCP retomada:** correção de recuperação de tarefas-folha em `PROGRESS` aguardando agente foi aplicada diretamente na `main` em quatro commits: `e6e528d`, `9c5eadc`, `4af66f7`, `cd695a2`. CI da branch temporária com conteúdo idêntico passou; deploy Vercel da main `dpl_JATMhrrgKkD2wUySqQBgZ4Y721Xv` está `READY` em produção. Teste funcional ainda pendente.
- **PR #48:** fechado sem merge. A branch temporária permanece no GitHub porque a integração disponível não oferece exclusão de branch; commits foram aplicados diretamente na main.
- **Checkpoint atualizado:** [2026-11-29 — fluxo direto na main](sessoes/2026-11-29_scp-fluxo-direto-main.md).
- **Próxima tarefa de execução SCP:** realizar teste funcional controlado da recuperação: tarefa-folha em `PROGRESS`, estado explícito `waiting_for_available_agent` ou `waiting_for_pinned_agent`, sem `manusTaskId`; comprovar retorno a `STAGED`, novo despacho e transições seguintes. Não usar `dispatch_pending` como fixture.

## Registro lateral — Modularização lógica interna da SOFIA (2026-11-29)

- **Fonte canônica:** [DOM-06 §19.19](temas/sofia-agentes-missoes-e-oraculo.md#1919-modularizacao-logica-interna-da-sofia), v0.3.18.
- **Referência arquitetural impactada:** [DOM-02](temas/arquitetura-geral-e-implantacao.md), v0.1.3, com hiperlink para a definição canônica.
- **Checkpoint:** [2026-11-29 — modularização lógica interna da SOFIA](sessoes/2026-11-29_sofia-modularizacao-logica.md).
- **Formulação:** SWE e SCP são componentes do mesmo SOFIA; SCP é core de controle/orquestração, não executor. A execução hoje acoplada ao SCP poderá ser fatorada; SExc é nome provisório para o módulo Executor. Autenticação foi citada como possível responsabilidade modular; SAuth é apenas exemplo não aprovado.
- **Classificação e limites:** proposta conceitual em discussão, sem aprovação de implementação. Modularização lógica não determina microsserviços, processos ou deployments independentes. Contratos, fronteiras finais e nomes permanecem em aberto.
- **Persistência e impactos:** DOM-06 atualizado como fonte canônica; DOM-02 atualizado somente com referência cruzada; índice e checkpoint atualizados. DOM-15 não foi alterado porque nenhum contrato de interface foi definido nesta conversa.
- **Execução:** nenhuma alteração em código, repositórios de produto, banco, configuração, infraestrutura ou deploy. A tarefa prioritária SCP 64 permanece inalterada; após este registro lateral, retomar a investigação read-only do fluxo efetivo de upload do SWE e da credencial utilizada.

## Diretriz transversal — estrutura dos DOMs em duas partes (2026-11-29)

- **Definição metodológica:** [ORIENTACAO_AGENTES.md §7.2](ORIENTACAO_AGENTES.md#72-modelo-obrigatorio-em-duas-partes-para-os-doms).
- **Template atualizado:** [temas/_TEMPLATE.md](temas/_TEMPLATE.md).
- **Aplicação inicial:** DOM-06, com Parte I — realidade constatada (AS-IS) e Parte II — visões, propostas e evolução (TO-BE).
- **Princípio:** cada DOM apresenta o conhecimento integral do tema; separa realidade comprovada de visões/propostas, preserva propostas conflitantes e não cria consenso artificial. Decisões conceituais não equivalem a implementação.
- **Checkpoint:** [2026-11-29 — modelo de DOM em duas partes](sessoes/2026-11-29_modelo-dom-duas-partes.md).
- **Estado:** orientação e template publicados; os demais DOMs deverão adotar a estrutura gradualmente em revisões futuras, sem reescrita em massa nem descarte de histórico.


## Atualização lateral — memória institucional de propostas abandonadas (2026-11-29)

- **Diretriz:** cada DOM deve preservar propostas abandonadas, alternativas descartadas, experimentos inconclusivos, caminhos interrompidos e soluções substituídas, com contexto, percurso comprovado, motivo, aprendizados e condições de reconsideração.
- **Orientação:** [ORIENTACAO_AGENTES.md §7.2](ORIENTACAO_AGENTES.md#registro-obrigatorio-de-propostas-abandonadas-e-caminhos-sem-saida).
- **Template:** [_TEMPLATE.md §11](temas/_TEMPLATE.md#11-propostas-abandonadas-alternativas-descartadas-e-caminhos-sem-saida).
- **Primeira aplicação:** [DOM-06 §19.20](temas/sofia-agentes-missoes-e-oraculo.md#1920-propostas-abandonadas-e-caminhos-sem-saida--inventario-pendente). A seção existe, mas o inventário histórico ainda não foi auditado; não se afirma inexistência de casos.
- **Checkpoint:** [2026-11-29 — memória institucional de caminhos abandonados](sessoes/2026-11-29_memoria-institucional-caminhos-abandonados.md).
- **Limites:** nenhuma proposta histórica foi classificada como abandonada nesta atualização sem auditoria individual; nenhuma implementação, prioridade operacional ou fila de curadoria foi alterada.


## Atualização lateral — isolamento operacional das UMS e pacote MWN (2026-12-06)

- **Fonte canônica:** [DOM-20 §19 — Isolamento operacional das UMS e pacote MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).
- **Documento relacionado:** [DOM-24 §5 — Natureza e limites da UMS no modelo cooperativo](temas/cooperativa-capacidade-computacional-agentes-ums.md#5-natureza-e-limites-da-ums-no-modelo-cooperativo), atualizado apenas com contexto mínimo e link canônico.
- **Decisão:** [DEC-BCE-021](REGISTRO_DECISOES.md#dec-bce-021--isolamento-operacional-das-ums-e-circulacao-externa-exclusivamente-por-mwn).
- **Índice:** DOM-20, DOM-24 e GOV-04 atualizados para refletir a nova decisão e a fonte canônica única.
- **Commits:** DOM-20 `c998ce7`; DOM-24 `a43be64`; índice `d5351e8`; decisão `9949347`; checkpoint `c7eff8d`.
- **Síntese:** UMS é pessoal, não transferível entre carteiras de participantes e permanece dentro do ecossistema. O Gateway MW-Ex executa a conversão UMS→MWN; apenas MWN atravessa a fronteira e circula externamente. MW-Ex não é marketplace nem realiza liquidação financeira de acordos privados. A reconversão MWN→UMS no destino permanece condicionada às funcionalidades disponíveis. Convenção terminológica: conversão UMS→MWN; reconversão MWN→UMS.
- **Classificação:** clarificação conceitual/arquitetural do responsável; auditoria de implementação não realizada. Nenhuma fonte bruta de KNOWLEDGE foi aberta.
- **Recontextualização:** o assunto lateral foi registrado e o tema principal da conversa foi restaurado: preparação da primeira conversa exploratória com Velox Group e mapeamento de cenários de parceria, especialmente infraestrutura/carteiras UMS/MWN, preservando a governança econômica MeshWave.
- **Fila principal da BCE:** F3.3/MISSION_0011 permanece inalterada e bloqueada aguardando seleção/aprovação formal de um único caminho físico. A prioridade operacional SCP registrada acima também permanece inalterada.
- **Próximo passo conversacional:** retomar a preparação da conversa exploratória com Velox Group a partir da arquitetura UMS/MWN consolidada.


### Convenção terminológica UMS/MWN — 2026-12-06

A nomenclatura oficial é direcional e assimétrica: **conversão** significa UMS→MWN; **reconversão** significa MWN→UMS. Não usar “conversão de MWN em UMS”, “conversão inversa” ou “conversão de retorno”. A analogia do ouro ajuda a explicar que a reconversão é retorno à representação interna, não nova criação de UMS. A definição completa consta do DOM-20 §19.7.


## Atualização lateral — 2026-12-14 — princípio “Menos é mais”

- **Fonte canônica:** [DOM-06 §19.26](temas/sofia-agentes-missoes-e-oraculo.md#1926-menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos-2026-12-14).
- **Decisão:** [DEC-BCE-023](REGISTRO_DECISOES.md#dec-bce-023--menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos).
- **Índice:** DOM-06 atualizado para v0.3.26.
- **Diretriz:** “Menos é mais”. Planejamento e execução proporcionais à necessidade; TR sem complexidade artificial; AP não determina formato/complexidade do FR; FR é o resultado esperado e pode ser mínimo (inclusive um número); entregar o mínimo suficiente e ampliar incrementalmente; evitar consumo e produção sem contribuição ao objetivo.
- **RCFT:** `LIVE_CONTENT/CONTEXTO_ATIVO_DIRETRIZ_SIMPLICIDADE_2026-12-14.md`, criado antes da atualização da BCE.
- **Limites:** atualização documental conceitual. Nenhum código, missão, tarefa, agente, crédito, infraestrutura ou fila operacional foi alterado. A fila principal de curadoria F3.3 permanece inalterada.
- **Próximo passo:** nenhum trabalho técnico foi autorizado por esta atualização. Aplicar a diretriz nas próximas interações e decisões de produto; mudanças técnicas somente quando necessárias e autorizadas.


## Atualização lateral — Ethereum como camada de materialização externa da MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §23 — Ethereum como camada de materialização externa da MWN](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#23-ethereum-como-camada-de-materializacao-externa-da-mwn-2026-12-17).
- **Decisão:** [DEC-BCE-025](REGISTRO_DECISOES.md#dec-bce-025--ethereum-como-camada-de-materializacao-externa-da-mwn).
- **Índice:** DOM-20 atualizado para incluir §§19–23 e o ciclo de materialização Ethereum.
- **Commits:** DOM-20 `c2973bc7bcc76709682bea81e0576cdec3bb5673`; Registro de Decisões `7522be6d2b759880cf42d232b17ebb387f74c807`; Índice Curatorial `926e21110417521da9781a41bdeb31e83ee29f51`.
- **Síntese:** UMS permanece unidade interna de utilidade; MWN empacotada no Gateway ainda não é ERC-20 externalizada. A ordem de externalização inicia o processo de `mint` na Ethereum e a representação criada é enviada à conta do Necowalker em Exchange independente. Não há liquidação fiduciária entre Gateway e Exchange. O `burn` ocorre somente na execução efetiva da reconversão MWN→UMS; depósito no Gateway não equivale a reconversão. A MeshWave garante capacidade operacional interna, não preço, liquidez ou valorização externa.
- **Limites:** atualização conceitual/documental. Não foram implantados contrato ERC-20, integração Ethereum–Gateway, endereço canônico, integração com Exchange ou consenso NECO. Classificação jurídica, enquadramento regulatório e marco tributário permanecem hipóteses para análise; não foram declarados como conclusões oficiais.
- **Nomenclatura:** referências atuais do DOM-20 e do registro de decisões foram atualizadas de MW-Ex para Gateway.
- **Fila principal:** nenhuma missão, tarefa, agente, crédito ou fila operacional foi alterada.


## Atualização lateral — arquitetura híbrida de validadores para operações MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §24](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#24-autorizacao-distribuida-de-operacoes-mwn-e-prioridade-a-validadores-reais-2026-12-17).
- **Decisão:** [DEC-BCE-026](REGISTRO_DECISOES.md#dec-bce-026--arquitetura-hibrida-de-validadores-para-autorizacao-de-operacoes-mwn).
- **Índice curatorial:** atualizado para incluir a diretriz e seus limites.
- **Síntese:** autorização de `mint`/`burn` da MWN concebida em arquitetura híbrida, priorizando nós reais de Necowalkers e admitindo web services/VSNs como complemento. Identidade do validador é separada da infraestrutura executora. PoUW reconhece trabalho efetivamente executado e tecnicamente válido; convocação ou disponibilidade não remuneram por si.
- **Pendências preservadas:** quórum, composição, seleção, substituição, prazos, remuneração, mecanismos criptográficos e relação com o protocolo geral de consenso NECO não foram definidos.
- **Limites:** atualização exclusivamente documental e conceitual. Não houve alteração de código, contrato, Gateway, consenso, seleção operacional ou emissão/queima de MWN. O estado conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.


## Atualização lateral — separação preferencial entre consenso NECO e autorização MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §25](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#25-separacao-preferencial-entre-consenso-neco-e-autorizacao-de-operacoes-mwn--2026-12-17).
- **Decisão:** [DEC-BCE-027](REGISTRO_DECISOES.md#dec-bce-027--separacao-preferencial-entre-consenso-neco-e-autorizacao-mwn).
- **Complemento:** atualiza a DEC-BCE-026. A arquitetura híbrida e a prioridade a nós reais permanecem; acrescenta-se que consenso NECO e autorização MWN devem operar, como regra, com grupos distintos. Um nó validador NECO pode participar da autorização MWN apenas como contingência diante de insuficiência de Necowalkers reais elegíveis.
- **PoUW:** nenhum participante recebe UMS pela mera inclusão em um grupo; é necessário trabalho útil efetivamente executado e tecnicamente válido.
- **Pendências:** critérios e acionamento da contingência, duração da sobreposição, seleção/composição, quórum e relação entre os processos.
- **Limites:** atualização documental e conceitual. Não houve alteração de código, contrato, Gateway, consenso ou operação de emissão/queima MWN. O estado conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.


## Atualização lateral — grupos independentes de autorização para cada operação MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §26](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#26-grupos-de-autorizacao-independentes-para-cada-operacao-mwn--2026-12-17).
- **Decisão:** [DEC-BCE-028](REGISTRO_DECISOES.md#dec-bce-028--grupos-independentes-de-autorizacao-para-cada-operacao-mwn).
- **Complemento:** cada operação de 'mint' e cada operação de 'burn' terá grupo temporário próprio, selecionado dinamicamente e de forma independente, sem compartilhamento automático de composição. A DEC-BCE-027 continua definindo a separação preferencial entre consenso NECO e autorização MWN e a exceção contingencial já registrada.
- **Limites:** atualização exclusivamente conceitual/documental. Não foram alterados código, contrato, Gateway, consenso ou mecanismos operacionais de emissão/queima MWN.


## Atualização lateral — hipóteses exploratórias sobre identificadores MWN e rastreabilidade externa (2026-12-18)

- **RCFT inicial:** `BCE/sessoes/2026-12-18_mwn-identificadores-reutilizaveis-e-rastreabilidade-externa_rcft.md`, criado e publicado antes das alterações temáticas.
- **Fonte canônica:** [DOM-20 §27 — Hipóteses exploratórias: identificadores internos reutilizáveis e rastreabilidade externa](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#27-hipoteses-exploratorias-identificadores-internos-reutilizaveis-e-rastreabilidade-externa--2026-12-18).
- **Índice:** DOM-20 atualizado para apontar §§19–27 e distinguir o conteúdo exploratório do conteúdo conceitual consolidado.
- **Classificação:** hipóteses e possibilidades em discussão; não são definições aprovadas, requisitos, decisões arquiteturais ou autorização de implementação. Nenhuma DEC foi criada.
- **Síntese:** possibilidade de reutilizar identificadores internos livres; liberá-los após MINT externa confirmada; atribuir qualquer identificador livre a MWN que retorne após BURN externo; preservar histórico de atribuições e operações separadamente; e estudar conciliação da circulação pública por referências de rede, contrato, transação, endereços, blocos, eventos e quantidades.
- **Limites:** não foi definido esquema, proporção fixa UMS/identificador, padrão de token, mecanismo de rastreamento, frequência de monitoramento ou política de conciliação. Não houve alteração de código, contrato, Gateway, cadeia, banco, serviço ou infraestrutura.
- **Tarefa principal preservada:** evolução incremental do Gateway no simulador `meshwave65/mwc-ums-sim`; a discussão lateral não altera o escopo nem o próximo passo de implementação do ledger interno. Estado remoto consultado: `main` em `ef4c641b7c28a99a4d8d51a36865c5f33bf3b312`; auditoria técnica anterior permanece somente leitura.
- **Recontextualização:** após persistir DOM-20, índice e controle, complementar o RCFT com os commits e referências efetivamente publicados. Na retomada, ler primeiro o RCFT e então conferir o estado atual do simulador.


## Retomada da tarefa principal — ledger interno do Gateway (2026-12-18)

- **Repositório:** `meshwave65/mwc-ums-sim`.
- **Branch:** `feature/gateway-internal-ledger`.
- **PR:** [#6 — feat: add internal Gateway MWN ledger](https://github.com/meshwave65/mwc-ums-sim/pull/6).
- **Commit da branch:** `539a10a9a962187625a5b88175799bf4a23aa064`.
- **Estado:** PR aberto; CI `50382083827` em fila (`queued`) na última consulta. Não integrado à `main`; nenhum deploy de produção executado manualmente.
- **Escopo implementado na branch:** UMS→MWN como MINT interno no Gateway; IDs únicos para unidades MWN; BURN interno na reconversão; eventos e IDs registrados na MWBlockchain pelo pipeline de persistência existente; Ethereum_sim reservada para MINT externo acionado por ordem explícita.
- **Limites preservados:** nenhuma interface/fluxo de externalização, BURN externo, monitoramento de circulação, pool de reutilização de IDs ou schema Supabase novo. As hipóteses exploratórias do DOM-20 §27 não foram promovidas a requisitos.
- **Validação:** testes de motor, integridade dos IDs, registros de MINT/BURN e validação cruzada Ethereum_sim atualizados; resultado de CI ainda não disponível.
- **RCFT:** `BCE/sessoes/2026-12-18_mwn-identificadores-reutilizaveis-e-rastreabilidade-externa_rcft.md`, complementado com estado e PR.
- **Próximo passo:** acompanhar CI do PR #6; corrigir falhas, se houver; somente integrar após validação técnica.


## Conclusão da integração — ledger interno do Gateway (2026-12-18)

- **PR #6:** [feat: add internal Gateway MWN ledger](https://github.com/meshwave65/mwc-ums-sim/pull/6) — MERGED.
- **Commit integrado em main:** `9f94f1ccce1be8d1a54a7d6622c1064dad10ab5a`.
- **CI:** build e testes de regressão concluídos com sucesso no workflow `50382083827`.
- **Deploy automático verificado:** Vercel, projeto `neco-gateway-sim`, ambiente production, estado `READY`; commit corresponde ao SHA integrado. URL: https://neco-gateway-sim.vercel.app/.
- **Implementação entregue:** conversão UMS→MWN gera MINT interno no Gateway; unidades recebem IDs internos únicos; reconversão gera BURN interno; eventos e referências de unidades são registrados na MWBlockchain usando o pipeline existente; Ethereum_sim fica reservada para MINT externo por ordem explícita.
- **Escopo não incluído:** externalização pela UI, BURN externo, retorno externo, pool de IDs reutilizáveis, rastreamento de movimentações públicas, monitoramento de exchanges ou novo schema de persistência.
- **Continuidade:** as ideias exploratórias da DOM-20 §27 permanecem hipóteses, sem alteração de status. Próxima tarefa deve partir do código já integrado em `main`, sem antecipar esses itens.


## Atualização lateral — Genesis UMS e antecipação de liquidez para expansão (2026-12-19)

- **Fonte canônica:** [DOM-20 §28](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#28-genesis-ums-liquidez-de-entrada-e-antecipacao-de-expansao-pela-neco--2026-12-19).
- **Registro:** [DEC-BCE-029](REGISTRO_DECISOES.md#dec-bce-029--genesis-ums-e-antecipacao-de-liquidez-para-expansao-da-rede).
- **Síntese:** a Genesis UMS resolve o bootstrap inicial, mas não garante a liquidez necessária à expansão. A hipótese registrada prioriza a aquisição de MWN já disponíveis no mercado e admite antecipação limitada pela NECO quando houver insuficiência; a liquidação ocorreria com UMS produzidas por PoUW e seria acompanhada da queima das MWN antecipadas.
- **Distinção econômica:** remuneração por PoUW não se confunde com adiantamento de liquidez para expansão.
- **Pendências:** critérios, limites, forma contábil, recebimento de UMS pela NECO sem violar o caráter pessoal/não transferível das UMS, queima, governança e auditoria.
- **Limites:** registro conceitual. Não houve alteração de código, contrato, Gateway, mecanismo de emissão/queima ou infraestrutura.


### Refinamento da DEC-BCE-029 — vedação ao financiamento da NECO (2026-12-19)

- **Fonte canônica:** [DOM-20 §28.7–§28.8](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#28-genesis-ums-liquidez-de-entrada-e-antecipacao-de-expansao-pela-neco--2026-12-19).
- **Regra:** adiantamentos de liquidez servem exclusivamente à estabilidade/expansão da rede. Não podem ser usados como financiamento, caixa livre ou receita apropriável pela NECO. Créditos lançados na carteira NECO para rastreabilidade devem ser imediatamente vinculados a débito/queima equivalente.
- **Exemplo ilustrativo:** 10.000 UMS de necessidade, liquidadas por créditos e queimas vinculadas de 1.000 UMS/s ao longo de dez segundos. Não são parâmetros definitivos.
- **Classificação corrigida:** manutenção de liquidez e estabilidade sistêmica é PoUW operacional, por constituir trabalho útil à continuidade e à capacidade de atendimento da rede. Somente PoUW gera UMS; a categoria de crédito/débito registra essa modalidade de contribuição útil.
- **Limites:** especificação contábil, atomicidade, ordem de liquidação, falhas parciais e compatibilização entre UMS e MWN pendentes. Atualização documental; nenhuma implementação declarada.


## Correção conceitual — manutenção de liquidez como PoUW operacional (2026-12-19)

- **Fonte canônica:** [DOM-20 §28.9](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#289-manutencao-de-liquidez-como-pouw-operacional--correcao-conceitual-2026-12-19).
- **Registro:** [DEC-BCE-029](REGISTRO_DECISOES.md#dec-bce-029--genesis-ums-e-antecipacao-de-liquidez-para-expansao-da-rede).
- **Regra:** manutenção de liquidez e estabilidade sistêmica é PoUW operacional; PoUW inclui trabalho útil direto, operacional e estrutural. Somente PoUW gera UMS.
- **Neutralidade da NECO:** os créditos vinculados à liquidação continuam sujeitos à baixa/queima correspondente, sem saldo apropriável ou financiamento próprio.


## Atualização lateral — participação econômica universal e classificação por nós deficitários e superavitários (2026-12-19)

- **Fonte canônica:** [DOM-22 §10](temas/economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19).
- **Decisão:** [DEC-BCE-030](REGISTRO_DECISOES.md#dec-bce-030--participacao-economica-universal-e-classificacao-por-nos-deficitarios-e-superavitarios).
- **Regra consolidada:** todo NECOwalker é simultaneamente consumidor e contribuinte; não existem perfis separados de usuários consumidores e contribuintes. Todo participante consome recursos necessários à sua operação e contribui, no mínimo, com 1% de armazenamento e 1% de processamento destinados à rede, sem UMS individual por essa parcela. Contribuições voluntárias adicionais podem ser remuneradas por PoUW.
- **Classificação:** a condição deficitária ou superavitária pertence aos nós, conforme a diferença entre consumo e remuneração por contribuição útil. A carteira unificada por DID agrega os resultados dos dispositivos associados, podendo reunir nós com resultados diferentes.
- **Bônus de boas-vindas:** permite que o novo participante inicie a operação e conecte seus dispositivos sem exigência de compra imediata de MWN, enquanto começa a formar seu resultado econômico consolidado.
- **Limites:** registro conceitual; não declara implementados bônus, medição, associação de dispositivos ou contabilização consolidada.


## Complemento — compensação consolidada e excedente monetizável da carteira (2026-12-19)

- **Fonte canônica:** [DOM-22 §10.1](temas/economia-centrada-no-meshwalker-carteira-unificada.md#101-compensacao-economica-consolidada-e-excedente-monetizavel-da-carteira--2026-12-19).
- **Decisão relacionada:** [DEC-BCE-030](REGISTRO_DECISOES.md#dec-bce-030--participacao-economica-universal-e-classificacao-por-nos-deficitarios-e-superavitarios).
- **Regra:** o resultado econômico é consolidado na carteira do NECOwalker. Excedentes dos nós superavitários cobrem contabilmente o consumo dos nós deficitários do mesmo titular, sem transferência entre carteiras de dispositivos.
- **Excedente:** UMS remanescentes podem ser acumuladas ou convertidas em MWN e vendidas, se as regras de conversibilidade e as condições de mercado permitirem. O conjunto pode gerar receita líquida mesmo contendo nós individualmente deficitários.
- **Limite:** sem garantia de preço, liquidez ou receita; atualização conceitual, sem implementação declarada.


## Atualização lateral — 2026-12-19 — FSM/FPM

- RCFT-NECO-FSM-FPM-2026-12-19 criado antes de qualquer alteração temática e publicado inicialmente em `9004654`; complementado nesta unidade com referências canônicas e commits finais.
- Criado [DOM-26 — Módulos Federados de Armazenamento e Processamento](temas/modulos-federados-fsm-fpm.md), v0.1.0, como conceito/requisitos, não implementação. A convenção de baseline dos módulos é 1.0; isso não declara release executável.
- FSM/FPM são um domínio técnico coeso; sandbox fica no mesmo DOM. DOM-24 permanece restrito a agentes/serviços de IA. DOM-01/20/22 preservam a fonte canônica das regras gerais de contribuição e UMS.
- Índice e checkpoint atualizados. Não foram abertas fontes brutas em `KNOWLEDGE/`; nenhum código, banco, serviço ou infraestrutura foi alterado nesta atualização BCE.
- A fila F3.3 permanece bloqueada em `MISSION_0011/F3.3-COORD-008`; nenhum próximo caminho físico foi escolhido.
- Próxima ação da frente FSM/FPM: verificar os repositórios remotos e reconciliar os READMEs corrigidos com DOM-26; para especificação de implementação, obter definição da base/janela do 1% e das plataformas-alvo iniciais. O registro SCP ainda depende de TR v1.0 validado; não tentar despacho antes disso.


## Atualização lateral — oportunidade externa Raspberry Pi 4 / Wi‑Fi HaLow (2026-12-24)

- **Fonte canônica:** [DOM-03 §18](temas/rede-mesh-comunicacao-e-roteamento.md#18-oportunidade-externa--experimento-raspberry-pi-4-com-wi-fi-halow-2026-12-24).
- **Índice:** `BCE/INDICE_CURATORIAL.md` atualizado com o relato, classificação e próximo passo.
- **Relato recebido:** entusiasta/desenvolvedor independente teria implementado conexão descrita como mesh com Raspberry Pi 4 e Wi‑Fi HaLow, entre dois equipamentos, com alcance informado de até 1,5 km em visada direta.
- **Classificação:** informação ainda não verificada; fonte primária, autoria, topologia, configuração, firmware, logs e medições não foram fornecidos. Não declarar multi-salto nem desempenho validado.
- **Ação lateral:** identificar autores, estabelecer contato, solicitar demonstração/documentação e avaliar colaboração e interoperabilidade, preservando autoria e licenças.
- **Fila principal:** esta atualização não altera nem reordena a fila F3.3 nem as tarefas FSM/FPM; nenhum código, rádio, dispositivo, serviço ou infraestrutura foi alterado.
- **Próximo passo exato desta oportunidade:** obter do responsável o nome, perfil ou link público do projeto para identificar os desenvolvedores e iniciar a aproximação.
