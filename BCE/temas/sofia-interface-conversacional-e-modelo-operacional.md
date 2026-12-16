# SOFIA — Interface conversacional e modelo operacional

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `DOM-08` |
| Status | `CONCEITO CONSOLIDADO — especificação inicial; implementação a verificar` |
| Versão do documento | `0.2.1` |
| Última atualização | `2026-12-16` |
| Origem | Visão e definições do responsável, registradas em conversa em 2026-12-01 |
| Confiança sobre a visão | Alta — definição explícita do responsável |
| Confiança sobre o estado implementado | Não avaliada neste documento |
| Documento relacionado no índice | [Índice curatorial](../INDICE_CURATORIAL.md) |

> **Natureza deste documento:** registra o modelo de produto e a experiência desejada para SOFIA no SCP/Shangrillah. Não é uma auditoria do frontend atual, nem afirma que os comportamentos descritos já estejam implementados. Requisitos derivados da visão aprovada são separados de decisões técnicas ainda não tomadas.

## 1. Visão do produto

SOFIA é o sistema operacional do ecossistema MeshWave. O SCP (SofiaControlPanel) é a interface inteligente e conversacional pela qual o usuário interage com SOFIA. O usuário deve poder expressar necessidades em linguagem natural, de forma textual ou por voz, sem precisar conhecer a estrutura interna do sistema nem aprender a operar módulos administrativos.

A experiência deve se aproximar de uma conversa natural com uma assistente pessoal: o usuário explica o que deseja; SOFIA interpreta a intenção, consulta ou aciona os recursos necessários, conduz confirmações quando aplicáveis e apresenta resultados compreensíveis.

Missões, tarefas, agentes, documentos formais, APIs, endpoints, backends, bancos de dados, storages, autenticação, provedores e mecanismos de execução permanecem como estruturas internas de operação. O usuário pode acessá-los por áreas específicas quando desejar, mas não deve precisar conhecê-los para solicitar e acompanhar trabalho.

A visão de longo prazo inclui interação por texto, voz e uma representação visual/holográfica de SOFIA. A representação holográfica é uma direção de experiência e identidade visual; não implica compromisso com hardware holográfico ou tecnologia específica nesta etapa.

## 2. Princípios de experiência

1. **Conversação como interface principal:** a interação começa pela expressão da necessidade, não pela navegação em menus ou formulários.
2. **Complexidade interna abstraída:** SOFIA traduz intenções em operações do SCP e dos recursos conectados; não exige que o usuário conheça a terminologia operacional.
3. **Transparência no resultado, não exposição desnecessária da infraestrutura:** SOFIA explica o que entendeu, o que fará, o que encontrou e o que precisa de decisão, sem despejar detalhes técnicos irrelevantes.
4. **Confirmação semântica:** uma resposta natural do usuário pode produzir o mesmo efeito de uma ação formal da interface, desde que esteja claramente vinculada à proposta apresentada e ao seu escopo.
5. **Continuidade contextual:** alternar entre texto, voz, navegação e visualizações não deve criar uma nova sessão nem perder o contexto da conversa.
6. **Proatividade útil:** SOFIA acompanha condições relevantes e alerta o usuário sobre situações que exigem atenção, apresentando alternativas compreensíveis.
7. **Resultados em formatos adequados:** informações podem ser apresentadas na conversa, em tabelas ou visualizações e, quando solicitado ou claramente útil, exportadas como arquivos.

## 3. Modelo visual de referência

### 3.1 Referência aprovada

A imagem de mockup enviada pelo responsável em 2026-12-01, identificada visualmente pelo cabeçalho “SOFIA — Sua assistente inteligente do SCP”, é a referência visual oficial inicial. Ela apresenta:

- identidade MeshWave/SOFIA em tons escuros, com iluminação azul e violeta;
- navegação lateral esquerda;
- conversa textual na região central;
- representação visual feminina de SOFIA na região direita;
- cartões contextuais, incluindo resumo do sistema;
- campo de mensagem com entrada textual, anexo, envio e acesso ao microfone.

A imagem original deve ser preservada sem alterações e usada como referência visual nas evoluções. Arquivo original persistido no repositório `Foundation_MeshWave`, na raiz: [`Dashboard futurista da SOFIA em neon.png`](../../Dashboard%20futurista%20da%20SOFIA%20em%20neon.png) (PNG, 1672 × 941). Blob SHA do Git: `81fa9c89291ee91d3b0c3184461ab9c04b846363`. O arquivo foi conferido diretamente na branch `main`; esta é a referência visual oficial e deve ser preservada sem alterações.

### 3.2 Três áreas funcionais

A interface é composta por três painéis adjacentes, na ordem fixa **EM → CT → DV**. Eles pertencem à mesma experiência e sessão, e não são aplicações independentes:

**EM — Esquerda / Menu**
- navegação por conversas e áreas do sistema, como Missões, Agentes, ManagerMessage, Relatórios, Documentos, Configurações e Ajuda;
- painel lateral esquerdo, expansível e recolhível por uma aba persistente;
- itens e nomenclaturas definitivos devem respeitar a organização real do SCP; a lista do mockup é referência visual, não inventário confirmado de funcionalidades.

**CT — Centro / Texto**
- painel central de conversação, que permanece sempre visível;
- histórico e continuidade da conversa, mensagens do usuário e de SOFIA;
- apresentação de interpretações, perguntas de esclarecimento, confirmações, resultados, tabelas, indicadores, documentos e arquivos;
- entrada textual, anexos e controles de voz;
- possibilidade de apresentar conteúdo contextual, como lista ou detalhes de missões.

**DV — Direita / Voz**
- painel lateral direito dedicado à interação por voz;
- representação visual/avatar de SOFIA e estados da interação por voz;
- mensagens ou indicadores contextuais da assistente, resumo do sistema e informações operacionais relevantes;
- expansível e recolhível por uma aba persistente.

As três áreas permanecem na mesma composição horizontal. O CT não é substituído quando EM ou DV são recolhidos; ele recebe o espaço liberado.

## 4. Comportamento responsivo e PWA

### 4.1 Regra comum a desktop e smartphone/PWA

O modelo de três painéis redimensionáveis é o mesmo em desktop e smartphone/PWA. A adaptação ocorre pela largura física disponível, não pela substituição da interface por três páginas independentes. A ordem horizontal permanece **EM → CT → DV** e o painel CT permanece sempre visível.

### 4.2 Abas laterais e recolhimento

- EM possui uma aba de recolhimento/expansão junto à borda esquerda do CT. Ao acioná-la, EM recolhe ou expande horizontalmente; o CT redimensiona-se para receber ou devolver o espaço correspondente.
- DV possui uma aba de recolhimento/expansão junto à borda direita do CT. Ao acioná-la, DV recolhe ou expande horizontalmente; o CT redimensiona-se para receber ou devolver o espaço correspondente.
- EM e DV são controlados independentemente. As duas laterais podem estar abertas, apenas uma aberta ou ambas recolhidas.
- O conteúdo dos painéis permanece preservado ao recolher; recolher não encerra sessão, não apaga conteúdo e não reinicia a interação.

### 4.3 Dimensionamento de referência

Para raciocinar sobre a geometria, considera-se a largura total normalizada em 100 unidades. Cada painel aberto ocupa nominalmente cerca de 33 unidades; cada painel lateral recolhido conserva uma aba de 3 unidades. O espaço liberado pela lateral recolhida é transferido ao CT, sem sobreposição ou deslocamento para outra camada.

| Estado | EM | CT | DV | Regra |
|---|---:|---:|---:|---|
| Todos abertos | 33 | 33 | 33 | Três áreas com aproximadamente 1/3 cada |
| EM recolhida | 3 | 63 | 33 | As 30 unidades liberadas por EM passam ao CT; CT começa após a aba esquerda |
| DV recolhida | 33 | 63 | 3 | As 30 unidades liberadas por DV passam ao CT; CT termina antes da aba direita |
| EM e DV recolhidas | 3 | 94 | 3 | CT ocupa todo o espaço entre as duas abas |

Os valores 33 são aproximações de 1/3; por isso, os estados com apenas uma lateral recolhida somam 99 unidades na representação inteira. A implementação deve resolver a fração residual por dimensionamento proporcional/flexível, sem alterar a regra conceitual de transferência integral do espaço liberado ao CT.

### 4.4 Transição e geometria — sem sobreposição

Expandir ou recolher EM/DV provoca uma transição animada de redimensionamento dos painéis adjacentes. Os três painéis continuam lado a lado, cada um ocupando sua própria faixa de largura. Não há drawer sobreposto, camada flutuante ou painel cobrindo o CT. A aba permanece acessível na borda do painel recolhido.

### 4.5 Prioridade dos modos texto e voz

- O CT é a área padrão e permanente da interação textual.
- EM fornece navegação e acesso a áreas do sistema sem substituir a conversa central.
- DV fornece a interação por voz e a representação visual de SOFIA; pode ser expandida quando o usuário quiser interagir por voz.
- Texto e voz continuam vinculados à mesma sessão e ao mesmo contexto; expandir ou recolher painéis não cria outra conversa.

## 5. Modelo operacional conversacional

### 5.1 Da intenção à operação

O usuário descreve o resultado que deseja, sem precisar escolher previamente uma missão, tarefa, agente ou ferramenta. SOFIA interpreta a solicitação, identifica informações ausentes, consulta o estado relevante e determina quais operações internas são necessárias.

O SCP executa os fluxos formais e integrações correspondentes. SOFIA acompanha o processo e traduz seu estado em comunicação adequada ao usuário.

### 5.2 Exemplo: criação de trabalho e validação da interpretação

1. O usuário descreve em linguagem natural algo que deseja realizar.
2. SOFIA interpreta o objetivo e organiza a solicitação no formato interno apropriado.
3. Quando aplicável, prepara o Termo de Referência (TR) e apresenta seu conteúdo em linguagem compreensível.
4. SOFIA pergunta, por exemplo: “É isso que entendi da sua orientação. Está correto?”
5. O usuário pode aprovar ou corrigir em linguagem natural.
6. Uma aprovação inequívoca, vinculada à versão apresentada do TR, deve produzir o mesmo efeito semântico da aprovação formal correspondente na interface.
7. Após a aprovação, o SCP conduz o fluxo operacional aplicável, incluindo despacho e execução por agentes, sem exigir que o usuário conheça os mecanismos internos.

A aprovação conversacional não é autorização genérica: vale somente para o conteúdo e a ação claramente apresentados. Se houver ambiguidade, mudança material de escopo, consequência sensível ou operação irreversível, SOFIA deve esclarecer ou solicitar confirmação específica.

### 5.3 Estruturas internas invisíveis por padrão

O usuário não precisa conhecer ou manipular diretamente:
- missões e tarefas;
- agentes e suas atribuições;
- TR e demais documentos formais;
- dispatch, checkpoints e handoffs;
- BP, FR, FOR e registros de acompanhamento;
- endpoints, APIs, workers, bancos, storages e provedores.

Essas estruturas continuam obrigatórias quando exigidas pela governança e pelo funcionamento do SCP. “Invisíveis por padrão” significa que não são pré-requisitos de conhecimento do usuário; não significa omitir informações relevantes, impedir inspeção ou eliminar rastreabilidade.

### 5.4 Comunicação proativa e orientação

SOFIA deve identificar condições relevantes e comunicá-las em linguagem natural, por exemplo:
- agentes sem créditos ou com saldo baixo, apresentando alternativas para adicionar créditos ou cadastrar outro agente;
- missões aguardando aprovação;
- falhas de execução ou integração, com diagnóstico proporcional à evidência e opções de recuperação;
- resultados prontos para consulta ou exportação.

SOFIA não deve afirmar que uma ação foi concluída sem verificar o resultado nos sistemas responsáveis. Quando não puder confirmar, deve comunicar a incerteza e o estado efetivamente observado.

### 5.5 Apresentação e exportação de resultados

Quando o usuário solicitar uma informação, SOFIA pode apresentá-la diretamente na conversa, inclusive em tabelas e visualizações. Se o usuário pedir posteriormente um arquivo — por exemplo, uma planilha XLS/XLSX — SOFIA deve gerar o artefato a partir dos dados consultados e disponibilizá-lo. Quando a escolha de formato for relevante e não estiver clara, pode perguntar se o usuário prefere visualizar na conversa ou receber um arquivo; não deve interromper desnecessariamente uma solicitação simples.

## 6. Continuidade e contexto

- Texto e voz compartilham a mesma sessão conversacional.
- Abrir o menu, consultar missões, exibir o resumo do sistema ou alternar para a representação visual de SOFIA não deve perder o contexto.
- Respostas curtas como “sim”, “não” ou “faça isso” devem ser interpretadas em relação à proposta imediatamente anterior, mantendo o vínculo com seu conteúdo, versão e escopo.
- Se houver mais de uma proposta pendente ou referência ambígua, SOFIA deve perguntar a que o usuário se refere.
- O histórico conversacional não substitui os registros formais necessários à persistência, auditoria e execução.

## 7. Requisitos conceituais consolidados

| ID | Requisito | Estado |
|---|---|---|
| UX-01 | Conversação textual como experiência principal | Aceito conceitualmente |
| UX-02 | Três áreas: navegação, conversa e SOFIA/contexto visual | Aceito conceitualmente |
| UX-03 | Desktop apresenta EM, CT e DV lado a lado, com largura redimensionável | Aceito conceitualmente |
| UX-04 | Smartphone/PWA usa o mesmo modelo de três painéis adjacentes, adaptado à largura disponível | Aceito conceitualmente |
| UX-05 | EM e DV possuem abas persistentes para recolhimento/expansão independentes | Aceito conceitualmente |
| UX-06 | CT permanece sempre visível e recebe o espaço liberado pelas laterais recolhidas | Aceito conceitualmente |
| UX-07 | Recolhimento/expansão redimensiona os painéis; não há sobreposição | Aceito conceitualmente |
| UX-08 | Alternar estados dos painéis preserva a mesma sessão e contexto | Aceito conceitualmente |
| UX-09 | EM, CT e DV seguem a ordem horizontal fixa e os dimensionamentos de referência do §4.3 | Aceito conceitualmente |
| UX-10 | Modo texto prioriza CT; modo voz utiliza DV | Aceito conceitualmente |
| OP-01 | Usuário expressa necessidades sem conhecer estruturas internas do SCP | Aceito conceitualmente |
| OP-02 | SOFIA interpreta a intenção e conduz os fluxos internos | Aceito conceitualmente |
| OP-03 | Aprovação natural inequívoca pode equivaler à ação formal correspondente | Aceito conceitualmente; regras de autorização a especificar |
| OP-04 | SOFIA comunica proativamente condições operacionais relevantes | Aceito conceitualmente |
| OP-05 | Resultados podem ser apresentados na conversa e exportados como arquivos | Aceito conceitualmente |

## 8. Limites: o que este documento não decide

Este documento não escolhe framework frontend, biblioteca de chat, mecanismo de voz, provedor de modelos, protocolo de streaming, tecnologia de avatar/holografia, arquitetura de estado, estratégia offline, mecanismo de sincronização, design system ou implementação PWA. Essas escolhas devem partir dos requisitos acima e de investigação de soluções existentes, priorizando reutilização e integração antes de desenvolvimento próprio.

Também não afirma que qualquer requisito esteja implementado no SCP atual. A auditoria do código, dos serviços e dos fluxos existentes deve ocorrer antes de definir o plano de implementação.

## 9. Questões para detalhamento posterior

1. Como a imagem oficial de SOFIA será armazenada e versionada como ativo visual do produto.
2. Quais áreas e itens da navegação realmente existem no SCP e quais são apenas ilustrativos no mockup.
3. Como o usuário alternará entre as três áreas no smartphone (gestos, controles persistentes ou ambos).
4. Quais estados visuais e controles são necessários para voz: ouvindo, processando, falando, interrompida, sem conexão.
5. Como aprovações conversacionais serão vinculadas a objetos, versões, escopos e trilhas de auditoria.
6. Quais componentes open source ou serviços existentes podem ser reutilizados para chat, voz, streaming, PWA e renderização de resultados.
7. Como apresentar notificações e ações proativas sem interromper indevidamente a conversa.

## 10. Relações com outros documentos

- [DOM-06 — SOFIA, agentes, missões e orquestração](sofia-agentes-missoes-e-oraculo.md): modelo interno de SOFIA e execução; este DOM define a experiência do usuário e a abstração conversacional.
- [DOM-02 — Arquitetura geral e implantação](arquitetura-geral-e-implantacao.md): arquitetura geral; escolhas de implantação devem respeitar os requisitos sem presumir tecnologia.
- [DOM-07 — Persistência, memória e base vetorial](persistencia-memoria-e-base-vetorial.md): persistência e continuidade do conhecimento; não confundir contexto da conversa com a BCE.
- [GOV-04 — Registro de decisões](../REGISTRO_DECISOES.md): decisão conceitual associada a esta visão.

## 11. Histórico de versões

| Versão | Data | Alteração |
|---|---|---|
| 0.1.0 | 2026-12-01 | Registro inicial da visão conversacional de SOFIA, das três áreas de interface, do comportamento desktop/PWA mobile, dos modos texto/voz e da tradução de intenções em fluxos internos do SCP. |
| 0.2.0 | 2026-12-02 | Refinamento aprovado do modelo responsivo: EM/CT/DV como painéis adjacentes redimensionáveis, abas laterais independentes, CT sempre visível e sem sobreposição; inclusão das proporções de referência e dos estados de recolhimento. |
| 0.2.1 | 2026-12-16 | Corrige a fronteira conceitual: SOFIA é o sistema operacional do ecossistema; SCP é a interface de interação, não o sistema completo. |

## 12. Auditoria preliminar e próximo passo

A primeira inspeção está registrada em [Auditoria preliminar de aderência do SofiaControlPanel à visão Shangrillah](auditoria-preliminar-aderencia-sofia-control-panel-shangrillah.md), versão 0.1.0, de 2026-12-02.

Conclusões iniciais:
- O SCP já possui React/Vite, Tailwind, shadcn/ui, tRPC, Supabase Auth, persistência de mensagens, ferramentas conversacionais da SOFIA e configuração PWA.
- A tela autenticada ainda prioriza um Command Center; a conversa existe no Message Manager, mas expõe seletores de tipo e contexto operacional.
- O modelo das três áreas e a experiência visual do mockup ainda não estão implementados como descritos neste DOM.
- O drawer mobile já existe via Sheet/shadcn, embora a navegação inferior fixa atual ainda não corresponda ao modelo mobile de três áreas.
- A apresentação, correção/versionamento e aprovação formal do TR já existem em TaskDetail; a aprovação conversacional vinculada à versão exata ainda não foi encontrada no fluxo observado.
- assistant-ui é o candidato prioritário para prototipar a camada de chat sobre o backend atual.
- LiveKit é candidato para uma etapa posterior de voz em tempo real; não deve ser introduzido na primeira etapa textual.
- Nenhuma alteração foi feita no código do SCP durante a auditoria.

A auditoria é preliminar e baseada nos arquivos listados no relatório. Permanecem pendentes: ciclo completo de aprovação do TR, ferramentas e contratos do messageService, anexos, histórico, estado real do service worker/PWA, notificações proativas e configuração de produção no Render.

**Próximo passo recomendado:** executar um protótipo técnico pequeno de assistant-ui conectado à conversa geral existente via tRPC, sem trocar o backend, sem alterar a persistência e sem redesenhar todo o SCP. Antes de implementar, confirmar os contratos do messageService e a experiência completa de validação do TR.

## 13. Fronteira entre SOFIA e SCP — 2026-12-16

Este documento especifica a experiência de interface do usuário, não a totalidade do sistema SOFIA. A fronteira conceitual vigente é:

- **SOFIA:** sistema operacional do ecossistema MeshWave, responsável pela camada cognitiva e orquestral.
- **SCP:** interface de interação do usuário com SOFIA; apresenta a conversa, os painéis e os recursos de interação descritos neste DOM.
- **MeshWave:** ecossistema e infraestrutura de orquestração de conectividade e recursos, incluindo uma camada física distinta da camada cognitiva/orquestral.

Portanto, a expressão “interface da SOFIA” refere-se à interface provida pelo SCP, não significa que SOFIA se reduza ao SCP. O modelo conversacional, as três áreas EM/CT/DV e os requisitos responsivos permanecem válidos como especificação de interface.

A definição do sistema e sua evolução progressiva de produto — SWE como primeiro produto comercial, integração do WE ao SCP e agregação posterior de SCur, SVec e Oráculo — está registrada no [DOM-06, §19.27](sofia-agentes-missoes-e-oraculo.md). Nenhuma dessas etapas futuras é declarada implementada por esta atualização.
