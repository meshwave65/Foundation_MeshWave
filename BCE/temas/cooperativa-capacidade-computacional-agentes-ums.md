# Cooperativa de capacidade computacional e contribuição voluntária de agentes

**Identificador curatorial:** DOM-24  
**Tipo:** documento temático conceitual  
**Data do registro:** 2026-11-27  
**Estado:** CONCEITO REGISTRADO — modelo econômico-operacional preliminar; conformidade externa, regras definitivas e implementação não confirmadas  
**Última atualização:** 2026-12-16 — delimitação do escopo de agentes frente à contribuição mínima geral do Meshwalker  
**Relações:** DOM-20 (PoUW, UMS e MWN); DOM-22 (economia centrada no MeshWalker); DOM-23 (aferição de serviços); missão SCP-TASK-000007 / PoUW-01  
**Registro operacional relacionado:** OR-COOP-UMS-001, documento 75, versão 1, publicado no SCP em 2026-11-27.

---

## 1. Objetivo e escopo

Registrar o conceito de uma cooperativa de capacidade computacional na MeshWave, na qual participantes possam, voluntariamente, disponibilizar agentes e recursos de contas de serviços de inteligência artificial para ampliar a capacidade coletiva da rede. O participante contribui com capacidade que esteja legitimamente autorizado a disponibilizar e, em contrapartida, pode usufruir da capacidade coletiva e receber reconhecimento interno segundo as regras da MeshWave.

O modelo deve ser entendido como uma hipótese de cooperação e compartilhamento de capacidade, não como autorização para compartilhar credenciais, revender contas, contornar limites de fornecedores ou operar serviços em desacordo com seus contratos.

Este documento registra o entendimento e as decisões conceituais informadas pelo responsável. Não constitui parecer jurídico ou tributário, validação de termos de fornecedores, especificação técnica final nem comprovação de implementação.

## 2. Conceitos e terminologia

### 2.1 Cooperativa de capacidade computacional

Arranjo de participação voluntária no qual diversos participantes disponibilizam, dentro de limites e permissões aplicáveis, capacidade de agentes e serviços para compor uma capacidade coletiva coordenada pela MeshWave.

A expressão “cooperativa” descreve aqui o princípio operacional de contribuição e benefício mútuos. Não define, por si só, a natureza jurídica da organização, dos vínculos entre participantes ou das operações realizadas.

### 2.2 Contribuição de agentes

A contribuição pode envolver a disponibilização temporária ou condicionada de capacidade de execução de agentes associados a serviços externos de IA. A contribuição não significa, por definição, transferência de titularidade da conta, cessão irrestrita de credenciais ou venda direta da conta do participante.

A forma concreta de disponibilização — autorização delegada, integração oficial, sessão controlada, API ou outro mecanismo — permanece dependente das capacidades técnicas e das regras de cada fornecedor. Não se presume que todos esses mecanismos sejam permitidos.

### 2.3 Benefício coletivo

O participante pode obter acesso à capacidade agregada da rede em condições definidas pela governança MeshWave. O benefício não é uma promessa de disponibilidade ininterrupta, de quantidade fixa de créditos ou de equivalência financeira entre contribuição e consumo.

A lógica é de reciprocidade sistêmica: participantes podem contribuir e também usufruir da capacidade que outros participantes disponibilizam, observadas as regras de alocação, prioridade, disponibilidade e integridade.

## 3. Modelo conceitual de funcionamento

1. Um participante manifesta adesão voluntária à contribuição de capacidade.
2. A MeshWave identifica quais agentes, serviços e limites podem ser disponibilizados de forma autorizada.
3. A capacidade elegível é registrada e exposta ao mecanismo de orquestração, sem pressupor compartilhamento de senha ou credencial em texto aberto.
4. A SOFIA pode coordenar a alocação dos agentes conforme políticas de missão, capacidade, disponibilidade, custo, latência, limites e demais requisitos.
5. O sistema registra a contribuição efetivamente realizada e avalia sua utilidade para a rede.
6. O participante pode usufruir da capacidade coletiva e receber o reconhecimento interno aplicável, segundo regras ainda sujeitas a especificação.
7. O participante deve poder suspender ou retirar sua contribuição conforme regras de encerramento, tarefas em andamento e obrigações previamente aceitas.

A contribuição declarada não deve ser confundida com capacidade efetivamente disponível, execução concluída ou trabalho útil comprovado. A contabilização econômica deve considerar evidências de execução, utilidade, qualidade e integridade, em linha com os princípios PoUW do DOM-20.

## 4. Exemplo de escala — hipótese ilustrativa

Foi discutida a hipótese de milhares de participantes em planos gratuitos de fornecedores de IA, cada qual com uma franquia diária ilustrativa de aproximadamente 300 créditos. A soma poderia representar capacidade coletiva relevante para determinadas classes de trabalho.

Esse exemplo é estritamente ilustrativo. Não representa:
- disponibilidade universal ou permanente de 300 créditos por conta;
- garantia de que créditos sejam fungíveis, compartilháveis ou agregáveis;
- autorização dos fornecedores para uso cooperativo;
- equivalência entre créditos de fornecedores ou modelos diferentes;
- capacidade efetiva calculada, testada ou contratada pela MeshWave.

A capacidade agregada real dependeria de limites individuais, janelas de renovação, políticas antiabuso, quotas, disponibilidade, desempenho, heterogeneidade dos modelos e permissões contratuais.

## 5. Natureza e limites da UMS no modelo cooperativo

### 5.1 Natureza interna

A UMS é uma unidade de utilidade e contabilização interna, pessoal e vinculada à carteira individual do Meshwalker. Sua natureza e seu uso no contexto cooperativo devem respeitar o princípio de isolamento operacional: UMS não circula diretamente entre carteiras de participantes nem atravessa a fronteira externa como UMS.

### 5.2 Proibição de transferência direta

A contribuição cooperativa não constitui compra e venda de UMS entre participantes. Não existe mecanismo de transferência direta de UMS entre carteiras individuais. A movimentação de capacidade/valor entre titulares exige conversão em MWN no Gateway MW-Ex e transferência do MWN no ambiente externo.

### 5.3 Conversão e fronteira UMS/MWN

O MW-Ex é o gateway técnico entre o ambiente interno e o externo. A UMS permanece no ecossistema; o ativo que atravessa a fronteira e pode circular externamente é MWN. O MW-Ex não é marketplace interno, não oferece livro de ofertas ou matching entre participantes e não liquida financeiramente acordos privados realizados fora do sistema.

A eventual reconversão de MWN em UMS na carteira de destino depende das funcionalidades e regras efetivamente disponíveis. Não se presume reconversão automática ou obrigatória.

A definição econômica e arquitetural completa, incluindo o fluxo e a analogia do pacote MWN, está concentrada na fonte canônica [DOM-20 §19 — Isolamento operacional das UMS e pacote MWN](economia-ums-mwn-pouw-liquidez-distribuida.md#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).

### 5.4 Interpretação econômica pretendida

A caracterização pretendida pelo responsável é a de contribuição cooperativa de capacidade, com benefício recíproco e reconhecimento interno para uso na rede, em vez de venda direta da conta de IA ou venda direta da capacidade por dinheiro entre participantes.

Essa é a descrição conceitual do modelo. Não determina, por si só, como a operação será classificada juridicamente, contratualmente ou tributariamente. A classificação dependerá da substância das operações, dos direitos e obrigações envolvidos, da forma de remuneração, da conversibilidade, da habitualidade e das normas aplicáveis.

## 6. Governança inicial considerada

Foi aventada como hipótese de governança inicial a possibilidade de administradores terem acesso operacional de supervisão aos agentes integrados e de aprovarem Termos de Referência (TRs) de outros participantes.

Essa possibilidade ainda não constitui política aprovada nem desenho de autorização final. Antes de qualquer implantação, devem ser definidos:
- escopo exato do acesso administrativo e princípio do menor privilégio;
- separação entre supervisão, execução e aprovação;
- trilha de auditoria de acessos e decisões;
- consentimento e revogação pelo titular;
- proteção de dados, segredos e conteúdo das tarefas;
- critérios de aprovação, contestação e responsabilização;
- limites para impedir que acesso administrativo implique uso não autorizado da conta ou dos dados do participante.

## 7. Questões contratuais, técnicas e de conformidade

### 7.1 Termos dos fornecedores de IA

**PENDÊNCIA CRÍTICA:** não foi demonstrado que os termos de uso dos fornecedores permitem agregar, compartilhar ou disponibilizar a terceiros a capacidade de contas gratuitas ou pagas, nem delegar o uso de agentes entre participantes.

Cada fornecedor deve ser analisado separadamente. A existência de um programa de créditos, franquia gratuita, API ou agente não implica permissão de uso cooperativo. Não se deve iniciar operação com contas reais antes de verificar os termos, políticas de uso, limites técnicos e mecanismos oficiais de delegação de cada fornecedor.

### 7.2 Segurança e privacidade

O desenho deve evitar compartilhamento de senhas e tokens em claro, limitar escopos de autorização, proteger segredos, isolar dados entre participantes, registrar acessos e permitir revogação. O agente contribuído não deve expor conversas, arquivos, histórico ou dados do titular a outros participantes sem autorização específica.

### 7.3 Integridade e mensuração

O sistema deve distinguir capacidade anunciada, capacidade disponível, execução realizada e utilidade efetivamente entregue. Atribuição de UMS deve observar critérios PoUW, evitando remuneração por mera disponibilidade declarada, consumo artificial, repetição sem benefício ou demanda fabricada.

### 7.4 Retirada e continuidade

Devem ser definidos efeitos da retirada de um participante sobre tarefas em execução, filas, resultados, dados temporários, compromissos assumidos e eventual reconhecimento de contribuições já concluídas.

## 8. Consulta formal à Receita Federal

O responsável informou ter protocolado consulta formal à Receita Federal em **09/10/2025**, sob o processo **10265.426240/2025-40**. Segundo o relato, houve movimentação em fevereiro de 2026 com emissão de Termo de Preparo, indicando que o processo avançou para etapa de análise/preparação para julgamento.

**Estado registrado:** resposta final não confirmada como emitida; consulta tratada como pendente. O Termo de Preparo não deve ser apresentado como decisão favorável, homologação, aprovação do modelo ou certificação tributária.

O responsável entende que eventual resposta final favorável poderá reforçar sua argumentação sobre a natureza das operações. Essa consequência é uma expectativa, não um resultado já obtido. Quando disponível, a resposta final deverá ser examinada em seu escopo e condições exatos, sem extrapolar sua aplicação para operações ou estruturas não abrangidas pela consulta.

## 9. Decisões conceituais e estado de validação

| Item | Estado | Registro |
|---|---|---|
| Contribuição voluntária de capacidade por participantes | CONCEITO INFORMADO | Modelo cooperativo a detalhar |
| Benefício recíproco pela capacidade coletiva | CONCEITO INFORMADO | Regras de alocação pendentes |
| UMS como unidade interna, sem valor financeiro inerente dentro da rede | ESCLARECIMENTO EXPRESSO | Não confundir com ativo cripto |
| Proibição de venda ou transferência direta de UMS entre participantes | ESCLARECIMENTO EXPRESSO | Conversão prévia em ativo cripto é necessária para circulação externa/negociação |
| Exemplo de milhares de contas com 300 créditos diários | HIPÓTESE ILUSTRATIVA | Não validada nem garantida |
| Permissão dos fornecedores para agregação de contas/capacidade | NÃO CONFIRMADA | Verificação por fornecedor é bloqueante |
| Acesso administrativo amplo e aprovação de TRs | HIPÓTESE DE GOVERNANÇA | Exige política e controles |
| Natureza jurídica/tributária da cooperação | NÃO CONCLUÍDA | Não decorre apenas da descrição econômica |
| Consulta RFB | PENDENTE, CONFORME RELATO | Processo e Termo de Preparo registrados; decisão final não confirmada |
| Implementação operacional | NÃO CONFIRMADA | Nenhum código ou ambiente foi auditado nesta atualização |

## 10. Relações com outros documentos

- BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md (DOM-20): princípios PoUW, UMS, conversão e circulação; deve ser lido em conjunto com as restrições explícitas de UMS deste documento.
- BCE/temas/economia-centrada-no-meshwalker-carteira-unificada.md (DOM-22): identidade do participante e consolidação econômica.
- BCE/temas/afericao-servicos-qualidade-e-privacidade.md (DOM-23): possível relação com aferição, qualidade e privacidade por adesão.
- SCP SCP-TASK-000007 / PoUW-01: missão relacionada ao primeiro experimento de geração de UMS por trabalho computacional útil.
- SCP OR-COOP-UMS-001, documento 75, v1: registro operacional detalhado da discussão que originou este documento. O documento SCP e esta entrada BCE são registros complementares, não substitutos um do outro.

## 11. Lacunas e próximo passo

1. Obter e examinar os termos e políticas oficiais de cada fornecedor de IA considerado para contribuição; registrar separadamente o que é permitido, proibido ou ambíguo.
2. Definir mecanismo técnico de contribuição sem compartilhamento inseguro de credenciais e com consentimento revogável.
3. Especificar medição de capacidade, execução, utilidade, disponibilidade e atribuição de UMS.
4. Definir governança, privilégios administrativos, aprovação de TRs, auditoria e proteção de dados.
5. Reconciliar formalmente a regra de conversão UMS/ativo cripto com a terminologia e os fluxos já descritos no DOM-20, preservando o histórico e eliminando ambiguidades.
6. Acompanhar o processo RFB até decisão final e avaliar somente o alcance efetivo da resposta.
7. Não iniciar agregação operacional de contas reais antes de resolver as permissões contratuais e os controles mínimos de segurança.

## 12. Histórico de versões

- **v0.1 — 2026-11-27:** criação do registro conceitual a partir de esclarecimentos do responsável e do OR OR-COOP-UMS-001 do SCP. Nenhuma fonte bruta em KNOWLEDGE/ foi aberta; nenhuma implementação ou permissão de fornecedor foi validada.

## 13. Delimitação frente à contribuição mínima geral do Meshwalker — 2026-12-16

Este DOM continua tratando especificamente da contribuição voluntária de agentes e serviços de IA. Ele não define a regra geral de participação de todo Meshwalker nem substitui o princípio de contribuição mínima compulsória de armazenamento e processamento.

A distinção entre a parcela mínima pertencente à rede, sem geração de UMS individual, e as capacidades voluntárias adicionais que podem gerar UMS está registrada nas fontes canônicas [DOM-01 §14.3](visao-geral-ecossistema-meshwave.md#143-contribuicao-minima-e-contribuicao-voluntaria) e [DOM-20 §22](economia-ums-mwn-pouw-liquidez-distribuida.md#22-contribuicao-minima-da-rede-contribuicao-voluntaria-e-reconhecimento-em-ums--2026-12-16).

A contribuição de agentes/serviços de IA descrita neste DOM é uma categoria de contribuição voluntária adicional, sujeita às permissões dos fornecedores, segurança, privacidade, aferição e critérios PoUW aqui registrados. A regra geral de provedor-consumidor permanente do Meshwalker está também sintetizada no [DOM-22 §9](economia-centrada-no-meshwalker-carteira-unificada.md#9-meshwalker-como-provedor-e-consumidor-permanente--2026-12-16).

Não se altera o estado das validações contratuais, jurídicas, tributárias ou técnicas deste documento.
