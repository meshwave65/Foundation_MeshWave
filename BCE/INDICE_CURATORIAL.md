# Índice Curatorial Inicial — BCE MeshWave

## Propósito

Este índice define a arquitetura documental da Base de Conhecimento Evolutivo. Ele não afirma que todos os temas abaixo já foram validados; registra os documentos que deverão ser criados, as evidências candidatas e a ordem recomendada de curadoria.

## Legenda

- **P0**: fundação, identidade e arquitetura; bloquearão a interpretação de outros temas.
- **P1**: módulos centrais do produto/ecossistema.
- **P2**: implementação, operação e integração.
- **P3**: contexto estratégico, comercial, jurídico ou externo.
- `PENDENTE`: documento ainda não criado.
- `EM_CURADORIA`: fontes identificadas, leitura em andamento.
- `REVISÃO`: documento existente precisa ser confrontado com fontes e versões.
- `CONCLUÍDO`: cobertura e rastreabilidade auditadas.

## Documentos de governança da BCE

| ID | Documento | Finalidade | Status |
|---|---|---|---|
| GOV-01 | `BCE/ORIENTACAO_AGENTES.md` | Regras de operação, continuidade, evidências, persistência de sessões e commits; §3.3 adotado em 2026-11-24 | CONCLUÍDO |
| GOV-02 | `BCE/CONTROLE_MESTRE.md` | Backlog, status, checkpoints e próximo passo | CONCLUÍDO |
| GOV-03 | `BCE/INDICE_CURATORIAL.md` | Este mapa documental | EM_CURADORIA |
| GOV-04 | `BCE/REGISTRO_DECISOES.md` | Log de decisões e justificativas; DEC-BCE-008/009 permanecem pendentes de validação; DEC-BCE-011, DEC-BCE-013 e DEC-BCE-021 adotadas; DEC-BCE-013 estabelece fonte canônica única e referências cruzadas | CONCLUÍDO |
| GOV-05 | `BCE/temas/_TEMPLATE.md` | Modelo padrão de documento curado | CONCLUÍDO |
| GOV-06 | `BCE/fontes/INVENTARIO_FONTES.md` | Inventário técnico reproduzível de 273 conjuntos; não equivale a classificação semântica integral | CONCLUÍDO |
| GOV-07 | `BCE/artefatos/INDICE_IMAGENS_E_DIAGRAMAS.md` | Relação entre imagens e conceitos | CONCLUÍDO |
| GOV-08 | `BCE/sessoes/` | Checkpoints de sessões e transferências; atualizar a cada retomada | EM_CURADORIA |
| GOV-09 | `BCE/PROMPT_RETOMADA_AGENTE.md` | Prompt reutilizável para iniciar agentes sucessores | CONCLUÍDO |
| GOV-10 | `skills/meshwave-bce-curation/SKILL.md` | Skill reutilizável para auditoria, curadoria e retomada por agentes | CONCLUÍDO |
| GOV-11 | `BCE/PROTOCOLO_MISSOES_E_HANDOFF.md`, `MISSION_00XX - * - PROGRESS.md` | Missões, seleção de skill, checkpoints e handoff entre agentes | CONCLUÍDO — MISSION_0011 |

## Documentos de estado da arte

### P0 — Núcleo conceitual

| ID | Documento-alvo | Pergunta central | Fontes candidatas observadas | Status |
|---|---|---|---|---|
| DOM-01 | `BCE/temas/visao-geral-ecossistema-meshwave.md` | O que é o MeshWave, quais problemas resolve e como seus módulos se relacionam? | Lote 001–003; fontes primárias L001-01/L001-06/L002-04; L002-03; relatório F1.7; E011; definição conceitual expressa em 2026-12-16 | REVISÃO — v0.3.8; definição vigente: orquestração de conexões e recursos heterogêneos sob o princípio Be the Network; Meshwalker sempre provedor e consumidor; contribuição mínima e acesso à capacidade coletiva registrados. Histórico mesh preservado; implementação e validação permanecem pendentes. |
| DOM-02 | `BCE/temas/arquitetura-geral-e-implantacao.md` | Qual é a arquitetura lógica/física e como ocorre a implantação? | `01_arquitetura_geral_meshwave.md`, três conjuntos DOM-01 §13 e definição conceitual de 2026-12-16 | REVISÃO — v0.1.5; arquitetura-alvo atualizada para orquestração de conectividade e recursos heterogêneos, integrando recursos próprios, participantes e terceiros. C08 histórico reconciliado; seleção, roteamento, failover, contratos e implantação permanecem sem validação. |
| DOM-03 | `BCE/temas/rede-mesh-comunicacao-e-roteamento.md` | Como nós, enlaces, CLA e roteamento operam em uma rede mesh? | Lote F2.3 e auditorias F3.3/ID-229, ID-206, ID-262, ID-120, ID-117/R1, ID-245, ID-246 e ID-248; relato externo Raspberry Pi 4/Wi‑Fi HaLow recebido em 2026-12-24 | REVISÃO — v0.2.0; incluído relato não verificado de enlace mesh com alcance informado de até 1,5 km em visada direta; identificar desenvolvedores, obter evidências e avaliar colaboração. Não confirma multi-salto, desempenho ou integração NECO. |
| DOM-04 | `BCE/temas/identidade-dids-e-identificador-de-equipamento.md` | Como pessoas, dispositivos e nós são identificados e verificados? | Sete fontes do escopo F2.4: identificador, DID, DNA/ARC/PGC, SSI, organização de site e Android; reauditoria F3.1/L002-01 | REVISÃO — v0.2.1; L002-01 confirma contexto editorial de organização do site, sem nova especificação DID ou evidência independente; sem DID aprovado, implementação ou teste verificável |
| DOM-05 | `BCE/temas/arc-autenticacao-contextual-e-bayes.md` | Qual é o modelo ARC/PGC e como a inferência bayesiana participa da autenticação/roteamento? | “ARC - Autenticação Recessiva Contextual”, “DNA do Hardware”, “Roteamento Preditivo com Autenticação Contextual” | REVISÃO — v0.1.1; três fontes F2.5 e reauditoria direta E004 em F3.1; simulador Ktor/Vue e integração Android permanecem propostas; sem implementação, calibração ou teste verificável. Literais sensíveis redigidos. E005 não acrescenta evidência técnica ARC/Bayes. |

### P1 — Sistemas e módulos centrais

| ID | Documento-alvo | Pergunta central | Fontes candidatas observadas | Status |
|---|---|---|---|---|
| DOM-06 | `BCE/temas/sofia-agentes-missoes-e-oraculo.md` | O que é SOFIA, como agentes recebem/executam missões e como o conhecimento persiste? | Escopo F2.6: 23 fontes prioritárias; definição institucional atualizada em 2026-12-16 | REVISÃO — v0.3.27; §19.27 define SOFIA como sistema operacional do ecossistema e SCP como interface; SWE é o primeiro produto comercial e módulos serão agregados progressivamente. Evidências de implementação integral permanecem limitadas. |
| DOM-07 | `BCE/temas/persistencia-memoria-e-base-vetorial.md` | Como se separam ingestão externa transitória, BBC interna preservada e BCE individual por MeshWalker? | Definições do responsável em 2026-11-28; relatório e infográfico do ciclo de conhecimento; referência ao Workspace Operacional Federado em §13 | CONCEITO CONSOLIDADO — v0.2.1; fronteira com Workspace Operacional registrada; implementação de SWE/SCP/Curador ainda a verificar |
| DOM-08 | `BCE/temas/sofia-interface-conversacional-e-modelo-operacional.md` | Como o SCP apresenta a experiência conversacional de SOFIA e traduz intenções do usuário em operações internas? | Visão do responsável, mockup oficial (2026-12-01), refinamento EM/CT/DV (2026-12-02) e correção de fronteira SOFIA/SCP (2026-12-16) | CONCEITO CONSOLIDADO — v0.2.1; SCP definido como interface de interação com o sistema SOFIA; painéis adjacentes redimensionáveis, CT sempre visível; implementação e auditoria do frontend pendentes |
| DOM-09 | `BCE/temas/simuladores-e-visualizacoes.md` | Quais simuladores existem, que modelos executam e como os resultados são visualizados? | “Criar site com simulador”, “Como criar um simulador gráfico”, inconsistências entre simulador e código, gráficos não exibidos | PENDENTE |
| DOM-10 | `BCE/temas/android-dispositivos-e-compatibilidade.md` | Como Android, dispositivos obsoletos, Bluetooth e versões de bibliotecas entram no sistema? | erros de build Android, dispositivos antigos, compatibilidade de bibliotecas/APIs | PENDENTE |

| DOM-23 | `BCE/temas/afericao-servicos-qualidade-e-privacidade.md` | Como aferição opcional, protocolos abertos, homologação, governança e privacidade por adesão podem apoiar a verificação de serviços? | Definição conceitual do responsável em 2026-11-08; relacionada a DOM-02, DOM-14, DOM-15 e DOM-20 | CONCEITO REGISTRADO PARA ROADMAP — requisitos, comissão, homologação, aferidores e implementação pendentes |
| DOM-24 | `BCE/temas/cooperativa-capacidade-computacional-agentes-ums.md` | Como participantes podem contribuir voluntariamente com agentes/capacidade de IA e usufruir da capacidade coletiva, respeitando a natureza interna da UMS e as regras dos fornecedores? | Esclarecimentos do responsável em 2026-11-27 e delimitação de escopo em 2026-12-16; OR-COOP-UMS-001; relação com DOM-01/20/22/23 | CONCEITO REGISTRADO — escopo preservado para contribuição voluntária de agentes/serviços de IA; parcela mínima geral do Meshwalker e remuneração de capacidades adicionais remetidas a DOM-01/20/22. Permissões dos fornecedores, governança, PoUW e conformidade permanecem pendentes |
| DOM-26 | `BCE/temas/modulos-federados-fsm-fpm.md` | Qual é o estado constatado e a visão técnica dos módulos federados FSM/FPM e da sandbox local? | Solicitação explícita do responsável em 2026-12-19; repositórios privados `meshwave65/fsm` e `meshwave65/fpm` reportados no RCFT | CONCEITO REGISTRADO — módulos e sandbox são requisitos/propostas; código, arquitetura, segurança, instalação, medição, integração e operação não confirmados; contribuição e UMS remetidas a DOM-01/20/22 |

### P2 — Implementação, operações e segurança

| ID | Documento-alvo | Pergunta central | Fontes candidatas observadas | Status |
|---|---|---|---|---|
| DOM-11 | `BCE/temas/hardware-identidade-e-infraestrutura.md` | Quais equipamentos, clusters, placas e recursos físicos sustentam o ecossistema? | “Como montar placas de vídeo para cluster”, “DNA do Hardware”, equipamentos Android, impacto em data centers; L002-03 como roadmap de Hardware MeshWave, aceleradores de IA, hardware otimizado e módulo quântico | PENDENTE — L002-03 apenas mapeia vocabulário de roadmap; não há evidência de hardware |
| DOM-12 | `BCE/temas/desenvolvimento-repositorios-e-versionamento.md` | Como o código, repositórios, branches, scripts e versões são organizados? | README, scripts de extração, instruções GitHub/SSH, código de categorias, versões alfa | PENDENTE |
| DOM-13 | `BCE/temas/implantacao-atualizacao-e-operacao.md` | Como atualizar, restaurar, instalar e diagnosticar os módulos? | “MeshWave System Update Guide/Process”, reorganização Linux, gráficos ausentes, relatórios de consolidação | PENDENTE |
| DOM-14 | `BCE/temas/seguranca-privacidade-lgpd-e-governanca.md` | Quais princípios de segurança, privacidade, LGPD, controle e governança existem? | material LGPD, autenticação, identidade, persistência, exposição de credenciais e práticas operacionais | PENDENTE |
| DOM-15 | `BCE/temas/apis-integracoes-e-protocolos.md` | Quais APIs, protocolos e integrações conectam os módulos? | Sofia API, DafsAPI, APIs de desenvolvedores, MWC/UMS, Briar e Chroma; L002-03 como mapa de Integração 6G, SDN, SATSI, LEO e interface terahertz | PENDENTE — L002-03 fornece somente rótulos de integração/roadmap, sem contratos ou protocolos verificáveis |

| DOM-20 | `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` | Como PoUW, UMS, MWN e o Gateway separam a economia interna da circulação externa e materializam a MWN na Ethereum? | Documento conceitual BCE; clarificações de 2026-10-27, 2026-11-01 e 2026-12-06 a 2026-12-18 | CONCEITO CONSOLIDADO — §§19–26 registram princípios e diretrizes conceituais; §27 registra hipóteses exploratórias ainda não aprovadas sobre identificadores internos reutilizáveis, histórico de atribuições e conciliação da circulação externa. Especificação técnica, validações e implementação permanecem pendentes |

### Referência temática MWN — consulta tributária

- `BCE/temas/consulta-rfb-ums-mwn-natureza-tributaria.md` — fonte canônica da tese tributária UMS/MWN. Registra a consulta protocolada, a analogia com programas de fidelidade e, na atualização de 2026-12-08, a distinção entre aporte/adesão, UMS interna sem valor financeiro externo, conversão UMS→MWN e custo de aquisição do MWN. A transcrição substantiva da petição está em `BCE/fontes/consulta_RFB_2025-10-14_transcricao.md`; o PDF original permanece preservado na Biblioteca do ChatGPT, não copiado em formato binário para este repositório. Não há resposta formal da RFB registrada. O documento distingue tese da consulente de manifestação oficial.

### P3 — Estratégia, implantação institucional e contexto externo

| ID | Documento-alvo | Pergunta central | Fontes candidatas observadas | Status |
|---|---|---|---|---|
| DOM-16 | `BCE/temas/parcerias-patentes-e-propriedade-intelectual.md` | Quais ativos, parceiros, patentes e estratégias de proteção foram propostos? | materiais para patentes, busca INPI, parceiros/protocolos, OJFD/Turbulence | PENDENTE |
| DOM-17 | `BCE/temas/estrategia-expansao-aquisicao-integracao-ativos-digitais-comunidades.md` | Como a MeshWave incorpora produtos, tecnologias e comunidades existentes para convertê-los em nós operacionais? | Diretriz do responsável registrada em 2026-11-26; Jardim do Éden/MIA-D como caso de aplicação; prospecção de jogos, softwares e projetos descontinuados | EM_CURADORIA — versão 0.1.0; estratégia inicial registrada, corpus histórico e evidências ainda pendentes |
| DOM-18 | `BCE/temas/impacto-ambiental-social-e-recursos.md` | Quais impactos ambientais, sociais e de infraestrutura foram considerados? | environmental impact, data centers, uso de dispositivos obsoletos | PENDENTE |
| DOM-19 | `BCE/temas/temas-externos-e-fora-de-escopo.md` | Quais fontes não pertencem ao núcleo MeshWave e como devem ser isoladas? | saúde, instalação elétrica, academia, aluguel, tanque Osório, política e demais temas externos | PENDENTE |
| DOM-21 | `BCE/temas/governanca-mercado-mwn-prioridade-meshwalkers.md` | Quais regras impedem a MeshWave/tesouraria de obter prioridade sobre ordens de usuários no mercado MWN? | princípio informado pelo responsável em 2026-11-01; documento-base de investidores e checkpoint da sessão | CONCEITO REGISTRADO — regulamento operacional, matching engine e controles ainda não implementados/verificados |
| DOM-22 | `BCE/temas/economia-centrada-no-meshwalker-carteira-unificada.md` | Como a identidade MeshWalker agrega nós e consolida a economia/UMS em uma carteira vinculada ao DID? | definições do responsável em 2026-11-05 e 2026-12-16; relação com DOM-01, DOM-20 e DOM-24 | CONCEITO REGISTRADO — §9 explicita o Meshwalker como provedor e consumidor permanente e referencia a contribuição mínima e voluntária; DID, agregação, medição e ledger ainda exigem especificação e verificação |
| DOM-25 | `BCE/temas/oferta-genesis-ums-aquisicao-e-direitos-por-cota.md` | Como funciona a oferta Genesis UMS, a aquisição formal, a preferência por saldo UMS e a opção societária ou bônus? | esclarecimentos do responsável em 2026-12-06; proposta contratual PT v1.0 como fonte histórica; relações com DOM-20 e DOM-21 | CONCEITO CONSOLIDADO — v0.1.0; especificação contratual, cotação, fila e operação pendentes |

## Matriz de dependências

```text
DOM-01 Visão geral
 ├── DOM-02 Arquitetura
 │    ├── DOM-03 Rede e roteamento
 │    ├── DOM-08 Aplicações
 │    ├── DOM-09 Simuladores
 │    └── DOM-11 Hardware
 ├── DOM-04 Identidade
 │    └── DOM-05 ARC/Bayes
 ├── DOM-06 SOFIA
 │    ├── DOM-07 Persistência
 │    └── DOM-15 APIs/integrações
 ├── DOM-12 Desenvolvimento/versionamento
 ├── DOM-13 Operação/atualização
 └── DOM-14 Segurança/governança

DOM-16 a DOM-19 dependem da consolidação técnica dos domínios acima.
```

## Ordem recomendada de curadoria

1. GOV-04, GOV-05 e GOV-06;
2. inventário reproduzível de `KNOWLEDGE`;
3. DOM-01 e DOM-02;
4. DOM-03, DOM-04 e DOM-05;
5. DOM-06, DOM-07 e DOM-15;
6. DOM-08, DOM-09 e DOM-10;
7. DOM-11, DOM-12, DOM-13 e DOM-14;
8. DOM-16, DOM-17, DOM-18 e DOM-19;
9. mapa de relações, auditoria de cobertura e revisão cruzada.

## Critério de inclusão no núcleo MeshWave

Uma fonte entra no núcleo de um documento quando contém pelo menos um dos elementos abaixo:

- conceito ou requisito explicitamente associado ao MeshWave, SOFIA ou seus módulos;
- arquitetura, código ou diagrama do sistema;
- decisão de produto, protocolo, identidade, segurança ou operação;
- evidência de protótipo/experimento do ecossistema;
- histórico de evolução de uma ideia MeshWave.

Fontes que apenas mencionam o projeto sem conteúdo técnico devem ser registradas como contexto. Fontes sem relação devem ir para DOM-19, sem serem apagadas.

## Estado do índice

- Este é um mapa inicial baseado em títulos e inventário preliminar.
- DOM-01 (v0.3.7): F2.1/F2.2, auditoria F3.1 E001–E007 e integração L002-03; segue em `REVISÃO`. E002 não comprova POC; E003 carece de semântica espacial/algoritmo; E004 é design/código transcrito; E005 plano editorial; E006 plano visual sem saída íntegra; E007 reauditoria truncada sem API/teste/integração. Amostra semântica: 29/273. F3.1/L002-05 reaudita F2.6-02 em DOM-06/12/13.
- DOM-02 (v0.1.2): cinco camadas, SDN e roadmap conceituais; E002 não comprova POC e E003 não fornece legenda, CRS ou algoritmo para a grade CLA. L002-03 integra matriz de fases/módulos; sem implantação ou cronograma validado. Segue em `REVISÃO`.
- DOM-03 (v0.1.1): síntese F2.3 mais auditoria F3.3/ID-229. A captura mostra anexo `meshwave_simulator.py` (19,67 KB na interface) e a extração contém apenas um fragmento truncado; não confirma se o simulador é visual ou implementa encaminhamento, nem o código-fonte completo, versão, teste ou dados. §14.12 permanece aberto.
- A classificação deve ser revisada após a leitura integral de `content.txt`, `code_blocks.txt`, `links.txt` e imagens.
- Um documento-alvo pode ser dividido ou fundido somente com decisão registrada em `BCE/REGISTRO_DECISOES.md`.
- Nenhuma fonte deve ser considerada processada apenas porque seu título aparece neste índice.

## Matriz arqueológica de decisões

| Artefato | Escopo | Resultado e limites |
|---|---|---|
| `BCE/arqueologia/MATRIZ_DECISOES_F3_2.md` | F3.2 — arqueologia de decisões e alternativas | v0.2.0; 17 registros (A-01–A-17), revisão documental de DOM-01–DOM-06. `KNOWLEDGE/`, fontes primárias e links não foram reabertos nesta unidade; referências primárias citadas nos DOMs são mediadas, não auditoria direta. Nenhuma proposta foi promovida a implementação ou decisão normativa. |
| `BCE/sessoes/2026-10-26_f3-2-matriz-documental.md` | F3.2 — checkpoint da expansão documental | Registra A-01–A-17, limites de evidência mediada, commits e o próximo passo de delimitação de F3.3; nenhuma fonte primária foi reaberta. |
| `BCE/BLUEPRINT_F3_3_EXECUCAO_PARALELA.md` | F3.3 — blueprint de execução coordenada | v0.2.0; define faixas paralelizáveis, protocolo de claims, critérios de classificação, handoffs, critérios de aceite e bloqueio atual. Incorpora `SofiaControlPanel@main 1957359`, seu `AGENTS.md`, blueprint Missão 0009, catálogo de skills, Operational Reports e separação entre BCE e SCP. |

| `BCE/sessoes/2026-11-01_pouw-contribuicoes-e-genesis-ums.md` | Clarificação de PoUW ampliada, contribuições financeiras e critério da Genesis UMS | Registra o princípio informado pelo responsável; exemplos não são lista fechada e critérios objetivos permanecem para governança. |
| `BCE/sessoes/2026-11-08_dom23-afericao-servicos.md` | Checkpoint do módulo DOM-23 — aferição opcional, qualidade e privacidade por adesão | Atualização documental lateral; links ao roadmap e PoUW/UMS; implementação e requisitos detalhados permanecem pendentes. |

## Classificações de fontes publicadas

| Artefato | Escopo | Resultado e limites |
|---|---|---|
| `BCE/fontes/CLASSIFICACAO_LOTE_001.md` | Lote 001 | Classificação semântica inicial; consultar o documento para os caminhos e limites de cada fonte. |
| `BCE/fontes/CLASSIFICACAO_LOTE_002.md` | Lote 002 | Identidade, implantação e SOFIA; planos e alegações não são tratados como implementação confirmada. |
| `BCE/fontes/CLASSIFICACAO_LOTE_003.md` | Lote 003 (19 conjuntos de DID/Android, Sofia API, persistência e contexto operacional) | F1.3 concluído em 2026-10-08. Há repetição interna nos conjuntos; nenhuma duplicata entre fontes foi comprovada. Relações entre grupos são apenas sobreposição/continuação candidata. F1.4 concluído: 35 imagens catalogadas em `BCE/artefatos/INDICE_IMAGENS_E_DIAGRAMAS.md`; nenhuma duplicata exata confirmada. |
| `BCE/artefatos/INDICE_IMAGENS_E_DIAGRAMAS.md` | F1.4 — 35 imagens dos 19 caminhos do Lote 003 | SHA-256, pHash, dimensões e descrições catalogados; origem/licença não confirmadas quando ausentes e OCR automático não executado. Capturas semelhantes por moldura de interface não foram promovidas a duplicatas. |
| `BCE/fontes/CATALOGO_CODIGO_E_IMPLEMENTACAO_LOTES_001_003.md` | F1.5 — 29 diretórios físicos únicos referenciados pelos Lotes 001–003 | 30 referências registradas, com `KNOWLEDGE/info/20260422_173802_Identificador Único do Equipamento na Rede - Manus` repetida entre L001/L003 e analisada uma vez. Nenhum código executável anexado ou resultado verificável de build/teste/execução/upload/produção foi confirmado; trechos em transcrições, inclusive código substancial, não comprovam implementação. Uma leitura integral ficou limitada pelo tamanho da transcrição em uma fonte e está explicitamente marcada no catálogo. |
| `BCE/fontes/CATALOGO_LINKS_LOTES_001_003.md` | F1.6 — `links.txt` dos mesmos 29 diretórios físicos únicos | 13 arquivos não vazios, 16 vazios; 27 ocorrências e 18 referências distintas. HEAD público foi usado apenas em 11 destinos sem autenticação; páginas não foram lidas. Redirecionadores opacos, links de ação e `localhost` não foram seguidos. Contagens F1.5 anteriores eram estimativas aproximadas. Caminho DID `nadir/` em registros anteriores conflita com o caminho físico `omaci2008/` do inventário/catalogação. |
| `BCE/fontes/RELATORIO_LACUNAS_E_QUALIDADE_F1_7.md` | F1.7 — síntese F1.2–F1.6 contra inventário de 273 conjuntos | Amostra integrada de 29/273 (10,62%); 0/29 com implementação verificável no material revisado; lacunas priorizadas por cobertura, reprodutibilidade, API, identidade, privacidade, Android, imagens, links, duplicatas e contexto externo. Não generalizar a amostra nem interpretar ausência de evidência como prova de inexistência do produto. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E001.md` | F3.1 — DOM-01/E001/L001-01 | Quatro artefatos auditados diretamente; hashes 4/4; distingue visão, homônimos, roadmap e identidade proposta de implementação confirmada. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E002.md` e checkpoint de abertura | F3.1 — DOM-01/E002/L001-02 | Cinco artefatos auditados diretamente; hashes 5/5; roadmap e alegação de POC separados da ausência de código, teste ou resultado verificável. O checkpoint E002 indicou E003 como próximo contato; E003 está agora concluído e registrado na linha seguinte. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E003.md` e checkpoint de abertura | F3.1 — DOM-01/E003/L001-03 | Cinco artefatos auditados diretamente; hashes 5/5; a grade visual e a preferência registrada são separadas de CRS, algoritmo, planilha e contexto não disponíveis. Próximo contato E004/L001-04. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E004.md` e checkpoints de abertura/fechamento | F3.1 — DOM-01/E004/L001-04 | Quatro artefatos auditados diretamente; hashes 4/4; design ARC/Bayes, simulador Ktor/Vue e integração Android classificados como proposta/código transcrito; captura de conversa, links não seguidos e literais sensíveis redigidos. O contato seguinte, E005/L001-06, foi concluído e está registrado na linha seguinte. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E005.md` e checkpoints de abertura/fechamento (`BCE/sessoes/2026-10-20_f3-1-dom01-e005-abertura.md`, `BCE/sessoes/2026-10-20_f3-1-dom01-e005-fechamento.md`) | F3.1 — DOM-01/E005/L001-06 | Quatro artefatos auditados diretamente; hashes 4/4; reauditoria da fonte já coberta em F2.6-07; visão de sinergia e plano editorial sem integração, acesso ou execução comprovados. O contato seguinte E006 foi concluído. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E006.md` | F3.1 — DOM-01/E006/L002-02 | Cinco artefatos, 462.562 bytes, hashes 5/5; plano editorial/visual de 14 gráficos, sem código ou esquema normativo; imagem de registro ilegível, replay em 3/7, sem saídas gráficas íntegras no conjunto. Integrado em DOM-01 v0.3.5. |
| `BCE/sessoes/2026-10-20_f3-1-dom01-e006-abertura.md` | F3.1 — DOM-01/E006/L002-02 | Cinco artefatos pré-registrados, hashes 5/5 confirmados novamente após leitura; nenhum comando executado ou link seguido. |
| `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E007.md` | F3.1 — DOM-01/E007/L002-04 | Quatro artefatos, 218.674 bytes, hashes 4/4; reauditoria da fonte F2.6-01; narrativa de Q-CyPIA/SDN, multipath/anonimato e ARC-Bayes/PGC sem código, contrato, teste ou resultado verificável. Integrado inicialmente em DOM-01 v0.3.6; versão atual v0.3.7 também incorpora L002-03. |
| `BCE/sessoes/2026-10-26_f3-1-dom01-e007-abertura.md` | F3.1 — DOM-01/E007/L002-04 | Pré-registro de quatro artefatos; hashes 4/4 revalidados antes/depois da leitura; nenhum link seguido/código executado. |
| `BCE/sessoes/2026-10-26_f3-1-dom01-e007-fechamento.md` | F3.1 — DOM-01/E007/L002-04 | Fechamento da auditoria e commits; hashes 4/4; documenta a nova regra de claim publicada após a leitura, ausência de claim ativo e próximo passo de reconciliação da fila antes de outra fonte. |
| `BCE/fontes/CLASSIFICACAO_F3_3_ID229.md` | F3.3 — ID-229 | Quatro artefatos auditados; hashes 4/4; captura mostra anexo de 19,67 KB e a extração contém código truncado; arquivo-fonte, versão, testes/dados e execução não confirmados. DOM-03 §14.12 permanece aberto. |
| `BCE/sessoes/2026-10-27_f3-3-id229-fechamento.md` | F3.3 — ID-229 | Fechamento semântico e validação de hashes 4/4; claim encerrado no mesmo commit; DOM-03 §14.12 permanece aberta; próxima ação: reconciliar a fila antes de selecionar outro contato. |
| `BCE/sessoes/2026-10-28_f3-3-reconciliacao-fila.md` | F3.3 — retomada e reconciliação | `origin/main` em `c92ea04`, sem commits concorrentes ou claims ativos; F2.3 12/12 processadas e ID-229 encerrado; nenhum próximo contato único designado; nenhuma fonte bruta aberta. |
| `BCE/fontes/CLASSIFICACAO_F3_3_ID245.md` e `BCE/sessoes/2026-10-31_f3-3-id245-abertura.md` | F3.3 — ID-245 | Quatro artefatos auditados; hashes 4/4; título de simuladores web não se materializa em projeto, código ou execução. ZIP alegado, READMEs placeholder e interface/replay foram classificados como organização editorial/ausência crítica. DOM-03 §14.12 permanece aberto; próximo contato só após fechamento do claim. |
| `BCE/fontes/CLASSIFICACAO_F3_3_ID246.md` e `BCE/sessoes/2026-11-03_f3-3-id246-abertura.md` | F3.3 — ID-246 | Quatro artefatos auditados; hashes 4/4; proposta de portal colaborativo e fragmento de alternância de abas, com replay interrompido em 4/9. Sem projeto completo, dependências, build, simulador, logs ou encaminhamento. DOM-03 §14.12 permanece aberto. |
| `BCE/fontes/CLASSIFICACAO_F3_3_ID248.md` e `BCE/sessoes/2026-11-03_f3-3-id248-abertura.md` | F3.3 — ID-248 | Quatro artefatos auditados; hashes 4/4; projeto Android não compila porque `com.android.application:8.2.0` não é encontrado. Sem APK, projeto completo, simulador web, logs ou encaminhamento. DOM-03 §14.12 permanece aberto. |
| `BCE/temas/arquitetura-geral-e-implantacao.md` | F2.2/F3.1 — DOM-02, arquitetura geral e implantação | Versão atual v0.1.2; cinco camadas, SDN, roadmap e módulos permanecem conceituais. L002-03 foi integrada como matriz de fases/módulos, sem implantação, teste ou cronograma aprovado. DOM-02 segue em `REVISÃO`. |
| `BCE/fontes/ESCOPO_F2_3_REDE_MESH.md` | F2.3 — lote fechado de 12 conjuntos de rede, comunicação e roteamento | Escopo físico registrado antes da leitura; consultar DOM-03 para a síntese, rastreabilidade, conflitos e lacunas. |
| `BCE/fontes/ESCOPO_F2_5_ARC_BAYES.md` | F2.5 — lote fechado de ARC/PGC, DNA do hardware e inferência bayesiana | Três conjuntos processados em paralelo; consultar DOM-05 para a síntese e limitações. |
| `BCE/sessoes/2026-10-08_f2-4-fechamento.md` | F2.4 — checkpoint de fechamento explícito | Sete fontes e 12 imagens conferidas; F2.4 concluída como unidade de curadoria; próximo passo F2.6. |
| `BCE/temas/rede-mesh-comunicacao-e-roteamento.md` | F2.3 — DOM-03 v0.1.0 | Primeira síntese do lote: descoberta, Wi‑Fi Direct/Bluetooth, `ClaCache`, sucessão, CLA/CPA/Geohash, roteamento preditivo, fallback, GSM/LTE, laser, Briar e simulador. Mantém `REVISÃO` porque nenhum artefato de rede executável ou teste reproduzível foi confirmado. |
| `BCE/temas/sofia-agentes-missoes-e-oraculo.md` | F2.6 — DOM-06 v0.3.15 | Auditoria profunda completa das 23 fontes. F2.6-15 registra busca do `sofia_opman.md`, tarefa 315, subtarefa e interrupção por créditos; claim, manual, subtarefa, backend e persistência não confirmados. Fila F2.6 encerrada; próximo: F3.1; status `REVISÃO`. |

As classificações são inventários de evidência e qualidade, não documentos de estado da arte. Elas não promovem alegações de conversa, capturas de interface, código incompleto ou rótulos de conclusão a fatos de implementação, build, upload ou produção. Consultar cada documento para conflitos, fontes ausentes e próximas verificações.


## Materiais estratégicos preliminares MWN

Estes documentos são materiais de projeto para preparação e diálogo; não são documentos de estado da arte auditados nem oferta de investimento:

- `BCE/temas/documento-base-investidores-mwn.md` — visão conceitual, estágio, plano em etapas, riscos e limites de métricas.
- `BCE/temas/governanca-mercado-mwn-prioridade-meshwalkers.md` — princípio de prioridade dos Meshwalkers e requisitos preliminares para o regulamento.
- `BCE/sessoes/2026-11-01_governanca-e-mercado-mwn.md` — checkpoint de rastreabilidade.


## Registro lateral — SOFIA/SCP (2026-11-24)

- `BCE/sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md` — checkpoint de decisões explícitas sobre seleção oportunista de ferramentas, planos/provedores, governança de agentes entre SCP original e Sandbox, elegibilidade por créditos e duas provas de execução automática. Não é missão BCE nem altera a fila de fontes.
- `BCE/temas/sofia-agentes-missoes-e-oraculo.md` — DOM-06 v0.3.7, atualização lateral §18 com o estado conceitual e evidências observadas em 2026-11-24.


## Registro lateral — SOFIA/SCP (2026-11-28)

- `BCE/temas/sofia-agentes-missoes-e-oraculo.md` — DOM-06 v0.3.13, §19.15 registra o inventário inicial de consumidores da API pública do SCP; uso externo permanece desconhecido e rotas devem ser preservadas até migração compatível.
- `BCE/sessoes/2026-11-28_sofia-public-api-consumer-audit-01.md` — checkpoint da auditoria, evidências, limites e próximos passos.


## Registro lateral — SOFIA/SCP (2026-11-28) — artefatos Manus

- `BCE/temas/sofia-agentes-missoes-e-oraculo.md` — DOM-06 v0.3.15, §19.16 registra fatos da API Manus e implementação inicial SCP pull: recuperação de anexos, persistência em bucket privado por usuário/tarefa, aba Arquivos e gate de conclusão. Teste ponta a ponta ainda pendente.
- `BCE/sessoes/2026-11-28_sofia-manus-artifact-persistence-01.md` — checkpoint com fontes oficiais, classificação da evidência, arquitetura proposta e próximas verificações.


## Registro lateral — implementação SCP de persistência de artefatos Manus (29/11/2026 UTC)

- DOM-06 v0.3.15, §19.16 registra implementação em `SofiaControlPanel/main` e configuração privada do bucket `sofia-controlpanel-artifacts`.
- Checkpoint: `BCE/sessoes/2026-11-28_sofia-manus-artifact-persistence-implementation-01.md`.
- Estratégia inicial: SCP consulta `task.listMessages`, baixa `assistant_message.attachments[].url` e persiste os bytes no diretório privado do proprietário/tarefa; não há segredo SCP entregue ao agente nem endpoint de upload Manus específico.
- Estado: código no main e deploy Render live; build concluído. Teste ponta a ponta com nova execução e verificação de integridade pendentes.


## Registro lateral — ciclo de conhecimento por MeshWalker (2026-11-28)

- `BCE/temas/persistencia-memoria-e-base-vetorial.md` — DOM-07 v0.1.0 criado como referência para BCE individual, extrações externas transitórias do SWE, BBC interna preservada pelo SCP e curadoria isolada por MeshWalker.
- `BCE/sessoes/2026-11-28_definicao-ciclo-conhecimento-swe-scp-bbc-bce.md` — relatório da definição arquitetural e requisitos derivados.
- `BCE/artefatos/Ciclo de Conhecimento do MeshWalker.png` — infográfico PNG original apresentado na conversa; referência canônica.
- Padrão documental: artefatos apresentados na conversa devem ser persistidos em sua forma original, vinculados aos documentos de referência e verificados após gravação; derivados não substituem silenciosamente o original. Regra formalizada no DOM-07 §12.
- Estado: definições conceituais consolidadas; implementação, schemas, buckets, triggers e políticas ainda exigem auditoria técnica. Não declara conformidade de produção.


## Registro lateral — Workspace Operacional Federado do SCP (2026-11-29)

- [DOM-06 §19.17](temas/sofia-agentes-missoes-e-oraculo.md#1917-workspace-operacional-federado-do-scp) é a fonte canônica da arquitetura conceitual, componentes, montagem pós-login, recursos e segurança do Workspace Operacional Federado.
- [DOM-07 §13](temas/persistencia-memoria-e-base-vetorial.md#13-fronteira-com-o-workspace-operacional-federado-do-scp) registra somente a fronteira entre Workspace, BBC interna e BCE individual.
- [DEC-BCE-015](REGISTRO_DECISOES.md#dec-bce-015--workspace-operacional-federado-por-meshwalker-no-scp) registra a decisão conceitual e seus limites.
- Checkpoint: [2026-11-29 — Workspace Operacional Federado do SCP](sessoes/2026-11-29_workspace-operacional-federado-scp.md).
- Estado: definição conceitual persistida; implementação, schemas, adaptadores e validação técnica pendentes. A fila principal F3.3 não foi alterada.

## Registro lateral — Fluxo direto na main para desenvolvimento do SCP (2026-11-29)
- [DOM-06 §19.18](temas/sofia-agentes-missoes-e-oraculo.md#1918-fluxo-operacional-de-desenvolvimento-e-validacao-do-scp) registra a decisão operacional DEC-BCE-016: evolução do SCP diretamente na `main`, commits pequenos e reversíveis, CI/deploy verificados e aceite funcional pelo responsável; sem branches/PRs intermediários por padrão.
- Decisão: [DEC-BCE-016](REGISTRO_DECISOES.md#dec-bce-016--fluxo-direto-na-main-para-evolucao-do-scp).
- Checkpoint: [2026-11-29 — fluxo direto na main](sessoes/2026-11-29_scp-fluxo-direto-main.md).

## Registro lateral — Modularização lógica interna da SOFIA (2026-11-29)

- [DOM-06 §19.19](temas/sofia-agentes-missoes-e-oraculo.md#1919-modularizacao-logica-interna-da-sofia) é a fonte canônica da proposta conceitual: SCP como core de controle/orquestração, execução passível de fatoração em módulo especializado provisoriamente chamado SExc e possibilidade de outros módulos coesos.
- [DOM-02 — Arquitetura geral e implantação](temas/arquitetura-geral-e-implantacao.md) contém a referência cruzada para o contexto arquitetural geral, sem duplicar a definição.
- Checkpoint: [2026-11-29 — modularização lógica interna da SOFIA](sessoes/2026-11-29_sofia-modularizacao-logica.md).
- Estado: proposta conceitual em discussão; SExc/SAuth não são nomes aprovados; contratos, fronteiras finais, topologia de implantação e implementação permanecem em aberto. Nenhuma alteração de código ou deploy foi realizada.

## Registro lateral — Workers generalistas, Personas e evolução contínua SOFIA (2026-12-01)

- [DOM-06 §19.21](temas/sofia-agentes-missoes-e-oraculo.md#1921-modelo-operacional-de-workers-generalistas-personas-e-evolucao-continua) é a fonte canônica do modelo: Workers generalistas assumem Personas conforme a missão e carregam Skills/ferramentas pertinentes; “agentes” são uma abstração de visualização; OR/FOR alimentam o ciclo de evolução orientado pelo Oráculo.
- [DOM-02 — Arquitetura geral e implantação](temas/arquitetura-geral-e-implantacao.md) recebeu referência cruzada, sem duplicar o conceito.
- A comparação com a Anthropic foi registrada como avaliação/hipótese do responsável; equivalência e superioridade não foram verificadas com fontes oficiais e critérios comparáveis.
- A skill BCE publicada (`skills/meshwave-bce-curation/SKILL.md`) não foi confundida com a skill operacional incipiente mencionada na conversa, cujos arquivos ainda estavam locais e não foram inspecionados.
- Checkpoint: [2026-12-01 — modelo operacional SOFIA e comparação Anthropic](sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md).
- Estado: atualização documental lateral concluída; nenhuma alteração de código/skill operacional foi feita. A tarefa principal MISSION_0030 / SCP-TASK-000054 — auditoria da exposição pública MeshWave/SOFIA — permanece prioritária e está descrita no checkpoint. A fila F3.3 deste repositório não foi alterada.

## Diretriz transversal — DOMs em duas partes (2026-11-29)

- A orientação metodológica está em [BCE/ORIENTACAO_AGENTES.md §7.2](ORIENTACAO_AGENTES.md#72-modelo-obrigatorio-em-duas-partes-para-os-doms).
- O template padrão foi atualizado em [BCE/temas/_TEMPLATE.md](temas/_TEMPLATE.md).
- DOM-06 recebeu os marcadores iniciais de [Parte I — realidade constatada (AS-IS)](temas/sofia-agentes-missoes-e-oraculo.md#parte-i--realidade-constatada-as-is) e [Parte II — visões, propostas e evolução (TO-BE)](temas/sofia-agentes-missoes-e-oraculo.md#parte-ii--visoes-propostas-e-evolucao-to-be).
- Checkpoint: [2026-11-29 — modelo de DOM em duas partes](sessoes/2026-11-29_modelo-dom-duas-partes.md).
- Estado: orientação/template atualizados; aplicação aos demais DOMs será gradual, sem reescrita em massa, preservando conflitos e proveniência.


## Diretriz transversal — memória institucional de propostas abandonadas (2026-11-29)

- A orientação obrigatória está em [ORIENTACAO_AGENTES.md §7.2 — Registro obrigatório de propostas abandonadas e caminhos sem saída](ORIENTACAO_AGENTES.md#registro-obrigatorio-de-propostas-abandonadas-e-caminhos-sem-saida).
- O [_TEMPLATE.md §11](temas/_TEMPLATE.md#11-propostas-abandonadas-alternativas-descartadas-e-caminhos-sem-saida) define o registro estruturado para cada DOM.
- O [DOM-06 §19.20](temas/sofia-agentes-missoes-e-oraculo.md#1920-propostas-abandonadas-e-caminhos-sem-saida--inventario-pendente) contém a primeira aplicação, com inventário explicitamente pendente de auditoria histórica.
- Princípio: preservar formulação, contexto, percurso comprovado, motivo do encerramento, aprendizados e condições de reconsideração. Não inventar motivos nem tratar abandono como invalidação eterna.
- Checkpoint: [2026-11-29 — memória institucional de caminhos abandonados](sessoes/2026-11-29_memoria-institucional-caminhos-abandonados.md).


## Registro lateral — TR, BP, Oráculo e recontextualização (2026-12-03)

- [DOM-06 §19.24](temas/sofia-agentes-missoes-e-oraculo.md#1924-tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo-2026-12-03) é a fonte canônica da separação: TR otimiza a solicitação; o agente elabora autonomamente o BP; o Oráculo mantém o acervo evolutivo de conhecimento e recursos para execução.
- [DOM-06 §19.25](temas/sofia-agentes-missoes-e-oraculo.md#1925-orquestracao-federada-de-capacidades-especializacao-e-evolucao-orientada-por-evidencias-2026-12-09) registra a proposta de inventário federado de capacidades/provedores, delegação pontual de operações, avaliação contextual por OR/FOR e feedback humano, e evolução contínua da seleção e composição.
- [DEC-BCE-020](REGISTRO_DECISOES.md#dec-bce-020--tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo) registra a diretriz e seus limites.
- O [Protocolo de recontextualização e continuidade](../PROTOCOLO_RECONTEXTUALIZACAO.md) foi aplicado para preservar este assunto lateral e retomar a tarefa principal sem ampliar seu escopo.
- Checkpoint: [2026-12-03 — TR, BP, Oráculo e recontextualização](sessoes/2026-12-03_tr-bp-oraculo-recontextualizacao.md).
- Estado: definição conceitual persistida; implementação e validação técnica pendentes. Nenhuma alteração de código foi realizada nesta atualização documental.


### Atualização conceitual — 2026-12-06
- **DOM-20 §21:** EUR como referência econômica única MWN/UMS; taxa histórica BACEN PTAX venda de 26/10/2026 (R$ 6,1487/EUR); BRL e demais moedas como expressões derivadas; serviço cambial compartilhado; snapshots cambiais por operação; comparações EUR/ativo representadas visualmente como MWN/ativo ou UMS/ativo; referência interna MWN no Supabase antes de mercado e preço observável após mercado; dashboard comparativo futuro.
- **DOM-25 §12:** aplicação da referência EUR à oferta Genesis, conversão BRL pela PTAX atualizada no instante de emissão e registro imutável da taxa por operação.
- **Estado:** decisões conceituais registradas; serviço BACEN, snapshots, série histórica e dashboard ainda não verificados/implementados.


## Atualização lateral — diretriz transversal “Menos é mais” (2026-12-14)

- **Fonte canônica:** [DOM-06 §19.26](temas/sofia-agentes-missoes-e-oraculo.md#1926-menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos-2026-12-14).
- **Decisão:** [DEC-BCE-023](REGISTRO_DECISOES.md#dec-bce-023--menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos).
- **Síntese:** TR e planejamento proporcionais à necessidade; AP não determina a complexidade/formato do FR; FR é o resultado esperado, inclusive um número ou imagem; mínimo funcional suficiente; expansão incremental; menor consumo de recursos sem comprometer qualidade e controles; não produzir volume para demonstrar capacidade.
- **Estado:** diretriz conceitual/operacional adotada; não implica métricas automáticas ou implementação técnica.
- **RCFT:** `LIVE_CONTENT/CONTEXTO_ATIVO_DIRETRIZ_SIMPLICIDADE_2026-12-14.md`.

## Atualização lateral — definição MeshWave e princípio *Be the Network* (2026-12-16)

- **Decisão:** [DEC-BCE-024](REGISTRO_DECISOES.md).
- **Fonte canônica institucional:** [DOM-01 §14](temas/visao-geral-ecossistema-meshwave.md#14-atualizacao-conceitual--identidade-da-meshwave-e-principio-be-the-network-2026-12-16).
- **Arquitetura:** [DOM-02 §15](temas/arquitetura-geral-e-implantacao.md#15-atualizacao-conceitual--arquitetura-de-orquestracao-heterogenea-2026-12-16).
- **Economia do participante:** DOM-20 §22, DOM-22 §9 e DOM-24 §13 delimitam contribuição mínima, contribuições voluntárias, carteira por DID e contribuição específica de agentes.
- **Estado:** atualização conceitual registrada; nenhuma implementação de infraestrutura, orquestração, contribuição, medição, contabilização ou integração com provedores foi verificada. A fila principal F3.3 permanece inalterada.
- **Checkpoint:** [2026-12-16 — fundamentos MeshWave e Be the Network](sessoes/2026-12-16_fundamentos-meshwave-be-the-network.md).

## Atualização lateral — fronteira SOFIA/SCP e evolução de produto (2026-12-16)

- **Fonte canônica do sistema:** [DOM-06 §19.27](temas/sofia-agentes-missoes-e-oraculo.md) define SOFIA como sistema operacional do ecossistema; SCP é sua interface.
- **Fonte canônica da interface:** [DOM-08](temas/sofia-interface-conversacional-e-modelo-operacional.md) especifica a experiência conversacional e os painéis EM/CT/DV.
- **Evolução de produto:** SWE é o primeiro produto comercial, inicialmente independente como extrator/consolidador BBC; WE integra-se progressivamente ao SCP e os módulos SCur, SVec e Oráculo são agregados por etapas.
- **Decisão:** incluída na [DEC-BCE-024](REGISTRO_DECISOES.md), sem criar decisão ou DOM redundante.
- **Estado:** definição conceitual registrada; integração, arquitetura interna e operação integral não verificadas.


## Atualização lateral — autorização distribuída de operações MWN e validadores híbridos (2026-12-17)

- **Fonte canônica:** [DOM-20 §24](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#24-autorizacao-distribuida-de-operacoes-mwn-e-prioridade-a-validadores-reais-2026-12-17).
- **Decisão:** [DEC-BCE-026](REGISTRO_DECISOES.md#dec-bce-026--arquitetura-hibrida-de-validadores-para-autorizacao-de-operacoes-mwn).
- **Diretriz:** priorizar nós reais de Necowalkers na execução de validações de operações MWN; admitir web services e VSNs como complemento; separar identidade do validador da infraestrutura executora; reconhecer UMS por PoUW somente quando houver trabalho efetivamente executado e resultado tecnicamente válido.
- **Limites:** quórum, composição, seleção, substituição, remuneração, protocolo criptográfico e relação exata com o consenso geral NECO permanecem pendentes. Nenhuma implementação foi declarada.


## Atualização lateral — separação entre consenso NECO e autorização MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §25](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#25-separacao-preferencial-entre-consenso-neco-e-autorizacao-de-operacoes-mwn--2026-12-17).
- **Decisão:** [DEC-BCE-027](REGISTRO_DECISOES.md#dec-bce-027--separacao-preferencial-entre-consenso-neco-e-autorizacao-mwn).
- **Diretriz:** grupos distintos são a regra geral para o consenso NECO e a autorização de `mint`/`burn` MWN. A sobreposição de um nó validador NECO no grupo autorizador é admitida como exceção quando houver insuficiência de Necowalkers reais elegíveis.
- **Arquitetura híbrida:** nós reais permanecem prioritários; infraestrutura virtual complementa a capacidade e a continuidade operacional, sem ser contabilizada automaticamente como participantes independentes.
- **PoUW:** participação em grupo não gera UMS automaticamente; somente trabalho útil efetivamente executado e tecnicamente válido pode ser reconhecido segundo as regras aplicáveis.
- **Limites:** critérios de insuficiência, acionamento/duração da exceção, composição, seleção, quórum e protocolo permanecem pendentes. Nenhuma implementação foi declarada.


## Atualização lateral — grupos independentes de autorização para cada operação MWN (2026-12-17)

- **Fonte canônica:** [DOM-20 §26](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#26-grupos-de-autorizacao-independentes-para-cada-operacao-mwn--2026-12-17).
- **Decisão:** [DEC-BCE-028](REGISTRO_DECISOES.md#dec-bce-028--grupos-independentes-de-autorizacao-para-cada-operacao-mwn).
- **Diretriz:** cada operação de 'mint' e cada operação de 'burn' terá seu próprio grupo temporário, selecionado dinamicamente e de forma independente. Não haverá compartilhamento automático de composição nem grupo permanente único para todas as operações.
- **Relação com DEC-BCE-027:** mantém-se a separação preferencial entre consenso NECO e autorização MWN, com a exceção de sobreposição já definida para insuficiência de Necowalkers reais elegíveis.
- **PoUW:** inclusão no grupo não gera UMS automaticamente; é necessário trabalho útil efetivamente executado e tecnicamente válido.
- **Limites:** quantidade de participantes, quórum, critérios de seleção, substituição, indisponibilidade e eventual coincidência de participantes entre operações distintas permanecem pendentes. Nenhuma implementação foi declarada.


## Atualização lateral — Genesis UMS e antecipação de liquidez para expansão (2026-12-19)

- **Fonte canônica:** [DOM-20 §28](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#28-genesis-ums-liquidez-de-entrada-e-antecipacao-de-expansao-pela-neco--2026-12-19).
- **Decisão/registro:** [DEC-BCE-029](REGISTRO_DECISOES.md#dec-bce-029--genesis-ums-e-antecipacao-de-liquidez-para-expansao-da-rede).
- **Síntese:** a Genesis UMS permite o bootstrap inicial; a expansão pode exigir liquidez adicional antes que novos participantes tenham produzido UMS por PoUW. A hipótese é priorizar MWN já disponíveis no mercado e, se insuficientes, permitir antecipação limitada pela NECO, liquidada futuramente em UMS produzidas por PoUW, com queima das MWN correspondentes.
- **Distinção:** remuneração PoUW e antecipação de liquidez são categorias econômicas diferentes.
- **Pendências:** critérios de escassez, limites, contabilização, liquidação compatível com UMS pessoais/não transferíveis, queima, perdas, governança e auditoria. Nenhum mecanismo foi declarado implementado.

- **Refinamento essencial:** a antecipação é exclusivamente sistêmica e não pode financiar a NECO. Créditos registrados na carteira da NECO para rastreabilidade devem ser imediatamente vinculados a débito/queima equivalente, sem saldo livre ou apropriável. O exemplo de 1.000 UMS/s por dez segundos liquidando 10.000 UMS é ilustrativo, não parâmetro aprovado.
- **Classificação corrigida:** manutenção da liquidez e estabilidade sistêmica constitui PoUW operacional, pois é trabalho útil necessário à continuidade e à capacidade de atendimento da rede. Somente PoUW gera UMS; o mecanismo não é exceção a essa regra. Atomicidade, ordem de liquidação, falhas parciais e conciliação entre UMS e MWN permanecem pendentes.


## Correção conceitual — manutenção de liquidez como PoUW operacional (2026-12-19)

- **Fonte canônica:** [DOM-20 §28.9](temas/economia-ums-mwn-pouw-liquidez-distribuida.md#289-manutencao-de-liquidez-como-pouw-operacional--correcao-conceitual-2026-12-19).
- **Registro:** [DEC-BCE-029](REGISTRO_DECISOES.md#dec-bce-029--genesis-ums-e-antecipacao-de-liquidez-para-expansao-da-rede).
- **Correção:** manutenção da liquidez e estabilidade sistêmica é trabalho útil e modalidade de PoUW operacional. O PoUW abrange contribuições diretas, operacionais e estruturais; somente PoUW gera UMS. O crédito de manutenção de liquidez registra essa modalidade, sem constituir exceção à regra.
- **Regra preservada:** a NECO administra o mecanismo, mas não pode acumular ou apropriar-se dos créditos de liquidação como financiamento próprio; permanecem os lançamentos vinculados e a baixa/queima correspondente.


## Atualização conceitual — todos os NECOwalkers são consumidores e contribuintes; classificação por nós deficitários e superavitários (2026-12-19)

- **Fonte canônica:** [DOM-22 §10](temas/economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19).
- **Decisão:** [DEC-BCE-030](REGISTRO_DECISOES.md#dec-bce-030--participacao-economica-universal-e-classificacao-por-nos-deficitarios-e-superavitarios).
- **Regra:** todo NECOwalker é simultaneamente consumidor e contribuinte. Não existem perfis mutuamente exclusivos de usuários consumidores e usuários contribuintes. Todo participante consome recursos para operar e contribui, no mínimo, com a parcela compulsória de 1% de armazenamento e processamento destinada à rede, sem remuneração individual por essa parcela. Contribuições voluntárias adicionais podem ser reconhecidas por PoUW.
- **Classificação econômica:** nós são deficitários ou superavitários conforme o resultado líquido entre consumo e remuneração por contribuições úteis. Uma carteira unificada consolida os resultados de todos os nós associados ao mesmo DID.
- **Bônus de boas-vindas:** oferece capacidade inicial para que o novo participante conecte dispositivos, opere e comece a formar seu resultado econômico consolidado sem exigência de compra imediata de MWN.
- **Limites:** definição conceitual. Não declara implementados bônus, medição por nó, carteira unificada ou contabilização consolidada.


## Complemento — compensação consolidada e excedente monetizável da carteira (2026-12-19)

- **Fonte canônica:** [DOM-22 §10.1](temas/economia-centrada-no-meshwalker-carteira-unificada.md#101-compensacao-economica-consolidada-e-excedente-monetizavel-da-carteira--2026-12-19).
- **Decisão relacionada:** [DEC-BCE-030](REGISTRO_DECISOES.md#dec-bce-030--participacao-economica-universal-e-classificacao-por-nos-deficitarios-e-superavitarios).
- **Regra:** excedentes de nós superavitários podem absorver o consumo de nós deficitários associados à mesma carteira unificada, sem transferências entre carteiras ou titularidades por dispositivo.
- **Excedente líquido:** UMS remanescentes após o consumo consolidado podem ser acumuladas ou, conforme conversibilidade e condições de mercado, convertidas em MWN e vendidas. O conjunto de dispositivos pode, portanto, gerar receita líquida mesmo contendo nós individualmente deficitários.
- **Limite:** não há garantia de preço, liquidez ou receita; conversão e venda dependem das regras aplicáveis. Registro conceitual, sem declaração de implementação.


## Registro lateral — módulos federados FSM/FPM (2026-12-19)

- [DOM-26 — Módulos Federados de Armazenamento e Processamento](temas/modulos-federados-fsm-fpm.md) é a fonte canônica integrada dos requisitos e lacunas FSM/FPM, incluindo sandbox.
- DOM-01 §14.3, DOM-20 §22 e DOM-22 §10 permanecem as fontes canônicas das regras econômicas; DOM-24 continua restrito a agentes/serviços de IA.
- Checkpoint/RCFT: [RCFT FSM/FPM](sessoes/2026-12-19_rcft-fsm-fpm.md).
- Estado: conceito/requisitos registrados; implementação, especificação técnica e operação não confirmadas. Fila principal F3.3 preservada em `MISSION_0011/F3.3-COORD-008`.


## Atualização lateral — oportunidade externa Raspberry Pi 4 / Wi‑Fi HaLow (2026-12-24)

- **Fonte canônica:** [DOM-03 §18](temas/rede-mesh-comunicacao-e-roteamento.md#18-oportunidade-externa--experimento-raspberry-pi-4-com-wi-fi-halow-2026-12-24).
- **Relato:** desenvolvedor/entusiasta independente teria criado conexão descrita como mesh com Raspberry Pi 4 e Wi‑Fi HaLow, conectando dois equipamentos a até 1,5 km em visada direta.
- **Classificação:** relato externo não verificado; não há ainda identidade dos autores, link, repositório, configuração, logs ou medições. Não confirma encaminhamento multi-salto, desempenho reproduzível ou integração NECO.
- **Oportunidade:** estabelecer contato, reconhecer a autoria, solicitar demonstração e documentação e avaliar colaboração/interoperabilidade com a arquitetura NECO.
- **Próximo passo:** obter nome ou link da publicação/projeto para iniciar a aproximação; em seguida, validar topologia, rádio, antenas, potência, firmware, condições regulatórias e medições. Nenhuma adoção tecnológica foi decidida.
