# Persistência, memória e bases de conhecimento por MeshWalker

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `DOM-07` |
| Status | `CONCEITO CONSOLIDADO — implementação a verificar` |
| Versão | `0.2.1` |
| Atualização | 2026-11-29 |
| Documento relacionado | `BCE/INDICE_CURATORIAL.md` |
| Relações principais | DOM-01, DOM-02, DOM-06, DOM-14 e DOM-15 |

## 1. Objetivo e princípio arquitetural

Este documento consolida a separação entre ingestão externa transitória, gestão das operações e artefatos internos, curadoria e manutenção das bases de conhecimento individuais.

**O SOFIA cria e mantém uma BCE para cada MeshWalker. Não existe uma BCE global que consolide automaticamente o conhecimento de todos os participantes da MeshWave.** Pessoas, organizações e a própria MeshWave são MeshWalkers e possuem bases próprias. Uma corporação é tratada como usuário corporativo, com identidade, propriedade, escopo de acesso e BCE específicos.

A arquitetura deve separar os ciclos de vida dos conteúdos externos capturados pelo SWE e dos artefatos produzidos internamente pelo SOFIA/SCP. A separação entre SWE e SCP é uma fronteira de responsabilidades e de retenção, não apenas uma divisão de código.

## 2. Entidades e terminologia

| Termo | Definição |
|---|---|
| MeshWalker | Identidade individual ou corporativa participante da MeshWave, proprietária de seu contexto e de sua BCE. A própria MeshWave também é um MeshWalker. |
| SWE | Módulo de extração e ingestão de conteúdo externo ao SOFIA. Captura conteúdo solicitado pelo MeshWalker e o disponibiliza temporariamente para curadoria. |
| SCP | Sofia Control Panel; administra missões, agentes, execução e artefatos produzidos internamente pelo ecossistema SOFIA. |
| Curador | Componente que interpreta, relaciona, consolida e atualiza o conhecimento na BCE do MeshWalker correto. |
| BBC interna | Base Bruta de Conhecimento que reúne artefatos produzidos internamente pelo SOFIA, agentes e missões, com proveniência e histórico auditável. |
| BCE | Base de Conhecimento Evolutivo individual do MeshWalker, composta por DOMs temáticos e fragmentos semânticos relacionados e atualizados. |
| Extração transitória | Cópia de trabalho capturada pelo SWE a partir de uma fonte externa. Não é, por padrão, um registro permanente da BBC interna. |

## 3. BCE individual e isolamento por MeshWalker

Cada MeshWalker possui sua própria BCE e seu próprio contexto de curadoria. Isso inclui:
- MeshWalkers pessoas;
- MeshWalkers corporativos;
- MeshWave, como participante com identidade e conhecimento próprios.

A identidade proprietária deve acompanhar o conteúdo em todas as etapas: captura, fila/lote, processamento, atualização da BCE, confirmação e descarte. O Curador deve operar com escopo explícito do MeshWalker e não pode misturar ou consolidar automaticamente BCEs distintas.

Compartilhamento, federação ou incorporação de conhecimento de outro MeshWalker exige autorização e regras explícitas. A existência de infraestrutura comum não cria propriedade comum nem autoriza leitura cruzada.

## 4. Ciclo externo: SWE transitório

O SWE permite que o MeshWalker incorpore à sua BCE conteúdo originado fora do SOFIA. As fontes podem incluir:
- interações com outras IAs;
- conversas e conteúdos de redes sociais;
- e-mails;
- transcrições e arquivos originais de videoconferências;
- gravações e transcrições de ligações telefônicas;
- documentos, imagens, códigos e outros arquivos;
- qualquer outra fonte externa escolhida pelo MeshWalker.

O ciclo natural é:

1. O MeshWalker seleciona ou autoriza uma fonte/conteúdo.
2. O SWE captura e extrai o conteúdo, mantendo uma cópia temporária de trabalho.
3. O conteúdo é associado ao MeshWalker proprietário e encaminhado ao Curador, preferencialmente como lote/grupo coerente.
4. O Curador interpreta o material, identifica relações e atualiza os DOMs da BCE correspondente.
5. A atualização e seus registros são persistidos e validados.
6. Somente após confirmação de processamento completo e persistência bem-sucedida da atualização da BCE, a cópia transitória extraída pode ser eliminada.

A fonte externa continua sendo a origem do conteúdo. Como regra natural, não há razão para duplicar indefinidamente no SOFIA todo o material que permanece disponível em sua origem. O SWE não é um serviço de arquivo permanente.

### 4.1 Falhas e proteção contra perda

A eliminação não pode ocorrer se a curadoria falhar, for parcial, estiver pendente ou não houver confirmação verificável da persistência da BCE. Nesses casos, o conteúdo temporário deve permanecer disponível para retry/reconciliação, dentro da política operacional de retenção transitória.

A confirmação deve abranger, no mínimo, o lote processado, o MeshWalker proprietário, o resultado da curadoria e a confirmação de persistência da atualização correspondente. Um simples retorno de execução do Curador, sem prova de gravação, não é suficiente.

### 4.2 Retenção adicional como serviço opcional

Backup, redundância, arquivamento ou retenção prolongada das extrações externas podem ser oferecidos como serviços adicionais ao MeshWalker. São políticas opcionais, configuráveis e potencialmente tarifáveis, fora do ciclo natural de criação e gestão da BCE.

Esses serviços não devem ser confundidos com a responsabilidade básica do SWE nem transformar a área transitória em repositório permanente por padrão. A política adicional deve declarar escopo, prazo, custo, localização, segurança e procedimento de eliminação.

## 5. Ciclo interno: SCP e BBC interna

Artefatos criados pelo próprio SOFIA, por seus agentes ou por missões — por exemplo TR, BP, FR, FOR, OR, CHECKPOINT, HANDOFF, relatórios, código, imagens e demais entregáveis — integram a história e a estrutura de conhecimento do MeshWalker proprietário.

O fluxo interno é:

1. SOFIA/agentes/missões produzem artefatos.
2. SCP administra sua persistência e associação à missão, ao agente e ao MeshWalker proprietário.
3. Os originais e seus metadados são registrados na BBC interna.
4. O Curador interpreta o conteúdo e atualiza a BCE correspondente.
5. Os artefatos internos permanecem preservados após a curadoria, com proveniência e histórico auditável.

A BBC interna não segue a regra de descarte do SWE. A curadoria não substitui nem apaga o registro original interno. A história operacional e documental precisa continuar recuperável e auditável.

## 6. Fronteira de responsabilidades

| Responsabilidade | SWE | SCP | Curador |
|---|:---:|:---:|:---:|
| Captura de fontes externas | Principal | Não é responsabilidade básica | Consome |
| Armazenamento transitório de extrações | Principal | Não deve absorver por padrão | Durante o processamento |
| Gestão de missões e agentes | Não | Principal | Consumidor/participante |
| Persistência de artefatos internos | Não | Principal | Consome |
| Atualização da BCE individual | Entrega conteúdo | Fornece artefatos internos | Principal |
| Confirmação de curadoria para descarte | Executa descarte após confirmação | Não é o destino do conteúdo externo por padrão | Emite confirmação verificável |
| Backup/retenção prolongada externa | Serviço opcional | Pode orquestrar, se contratado | Não define por padrão |

A independência dos módulos deve ser preservada. Não se deve transformar o bucket ou o armazenamento transitório do SWE em repositório permanente do SCP, nem fazer a persistência interna do SCP depender do ciclo de retenção do SWE.

## 7. Políticas de ciclo de vida

| Classe de conteúdo | Política natural | Condição de descarte |
|---|---|---|
| Extração externa do SWE | Transitória | Curadoria concluída e BCE persistida/validada |
| Extração externa com serviço adicional de retenção | Conforme contrato/política configurada | Prazo e condições do serviço |
| Artefato produzido internamente pelo SOFIA/SCP | Preservação permanente e auditável | Não descartado pelo simples fato de ter sido curado |
| Fragmentos e DOMs da BCE | Evolução controlada, com rastreabilidade de alterações | Conforme governança documental, sem apagar a proveniência necessária |

“Permanente” para artefatos internos significa preservação como regra de governança e não promessa de disponibilidade física sem limites; redundância, recuperação de desastre e retenção legal são controles operacionais próprios.

## 8. Requisitos arquiteturais derivados

1. Todo conteúdo deve ser associado a um MeshWalker proprietário antes de ser disponibilizado ao Curador.
2. A identidade do MeshWalker deve ser mantida de ponta a ponta, inclusive em filas, lotes, jobs, logs e confirmações.
3. O Curador deve atualizar exclusivamente a BCE autorizada para aquele MeshWalker.
4. O processamento de extrações SWE deve admitir agrupamento/lotes, evitando disparos individuais redundantes e leitura de conjuntos incompletos.
5. A confirmação de conclusão precisa provar a persistência da atualização da BCE antes de permitir descarte.
6. Falhas e resultados parciais devem manter a extração recuperável para retry/reconciliação.
7. O descarte de extrações externas deve ser idempotente e registrado operacionalmente, sem converter o conteúdo descartado em arquivo permanente.
8. Artefatos internos devem conservar original, metadados, autoria, missão, agente, timestamps, relações e trilha de alterações.
9. Backup/redundância/retention externa devem ser recursos adicionais com política explícita por MeshWalker.
10. Infraestrutura compartilhada não implica BCE compartilhada nem acesso cruzado.
11. A integração SWE–SCP deve respeitar a independência de seus ciclos de vida e suas responsabilidades.
12. O registro de auditoria do processamento deve preservar evidência suficiente de origem, lote, resultado, BCE atualizada e descarte, sem exigir a retenção indefinida da cópia externa.

## 9. Implicações para a auditoria SWE–SCP–Curador

A auditoria deve verificar separadamente:

### SWE
- fontes e formatos aceitos;
- identificação do MeshWalker;
- armazenamento e prazo transitórios;
- formação de lotes e entrega ao Curador;
- confirmação recebida;
- descarte após confirmação;
- política opcional de backup/retenção, se existente.

### SCP e BBC interna
- persistência de artefatos produzidos internamente;
- associação a proprietário, missão e agente;
- metadados, proveniência, integridade e histórico;
- recuperação e auditoria;
- ausência de dependência do ciclo de descarte do SWE.

### Curador e BCE
- isolamento por MeshWalker;
- leitura de lote completo;
- atualização dos DOMs apropriados;
- confirmação transacional/verificável de persistência;
- tratamento de falhas, repetição e idempotência;
- ausência de consolidação automática entre BCEs.

Este documento registra a definição arquitetural e os requisitos derivados. Não afirma que os fluxos estejam integralmente implementados. A implementação, os buckets, schemas, triggers, políticas e integrações devem ser verificados em código e infraestrutura antes de qualquer declaração de conformidade.

## 10. Relações documentais

- DOM-01: visão geral do ecossistema MeshWave.
- DOM-02: arquitetura geral e implantação.
- DOM-06: SOFIA, agentes, missões e orquestração.
- DOM-14: segurança, privacidade, LGPD e governança.
- DOM-15: APIs, integrações e protocolos.

## 11. Proveniência desta definição

Definições consolidadas a partir das orientações explícitas do responsável pelo ecossistema em 2026-11-28. O relatório associado é `BCE/sessoes/2026-11-28_definicao-ciclo-conhecimento-swe-scp-bbc-bce.md`; o infográfico de referência é `BCE/artefatos/Ciclo de Conhecimento do MeshWalker.png`.



## 12. Padrão de fidelidade e persistência dos artefatos apresentados

Todo artefato visual ou documental apresentado como resultado na conversa — incluindo imagens geradas, infográficos, diagramas, gráficos, documentos e arquivos de código — deve ser preservado no repositório ou destino canônico do projeto em sua forma efetivamente apresentada.

Regras obrigatórias:

1. **Preservar o original:** persistir os mesmos bytes do arquivo apresentado/entregue. Não substituir silenciosamente a imagem ou o documento original por uma reconstrução, redesenho, exportação simplificada ou versão aproximada.
2. **Derivados são adicionais:** SVG, PNG, PDF, versões comprimidas, miniaturas ou formatos alternativos podem ser produzidos como derivados, mas devem ser identificados como tais e não podem tomar o lugar do original sem autorização.
3. **Vínculo documental:** registrar no documento temático e no relatório da atividade o caminho canônico, o nome do arquivo, seu papel (original ou derivado) e a relação com a decisão/conversa que o originou.
4. **Verificação após gravação:** confirmar que o arquivo existe no destino, pode ser recuperado e corresponde ao artefato apresentado. Sempre que tecnicamente possível, comparar SHA-256 do arquivo de origem com o arquivo recuperado.
5. **Conclusão condicionada à persistência:** não declarar o trabalho concluído enquanto o artefato não estiver efetivamente persistido e sua recuperação verificada. Se a persistência não for possível, declarar explicitamente a limitação e manter o resultado como pendente.
6. **Sem substituição silenciosa:** qualquer correção ou evolução posterior deve gerar nova versão identificável, preservando o original e sua proveniência, salvo autorização explícita para substituição.
7. **Referência única e inequívoca:** atualizar os documentos e índices para apontar ao artefato canônico vigente; retirar referências concorrentes ou marcar claramente versões obsoletas.

Este padrão aplica-se a todos os trabalhos do ecossistema MeshWave/SOFIA, não apenas ao infográfico deste DOM. A apresentação na conversa e a persistência do artefato são partes do mesmo resultado de trabalho.


## 13. Fronteira com o Workspace Operacional Federado do SCP

O Workspace Operacional é a composição de recursos que o MeshWalker autoriza para a operação do SCP; não é uma base de conhecimento e não altera a propriedade individual da BCE ou da BBC. A arquitetura, seus componentes, o carregamento após login e a gestão de credenciais por recurso estão definidos na fonte canônica [DOM-06 §19.17 — Workspace Operacional Federado do SCP](sofia-agentes-missoes-e-oraculo.md#1917-workspace-operacional-federado-do-scp).

A separação permanece:

- **Workspace:** recursos operacionais conectados pelo proprietário.
- **BBC interna:** originais e artefatos produzidos pelo SOFIA/SCP, preservados com proveniência.
- **BCE:** conhecimento evolutivo individual do MeshWalker, curado em DOMs e fragmentos semânticos.

Conectar um storage, banco ou repositório ao workspace não o transforma automaticamente em BCE/BBC, não altera o ciclo de retenção do SWE e não autoriza compartilhamento entre MeshWalkers. A escolha de infraestrutura e as credenciais de acesso pertencem ao contexto operacional do proprietário; a governança de conteúdo e propriedade da BCE/BBC permanece regida por este DOM.

**Estado:** fronteira conceitual consolidada; configuração, adaptadores, schemas e implementação integrada ainda não confirmados.
