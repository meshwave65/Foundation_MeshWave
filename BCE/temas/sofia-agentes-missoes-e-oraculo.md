# SOFIA, agentes, missões e orquestração

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `DOM-06` |
| Status | `REVISÃO` |
| Versão do documento | `0.3.27` |
| Última atualização | `2026-12-16` |
| Curador(es) | Agente BCE MeshWave |
| Confiança geral | `média-baixa` |
| Documento relacionado no índice | [`BCE/INDICE_CURATORIAL.md`](../INDICE_CURATORIAL.md) |

> **Limite de cobertura desta revisão:** F2.6 fechou fisicamente 23 fontes prioritárias e as 23 foram auditadas em profundidade. Os itens incluem extrações repetitivas e evidências de UI/documentação sem validação de backend. F2.6-04 é uma passagem de contexto de redesign frontend; F2.6-05 registra proposta de continuidade via `task_blocks`; F2.6-06 acrescenta guia proposto de automação e permissões; F2.6-07 acrescenta propostas de curadoria e dossiê; F2.6-08 acrescenta relato de retro-vetorização, documentação estática de API e capturas de esquemas; F2.6-09 acrescenta alegações de processamento recursivo e persistência não confirmada; F2.6-10 acrescenta proposta de listar artefatos no workspace e registrá-los em `knowledge_artifacts`, com indisponibilidade da API relatada e créditos esgotados na UI. F2.6-11 registra claims de reivindicação/entrega de tarefas e criação de apresentação médica, mas seu `FULL.png` mostra a tarefa posterior em 3/5, parada por créditos, com replay concluído. F2.6-12 acrescenta diretrizes transcritas, erro de atualização para `waiting_for_children`, erro de interpretação de `next` e narrativa repetida de busca de tarefas e relatório. F2.6-13 acrescenta tentativas narradas de upload de artefato para `/api/v1/artifacts/upload`, `/api/v1/artifacts` e `/api/v1/upload-oracle-manual`, com erros 404/502 e impossibilidade declarada de finalizar a missão. F2.6-14 acrescenta uma narrativa de `curl` 200 para `/tasks/next` em contraste com falhas de SSL, `verify=False`, JSON/estrutura de resposta e “nenhuma tarefa disponível” no `sofia_agent.py`. F2.6-15 acrescenta narrativa de busca do `sofia_opman.md`, reivindicação da tarefa 315, criação de subtarefa e interrupção por créditos em 3/4. Em F2.6-09–15, o rótulo de replay não confirma execução da missão nem persistência; o conteúdo clínico é contexto externo, não evidência de arquitetura MeshWave. Nenhum desses materiais comprova o estado implantado do SOFIA, workflows, agentes, acesso a repositório/banco vetorial, chamada concluída, upload, vetorização ou persistência. O estado de F2.6 é curado, mas o estado implantado continua não confirmado.

## PARTE I — REALIDADE CONSTATADA (AS-IS)

Esta parte reúne o que foi/está implementado ou observado com evidência. Alegações, protótipos e estados não verificados permanecem identificados como tais.

## 1. Resumo executivo

**Definição conceitual vigente (2026-12-16):** SOFIA é o sistema operacional do ecossistema MeshWave, não apenas um agente, serviço/oráculo isolado ou interface. Ela concentra a camada cognitiva e orquestral. O SCP é a interface pela qual o usuário interage com SOFIA; não é o sistema operacional completo. Esta definição é posterior às fontes F2.6 e não deve ser confundida com prova de implementação.

As fontes descrevem SOFIA como um sistema de obtenção e execução de missões com agentes e supervisão, mas não há, no material consolidado, contrato autoritativo da API, implementação completa ou trilha transacional que confirme o comportamento atual. O modelo operacional anteriormente relatado — Executor → Escriba → RH → Worker, com possibilidade de decomposição em tarefa-mãe/tarefas-filhas — permanece **modelo histórico/proposto**, não arquitetura de produção verificada. A fonte de visão F2.6-01 acrescenta alegações de alto nível sobre roteamento Q-CyPIA, anonimato e ARC-Bayes/PGC, mas não documenta o fluxo de missões ou demonstra execução.

As fontes auditadas dos itens 1–11 e 16–23 reforçam um problema recorrente: transcrições e capturas de interface narram obtenção de tarefas, consulta de rotas, execução, geração de relatórios, upload e finalização, mas geralmente não incluem método HTTP, requisição e resposta integrais, autenticação, timestamp, request-id, status numérico, payload ou verificação posterior. Uma fonte contém tentativas narradas com `HTTP Error 404: Not Found`; outras mencionam `Not Found`, sem status numérico demonstrável. F2.6-10 relata indisponibilidade da API por erro no túnel Cloudflare e apresenta um procedimento que alterna entre selecionar alvos no banco relacional e listá-los no workspace. Essas evidências demonstram o que foi relatado/mostrado, não que as rotas estejam ou não implementadas hoje.

F2.6-02 acrescenta uma sequência de propostas corretivas para missões white-paper: forçar despacho direto pelo RH, preservar `GenesisPrompt` junto de `EnrichedDescription`, gerar `FinalReport.md` e `OperationalReport.md`, trocar a espera do lançador de um status de liberação para polling por `task_id`, e depois buscar detalhes completos da tarefa-mãe após relato de `NoneType` no Worker supervisor. A própria conversa registra que a correção anterior não resolveu o problema observado. São propostas e diagnósticos narrados; não há prova de que os patches foram aplicados ou passaram em execução.

F3.1/L002-05 reaudita diretamente a mesma unidade física de F2.6-02 (`KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/`). Os quatro hashes coincidem com o pré-registro e a leitura confirma o diagnóstico de fatoração, perda de contexto e `blocks=None`/`NoneType`, além das versões conflitantes de correção do launcher e do supervisor. Esta reauditoria acrescenta rastreabilidade e não constitui evidência independente, teste, patch aplicado ou confirmação de backend.

F2.6-03 é uma extração de replay/UI altamente repetitiva: o texto extraído contém sobretudo o título, controles e “Reprodução da tarefa Manus concluída”. A imagem preserva uma descrição do fluxo proposto (launcher → RH em modo estrategista/monitor → Executor → Escriba → RH → Worker), com estados 31, 41 e 1, além de um cartão de arquivo de código e a mensagem “algum erro grave... Este era nosso antigo launch”. A mesma tela diz que a arquitetura está correta, mas mostra também que o contexto ficou longo e recomenda iniciar outro chat. Isso documenta o conteúdo exibido na interface, não validação do fluxo, execução do código, estado do backend ou correção arquitetural. `code_blocks.txt` não contém código recuperável; `links.txt` contém somente o endereço de suporte do Manus, não documentação do SOFIA.

F2.6-05 apresenta a proposta de um diretório local simulando um banco, com `task_blocks` como log sequencial de relatórios/plano/progresso/problemas para permitir retomada por outro agente. O transcript também afirma que o repositório tem `sentinel.py`, `sofia_db`, `tasks`/`task_blocks` e missões assíncronas, mas não inclui fonte, schema ou logs que sustentem essas afirmações. A proposta, os detalhes de arquitetura e as alegações do replay permanecem não verificados; não são tratados como implementação nem decisão técnica aprovada.

F2.6-06 acrescenta um guia transcrito que propõe agentes centralizadores ACR/AGF e especialistas, estrutura de diretórios, GitHub App ou PAT, segredos do Actions, Docker/GitHub Actions, commits automáticos, relatórios por e-mail, logging e monitoramento. `content.txt` e `code_blocks.txt` repetem extensamente a mesma conversa; o YAML/Dockerfile é exemplo de infraestrutura, não código de agentes. O guia recomenda menor privilégio, mas seu exemplo lista várias permissões de escrita e escopos PAT amplos. A captura de UI mostra um cartão `implementation_guide.pdf` e “Tarefa concluída”; esse PDF não está entre os quatro artefatos do diretório. Tudo permanece proposta/alegação histórica, sem app, workflow, credenciais, arquivo PDF ou execução de agentes verificados.

F2.6-07 é uma transcrição repetitiva sobre classificar arquivos ambíguos, sugerir comandos `git mv`, criar um `ECOSYSTEM_MASTER_BLUEPRINT.md` e operar futuramente sobre um repositório; inclui ainda orientação histórica para remover `index.lock`, criar PAT de escopo amplo e executar `git add`/`commit`/`push`, seguida por perguntas sobre acesso via Cloudflare, banco vetorial local e SSH. O mesmo texto apresenta a sinergia MeshWave/SOFIA e um exemplo com ARC, MeshBlockchain e Q-CyPIA. **Classificação:** propostas, instruções e alegações presentes na transcrição; não prova que arquivos foram movidos, relatório criado, PAT configurado, acesso concedido, sistema conectado ou arquitetura implementada. As instruções operacionais embutidas são evidência histórica, não autorização atual. Nesta curadoria, nenhum comando da fonte foi executado, nenhum banco vetorial acessado e nenhuma credencial utilizada.

F2.6-08 narra uma tentativa de retro-vetorização: listagem de arquivos e leitura de 24 Markdown por Sofia-API são alegadas, seguidas por falha 405/502 ao integrar com ChromaDB. `FULL.png` mostra “Esperando pelo usuário...” e 1/4 ao lado de “Reprodução da tarefa Manus concluída”; as 12 capturas adicionais são documentação estática de API e esquemas de tabelas, sem chamadas, linhas de dados ou vetores visíveis. São relatos e UI, não confirmação independente de execução, API vigente ou persistência.

F2.6-09 registra uma narrativa de processamento recursivo: o transcript afirma que arquivos em `ECOSYSTEM-KNOWLEDGE-BASE/00_Consolidated_Reports` foram processados, registrados no `SOFIA DB` e renomeados com timestamp, e que o trabalho avançou para `01_MESH WAVE`. `FULL.png` mostra, porém, créditos esgotados e “Manus parou” em 3/4, ao mesmo tempo que a interface declara a reprodução concluída. Trata-se de conteúdo observado em transcript/UI; processamento, alterações de arquivo e persistência não estão confirmados.

F2.6-10 registra uma estratégia proposta para consultar `/api/v1/workspace/list`, filtrar arquivos que não terminam em `.working` ou `.processed`, consultar/criar registros `knowledge_artifacts` por `path` e então bloquear, processar e assimilar os artefatos. A conversa corrige uma interpretação anterior que tratava o banco como fonte primária dos alvos; a API, contudo, é repetidamente descrita como indisponível por erro no túnel Cloudflare. O texto menciona ajustes em `mission_agent.py`, mas `code_blocks.txt` contém somente rótulos/campos e um fragmento final, sem script completo, diff, teste ou resposta de API. `FULL.png` mostra créditos esgotados, indicador 4/4 e replay concluído: isso não prova que a missão ou as operações tenham sido executadas.

F2.6-11 narra primeiro erro 502 e a alegação de uso de um novo endpoint, depois claims de reivindicação, pesquisa, criação e submissão de uma apresentação sobre cardiologia; em seguida o transcript inicia uma segunda tarefa. `FULL.png` registra essa tarefa posterior em 3/5, com créditos esgotados e “Manus parou”, ao mesmo tempo que a UI diz que a reprodução terminou. Não há request/response, ID de tarefa, arquivo da apresentação, recibo de upload nem consulta posterior. Isso é evidência de transcript/UI, não de operações SOFIA; não estabelece contrato, endpoint, conclusão de claim ou estado de produção.

Endpoints concorrentes, estados semânticos não definidos, alegações de sucesso incompatíveis com falhas/espera e duplicações internas extensas mantêm o documento em `REVISÃO`. F2.6-04 registra sobretudo contexto e propostas de redesign de frontend, com alegações de deployment/backend sem evidência técnica independente. A classificação distingue **fato observado no artefato**, **implementação alegada**, **protótipo/UI**, **especificação**, **hipótese**, **decisão**, **alternativa**, **descarte**, **conflito** e **lacuna**; repetições de um transcript não são contadas como execuções independentes.

## 2. Escopo e limites

**Inclui:** papéis e fluxo de agentes; obtenção/reivindicação de missão; estados e transições mencionados; API/oráculo; passagem de contexto; relatórios; upload/finalização; falhas relatadas; segurança ligada ao fluxo; evidências e lacunas.

**Fora do escopo principal:** desenho detalhado de persistência, sincronização, ChromaDB e banco vetorial (DOM-07); operação e recuperação de infraestrutura (DOM-13); Android (DOM-10); identidade e ARC/Bayes (DOM-04/DOM-05); topologia mesh (DOM-03). Fontes com conteúdo médico, financeiro ou de outra tarefa externa são contexto das missões, não requisitos do MeshWave sem evidência independente.

**Cobertura e proveniência:** o escopo está registrado em `BCE/fontes/ESCOPO_F2_6_SOFIA_AGENTES_MISSOES.md`. Os 23 caminhos foram validados fisicamente. A primeira passagem registrada cobria 15/23 à época; a auditoria profunda agora inclui F2.6-14, cobrindo os itens 1–14 e 16–23 (22/23). Os checkpoints registram o pré-registro dos itens 2–7. Em F2.6-05, `content.txt` tem 1.178 linhas/86.583 bytes; das 1.000 linhas não vazias, 56 são distintas literalmente e 944 ocorrências são repetições exatas. `code_blocks.txt` tem 15 linhas/162 bytes, apenas nomes/termos e separador, sem código executável; `links.txt` está vazio; `FULL.png` (1280×845) e `img_000.jpg` (894×768, conteúdo WebP apesar da extensão `.jpg`) foram inspecionadas. `FULL.png` mostra um replay/UI com alegações do assistente; `img_000.jpg` mostra uma página GitHub e prévia de dossiê, evidência visual pontual, não validação externa do repositório. Nenhum link foi acessado. Em F2.6-04, `content.txt` tem 3.827 linhas/208.378 bytes, com repetição extensa (224 linhas literais distintas após deduplicação exata); `code_blocks.txt` tem 167 linhas/1.652 bytes com fragmentos HTML/CSS de Vite/Vue, sem código de API/backend; `links.txt` tem 32 bytes e uma referência ao serviço SOFIA, não acessada; `FULL.png` (1280×845) foi inspecionada. Em F2.6-03, `content.txt` tem 127 linhas/2.626 bytes e repete principalmente rótulos da interface; `code_blocks.txt` tem 82 bytes e contém apenas linhas vazias/separador, sem código recuperável; `links.txt` tem 22 bytes e contém apenas link de suporte; `FULL.png` (1280×845) foi inspecionada. Em F2.6-02, `content.txt` (32.880 linhas; 1.316.349 bytes) e `code_blocks.txt` (2.062 linhas; 90.887 bytes) foram lidos em passagens com repetições exatas colapsadas para análise; `links.txt` tem 0 bytes; `FULL.png` (1280×845) foi inspecionada. Em F2.6-06, `content.txt` tem 6.418 linhas/357.037 bytes; 5.476 linhas não vazias, 397 linhas literais distintas e 5.079 repetições além da primeira, examinadas em sequência única com frequências preservadas. `code_blocks.txt` tem 302 linhas/6.115 bytes, com Dockerfile/YAML e trechos repetidos, sem implementação de agentes; `links.txt` está vazio; `FULL.png` (1006×781) foi inspecionada. A imagem mostra apenas UI/replay e um cartão de PDF alegado; o PDF não consta no conjunto. Em F2.6-07, `content.txt` tem 3.562 linhas físicas/246.868 bytes, 2.987 linhas não vazias, 202 literais distintas e 2.785 repetições além da primeira; as frequências foram preservadas e as repetições não foram contadas como eventos. `code_blocks.txt` tem 128 linhas/2.046 bytes com comandos e nomes de artefatos transcritos, sem código de produto; `links.txt` tem 22 bytes e somente o link de suporte do Manus, não acessado; `FULL.png` (1280×845) foi inspecionada. A captura mostra texto sobre PAT/push e perguntas de acesso local, não operação concluída. Os quatro artefatos somam 344.271 bytes; os tamanhos e SHA-256 conferidos coincidem com o pré-registro do checkpoint anterior. Nenhum código foi executado, nenhum link acessado, nenhuma chamada externa feita e nenhum valor literal de credencial foi observado. O transcript contém identificadores de usuário/host e caminho de armazenamento local, omitidos deste documento por minimização. As repetições não são execuções independentes. Após F2.6-14, permanece pendente o item 15 e os nove conjuntos reservados de persistência/Chroma, salvo dependência direta.

F2.6-11 (`KNOWLEDGE/andressa/20260422_161931_Como acessar e concluir missões na API Sofia - Manus/`): `content.txt` tem 2.853 linhas/174.319 bytes; a cópia temporária sanitizada/deduplicada preservou posições/frequências e resultou em 92 linhas distintas (incluindo linha vazia). `code_blocks.txt` tem 3 linhas/82 bytes, somente linhas vazias/separador, sem código; `links.txt` tem 8 linhas/525 bytes e seus destinos não foram seguidos. `FULL.png` (1006×781) e as 14 imagens associadas foram inspecionadas; elas mostram recursos de apresentação e imagens/ilustrações cardiológicas. Seis arquivos `img_*.jpg` têm assinatura binária PNG: `img_001`, `img_003`, `img_005`, `img_007`, `img_011` e `img_013`. Os 18 arquivos somam 834.075 bytes; tamanhos e SHA-256 pós-leitura coincidem com o checkpoint de pré-registro. Nenhuma fonte bruta foi alterada.

## 3. Terminologia

| Termo | Definição de trabalho | Estado / fonte |
|---|---|---|
| SOFIA | Sistema operacional de todo o ecossistema MeshWave, responsável por sua camada cognitiva e orquestral; sua denominação é Sistema de Orquestração Federada de Inteligências Artificiais. | Definição conceitual expressa pelo responsável em 2026-12-16; implementação integral e contratos operacionais permanecem não confirmados. |
| `task_blocks` | Tabela/log sequencial proposto para registrar plano, progresso, problemas e passagem de contexto entre agentes; “blockchain” é analogia usada no transcript. | Proposta em F2.6-05; schema, persistência, integridade e implementação não confirmados. |
| Missão/tarefa | Unidade de trabalho que seria consultada, reivindicada, executada, reportada e finalizada. | Procedimentos variam; schema e lifecycle não confirmados. |
| Tarefa-mãe / filha | Relação de decomposição atribuída ao RH, com referência histórica a `parent_task_id`. | Diagnóstico/proposta do checkpoint F2.6; sem contrato/API validado. |
| Executor | Componente referido como iniciador/portador do contexto original. | Nome e função narrados; implementação atual não verificada. |
| Escriba | Agente descrito como enriquecedor de contexto. | Proposta/diagnóstico histórico; contrato não confirmado. |
| RH | Componente que decide atribuição/persona e pode decompor tarefa. | Comportamento relatado em fontes anteriores; não validado no backend. |
| Worker / agente atômico | Agente que executaria a tarefa e produziria relatórios. | Implementação completa e execução reproduzível ausentes. |
| `GenesisPrompt` | Contexto original da missão/fontes. | Nome observado em fontes anteriores; estrutura e persistência desconhecidas. |
| `EnrichedDescription` | Descrição enriquecida atribuída ao Escriba. | Nome observado em fontes anteriores; contrato desconhecido. |
| `FinalReport.md` | Relatório de conteúdo mencionado como saída. | Previsto/alegado; arquivo e confirmação de persistência não são demonstrados por esta amostra. |
| `OperationalReport.md` | Relatório da jornada operacional, inclusive supervisão. | Correção proposta historicamente; cobertura efetiva desconhecida. |
| Lançador / `launch_whitepaper_genesis.py` | Script transcrito para iniciar missões de white paper em sequência e monitorar uma tarefa. | Substituições propostas; não há execução independente nem contrato validado. |
| ACR | Agente centralizador proposto para acompanhar especialistas, gerar relatórios de contexto e enviar links por e-mail. | F2.6-06; não há código, configuração de e-mail ou agente verificado. |
| AGF | Agente proposto para monitorar créditos e acionar recargas por API. | F2.6-06; API, autorização, integração e operação não confirmadas. |
| GitHub App / PAT | Métodos de autenticação sugeridos para automação de repositório. | F2.6-06; nenhum app/token foi observado ou configurado nesta curadoria. |
| `client_request_uuid`, `task_id`, `parent_task_id` | Identificadores usados nos snippets para localizar tarefa e relacionar tarefa-mãe/filhas. | Campos citados no transcript; schema e semântica não confirmados. |
| `status_id` | Número usado nos snippets para representar estados como 1, 3, 5, 20, 41, 50 e 52. | Valores transcritos sem enum, transições autorizadas ou significado oficial. |
| Oráculo/API | Conjunto de caminhos chamados `/oracle`, `/api/v1/oracle/...`, `/api/v1/tasks/...` ou semelhantes nos registros. | Referências incompatíveis; nenhum endpoint canônico validado. |
| “Concluída” | Texto exibido em transcrição/cartão/UI/replay. | Não equivale, sem confirmação de servidor, a missão finalizada ou artefato persistido. |

## 4. Estado da arte atual

### 4.1 Capacidades e comportamento

As fontes sustentam que houve instruções e tentativas narradas para consultar um oráculo, localizar/assumir tarefas, executar análise, criar relatórios e salvá-los/finalizá-los. Em uma fonte, o transcript descreve buscas por rotas de tarefa que retornariam `HTTP Error 404: Not Found`; em outros, aparecem `Not Found` textual ou ausência de endpoint encontrado. Relatos adicionais afirmam que não havia tarefas pendentes, que dados foram carregados ou que um relatório foi enviado. Sem respostas brutas e identificadores de tentativa, esses relatos permanecem **não confirmados como transações de produção**.

A evidência atual permite afirmar **que o material contém** esses procedimentos, erros e mensagens; não permite afirmar que a API atual tenha (ou não tenha) as rotas, que uma missão tenha sido reivindicada, executada, persistida ou finalizada, ou que os relatórios alegados tenham sido aceitos pelo servidor.

F2.6-05 acrescenta uma ideia de recuperação local: um diretório simularia o banco e `task_blocks` registraria sequencialmente o arquivo inicial/plano e, por tarefa, o que se pretende fazer, o que foi feito, problemas e resolução pendente, para outro agente retomar após interrupção/créditos esgotados. **Classificação:** proposta de fluxo de continuidade expressa no transcript; não há arquivo/schema/dados do simulador nem implementação comprovada. O mesmo transcript atribui ao SOFIA uma tabela `task_blocks` dentro de `sofia_db`; a relação entre a tabela alegada e o simulador local proposto não é esclarecida.

A resposta do assistente no replay afirma ter analisado repositório e dossiê, e atribui ao sistema `sentinel.py`, FastAPI, frontend Vite, túnel Cloudflare, Appsmith, `sofia_db`, `tasks`, `conversation_root_id`, missões assíncronas e otimização de `get_mission_status`. Esses são **relatos exibidos na transcrição/UI**, sem inspeção independente do código, schema, commit ou execução nesta unidade.

F2.6-02 contém um relato de tarefas com `parent_task_id` e uma tarefa-mãe parada em status 50, além da mensagem `argument of type 'NoneType' is not iterable`. A narrativa atribui o erro a `blocks` ausente/`None` no objeto simplificado recebido pelo supervisor; o código posterior propõe buscar `GET /tasks/{task_id}` antes de iterar. O transcript não inclui resposta JSON bruta, esquema da API, logs completos correlacionados nem resultado da aplicação da correção, então causa-raiz e resolução permanecem **alegadas/não confirmadas**.

F2.6-06 descreve uma estrutura proposta de diretórios `phases/`, `agents/` e `generated_content/`; agentes especialistas por módulo; ACR para consolidar relatórios e enviar links por e-mail; AGF para monitorar créditos e acionar recargas; e GitHub Actions/Docker para executar e publicar alterações. O conjunto contém um roteiro e um exemplo de workflow, não uma estrutura implementada ou configuração real. O trecho sobre recarga de créditos é apenas proposta de automação externa, sem API, autorização ou operação demonstrada.

F2.6-07 apresenta um plano para classificar/mover arquivos ambíguos, criar `ECOSYSTEM_MASTER_BLUEPRINT.md` e operar futuramente sobre um repositório; inclui instruções históricas de Git e perguntas sobre acesso por SSH/Cloudflare e banco vetorial local. A transcrição menciona um repositório e caminho de máquina distintos do checkout desta curadoria; a relação entre eles e `Foundation_MeshWave` não está confirmada. As falas não demonstram que qualquer acesso tenha sido concedido ou que a reorganização tenha ocorrido.

F2.6-08 registra uma conversa sobre “Fase 1 — Retro-vetorização”: a transcrição afirma que POST/curl teria listado arquivos de uma base, lido 24 Markdown, salvo JSON e tentado vetorizá-los com ChromaDB. O próprio material narra erros 405 e 502 na rota de `add` e pede documentação; a mensagem “Processo de vetorização concluído” não resolve a falha. São relatos, sem request/response integrais, script completo, recibo ou confirmação de persistência. `FULL.png` mostra replay/UI com “Esperando pelo usuário...” e 1/4 coexistindo com “Reprodução da tarefa Manus concluída”. As demais capturas exibem documentação estática GET/POST e esquemas de tabelas; não mostram chamadas reais, linhas de dados, vetores, commit ou push. Nenhuma API vigente ou execução no ambiente atual é confirmada.

F2.6-09 acrescenta uma narrativa denominada “Processamento Recursivo de Diretórios e Arquivos (Ciclo de Processamento Atômico - CPA)”. Ela afirma a leitura/listagem de caminhos, registro/renomeação de arquivos e avanço entre diretórios, mas `content.txt`, `code_blocks.txt` e a captura são transcript/UI; não contêm log de filesystem, diff, schema/resposta do banco ou recibos que confirmem essas operações. O esgotamento de créditos e o rótulo de reprodução concluída não definem se a missão inteira terminou.

F2.6-10 acrescenta uma estratégia proposta para listar arquivos do workspace, filtrar os que não estão marcados `.working`/`.processed`, correlacioná-los por `path` com `knowledge_artifacts` e criar registro `pending` quando ausente. Depois disso, o transcript sugere bloquear, processar, assimilar e atualizar para `processed` após um ramo de código que testa retorno 200. O mesmo material relata API indisponível por erro no túnel Cloudflare e créditos esgotados. São procedimentos e mensagens narradas; não demonstram chamada, mudança do script, escrita no DB ou processamento real.

### 4.2 Componentes e responsabilidades relatadas

| Componente | Responsabilidade relatada | Classificação |
|---|---|---|
| Executor | Origina a missão e o contexto/fontes. | Modelo histórico, não contrato verificado. |
| Escriba | Enriquecimento da descrição e passagem de contexto. | Diagnóstico/proposta histórica. |
| RH | Escolha de execução e possível fatoração em filhas. | Diagnóstico/proposta histórica. |
| Worker/agente atômico | Execução e geração de relatório final/operacional. | Intenção/código transcrito; sem build/execução independente verificados. |
| Supervisor/tarefa-mãe | Coordenação e agregação de tarefas-filhas. | Comportamento alegado; estados e agregação não especificados. |
| `task_blocks` / simulador local | Log sequencial para preservar plano, progresso e problemas entre agentes; proposta em F2.6-05. | Intenção no transcript, sem schema, código ou persistência verificados; detalhe de armazenamento relacionado a DOM-07. |
| Orquestração/DB relatados | `sentinel.py` e `sofia_db` com `tasks`/`task_blocks`, conforme resposta do assistente no transcript. | Alegação não verificada por código, esquema ou acesso independente ao repositório. |
| Curador / `ECOSYSTEM_MASTER_BLUEPRINT.md` | Papel e documento consolidado propostos em F2.6-07 para reorganizar e explicar o ecossistema. | Plano transcrito; a fonte não contém o arquivo nem prova de curadoria executada. |
| Lançador de white paper | Criar cada missão e aguardar o estado da tarefa antes de avançar. | Código transcrito em versões que primeiro esperavam status 1/3 e depois faziam polling por `task_id` até status 3; nenhuma versão foi executada nesta curadoria. |
| ACR / AGF | Centralização de relatórios/notificações e monitoramento/recarga de créditos, respectivamente; papéis propostos no guia. | F2.6-06, sem agentes implementados, integração de e-mail ou API financeira verificados. |
| Especialistas / GitHub Actions | Execução por módulo, contêineres e workflows agendados/manuais com commit/push. | F2.6-06 contém exemplos e recomendações; não comprova workflows instalados nem agentes executados. |
| `list_meshwave_files` | Ferramenta de listagem de diretórios/arquivos citada em F2.6-09; aparece com saída JSON-like. | Nome/saída observados no transcript; assinatura, permissões, runtime e execução independente não confirmados. |
| `mission_agent.py` | Script citado em F2.6-10 para listar arquivos do workspace, correlacionar `knowledge_artifacts` e processar registros pendentes. | Nome e plano observados no transcript; `code_blocks.txt` não contém arquivo completo, diff, teste nem execução verificável. |
| API/oráculo | Busca, obtenção e atualização de tarefa; upload é mencionado separadamente. | Endpoints e payloads contraditórios/incompletos. |
| API genérica de dados | Capturas documentam consulta genérica de item/lista e criação de registro por GET/POST. | Especificação visual; contrato, implantação e execução não confirmados. |
| Operação Git via API | Captura documenta POST para commit/push com corpo de exemplo. | Texto de documentação, não operação observada nem autorização de execução. |
| Integração de vetorização | F2.6-08 relata erro 405 e 502 ao usar a rota ChromaDB `.../collections/meshwave_collection/add`. | Falha narrada sem request/response, log correlacionado ou causa-raiz confirmada. |

### 4.3 Interfaces, entradas e saídas

Caminhos e artefatos mencionados incluem `/api/v1/oracle`, `/api/v1/oracle/manual`, `/api/v1/oracle/tasks`, `/api/v1/oracle/missions`, `/api/v1/tasks/`, `/api/v1/tasks/next`, `/api/v1/tasks/{id}`, rotas de leitura de `TASK-*.md`, e rotas de upload como `/api/v1/artifacts`, `/api/v1/artifacts/upload` e `/api/v1/upload-oracle-manual`. Trata-se de inventário de menções, alternativas e tentativas históricas, **não de um mapa de endpoints aprovados**. Alguns caminhos aparecem como hipóteses ou são abandonados após erro narrado.

Uma fonte posterior menciona textualmente `PATCH /api/v1/tasks/63` com `{status_id: 3}`. Não define o significado de `3`, autenticação, corpo integral, servidor, resposta, nem ligação verificável com upload. A numeração e os campos não constituem schema confirmado.

F2.6-02 transcreve ainda `GET /tasks/`, `GET /tasks/{task_id}`, `GET /tasks/{task_id}/blocks` e `PATCH /tasks/{task_id}` em scripts apontados para `http://127.0.0.1:8000`, com IDs de status numéricos. Esses caminhos e a base local são detalhes do código proposto, não endpoints atuais aprovados; não há autenticação, respostas de API ou documentação de contrato nesta fonte.

F2.6-08 acrescenta às capturas a documentação de `GET /api/v1/db/{table_name}/{item_id}`, `GET /api/v1/db/{table_name}`, `POST /api/v1/db/{table_name}` e `POST /api/v1/workspace/git/commit`, com exemplos estáticos 200/201/422. Esses caminhos pertencem à interface documental capturada e não são contratos verificados. O transcript menciona separadamente a rota ChromaDB `/api/v1/collections/meshwave_collection/add` e relata 405/502; não se deve fundir os serviços nem inferir qual método seria correto sem documentação versionada e resposta bruta.

F2.6-09 menciona `list_meshwave_files` e mostra nomes de arquivo/caminhos em saída JSON-like; não fornece assinatura da ferramenta, raiz autorizada, schema, paginação nem vínculo verificável entre a listagem e as alegações de escrita no banco. O link de upgrade exibido na UI não é documentação do SOFIA e não foi seguido.

F2.6-10 menciona `https://sofia-api.meshwave.com.br/api/v1/workspace/list` como rota para listar arquivos; a própria transcrição relata erro no túnel Cloudflare e indisponibilidade. A mesma conversa atribui ao banco `knowledge_artifacts` a consulta/criação de registros por caminho. Esses nomes são menções históricas, não contrato OpenAPI nem confirmação de que os serviços estejam disponíveis; a rota e o link de assinatura em `links.txt` não foram acessados.

### 4.4 Requisitos, restrições e premissas

- Separar obter, reivindicar, executar, produzir artefato, carregar, confirmar persistência e finalizar estado.
- Preservar contexto original e enriquecido até o agente que produz o resultado, se a arquitetura histórica vier a ser confirmada.
- Definir estados nominais e transições, inclusive tarefa-mãe/filhas, erro, timeout, retry e agregação.
- Exigir resposta verificável para cada transição e confirmar o artefato após upload.
- Não desativar validação TLS como solução aceitável; `verify=False` aparece como workaround inseguro em achado provisório do checkpoint F2.6.
- Não tratar mensagem de UI, replay, cartão de arquivo ou texto “Tarefa concluída” como evidência de backend.
- Não executar chamadas externas durante a curadoria; esta revisão não chamou API, reivindicou missão, enviou arquivo nem alterou serviço.
- F2.6-06 aconselha menor privilégio, mas exemplifica permissões `Contents`, `Pull requests`, `Issues` e `Actions` com escrita e escopos PAT amplos. Isso é uma tensão interna da recomendação, não uma configuração aprovada; permissões reais devem ser justificadas por operação e escopo.
- Nomes de secrets (`GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_PAT`, `MANUS_API_KEY`, `EMAIL_SENDER_API_KEY`) aparecem como placeholders, sem valores. Não criar apps, PATs, secrets, workflows, envios de e-mail ou recargas de crédito a partir desta fonte sem autorização específica.
- F2.6-07 menciona PAT, SSH, Cloudflare e banco vetorial local como possibilidades/instruções históricas, sem fornecer contrato de acesso nem comprovar autorização ou conexão. Nenhum acesso remoto, credencial ou banco foi usado nesta auditoria.

### 4.5 Implementado, prototipado ou apenas proposto

- **Implementação confirmada no repositório desta curadoria:** nenhum cliente SOFIA, contrato autoritativo, código completo de agente ou integração de produção foi estabelecido pelos dezoito conjuntos auditados em profundidade.
- **Implementação alegada/transcrita:** além de scripts e rotas citados por fontes anteriores, F2.6-02 contém versões sugeridas de `rh_agent.py`, `worker_agent.py` e `launch_whitepaper_genesis.py`; não há cópia desses arquivos-fonte de aplicação, commit do produto, teste ou execução confirmada.
- **Protótipo/UI:** capturas `FULL.png` e replay de tarefa mostram mensagens/estados e às vezes cartões de arquivo; não provam resposta HTTP ou persistência.
- **Especificação/procedimento:** instruções para buscar, executar, reportar e carregar; F2.6-02 também propõe despacho direto para um caso de white paper, passagem de dois blocos de contexto e espera por status terminal, sem contrato consolidado.
- **Proposta de persistência/continuidade:** F2.6-05 descreve diretório local como simulador de DB e `task_blocks` como log para retomada; não há schema nem implementação confirmados.
- **Proposta de automação multiagente:** F2.6-06 descreve ACR/AGF/especialistas, GitHub App/PAT, armazenamento de placeholders de segredo, Docker e Actions. O guia e exemplos transcritos não provam app, workflow, agente, credenciais ou execução existentes.
- **Proposta de curadoria/repositório:** F2.6-07 sugere realocação de arquivos, um dossiê mestre e operações Git, e menciona acesso remoto/local; não há diff, arquivo de dossiê, concessão de acesso, integração ou execução demonstrados.
- **F2.6-08 — documentação e esquema exibidos:** seis imagens mostram exemplos genéricos de respostas HTTP; quatro documentam operações genéricas de DB/Git; duas mostram estruturas de tabelas administrativas. `FULL.png` contém replay e alegações de listagem/leitura/vetorização com erro. Nenhuma dessas capturas demonstra endpoint vivo, resposta real, dados persistidos, vetor criado, commit/push ou implantação.
- **F2.6-09 — processamento recursivo alegado:** transcrição e UI narram listagem/processamento de arquivos, registros em SOFIA DB e renomeações, mas não trazem código de produto, alterações de arquivos, logs ou resposta de persistência. A parada por créditos e o indicador 3/4 coexistem com rótulo de reprodução concluída; não há confirmação de conclusão.
- **F2.6-10 — processamento de artefatos do workspace alegado/proposto:** a transcrição corrige a seleção inicial via banco para listagem do workspace, propõe registrar em `knowledge_artifacts` arquivos ainda ausentes e processá-los; também relata API inacessível por erro Cloudflare. O fragmento em `code_blocks.txt` e o cartão 4/4/replay concluído não demonstram alteração de `mission_agent.py`, chamada, escrita, processamento ou atualização de status.
- **Hipótese/proposta:** Git/GitHub como canal de distribuição, GitHub Actions, contêineres, decomposição de missões e estados/papéis descritos no checkpoint de abertura.
- **Não confirmado:** produção, teste de carga, disponibilidade das rotas, aplicação dos patches, execução de missão, resultado de pesquisa, upload, transição final ou persistência.

## PARTE II — VISÕES, PROPOSTAS E EVOLUÇÃO (TO-BE)

Esta parte reúne as arquiteturas, propostas, hipóteses e decisões conceituais relativas à estrutura atual e futura. Visões divergentes permanecem registradas em paralelo, com proveniência e estado explícitos; nenhuma é convertida silenciosamente em realidade implementada.

## 5. Arquitetura e modelo conceitual

O pipeline conceitual abaixo preserva a história registrada; não representa implementação atual confirmada:

```mermaid
flowchart LR
    L[Lançador de missões] --> E[Executor / contexto original]
    E --> G[GenesisPrompt]
    G --> W[Escriba / enriquecimento]
    W --> D[EnrichedDescription]
    D --> R[RH / seleção ou decomposição]
    R --> A[Worker / tarefa atômica]
    R --> S[Supervisor / tarefa-mãe]
    A --> F[Relatório de conteúdo]
    A --> O[Relatório operacional]
    S --> O
    A --> U[Upload / persistência alegados]
    U --> C[Confirmação e finalização — contrato ausente]
```

O problema histórico de supervisão é que o lançador aguardaria um estado terminal da tarefa-mãe enquanto o RH criaria subtarefas; a mãe permaneceria intermediária e o lançador poderia ficar bloqueado. Outra perda relatada ocorre quando links/contexto originais não chegam ao Worker junto com a descrição enriquecida. F2.6-02 apresenta primeiro a hipótese de forçar o RH a executar diretamente esta classe de white paper; mais tarde, o usuário relata que o modo supervisor ainda falha e que o lançador não avança. A conversa então corrige o foco para `blocks` ausente/`None` e propõe buscar os detalhes da tarefa-mãe. Não há patch atual, teste ou log que confirme qualquer correção.

A proposta F2.6-05 de diretório/log local é um caso de continuidade de contexto, não um componente de API ou supervisor validado. A relação com tabelas de produção, consistência, ordem, autoria e recuperação precisa ser examinada junto de DOM-07 e contra código autorizado; não se presume que a analogia a “blockchain” implique hash, consenso ou imutabilidade técnica.

F2.6-06 também propõe agentes centralizadores, agentes especialistas e execução automatizada via GitHub Actions/contêineres. Não há workflow, imagem de contêiner, agente ou branch protection versionados nos artefatos da fonte. Essa proposta é relacionada a DOM-12 (repositórios/automação), DOM-13 (operação) e DOM-14 (credenciais e permissões), não um fluxo de missão SOFIA confirmado.

As capturas F2.6-08 de interface administrativa exibem esquemas para `whitepaper_artifacts` e `Artifacts`, com relações/metadados de tarefa e arquivo. Não mostram linhas da tabela nem operações; o esquema é apenas o conteúdo visual apresentado, não prova de banco implantado ou persistência. O detalhamento de armazenamento permanece relacionado a DOM-07.

F2.6-09 acrescenta à história um fluxo narrado de travessia por `00_Consolidated_Reports` até `01_MESH WAVE` e registro/renomeação de arquivos; sem código, schema, logs ou artefatos correlacionados, não altera a arquitetura conceitual nem confirma um componente de persistência. O detalhamento da suposta escrita em banco relaciona-se a DOM-07; a travessia de diretórios a DOM-12.

F2.6-10 acrescenta um fluxo proposto do workspace para a tabela relacional `knowledge_artifacts`, com eventual descrição gerada a partir do arquivo antes do bloqueio/processamento e atualização de status após retorno 200. Esse desenho não altera a arquitetura conceitual nem confirma serviços/endpoints; o registro de artefatos e estados relaciona-se a DOM-07, a listagem/script a DOM-12 e o contrato da API a DOM-15.

## 6. Fluxos e casos de uso

### 6.1 Obtenção e execução de missão (procedimento alegado)

1. **Pré-condição:** endpoint e autenticação definidos — não confirmados.
2. **Consulta:** procurar tarefa/orientação por uma das rotas mencionadas — a seleção de rota diverge entre fontes.
3. **Reivindicação/atribuição:** algumas transcrições alegam PATCH/assunção ou atualização de tarefa, sem request/response auditável.
4. **Execução:** procedimento descrito em linguagem natural; payload, código integral e resultados variam ou faltam.
5. **Relatório:** nomes como `FinalReport.md`, `OperationalReport.md` e outros arquivos aparecem; conteúdo/artefato nem sempre está presente no diretório de origem.
6. **Upload:** rotas variam ou são omitidas; falta recibo, hash/ID e resposta.
7. **Finalização:** frases “concluída” e `status_id=3` aparecem, mas sem semântica definida nem consulta posterior.
8. **Falhas/recuperação:** 404 explícito em uma fonte; `Not Found`, 502, TLS e problema de navegador constam nos achados provisórios da abertura; não há matriz de causa, retries e recuperação confirmada.

### 6.2 Supervisão e contexto (histórico/proposta)

O RH poderia decompor a tarefa e associar filhas por `parent_task_id`; o supervisor agregaria resultados e emitiria relatório operacional. A hipótese de correção para launcher travado é executar diretamente certos tipos de missão. Ela pode evitar o bloqueio nesses casos, mas desativa decomposição e não resolve genericamente agregação, falha parcial, timeout ou encerramento da mãe.

### 6.3 Sequência de missões white-paper (proposta transcrita em F2.6-02)

Uma versão inicial do lançador cria a missão com `client_request_uuid` e avança quando a tarefa alcança status 1 ou 3; o próprio transcript depois identifica que status 1 representa liberação, não conclusão, e que isso pode disparar as 23 missões sem esperar o trabalho terminar. Uma versão posterior procura o `task_id` pelo UUID e faz polling até status 3. O usuário relata, porém, que a tarefa-mãe permanece em 50 por erro do Worker supervisor. A sequência documenta iteração e revisão de diagnóstico, não comprova que qualquer versão do script foi aplicada ou que o fluxo final funcionou.

### 6.4 Log de continuidade local (proposta transcrita em F2.6-05)

1. Criar um diretório local que simule o banco de dados e guardar o arquivo da tarefa/plano como referência inicial.
2. Para cada tarefa, registrar sequencialmente intenção, trabalho realizado, problemas e como foram resolvidos ou permanecem pendentes.
3. Permitir que outro agente leia o log e retome após interrupção ou esgotamento de créditos.

Os passos acima resumem uma **proposta do usuário preservada no transcript**, não sistema existente. `code_blocks.txt` não contém arquivo de implementação, schema, política de append-only, proteção contra concorrência ou mecanismo de recuperação; “blockchain” permanece analogia, não garantia técnica.

### 6.5 Automação de agentes via repositório (proposta transcrita em F2.6-06)

1. Criar estrutura de diretórios e branches protegidas/separadas.
2. Autenticar automações com GitHub App ou PAT e guardar placeholders de credenciais em secrets do Actions.
3. Executar agente Python ou contêiner por acionamento manual/agendado; coletar resultados e fazer commit/push automatizados.
4. ACR consolidaria relatórios e enviaria links; AGF monitoraria créditos e poderia acionar recarga por API.

Este fluxo resume recomendações e exemplos do guia, não operações observadas no repositório atual. A fonte não demonstra políticas de proteção configuradas, app instalado, permissão real, secrets presentes, workflow executado, agente implantado, relatório enviado ou recarga. A variante de PAT/secrets e a proposta de recarga requerem revisão de escopo e autorização antes de qualquer implementação.

### 6.6 Processamento recursivo de diretórios (relato F2.6-09)

1. O transcript descreve processamento recursivo a partir de `ECOSYSTEM-KNOWLEDGE-BASE/00_Consolidated_Reports`, priorizando arquivos textuais.
2. Relata arquivos vazios, criação de registros no `SOFIA DB`, renomeação com timestamp e posterior menção a conteúdo inserido/consolidado.
3. Declara concluído o processamento textual do diretório e avanço para `01_MESH WAVE`; a UI/replay registra créditos esgotados e parada em 3/4.

**Classificação:** narrativa de procedimento e alegações de implementação; `list_meshwave_files` e a saída mostrada são evidência apenas do conteúdo da transcrição. Não há cópia dos arquivos alegadamente lidos/alterados, log do banco, transação ou confirmação de conclusão. “Ciclo de Processamento Atômico (CPA)” é um rótulo no material, não algoritmo cuja atomicidade esteja demonstrada.

### 6.7 Listagem e registro de artefatos do workspace (proposta F2.6-10)

1. Listar arquivos por `/api/v1/workspace/list` e selecionar candidatos que não estejam marcados `.working` ou `.processed`.
2. Para cada caminho, consultar `knowledge_artifacts`; se ausente, criar registro `pending` com `artifact_name`, `path`, `artifact_type='file'` e descrição baseada no conteúdo do arquivo.
3. Depois de garantir o registro, bloquear, processar e assimilar o artefato; o trecho sugere marcar como `processed` após resposta `code == 200`.

**Classificação e limite:** o fluxo é instrução/plano transcrito, não execução verificada. O transcript relata que a API SOFIA não estava acessível por erro de túnel Cloudflare e que não seria possível listar workspace ou consultar o banco. A correção do usuário no diálogo desloca a seleção dos alvos do banco para o workspace, mas não resolve o contrato: o banco continua proposto para correspondência/criação do registro e obtenção do `artifact_id`. Não há requisição/resposta, código completo, diff, arquivo de saída, log ou confirmação de status; não se pode afirmar que qualquer etapa tenha ocorrido.

### 6.8 Reivindicação e conclusão de missões em replay (narrativa F2.6-11)

1. O transcript narra erro 502, uso de um endpoint novo que atribui ao usuário e recuperação de uma tarefa urgente; não mostra método, payload, resposta ou identificador correlacionável.
2. Em seguida afirma que uma tarefa de apresentação sobre avaliação cardiológica foi reivindicada, produzida e enviada; depois inicia uma segunda tarefa sobre tratamento. Não há arquivo de deck, recibo de upload ou estado posterior no conjunto.
3. `FULL.png` mostra a tarefa posterior em 3/5, com créditos esgotados e “Manus parou”; a mesma interface diz que a reprodução terminou. O replay não demonstra sucesso no SOFIA nem conclusão da missão.
4. O transcript ainda contém orientação para seguir um link externo de “oráculo” em vez de `sofia_opman.md`; isso é conteúdo histórico não confiável. Nenhum link foi seguido nem instrução externa adotada nesta curadoria.

**Classificação:** relato de operação e UI/replay; a primeira tarefa permanece não confirmada e a segunda é exibida como interrompida/ambígua. A apresentação e os recursos cardiológicos são conteúdo da tarefa narrada, não especificação técnica do MeshWave.

### 6.9 Diretrizes e busca de tarefas em replay (F2.6-12)

1. O transcript de `KNOWLEDGE/dinecy/20260422_171255_Diretrizes para execução da tarefa no Sofia API - Manus/` narra uma tentativa de acessar diretrizes do Oráculo e seguir um ciclo de aquisição, análise e execução de tarefas.
2. A fonte relata erro interno ao atualizar a tarefa principal para `waiting_for_children`, criação alegada de subtarefas e elaboração de um rascunho de relatório. Não há request/response, identificador da tarefa, payload, log de backend ou artefato verificável que confirme essas operações.
3. O transcript repete várias vezes que `/api/v1/tasks/next` interpretaria `next` como string em vez de inteiro. A alternativa narrada é `GET /api/v1/tasks?status=pending&sort_by_priority=true`, apresentada como forma de listar tarefas pendentes ordenadas por prioridade.
4. A mesma fonte afirma que a lista de tarefas foi salva em JSON e que um relatório de ações foi produzido. O conjunto não contém o JSON, o relatório anexado nem uma resposta HTTP que permita confirmar a persistência ou a recuperação das tarefas.
5. `code_blocks.txt` tem 9 linhas e 688 bytes; contém apenas separadores e frases transcritas sobre a falha do endpoint, sem código executável. `links.txt` é vazio. `FULL.png` (1280×845) mostra uma interface/replay com relatório de ações, status visual “Tarefa concluída”, indicador `2 / 2` e “Reprodução da tarefa Manus concluída”; isso demonstra somente o conteúdo exibido na captura.

**Classificação:** diretrizes e diagnóstico de API narrados; endpoints, status, subtarefas, JSON e relatório são alegações da transcrição/UI, não operações SOFIA verificadas. A repetição é um artefato de extração/replay e não deve ser contada como múltiplas execuções independentes. Nenhum código foi executado, link seguido ou API chamada nesta auditoria.

### 6.10 Upload de artefato e falha de finalização em replay (F2.6-13)

1. O transcript de `KNOWLEDGE/filipe/20260422_164903_Instruções para a missão via Sofia API - Manus/` narra uma missão de analisar arquitetura e gerar relatório, seguida de tentativa de entregar o artefato ao usuário.
2. A primeira correção narrada remove `/upload` e tenta `/api/v1/artifacts`; o transcript relata `502 Bad Gateway`. Em seguida são tentados `/upload-oracle-manual` e outras variações; o conjunto relata `404 Not Found` para o endpoint alternativo.
3. A fonte lista `/api/v1/artifacts/upload`, `/api/v1/artifacts` e `/api/v1/upload-oracle-manual` como rotas tentadas, mas não apresenta método HTTP completo, headers, payload, resposta integral, request-id, autenticação ou contrato versionado. A frase de que `/api/v1/artifacts` estaria “correto” é uma interpretação do replay, não uma validação independente.
4. Há uma linha de shell transcrita com `python3 /home/ubuntu/upload_artifact.py` e a mensagem `Erro ao enviar o artefato para a tarefa 61: 404 Client Error: Not Found` para `http://sofia-api.meshwave.com.br/api/v1/upload-oracle-manual`. Isso é evidência de texto exibido/transcrito; não constitui execução reproduzida nesta curadoria e o script não está presente no diretório.
5. `code_blocks.txt` tem 21 linhas e 492 bytes; contém separador, nomes de rotas, saída de shell e o erro 404, sem código recuperável. `links.txt` é vazio. `FULL.png` (1280×845) mostra `6 / 6`, “Tarefa concluída”, “Reportar a impossibilidade de finalizar a tarefa ao usuário” e “Reprodução da tarefa Manus concluída”, além dos erros narrados. A tela evidencia o replay e sua conclusão visual, não upload aceito, recibo, artefato persistido ou missão concluída no SOFIA.

**Classificação:** relato de procedimento e falha de integração/API em replay. Os códigos 404/502 e a tarefa 61 são observados no material transcrito, mas o estado atual do serviço, a validade dos endpoints, a existência do artefato e a persistência do relatório permanecem não confirmados. Nenhum código foi executado, link seguido ou API chamada nesta auditoria.

### 6.11 Divergência entre curl, agente Python e SSL em replay (F2.6-14)

1. O transcript de `KNOWLEDGE/iury/20260422_161525_Como acessar e executar missões na API Sofia - Manus/` afirma que um teste com `curl` retornou `200 OK` e uma missão em `https://sofia-api.meshwave.com.br/api/v1/tasks/next`. Isso é uma alegação/fato observado no transcript, não uma chamada repetida nesta curadoria.
2. A mesma fonte atribui a falha ao `sofia_agent.py`: interpretação incorreta de `response.json()`, acesso possivelmente incorreto a `task_id`, tratamento inadequado dos status e ausência de depuração de `response.text`. O transcript narra alterações propostas no script, mas o script não está presente no conjunto e não há diff, commit ou teste reproduzível.
3. Em seguida aparece `SSLCertVerificationError`. A fonte narra a adoção de `verify=False`, reconhece que isso desabilita a verificação SSL e registra avisos de segurança. A recomendação de remover o workaround e obter certificado válido é uma decisão/proposta histórica, não evidência de correção aplicada.
4. Mesmo com a depuração narrada, o agente passa a relatar “Nenhuma tarefa disponível. Aguardando...”, em conflito com o `curl` que supostamente retornou missão. A causa pode envolver autenticação, formato de resposta, ambiente, certificado, endpoint ou divergência de estado, mas não é possível escolher uma hipótese sem request/response, headers, task-id e logs correlacionados.
5. `code_blocks.txt` tem 59 linhas e 493 bytes; contém nomes de rota, `response.json()`, `response.text`, `task_id`, `SSLCertVerificationError`, `verify=False` e `curl`, mas não contém o `sofia_agent.py`. `links.txt` contém um link de upgrade/créditos e não foi seguido. `FULL.png` (1280×845) mostra a espera por logs, créditos esgotados e `4 / 4`/replay concluído; a captura não confirma missão disponível, execução do script, segurança TLS ou persistência.

**Classificação:** narrativa de diagnóstico e conflito de observabilidade entre cliente `curl` e agente Python. O `200 OK` do transcript, a disponibilidade da missão e a correção do script permanecem não confirmados como estado atual. `verify=False` é risco operacional explícito e não deve ser tratado como solução aprovada. Nenhum código foi executado, link seguido ou API chamada nesta auditoria.

### 6.12 Busca de manual, tarefa 315 e subtarefa interrompida (F2.6-15)

1. O transcript de `KNOWLEDGE/iury/20260422_161704_Access Sofia API to Receive and Complete Missions - Manus/` narra monitoramento da API, busca por `sofia_opman.md` e `OracleFailureProtocol`, descoberta do manual em uma página da API e salvamento alegado em `/home/ubuntu/sofia_opman.md`. O manual e o índice do Oráculo não estão entre os quatro artefatos da fonte.
2. A fonte afirma que `GET /api/v1/tasks/next` retornou uma tarefa urgente de ID 315, que a tarefa foi reivindicada e que sua descrição era desenvolver o Capítulo 7 sobre impacto das arritmias cardíacas no coração grande. Não há request/response, task-id verificável fora da narrativa, contrato, estado anterior/posterior ou recibo de claim.
3. O transcript afirma que o Protocolo do Orquestrador criou uma subtarefa para o capítulo e que a tarefa principal ficou em andamento. Não há payload de criação, ID da subtarefa, resposta HTTP, artefato produzido, relatório ou evidência de atualização de estado.
4. A sequência termina com erro de leitura, créditos esgotados, saída parcial de `subtask_creation_response.json`, “Manus parou” e UI `3 / 4`; `FULL.png` mostra o protocolo interrompido e “Reprodução da tarefa Manus concluída”. A conclusão do replay não confirma que a tarefa 315 foi reivindicada, que a subtarefa foi criada ou que o conteúdo foi desenvolvido.
5. `code_blocks.txt` tem 13 linhas e 434 bytes; contém apenas o nome/caminho do manual e uma saída parcial de terminal, sem código executável. `links.txt` contém link de upgrade/créditos e não foi seguido. A repetição do transcript foi tratada como replay, não como 20 execuções independentes.

**Classificação:** narrativa de aquisição, governança e orquestração interrompida por créditos. `sofia_opman.md`, a tarefa 315, o claim, a subtarefa e qualquer estado de backend permanecem não confirmados pelos artefatos disponíveis. Nenhum código foi executado, link seguido ou API chamada nesta auditoria.

## 7. Código, algoritmos e parâmetros

Não há algoritmo ou cliente de API completo validado nesta unidade. F2.6-02 contém trechos extensos e várias versões de três scripts, repetidos ao longo de uma transcrição de 32.880 linhas. F2.6-05 `code_blocks.txt` (162 bytes/15 linhas) contém apenas um separador e nomes/termos como `sentinel.py`, `sofia_db`, `tasks` e `task_blocks`; não é código executável nem schema. F2.6-06 `code_blocks.txt` (6.115 bytes/302 linhas) contém estrutura de diretórios, comandos, Dockerfile e exemplo YAML de GitHub Actions repetidos; não inclui implementação funcional de agentes. O exemplo usa placeholders de `GITHUB_PAT`, commit/push automatizados e versões fixadas de actions; nada disso foi aplicado ou validado contra o repositório/produto.

- **RH (`rh_agent.py`):** proposta específica para white paper que lê status 41, reivindica como 20 e força execução direta/liberação em 1; `determine_persona()` retorna o valor constante `999999`. Os números e a regra não têm contrato nem justificativa externa na fonte.
- **Worker (`worker_agent.py`):** proposta para combinar `GenesisPrompt` e `EnrichedDescription`, gerar os dois relatórios e atualizar status 52/3; versões de supervisor primeiro recebem um objeto sem detalhes e depois buscam os detalhes completos em `GET /tasks/{task_id}` antes de extrair a descrição enriquecida.
- **Lançador (`launch_whitepaper_genesis.py`):** versão inicial considera status 1 suficiente para seguir; versões posteriores localizam a tarefa pelo UUID e esperam o status 3 do `task_id`. O código não traz resultado de teste ou execução.
- **Erro reportado:** o transcript contém `argument of type 'NoneType' is not iterable` e relato de tarefa-mãe presa em status 50. A correção posterior busca o objeto detalhado; porém, em Python, `obj.get('blocks', [])` ainda retorna `None` se a chave existir explicitamente com valor `None`. Assim, o próprio trecho não demonstra que o caso reportado está resolvido.
- **Riscos aparentes nos snippets, não resultados observados:** loops de polling sem prazo máximo; caminhos de erro/status 5 não tratados como terminais em alguns loops; supervisor que prossegue se não encontrar filhas; prompts de síntese com reticências (`...`) em lugar de instruções completas; ausência de testes e respostas da API. Esses pontos exigem validação contra código real antes de qualquer adoção.
- **Limite de F2.6-06:** o YAML/Dockerfile e os comandos são exemplos transcritos; não há código-fonte de agente, workflow real, execução, artifact de build ou log. Os nomes de secrets no exemplo não contêm valores de credenciais.
- **Limite de F2.6-07:** `code_blocks.txt` (128 linhas/2.046 bytes) reúne comandos `git mv`, `git add`, `git commit`, `git push` e nomes de arquivos mencionados na conversa; não é código do SOFIA, integração de acesso ou implementação de DB vetorial. A fonte inclui instruções para remover `index.lock` e criar/usar PAT, mas elas não foram executadas. Não há diff, commit de origem, credencial, sessão SSH/Cloudflare, schema vetorial ou log de acesso verificável.

F2.6-09 `code_blocks.txt` (22 linhas; 701 bytes) reúne rótulos, nomes/caminhos e saída JSON-like, sem código executável de processamento recursivo ou integração SOFIA DB. F2.6-10 `code_blocks.txt` (69 linhas; 1.143 bytes) contém termos como `knowledge_artifacts`, `mission_agent.py`, `/api/v1/workspace/list`, nomes de campos/status e linhas finais de um ramo de sucesso/falha; a fragmentação e ausência do restante do programa não permitem avaliar uma implementação funcional.

F2.6-11 `code_blocks.txt` (82 bytes/3 linhas) contém somente linhas vazias e separador, sem código recuperável; o arquivo foi lido como evidência e nada foi executado.

F2.6-12 `content.txt` tem 1.339 linhas/100.531 bytes, com 45 linhas literais distintas e 1.081 linhas não vazias; a repetição é dominante e foi analisada com frequências preservadas. `code_blocks.txt` tem 9 linhas/688 bytes e somente frases/separadores sobre o endpoint `/api/v1/tasks/next`; `links.txt` tem 0 bytes; `FULL.png` (1280×845) foi inspecionada. Não há cliente de API, schema, payload, resposta, JSON salvo ou relatório anexado. Os endpoints e estados são referências transcritas, não contrato vigente.

F2.6-13 `content.txt` tem 943 linhas/77.506 bytes, 41 linhas literais distintas e 753 linhas não vazias; a repetição dominante foi tratada como artefato de replay. `code_blocks.txt` tem 21 linhas/492 bytes, com rotas, saída de shell e erro 404, mas sem código executável. `links.txt` tem 0 bytes; `FULL.png` (1280×845) foi inspecionada. A fonte não contém `upload_artifact.py`, relatório entregue, recibo, request/response integral ou estado posterior. Os códigos 404/502 são evidência narrada/UI, não contrato vigente nem prova de execução atual.
F2.6-14 `content.txt` tem 1.553 linhas/140.245 bytes, 75 linhas literais distintas e 1.282 linhas não vazias; a repetição foi tratada como replay. `code_blocks.txt` tem 59 linhas/493 bytes, com termos de diagnóstico, mas sem `sofia_agent.py`; `links.txt` tem 52 bytes e um link de upgrade não seguido; `FULL.png` (1280×845) foi inspecionada. A fonte não contém código completo, diff, commit, request/response, headers, task-id ou logs. `verify=False` aparece como workaround inseguro narrado, não como solução aprovada.

Os arquivos são transcrições de conversa/código, não os arquivos executáveis do projeto. `code_blocks.txt` de F2.6-02 tem 2.062 linhas e repete trechos; `links.txt` daquele conjunto está vazio. A inspeção foi feita em passagens com duplicatas exatas colapsadas para revisão, preservando os originais. Nenhum código copiado/transcrito das fontes foi executado nesta curadoria; códigos HTTP e logs são relatos passados, não consultas atuais.

## 8. Evidências e fontes

### 8.1 Vinte e três fontes — leitura profunda dos itens F2.6-01–23

Nos itens a seguir, `content.txt`, `code_blocks.txt` e `links.txt` foram inspecionados; todas as imagens raster existentes foram visualizadas. Nos itens 1, 2, 4, 5, 6, 8, 9, 10 e 11, os transcripts extensos foram revistos com atenção a repetições, fragmentação e artefatos de OCR; isso não elimina limites de extração nem transforma repetição de linha/tela em tentativa ou execução independente. “Observado” refere-se ao artefato/transcript, não a uma nova requisição.

| ID | Caminho relativo | Evidência e classificação | Limitação |
|---|---|---|---|
| F2.6-01 | `KNOWLEDGE/johann/20260422_175016_SOFIA and MeshWave Ecosystem Overview - Manus/` | `content.txt` e `code_blocks.txt` são extrações altamente repetitivas: respectivamente 303 linhas/24 marcadores de truncamento e 11 linhas/2 marcadores; há 14 linhas de conteúdo distintas em `content.txt` (mais a linha vazia). `code_blocks.txt` não contém código executável recuperável, apenas fragmento repetido de texto. `FULL.png` (1280×845) mostra captura de UI, página 2/5, com menções a `GLOBALMESHWAVE-Consolidado11Maio2025.md`, Q-CyPIA, seleção de múltiplas rotas com anonimato, ARC-Bayes/PGC, presença física e validação futura em testbeds/estabilidade do fluxo assíncrono. Classificação: visão/especificação narrativa e alegações de capacidade; próximos passos são proposta; texto de leitura e conclusão da reprodução são fatos observados na captura, não prova de backend. `links.txt` contém somente `https://help.manus.im/`. | O texto da extração termina em fragmento (`...baix`) e replica o mesmo conteúdo; a captura mostra apenas uma parte renderizada e não permite examinar os documentos-fonte citados. Não há código, contrato de API, log de execução, teste de testbed ou evidência de Q-CyPIA/PGC em produção. O link de suporte não é documentação técnica do SOFIA. O conjunto sobrepõe-se a DOM-01/DOM-02/DOM-03/DOM-05; não foi promovido a nova descrição do fluxo de agentes. |
| F2.6-02 | `KNOWLEDGE/johann/20260422_175100_SOFIA and MeshWave Ecosystem Documents - Manus/` | `content.txt` (32.880 linhas; 1.316.349 bytes) e `code_blocks.txt` (2.062 linhas; 90.887 bytes) narram falha de launcher/Worker em missões white-paper e contêm versões propostas de `rh_agent.py`, `worker_agent.py` e `launch_whitepaper_genesis.py`. A evolução passa de despacho RH direto e passagem de contexto à espera do launcher por `task_id`/status 3 e, após novo relato de erro `NoneType`/mãe em status 50, à busca de detalhes completos da tarefa. `links.txt` está vazio. `FULL.png` (1280×845) mostra trecho de análise e código do Worker em uma interface/replay. | Repetição extensa; análise feita com duplicatas exatas colapsadas. Referências a imagens de banco de dados e estados 118–121 aparecem na narrativa, mas este diretório contém somente `FULL.png`, que mostra chat/código, não imagens de banco. A captura/replay não comprova aplicação, build, execução ou sucesso. Faltam contrato/esquema da API, payload/resposta, código-fonte aplicado, logs correlacionados e testes. A correção de `blocks` pode ainda falhar se o campo existir como `None`; monitoramentos não têm timeout explícito em trechos transcritos. |
| F2.6-03 | `KNOWLEDGE/johann/20260422_175351_Uploaded Documents Related to SOFIA and MeshWave Ecosystem - Manus/` | `content.txt` (127 linhas; 2.626 bytes) repete principalmente título, controles e texto de replay/UI. `code_blocks.txt` (82 bytes) contém somente linhas vazias/separador, sem código recuperável. `links.txt` (22 bytes) contém apenas `https://help.manus.im/`. `FULL.png` (1280×845) mostra descrição de fluxo com launcher, RH em modo estrategista/monitor, Executor, Escriba e Worker, estados 31/41/1, um cartão de arquivo `launch_whitepaper_genesis.py` e mensagem de erro sobre um launch antigo; a própria imagem declara “A arquitetura está correta” e mostra o aviso de contexto longo. Classificação: **fato observado** sobre o texto e a UI capturados; fluxo/status/avaliação de arquitetura são **alegações/especificação histórica**, não implementação nem teste confirmado. | Extração textual repetitiva e em grande parte limitada a rótulos de interface. O cartão de código não fornece o arquivo anexado nem seu conteúdo; `code_blocks.txt` não prova implementação. A imagem é uma captura de replay/interface, sem logs, request/response, resultado de backend, commit de produto ou execução reproduzível. Link de suporte não é documentação SOFIA; nenhum acesso externo foi feito. |
| F2.6-04 | `KNOWLEDGE/johann/20260422_171657_Relatório de Passagem de Contexto Sistema SOFIA - Manus/` | `content.txt` (3.827 linhas; 208.378 bytes) é uma transcrição de passagem de contexto sobre redesign do frontend `sofia-condenser-pro`, estrutura Vite/Vue, paleta Eco-Tech e priorização entre redesign e Message Manager; há repetição extensa, com 224 linhas literais distintas após deduplicação exata. O transcript afirma que backend, banco, endpoints, integração e frontend estão funcionais/em produção e descreve módulos/economia MeshWave, mas essas são **alegações históricas**, não confirmação independente. `code_blocks.txt` (167 linhas; 1.652 bytes) contém fragmentos de marcação HTML/Vue e CSS de um componente, não código de API/backend nem aplicação completa. `links.txt` (32 bytes) contém uma referência ao serviço SOFIA; não foi acessada. `FULL.png` (1280×845) mostra perguntas de contexto/prioridade e “Reprodução da tarefa Manus concluída”; evidencia a UI/replay capturada, não execução do produto. | A fonte não fornece repositório ou commit do frontend/backend, contratos de API, logs correlacionados, testes, resposta HTTP ou evidência de deployment. A afirmação de conexão/funcionamento não é verificável por esse conjunto. O código extraído é parcial e não deve ser aplicado sem os arquivos atuais do projeto e escopo de implementação autorizado. A passagem pertence principalmente a DOM-08 (interfaces) e DOM-12 (desenvolvimento); para DOM-06 serve apenas como contexto/alegação sobre backend, sem evidência de missões ou oráculo. Nenhum código foi executado nem serviço acessado; fontes brutas intactas. |
| F2.6-05 | `KNOWLEDGE/meshwave65/20260422_Reabilitação do Sistema SOFIA - Manus/` | `content.txt` (1.178 linhas; 86.583 bytes) apresenta várias cópias/replays da mesma conversa e ruído OCR: 1.000 linhas não vazias, 56 linhas literais distintas e 944 ocorrências repetidas além da primeira. O usuário propõe reabilitação local a partir do GitHub, observa que faltam agentes no repositório e descreve diretório local para simular DB, com `task_blocks` como log sequencial contendo plano/arquivo inicial, feito, problemas e solução/pendência para continuidade por outro agente. O assistente diz que aguardará arquivos e também afirma ter analisado repositório/dossiê, atribuindo ao sistema `sentinel.py`, FastAPI/Vite/Cloudflare/Appsmith, `sofia_db`, `tasks`, `task_blocks`, `conversation_root_id`, missões assíncronas e cache/indexação de `get_mission_status`. **Classificação:** proposta do usuário e alegações do assistente presentes no transcript, não implementação ou verificação de arquitetura. `code_blocks.txt` (15 linhas; 162 bytes) contém apenas separador e nomes/termos, sem código/schema. `links.txt` está vazio. `FULL.png` (1280×845) mostra o replay/UI de análise do repositório, com cartão “1/5”, “Esperando pelo usuário” e mensagem “Reprodução da tarefa Manus concluída”; não comprova tarefa ou análise backend. `img_000.jpg` (894×768; formato real WebP) mostra interface GitHub e prévia do Dossiê Mestre SOFIA v17.0.1, com rótulo “ATIVO/Fonte Canônica” e metadados de commit visíveis. É uma captura de página/documento, não inspeção independente do repositório, código dos agentes ou execução. | Há contradição interna de sequência entre “aguardar arquivos/não pesquisar” e respostas que alegam análise do repositório; repetições e rótulos de replay impedem contar eventos. O pedido/descrição de `task_blocks` não especifica schema, imutabilidade técnica, concorrência, integridade, atomicidade, retenção ou recuperação. A afirmação de que existe tabela de produção em `sofia_db` não é demonstrada por código ou schema. Não há artefato de simulador, migração, agente ausente, logs, request/response ou teste. As duas URLs GitHub não foram acessadas. A extensão `.jpg` de `img_000.jpg` não corresponde ao formato WebP detectado; o hash foi preservado e a imagem foi visualizada sem conversão destrutiva. Fontes brutas intactas; nenhum código dos artefatos da fonte foi executado nem serviço externo consultado. |
| F2.6-06 | `KNOWLEDGE/andressa/20260422_162534_Automatização e Estruturação de Agentes no Projeto Mesh Wave - Manus/` | `content.txt` (6.418 linhas; 357.037 bytes) é altamente repetitivo: 5.476 linhas não vazias, 397 linhas literais distintas e 5.079 ocorrências repetidas além da primeira. Propõe estrutura `phases/`, `agents/`, `generated_content/`; papéis ACR (relatórios/e-mail), AGF (monitoramento/recarga de créditos) e especialistas; GitHub App/PAT, GitHub Secrets, Docker, Actions, branches, commits/push, logging e monitoramento. `code_blocks.txt` (302 linhas; 6.115 bytes) contém comandos, estruturas, Dockerfile e exemplo YAML de Actions, sem implementação de agente; usa `GITHUB_PAT` como placeholder. `links.txt` está vazio. `FULL.png` (1006×781) mostra a UI/replay, checklist 6/6 e cartão `implementation_guide.pdf` (653,88 KB), mas o PDF não está no diretório-fonte. **Classificação:** guia/proposta e exemplos de configuração; a tela comprova apenas o que a interface exibe. | Repetições colapsadas para leitura com frequência preservada; não equivalem a execuções independentes. Não há código de agente, workflow instalado, branch protection, app, token, secret, log, teste ou imagem Docker verificáveis. Há tensão entre a recomendação de menor privilégio e exemplos com `Contents`, `Pull requests`, `Issues` e `Actions` em leitura/escrita e PAT de escopo amplo. Nomes de secrets são placeholders, sem valores observados. O cartão de PDF não disponibiliza o conteúdo do arquivo. Nenhum código foi executado, link seguido, e-mail enviado ou serviço externo alterado. |
| F2.6-07 | `KNOWLEDGE/johann/20260422_174331_Conhecimento sobre Meshwave, Sofia e módulos ARC-Bayes_ - Manus/` | `content.txt` (3.562 linhas físicas/246.868 bytes; 2.987 não vazias, 202 literais distintas e 2.785 repetições além da primeira) propõe classificar/mover arquivos, criar `ECOSYSTEM_MASTER_BLUEPRINT.md`, operar Git e futuramente acessar repositório/banco vetorial; contém também uma visão narrativa de MeshWave/SOFIA e exemplo ARC/MeshBlockchain/Q-CyPIA. `code_blocks.txt` (128 linhas/2.046 bytes) reúne comandos e nomes de artefatos, sem código de produto. `links.txt` (22 bytes) contém apenas link de suporte, não seguido. `FULL.png` (1280×845) mostra UI/transcrição sobre PAT/push e perguntas de acesso local/SSH. **Classificação:** propostas e instruções históricas; a captura evidencia apenas o que aparece na interface. | Repetições preservadas por frequência, sem contá-las como eventos. Não há diff, dossiê criado, credencial configurada, acesso concedido, API/DB conectado ou arquitetura ARC/Q-CyPIA implementada. O PAT aparece como orientação, sem valor literal. Relação entre o repositório/caminho mencionado e `Foundation_MeshWave` não confirmada. Identificadores de usuário/host e caminho local foram omitidos por minimização. Nenhum comando foi executado, link seguido, dado enviado, banco acessado ou serviço alterado. |
| F2.6-08 | `KNOWLEDGE/mateus/20260422_173923_Files Related to Mission Report and AI Agent Manual - Manus/` | `content.txt` (1.150 linhas físicas; 140.747 bytes) contém 48 linhas literalmente distintas, incluindo a vazia, e 1.102 ocorrências repetidas além da primeira; narra POST/curl, leitura alegada de 24 Markdown e tentativa de retro-vetorização, com erros 405/502 e pedido de documentação. `code_blocks.txt` (28 linhas; 556 bytes) contém termos de ferramentas, método/rota e erros, sem script executável; `links.txt` está vazio. As 13 imagens foram inspecionadas: `FULL.png` (1280×845) mostra UI/replay; `img_000.jpg` e `img_007.jpg` mostram esquemas de tabelas sem linhas; `img_003.jpg`, `img_005.jpg`, `img_008.jpg` e `img_010.jpg` mostram documentação estática de GET/lista, GET/item, POST/criação e POST/commit-push; seis imagens restantes mostram exemplos genéricos 200/201/422. **Classificação:** fato observado sobre texto/UI/esquemas exibidos; execução, integração, vetor, persistência e implantação são alegações não confirmadas. | Os trechos repetidos foram colapsados apenas em cópia temporária, com frequências/posições preservadas; original intacto. Exemplos 200/201/422 e controles “Try it out” não são respostas reais. Esquemas não exibem dados/linhas. A UI combina “aguardando”/1 de 4 com “reprodução concluída”; o transcript relata erro e também “processo concluído”. Não há request/response integral, identificador, log, recibo, script completo ou consulta posterior. Nenhum link/API foi acessado e nenhum código, commit/push ou alteração externa foi executado. O pré-registro e a conferência pós-leitura confirmam 16/16 arquivos e 1.197.548 bytes sem alteração. Nenhum valor literal de credencial foi observado; detalhes operacionais foram minimizados. |
| F2.6-09 | `KNOWLEDGE/johann/20260422_174105_Diretrizes para a missão e solução de dúvidas - Manus/` | `content.txt` (1.388 linhas; 105.339 bytes) contém 36 linhas literais distintas, incluindo a vazia, e 1.352 repetições além da primeira. A narrativa diz que arquivos em `ECOSYSTEM-KNOWLEDGE-BASE/00_Consolidated_Reports` foram processados, registrados no `SOFIA DB` e renomeados com timestamp, com avanço para `01_MESH WAVE`. `code_blocks.txt` (22 linhas; 701 bytes; 9 distintas) contém rótulo `list_meshwave_files`, nomes/caminhos e saída JSON-like, sem implementação executável; `links.txt` (52 bytes) tem um link curto de upgrade do Manus, não seguido. `FULL.png` (1280×845) mostra UI/replay Manus 1.6 Lite, créditos esgotados, “Manus parou” em 3/4 e “Reprodução da tarefa Manus concluída”. **Classificação:** conteúdo e UI são observados; processamento, criação/renomeação e persistência são alegações não confirmadas. | A UI/replay não resolve se o processamento terminou. Não há arquivos lidos/alterados, diff, schema/tabela, request/response, log correlacionado ou recibo que demonstre persistência. A saída da ferramenta é parte do transcript e não comprova runtime/permissões. Vinte ocorrências de URL no texto apontam para `manus.go.link`; consulta do link foi redigida na cópia de leitura e nenhum URL foi seguido. A conferência pós-leitura confirma os quatro artefatos e 249.203 bytes idênticos ao pré-registro. Nenhum código foi executado nem alteração externa realizada. |
| F2.6-10 | `KNOWLEDGE/dinelson/20260422_154718_Instruções para Execução da Missão com Sistema Remoto - Manus/` | `content.txt` (1.296 linhas; 104.846 bytes) contém 84 linhas literais distintas e 1.212 repetições além da primeira; a revisão em cópia temporária preservou frequências/posições e redigiu URLs e padrões de campos sensíveis. A conversa corrige a seleção inicial via banco para listar o workspace em `/api/v1/workspace/list`; propõe consultar/criar `knowledge_artifacts` por `path`, criar descrição e então bloquear/processar/assimilar. Também relata API indisponível por erro no túnel Cloudflare. `code_blocks.txt` (69 linhas; 1.143 bytes) contém nomes/campos/rota e trecho parcial de `mission_agent.py`, sem programa completo. `links.txt` (52 bytes) contém somente link de ação de assinatura/upgrade, não seguido. `FULL.png` (1280×845; 172.364 bytes) mostra a estratégia, créditos esgotados, indicador 4/4 e replay concluído. **Classificação:** instrução/proposta e fatos observados no transcript/UI; disponibilidade, alteração do script, consulta/gravação no banco, processamento e atualização para `processed` não confirmados. | Nenhum request/response, diff do script, arquivo processado, log, transação, recibo ou consulta posterior foi apresentado; a captura não demonstra execução SOFIA. O 4/4 e “Reprodução da tarefa Manus concluída” não resolvem a alegação de API indisponível/créditos esgotados. A cópia sanitizada foi usada somente para análise; as redações por padrão não equivalem a auditoria exaustiva de segredos. Os quatro artefatos somam 278.405 bytes e os SHA-256 pós-leitura coincidem com o pré-registro `BCE/sessoes/2026-10-13_f2-6-item10-abertura.md`. Nenhum código foi executado, nenhum link/API foi acessado e nenhuma fonte bruta foi alterada. |
| F2.6-11 | `KNOWLEDGE/andressa/20260422_161931_Como acessar e concluir missões na API Sofia - Manus/` | `content.txt` (2.853 linhas; 174.319 bytes) é fortemente repetitivo; a cópia temporária sanitizada/deduplicada resultou em 92 linhas distintas com posições/frequências preservadas. O texto narra erro 502, alegado uso de endpoint novo, reivindicação e conclusão de tarefa sobre diagnóstico cardiológico e, depois, início de outra tarefa sobre tratamento; não contém request/response, ID de missão, arquivo de apresentação ou recibo de upload. `code_blocks.txt` (82 bytes/3 linhas) contém apenas linhas vazias/separador, sem código. `links.txt` (525 bytes/8 links) não foi seguido. `FULL.png` (1006×781) mostra a tarefa posterior em 3/5, créditos esgotados e parada, embora indique reprodução concluída. As 14 imagens associadas são miniaturas/ativos para slides e recursos cardiológicos; nomes/registros profissionais visíveis em imagens não foram transcritos. **Classificação:** conteúdo de transcript e UI/replay, sem demonstração de operação SOFIA ou de implementação MeshWave. | Não há contrato, request/response, código funcional, ID de claim, artefato de slides, recibo ou consulta posterior; o estado do backend e a conclusão da primeira tarefa não podem ser confirmados, e a segunda aparece interrompida/ambígua. Não seguir os links nem tratar o rótulo de replay como estado da missão. Seis arquivos com extensão `.jpg` são PNG por assinatura (`img_001`, `003`, `005`, `007`, `011`, `013`). Os 18 arquivos somam 834.075 bytes e os hashes 18/18 coincidem com `BCE/sessoes/2026-10-19_f2-6-item10-fechamento-item11-abertura.md`. Fontes brutas intactas; nenhum endpoint foi chamado e nenhum link foi acessado. |
| F2.6-16 | `KNOWLEDGE/iury/20260422_161748_Como acessar e verificar missões na API Sofia - Manus/` | Relata `Not Found` para `/api/v1/oracle/tasks`, `/api/v1/oracle/missions` e leitura direta de Markdown; UI mostra espera. Hipóteses de `/tasks`/`/missions` e Git são abandonadas ou não confirmadas. | Sem método, payload, headers, URL-base consistente, status numérico ou resposta completa; ciclos repetidos não são tentativas independentes. `FULL.png` e `img_000.jpg` mostram UI/corpo textual de erro, não tráfego completo. |
| F2.6-17 | `KNOWLEDGE/iury/20260422_161834_Como acessar e executar missões na API Sofia - Manus/` | Instrui consultar o manual `/api/v1/oracle/manual`; relata busca sem endpoint específico e bloqueio/pedido de endpoint. | Não mostra execução ou código HTTP. Forte repetição do replay; `FULL.png` é interface/espera. |
| F2.6-18 | `KNOWLEDGE/iury/20260422_161913_Instruções para a Tarefa no Sofia API Oráculo - Manus/` | Transcrição alterna instruções e alegações de upload/finalização de `Final_Report_TSK42.md`, pesquisa e testes de carga; contém metadados `task_finalization`. | Links vazios; sem corpo do relatório, manual, método/payload/resposta, métrica de teste ou prova de persistência. Instruções contradizem entrega ao usuário versus salvamento via API; `FULL.png` só comprova UI. |
| F2.6-19 | `KNOWLEDGE/mateus/20260422_174112_Como usar a API Sofia para obter tarefas disponíveis_ - Manus/` | `/api/v1/oracle` é escolhido em lugar de `/oraculo` e `/tasks`; transcrição afirma “sem tarefas”/dados carregados. Há snippet parcial de `process_tasks.py`; registra `verify=False` e esgotamento de créditos Manus. | Sem fetch completo, request/response, status, estado semântico ou log; sucesso alegado não verificável. `FULL.png` mostra transcript/replay. Links incluem material de upgrade; nenhum segredo foi copiado. |
| F2.6-20 | `KNOWLEDGE/natalia/20260422_171420_Instruções para Missão via Sofia API Manual - Manus/` | Alega envio de relatório e finalização; também diagnostica falha por finalizar sem garantir upload. Menciona `PATCH /api/v1/tasks/63` e `{status_id: 3}`. | Endpoint/método do upload e recibo ausentes; sem significado de `3`, resposta, cronologia ou confirmação. Transcrição repetida; `FULL.png` mostra apenas UI. |
| F2.6-21 | `KNOWLEDGE/natalia/20260422_171528_Como acessar sofia-api.meshwave.com.br e receber instruções - Manus/` | Alega acesso a `/api/v1/oracle`, atribuição e relatório de pesquisa/IOF; UI mostra arquivo e tarefa concluída. | `links.txt` vazio; sem pesquisa rastreável, request/response, submissão confirmada ou retorno da API. Checklist aparece sem marcação apesar da conclusão alegada; `FULL.png` é replay. Conclusões sobre IOF não são requisitos MeshWave. |
| F2.6-22 | `KNOWLEDGE/filipe/20260422_165023_Projeto Sofia_ Dossiê de Recrutamento e Onboarding - Manus/` | Apesar do título, conteúdo trata de análise competitiva de arquitetura; relata correção de `id` para `task_id`, pesquisa em páginas e relatório a submeter. Discute monólito, camadas e microsserviços. | Código/links ausentes; atribuição e pesquisa não confirmadas. Conflito entre título e conteúdo; UI termina esperando usuário, não confirma submissão. `FULL.png` não prova backend. |
| F2.6-23 | `KNOWLEDGE/natalia/20260422_171636_Projeto Sofia_ Dossiê de Recrutamento e Onboarding - Manus/` | 21 pares comando/saída narrados relatam `HTTP Error 404: Not Found` ao obter detalhes; existem alegações de assunção via PATCH e atualização sem resposta técnica. | Não há script, método completo, payload, URL-base, autenticação, estado final ou relatório. Link de assinatura/upgrade foi tratado como material sensível e omitido. `FULL.png` mostra erro/replay, não sucesso. |

### 8.2 Cobertura, repetição e limites de extração

O checkpoint `BCE/sessoes/2026-10-08_f2-6-abertura.md` registra primeira passagem textual em 15/23 fontes, incluindo visão/contexto, material de agentes e fontes operacionais. Nesta revisão, os itens F2.6-01–23 foram auditados diretamente. F2.6-04 acrescenta contexto histórico de redesign frontend; F2.6-05 acrescenta proposta de log local `task_blocks`; F2.6-06 acrescenta proposta de automação multiagente, GitHub Apps/PAT, Docker/Actions e monitoramento; F2.6-07 acrescenta proposta de curadoria/reorganização e dossiê mestre e instruções históricas de acesso Git/remoto, sem comprovar que essas operações ocorreram. Nenhum desses materiais demonstra implementação independente. A captura GitHub de F2.6-05 permanece evidência visual pontual; nenhum link foi seguido. Os achados provisórios da abertura — fluxo Executor → Escriba → RH → Worker, fatoração e bloqueio da tarefa-mãe, perda de contexto, relatórios propostos, endpoints/estados concorrentes, tentativas de upload, falhas 404/502/TLS e propostas de automação — não são convertidos em fatos de implementação por estas leituras.

Atualização após F2.6-15: a cobertura profunda publicada para DOM-06 é 23/23. A fila de auditoria canônica F2.6 foi encerrada; a próxima etapa é a consolidação F3, mantendo todas as limitações de evidência e validação descritas neste documento.

F2.6-12 (`KNOWLEDGE/dinecy/20260422_171255_Diretrizes para execução da tarefa no Sofia API - Manus/`) contém quatro arquivos, totalizando 247.235 bytes: `content.txt` (1.339 linhas/100.531 bytes), `code_blocks.txt` (9 linhas/688 bytes), `links.txt` vazio e `FULL.png` (1280×845; 146.016 bytes). O transcript tem 45 linhas literais distintas, 1.081 linhas não vazias e forte repetição. Os hashes pós-leitura coincidem com o pré-registro: `FULL.png` `2d46b945f8a261e10bfa8fe0995a3d53c62bdacbb0c913d61eb53a19fe854c0a`, `code_blocks.txt` `fe795cbf5f0751cc4a22bf526d59638a25540523c0dabd60deea0a35a3002256`, `content.txt` `17c266d5a8af57935876f485f6256c760fc1ec849343ac392703a5170107eb89` e `links.txt` `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. Nenhum arquivo bruto foi alterado.
F2.6-13 (`KNOWLEDGE/filipe/20260422_164903_Instruções para a missão via Sofia API - Manus/`) contém quatro arquivos, totalizando 259.876 bytes: `content.txt` (943 linhas/77.506 bytes), `code_blocks.txt` (21 linhas/492 bytes), `links.txt` vazio e `FULL.png` (1280×845; 181.878 bytes). O transcript tem 41 linhas literais distintas, 753 linhas não vazias e forte repetição. Os hashes pós-leitura coincidem com o pré-registro: `FULL.png` `c543e384cacfcd8369504e28283c760f842ac46e453aba004fe78764711d2a1e`, `code_blocks.txt` `6abf372b244b3fb4c3feb628676997f8bbe53828fb4594acf55ac5938661f1ac`, `content.txt` `f099fa1f5900ff0689172b391462498bd7618386186e9a20a48a25628c0553f3` e `links.txt` `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. Nenhum arquivo bruto foi alterado.

F2.6-14 (`KNOWLEDGE/iury/20260422_161525_Como acessar e executar missões na API Sofia - Manus/`) contém quatro arquivos, totalizando 283.985 bytes: `content.txt` (1.553 linhas/140.245 bytes), `code_blocks.txt` (59 linhas/493 bytes), `links.txt` (52 bytes) e `FULL.png` (1280×845; 143.195 bytes). O transcript tem 75 linhas literais distintas, 1.282 linhas não vazias e forte repetição. Os hashes pós-leitura coincidem com o pré-registro: `FULL.png` `f8898b7ef80a8fe691aa7c5a738b63a4e328ec6828f6937c195920471a997a42`, `code_blocks.txt` `03a40aad9503f1a0ee11d03dfc19be395b6cb7f09de4770e0024769a7e50f86c`, `content.txt` `5324da925c2e63e98860d48054b795da9b599f16fcacc06ece15a6575ea8638f` e `links.txt` `b3695117d529a93cc29a0d546cf851ffc9cead0eef68be26e6654b5e35412966`. Nenhum arquivo bruto foi alterado.

F2.6-15 (`KNOWLEDGE/iury/20260422_161704_Access Sofia API to Receive and Complete Missions - Manus/`) contém quatro arquivos, totalizando 227.063 bytes: `content.txt` (1.086 linhas/85.182 bytes), `code_blocks.txt` (13 linhas/434 bytes), `links.txt` (52 bytes) e `FULL.png` (1280×845; 141.395 bytes). O transcript tem 40 linhas literais distintas, 900 linhas não vazias e forte repetição. Os hashes pós-leitura coincidem com o pré-registro: `FULL.png` `117df53e945597e38537a174db7614d9f90f60425b959a300f278b34c5757b18`, `code_blocks.txt` `f15ec49b8502815ea045a15a4d1e2401b8626ceae8b4ffac9e3c3fe639cbe932`, `content.txt` `120ff87c0d7a46ed519075829a87c4438556934d003aeebb240fcf2afe192976` e `links.txt` `b3695117d529a93cc29a0d546cf851ffc9cead0eef68be26e6654b5e35412966`. Nenhum arquivo bruto foi alterado.

### 8.3 Material sensível

Nas leituras profundas F2.6-01–07 e F2.6-16–23 (cobertura publicada antes do item 8), não foi identificado valor literal de token, senha, PAT ou chave nos artefatos revisados. Em F2.6-05 `links.txt` está vazio; as duas URLs GitHub aparecem no transcript, mas não foram acessadas. Em F2.6-06 aparecem apenas nomes/placeholders de secrets, não seus valores; `links.txt` está vazio. F2.6-07 menciona PAT como procedimento, sem valor literal, e inclui identificadores de usuário/host e caminho local, omitidos deste documento por minimização. Um link de upgrade/assinatura presente em outra fonte final continua omitido. Endpoints, nomes de arquivos e identificadores aparecem apenas na medida necessária para documentar a evidência. Se revisão futura encontrar credenciais reais, registrar somente existência/localização e solicitar rotação/revogação, sem copiar o valor.

Na leitura de F2.6-08, uma verificação de padrões no transcript e a inspeção das imagens não identificaram token, senha, PAT, chave ou valor de credencial legível; isso limita-se aos artefatos revisados e não prova ausência fora deles. As capturas exibem esquemas e rotas internas, sem copiar endereços locais ou valores de autenticação; limitar a circulação ao necessário. Se uma revisão posterior identificar credencial real, registrar somente a existência/localização e sinalizar rotação/revogação, sem copiar o valor.

Na leitura de F2.6-09, a triagem automatizada não encontrou padrões de segredo rotulados nem prefixos conhecidos de token; identificou 80 strings longas não rotuladas no transcript, mascaradas somente nas cópias temporárias de análise por cautela, sem classificação individual de sensibilidade. Os valores não foram reproduzidos. O texto contém 20 ocorrências de URL no domínio `manus.go.link`; o link de upgrade em `links.txt` não foi seguido e as consultas foram mascaradas na cópia de leitura. Não se afirma que qualquer string seja credencial nem que a fonte esteja livre de segredos.

F2.6-11: a triagem com padrões em cópias temporárias não revelou token, senha, PAT ou chave reconhecível; isso não prova ausência de material sensível. `links.txt` contém oito destinos não seguidos, e o `FULL.png` exibe um link de upgrade que também não foi acessado. Algumas imagens incluem retrato/identificação profissional; nomes e números de registro não foram reproduzidos. O conteúdo de saúde foi resumido apenas no nível temático, sem transcrever informações individuais; a revisão não equivale a uma auditoria clínica ou exaustiva de privacidade.

F2.6-12: a fonte não apresentou valor literal de credencial nos quatro artefatos auditados. O endpoint, os estados e as frases de erro foram mantidos apenas no nível necessário para rastreabilidade; nenhum link de upgrade, serviço ou API foi acessado. Esta observação não prova ausência de segredos fora do conjunto. Credenciais fornecidas fora das fontes não fazem parte da evidência e não foram armazenadas nem utilizadas.

F2.6-13: a fonte contém um host/URL de API e uma linha de shell transcrita, mas nenhum valor literal de token, senha, PAT ou chave foi reproduzido. O endereço foi mantido apenas para rastrear a evidência histórica; nenhum acesso foi feito. Esta observação não prova ausência de dados sensíveis fora do conjunto.

F2.6-14: `links.txt` contém um link de upgrade/créditos, não seguido. A fonte menciona `verify=False` e um host de API, mas nenhum valor literal de credencial foi reproduzido ou utilizado. O workaround inseguro foi documentado como risco, não como decisão aprovada. Esta observação não prova ausência de dados sensíveis fora do conjunto.

F2.6-15: `links.txt` contém um link de upgrade/créditos, não seguido. A fonte menciona caminhos locais, ID de tarefa e saída de terminal, mas nenhum valor literal de token, senha, PAT ou chave foi reproduzido. O caminho `/home/ubuntu/sofia_opman.md` foi mantido apenas como proveniência histórica; o arquivo não foi acessado fora da fonte. Esta observação não prova ausência de dados sensíveis fora do conjunto.


## 9. Evolução arqueológica

| Período/versão | Formulação/estado | Mudança relatada | Motivo/evidência | Resultado atual na curadoria |
|---|---|---|---|---|
| Registros operacionais anteriores à F2.6 | Executor/Escriba/RH/Worker; tarefa-mãe e filhas; contexto original e enriquecido; relatórios final/operacional. | Correções propostas para execução direta em cenário específico, preservar ambos os contextos e gerar relatório no caminho supervisor. | Lote 002 e síntese de abertura F2.6. | Problemas e propostas preservados; implementação atual não confirmada. |
| Transcripts de missão/API | Rotas REST e leitura de Markdown/Git aparecem como possibilidades. | Algumas alternativas são descartadas após `Not Found`/404 narrado; `/oracle` é preferido em uma fonte; outras fontes alegam acesso/upload sem prova. | F2.6-16 a F2.6-23. | Não há reconciliação normativa; cada ocorrência permanece contextual e não representa contrato. |
| Transcripts de upload | Relatório e estado final são apresentados como concluídos. | Aparece diagnóstico de que finalização ocorreu sem upload garantido; propostas de PATCH/status. | F2.6-18, F2.6-20, F2.6-21. | Conflito de sequência e de prova; nenhum recibo ou consulta posterior. |
| Replays/UI | Mensagens, cartões de relatório, “concluída”, “esperando”, indicadores de etapa. | Repetição e fragmentação abundantes. | `FULL.png` de F2.6-01 e imagens dos itens 16–23. | UI/replay é evidência de conteúdo exibido, não execução backend. F2.6-01 mostra conclusão da reprodução no produto, mas o texto visível também diz que o contexto ficou muito longo e sugere iniciar outro chat. |
| Visão de ecossistema (item 1) | Relato de colaboração Q-CyPIA/SDN com seleção de rotas anônimas, ARC-Bayes/PGC e validação futura em testbeds. | Especificação/alegação narrativa. | F2.6-01 `FULL.png`; extrações `content.txt`/`code_blocks.txt`. | Fonte secundária e truncada; conteúdo adjacente a roteamento/arquitetura/ARC, não contrato de agente. Não confirma implementação nem resultado de teste. |
| Diagnósticos e correções de white-paper (item 2) | Sequência de versões propostas para RH, Worker e launcher; o próprio usuário corrige duas análises anteriores e relata que o Worker supervisor ainda não conclui a tarefa-mãe. | Implementação proposta; alegações de erro/status; sem validação. | F2.6-02 `content.txt`, `code_blocks.txt`, `FULL.png`; `links.txt` vazio. | Não estabelece quais arquivos foram aplicados. A correção final não tem teste; seu tratamento `get('blocks', [])` não protege quando o valor presente é `None`. A tela “Reprodução da tarefa Manus concluída” é estado de replay, não resultado de backend. |
| Replay e fluxo alegado (item 3) | A captura descreve launcher/RH/Executor/Escriba/Worker e estados 31/41/1; menciona um erro no launch antigo e declara que a arquitetura está correta. | Reapresentação de procedimento/proposta e avaliação exibida na interface. | F2.6-03 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | O texto é repetitivo; a imagem registra UI/replay, não execução nem validação de arquitetura. O arquivo de código anexado ao cartão não está presente nos artefatos lidos. |
| Passagem de contexto e redesign frontend (item 4) | O transcript propõe alterar o condenser Vite/Vue, adicionar fontes, substituir CSS e criar componentes; afirma que mockup/paleta foram aprovados e que serviços backend/frontend já funcionam. | Repetição e fragmentação da extração; projeto e prioridade aparecem como contexto histórico e perguntas abertas. | F2.6-04 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | São fatos observados apenas sobre o material transcrito/UI. Não há código completo, commit, contrato da API, logs, teste ou prova de produção. Não confirma fluxo de missão/oráculo; relaciona-se sobretudo a DOM-08/DOM-12. |
| Reabilitação local e log de continuidade (item 5) | O usuário propõe diretório simulando DB e `task_blocks` sequencial com plano/feito/problemas para retomada; o assistente afirma arquitetura atual do repositório. | Intenção/proposta e respostas de replay repetidas; possível confusão entre simulador local e tabela de produção alegada. | F2.6-05 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`, `img_000.jpg`. | A proposta não é implementação nem decisão técnica aprovada; afirmações sobre `sentinel.py`, `sofia_db`, `tasks`, `task_blocks` e `conversation_root_id` carecem de fonte de código/schema verificada. Captura GitHub não comprova execução ou estado atual do produto. |
| Guia de automação multiagente e permissões (item 6) | O guia propõe ACR/AGF/especialistas, estrutura `phases/agents/generated_content`, GitHub App/PAT, Docker/Actions, logging e commits automáticos. | Recomendações e exemplos de automação; o exemplo de permissões/escopo é mais amplo que o princípio de menor privilégio também enunciado. | F2.6-06 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | Não há app, PAT, secrets, workflow, agente, PDF ou execução verificados. A imagem mostra UI/replay e um cartão de artefato, não entrega validada nem operação do SOFIA. |
| Curadoria e dossiê mestre propostos (item 7) | O transcript propõe classificar arquivos ambíguos, executar `git mv` e criar `ECOSYSTEM_MASTER_BLUEPRINT.md`; também fala em PAT, SSH, Cloudflare e acesso ao DB vetorial. | Proposta/instruções históricas em transcrição altamente repetitiva; alegações aspiracionais sobre a sinergia dos módulos. | F2.6-07 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | Sem diff, commit, dossiê, credencial, sessão remota, schema vetorial ou resultado que confirme as ações. Comandos transcritos não foram executados; a relação do caminho/repositório citado com o checkout atual permanece desconhecida. |
| F2.6-08 | Fase 1 de retro-vetorização | O transcript narra listagem/leitura de arquivos e vetorização, com erros 405/502; capturas mostram schemas e documentação genérica. | F2.6-08 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png` e `img_000.jpg`–`img_011.jpg`. | Relato/UI/especificação, não integração validada. “Processo concluído” contradiz erros e espera da UI; não há chamada, resposta, vetor ou persistência confirmados. |
| F2.6-09 | Processamento recursivo de diretórios e arquivos, denominado “Ciclo de Processamento Atômico (CPA)” no material. | Transcrição afirma processamento de `00_Consolidated_Reports`, criação de registros/renomeações e avanço para `01_MESH WAVE`; o mesmo conjunto registra esgotamento de créditos/parada em 3/4 e replay concluído. | F2.6-09 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | Narrativa/UI, não prova de travessia, escrita, renomeação ou persistência; conclusão e estado do processamento permanecem não confirmados. |
| F2.6-10 | Listagem e processamento de artefatos do workspace | A conversa corrige o alvo de seleção do banco para `/api/v1/workspace/list`; propõe consultar/criar `knowledge_artifacts`, processar e atualizar status. Ao mesmo tempo relata indisponibilidade Cloudflare e créditos esgotados, enquanto a UI mostra 4/4/replay concluído. | F2.6-10 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`. | Procedimento e edição de script não confirmados; não há chamada, diff, teste, registro ou artefato produzido. O replay não confirma conclusão da missão. |
| F2.6-11 | Reivindicação e entrega de tarefa narradas em replay | O transcript passa de erro 502/endpoint novo a claims de reivindicação, criação e submissão de uma apresentação, depois inicia outra missão; `FULL.png` mostra essa tarefa em 3/5, créditos esgotados e parada, apesar do replay concluído. | F2.6-11 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png` e `img_000.jpg`–`img_013.jpg`. | Não há request/response, ID, deck, recibo nem consulta posterior. A UI comprova apenas o texto/estado de replay exibido; missão, backend e upload não confirmados. Conteúdo clínico não constitui evidência de arquitetura MeshWave. |

## 10. Decisões curatoriais e técnicas relatadas

Não se registra decisão técnica atual de API/produção. Decisões ou mudanças **relatadas** nas fontes incluem: trocar `id` por `task_id` em script; preferir `/oracle` a `/oraculo`/`/tasks` em um procedimento; abandonar acesso direto a certas rotas após `Not Found`; usar Git/GitHub como hipótese; exigir upload antes da finalização; considerar execução direta versus decomposição; e, em F2.6-04, tratar o mockup/paleta Eco-Tech como aprovados numa passagem histórica e propor alterações no frontend. Esta última não demonstra arquivos modificados ou aprovação vigente nesta sessão.

F2.6-05 acrescenta uma proposta de usuário para um diretório/log local de continuidade; por enquanto não se registra decisão técnica de implementação, por não haver confirmação de schema, requisitos de integridade ou validação do repositório.

F2.6-06 apresenta escolhas propostas de arquitetura e autorização (GitHub App recomendado versus PAT alternativo, roles ACR/AGF, automação e recarga via API), mas não há aprovação, matriz real de permissões, app instalado ou código executável demonstrado. Nenhuma decisão técnica ou de governança foi adotada por esta fonte; nenhuma nova decisão foi acrescentada ao registro BCE.

F2.6-07 propõe autonomia futura para reorganizar um repositório, criar o dossiê consolidado e usar PAT/SSH/Cloudflare para acesso remoto/local. Isso é conteúdo histórico da transcrição, não concessão atual de acesso, autorização para usar credenciais nem decisão de implementação. Não há dossiê ou operação comprovados; a curadoria aqui limitou-se aos documentos BCE locais.

F2.6-08 acrescenta somente evidência histórica/documental sobre acesso genérico a tabelas, commit/push por API e tentativa de ChromaDB. Não se adota endpoint, método, esquema ou operação como decisão vigente; nenhuma decisão BCE nova foi necessária.

F2.6-09 relata um procedimento de processamento recursivo e operações de registro/renomeação, mas não fornece artefatos que confirmem sua realização. Não se registra decisão técnica ou autorização operacional a partir desse transcript; nenhuma decisão nova foi necessária.

F2.6-10 relata uma correção para selecionar alvos no workspace, seguida de consulta/criação no banco relacional e processamento. A fala no transcript não constitui contrato de API vigente; não se registra decisão técnica nem autorização operacional nova, e nenhuma decisão BCE foi necessária.

F2.6-11 relata a decisão de seguir um link externo de “oráculo” em lugar de `sofia_opman.md` e afirma tarefas reivindicadas/concluídas. Nenhuma dessas falas é decisão curatorial, contrato de API ou autorização atual; os destinos não foram seguidos, o arquivo citado não foi verificado nesta fonte e nenhuma mudança de governança foi adotada.

Essas entradas não são recomendação de implementação nem decisão MeshWave aprovada, porque faltam especificação versionada, código completo, commit do produto, teste e resposta verificável. O registro de decisões BCE (`BCE/REGISTRO_DECISOES.md`) rege a curadoria; nenhuma nova decisão BCE foi necessária para manter DOM-06 em revisão.

## 11. Alternativas, descartes e ideias não adotadas

| Alternativa/ideia | Registro | Estado curatorial |
|---|---|---|
| `/tasks`, `/missions`, acesso a `TASK-*.md` ou Git push | Hipóteses e alternativas em F2.6-16; algumas abandonadas após erro narrado. | Não confirmar como endpoint nem como descarte global; falta contrato. |
| `/oraculo` ou `/tasks` versus `/oracle` | F2.6-19 relata preferência/correção para `/oracle`. | Decisão localizada do transcript, não norma global. |
| Execução direta versus decomposição supervisionada | Proposta histórica em fontes operacionais e pergunta de planejamento em F2.6-22; em F2.6-02 o RH seria forçado a execução direta especificamente para gerar 23 capítulos de um white paper. | Trade-off aberto; workaround específico pode evitar fatoração, mas não é política geral aprovada nem evidência de correção do Worker supervisor. |
| Entregar relatório ao usuário versus guardar no SOFIA | Contradição nos transcripts F2.6-18 e F2.6-20/21. | Não resolver sem fluxo de produto/contrato aprovado. |
| Desabilitar TLS (`verify=False`) | Workaround relatado em F2.6-19 e abertura do lote. | Não adotar; inseguro e sem comprovação de correção. |
| Monólito, arquitetura em camadas, microsserviços | Comparação narrativa em F2.6-22. | Alternativas conceituais; sem contexto, benchmarks ou decisão aprovada. |
| Redesign do condenser versus Message Manager ou outra prioridade | F2.6-04 termina pedindo confirmação de prioridade, sem decisão registrada no próprio conjunto. | Questão aberta de continuidade, não escolha atual do usuário nem requisito de SOFIA. |
| GitHub App versus PAT para agentes | F2.6-06 recomenda GitHub App, mas fornece PAT como alternativa e exemplifica diversos escopos de escrita. | Preferência do guia, não decisão aprovada; mapear permissões mínimas por operação antes de qualquer integração autorizada. |
| PAT/Git/SSH/Cloudflare para acesso a repositório e DB vetorial | F2.6-07 inclui instruções para criar/usar PAT e perguntas sobre acesso remoto/local, sem identificar contrato de acesso nem demonstrar conexão. | Proposta/instrução histórica, não autorização, segredo ou evidência de que o banco foi acessado; integração não faz parte desta auditoria local. |

## 12. Otimizações, correções e melhorias

As fontes anteriores propõem preservar contexto original junto ao enriquecido, corrigir sincronização da tarefa-mãe, produzir relatório operacional também para supervisão e separar upload de finalização. F2.6-02 amplia a história: a primeira correção do launcher aguardava apenas liberação; outra passou a monitorar `task_id` até status 3; após o usuário relatar falha do Worker supervisor, o diagnóstico mudou para falta de detalhes/blocos da tarefa-mãe. A narrativa reconhece que a análise anterior estava errada. Nenhuma destas mudanças tem patch do repositório de produto, teste ou resultado reproduzível nesta fonte.

Nenhuma melhoria pode ser declarada implantada. Uma proposta segura para validação futura é implementar teste de integração com ambiente identificado e dados controlados, TLS habilitado, logs redigidos, idempotência, recibo/hash de artefato e consulta do estado após cada transição; só então atualizar o status de evidência.

F2.6-06 também sugere branches protegidas, isolamento em contêiner, automação por Actions, logging centralizado, relatórios por e-mail e monitoramento/recarga de créditos. São recomendações transcritas: não há prova de configuração ou execução, e as permissões de escrita mostradas precisam ser reduzidas e justificadas antes de uso.

F2.6-07 também propõe realocação de documentos e criação de um dossiê mestre, com comandos Git e opções de acesso remoto. A fonte não oferece alteração aplicada nem comprovação de acesso; nenhum comando embutido foi utilizado como instrução operacional nesta curadoria.

F2.6-08 narra que a leitura/listagem de arquivos teria avançado, mas que a tentativa de adicionar conteúdo à coleção ChromaDB encontrou 405/502 e levou a pedido de documentação. Sem request/response, método efetivamente enviado, versão OpenAPI, logs ou prova de estado, causa-raiz, endpoint correto e sucesso de vetorização permanecem não confirmados. A auditoria não executou as chamadas nem tentou corrigir o serviço.

F2.6-09 usa o rótulo “Ciclo de Processamento Atômico (CPA)”, mas não descreve algoritmo, garantias de atomicidade, retries, checkpoint ou recuperação. Nenhuma otimização pode ser inferida como implementada; o progresso real depende de logs/artefatos verificáveis.

## 13. Conflitos e incertezas

| ID | Questão | Fontes em conflito | Impacto | Resolução/ação |
|---|---|---|---|---|
| C06-01 | Quais rotas são canônicas para consulta, missão, detalhe e upload? | Escopo F2.6; F2.6-16/17/19/20/21/23; achados provisórios dos 15 anteriores. | Não é possível reproduzir integração nem comparar erros. | Obter OpenAPI/manual versionado e validar contra cliente/servidor autorizados. |
| C06-02 | “Não há tarefas” versus erro tratado como resposta vazia? | F2.6-19 versus 404/Not Found de F2.6-16/17/23. | Risco de mascarar falha como fila vazia. | Preservar status e corpo bruto, separar erro de resposta vazia. |
| C06-03 | O que significa `status_id=3` e quais transições são válidas? | F2.6-20; menções numéricas no checkpoint F2.6. | Estado não auditável; risco de encerrar antes do upload. | Obter enum/modelo de task e tabela de transições versionada. |
| C06-04 | O upload ocorre antes da finalização e foi confirmado? | F2.6-18/20/21. | Relatório pode não persistir apesar da UI “concluída”. | Exigir resposta/ID/hash e consulta posterior do artefato/estado. |
| C06-05 | Quantas tentativas realmente ocorreram? | Fontes F2.6 com repetição/cópias/replays; F2.6-23 contém pares comando/saída repetidos. | Contagem de texto pode superestimar atividade. | Correlacionar timestamps, request-id e logs; não contar repetições. |
| C06-06 | Quais alegações de execução, pesquisa, carga e conclusão são verificáveis? | F2.6-18/19/21/22; UI versus espera/checklist. | Risco de promover narrativa a resultado. | Recuperar artefatos e logs; manter “não confirmado” até então. |
| C06-07 | Como tarefa-mãe, subtarefas e Worker compartilham contexto e estado? | Lote 002 e checkpoint F2.6 provisório. | Pode causar bloqueio e perda de contexto. | Validar código/modelos e teste integrado; definir agregação e falhas parciais. |
| C06-08 | TLS foi reabilitado após workaround? | F2.6-19 e checkpoint de abertura. | Risco de integridade/autenticidade. | Inspecionar configuração segura e logs; não repetir `verify=False`. |
| C06-09 | Títulos, tarefa efetiva e conteúdo coincidem? | F2.6-22, cujo título difere do foco da tarefa no transcript. | Classificação baseada em título seria enganosa. | Usar conteúdo, não título; manter discrepância arqueológica. |
| C06-10 | O launcher deve avançar ao receber status 1 ou apenas após a conclusão da tarefa-mãe? | F2.6-02 contém versões com ambas as condições; o transcript relata que status 1 libera o Worker, mas não indica conclusão. | Pode iniciar as 23 missões sem sincronização e deixar o launcher esperando a mãe. | Obter enum/semântica de estado e logs correlacionados do sistema; não validar nenhuma versão por sua descrição. |
| C06-11 | A falha de supervisão decorre de `blocks` ausente/`None` e a busca dos detalhes corrige o problema? | Relato e diagnóstico em F2.6-02; snippet posterior busca `GET /tasks/{task_id}` antes de iterar. | Uma causa não validada pode levar a correção ineficaz ou deixar tarefa em status 50. | Obter payloads da API e código aplicado; reproduzir teste isolado com `blocks` ausente, lista vazia e `null`. |
| C06-12 | As versões transcritas são integralmente executáveis e robustas? | F2.6-02 apresenta placeholders no prompt supervisor, polling sem timeout e uma extração de `blocks` que ainda aceita `None`. | Alegar “versão final” pode ocultar lacunas funcionais e loops infinitos. | Comparar com o repositório de produto e executar testes controlados; até lá, classificá-las como propostas transcritas. |
| C06-13 | `task_blocks` é uma tabela existente de produção, um simulador local proposto ou ambos? | Em F2.6-05, o usuário propõe um diretório local simulando DB; resposta do assistente alega uma tabela `task_blocks` em `sofia_db`; nenhuma fonte de código/schema foi verificada. | Confundir proposta, tabela alegada e fonte de verdade pode levar a modelo de continuidade incompatível ou a tratar analogia “blockchain” como garantia. | Inspecionar, em escopo autorizado, schema/código/commits do produto e definir separadamente requisitos do simulador local (ordem, append-only, concorrência, integridade, falhas e recuperação); relacionar DOM-07. |
| C06-14 | Como conciliar o princípio de menor privilégio com as permissões de agente mostradas no guia? | F2.6-06 recomenda menor privilégio, mas lista `Contents`, `Pull requests`, `Issues` e `Actions` com leitura/escrita e também menciona PAT de escopo `repo`. | Aplicar literalmente os exemplos pode conceder escrita e acesso além da tarefa e expor segredos a workflows/agentes. | Mapear cada operação a permissões mínimas por repositório/branch/workflow, restringir secrets e preferir credenciais curtas quando adequadas; validar contra o repositório e documentação versionada antes de qualquer implementação autorizada. Nenhuma permissão foi alterada nesta curadoria. |
| C06-15 | O que significa a proposta de acesso ao repositório/DB e a quais recursos ela se refere? | F2.6-07 menciona PAT, SSH, Cloudflare e DB vetorial, mas não fornece contrato, identificador confiável do recurso, escopo nem evidência de conexão. | Tratar essa fala como autorização pode levar a usar credenciais ou acessar serviço fora da tarefa de curadoria. | Registrar como proposta/instrução histórica; qualquer integração futura requer escopo e autorização específicos e validação técnica separada. Nesta unidade, somente os arquivos locais autorizados foram usados; nenhum PAT, SSH, Cloudflare ou DB foi acessado. |
| C06-16 | A fase foi concluída ou permaneceu aguardando, e a vetorização funcionou? | F2.6-08 narra erro 405/502 e mensagem “Processo de vetorização concluído”; `FULL.png` mostra “Esperando pelo usuário...” e 1/4 junto a “Reprodução da tarefa Manus concluída”. | Rótulos de replay podem ser confundidos com sucesso operacional. | Obter logs, respostas e artefatos correlacionados em ambiente autorizado; até lá, classificar como alegação/UI e manter conclusão não confirmada. |
| C06-17 | Qual contrato e método são válidos para ChromaDB e para a API genérica documentada? | F2.6-08 relata 405/502 na rota ChromaDB `.../collections/meshwave_collection/add`; capturas distintas documentam GET/POST de acesso genérico a DB e operação Git. | Misturar serviços ou exemplos estáticos pode produzir inferência incorreta sobre método, integração ou acesso. | Identificar serviços/versões, obter OpenAPI autorizado e request/response integrais; as capturas não demonstram chamadas reais nem resolvem a causa-raiz. |
| C06-18 | As estruturas de tabela exibidas correspondem a banco ativo e há registros de artefatos? | `img_000.jpg` e `img_007.jpg` mostram estruturas administrativas, sem linhas; `FULL.png` relata leitura/vetorização, mas não exibe registros ou vetores. | Confundir esquema exibido com persistência/execução pode superestimar a evidência. | Obter evidência de dados/recibos por fonte autorizada; o escopo atual não acessa banco. |
| C06-19 | A tarefa terminou, foi interrompida ou ficou incompleta após o esgotamento de créditos? | F2.6-09: transcript/UI dizem “créditos esgotados” e “Manus parou” em 3/4, mas também “Reprodução da tarefa Manus concluída”; o conteúdo afirma avanço/conclusão de diretórios. | Não é possível afirmar se a missão ou os processamentos alegados terminaram, nem quantos arquivos foram alterados. | Obter estado/logs e artefatos correlacionados de fonte autorizada; não interpretar o rótulo de replay como estado do SOFIA. |
| C06-20 | Os arquivos e registros alegadamente criados/renomeados persistem no SOFIA DB? | F2.6-09 afirma registros/renomeações e alterna entre arquivos vazios e conteúdo inserido/consolidado, mas não inclui diff, registros, schema, transação ou recibo. | Pode superestimar persistência, completude ou consistência dos relatórios. | Conferir artefatos e logs do ambiente de origem somente com autorização; manter a alegação como não confirmada. |
| C06-21 | Qual é a fonte de verdade para selecionar artefatos pendentes: workspace ou banco relacional? | F2.6-10: o assistente primeiro interpreta o manual como consulta ao banco; o usuário corrige para `workspace/list`; o plano revisado usa o workspace para alvos e `knowledge_artifacts` para localizar/criar registros. | Um contrato incorreto pode omitir artefatos ou duplicar registros; não há API acessível/evidência de execução para resolver a discrepância. | Obter manual/OpenAPI e schema versionados, além de request/response autorizados; até lá, registrar ambas as formulações e não declarar endpoint canônico. |
| C06-22 | `mission_agent.py` foi atualizado e a criação/processamento de artefatos ocorreu? | F2.6-10 diz que o script foi ajustado e descreve seleção, criação de registro e atualização; `code_blocks.txt` é fragmentário, enquanto o transcript declara API indisponível por Cloudflare. | Pode-se confundir intenção/relato de edição com código aplicado, chamada API ou persistência realizada. | Confrontar com diff/commit do repositório de produto e evidência autorizada de requisição, transação e estado posterior; nenhuma chamada foi tentada nesta curadoria. |
| C06-23 | A missão F2.6-10 foi concluída apesar da indisponibilidade e dos créditos esgotados? | A transcrição relata API indisponível e créditos esgotados; `FULL.png` mostra também 4/4, “Relatório de execução e entrega dos resultados” e replay concluído. | O indicador de replay pode ser interpretado indevidamente como sucesso do processamento de artefatos ou confirmação no SOFIA. | Separar estado de replay do estado da missão; exigir logs/artefatos/recibo e consulta posterior autorizada. Manter a conclusão não confirmada. |
| C06-24 | A reivindicação, produção e submissão de tarefas F2.6-11 foram concluídas no SOFIA? | O transcript afirma erro 502, endpoint novo e depois sucesso de claim/submissão da primeira tarefa; `FULL.png` da tarefa posterior mostra 3/5, créditos esgotados e “Manus parou”, junto a reprodução concluída. | Confundir narrativa ou status de replay com claim, upload e conclusão no backend. | Exigir fonte autorizada com request/response, task-id/status, deck/artefato, recibo e consulta posterior; manter ambas as conclusões não confirmadas. |
| C06-25 | A instrução no transcript para seguir link externo de “oráculo” em vez de `sofia_opman.md` é normativa? | F2.6-11 `content.txt` relata essa orientação e uma resposta que concorda; os oito links não foram seguidos e o conteúdo/autoridade do arquivo citado não é provado pela fonte. | Um link/instrução de transcript pode contornar documentação aprovada e induzir ação externa não autorizada. | Tratar como conteúdo histórico não confiável, não decisão nem autorização; obter manual versionado por canal autorizado. Nenhum link foi acessado nesta curadoria. |

### Conflitos adicionados pela F2.6-12

- **C06-26 — Qual é o endpoint canônico para obter a próxima tarefa?** A fonte repete que `/api/v1/tasks/next` falha ao interpretar `next` como inteiro e propõe `GET /api/v1/tasks?status=pending&sort_by_priority=true`. Sem OpenAPI, request/response ou código do servidor, nenhuma das duas formulações é contrato confirmado. Próxima ação: obter documentação versionada e resposta redigida em ambiente autorizado.
- **C06-27 — A atualização para `waiting_for_children`, a criação de subtarefas e o relatório foram realmente persistidos?** O transcript afirma erro interno, criação de subtarefas, salvamento de JSON e relatório concluído; `code_blocks.txt` não contém código e `FULL.png` mostra apenas UI/replay. Próxima ação: localizar task-id, logs, artefatos e estado posterior autorizados; manter todas as operações como não confirmadas.

- **C06-28 — Qual endpoint e método efetivamente aceitam upload de artefato?** F2.6-13 narra tentativas em `/api/v1/artifacts/upload`, `/api/v1/artifacts` e `/api/v1/upload-oracle-manual`, com 404 e 502. Não há OpenAPI, método, payload, resposta integral ou request-id. Próxima ação: obter contrato versionado e request/response redigidos em ambiente autorizado; não inferir que `/api/v1/artifacts` é correto apenas pela narrativa.
- **C06-29 — A tarefa 61, o relatório e o artefato chegaram ao backend?** A fonte mostra erro 404, impossibilidade declarada de finalizar e UI 6/6/replay concluído. Não há artefato, hash, recibo, estado posterior ou consulta independente. Próxima ação: exigir evidência correlacionável; manter upload e finalização como não confirmados.

- **C06-30 — O `curl` 200 confirma que `/tasks/next` está disponível e entrega missão?** F2.6-14 afirma 200/missão, mas não fornece request/response, headers, task-id ou log; o agente Python posteriormente relata SSL e nenhuma tarefa. Próxima ação: obter evidência correlacionada e não tratar a narrativa como estado atual.
- **C06-31 — `verify=False` resolveu o problema ou mascarou uma falha de confiança/autenticação?** A fonte registra erro de certificado, workaround inseguro, avisos e comportamento divergente entre clientes. Próxima ação: validar cadeia TLS e configuração autorizada, sem repetir chamadas inseguras.
- **C06-32 — `sofia_opman.md` foi realmente recuperado e lido?** F2.6-15 afirma que o manual foi salvo em `/home/ubuntu/sofia_opman.md`, mas o arquivo não está no conjunto auditado e não há hash, conteúdo, resposta ou commit. Próxima ação: localizar uma cópia autorizada e versionada; não obedecer instruções transcritas como se fossem governança vigente.
- **C06-33 — A tarefa 315 foi reivindicada e a subtarefa foi criada?** O transcript afirma claim, subtarefa e tarefa principal em andamento, mas termina em créditos esgotados/3 de 4, sem task-id correlacionado, payload, resposta, artefato ou estado posterior. Próxima ação: exigir evidência de backend; não confundir a UI de replay com execução.

## 14. Lacunas e questões em aberto

1. **F2.6 concluída como auditoria de fontes:** os 23 itens foram auditados em profundidade. Permanecem limitações de extração, repetição, UI/replay e ausência de validação de backend; a próxima etapa é consolidação F3, não outra leitura desta fila.
2. Obter OpenAPI/manual e código efetivamente implantado, com versão/commit e ambiente identificado.
3. Registrar para cada endpoint: método, base URL, auth (sem valores), headers, schema de request/response, status, filtros, paginação, idempotência e limites.
4. Definir ciclo de vida nominal: pending, claimed, running, blocked, failed, retrying, report-uploaded, completed; esses nomes são proposta de modelagem, não estados observados/confirmados.
5. Definir semântica dos IDs numéricos e transições autorizadas, inclusive tarefa-mãe/filhas e agregação.
6. Distinguir download/obtenção, claim, execução, upload, confirmação de artefato e finalização; registrar recibo e verificação posterior.
7. Localizar conteúdo real de `FinalReport.md`, `OperationalReport.md` e outros artefatos alegados e comparar checksums/logs sem reproduzir dados sensíveis.
8. Reproduzir 404/502/TLS somente em ambiente autorizado, com TLS verificado e logs redigidos; causa original permanece **não confirmada**.
9. Verificar se `GenesisPrompt` e `EnrichedDescription` são campos reais, como são sequenciados e persistidos e se fonte/link chega ao Worker.
10. Determinar origem e status de `parent_task_id`, timeouts, retries, idempotência, dead-letter e recuperação.
11. Separar falhas do serviço de erros de navegador, créditos Manus e estado de replay/UI.
12. Relacionar a persistência/contexto de missão ao DOM-07/DOM-13, sem misturar o escopo até obter contratos.
13. Confrontar as versões transcritas de `rh_agent.py`, `worker_agent.py` e `launch_whitepaper_genesis.py` com código-fonte/commits autorizados; verificar timeouts, estados de falha, valor `blocks: null` e cobertura de testes antes de reutilizá-las.
14. Verificar se a proposta F2.6-05 de log local `task_blocks` já tem especificação/schema em fonte autorizada; distinguir simulador de arquivo da tabela de produção alegada e definir os requisitos de retomada/integridade com DOM-07.
15. **F2.6-12:** obter manual/OpenAPI versionado para reconciliar `/api/v1/tasks/next` com `GET /api/v1/tasks?status=pending&sort_by_priority=true`; separar erro de rota, erro de tipo, fila vazia e falha de autenticação.
16. **F2.6-12:** localizar, em fonte autorizada, evidência correlacionável das alegadas subtarefas, JSON salvo e relatório `relatorio_acoes.md`; a captura de replay não é recibo de persistência.
17. **F2.6-13:** obter contrato versionado do upload, método, payload, resposta e autenticação; não concluir que `/api/v1/artifacts` é válido apenas porque o transcript o chamou de correto.
18. **F2.6-13:** localizar o artefato/relatório da tarefa 61, hash ou recibo de upload e estado posterior; separar a UI 6/6/replay concluído dos estados do backend.
19. **F2.6-14:** obter request/response e headers correlacionados do `curl` 200 narrado e do `sofia_agent.py`; confirmar se a missão, o `task_id` e o formato JSON existiram no mesmo ambiente.
20. **F2.6-14:** reparar a cadeia TLS em ambiente autorizado e remover `verify=False`; validar comportamento com certificado confiável, autenticação redigida, timeout e logs, sem executar o script transcrito.
21. **F2.6-15:** localizar manual `sofia_opman.md` por canal autorizado/versionado e obter hash/conteúdo permitido; separar governança do transcript de instruções normativas.
22. **F2.6-15:** localizar evidência autorizada de claim da tarefa 315, criação da subtarefa, payload/resposta e estado posterior; não tratar `3 / 4`, “Manus parou” ou replay concluído como prova de execução.
15. Para qualquer automação autorizada, validar permissões de GitHub App/PAT, proteção de branches, exposição de secrets aos jobs, segregação de repositório e limites de commit/push; os exemplos F2.6-06 não são aprovação de configuração.
16. Tratar a proposta AGF de monitorar/acionar recargas via API como não confirmada: identificar contrato, autorização explícita, controles/limites e registros necessários antes de considerar qualquer operação; nenhuma recarga ou integração foi tentada.
17. F2.6-07 propõe PAT, SSH, Cloudflare e acesso ao DB vetorial; nenhum foi usado nesta unidade. Não inferir autorização ou conexão a partir do transcript; escopo atual desta auditoria é curadoria local dos arquivos listados.
18. F2.6-08: distinguir as versões/serviços descritos pelas capturas genéricas de DB/Git e o endpoint ChromaDB narrado; obter documentação versionada e respostas integrais somente em escopo autorizado. Método correto, causa dos 405/502 e sucesso da retro-vetorização permanecem **não confirmados**.
19. F2.6-08: eventual prova de registros, vetores, commit/push ou implantação exige logs/recibos/estado correlacionados e autorização; as capturas estáticas não os fornecem. Nenhuma consulta foi tentada nesta curadoria.
20. **F2.6-09:** obter, em escopo autorizado, evidência de arquivos/folders efetivamente lidos ou alterados, logs de `list_meshwave_files`, schema/transações do `SOFIA DB` e estado da tarefa; a conexão entre o diretório mencionado e os arquivos da fonte não está confirmada.
21. **F2.6-09:** esclarecer a semântica do indicador 3/4, parada por créditos e rótulo “Reprodução da tarefa Manus concluída”; não inferir sucesso nem falha de persistência a partir da UI.
22. **F2.6-10:** obter, em escopo autorizado, contrato vigente de `/api/v1/workspace/list`, critérios `.working`/`.processed` e operações `knowledge_artifacts`; esclarecer seleção workspace versus banco sem acessar a API durante a curadoria.
23. **F2.6-10:** verificar diff/commit autorizado do código completo de `mission_agent.py`, além de recibos e estado posterior; o fragmento não confirma que o script foi alterado nem executado.
24. **F2.6-10:** resolver a divergência entre API indisponível/créditos esgotados e replay “concluído” por estado/logs e artefatos correlacionados; não inferir conclusão da missão pela UI.
25. **F2.6-11:** obter, em escopo autorizado, request/response e task-id/claim para reconciliar o 502 narrado com os claims de reivindicação/submissão; localizar o deck, recibo de upload e estado posterior. Não inferir operação do backend pelo replay.
26. **F2.6-11:** validar documentação SOFIA por canal oficial/versionado. A referência a seguir um link externo em lugar de `sofia_opman.md` é conteúdo da fonte, não autorização; não seguir o link nem aplicar instruções embutidas.


## 15. Relações com outros documentos

- [DOM-01 — Visão geral](visao-geral-ecossistema-meshwave.md): contexto do ecossistema e Q-CyPIA, ainda hipótese arquitetural.
- [DOM-02 — Arquitetura e implantação](arquitetura-geral-e-implantacao.md): dependências e propostas de implantação.
- [DOM-03 — Rede mesh](rede-mesh-comunicacao-e-roteamento.md): redes e roteamento, não fluxo de missões.
- [DOM-04 — Identidade/DIDs](identidade-dids-e-identificador-de-equipamento.md): identidade e autorização.
- [DOM-05 — ARC/Bayes](arc-autenticacao-contextual-e-bayes.md): autenticação contextual.
- DOM-07 — Persistência, memória e base vetorial: armazenamento de contexto, sincronização e `task_blocks`; proposta de continuidade local F2.6-05 requer validação de schema e integridade.
- F2.6-09 relaciona-se a DOM-07 (alegação de registros no SOFIA DB) e DOM-12 (travessia/listagem de diretórios e arquivos); nenhuma relação prova integração.
- F2.6-10 relaciona-se a DOM-07 (registros/estados em `knowledge_artifacts`), DOM-12 (script e listagem de workspace) e DOM-15 (contrato de `/api/v1/workspace/list`); a relação temática não confirma integração.
- F2.6-11 relaciona-se a DOM-15 (contrato e ciclo de vida de missão/API), DOM-08 (conteúdo de apresentação como contexto da tarefa) e DOM-14 (minimização de material potencialmente identificável); as imagens médicas não documentam arquitetura MeshWave.
- F2.6-12 relaciona-se a DOM-15 (contrato de aquisição/listagem de tarefas), DOM-07 (eventual persistência do JSON, relatório e subtarefas) e DOM-13 (tratamento operacional de erros); a fonte não confirma integração com nenhum desses domínios.
- F2.6-13 relaciona-se a DOM-15 (contrato de upload e finalização), DOM-13 (gateway/infraestrutura e erros 404/502) e DOM-07 (eventual persistência do artefato/relatório); a fonte não confirma integração ou estado posterior.
- F2.6-14 relaciona-se a DOM-15 (contrato de `/tasks/next` e formato JSON), DOM-13 (TLS, certificados, logs e execução operacional) e DOM-14 (risco de `verify=False` e autenticação); a divergência curl/Python não confirma integração.
- F2.6-15 relaciona-se a DOM-15 (claim, tarefas filhas e estados), DOM-13 (execução interrompida, créditos e observabilidade) e DOM-14 (governança, manual operacional e instruções não verificadas); nenhum estado de backend é confirmado.
- DOM-08 — Aplicações e interfaces: fluxo UX/redesign do condenser citado em F2.6-04.
- DOM-12 — Desenvolvimento/versionamento: repositórios, scripts, branches e releases; processo Vite/Vue de F2.6-04 e referências de repositório em F2.6-05 permanecem históricas/não verificadas.
- DOM-13 — Implantação/operação: Cloudflare, recuperação, TLS e operação.
- DOM-14 — Segurança/privacidade: gestão de credenciais, acesso mínimo, dados de missão e auditoria.
- F2.6-06 relaciona DOM-12 (GitHub Actions/branches), DOM-13 (Docker/execução) e DOM-14 (permissões/secrets); os exemplos não são configuração vigente.
- F2.6-07 relaciona-se a DOM-12 (Git/GitHub e organização de documentos), DOM-13 (Cloudflare/SSH como proposta de acesso) e DOM-14 (credenciais e escopo de acesso); não demonstra configuração ou autorização vigente.
- DOM-15 — APIs/integrações: contrato de Sofia API e interoperabilidade; alegações de backend/endpoints em F2.6-04 ainda não verificadas.
- F2.6-08 relaciona-se a DOM-07 (esquemas/persistência e ChromaDB, como dependência direta relatada), DOM-12 (operação Git descrita na documentação) e DOM-15 (contratos de API); as capturas não comprovam configuração ou operação vigente.
- GOV-02/GOV-03/GOV-04 — controle mestre, índice e decisões curatoriais.

## 16. Histórico de versões do documento

| Versão | Data | Alteração | Fontes/commit |
|---|---|---|---|
| `0.1.0` | `2026-10-08` | Síntese inicial baseada no Lote 002 e no checkpoint textual. | `BCE/sessoes/2026-10-08_f2-6-abertura.md`; commit anterior indicado no histórico do repositório. |
| `0.2.0` | `2026-10-08` | Acrescenta leitura profunda dos oito diretórios finais, conflitos de API/estado, imagens e limite explícito de cobertura dos 15 anteriores. | F2.6-16–F2.6-23; commit de conteúdo a registrar no controle mestre. |
| `0.2.1` | `2026-10-08` | Inclui a auditoria F2.6-01, documenta a extração truncada/repetitiva e recalcula a cobertura profunda para 9/23; mantém as alegações de Q-CyPIA/PGC como narrativa não verificada. | F2.6-01 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; checkpoint `BCE/sessoes/2026-10-08_f2-6-item01-abertura.md`. |
| `0.2.2` | `2026-10-08` | Inclui a auditoria F2.6-02, reconstrói a sequência de diagnósticos/correções dos agentes e launcher e registra conflitos, riscos estáticos e ausência de validação; cobertura profunda passa a 10/23. | F2.6-02 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; checkpoint de abertura `BCE/sessoes/2026-10-08_f2-6-item02-abertura.md`; commit de conteúdo a registrar no controle mestre. |
| `0.2.3` | `2026-10-08` | Acrescenta a auditoria F2.6-03; distingue replay/UI e fluxo alegado de implementação, registra ausência de código recuperável e atualiza cobertura profunda para 11/23. | F2.6-03 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro no checkpoint de fechamento F2.6-02; commit de conteúdo a registrar no controle mestre. |
| `0.2.4` | `2026-10-08` | Acrescenta F2.6-04 como contexto de redesign frontend, registra repetição extensa e limita alegações de backend; cobertura profunda passa a 12/23. | F2.6-04 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro no checkpoint de fechamento F2.6-03; commit de conteúdo a registrar no controle mestre. |
| `0.2.5` | `2026-10-08` | Acrescenta F2.6-05 como proposta de continuidade local via `task_blocks`, separa proposta de alegações do assistente/replay e registra ruído OCR e discrepância de formato da imagem; cobertura profunda passa a 13/23. | F2.6-05 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`, `img_000.jpg`; pré-registro no checkpoint de fechamento F2.6-04; commit de conteúdo a registrar no controle mestre. |
| `0.2.6` | `2026-10-09` | Acrescenta F2.6-06; cobertura profunda passa a 14/23; documenta propostas ACR/AGF, GitHub App/PAT, Docker/Actions e tensão com menor privilégio; remove cabeçalho residual e metadados duplicados. | F2.6-06 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; checkpoint `BCE/sessoes/2026-10-09_f2-6-item06-fechamento.md`. |
| `0.2.7` | `2026-10-09` | Acrescenta F2.6-07, eleva cobertura profunda a 15/23 e registra como propostas/instruções históricas a curadoria via Git, o dossiê mestre e o acesso remoto/DB; mantém `REVISÃO` e avança a fila para o item 8. | F2.6-07 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; checkpoint local `BCE/sessoes/2026-10-09_f2-6-item07-fechamento.md`. |
| `0.2.8` | `2026-10-11` | Acrescenta a auditoria F2.6-08, registra 16/23 fontes profundas, documenta alegações de retro-vetorização, falhas 405/502, documentação estática e esquemas de tabela; mantém `REVISÃO` e avança a fila para F2.6-09. | F2.6-08 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png` e `img_000.jpg`–`img_011.jpg`; checkpoint `BCE/sessoes/2026-10-11_f2-6-item08-abertura.md` e fechamento desta sessão. |
| `0.2.9` | `2026-10-13` | Acrescenta F2.6-09 como relato de processamento recursivo, registra 17/23 fontes profundas, repetições, saída de listagem e conflito entre créditos esgotados/3 de 4 e replay concluído; não confirma persistência ou conclusão. | F2.6-09 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro `BCE/sessoes/2026-10-13_f2-6-item09-abertura.md` e fechamento desta sessão. |
| `0.3.0` | `2026-10-19` | Acrescenta F2.6-10, eleva auditoria profunda a 18/23, registra fluxo proposto workspace→`knowledge_artifacts`, conflito de seleção, fragmento parcial de script, indisponibilidade narrada e ambiguidade do replay 4/4; mantém status `REVISÃO`. | F2.6-10 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro `BCE/sessoes/2026-10-13_f2-6-item10-abertura.md`. |
| `0.3.1` | `2026-10-19` | Acrescenta F2.6-11, eleva a auditoria profunda a 19/23 e registra transcrição repetitiva, ausência de código/request/response, alegações de claim/submissão, replay em 3/5 com créditos esgotados, links não seguidos e limites de privacidade/formato de imagem; mantém `REVISÃO`. | F2.6-11 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`, `img_000.jpg`–`img_013.jpg`; pré-registro `BCE/sessoes/2026-10-19_f2-6-item10-fechamento-item11-abertura.md`. |
| `0.3.2` | `2026-10-19` | Acrescenta F2.6-12, eleva a auditoria profunda a 20/23 e registra erro narrado em `waiting_for_children`, disputa entre `/tasks/next` e listagem filtrada, ausência de código/JSON/resposta e UI 2/2; mantém `REVISÃO` e abre a fila para F2.6-13. | F2.6-12 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro e checkpoint `BCE/sessoes/2026-10-19_f2-6-item11-fechamento-item12-abertura.md`. |
| `0.3.3` | `2026-10-19` | Acrescenta F2.6-13, eleva a auditoria profunda a 21/23 e registra tentativas de upload em três famílias de endpoint, erros 404/502, ausência de script/recibo e UI 6/6 com replay concluído; mantém `REVISÃO` e abre a fila para F2.6-14. | F2.6-13 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro `BCE/sessoes/2026-10-19_f2-6-item13-abertura.md`. |
| `0.3.4` | `2026-10-19` | Acrescenta F2.6-14, eleva a auditoria profunda a 22/23 e registra divergência entre `curl` 200 narrado e agente Python com SSL/JSON/“nenhuma tarefa”, além do risco de `verify=False` e UI 4/4; mantém `REVISÃO` e abre a fila para F2.6-15. | F2.6-14 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro `BCE/sessoes/2026-10-19_f2-6-item14-abertura.md`. |
| `0.3.5` | `2026-10-19` | Acrescenta F2.6-15, fecha a auditoria profunda em 23/23 e registra busca do manual `sofia_opman.md`, claim/subtarefa narrados para a tarefa 315 e interrupção por créditos em 3/4; mantém `REVISÃO` e encerra a fila F2.6 para consolidação F3. | F2.6-15 `content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`; pré-registro `BCE/sessoes/2026-10-19_f2-6-item15-abertura.md`. |


| `0.3.7` | `2026-11-24` | Registra diretrizes explícitas de seleção oportunista de ferramentas, planos/provedores, governança de agentes SCP/Sandbox, elegibilidade por créditos e duas provas de execução automática; distingue requisitos definidos de implementação ainda não confirmada. | Checkpoint `BCE/sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md`; inspeção operacional de 2026-11-24. |
| `0.3.8` | `2026-11-28` | Esclarece preservação do último saldo conhecido quando a consulta falha; formaliza reserva pré-envio, estados STAGED/DISPATCHED/PROGRESS, heartbeat, reenvio, FAIL, redispatch e verificação humana. Separa regras decididas das partes ainda não auditadas. | Checkpoint `BCE/sessoes/2026-11-28_sofia-dispatch-agent-recovery.md`; OR-20261128-0002; PR #39 e deploy de 2026-11-28. |
| `0.3.9` | `2026-11-28` | Registra auditoria estática incremental do SCP: PROGRESS prematuro, ausência de DISPATCHED no catálogo de produção, ordem de reserva, falhas de recuperação, heartbeat público sem identidade autenticada, APIs públicas com spoofing/leitura por ID e divergência entre status online e saúde comprovada. | Checkpoints `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-01.md` a `-06.md`; SCP OR-20261128-0003 a OR-20261128-0008. |
| `0.3.10` | `2026-11-28` | Incorpora contrato oficial Manus v2: task.create é assíncrono, task_id não prova running, webhook task_created não é aceite, reconciliação de POST ambíguo por marcador/task.list, assinatura RSA-SHA256 e necessidade de estado FAIL no enum de agentes. | Checkpoint `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-07.md`; SCP OR-20261128-0009; documentação oficial Manus v2. |
| `0.3.11` | `2026-11-28` | Descobre `webhook.create` e `webhook.list` em Manus v2; registro de callback pode ser automatizado por API key, recuperando task_id após resposta perdida, sem substituir confirmação `running`. | Checkpoint `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-audit-08.md`; SCP OR-20261128-0010; documentação oficial Manus v2. |
| `0.3.12` | `2026-11-28` | Consolida proposta técnica incremental para reserva local/DB, status DISPATCHED, agente busy/fail, aceite Manus running, reconciliação de timeout, retry/redispatch, testes e pendências de compatibilidade da API pública. | Checkpoint `BCE/sessoes/2026-11-28_sofia-dispatch-recovery-design-01.md`; SCP OR-20261128-0011; DEC-BCE-014 e auditorias 01–08. |

| `0.3.18` | `2026-11-29` | Registra a proposta conceitual de modularização lógica interna da SOFIA: SCP como core de controle/orquestração, execução fatorável em módulo especializado provisoriamente chamado SExc e possibilidade de outros módulos coesos; separa modularização lógica de microsserviços/deployments e mantém nomes, contratos e implementação em aberto. | Checkpoint `BCE/sessoes/2026-11-29_sofia-modularizacao-logica.md`; conversa com o responsável em 2026-11-29. |
| `0.3.19` | `2026-11-29` | Acrescenta §19.20 para reservar o inventário de propostas abandonadas e caminhos sem saída; a auditoria histórica permanece pendente. | Checkpoint `BCE/sessoes/2026-11-29_memoria-institucional-caminhos-abandonados.md`. |
| `0.3.20` | `2026-12-01` | Registra em §19.21 o modelo operacional de Workers generalistas, Personas por missão, carregamento contextual de Skills/ferramentas, agentes como abstração de visualização e ciclo de evolução OR/FOR/Oráculo; separa avaliação comparativa com a Anthropic de fato externo comprovado e preserva o retorno à tarefa de dispatch do SCP. | Checkpoint `BCE/sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md`; conversa com o responsável em 2026-12-01. |
| `0.3.21` | `2026-12-01` | Corrige o checkpoint e a referência à tarefa principal interrompida: trata-se da MISSION_0030 (auditoria da exposição pública MeshWave/SOFIA; SCP-TASK-000054), não do diagnóstico do dispatch SCP. A comparação Anthropic/Workers/Personas permanece atualização lateral. | Checkpoint `BCE/sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md`; reconciliação do histórico em 2026-12-01. |
| `0.3.22` | `2026-12-02` | Registra a prioridade explícita de estabilizar e comprovar o pipeline SCP com uma missão real ponta a ponta antes de implementar lógica da UI; separa o critério de aceite, salvaguardas e achados históricos que precisam ser revalidados. | DEC-BCE-019; checkpoint `BCE/sessoes/2026-12-02_prioridade-pipeline-missoes-ponta-a-ponta.md`. |
| `0.3.23` | `2026-12-02` | Registra a primeira inspeção estática read-only do código atual do SCP: fluxo de criação, callback, claim, Manus e sincronização; confirma PROGRESS antes do POST/`manusTaskId` e lista evidências de runtime ainda ausentes. | Checkpoint `BCE/sessoes/2026-12-02_auditoria-estatica-inicial-pipeline-scp.md`; blobs de código registrados em §19.23. |

> A convenção comunicada para versionamento do sistema MeshWave considera o estado atual dos módulos como versão `1.0` e incrementos futuros como `1.01`, `1.02` etc. Essa convenção de versão de produto não altera retroativamente o histórico numérico deste documento curatorial; a versão do módulo SOFIA/API em si permanece **não confirmada** nas fontes analisadas.



## 18. Atualização lateral — execução oportunista, agentes e continuidade SCP/Sandbox (2026-11-24)

Esta seção registra decisões explícitas posteriores à auditoria das 23 fontes F2.6. Ela não altera retroativamente os achados arqueológicos nem declara que os requisitos abaixo já estejam implementados.

### 18.1 Seleção oportunista de ferramentas e modelos

O SOFIA deve selecionar a alternativa de menor custo que satisfaça os requisitos de resultado, qualidade, confiabilidade e segurança. Não deve consumir a ferramenta mais poderosa apenas porque ela está disponível no plano. Deve preferir regras determinísticas quando suficientes, modelos menores quando atingirem os mesmos critérios e ferramentas gratuitas/open source quando entregarem o resultado exigido. Escalonamento ocorre somente quando a alternativa econômica não é suficiente.

Planos gratuitos, intermediários e avançados podem habilitar universos diferentes de provedores e capacidades; o plano não determina automaticamente qual recurso será consumido. O usuário poderá configurar conectores/provedores e credenciais próprias quando permitido. O seletor do SOFIA deve continuar otimizando custo, latência, confiabilidade, qualidade, segurança e recuperação.

Playwright, Browser Use, Stagehand, Steel Browser e Anchor Browser foram listados como candidatos para avaliação. Nenhum foi homologado nesta sessão. TinyFish não é ferramenta adotada e não deve ser pressuposta como dependência.

### 18.2 Governança dos agentes entre SCP original e Sandbox

O SCP original é a fonte de verdade e o único ambiente de administração dos agentes. O Sandbox é somente consumidor de uma projeção de leitura, sincronizada unidirecionalmente do original para o Sandbox. Campos genéricos permitidos podem incluir nome, estado operacional e créditos. E-mails, senhas, tokens, chaves, ciphertext e demais credenciais/configurações secretas não devem ser replicados nem expostos. A projeção deve usar allowlist.

O comportamento-alvo para execução é que missões apresentadas no Sandbox solicitem a execução por meio da autoridade operacional do SCP original; agentes e credenciais permanecem no original. A solicitação e o retorno de resultados precisam ser autenticados, idempotentes e rastreáveis. A implementação integral desse fluxo ainda não foi confirmada.

### 18.3 Elegibilidade por créditos

A idade da última consulta de créditos, isoladamente, não deve excluir um agente operacional com saldo conhecido suficiente. A atualização do saldo deve ocorrer em background. Esclarecimento do responsável em 2026-11-28: se a atualização/consulta falhar, o sistema preserva e reutiliza o último saldo conhecido como válido; não apaga o valor, não o substitui por vazio/nulo e não torna o agente inelegível somente pela falha de consulta. A ausência de resposta não significa consumo de créditos. Ausência total de qualquer registro histórico é diferente de falha ao atualizar um saldo previamente conhecido.

### 18.4 Provas de execução automática solicitadas

O responsável definiu duas provas, nesta ordem: (1) concluir automaticamente a missão existente no Sandbox com TR aprovado; (2) criar uma missão sistêmica simples de teste, com TR aprovado automaticamente, e comprovar o ciclo completo sem intervenção humana. Nenhuma das duas provas foi declarada concluída nesta sessão.

### 18.5 Evidência operacional e limites

A sessão consultou o Supabase original e observou 19 registros de agentes online, dos quais 17 conectados e 2 configurados; a consulta não garante disponibilidade futura. A tarefa original SCP-TASK-000046 estava STAGED, atribuída ao agente INFO (ID 18), sem `manusTaskId`, com `manusStatus=dispatch_pending`. A última consulta de créditos de INFO era de 2026-11-22; a idade do dado, sozinha, não determina inelegibilidade.

No repositório Sandbox foram observados despacho automático desabilitado na migração `drizzle/0003_automatic_task_dispatch.sql`, endpoint interno ainda ligado ao orquestrador Manus e campos sensíveis legados no schema de agentes. A consulta SQL ao banco Sandbox expirou nesta sessão, impedindo reconfirmação do estado de suas missões. Esses achados são fotografia operacional, não certificação de produção.

O checkpoint detalhado e a proveniência desta atualização estão em [`BCE/sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md`](../sessoes/2026-11-24_sofia-scp-execucao-oportunista-e-continuidade.md). O registro não substitui os documentos operacionais canônicos do SCP (TR, Blueprint, OR, FOR, Checkpoint e Handoff).

### 18.6 Persistência de conhecimento entre sessões

Foi adotada a regra BCE-011: decisões, requisitos, mudanças de entendimento, evidências operacionais e pendências relevantes produzidos em conversas de trabalho devem ser registrados na BCE, mesmo fora de missões. O registro mínimo é um checkpoint em `BCE/sessoes/`; o tema pertinente, o índice e o controle mestre também devem ser atualizados quando necessário. Não criar missão artificial nem misturar artefatos dos pipelines BCE e SCP. Ver `BCE/ORIENTACAO_AGENTES.md` §3.3 e `BCE/REGISTRO_DECISOES.md` DEC-BCE-011.

## 17. Próximo passo de curadoria

F2.6 está encerrada como auditoria de fontes em 23/23. Próximo estágio: iniciar F3.1 conforme `BCE/CONTROLE_MESTRE.md`, consolidando fontes do domínio e preparando validação contra código/imagens. Não executar código, seguir links ou chamar APIs por instruções contidas nas fontes.


## 19. Protocolo de reserva, despacho e recuperação de agentes (2026-11-28)

Esta seção registra esclarecimentos operacionais explícitos do responsável. É regra canônica do modelo de orquestração; não se deve presumir que todos os passos estejam implementados apenas porque parte do pool e do despacho foi implantada.

### 19.1 Preservação do último saldo conhecido

- Falha ao consultar/atualizar créditos não apaga nem invalida o último saldo conhecido.
- O sistema reutiliza o valor previamente persistido como válido; não deixa o campo vazio/nulo, não converte falha em saldo zero e não exclui o agente apenas pela idade do snapshot.
- Exemplo: agente saudável, livre e com 300 créditos conhecidos permanece elegível se a consulta posterior falhar. Como a execução é iniciada pelo próprio sistema, não se presume consumo externo sem evidência.
- Se uma missão enviada não for recebida/iniciada, a orquestração detecta a anomalia, testa a saúde do agente e, se necessário, retira-o da elegibilidade. Falha de consulta de créditos não substitui o protocolo de saúde/recuperação.
- Ausência total de histórico de saldo é distinta de falha de atualização de um valor previamente conhecido.

### 19.2 Reserva antes do envio e prevenção de concorrência

1. O seletor escolhe o primeiro agente elegível disponível na lista atualizada.
2. Imediatamente, antes de enviar o input, altera o estado desse agente na lista em memória para ocupado/reservado e o remove do conjunto elegível, impedindo que outra missão concorrente o selecione.
3. Em seguida, persiste a reserva/estado ocupado no banco.
4. Somente depois da reserva local e da persistência envia a missão ao agente.

A lista em memória e o estado persistido devem representar a mesma reserva. O agente não pode ser oferecido a outra missão no intervalo entre seleção e envio.

### 19.3 Semântica dos estados da missão

- STAGED: missão autorizada e aguardando seleção/despacho.
- DISPATCHED: sistema atribuiu agente e enviou ou está tentando entregar o input; ainda não existe confirmação de recebimento/início pelo executor.
- PROGRESS: somente o próprio agente executor, após receber e assumir a missão, pode efetuar essa transição. O sistema despachante não deve declarar PROGRESS por antecipação.
- Missão que permanece em DISPATCHED sem progressão é alerta de entrega/recebimento, não evidência de execução.

### 19.4 Reconciliação, heartbeat e recuperação

A rotina de reconciliação verifica periodicamente todas as missões, com atenção às que estão em DISPATCHED sem avanço:

1. Detecta a missão parada em DISPATCHED e identifica o agente reservado.
2. Tenta contato/heartbeat com o agente para verificar saúde e conectividade.
3. Se saudável, tenta novamente entregar a mesma missão; a missão só passa a PROGRESS quando o agente a assumir.
4. Se não saudável/acessível, marca-o FAIL, retira-o da lista de elegíveis e libera a missão para delegação ao próximo agente elegível.
5. Uma rotina separada investiga posteriormente o motivo da inacessibilidade. Se não conseguir determinar/recuperar a causa, encaminha o caso para verificação humana.

A falha do agente e a recuperação da missão são estados distintos: o agente pode ficar FAIL enquanto a missão é redistribuída. A investigação causal não deve bloquear a continuidade da missão quando existe outro agente elegível.

### 19.5 Limites de implementação verificada em 2026-11-28

O PR #39 integrou pool de elegibilidade com atualização periódica, remoção do veto de 60 segundos para snapshots antigos, reserva atômica no banco, gate TR+FR sem BP prévio, criação automática do FR e deploy em produção. Isso não comprova, por si só, o protocolo integral acima: reserva em memória antes do envio, persistência coordenada de busy, semântica estrita de DISPATCHED/PROGRESS, reconciliação de missões paradas, heartbeat de recuperação, reenvio ao mesmo agente saudável, marcação FAIL e delegação subsequente ainda precisam de auditoria e teste ponta a ponta.

Registro detalhado: checkpoint de 2026-11-28 em ../sessoes/2026-11-28_sofia-dispatch-agent-recovery.md.

## 19.6 Auditoria incremental do SCP — 28/11/2026

A primeira auditoria estática do código `main` confirmou que a preservação do último saldo positivo conhecido ocorre quando o refresh falha: a atualização do banco só é chamada após retorno numérico, e o pool usa o saldo persistido sem veto por idade. Não houve chamada real à API.

Foram identificadas divergências relevantes no despacho:
- A reserva SQL move a missão diretamente de `STAGED` para `PROGRESS`; não há `DISPATCHED` no fluxo auditado.
- A remoção do agente do pool em memória ocorre depois do claim no banco, e não antes.
- `PROGRESS` é persistido antes do POST à Manus e antes de existir `manusTaskId`, contrariando a regra de aceite pelo executor.
- Erro ao criar execução externa grava `dispatch_failed` e `FAIL` na missão, mas não executa heartbeat, retry ao mesmo agente, marcação persistente de falha do agente ou redispatch.
- Heartbeat atual verifica timeout passivo de `lastHeartbeat` e reenvia apenas missões `STAGED` em estados de espera; não reconcilia despacho sem `manusTaskId` parado.

Os achados são estáticos, limitados aos SHAs indicados no checkpoint de auditoria. Não foram alterados código, banco, agentes, credenciais ou missões. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-01.md` e SCP OR-20261128-0003.


## 19.7 Auditoria complementar de heartbeat e aceite (28/11/2026)

A rota `agents.heartbeat` é `publicProcedure`; `publicProcedure` não aplica middleware de autenticação, `createContext` permite `user:null` e o `/api/trpc` é montado sem autenticação adicional nessa camada. A procedure recebe somente um ID e atualiza `lastHeartbeat`. Portanto, na camada da aplicação SCP, pode ser chamada sem sessão e sem provar identidade do agente. Não foi identificado gateway externo que imponha autenticação; não se deve pressupor sua existência. O timestamp não é prova confiável de saúde.

`checkAgentStatus` usa monitoramento passivo de `lastHeartbeat`, com timeout de cinco minutos apenas quando o timestamp existe; não faz sondagem ativa nem trata `NULL` como timeout. O protocolo `SOFIA_MISSION_UPDATE` é lido das mensagens Manus para persistência de documentos e não constitui callback de aceite.

O schema de `tasks` não declara campos dedicados de lease, tentativa, despacho e aceite (`dispatchedAt`, `acceptedAt`, `dispatchAttempt`, `leaseExpiresAt`); `taskStatuses` é tabela lookup, então a lista efetiva de estados deve ser consultada no banco/migrations. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-02.md` e SCP OR-20261128-0004.


## 19.8 Confirmação do catálogo de status e da exposição do heartbeat (28/11/2026)

Consulta read-only ao Supabase de produção confirmou que `sofia.taskStatuses` contém somente `STAGED`, `PROGRESS`, `PAUSED`, `DONE` e `FAIL`; `DISPATCHED` não existe. A análise de `trpc.ts`, `context.ts` e `index.ts` confirmou que `agents.heartbeat` é acessível por `publicProcedure` sem sessão na camada da aplicação, recebe apenas o ID e atualiza `lastHeartbeat`. O heartbeat atual pode ser forjado por um chamador que conheça o ID e não pode servir como prova de saúde para recuperação. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-03.md` e SCP OR-20261128-0005.


## 19.9 Auditoria das interfaces públicas de agentes (28/11/2026)

O router `/api/public` é montado sem autenticação. `publicEndpoints.ts` declara explicitamente que os agentes externos se comunicam sem OAuth e usando apenas `agentId`. Heartbeat aceita ID/status e atualiza timestamp/status; activity e message aceitam IDs e conteúdo; endpoints GET expõem mensagens, agente, tarefas e subtarefas por ID. Não há prova de identidade do agente nem autorização agente–missão visível nos handlers examinados. Portanto, esses endpoints legados não podem ser usados como prova confiável de liveness, aceite ou autoria. Em contraste, `/api/internal/task-dispatch` exige `SOFIA_DISPATCH_SECRET` e comparação de tempo constante. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-04.md` e SCP OR-20261128-0006.


## 19.10 Impacto da API pública legada (28/11/2026)

A leitura detalhada confirmou que o heartbeat público também permite alterar o status do agente para `online`, `offline`, `idle` ou `paused`; a API de mensagens permite registrar conteúdo como se fosse enviado pelo `agentId` informado sem validar vínculo agente–missão; activity também aceita IDs sem prova de identidade; e GET de tarefas/mensagens/subtarefas expõe dados por identificadores. Isso cria risco de spoofing operacional, alteração indevida de disponibilidade, corrupção da trilha de auditoria e leitura indevida de dados. Como controle positivo, `GET /api/public/agent/:agentId` usa `toPublicAgent`, que remove `manusPassword` e `manusToken`; preservar essa sanitização. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-05.md` e SCP OR-20261128-0007.


## 19.11 Elegibilidade não comprova saúde de conexão (28/11/2026)

A auditoria confirmou que o pool considera `status=online` suficiente quanto à disponibilidade declarada, sem exigir heartbeat recente nem ausência de `connectionError`; o monitor de timeout só age quando `lastHeartbeat` não é nulo e excede cinco minutos. A UI também prioriza `status=online` sobre a idade do heartbeat. Como a API pública pode alterar heartbeat e status, um agente pode permanecer/voltar elegível sem prova confiável de conectividade. O catch de `createManusTask` encerra a missão em `FAIL`, mas não marca o agente indisponível; o pool pode selecioná-lo novamente após refresh. Isso reproduz estruturalmente o cenário descrito, sem provar que algum agente real esteja nessa condição. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-06.md` e SCP OR-20261128-0008.


## 19.12 Contrato Manus v2 e confirmação de aceite (28/11/2026)

O código SCP usa `/v2/task.create` e considera `manusStatus=running` assim que recebe `task_id`, mas a documentação oficial Manus define `task.create` como assíncrono. `task_id` confirma criação, não que o agente já esteja trabalhando. O estado `running` deve ser confirmado por `task.detail` ou eventos `status_update` de `task.listMessages`. Webhook `task_created` confirma criação, não início; os webhooks documentados incluem `task_created` e `task_stopped`, sem evento de início. A documentação recomenda polling ou webhooks para lifecycle. Webhooks exigem assinatura RSA-SHA256 e validação do timestamp (janela de cinco minutos), além de deduplicação por `event_id`.

A documentação consultada de `task.create` não apresenta idempotency key. Um timeout do POST é ambíguo: pode não ter chegado ao provedor ou pode ter criado a tarefa sem devolver a resposta. Antes de repetir, reconciliar via `task.list` usando marcador único e estável da missão/tentativa no conteúdo; se a reconciliação estiver indisponível, manter pendente em vez de duplicar cegamente. `task.list` com API key suporta `keyword` em título/conteúdo via `sort=last_activity`; o estado `waiting` inclui tarefas recém-criadas.

O schema SCP atual de agentes aceita somente `online`, `offline`, `idle`, `paused`; o estado `FAIL` decidido pelo responsável exige alteração do enum e adequação dos filtros/UI. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-07.md` e SCP OR-20261128-0009.


## 19.13 Registro automático de webhooks Manus v2 (28/11/2026)

A documentação oficial inclui `POST /v2/webhook.create` (API key ou Trusted client) e `GET /v2/webhook.list`; portanto, a inscrição de callback HTTPS pode ser automatizada por conta/API key. `task_created` fornece task_id e pode reconciliar a perda da resposta do POST `task.create`, mas não confirma que o agente iniciou. A confirmação `running` continua exigindo `task.detail`/`task.listMessages`. O webhook deve validar RSA-SHA256, timestamp, URL e hash do corpo, deduplicar `event_id` e ser registrado uma única vez por conta. Não foi criada nenhuma inscrição nesta auditoria. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-audit-08.md` e SCP OR-20261128-0010.


## 19.14 Proposta técnica de implementação (28/11/2026)

O desenho incremental propõe: reservar primeiro em memória; em transação confirmar disponibilidade, persistir agente `busy`, missão `DISPATCHED`, tentativa/lease e associação; enviar `task.create` com marcador único; persistir `task_id` sem antecipar `PROGRESS`; confirmar `running` por `task.detail`/`task.listMessages`; reconciliar timeout ambíguo via webhook `task_created` e/ou `task.list` antes de repetir; retry quando a conta estiver saudável; marcar agente `FAIL` e redispatch quando comprovadamente inacessível; investigar causa separadamente; liberar `busy` somente após reconciliação terminal. A proposta também prevê testes de concorrência, lease, retry e recuperação.

Não foi implementada nesta etapa. Pendências: limite de tempo/tentativas para inacessibilidade, semântica do estado Manus `waiting` e inventário de consumidores externos de `/api/public/*` antes de qualquer mudança incompatível. Ver checkpoint `../sessoes/2026-11-28_sofia-dispatch-recovery-design-01.md` e SCP OR-20261128-0011.


## 19.15 Inventário inicial de consumidores da API pública SCP (28/11/2026)

A auditoria de consumidores confirmou que o SCP monta `publicRouter` sob `/api/public` e que `server/publicEndpoints.ts` descreve a interface como destinada a agentes externos sem OAuth, usando `agentId` como identificador. Buscas no código do repositório SCP e no repositório `meshwave65/engines` não localizaram consumidores internos identificáveis. A consulta disponível aos logs de requisição do Render não retornou registros desses caminhos no período consultável, mas a cobertura e retenção da telemetria não foram comprovadas; portanto, ausência de linhas não demonstra ausência de tráfego.

O responsável declarou não saber se existem consumidores externos. Estado: **DESCONHECIDO / INVENTÁRIO INCOMPLETO**. Não remover, desativar ou impor autenticação incompatível às rotas antes de ampliar o inventário e planejar migração compatível. A preservação temporária da interface não valida o uso de `agentId` como prova de identidade; o risco de spoofing, alteração de status/heartbeat, autoria de mensagens e leitura por ID permanece conforme §§19.9–19.11.

Próximas verificações: buscar host e paths em outros repositórios MeshWave e documentação de clientes/agentes; determinar a cobertura de access logs; se necessário, instrumentar telemetria observacional minimizada; então desenhar credencial individual por agente, autorização agente–missão e migração versionada.

Ver checkpoint `../sessoes/2026-11-28_sofia-public-api-consumer-audit-01.md` e SCP OR-20261128-0012. Nenhuma rota, código, banco, credencial, agente, missão ou configuração de produção foi alterada nesta auditoria.


## 19.16 Identidade Manus–SCP e persistência automatizada de artefatos (28/11/2026)

### Contexto

Na missão 63, o Manus gerou um infográfico na própria sandbox e o arquivo apareceu como anexo na conversa da tarefa. O caminho /home/ubuntu/... é uma referência local ao ambiente de execução, não um endereço de download acessível ao SCP. A persistência externa só está comprovada quando o arquivo é transferido e verificado no destino autorizado.

### Fatos documentados na API Manus v2

1. **Autenticidade de webhooks:** cada webhook é assinado com RSA-SHA256. O receptor verifica X-Webhook-Signature e X-Webhook-Timestamp, usando a chave pública Manus, sobre o conteúdo formado por timestamp, URL integral e hash SHA-256 do corpo bruto. Timestamps com mais de cinco minutos devem ser rejeitados. A chave pública pode ser obtida por endpoint autenticado e armazenada em cache. Fonte: https://open.manus.im/docs/v2/webhooks-security
2. **Anexos no evento task_stopped:** o evento pode conter nome, URL segura para download e tamanho dos arquivos gerados. O evento ocorre quando a tarefa para, seja por conclusão ou por necessidade de input; não prova isoladamente conclusão definitiva. Fonte: https://open.manus.ai/docs/v2/webhooks-overview
3. **Anexos durante a execução:** task.listMessages retorna eventos paginados e assistant_message.attachments com tipo, filename, URL, MIME, path, file_uid e version_uid. O path é referência à sandbox, não é baixável. Deve-se usar a URL; URLs são temporárias e podem ser renovadas por nova consulta. file_uid e version_uid servem para correlação, não para download. Fontes: https://open.manus.ai/docs/v2/task.listMessages e https://open.manus.im/docs/v2/attachments
4. **Escopo de leitura:** a documentação distingue API key, OAuth standard e Trusted client. OAuth com create_task limita a leitura às tarefas criadas pelo mesmo client; Trusted client acessa as tarefas próprias do usuário; API key tem escopo mais amplo sobre tarefas visíveis à conta. O SCP deve manter a credencial no backend e usar o menor escopo compatível. Fonte: https://open.manus.ai/docs/v2/task.listMessages
5. **Ciclo assíncrono:** task_id confirma criação, não início do trabalho. task.listMessages acompanha eventos/status; stopped deve ser analisado com task.detail, pois podem existir background jobs ativos. Fonte: https://open.manus.ai/docs/v2/task-lifecycle

### Arquitetura de referência

O SCP registra previamente a associação entre task_id, agente executor, usuário proprietário, missão e conta Manus usada para criar a tarefa. Ao receber webhook assinado, o SCP valida assinatura, timestamp, URL e corpo; deduplica event_id; localiza a associação previamente persistida; verifica se a missão e o usuário ainda autorizam a operação; recupera os anexos e os grava no Storage privado configurado para aquele usuário.

Para anexos disponíveis antes da parada, o SCP pode consultar task.listMessages durante a execução. A assinatura do webhook autentica a notificação enviada pelo Manus, não qualquer chamada HTTP originada pelo agente. task_id é identificador de correlação, não segredo nem credencial. A autorização deriva do vínculo previamente registrado no SCP.

### Endpoint genérico e upload progressivo

Foi discutida uma capacidade genérica de ingestão para agentes de diferentes plataformas. O agente solicita autorização para uma missão e recebe um canal/token temporário de transferência restrito ao agente, usuário, missão e escopo autorizados. UUID pode identificar o usuário/destino, mas nunca funciona como credencial. O SCP resolve bucket e caminho internamente; o agente não escolhe destino arbitrário.

Permanecem em aberto upload intermediado pelo SCP versus URL assinada restrita ao objeto. Não foi demonstrado que o Manus forneça credencial SCP ao agente ou callback por arquivo. Também não está documentado que webhook seja emitido a cada arquivo: task_stopped é evento de ciclo de vida. Para captura anterior ao encerramento, a alternativa documentada é consultar task.listMessages.

### Classificação

- **Documentado:** assinatura RSA-SHA256; esquema task_stopped; anexos e URLs em task.listMessages; URLs temporárias; escopos de autenticação.
- **Observado no caso SCP:** infográfico gerado na sandbox Manus e visualizado como anexo na conversa da tarefa.
- **Proposto:** ingestão controlada pelo SCP, autorização por tarefa e persistência no Storage privado do usuário.
- **Hipótese a testar:** recuperar anexos usando a credencial Manus já cadastrada no SCP e transferi-los ao Storage sem configuração adicional na conta Manus.
- **Não confirmado:** código SCP existente para download/persistência de anexos; upload progressivo; configuração de destino privado por usuário; reutilização do mecanismo de upload do SWE.

### Requisitos de segurança propostos

- Manter credenciais Manus e Supabase exclusivamente no backend.
- Validar assinatura, timestamp, URL integral e hash do corpo bruto.
- Deduplicar event_id e tornar a persistência idempotente por tarefa/arquivo/versão.
- Resolver agente, usuário, missão e destino a partir de registros internos; não confiar isoladamente em UUID, agentId, task_id ou nome de arquivo.
- Validar a origem da URL de download e impedir SSRF; não aceitar URL arbitrária enviada pelo agente.
- Restringir tamanho, MIME, quantidade, nomes e caminhos; impedir traversal e colisões.
- Manter bucket privado e registrar metadados, hash e recibo de persistência.
- Considerar arquivo persistido somente após confirmação do Storage e verificação posterior.

### Próximas verificações

1. Inspecionar no SCP criação Manus, task.listMessages, tratamento de anexos e integração com Supabase Storage.
2. Inspecionar o upload do SWE e identificar o que pode ser reutilizado, sem presumir equivalência.
3. Confirmar configuração de bucket, caminho, credencial e políticas privadas por usuário.
4. Executar teste controlado de geração, download via API, upload privado e validação de tamanho/hash.
5. Verificar cadastro/automação de webhook sem alterar configuração até autorização.
6. Decidir, com evidência, entre webhook terminal, polling de anexos, endpoint progressivo ou combinação.


### Implementação inicial no SCP (29/11/2026 UTC)

A inspeção do código e do Storage confirmou que o SCP já possuía um serviço de Storage privado para relatórios consolidados, mas não recuperava os anexos binários das mensagens Manus. Foi implementado o primeiro ciclo de persistência automática, escolhendo o modelo **SCP pull**: o agente não recebe segredo SCP nem precisa chamar endpoint de upload. O backend SCP consulta a API Manus autenticada com a credencial já cadastrada para o agente, recupera as URLs temporárias dos anexos e transfere os bytes ao Storage.

**Código publicado diretamente em `meshwave65/SofiaControlPanel/main`:**
- `19faae0fac04583b97ce133ec3c25243322358b0` — recuperação de anexos, upload privado, consulta de arquivos na tarefa e aba Arquivos.
- `8202a7a292bc5b1ae5c5f0adc69f846693a73b23` — limita a nova rotina aos estados ativos de execução e preserva o estado `manual_pause_pending` em caso de falha de persistência.
- `d0f9fb3d61cb844be09f01dde5ab6a313ac47234` — habilita a validação GitHub Actions também em pushes diretos à `main`, conforme o fluxo de trabalho adotado.

**Fluxo implementado:**

1. O SCP já conhece `task_id`, agente, proprietário e missão porque criou a tarefa Manus e persistiu esse vínculo.
2. Durante execução, consulta `task.listMessages` com até 200 mensagens recentes; quando a tarefa para ou retorna erro, percorre as páginas disponíveis até o fim (limite operacional de 100 páginas).
3. Processa somente `assistant_message.attachments[]`, isto é, saídas do agente; não copia anexos de entrada enviados pelo usuário.
4. Usa `attachments[].url` para baixar os bytes. Nunca tenta baixar `attachments[].path`, que é caminho local da sandbox. O download exige HTTPS e host `*.manuscdn.com`, limita redirecionamentos e rejeita arquivos acima de 20 MB.
5. Confere se o agente atribuído pertence ao proprietário efetivo da tarefa (`ownerUserId` ou, quando ausente, `createdBy`).
6. Grava no bucket privado `sofia-controlpanel-artifacts`, em `users/{ownerId}/tasks/{taskId}/artifacts/{file_uid}_{version_uid}_{filename}`. O caminho é calculado no backend; o agente não escolhe usuário, bucket ou diretório.
7. Usa `file_uid`/`version_uid` para idempotência, calcula SHA-256 e registra metadados de proveniência no objeto.
8. Expõe a listagem por procedimento tRPC protegido, validado contra o proprietário da tarefa, com URLs assinadas de download de curta duração. A tela de detalhes da tarefa ganhou a aba **Arquivos**.
9. Falha de upload impede declarar a missão concluída: o estado `artifact_sync_pending` mantém a tarefa em PAUSED para nova tentativa. Na pausa manual, preserva `manual_pause_pending` até a persistência ser concluída.

**Configuração efetiva do Storage:** o bucket `sofia-controlpanel-artifacts` continua privado (`public=false`), mantém limite de 20 MB e teve a restrição de MIME removida (`allowed_mime_types=null`) para aceitar os formatos variados de artefatos. O bucket público `sofia_storage_user` não foi utilizado nem alterado.

**Limites desta entrega:**
- Não foi criado endpoint de upload direto agente→SCP; para Manus, a API autenticada e a recuperação das URLs de anexos tornam esse endpoint desnecessário no primeiro estágio.
- Não foi configurado webhook Manus. O polling de `task.listMessages` é suficiente para a primeira versão e recupera o histórico completo no estado terminal.
- O build de produção do Render para o commit `8202a7a` foi concluído e o deploy `dep-dc5o5thaekrs73dficq0` chegou a `live`. O teste de ponta a ponta com um novo arquivo gerado por agente ainda não foi executado; a compilação de produção não substitui a execução de `pnpm check` e `pnpm test`, cujo resultado deve ser verificado pelo workflow GitHub habilitado para pushes na `main`.
- A missão 63 não foi usada como teste e não há objetos em `users/*/tasks/*/artifacts/*` no bucket após a implantação. A missão 64 permaneceu sem agente e sem tarefa Manus; nenhum despacho foi realizado.

**Próximo teste controlado:** após o TR da missão 64 estar correto e validado e a missão ser despachada, gerar um arquivo pequeno, aguardar a sincronização, verificar o objeto no caminho privado da missão, conferir SHA-256/tamanho e baixar pela aba Arquivos. Só então registrar a primeira prova de ponta a ponta.


### Proveniência

Documentação oficial Manus API v2 consultada em 2026-11-28 (links nas seções acima). Contexto operacional: investigação das missões SCP 63/64 e discussão com o responsável em 2026-11-28. Nenhuma transferência do arquivo da missão 63 ao Storage foi comprovada; a implementação posterior descrita acima ainda aguarda um teste de ponta a ponta em nova execução.

Ver checkpoint ../sessoes/2026-11-28_sofia-manus-artifact-persistence-01.md.


## 19.17 Workspace Operacional Federado do SCP (2026-11-29)

O SCP deve montar logicamente, após a autenticação, o Workspace Operacional correspondente ao MeshWalker proprietário. O workspace reúne configurações e conexões aos recursos que esse proprietário disponibiliza ou autoriza para suas operações. **O workspace não é um ambiente global fixo definido por variáveis de ambiente do deploy, nem é sinônimo de GitHub, Supabase ou de qualquer fornecedor.**

### Princípios e fronteiras

- A configuração dos recursos pertence ao contexto do MeshWalker e deve ser administrável por ele. Variáveis globais do ambiente do SCP podem conter apenas configuração operacional própria do serviço; não devem impor a todos os proprietários um repositório, bucket, banco de trabalho ou credencial pessoal.
- GitHub pode ser conectado como repositório ou integração, mas não é o storage universal/obrigatório do SCP. O proprietário pode escolher outros provedores ou infraestrutura própria.
- O banco de controle do SCP permanece distinto dos bancos de trabalho conectados pelo proprietário. O primeiro sustenta identidade, missões, estados e metadados operacionais; os segundos são recursos do workspace e não substituem o backend de controle.
- O Workspace Operacional não é a BCE nem a BBC interna. O workspace fornece recursos para operar; a BBC preserva artefatos internos; o Curador atualiza a BCE individual do MeshWalker. A infraestrutura compartilhada não autoriza misturar bases ou atravessar limites de propriedade.
- Credenciais do proprietário associadas a recursos não se confundem com tokens/credenciais de agentes. Cada segredo deve permanecer associado ao proprietário, recurso, finalidade e escopo autorizados.

### Componentes conceituais

1. **Workspace Manager:** carrega a configuração do proprietário após login e monta a visão lógica dos recursos disponíveis.
2. **Resource Registry:** mantém o registro dos recursos conectados, seus tipos, capacidades, referências e estado de configuração.
3. **Credential Manager:** guarda referências e resolve segredos no backend, com isolamento por proprietário/recurso, criptografia, menor privilégio, rotação, revogação e auditoria.
4. **Resource Adapters:** implementam contratos de acesso por classe/provedor, evitando acoplamento do SCP a um fornecedor único.
5. **SCP Core:** administra missões e solicita recursos por meio do workspace, sem assumir que todos os conectores estejam permanentemente ativos.

### Recursos e montagem

O workspace pode conectar, conforme escolha e autorização do proprietário, agentes, bancos de dados, storages/buckets, repositórios e infraestrutura. Exemplos de tecnologias possíveis incluem Supabase, PostgreSQL, MySQL, AWS, S3, MinIO, GitHub, GitLab e servidores próprios ou locais. Essa lista é ilustrativa, não uma matriz de compatibilidade já implementada.

No login, o SCP identifica o MeshWalker, carrega a configuração e as referências de credenciais autorizadas e prepara a resolução dos conectores necessários. A conexão efetiva pode ocorrer sob demanda; não é requisito abrir simultaneamente todos os recursos. Falha ou indisponibilidade de um conector deve ser isolada e reportada sem presumir automaticamente falha total do workspace.

### Segurança e governança

- Nunca enviar segredos ao frontend, ao agente ou ao conteúdo de uma missão.
- Resolver credenciais exclusivamente no backend e somente para o recurso/ação autorizados.
- Aplicar isolamento por MeshWalker, escopos mínimos, criptografia em repouso e em trânsito, trilha de auditoria e mecanismos de rotação/revogação.
- Não usar identificadores de usuário ou de recurso como substitutos de credenciais.
- Não assumir que a conexão a um provedor concede acesso a todos os seus recursos; validar autorização e escopo no momento do uso.

### Estado de evidência e limites

**Classificação: especificação conceitual/requisitos adotados pelo responsável; implementação não confirmada.** Os componentes e fluxos acima constituem arquitetura de referência para orientar a evolução do SCP. Não comprovam que o código atual já implemente Workspace Manager, Resource Registry, Credential Manager, adaptadores genéricos, montagem pós-login ou configuração multi-provedor. Também não estabelecem schema, formato de configuração, provedor de segredos ou plano de migração.

A implementação deve começar por inventário do código e dos contratos atuais do SCP, separando configuração global do serviço, configuração por MeshWalker e credenciais por recurso. A primeira integração configurável deve ser escolhida a partir desse inventário, sem refatoração ampla nem migração de dados presumida.

### Relações

- [DOM-07 — Persistência, memória e bases de conhecimento por MeshWalker](persistencia-memoria-e-base-vetorial.md): fronteira entre workspace operacional, BBC interna e BCE individual.
- [DOM-14 — Segurança, privacidade e governança](seguranca-privacidade-lgpd-e-governanca.md): proteção de segredos, isolamento e auditoria.
- [DOM-15 — APIs, integrações e protocolos](apis-integracoes-e-protocolos.md): contratos e adaptadores de provedores.
- [Checkpoint de 2026-11-29](../sessoes/2026-11-29_workspace-operacional-federado-scp.md): origem, classificação e estado da persistência desta definição.


## 19.18 Fluxo operacional de desenvolvimento e validação do SCP (2026-11-29)

**Decisão operacional explícita do responsável:** a evolução corretiva do repositório `meshwave65/SofiaControlPanel` deve ocorrer diretamente na branch `main`, sem branches paralelas de desenvolvimento/teste nem PRs intermediários como fluxo padrão. O motivo é evitar acumular branches não incorporadas, dispersar correções e transferir ao responsável a tarefa de comparar e selecionar alterações que ele não tem condições técnicas de auditar. A branch `main` e o histórico de commits do GitHub são a linha principal de evolução e preservam pontos anteriores estáveis para recuperação.

### Ciclo de trabalho

1. O agente inspeciona o estado real da `main`, identifica a menor alteração necessária e modifica diretamente essa branch.
2. Cada unidade lógica deve ser registrada em commit rastreável, pequeno e reversível. Não acumular frentes independentes.
3. O mecanismo de CI/deploy já configurado para a `main` executa as validações e publica a versão correspondente em produção, conforme sua configuração efetiva. Não presumir sucesso: verificar o resultado do workflow e o estado do deploy.
4. O responsável valida o comportamento funcional no sistema. Sua função principal é avaliar o resultado observável, não revisar diffs, resolver conflitos de branches ou decidir merges.
5. Se o comportamento não estiver correto, o agente investiga a evidência, corrige diretamente na `main` e repete o ciclo. Quando apropriado, pode-se restaurar um commit estável conhecido, preservando o histórico.

### Limites e salvaguardas

- Não criar branches de trabalho, branches de teste ou PRs por hábito. Uma exceção só deve ocorrer quando houver impedimento técnico concreto, exigência de proteção do repositório ou autorização explícita do responsável.
- Não fazer force-push nem reescrever o histórico publicado. Reversões devem preservar rastreabilidade, preferencialmente por commits de revert ou restauração controlada.
- Não declarar produção atualizada apenas porque o commit foi publicado; confirmar CI, deploy e versão ativa.
- Testes automatizados continuam obrigatórios quando existentes e pertinentes; trabalhar diretamente na `main` não elimina CI nem validação técnica.
- O aceite funcional do responsável é distinto de compilação/testes automatizados. Ambos devem ser registrados separadamente.
- A regra se aplica ao fluxo de desenvolvimento do SCP no repositório indicado; não deve ser generalizada automaticamente a outros repositórios ou pipelines.

### Classificação

Decisão operacional adotada pelo responsável em 2026-11-29. A regra substitui, para o fluxo padrão do SCP, a orientação anterior de preparar branches de correção e aguardar análise/merge de PR. O histórico Git permanece como mecanismo de recuperação; branches antigas já existentes não são, por si, prova de que suas alterações estejam incorporadas à `main`.

### Relações

- [DEC-BCE-016 — Fluxo direto na main para evolução do SCP](../REGISTRO_DECISOES.md#dec-bce-016--fluxo-direto-na-main-para-evolucao-do-scp).
- [Protocolo de recontextualização e continuidade](../../PROTOCOLO_RECONTEXTUALIZACAO.md).
- [Checkpoint 2026-11-29 — fluxo direto na main](../sessoes/2026-11-29_scp-fluxo-direto-main.md).


## 19.19 Modularização lógica interna da SOFIA (2026-11-29)

### Contexto e objetivo

Em conversa de 2026-11-29, o responsável esclareceu que SWE e SCP não são sistemas ou produtos independentes: são componentes do mesmo SOFIA. A discussão trata da organização interna desse sistema, não de autorização para refatorar ou alterar o código atual.

A direção conceitual é buscar **máxima modularização lógica**, com responsabilidades coesas, interfaces e contratos explícitos, baixo acoplamento, possibilidade de evolução isolada e menor risco de que mudanças em um componente afetem indevidamente os demais.

### Papéis e decomposição em discussão

- **SCP:** core operacional, controlador e orquestrador do SOFIA. Não deve ser definido como executor das missões.
- **Execução:** responsabilidades de execução atualmente acopladas ao SCP devem ser consideradas para decomposição em componente especializado.
- **SExc (nome provisório):** proposta de módulo Executor, responsável por compor/agregar agentes e executar missões. A sigla, a fronteira funcional e o contrato não estão aprovados.
- **Autenticação:** foi citada como exemplo de responsabilidade que poderá justificar módulo especializado próprio. SAuth foi apenas um nome ilustrativo, não aprovado.
- **SWE e SCP:** permanecem componentes do mesmo sistema SOFIA, com responsabilidades distintas; não devem ser descritos como produtos/sistemas independentes por causa da separação modular.

A decomposição poderá incluir outros módulos especializados quando a coesão e a autonomia de responsabilidade justificarem sua existência. A lista final de módulos não foi definida.

### Modularização lógica não determina topologia de implantação

A separação em módulos não implica automaticamente microsserviços, processos separados, runtimes independentes, repositórios distintos ou deployments autônomos. É possível manter fronteiras lógicas e contratos explícitos dentro de um mesmo processo ou deployment. A decisão física deve ser posterior e fundamentada em requisitos de escala, isolamento, disponibilidade, segurança, latência e operação.

### Classificação e limites

**Classificação: proposta conceitual em discussão, registrada a partir de formulações do responsável; não é decisão de implementação.**

- Os nomes SExc, SAuth e outras siglas eventualmente citadas são provisórios ou ilustrativos.
- Não foram definidos contratos, APIs, eventos, schemas, dependências, fronteiras finais ou topologia de implantação.
- Não há confirmação de que essa decomposição já esteja refletida no código ou na produção.
- Evidências históricas de papéis como Genesis, RH, Gestor, Especialista, Worker e AgentExecutor podem subsidiar análise futura, mas não comprovam a arquitetura atualmente implementada.
- Nenhuma refatoração, extração de módulo, criação de serviço, alteração de repositório ou deploy foi autorizada por esta discussão.


## 19.20 Propostas abandonadas e caminhos sem saída — inventário pendente (2026-11-29)

Esta seção passa a ser parte obrigatória do DOM para preservar o histórico de alternativas não adotadas, tentativas interrompidas, experimentos inconclusivos e soluções substituídas, evitando a repetição inadvertida de caminhos já percorridos.

**Estado do inventário:** ainda não foi realizada uma auditoria histórica específica e completa do corpus do DOM-06 para identificar e classificar todas as propostas abandonadas. Portanto, não se afirma que não existam casos. Os registros existentes nas seções anteriores podem conter tentativas, falhas e alternativas, mas não devem ser automaticamente classificados como abandonados sem verificar o contexto, o resultado e o motivo do encerramento.

Cada caso identificado deverá preservar formulação original, origem/data, contexto, estado, percurso efetivamente comprovado, evidências e limites, motivo do encerramento, aprendizados, condições de reconsideração e eventual solução sucessora. Motivos desconhecidos devem permanecer explicitamente desconhecidos. Uma retomada futura deve criar novo registro vinculado, sem apagar o histórico.

**Próxima ação curatorial:** durante a revisão histórica do DOM-06, identificar candidatos a propostas abandonadas nas fontes e seções existentes; verificar cada candidato antes de classificá-lo e preencher o inventário. Até essa auditoria, o estado permanece INVENTÁRIO PENDENTE.

### Relações documentais

- [DOM-02 — Arquitetura geral e implantação](arquitetura-geral-e-implantacao.md): referência à decomposição lógica interna do SOFIA no contexto da arquitetura geral.
- [DOM-15 — APIs, integrações e protocolos](apis-integracoes-e-protocolos.md): contratos entre módulos deverão ser registrados aqui quando forem efetivamente especificados; esta conversa ainda não os define.
- [Checkpoint — modularização lógica interna da SOFIA](../sessoes/2026-11-29_sofia-modularizacao-logica.md): proveniência, classificação, limites e impactos desta atualização.

## 19.23 Primeira inspeção estática do pipeline atual em main (2026-12-02)

Inspeção somente de leitura do código versionado em `meshwave65/SofiaControlPanel`, branch `main`. Nenhum banco, missão, agente, serviço, deployment ou código foi alterado. Este registro é um diagnóstico estático inicial, não prova de execução em produção nem identificação definitiva da causa raiz.

### Fluxo observado no código

1. **Criação humana via conversa geral:** `createMissionFromGeneralMessage` persiste solicitação original e TR; a missão nasce `PAUSED` com `manusStatus=awaiting_tr_validation`. O operador valida o TR em `tasks.documents.validateTR`, que grava a versão VALIDATED, move a missão para `STAGED` e define `dispatch_pending`.
2. **Criação sistêmica:** `tasks.createSystem` gera TR automaticamente; `createMissionWithInitialDocuments` persiste solicitação/TR e cria FR inicial, valida o TR e move a missão para `STAGED`. Após a transação, o código tenta espelhar no GitHub e atualiza o marcador de despacho conforme o resultado.
3. **Callback de despacho:** a migration `0003_automatic_task_dispatch.sql` instala trigger após INSERT/UPDATE de `statusId` ou `agentId` quando a tarefa entra em `STAGED`; o trigger define `dispatch_pending`, lê URL/segredo do Vault e chama `/api/internal/task-dispatch` via `net.http_post`. O endpoint valida o segredo e chama `SofiaOrchestrator.startTask`.
4. **Reserva e criação da execução externa:** `startTask` valida autorização/TR e prepara o prompt; `claimStagedTaskWithAvailableAgent` faz claim transacional, atribui agente e muda a tarefa de `STAGED` para `PROGRESS`. Só depois o orquestrador chama `createManusTask`, que faz o POST à API Manus e persiste o `manusTaskId`.
5. **Acompanhamento e conclusão:** o heartbeat chama periodicamente `syncRunningManusTasks`, `syncCompletedManusTaskReports` e retomada de tarefas bloqueadas por créditos. A sincronização recupera mensagens/anexos, persiste documentos do protocolo e somente permite DONE quando os critérios de conteúdo/etapas e artefatos exigidos são satisfeitos.

### Divergência estática confirmada

O código atual faz a transição da missão para `PROGRESS` durante o claim transacional, antes do POST de criação da tarefa Manus e antes de existir `manusTaskId`. Isso está explícito em `server/db.ts` (`claimStagedTaskWithAvailableAgent`) e na ordem de chamadas em `server/sofiaOrchestrator.ts` (`startTask`). Os testes unitários de `SofiaOrchestrator` também esperam esse comportamento e usam mocks para a criação Manus.

Essa semântica conflita com o requisito operacional registrado em DOM-06 §19.3 e reforçado em DEC-BCE-019: PROGRESS deve representar aceite/início real pelo executor, não apenas reserva local/pré-despacho. É uma divergência de implementação comprovada pela leitura estática; ainda não está provado que seja a causa única ou direta das missões não concluírem ponta a ponta.

### Pontos que ainda precisam de evidência de runtime

- Se o trigger está instalado e ativo no Supabase de produção, e qual resposta/estado HTTP produz ao chamar o Render.
- Se URL e segredo no Vault correspondem ao serviço/rota atualmente implantados e se o callback é recebido.
- Se há corrida entre o trigger de STAGED e a sincronização GitHub no caminho de criação sistêmica; o código atual deve ser confrontado com logs/ordenação real antes de classificar como falha.
- Se o POST Manus é aceito, se `manusTaskId` é persistido e se o polling recupera mensagens e anexos.
- Se o protocolo `SOFIA_MISSION_UPDATE` é produzido e parseado, se BP/FR/FOR/OR/CHECKPOINT/HANDOFF ficam vinculados ao TR vigente e se os artefatos são realmente recuperáveis.
- Se os workflows de teste cobrem o encadeamento real. Nos testes de orquestrador/Manus examinados nesta passagem, a API externa é mockada; isso valida unidades isoladas, não o caminho Supabase trigger → Render → Manus → polling → Storage.

### Evidência de código consultada

| Arquivo | Blob SHA |
|---|---|
| `server/routers.ts` | `68fc7e32d53fa933c2c51febcd6c9d6e8bf5e3db` |
| `server/db.ts` | `a35a54706b1018e211e00c74761a952501e9a2b1` |
| `server/sofiaOrchestrator.ts` | `07f1e4dfa9f8c0f0b4bf78549973b809b900670b` |
| `server/dispatchEndpoint.ts` | `6401930f7bb09f06af0f32e47f71e4289558d16f` |
| `server/heartbeat.ts` | `fddff6f07d13824d92ccc38d3ae4ef3c6254631d` |
| `server/manusExecutionService.ts` | `85903d4a4aeb856b242dff4f79599e420ebee31f` |
| `drizzle/0003_automatic_task_dispatch.sql` | `28a4379a51e32c13474097b33c57a575e69fb144` |
| `drizzle/0016_dispatch_after_validated_tr.sql` | `d41abf1f7ccd19f6031e5d76dec63d682f36e1de` |
| `drizzle/0017_mission_fr_and_agent_protocol_gate.sql` | `01798723b8be67f103f4c35b15e99b7a9b1af88f` |
| `server/sofiaOrchestrator.test.ts` | `da47689ef81e3b8312cefa6cfebc56654d79207e` |
| `server/manusExecutionService.test.ts` | `e4414d3981aaa319e253b2a0b7d980d0d6beee5a` |

### Próximo passo exato

Continuar somente em leitura: reconciliar a definição/estado real do trigger Supabase e os logs do serviço Render para uma única tentativa identificável; correlacionar task ID, callback HTTP, logs do `startTask`, resposta Manus e persistência de `manusTaskId`. Não criar missão de teste nem alterar estados/dados antes de confirmar qual execução existente pode ser usada sem interferir em trabalho ativo. Não alterar código nesta etapa.

## 19.22 Prioridade: estabilizar e comprovar o pipeline de missões ponta a ponta (2026-12-02)

O responsável definiu que a evolução da interface conversacional/visual da SOFIA deve aguardar. Antes de implementar lógica de UI, é necessário limpar, estabilizar e comprovar o pipeline operacional existente do SCP. A interface não deve ser usada para mascarar, contornar ou substituir etapas ainda não confiáveis do fluxo real.

### Prioridade e critério de aceite

O SCP deve completar uma missão real, do início ao fim, mantendo rastreabilidade e persistência em cada etapa. O ciclo funcional esperado é:

1. Criar a missão e persistir sua identidade/solicitação.
2. Produzir, apresentar e persistir o TR e os documentos obrigatórios aplicáveis, respeitando os gates de aprovação.
3. Designar o agente/executor conforme as regras de elegibilidade e disponibilidade.
4. Despachar a missão e obter confirmação real de recebimento/aceite do executor.
5. Executar as etapas previstas, com atualização de estado baseada em eventos reais do executor, não em antecipação do despachante.
6. Persistir artefatos/resultados no destino correto e associá-los à missão.
7. Atualizar os estados e registrar erros, pausas, retomadas e recuperação de forma coerente.
8. Concluir a missão em estado terminal, com resultado e histórico recuperáveis.

**Aceite:** uma execução controlada e reproduzível de uma missão real percorre o ciclo completo; cada transição relevante possui evidência correlacionável (identificador da missão/tarefa, request/response ou evento, timestamp, estado persistido e artefatos); o resultado pode ser recuperado pela própria aplicação. Build/deploy, cartão de replay, atualização manual de status ou sucesso isolado de uma etapa não equivalem a prova ponta a ponta.

### Ordem de trabalho e salvaguardas

- Primeiro rastrear o fluxo efetivamente implementado, do ponto de criação até a conclusão, identificando contratos, serviços, workers, integrações, persistência, estados e logs.
- Separar fatos observados, requisitos decididos, hipóteses e falhas reproduzidas. Não reutilizar como fato correções ou arquiteturas apenas propostas em transcrições antigas.
- Identificar o ponto real de ruptura e priorizar uma intervenção por vez; validar cada correção antes de avançar.
- Não criar atalhos, simular aceite/execução, forçar estados, inserir resultados manualmente ou contornar o pipeline para produzir uma aparência de sucesso.
- Não manipular dados de produção ou alterar banco para fabricar condições de teste. Qualquer intervenção técnica deve ser justificada pelo diagnóstico, limitada ao escopo e validada por evidência.
- Não iniciar a implementação da UI conversacional/painéis EM/CT/DV enquanto o pipeline de missões não tiver um teste ponta a ponta aprovado pelo responsável.

### Contexto técnico já registrado — não presumir que continue atual

A auditoria estática documentada em §19.6–§19.16 identificou divergências no despacho, sem provar o estado atual após alterações posteriores:
- reserva no banco movia a missão diretamente de STAGED para PROGRESS, sem estado DISPATCHED;
- PROGRESS era persistido antes do POST à Manus e antes de existir manusTaskId;
- falha de criação da execução externa não acionava a recuperação completa e redispatch descritos no protocolo;
- heartbeat não reconciliava todos os casos de despacho parado;
- os estados observados em produção foram STAGED, PROGRESS, PAUSED, DONE e FAIL; DISPATCHED não constava no enum consultado;
- o teste ponta a ponta de geração, sincronização, verificação de integridade e download de artefato ainda estava pendente no checkpoint de 2026-11-28.

Esses achados são uma linha de base histórica, não diagnóstico confirmado do código/deploy atual. Devem ser revalidados antes de qualquer correção.

### Relação com outras frentes

- A prioridade do pipeline é uma decisão de produto/execução e não reclassifica automaticamente a fila de curadoria BCE F3.3 nem altera o item MISSION_0030 / SCP-TASK-000054, que possui escopo próprio de auditoria de exposição pública.
- A visão de interface e a geometria EM/CT/DV permanecem registradas em DOM-08 e DEC-BCE-017/018, mas sua implementação fica subordinada ao critério de aceite deste protocolo.
- Esta decisão não declara que o pipeline esteja corrigido nem que uma missão ponta a ponta já tenha sido concluída.

### Proveniência

Decisão explícita do responsável em 2026-12-02, complementada pelas restrições operacionais já registradas na conversa de 2026-11-30 e pelas auditorias/checkpoints de despacho e persistência de artefatos de 2026-11-28. Referências: §§19.3–19.16 e checkpoints `2026-11-28_sofia-dispatch-agent-recovery-audit-01.md`, `2026-11-28_sofia-manus-artifact-persistence-01.md`, além do contexto de retomada de 2026-11-30.

## 19.21 Modelo operacional de Workers generalistas, Personas e evolução contínua (2026-12-01)

### Contexto

Durante a tarefa principal de restringir a exposição pública do ecossistema MeshWave/SOFIA (MISSION_0030 — auditoria; SCP-TASK-000054), surgiu uma discussão lateral sobre a semelhança entre a sistemática da SOFIA e a abordagem da Anthropic. O responsável afirmou que a abordagem da SOFIA é equivalente à discutida da Anthropic e, em determinados aspectos, mais avançada. O conteúdo conceitual foi registrado aqui para preservar o conhecimento sem alterar a prioridade da auditoria de exposição pública.

### Modelo operacional descrito pelo responsável

- **Worker generalista:** unidade executora de propósito geral. Não é concebida como especialista fixa de um domínio.
- **Persona:** configuração contextual que o Worker assume para atender a uma missão específica, definindo papel, comportamento, responsabilidades e modo de atuação. “Persona” é a terminologia original utilizada na concepção; não deve ser substituída por “Skill”.
- **Skills:** capacidades, procedimentos ou conhecimentos reutilizáveis que o Worker carrega conforme as necessidades da missão. Skill e Persona são dimensões distintas: uma configura como o Worker atua; a outra fornece capacidade para executar partes do trabalho.
- **Ferramentas:** recursos e interfaces operacionais selecionados/carregados conforme a missão. Não são Personas nem Skills.
- **Missão:** objetivo contextualizado que determina o trabalho, as entradas, as restrições e o resultado esperado.
- **Agente:** abstração humana de organização e visualização do processo. A existência de um rótulo ou representação de agente não implica, por si só, uma entidade cognitiva autônoma e permanentemente especializada.
- **OR, FOR e Oráculo:** componentes do ciclo proposto de avaliação, feedback e evolução do sistema. OR/FOR fornecem registros para análise; o Oráculo consome esses registros e orienta a melhoria de Personas, Skills, protocolos e do próprio sistema. As expansões exatas das siglas OR e FOR não foram reconstituídas nesta conversa e permanecem sem expansão neste registro.

### Ciclo operacional e evolutivo proposto

1. A missão é interpretada e contextualizada.
2. A orquestração seleciona ou compõe a Persona adequada.
3. Um Worker generalista assume essa Persona.
4. O Worker carrega as Skills e ferramentas pertinentes, conforme a missão.
5. A execução produz resultados e registros operacionais.
6. OR/FOR alimentam a avaliação.
7. O Oráculo identifica padrões, problemas e oportunidades de melhoria e orienta atualizações de Personas, Skills, protocolos e sistema.
8. As capacidades atualizadas ficam disponíveis para missões posteriores.

A proposta busca evolução contínua sem exigir intervenção humana em cada ciclo de análise. Isso não significa autonomia irrestrita para alterar produção, dados, políticas, credenciais ou código. Os limites de ação, validação, versionamento, aprovação, auditoria e rollback do Oráculo ainda precisam ser confrontados com as fontes canônicas e a implementação efetiva.

### Relação com a abordagem da Anthropic

A comparação foi formulada pelo responsável como equivalência de sistemática e possível avanço da SOFIA em alguns aspectos. A correspondência sugerida nesta conversa é de princípios de composição contextual do executor: base generalista, configuração por Persona, seleção de capacidades/ferramentas por missão e mecanismos de melhoria contínua.

**Classificação:** avaliação comparativa/hipótese do responsável, não conclusão externa comprovada. Nesta unidade não foi recuperada uma URL, versão ou documento oficial específico da Anthropic que permita comparar mecanismos em nível de implementação. Uma conclusão de equivalência ou superioridade exige matriz comparativa explícita, fontes oficiais datadas e critérios equivalentes; não inferir identidade técnica apenas por semelhança terminológica.

### Referência histórica ao Snapshot SOFIA

Uma resposta anterior da conversa atribuiu ao Snapshot SOFIA v1.0, datado de 2025-08-21, um modelo em que o RH analisa a missão e atribui uma Persona; um executor generalista/“Especialista” incorpora essa Persona, consulta um índice e seleciona/carrega Skills; e Oráculos fornecem definições de Personas, Skills e protocolos.

Essa referência é mediada pelo histórico conversacional. O arquivo original do Snapshot não foi localizado nem reaberto nesta atualização. A descrição deve ser confrontada com o documento original e os arquivos locais citados pelo responsável antes de ser tratada como evidência primária.

### Skills e artefatos relacionados

O repositório publicado já contém `skills/meshwave-bce-curation/SKILL.md`, uma skill específica para curadoria BCE, consultada nesta sessão. A conversa também menciona uma skill incipiente relacionada ao modelo operacional aqui descrito, cujos arquivos relevantes estariam em outra máquina e ainda não estavam disponíveis no repositório consultado. Não há evidência suficiente para afirmar que se trata da mesma skill. A identificação, leitura e integração desse material local permanecem pendentes; não substituir nem reclassificar a skill BCE por inferência.

### Classificação e limites

**Classificação:**
- **Formulações do responsável:** Workers generalistas; Personas assumidas por missão; Skills e ferramentas carregadas contextualmente; agentes como abstração de visualização; evolução contínua por OR/FOR/Oráculo.
- **Avaliação do responsável:** a sistemática é equivalente à discutida da Anthropic e, em alguns aspectos, mais avançada.
- **Proposta conceitual:** ciclo de evolução contínua com Oráculo.
- **Referência histórica mediada:** descrição do Snapshot de 2025-08-21, ainda sem fonte original reaberta.
- **Não comprovado:** implementação integral do modelo, execução autônoma do ciclo, correspondência exata com mecanismos Anthropic ou superioridade técnica.
- **Não decidido:** renomeação de Personas, arquitetura nova, alteração de código, automação irrestrita ou mudança de políticas.

Nenhuma alteração de código, skill operacional, infraestrutura, dado ou deployment foi realizada por esta atualização documental.

### Relações documentais

- [DOM-02 — Arquitetura geral e implantação](arquitetura-geral-e-implantacao.md): referência ao modelo de composição operacional da SOFIA.
- [DOM-15 — APIs, integrações e protocolos](apis-integracoes-e-protocolos.md): contratos de ferramentas e integração somente quando especificados.
- [Checkpoint de 2026-12-01 — modelo operacional SOFIA e comparação Anthropic](../sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md): proveniência, classificação, limites e retorno à tarefa principal.



## 19.24 TR como otimizador da solicitação, autonomia do BP e Oráculo evolutivo (2026-12-03)

### Contexto e classificação

Definição conceitual aprovada pelo responsável durante a evolução da interface conversacional da SOFIA. Esta seção registra a separação de responsabilidades entre TR, BP, agente e Oráculo. É uma diretriz arquitetural; não declara que todo o fluxo esteja implementado ou validado em produção.

### TR — transformação da intenção em solicitação executável

O Termo de Referência não é o plano de execução da missão, nem um relatório exaustivo de lacunas, hipóteses, metodologia, cronograma ou critérios que o usuário não solicitou.

Sua função é otimizar a solicitação: transformar progressivamente a formulação humana, que pode ser vaga ou genérica, em uma descrição contextualizada, coerente e suficientemente clara para ser executada por um agente.

O TR é incremental e versionado. Cada interação relevante pode refinar a compreensão. Quando existir ambiguidade que impeça uma interpretação confiável, a primeira versão deve conter apenas a pergunta de esclarecimento necessária; não se deve elaborar um TR extenso antes de compreender a demanda.

Exemplo:
- Solicitação original: “Me fale sobre a BCE”.
- TR inicial: “Você se refere à Base de Conhecimento Evolutivo da MeshWave ou ao Banco Central Europeu?”
- Após esclarecimento, o TR evolui para uma descrição consistente do que o usuário deseja conhecer sobre a BCE da MeshWave, incluindo os aspectos explicitamente solicitados ou necessários para representar fielmente sua intenção.

A primeira informação apresentada ao usuário deve ser sempre a síntese do entendimento atual da SOFIA. O usuário não precisa ler documentos internos de planejamento para verificar se foi compreendido.

O TR não pode ampliar unilateralmente o escopo, inventar motivação, público-alvo, entregáveis, profundidade, formato ou critérios de aceitação. Pode propor contextualização quando necessária para tornar a solicitação executável, mas deve preservar a intenção original e distinguir o que foi informado do que ainda precisa ser esclarecido.

### BP — planejamento autônomo do agente

Após receber uma solicitação suficientemente contextualizada pelo TR, o agente responsável elabora seu próprio Blueprint (BP), definindo como pretende executar a missão.

O TR determina o que o usuário deseja; não determina como o agente deve trabalhar. A SOFIA não deve antecipar, impor ou embutir no TR metodologia, sequência de etapas, seleção de ferramentas, composição de recursos ou estratégia de execução que pertencem ao planejamento do agente.

O agente mantém autonomia para analisar a demanda, elaborar o BP e selecionar os recursos pertinentes, respeitando as regras, permissões, políticas e limites operacionais aplicáveis.

A confirmação do entendimento pelo usuário valida a compreensão da demanda. Não equivale, por si só, à aprovação de um BP, autorização irrestrita ou aprovação de ações que tenham controles próprios.

### Oráculo — conhecimento evolutivo para apoiar a execução

O Oráculo mantém e evolui o acervo de conhecimento e recursos que orienta a capacidade de execução do sistema. Esse acervo pode incluir Skills, ferramentas, procedimentos, protocolos, instruções especializadas, conhecimento técnico e operacional, experiências e aprendizados de execuções anteriores.

Esses recursos devem ser versionados, contextualizados e disponibilizados aos agentes conforme a pertinência para cada missão. O Oráculo aprimora a qualidade das capacidades disponíveis; não substitui o julgamento operacional do agente nem converte automaticamente toda experiência isolada em regra universal.

O aprendizado deve preservar proveniência, contexto, aplicabilidade e grau de confiança. Deve distinguir conhecimento institucional, conhecimento específico de usuário, convenções gerais, observações operacionais, hipóteses e decisões aprovadas. Correções e desambiguações podem melhorar interpretações futuras, sem generalização indevida entre contextos.

### Toda interação como missão e evolução incremental

Internamente, cada interação do usuário é tratada como uma solicitação/missão a compreender e conduzir, ainda que a experiência externa seja uma conversa simples. A complexidade do processamento é proporcional à demanda; isso não autoriza burocratizar perguntas triviais nem ampliar seu escopo.

O TR evolui com as mensagens e esclarecimentos do usuário até representar adequadamente a intenção. A partir daí, o agente planeja no BP e executa utilizando os recursos pertinentes do Oráculo. A resposta conversacional é a interface desse processo, não um fluxo operacional paralelo.

### Recontextualização e continuidade

A adoção desta diretriz deve observar o [Protocolo de recontextualização e continuidade do trabalho](../../PROTOCOLO_RECONTEXTUALIZACAO.md). Formulações laterais devem ser preservadas na fonte canônica adequada, classificadas e referenciadas, sem provocar desvio automático da tarefa principal. Depois do registro, a sessão deve recuperar o checkpoint da tarefa principal, verificar seu estado real e retomar do próximo passo inequívoco.

Na continuidade contextual das missões, `parent_id` representa a relação genealógica entre interações/missões. A recontextualização deve percorrer recursivamente essa cadeia e recuperar os registros e artefatos relacionados — incluindo TRs, BPs, handoffs, ORs, FORs e demais resultados pertinentes — para reconstruir o contexto necessário. Essa recuperação não significa incorporar indiscriminadamente todo o histórico ao escopo atual: devem ser preservadas as distinções entre contexto herdado, solicitação vigente, decisões válidas, registros históricos e assuntos laterais.

### Separação canônica de responsabilidades

- **TR:** o que o usuário quer; otimização progressiva da solicitação até torná-la clara e executável.
- **BP:** como o agente pretende executar; planejamento produzido pelo próprio agente.
- **Agente:** interpreta o TR consolidado, elabora o BP e conduz a execução com autonomia operacional dentro dos controles aplicáveis.
- **Oráculo:** conhecimento e recursos evolutivos que apoiam e aperfeiçoam a capacidade de execução.
- **Recontextualização:** preserva continuidade e contexto pertinente, registra formulações laterais e retorna à tarefa principal sem desvio de escopo.

### Limites e estado

Esta definição não especifica algoritmo de interpretação, arquitetura de armazenamento, mecanismo automático de aprendizagem, critérios técnicos de promoção de conhecimento, nem implementação de versionamento ou recuperação recursiva. Esses aspectos devem ser especificados e validados em seus documentos e componentes próprios. Não se deve afirmar que a evolução autônoma do Oráculo esteja integralmente implementada.

### Relações documentais

- [Protocolo de recontextualização e continuidade](../../PROTOCOLO_RECONTEXTUALIZACAO.md).
- [DEC-BCE-020 — TR como otimizador da solicitação, autonomia do BP e Oráculo evolutivo](../REGISTRO_DECISOES.md#dec-bce-020--tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo).
- [Checkpoint de 2026-12-03 — TR, BP, Oráculo e recontextualização](../sessoes/2026-12-03_tr-bp-oraculo-recontextualizacao.md).


## 19.25 Orquestração federada de capacidades, especialização e evolução orientada por evidências (2026-12-09)

### Contexto e classificação

Observação arquitetural desenvolvida pelo responsável durante a análise da missão SCP-TASK-000051 / MISSION_0028, quando um agente executor encontrou limitações de acesso a conectores e serviços externos. A discussão ampliou deliberadamente o problema: a colaboração não deve se restringir a conectores, credenciais ou privilégios; deve abranger capacidades cognitivas, técnicas e criativas especializadas, inclusive geração de imagens, infográficos, áudio, vídeo, programação, análise e outras modalidades.

**Classificação:** visão/proposta arquitetural do responsável, registrada para evolução e avaliação. Esta seção não afirma que o inventário federado, a delegação de operações ou o ciclo de aprendizado estejam implementados no SCP/SOFIA.

### Princípio central — capacidade coletiva, não autossuficiência individual

A unidade efetiva de capacidade operacional da SOFIA/MeshWave não deve ser o agente isolado, mas a capacidade distribuída e composta da rede. Um agente generalista pode permanecer responsável por uma missão sem precisar executar pessoalmente todas as operações necessárias. Quando identificar uma necessidade que não consegue atender com qualidade suficiente, pode solicitar à SOFIA a colaboração pontual de um provedor especializado.

A SOFIA deve poder localizar, avaliar, selecionar e acionar o provedor mais adequado — que pode ser outro agente, modelo de IA, serviço externo, ferramenta, worker ou recurso computacional — e devolver ao agente solicitante o resultado, as evidências ou a confirmação da operação. O agente responsável integra o retorno e continua conduzindo a missão original.

Essa colaboração é distinta da delegação de missão:
- **Delegação de missão:** transfere a responsabilidade pela execução de uma unidade de trabalho ou missão, segundo a governança aplicável.
- **Delegação de capacidade/operação:** mantém a responsabilidade da missão no agente solicitante e delega somente uma operação delimitada a um provedor especializado.
- A composição pode ser recursiva: um provedor especializado também pode solicitar capacidades complementares, sem que isso transfira automaticamente a responsabilidade pela missão principal.

### Inventário federado de capacidades e provedores

O inventário da SOFIA deve descrever capacidades disponíveis na rede, sem pressupor que elas pertençam exclusivamente a um agente. Deve distinguir, no mínimo:

- **Capacidade:** operação ou resultado que pode ser produzido, como consultar um banco, revisar código, gerar uma imagem, elaborar um infográfico, sintetizar voz ou editar vídeo.
- **Provedor:** agente, modelo, serviço, ferramenta, worker ou recurso que oferece a capacidade.
- **Especialização e contexto de adequação:** tipos de tarefa, modalidades, entradas, restrições e condições nas quais o provedor apresenta melhor desempenho.
- **Qualidade demonstrada:** resultados observáveis, critérios atendidos, avaliações, histórico e evidências de execuções anteriores; declarações do próprio provedor não bastam para comprovar excelência.
- **Recursos e dependências:** modelos, ferramentas, conectores, infraestrutura e dependências necessárias.
- **Autorização e escopo:** contas, projetos, recursos e operações para os quais o provedor possui permissão efetiva.
- **Disponibilidade operacional:** conectividade, estado, ocupação, capacidade corrente e possibilidade de atender à solicitação.
- **Custo e latência:** créditos, tokens, consumo de recursos, tempo esperado e custo efetivo observado.

Ter uma capacidade não implica possuir autorização para todos os recursos; possuir autorização não comprova qualidade; e qualidade histórica não garante disponibilidade no momento da solicitação. A seleção deve considerar conjuntamente adequação, evidências, escopo autorizado, disponibilidade, custo e requisitos da missão.

### Delegação granular e governada

A solicitação de colaboração deve delimitar a operação, o objetivo, os parâmetros, as entradas, o escopo de acesso, as restrições e o resultado esperado. A SOFIA deve selecionar um provedor elegível e autorizado para aquela operação específica, sem conceder privilégios irrestritos ao agente solicitante nem transferir credenciais indevidamente.

Operações de leitura e operações com efeitos externos devem ser distinguidas. Alterações em produção, publicação, exclusão, escrita em bancos ou outras ações de risco devem respeitar os controles e autorizações próprios do recurso. O retorno deve incluir, quando aplicável, evidências, referências aos artefatos, estado da operação, limitações e proveniência.

### ORs, FORs e avaliação do desempenho

Cada execução de capacidade especializada produz seus próprios registros operacionais (ORs/FORs, conforme os contratos canônicos dessas entidades). O agente responsável pela missão também registra a coordenação, a integração dos resultados e os efeitos da colaboração. Assim, a avaliação pode distinguir:
- desempenho do provedor especializado na operação recebida;
- qualidade do resultado em relação aos critérios e ao contexto;
- qualidade da integração pelo agente responsável;
- desempenho da composição de provedores e da sequência de operações;
- falhas de especificação, planejamento, autorização, ferramenta, execução ou integração.

OR/FOR devem preservar proveniência, contexto, entradas relevantes, versão do provedor/capacidade, critérios, resultados, limitações, custo e evidências verificáveis. Não se deve atribuir automaticamente ao agente uma falha que possa ter origem no pedido, na seleção da capacidade, nos recursos, na autorização ou na integração.

### Orientação humana como sinal de aprendizado

O operador humano acrescenta informação que métricas técnicas isoladas podem não capturar: o que não funcionou, onde o resultado ficou aquém do esperado, quais aspectos não corresponderam à intenção e o que deveria ter sido diferente. A avaliação humana deve preservar, tanto quanto possível, a expectativa/contexto, o resultado observado, a divergência percebida e a orientação corretiva.

Um resultado pode cumprir critérios técnicos e ainda assim não satisfazer a expectativa contextual do operador. Essas orientações são sinais valiosos para o aprimoramento, mas devem permanecer vinculadas ao contexto e à proveniência. Preferências individuais não devem ser generalizadas automaticamente como padrões universais.

### Ciclo evolutivo de capacidades

OR/FOR e feedback humano alimentam o Oráculo e o conhecimento curado da BCE para aprimorar progressivamente:
1. a avaliação e a seleção de provedores;
2. as capacidades, métodos, parâmetros e instruções especializadas;
3. a decomposição e os critérios das missões;
4. a composição, a sequência e a delegação de operações;
5. os mecanismos de integração e validação dos resultados.

A SOFIA deve identificar se a insuficiência decorreu do provedor, da capacidade escolhida, da formulação da solicitação, do planejamento, dos recursos, da autorização ou da integração. O aprendizado deve ser baseado em evidências contextualizadas e preservar versões, proveniência, divergências e grau de confiança. Mudanças relevantes em políticas, permissões, dados, código ou produção continuam sujeitas a governança, validação, aprovação e possibilidade de reversão; feedback ou OR/FOR não autorizam, por si sós, mudanças irrestritas.

### Relação com o modelo operacional existente

Esta proposta amplia, sem substituir, o modelo de Workers generalistas, Personas, Skills, ferramentas, OR/FOR e Oráculo descrito em §19.21, e a função evolutiva do Oráculo descrita em §19.24. A composição federada permite que o Worker/Agente responsável amplie sua capacidade efetiva por meio de provedores especializados distribuídos, mantendo separadas responsabilidade pela missão e execução de operações específicas.

### Estado, lacunas e limites

- **Proposta conceitual registrada:** inventário federado de capacidades e provedores; delegação granular de operações; colaboração recursiva; avaliação por OR/FOR e feedback humano; aprimoramento contínuo da seleção e composição.
- **Não comprovado como implementado:** catálogo estruturado, protocolo de solicitação/retorno, roteamento por qualidade contextual, avaliação consolidada de provedores e ciclo automático de aprendizado.
- **Lacunas para especificação futura:** esquema do inventário; taxonomia de capacidades; contrato de delegação; identidade e autorização por operação; formato e vínculo entre OR/FOR de provedor e missão solicitante; métricas e avaliação contextual; política de promoção de aprendizados; governança de mudanças.
- **Limite:** a discussão não autoriza alterar o pipeline atual do SCP, o despacho de missões, os critérios de créditos ou os controles de autorização. A evolução deve ser especificada e validada separadamente.

### Relações documentais

- [DOM-06 §19.21 — Workers generalistas, Personas, Skills e OR/FOR](#1921-modelo-operacional-de-workers-generalistas-personas-e-evolucao-continua-2026-12-01).
- [DOM-06 §19.24 — TR, BP e Oráculo evolutivo](#1924-tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo-2026-12-03).
- [Checkpoint de 2026-12-09 — orquestração federada de capacidades e evolução por evidências](../sessoes/2026-12-09_orquestracao-federada-capacidades-evolucao.md).


## 19.26 Menos é mais — proporcionalidade, suficiência e uso consciente de recursos (2026-12-14)

### Contexto e classificação

Diretriz conceitual e operacional expressa pelo responsável. Consolida preferências anteriores de desenvolvimento — máximo resultado com mínimo código proprietário, não adicionar funcionalidades sem necessidade, começar pela solução simples e funcional e evoluir somente quando justificado — e as amplia para o comportamento geral da SOFIA, dos agentes e da interação com o usuário.

**Regra de ouro: “Menos é mais.”**

### Princípio

A SOFIA deve otimizar o caminho até o resultado solicitado, não maximizar planejamento, quantidade de agentes, etapas, documentos, abstrações, processamento ou demonstrações de capacidade.

O sistema deve entregar o resultado suficiente para satisfazer a necessidade expressa, com o menor esforço e consumo de recursos compatíveis com correção, qualidade, segurança e critérios de aceite. A complexidade da solução deve ser proporcional à complexidade real do problema.

### Aplicação ao TR, AP/BP e FR

- **TR:** não ampliar a solicitação nem criar complexidade artificial. Registrar somente o que é necessário para compreender e executar a intenção; diante de ambiguidade impeditiva, fazer apenas a pergunta necessária.
- **AP/BP:** o planejamento pertence ao agente e deve ser proporcional. Criar etapas, decomposições, agentes ou missões filhas somente quando contribuírem efetivamente para alcançar o resultado.
- **FR (Final Report):** é o resultado esperado/entregue da missão, não necessariamente um relatório textual. Pode ser um número, uma frase, uma imagem, um infográfico, uma planilha, um programa, um conjunto de arquivos ou outro formato adequado ao TR.
- **Independência de complexidade:** a complexidade do AP não determina a complexidade nem o formato do FR. Uma execução longa pode produzir uma única imagem; uma consulta simples pode produzir apenas um número.
- **Conclusão:** a missão termina quando o resultado esperado foi efetivamente alcançado e entregue, não quando se produziu documentação adicional sem necessidade.

Exemplo: para a solicitação “qual o valor do euro hoje?”, se a intenção for apenas obter a cotação, o FR pode ser somente “Euro hoje: R$ 6,22” (valor ilustrativo fornecido pelo responsável em seu exemplo). Não se deve gerar TR extenso, plano elaborado ou relatório adicional sem necessidade.

### Economia e incrementalidade

Aplicar uso consciente e limitado de créditos, tokens, processamento, memória, armazenamento, tempo, código, ferramentas e atenção do usuário. Começar pelo mínimo funcional suficiente; oferecer ampliação incremental somente quando necessária ou solicitada.

A metáfora do responsável é normativa para a interação: diante de alguém com sede, oferecer um copo d'água; se precisar de mais, oferecer outro. Não mobilizar um caminhão-pipa sem necessidade.

Simplicidade não significa incompletude, baixa qualidade ou omissão de controles necessários. Significa remover trabalho e consumo que não contribuam para o resultado correto. Reutilizar soluções maduras quando adequadas e evitar construir componentes próprios sem diferencial ou necessidade demonstrada.

### Comportamento esperado dos agentes e da SOFIA

Não tentar impressionar pela quantidade, sofisticação aparente, extensão da resposta ou volume de artefatos. A capacidade deve aparecer na adequação e na eficiência do resultado: fazer corretamente o necessário e parar quando o objetivo estiver atendido.

Antes de acrescentar uma etapa, agente, funcionalidade, documento, abstração ou operação, verificar se ela é necessária para cumprir o TR e produzir o FR. Se a missão já pode ser concluída sem esse acréscimo, não o fazer por padrão.

### Estado e limites

Diretriz conceitual/operacional aprovada pelo responsável em 2026-12-14. Não declara que existam métricas automáticas de consumo, limites técnicos implementados ou mecanismo de otimização já validado. Não reduz requisitos de segurança, autorização, integridade, qualidade ou aceite.

### Relações documentais

- [DEC-BCE-023 — Menos é mais: proporcionalidade, suficiência e uso consciente de recursos](../REGISTRO_DECISOES.md#dec-bce-023--menos-e-mais-proporcionalidade-suficiencia-e-uso-consciente-de-recursos).
- [DOM-06 §19.24 — TR como otimizador da solicitação, autonomia do BP e Oráculo evolutivo](#1924-tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo-2026-12-03).
- [Protocolo de recontextualização e continuidade](../../PROTOCOLO_RECONTEXTUALIZACAO.md).

## 19.27 SOFIA como sistema operacional do ecossistema MeshWave e evolução progressiva — 2026-12-16

**Classificação:** definição conceitual expressa pelo responsável. Atualiza o posicionamento institucional de SOFIA e a relação entre sistema, interface e produtos; não declara a arquitetura integral implementada.

### Definição e fronteiras

SOFIA é o **sistema operacional de todo o ecossistema MeshWave**. Sua denominação é Sistema de Orquestração Federada de Inteligências Artificiais, e sua função sistêmica é concentrar a camada cognitiva e orquestral: interpretar intenções, coordenar operações e integrar progressivamente os módulos e capacidades do ecossistema.

O **SCP (SofiaControlPanel) é a interface de interação do usuário com SOFIA**, não o sistema completo. A interface expõe e conduz a interação com o sistema operacional; não deve ser usada como sinônimo de SOFIA nem como limite de sua arquitetura.

A MeshWave possui também uma camada física/de infraestrutura, distinta da camada cognitiva e orquestral de SOFIA. A existência da visão integrada não significa que a infraestrutura física ou todos os mecanismos de orquestração já estejam implementados.

### Evolução progressiva de produto

A evolução comercial e funcional é incremental:

1. **SWE — primeiro produto comercial:** estágio inicial independente, focado em extração e consolidação de conteúdo externo na BBC. Não representa SOFIA completa nem sua interface final.
2. **SCP/interface de SOFIA com WE integrado:** estágio seguinte, em que o usuário passa a interagir com o sistema por sua interface e o Web Extractor integra-se ao fluxo.
3. **Agregação progressiva de módulos:** SCur, SVec, Oráculo e demais capacidades são incorporados por etapas, sem presumir que estejam todos disponíveis no primeiro estágio.

O SWE permanece um produto independente comercializável e pode também integrar SOFIA como componente. Sua evolução para componente integrado não elimina sua identidade de produto nem autoriza tratar módulos futuros como já existentes.

### AS-IS / TO-BE e limites

**AS-IS documental:** DOM-06 consolida evidências históricas de missões, agentes, API e persistência, com lacunas significativas de contrato, execução e implantação. A definição institucional acima foi expressa em 2026-12-16; não decorre de auditoria de código nesta atualização.

**TO-BE conceitual:** SOFIA opera como sistema operacional do ecossistema; SCP é sua interface; SWE é o primeiro produto comercial e componente inicial de extração/consolidação BBC; os demais módulos são agregados progressivamente.

Permanecem pendentes a arquitetura de integração entre SCP e o núcleo SOFIA, contratos de módulos, implantação, execução ponta a ponta, persistência e validação funcional. Não inferir que a definição de sistema operacional prove que o sistema esteja operacional.
