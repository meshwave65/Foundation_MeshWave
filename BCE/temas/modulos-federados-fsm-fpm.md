# Módulos Federados de Armazenamento e Processamento — FSM/FPM

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | DOM-26 |
| Status | CONCEITO REGISTRADO — implementação, segurança, medição e operação não confirmadas |
| Versão do documento | 0.1.0 |
| Baseline conceitual dos módulos | 1.0 — convenção de versão do projeto; não significa código ou release implementado |
| Última atualização | 2026-12-19 |
| Curador | Manus — RCFT-NECO-FSM-FPM-2026-12-19 |
| Confiança geral | Média para requisitos explicitamente informados; baixa para arquitetura e execução |
| Documento relacionado no índice | [BCE/INDICE_CURATORIAL.md](../INDICE_CURATORIAL.md) |

## PARTE I — REALIDADE CONSTATADA (AS-IS)

Esta parte registra somente fatos verificáveis no escopo documental desta atualização. A existência de um requisito, README ou documento não comprova módulo executável, sandbox segura, disponibilidade de recursos ou uso em produção.

## 1. Resumo executivo

FSM (Federated Storage Module) e FPM (Federated Processing Module) são os nomes dos dois módulos solicitados para permitir que telefones e computadores participem de armazenamento e processamento federados. Foi solicitado também um ambiente isolado no equipamento do participante para uso dos módulos. Nesta curadoria, esses elementos são requisitos e visão de produto, não software cuja execução tenha sido demonstrada.

Foram criados repositórios GitHub privados independentes `meshwave65/fsm` e `meshwave65/fpm`, cada qual com README inicial, conforme o estado operacional registrado no [RCFT da frente FSM/FPM](../sessoes/2026-12-19_rcft-fsm-fpm.md). As versões locais corrigidas dos READMEs e o conteúdo completo dos repositórios não foram auditados novamente nesta unidade. Não há, neste DOM, evidência de código compilável, pacote instalável, build, teste, sandbox ou operação federada.

A regra econômica geral da parcela compulsória e das contribuições voluntárias não é redefinida aqui: sua fonte canônica é [DOM-01 §14.3](visao-geral-ecossistema-meshwave.md#143-contribuicao-minima-e-contribuicao-voluntaria), com detalhamento econômico em [DOM-20 §22](economia-ums-mwn-pouw-liquidez-distribuida.md#22-contribuicao-minima-da-rede-contribuicao-voluntaria-e-reconhecimento-em-ums--2026-12-16) e participação por dispositivo/carteira em [DOM-22 §10](economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19). DOM-26 registra apenas implicações para os dois módulos.

## 2. Escopo e limites

Este DOM cobre o propósito, as fronteiras conceituais e as questões técnicas dos módulos FSM e FPM, sua possível instalação em telefones/computadores e a sandbox local que os deverá conter. Trata requisitos de contribuição e remuneração somente no nível necessário para explicar a integração dos módulos, remetendo às fontes econômicas canônicas.

Não especifica plataforma, linguagem, arquitetura de contêiner, algoritmo, protocolo de rede, scheduler, formato de dados, API, mecanismo de isolamento, SLA, critérios de elegibilidade ou fórmula de UMS. Não é especificação de segurança, parecer jurídico, TR validado, missão despachada ou declaração de implementação.

## 3. Terminologia

| Termo | Definição de trabalho | Estado |
|---|---|---|
| FSM | Federated Storage Module; módulo pretendido para disponibilizar armazenamento de dispositivos participantes à rede, dentro de políticas e limites a especificar. | Nome e finalidade solicitados; implementação não confirmada. |
| FPM | Federated Processing Module; módulo pretendido para disponibilizar capacidade de processamento de dispositivos participantes à rede, dentro de políticas e limites a especificar. | Nome e finalidade solicitados; implementação não confirmada. |
| Sandbox do participante | Ambiente local isolado pretendido para limitar o acesso e a execução dos módulos no dispositivo do participante. | Requisito de produto; modelo de ameaça e tecnologia não definidos. |
| Parcela compulsória mínima | Contribuição de 1% de armazenamento e 1% de processamento destinada à rede, sem remuneração individual por essa parcela. | Princípio conceitual; ver fontes canônicas indicadas acima. |
| Capacidade voluntária adicional | Recursos que excedem a parcela mínima e que o participante pode optar por ofertar, incluindo quantidade e horários segundo a solicitação. | Requisito explícito; medição, regras de oferta e cancelamento ainda não especificadas. |
| UMS | Unidade interna de utilidade/contabilização. Eventual remuneração por uso adicional depende de critérios de utilidade/PoUW e das regras econômicas canônicas; não se define escala neste DOM. | Conceito econômico remetido a DOM-20. |

## 4. Estado da arte atual

### 4.1 Capacidades e comportamento observados

- **Fato operacional reportado e registrado no RCFT:** foram criados repositórios privados independentes `fsm` e `fpm`, cada um com README inicial.
- **Não auditado nesta unidade:** conteúdo completo do código dos repositórios, branches, commits, workflows, imagens de release, artefatos de instalação e testes.
- **Não confirmado:** software de armazenamento ou processamento, integração com identidade/DID, descoberta e alocação federada, envio/recuperação de dados, execução de jobs, sandbox local, medição de capacidade, contabilização, PoUW, remuneração em UMS, instalação Android/iOS/Windows/macOS/Linux ou operação em produção.
- A presença de repositórios e READMEs não implica código, build, teste ou implantação.

### 4.2 Componentes e responsabilidades observados

Nenhuma fronteira técnica ou interface foi verificada. Os papéis FSM, FPM e sandbox descritos na Parte II são propostas/requisitos derivados da solicitação, não componentes implementados.

### 4.3 Interfaces, entradas e saídas observadas

Não foram confirmadas APIs, protocolos, formatos, fluxos ou contratos de dados entre FSM, FPM, sandbox, SOFIA/SCP, identidade, orquestração ou ledger econômico.

### 4.4 Requisitos e limitações documentais

A solicitação define dispositivos-alvo amplos (telefones ou computadores), dois módulos separados, uma sandbox no equipamento e a regra de participação mínima/voluntária. Não determina sistemas operacionais suportados, capacidade elegível, período de medição ou como preservar o controle do participante. A base de cálculo exata do 1% permanece indefinida no registro operacional desta frente.

### 4.5 Implementado, prototipado ou apenas proposto

| Categoria | Estado nesta cobertura |
|---|---|
| Implementado | Nenhuma implementação FSM/FPM foi inspecionada ou confirmada. |
| Implantado/executado/testado/validado | Nenhum estado foi confirmado. |
| Especificado conceitualmente | Nomes, propósito geral, dispositivos-alvo, sandbox local e regras gerais de contribuição foram informados; a especificação técnica não existe/ não foi verificada. |
| Hipóteses | Arquiteturas, mecanismos de isolamento, distribuição de jobs/dados e métricas são lacunas, não soluções adotadas. |

## PARTE II — VISÕES, PROPOSTAS E EVOLUÇÃO (TO-BE)

As visões abaixo provêm da solicitação explícita do responsável em 2026-12-19 e estão classificadas como requisitos de produto/conceito. Não equivalem a aprovação de desenho técnico, execução, validação de segurança ou implementação.

## 5. Arquitetura e modelo conceitual

### 5.1 Visão/proposta V-FSMFPM-01 — dois módulos federados com sandbox local

- **Origem/data:** solicitação do responsável, persistida no RCFT-NECO-FSM-FPM-2026-12-19, 2026-12-19.
- **Classificação/estado:** requisito e proposta conceitual explícitos; arquitetura técnica em discussão/não especificada.
- **Formulação:** criar dois módulos independentes, FSM para armazenamento federado e FPM para processamento federado, inicialmente simples se necessário, destinados a telefones ou computadores; criar uma sandbox no dispositivo participante para uso dos módulos.
- **Pressupostos:** participantes podem possuir diferentes classes de hardware, sistemas operacionais, conectividade e disponibilidade; tais diferenças ainda não foram modeladas.
- **Relação com AS-IS:** os repositórios independentes e READMEs iniciais são pontos documentais de partida; não se confirmou implementação de módulo nem sandbox.
- **Impactos/dependências:** identidade e associação dispositivo–participante (DOM-04/DOM-22), orquestração de recursos (DOM-01/DOM-02), isolamento e privacidade (DOM-14), APIs e protocolos (DOM-15), instalação e operação (DOM-10/DOM-13), e critérios PoUW/UMS (DOM-20).

### 5.2 Papéis conceituais propostos

- **FSM:** reservar/gerir capacidade autorizada de armazenamento e cooperar com a orquestração da rede; quais dados, réplicas, retenção, cifragem, disponibilidade e recuperação são admissíveis está em aberto.
- **FPM:** disponibilizar processamento autorizado para tarefas elegíveis da rede; seleção de tarefas, dados de entrada/saída, execução verificável, concorrência, recursos e falhas estão em aberto.
- **Sandbox:** fornecer fronteira local de isolamento para execução dos módulos e, conforme especificação futura, restringir seus acessos a recursos/dados. Não há tecnologia, modelo de ameaça ou garantia de contenção escolhidos.
- **Controle do participante:** o participante deverá conseguir configurar capacidade adicional e horários segundo a formulação do responsável. Revogação, tratamento de trabalho já aceito e disponibilidade mínima ainda precisam ser definidos.

Esses papéis são formulações funcionais mínimas para organizar o domínio. Não estabelecem topologia, hierarquia, protocolo ou decisão de implementação.

### 5.3 Fluxo conceitual mínimo a especificar

1. Associar equipamento e capacidade ao participante autorizado.
2. Identificar o limite compulsório e as ofertas adicionais, sem presumir fórmula ou unidade de medição.
3. Aplicar políticas de sandbox e autorização antes de disponibilizar recurso.
4. Descobrir e alocar armazenamento ou processamento somente conforme política e necessidade legítima da rede.
5. Medir a parcela utilizada e preservar evidência suficiente para auditoria.
6. Reconhecer eventual contribuição adicional usada pela rede conforme os critérios canônicos de PoUW/UMS; não remunerar individualmente a parcela mínima.
7. Permitir suspensão/retirada conforme regras a definir, mantendo integridade de tarefas/dados em curso.

A sequência é um esqueleto de questões de desenho, não um fluxo existente nem uma proposta de protocolo aprovada.

## 6. Fluxos e casos de uso

| Caso | Intenção | Evidência/estado |
|---|---|---|
| Participação mínima | O dispositivo entrega à rede o mínimo compulsório de 1% de armazenamento e processamento. | Conceito explícito; não há cálculo, medidor ou execução confirmados. |
| Oferta adicional programada | O participante define recurso adicional e horários em que pode ser oferecido. | Requisito explícito; interface, persistência e enforcement não definidos. |
| Uso remunerável de capacidade extra | Se a rede usar capacidade adicional, a contribuição útil pode ser remunerada em UMS segundo as regras aplicáveis. | Requisito explícito; critérios de uso, utilidade, cálculo e crédito não especificados aqui. |
| Execução isolada no dispositivo | FSM/FPM executam no ambiente sandbox do participante. | Requisito explícito; tecnologia, ameaça e eficácia não testadas. |

## 7. Código, algoritmos e parâmetros

Não há código ou algoritmo confirmado neste DOM. Nenhum parâmetro técnico é aprovado. O percentual compulsório informado é 1% para cada recurso (armazenamento e processamento); sua base, janela, aferição e tratamento de capacidade indisponível precisam de especificação. A definição econômica/PoUW/UMS deve ser consultada em DOM-20, sem duplicação.

## 8. Evidências e proveniência

| Evidência | Tipo | Referência | O que sustenta | Limitações |
|---|---|---|---|---|
| E-FSMFPM-01 | Instrução explícita do responsável, 2026-12-19 | RCFT [FSM/FPM](../sessoes/2026-12-19_rcft-fsm-fpm.md), seção “Requisitos e decisões classificados” | Dois módulos, dispositivos, sandbox e requisitos de participação | Proveniência de conversa registrada no RCFT; não é especificação técnica nem evidência de implementação. |
| E-FSMFPM-02 | Estado operacional reportado | Mesmo RCFT, seção “Estado verificado” | Repositórios `meshwave65/fsm` e `meshwave65/fpm` privados e READMEs iniciais existentes | Código e histórico remoto não foram auditados nesta unidade; estado registrado em 2026-12-19. |
| E-FSMFPM-03 | BCE canônica | [DOM-01 §14.3](visao-geral-ecossistema-meshwave.md#143-contribuicao-minima-e-contribuicao-voluntaria), [DOM-20 §22](economia-ums-mwn-pouw-liquidez-distribuida.md#22-contribuicao-minima-da-rede-contribuicao-voluntaria-e-reconhecimento-em-ums--2026-12-16), [DOM-22 §10](economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19) | Regra geral econômica de contribuição, remuneração e participação | Definições conceituais; não demonstram mecanismos implementados. |

## 9. Evolução arqueológica

| Data/versão | Formulação/estado | Mudança | Proveniência/limites |
|---|---|---|---|
| 2026-12-16 | A BCE consolida o princípio geral *Be the Network*, a contribuição mínima e a contribuição voluntária adicional. | Estabelece contexto institucional e econômico anterior à definição dos módulos. | DOM-01 §14.3, DOM-20 §22, DOM-22 §9; conceito, sem implementação confirmada. |
| 2026-12-19 | O responsável solicita FSM e FPM independentes para armazenamento/processamento federados em telefones/computadores, com sandbox local; define 1% compulsório e oferta voluntária adicional com remuneração em UMS quando usada pela rede. | Delimita módulos técnicos específicos; a base exata do 1% permanece em aberto. | RCFT desta frente e repositórios GitHub privados; especificação e execução não confirmadas. |

## 10. Decisões tomadas

Não há decisão técnica de arquitetura, sandbox, protocolo ou algoritmo registrada nesta versão. A decisão curatorial foi manter um DOM integrado FSM/FPM, pois os módulos compõem um único domínio de recursos federados e a sandbox é uma fronteira comum, sem conteúdo suficiente para justificar um DOM separado. As regras econômicas existentes permanecem em suas fontes canônicas e são referenciadas, não copiadas como especificação.

## 11. Propostas abandonadas, alternativas descartadas e caminhos sem saída

**Inventário pendente.** Nesta unidade não foi identificado nem auditado histórico suficiente para declarar propostas abandonadas, alternativas rejeitadas ou experimentos fracassados de FSM/FPM. Não se infere que nunca tenham existido.

## 12. Otimizações, correções e melhorias

Nenhuma otimização ou correção de código foi realizada. As cópias locais dos READMEs, mencionadas no RCFT, não foram incorporadas por esta atualização BCE.

## 13. Conflitos e incertezas

| ID | Questão | Fontes em conflito | Impacto | Próxima ação |
|---|---|---|---|---|
| C-FSMFPM-01 | Qual é a base exata de cálculo e a janela do 1% de armazenamento e processamento? | Requisito geral em DOM-01/20/22 versus ausência de métrica técnica | Impede quota, medição, conformidade e relato comparável | Responsável precisa definir base e janela; depois especificar cálculo verificável. |
| C-FSMFPM-02 | Como se reconhece quando a rede usou capacidade adicional e qual parcela é remunerável? | Princípio de remuneração PoUW em DOM-20 versus mecanismo ainda ausente | Afeta medição, evidência, UMS e contestação | Especificar eventos, utilidade, atribuição única, escala e recurso/contestação sem alterar a fonte econômica canônica. |
| C-FSMFPM-03 | Qual sandbox protege adequadamente dados, CPU, armazenamento, rede e credenciais? | Requisito de sandbox versus ausência de modelo de ameaça e implementação | Pode permitir acesso excessivo ou execução insegura | Elaborar modelo de ameaça e comparar opções adequadas às plataformas-alvo antes de escolher tecnologia. |

## 14. Lacunas e questões em aberto

1. Determinar base, janela e limites do 1% por tipo de recurso, inclusive como tratar capacidade variável, reservada, indisponível ou não utilizável.
2. Definir sistemas operacionais/plataformas de primeiro lançamento e o que significa instalação em telefone ou computador.
3. Definir modelo de ameaça, isolamento, permissões, atualização, assinatura, revogação, rede e proteção de dados da sandbox.
4. Especificar descoberta, oferta, agenda, alocação, suspensão, retirada, cancelamento e recuperação de falhas.
5. Determinar arquitetura e interfaces entre FSM, FPM, orquestração, identidade/DID e SOFIA/SCP; consultar DOM-02/04/06/15.
6. Definir política de armazenamento: tipos de dados, cifragem, replicação, disponibilidade, retenção, integridade, recuperação e eliminação.
7. Definir política de processamento: tarefas elegíveis, compatibilidade, execução, dados, resultados, qualidade, auditoria e prevenção de abuso.
8. Especificar medição de uso adicional e reconhecimento PoUW/UMS, em conformidade com DOM-20 e sem crédito por mera disponibilidade.
9. Construir e auditar implementação mínima; realizar testes de segurança, portabilidade, desempenho, consumo, falha e recuperação antes de alegar operação.
10. Reconciliar os READMEs corrigidos com o conhecimento canônico e publicá-los nos repositórios independentes quando a tarefa do pipeline GitHub for retomada.

## 15. Relações com outros documentos

- [DOM-01 §14.3 — Contribuição mínima e contribuição voluntária](visao-geral-ecossistema-meshwave.md#143-contribuicao-minima-e-contribuicao-voluntaria): fonte institucional canônica do princípio geral.
- [DOM-02 §15 — Arquitetura de orquestração heterogênea](arquitetura-geral-e-implantacao.md#15-atualizacao-conceitual--arquitetura-de-orquestracao-heterogenea-2026-12-16): recursos e orquestração de rede; FSM/FPM não estão demonstrados como componentes.
- [DOM-04 — Identidade, DIDs e identificador de equipamento](identidade-dids-e-identificador-de-equipamento.md): identidade do participante/dispositivo.
- [DOM-06 — SOFIA, agentes, missões e Oráculo](sofia-agentes-missoes-e-oraculo.md): sistema operacional e orquestração do ecossistema; integração específica pendente.
- DOM-10 — Android, dispositivos e compatibilidade: plataformas/dispositivos, ainda pendente de curadoria.
- DOM-13 — implantação, atualização e operação: instalação e operação, ainda pendente de curadoria.
- DOM-14 — segurança, privacidade, LGPD e governança: salvaguardas pertinentes, ainda pendente de curadoria.
- DOM-15 — APIs, integrações e protocolos: contratos de integração, ainda pendente de curadoria.
- [DOM-20 §22 — Contribuição mínima e capacidades voluntárias adicionais](economia-ums-mwn-pouw-liquidez-distribuida.md#22-contribuicao-minima-da-rede-contribuicao-voluntaria-e-reconhecimento-em-ums--2026-12-16): fonte econômica canônica da contribuição mínima, adicionais e remuneração.
- [DOM-22 §10 — NECOwalkers e resultado por nós](economia-centrada-no-meshwalker-carteira-unificada.md#10-todos-os-necowalkers-sao-simultaneamente-consumidores-e-contribuintes--nos-deficitarios-e-superavitarios-2026-12-19): consolidação de dispositivos e resultado do participante.
- [DOM-24 §13 — Fronteira de escopo](cooperativa-capacidade-computacional-agentes-ums.md#13-delimitacao-frente-a-contribuicao-minima-geral-do-meshwalker--2026-12-16): DOM-24 trata agentes/serviços de IA, não substitui o domínio geral FSM/FPM.
- [RCFT FSM/FPM](../sessoes/2026-12-19_rcft-fsm-fpm.md): estado operacional, requisitos e continuidade desta frente.

## 16. Histórico de versões

| Versão | Data | Alteração | Proveniência |
|---|---|---|---|
| 0.1.0 | 2026-12-19 | Criação do registro canônico integrado FSM/FPM; separa requisitos conceituais de implementação e referencia as fontes econômicas existentes. | RCFT-NECO-FSM-FPM-2026-12-19; commit a registrar após publicação. |

## 17. Próximo passo de curadoria

Após a publicação deste documento e atualização dos controles, retomar a frente de implementação/documentação fora da fila BCE: conferir o estado remoto dos repositórios `meshwave65/fsm` e `meshwave65/fpm`, atualizar os READMEs para apontar a este DOM-26 e registrar claramente que versão 1.0 é baseline conceitual, não release funcional. Para transformar o conceito em especificação executável, obter do responsável definição da base/janela do 1% e dos sistemas operacionais de primeiro lançamento; em seguida produzir requisitos de sandbox e critérios de aceite sem afirmar implementação antes de testes.
