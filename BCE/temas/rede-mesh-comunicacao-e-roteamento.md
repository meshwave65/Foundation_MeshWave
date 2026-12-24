# Rede mesh, comunicação e roteamento do MeshWave

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `DOM-03` |
| Status | `REVISÃO` — síntese F2.3 com auditorias F3.3; protocolos e implementação não validados |
| Versão do documento | `0.2.0` |
| Última atualização | `2026-12-24` |
| Curador | `Manus — curadoria BCE MeshWave` |
| Confiança geral | Média para a existência das propostas e do histórico de decisões; baixa para implementação, interoperabilidade e operação em rede |
| Documento relacionado no índice | `BCE/INDICE_CURATORIAL.md` — DOM-03 |

## 1. Resumo executivo

As fontes de F2.3 descrevem uma rede mesh MeshWave como uma malha de nós móveis que descobre vizinhos, estabelece enlaces, encaminha dados e escolhe rotas com base em contexto geográfico, qualidade do enlace, reputação, latência, energia e eventualmente inferência bayesiana. A arquitetura aparece em várias formulações: Wi‑Fi Direct/Bluetooth para proximidade; Geohash, CLA e CPA para localização e cache; GSM/LTE/5G como hipótese de transporte de maior alcance; e roteamento preditivo com bandits adaptativos como proposta de otimização. Em 2026-12-24, o responsável pelo projeto relatou ter identificado um desenvolvimento independente de conexão mesh usando Raspberry Pi 4 e Wi‑Fi HaLow, com alcance informado de até 1,5 km entre dois equipamentos em visada direta. O relato ainda não veio acompanhado de fonte, identificação dos desenvolvedores ou evidência técnica examinável; permanece como oportunidade externa a investigar, não como capacidade comprovada da NECO.

O lote também preserva uma evolução arqueológica de interface Android para uma rede resiliente. A descoberta passiva foi considerada insuficiente; a proposta passou a incluir criação/conexão de grupo, `ClaCache` replicado, lista de sucessão, heartbeat, TTL e separação entre líder técnico e gateway. Contudo, os artefatos são transcrições, imagens de interface, relatórios e fragmentos; não há projeto Android, firmware, protocolo de mensagens, logs de tráfego, teste de dois nós, código de roteamento isolado ou deployment que permita reproduzir a rede.

**Estado da arte curatorial:** o MeshWave tem uma especificação e um conjunto de hipóteses técnicas coerentes em alguns pontos, mas ainda não há evidência suficiente para afirmar que descoberta, enlace, encaminhamento, roteamento, cache, fallback ou comunicação GSM/LTE funcionem em produção. Resultados e números exibidos em capturas são evidência de uma apresentação ou simulação alegada, não de uma rede operacional.

## 2. Escopo e limites

Entram neste documento descoberta de vizinhos, BLE, Bluetooth, Wi‑Fi Direct, Wi‑Fi HaLow, P2P, gestão de grupo, sockets, encaminhamento, cache de localização, CLA/CPA/Geohash, roteamento preditivo, métricas, fallback e alternativas de transporte como GSM/LTE, laser e Briar LAN; inclui-se também a avaliação de implementações independentes potencialmente integráveis ao ecossistema. Também entram o simulador visual e as evidências de troubleshooting Android quando ajudam a reconstruir decisões e lacunas.

Não entram a definição formal de identidade/DIDs, o modelo ARC/Bayes completo, a persistência de conhecimento, a implantação de hardware ou a segurança/LGPD em profundidade; esses temas são relacionados a DOM-04, DOM-05, DOM-07, DOM-11 e DOM-14. A fonte de laser é tratada como contexto de transporte alternativo, não como implementação MeshWave.

A análise não valida protocolos externos, não executa os aplicativos transcritos, não acessa links de ação ou redirecionadores opacos e não trata o título, o link, a captura ou um rótulo de “concluído” como prova de funcionamento.

## 3. Terminologia

| Termo | Definição adotada | Sinônimos/variações | Fonte |
|---|---|---|---|
| Vizinho | Nó detectável ou alcançável localmente por uma interface de rádio ou enlace P2P. | peer, dispositivo próximo | `KNOWLEDGE/filipe/20260422_165238_Criar interface para projeto no Android Studio - Manus/content.txt` |
| Group Owner | Papel técnico atribuído pelo Wi‑Fi Direct ao nó que cria/coordena um grupo. | líder do grupo, GO | mesma fonte; `.../165337_Como funciona a rede MeshWave_.../content.txt` |
| Lista de sucessão | Lista ordenada de nós candidatos a recriar o grupo quando o líder cai. | sucessão, eleição hierárquica | `.../165238.../content.txt` e `.../165337.../code_blocks.txt` |
| `ClaCache` | Cache compartilhado proposto para localização, membros e estado de sucessão. | cache de localização atual | `.../165238.../content.txt` |
| CPA | Cache Primário de Ativação; a fonte o apresenta como referência inicial e persistente do nó. | CP em algumas transcrições | `.../165238.../content.txt`; `.../165337.../content.txt` |
| CLA | Localização/Cache de Localização Atual ou níveis/células de uma representação geográfica. | camada/área CLA | `.../165701_Hierarquia de CLA.../content.txt`; `.../165509.../content.txt` |
| Geohash | Codificação espacial usada na fonte para localizar uma origem e gerar uma grade. | geohash de origem | `.../165509.../content.txt` |
| Roteamento preditivo | Seleção de rotas com contexto, histórico e modelos de aprendizado. | contextual bandit, Thompson Sampling | `.../171217_Roteamento Preditivo.../content.txt` |
| Fallback | Mudança para outra conectividade quando a malha principal não consegue transportar o tráfego. | celular, LEO, gateway externo | `BCE/temas/arquitetura-geral-e-implantacao.md` |
| GSM mesh | Hipótese de usar rádio GSM/LTE/5G como transporte de longo alcance entre nós que executariam protocolos de malha. | rede celular ad hoc, MANET celular | `.../174924_Capacidade de uma rede GSM Mesh.../content.txt` |
| Wi‑Fi HaLow | Tecnologia Wi‑Fi baseada em IEEE 802.11ah, voltada a conectividade sub-GHz e cenários de maior alcance/baixo consumo; suas capacidades concretas dependem de região, banda, potência, antenas, largura de canal, topologia e implementação. | 802.11ah, HaLow | Relato externo recebido pelo responsável em 2026-12-24; documentação técnica e artefatos do experimento ainda não fornecidos. |

As siglas CLA, CPA e MCP não têm contrato normativo único no lote. Em particular, não foi confirmado que a imagem CLA seja uma codificação Geohash, nem que “CP” e “CPA” sejam sempre o mesmo componente.

## 4. Estado da arte atual

### 4.1 Capacidades e comportamento descritos

O fluxo pretendido é: um nó identifica uma necessidade de comunicação; descobre ou consulta vizinhos; cria ou ingressa em um grupo; mantém o estado local e o cache; escolhe o próximo salto; retransmite dados; e usa um gateway ou transporte alternativo quando necessário. Em uma formulação, a consulta começa em um cache primário e aponta para a localização atual do nó, reduzindo flooding. Em outra, a origem Geohash define a célula `(0,0)` e uma grade de CLAs ao redor é gerada para exploração visual.

A proposta Android distingue descoberta passiva de formação de rede. `discoverPeers` apenas escuta; a rede precisaria procurar um grupo existente, conectar-se a ele ou criar um novo. O papel de Group Owner é tratado como uma limitação técnica do Wi‑Fi Direct, não como o gateway obrigatório. Um nó cliente ou líder, especialmente com melhores recursos, poderia servir como gateway segundo métricas de custo/benefício.

### 4.2 Componentes e responsabilidades

| Componente | Responsabilidade proposta | Estatuto nesta revisão |
|---|---|---|
| Rádio Bluetooth/BLE | Descoberta ou enlace local de baixo consumo. | Especificado como alternativa; nenhum log de descoberta ou teste anexado. |
| Wi‑Fi Direct/P2P | Criação de grupo, conexão entre peers e troca inicial por sockets. | Protótipo alegado/histórico; código e teste físico ausentes. |
| `ClaCache` | Replicar membros, localização e sucessão; apoiar recuperação após falha. | Especificação/proposta; esquema, consistência e atualização não definidos. |
| Geohash/CLA/CPA | Indexar região, origem e caminho de busca. | Proposta visual e de aplicação; sem regra formal que ligue todos os termos. |
| Roteador preditivo | Selecionar rotas por latência, perda, fila, energia e contexto. | Modelo conceitual; fragmentos não demonstram execução. |
| GSM/LTE/5G | Transporte hipotético de longo alcance e maior capacidade. | Hipótese de engenharia; não há prova de comunicação direta entre aparelhos. |
| Wi‑Fi HaLow + Raspberry Pi 4 | Enlace mesh relatado entre dois equipamentos, com alcance informado de até 1,5 km em visada direta. | Relato externo recebido em 2026-12-24; sem nome dos desenvolvedores, repositório, esquema, configuração, logs, vídeo ou teste independente anexados. Não confirmado pela NECO. |
| Gateway | Oferecer saída para rede tradicional, satélite ou outro domínio. | Requisito/proposta; política de seleção e fallback não especificadas. |
| Simulador | Demonstrar topologia, métricas e ajustes de número de dispositivos. | Protótipo visual alegado em E03-09; ID-229 mostra um anexo Python e um fragmento incompleto, mas o fonte não está no pacote auditado e a análise foi interrompida. Não confirma visualização exclusiva nem encaminhamento. |

### 4.3 Interfaces, entradas e saídas

As interfaces transcritas incluem `discoverPeers`, `createGroup`, `connect`, `BluetoothSendReceiveThread`, `TcpSendReceiveThread`, `P2PSendReceiveThread`, `updateCacheLocal()` e um `Handler` Android. São referências de implementação histórica e de troubleshooting, não contratos de API publicados. A proposta Geohash inclui uma rota HTTP `/api/generate_manual_grid`, recebe `geohash_origem`, `raio_x` e `raio_y`, decodifica a origem e retorna células com Geohash, coordenadas e limites; o código está somente na transcrição, não em um projeto anexado.

Entradas sugeridas para o roteador são latência, perda de pacotes, filas, carga prevista, bateria, reputação, capacidade de processamento/armazenamento, qualidade do sinal, custo e disponibilidade de gateway. Nenhum esquema versionado, unidade, janela temporal, limiar, função de custo completa ou formato de mensagem foi confirmado.

### 4.4 Requisitos, restrições e premissas

As fontes exigem, como intenção de projeto, ausência de ponto único de falha, prioridade à experiência do usuário, preservação da identidade e capacidade de operar com nós móveis e intermitentes. A proposta GSM/LTE adiciona sincronização de tempo/frequência, coordenação de espectro, energia e processamento como restrições críticas. A proposta Wi‑Fi Direct depende de resolver a morte do grupo quando o Group Owner sai. A proposta de cache depende de consistência, heartbeat e expiração, todos ainda sem parâmetros verificáveis.

### 4.5 O que está implementado, prototipado ou apenas proposto

- **Implementado e verificável no repositório BCE:** nenhum componente de rede deste lote; os arquivos brutos são históricos e não foram alterados.
- **Código transcrito:** há trechos extensos de Flask/JavaScript para uma grade Geohash, instruções Java/Android e fragmentos de simulador; não são arquivos de um build reproduzível.
- **Protótipo alegado:** há relatos de aplicativo v1.05, simulador publicado e relatório PDF com gráficos. Não há APK, repositório correspondente, dependências completas, logs, hashes, dataset ou teste independente anexado.
- **Especificado:** sucessão, `ClaCache`, separação líder/gateway, busca CP→CLA, bandits contextuais, recompensa por latência/perda e hipótese GSM mesh.
- **Hipótese:** comunicação direta GSM/LTE sem infraestrutura de operadora, alcance de quilômetros entre aparelhos e capacidade de formar uma infraestrutura celular autônoma.
- **Relato externo não verificado:** experimento atribuído a desenvolvedores independentes com Raspberry Pi 4 e Wi‑Fi HaLow, conectando dois equipamentos em mesh a até 1,5 km em visada direta. Não há evidência primária anexada; portanto, não classificar como implementação da NECO, benchmark validado ou prova de roteamento multi-salto.
- **Não confirmado:** fallback, interoperabilidade BLE/Wi‑Fi Direct/GSM, Geohash como base da CLA, sincronização de cache, roteamento efetivo, segurança do encaminhamento e resiliência em partições.

## 5. Arquitetura e modelo conceitual

```mermaid
flowchart LR
    APP[Aplicação] --> DISC[Descoberta de vizinhos]
    DISC --> LINK[Enlace local<br/>BLE · Wi-Fi Direct · hipótese GSM/LTE]
    LINK --> CACHE[ClaCache / estado do grupo]
    CACHE --> ROUTE[Seleção de rota<br/>CLA · CPA · Geohash · métricas]
    ROUTE --> FWD[Encaminhamento por saltos]
    FWD --> GW[Gateway ou fallback]
    ROUTE -. contexto .-> ML[Roteamento preditivo]
    ML -. decisões .-> ROUTE
    CACHE -. sucessão/heartbeat/TTL .-> LINK
```

Este diagrama é uma síntese BCE. A relação entre CLA, CPA e Geohash é inferida de fontes que usam os termos em conjunto, mas a correspondência formal não foi encontrada. A camada de rádio, o plano de controle, a persistência do cache e o formato do pacote continuam sem especificação operacional.

Um modelo de estados mínimo é sugerido pelas fontes: `SEM_GRUPO → DESCOBRINDO → CONECTANDO → CONECTADO → ENCAMINHANDO`; em falha, `CONEXÃO_PERDIDA → ELEGENDO_SUCESSOR → RECRIANDO_GRUPO` ou `FALLBACK`. Esses estados são uma reconstrução curatorial, não estados publicados no código.

## 6. Fluxos e casos de uso

### 6.1 Descoberta e formação de grupo

Pré-condição: rádio e permissões disponíveis. O nó tenta descobrir peers. Se existir grupo com o identificador esperado, conecta-se; caso contrário, cria grupo. O resultado esperado é uma vizinhança com troca de estado por socket. A evidência é a narrativa Android, mas não há log de descoberta, endereço, handshake ou teste entre dois aparelhos.

### 6.2 Recuperação do Group Owner

Pré-condição: grupo conectado e `ClaCache` replicado. Heartbeats detectam ausência do líder; a lista ordenada por reputação escolhe o próximo nó; TTL evita espera indefinida; o sucessor tenta recriar o grupo. O resultado é a continuidade da malha sem o criador original. Trata-se de proposta sem algoritmo de eleição, autoridade de escrita do cache, prevenção de duas eleições simultâneas ou prova de execução.

### 6.3 Busca por localização

A aplicação explora uma cidade ou recebe um Geohash de origem, que é decodificado para latitude/longitude; uma grade é gerada e cada célula recebe coordenadas. Em uma arquitetura de rede, a busca CP→CLA pretende apontar para a localização atual e reduzir flooding. A fonte Geohash traz código transcrito, mas a imagem principal mostra instruções de implantação HTTPS, não uma execução de roteamento.

### 6.4 Escolha de rota preditiva

O contexto pode incluir latência, perda, filas, carga e energia. A proposta de recompensa é `w1 * (1 / latência_normalizada) + w2 * (1 - taxa_perda_pacotes)`. Contextual Bandits com Thompson Sampling fariam exploração/exploração; versões federadas ou por cluster são sugeridas. Não há definição dos braços, prior, atualização posterior, janela de observação, pesos, tratamento de dados ausentes ou comparação reproduzível.

### 6.5 Fallback e gateway

Se o caminho mesh não atender ao objetivo, um nó com conectividade externa poderia atuar como gateway, ou a rede poderia usar celular, satélite/LEO ou outro enlace. A fonte não define prioridade, consentimento, custo, segurança, política de retorno à malha, requisitos de operadora ou comportamento offline. Logo, fallback é intenção arquitetural, não fluxo confirmado.

## 7. Código, algoritmos e parâmetros

Os blocos de Geohash transcrevem uma aplicação Flask com `pygeohash`, geração por polígono/raio, conversão da célula para coordenadas de grade e exportação Excel. O JavaScript usa Leaflet, aceita uma origem como `6gyf7k` e exibe células. Isso é evidência de uma proposta de ferramenta geográfica; não demonstra que a aplicação esteja no repositório, compilada ou ligada à rede mesh.

Os blocos Android registram correções de `Handler`, passagem de `MainActivity` e `List<String>` ao `P2PSendReceiveThread`, e chamadas a `updateCacheLocal()`. Também registram erros de símbolos, construtor e dependências. Não há fontes completas das classes, `AndroidManifest`, Gradle, versão de SDK, teste de instalação ou build final.

O modelo de roteamento preditivo tem uma função de recompensa textual e menções a Thompson Sampling, calibração, commit-reveal, nonce, criptografia homomórfica, ZKP e testbeds FABRIC/COSMOS. O conjunto não contém implementação correspondente; o `code_blocks.txt` registra fórmulas/labels e um bloco de simulação que chama `run_simulation`, sem o módulo completo.

A fonte de erro `ch.hsr.geohash` registra problemas de dependência e de integração entre threads Android. A correção proposta é passar referências explícitas, limpar e reconstruir, mas a sessão termina sem resultado de build. O título não prova que a biblioteca Geohash seja a causa única nem que a correção tenha sido aplicada.

F3.3/ID-229 acrescenta uma captura da tarefa Manus Lite com um anexo chamado `meshwave_simulator.py` (19,67 KB na interface) e um excerto truncado que compara um nó candidato ao nó de destino. O arquivo `.py` completo não consta dos quatro artefatos do contato; a transcrição afirma que a análise foi interrompida a pedido do usuário. O estado “Reprodução da tarefa Manus concluída” não é resultado de execução do simulador. Sem fonte completa e contexto, o excerto não comprova encaminhamento nem permite avaliar se o simulador é apenas visual.

F3.3/ID-206 acrescenta uma interface visual de configuração de simulação MeshWave: grade de CPAs 10×10, usuários, raio, TTL, etapas, tentativas e perfis de mobilidade. A captura mostra o botão “Executar Simulação”, mas não mostra saída, topologia executada, tráfego, métricas ou logs. A transcrição repete uma configuração Vite/React/Tailwind incompleta e rótulos de reprodução; não contém o simulador Python, o projeto React completo ou dependências. Portanto, ID-206 é interface/replay com código transcrito parcial, não implementação verificável.

F3.3/ID-262 registra alegações de correção de endpoints, recompilação e redeploy do simulador, com teste narrado em grade 5×8: 40 CPAs, 280 usuários, 10 etapas e CSV dinâmico. `img_000.jpg` mostra uma aba de resultados com esses números e uma prévia de CSV contendo linhas `SUCESSO` e saltos de rota. Entretanto, não há código, commit, versão, logs, CSV completo ou requisições/respostas; `code_blocks.txt` está vazio na prática. A própria transcrição repete que os resultados não se refletem graficamente nas rotas e termina com créditos esgotados. ID-262 é interface/replay com resultados alegados e conflito interno, não implementação verificável.

F3.3/ID-120 registra um frontend PWA Vite + Vue destinado a selecionar e executar simuladores. A fonte afirma ajustes de hosts permitidos e reinícios do frontend, mas o usuário relata tela branca persistente no iPhone; `img_000.jpg` mostra o navegador móvel sem interface. `FULL.png` registra diagnóstico, validação pendente e sugestões de console/logs/build de produção. `code_blocks.txt` contém apenas a saída de inicialização do Vite 6.3.5, sem componentes, configuração, dependências, backend, logs ou build. ID-120 é replay de diagnóstico de interface com falha observada, não simulador executável nem evidência de encaminhamento.

F3.3/ID-117 registra a criação de um atalho `.desktop` chamado “Simulador de Rede”, cujo comando aponta para `~/Desktop/simulation_app/run_simulator_ubuntu.sh`. A captura mostra instruções sobre o ícone, o terminal e o caminho do script, além do estado visual de tarefa concluída. O pacote não contém o script, o diretório `simulation_app`, código do simulador, dependências, logs ou resultados. O bloco `.desktop` é configuração de lançamento/replay, não prova de execução de roteamento ou encaminhamento.

F3.3/ID-117-R1 acrescenta o conteúdo recuperado do launcher Bash apontado pelo atalho. O script verifica `requirements.txt` e `src/`, cria/reutiliza `venv`, instala dependências, inicia `src/main.py` como Flask em `127.0.0.1:5000`, grava `flask_server.log` e abre o navegador. Isso materializa a lógica do launcher e especifica os artefatos esperados, mas não fornece o projeto Flask, `requirements.txt`, `src/main.py`, dados, logs, versão, commit ou resultados. O script não foi executado; portanto, a nova evidência eleva a descrição do launcher, não a confirmação do simulador ou do encaminhamento.

F3.3/ID-245, apesar do título “Desenvolvimento de Simuladores Web”, registra principalmente a organização alegada de uma base de conhecimento com READMEs placeholder, diretórios documentais, histórico de conversas e um ZIP exibido na interface. O pacote auditado não contém o ZIP, os READMEs, projeto web, código de simulador, dependências, versão, commit, build, logs ou resultados. `code_blocks.txt` é apenas uma listagem transcrita de caminhos/compactação e `FULL.png` é interface/replay. ID-245 é organização editorial e ausência crítica, não implementação de simulador ou evidência de encaminhamento.

F3.3/ID-246 registra a proposta de um portal colaborativo MeshWave com abas de Arquitetura, Roteamento, Tecnologias, Segurança, Simulador, Documentação, Downloads e Comunidade. A transcrição repete o plano e relata organização de materiais e criação de layout, mas a tarefa é interrompida repetidamente por contexto/créditos e aparece com indicador 4/9. `code_blocks.txt` contém apenas um fragmento repetido de alternância de abas em HTML/JavaScript; não há projeto completo, dependências, build, URL, logs, simulador ou resultado de encaminhamento. ID-246 é proposta de portal/interface-replay e protótipo incompleto, não implementação verificável.

F3.3/ID-248 registra uma tentativa de integrar um simulador em página web por meio de um projeto Android `meshwave_android_prototype`. O build falha repetidamente porque o plugin `com.android.application` versão `8.2.0` não é encontrado; a fonte sugere corrigir estrutura de pastas, rede/proxy, cache e modo offline, mas não apresenta compilação bem-sucedida nem APK. `FULL.png` mostra `BUILD FAILED` e a etapa 7/7 interrompida. `code_blocks.txt` contém apenas caminhos, mensagens Gradle e um trecho parcial de `build.gradle`. ID-248 é diagnóstico de build/protótipo não compilado, sem simulador web ou encaminhamento verificável.

## 8. Evidências e fontes

| Evidência | Tipo | Caminho relativo | O que sustenta | Limitações |
|---|---|---|---|---|
| E03-01 | texto/código transcrito | `KNOWLEDGE/info/20260422_165509_Aplicação Local para Mapeamento de Regiões por Geohash - Manus/` | Origem Geohash, grade, endpoints e UI Leaflet propostos | Código está em transcrição; imagens não mostram a geração da grade; sem build ou deployment verificável |
| E03-02 | texto/imagem | `KNOWLEDGE/info/20260422_165701_Hierarquia de CLA Continental e Roteamento - Manus/` | Referência visual de células, regiões, vértices e polígonos | `previous_task_context.md` citado não está anexado/localizado; sem legenda, CRS, algoritmo ou dados-fonte |
| E03-03 | texto/código transcrito | `KNOWLEDGE/info/20260422_170852_Prosseguimento no Projeto Android Bluetooth - Manus/` | Correção pendente de XML e continuidade de contexto Android | Não prova Bluetooth funcionando nem APK/build |
| E03-04 | texto/código/imagem | `KNOWLEDGE/info/20260422_171217_Roteamento Preditivo com Autenticação Contextual e Inferência Bayesiana - Manus/` | Bandits, recompensa, métricas, ARC e plano de testbed | Predominantemente análise e sugestões; sem artefatos executáveis |
| E03-05 | texto/código/imagem | `KNOWLEDGE/filipe/20260422_165238_Criar interface para projeto no Android Studio - Manus/` | Descoberta ativa, Group Owner, `ClaCache`, sucessão, heartbeat, gateway e erros | Relato/transcrição; a afirmação de compilação não tem APK, log ou commit associado |
| E03-06 | texto/código/link | `KNOWLEDGE/filipe/20260422_165337_Como funciona a rede MeshWave_ - Manus/` | Diário v1.05, intenção de testar dois dispositivos e simulação cancelada | Link de ação e histórico incompleto; código de simulação não está anexado como projeto |
| E03-07 | texto/código/link/imagem | `KNOWLEDGE/dinecy/20260422_171406_Análise do Ciclo de Vida do Plugin de LAN no Briar - Manus/` | Relato de pesquisa/upload de relatório sobre Briar LAN | Não contém o código-fonte do plugin; o histórico menciona material sensível, omitido desta BCE |
| E03-08 | texto/código/link/imagem | `KNOWLEDGE/iury/20260422_162042_Estudo ou tecnologia para envio de dados por laser - Manus/` | Alternativa óptica e seus problemas de alinhamento, acoplamento e atenuação | `content.txt` é praticamente vazio/repetitivo; imagem traz contexto de estudo, não integração MeshWave |
| E03-09 | texto/código/link/imagem | `KNOWLEDGE/iury/20260422_162120_Criar site com simulador de rede mesh - Manus/` | Simulador visual com ajuste de número de dispositivos e alegação de testes local/publicado | Não valida rádio, protocolo, nós reais ou resultados de encaminhamento |
| E03-10 | texto/imagem | `KNOWLEDGE/johann/20260422_174924_Capacidade de uma rede GSM Mesh sem antenas - Manus/` | Hipótese GSM/LTE/5G como transporte, alcance, energia, espectro, sincronização e Fog/Edge | A própria fonte chama o cenário de hipotético; números de alcance são teóricos e não medidos |
| E03-11 | texto/código/imagem | `KNOWLEDGE/mateus/20260422_174421_Package ch.hsr.geohash does not exist error - Manus/` | Erros de integração de threads, Handler, peers e `updateCacheLocal` | Título e conteúdo divergem; build termina sem confirmação |
| E03-12 | texto/código/link/imagem | `KNOWLEDGE/omaci2008/20260422_172337_Roteamento preditivo com genes recessivos e aplicação bayesiana - Manus/` | Relato de relatório atualizado, latência, Geohash, gráficos de latência/sucesso/falsos positivos/negativos | PDF não está entre os artefatos do conjunto; gráficos não têm dataset, código ou protocolo experimental |
| E03-13 | texto/código truncado/imagem | `KNOWLEDGE/meshwave65/20260422_meshwave simulator script - Manus/` | Captura de anexo `meshwave_simulator.py` (19,67 KB na interface), fragmento de comparação candidato/destino e tarefa de análise interrompida | O `.py` não está no pacote; o excerto está truncado; sem versão, commit, dependências, dados, testes, logs ou evidência de execução/encaminhamento. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID229.md`. |
| E03-14 | interface/replay e código transcrito parcial | `KNOWLEDGE/meshwave65/20260422_Desenvolvimento de simulador - Manus/` | Formulário visual de parâmetros para CPAs, usuários e mobilidade e fragmento Vite/React/Tailwind | Não há simulador Python, projeto completo, versão, commit, dependências, dados, testes, logs, saída ou evidência de encaminhamento. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID206.md`. |
| E03-15 | interface/replay, imagem de resultados e alegação de redeploy | `KNOWLEDGE/omaci2008/20260422_172245_Inconsistências nos Resultados do Simulador e Código-Fonte - Manus/` | Captura de resultados com 40 CPAs, 280 usuários, 10 etapas e prévia CSV; transcrição de correção de endpoints e teste 5×8 | Sem código, commit, versão, logs, CSV completo, requisições/respostas, gráfico de rotas ou reprodução independente; a fonte registra conflito entre tabela e visualização. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID262.md`. |
| E03-16 | replay de diagnóstico PWA/interface com falha observada | `KNOWLEDGE/info/20260422_175707_É possível criar um app para simuladores_ - Manus/` | Frontend Vite + Vue, tentativa de ajuste de hosts, endereço de dev e diagnóstico de tela branca em iPhone | Apenas saída Vite; sem projeto Vue, build, logs, backend, testes de simulador, gráficos ou reprodução; validação ficou pendente. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID120.md`. |
| E03-17 | configuração/replay de inicialização local | `KNOWLEDGE/info/20260422_175452_Como criar um simulador gráfico com execução simplificada - Manus/` | Atalho `.desktop` “Simulador de Rede” com comando para `run_simulator_ubuntu.sh` e terminal visível | Script, diretório, código, dependências, logs e saída não estão no pacote; “Tarefa concluída” refere-se à criação/entrega do atalho. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID117.md`. |
| E03-18 | launcher Bash recuperado / configuração de execução | `BCE/fontes/anexos/F3.3-ID117-R1/pasted_content.txt` | Verifica estrutura do projeto, prepara `venv`, instala requirements, inicia `src/main.py` via Flask na porta 5000 e grava log | Não contém o projeto, `requirements.txt`, `src/main.py`, script do simulador, dados, logs, versão, commit ou resultado; não executado. Ver `BCE/fontes/CLASSIFICACAO_F3_3_ID117_R1.md`. |

Os `links.txt` incluem links de ação, redirecionadores e um destino de relatório externo. Eles foram registrados como referências declaradas, sem seguir endpoints de ação ou reproduzir parâmetros opacos. A fonte Briar menciona token inválido/novo token em seu histórico; nenhum valor foi copiado. O material sensível deve ser rotacionado/revogado se algum valor real ainda estiver presente fora desta síntese.

## 9. Evolução arqueológica

| Período/versão | Formulação/estado | Mudança | Motivo/evidência | Resultado |
|---|---|---|---|---|
| Primeira UI Android | Tela centrada em créditos/reputação | Mudança para conectividade, peers e ações | Diário de bordo transcrito | Interface passou a representar a rede, sem prova de runtime |
| Iterações Android | Descoberta passiva e atualização de lista | Inclusão de criação/conexão ativa de grupo | Peers não apareciam em testes relatados | Requisito de ação ativa; implementação não anexada |
| v1.05 declarada | Group Owner como líder técnico | `ClaCache`, sucessão, heartbeat e TTL | Limitação do Wi‑Fi Direct e risco de ponto único de falha | Arquitetura proposta; teste em dois dispositivos ficou como próximo passo |
| Formulação Geohash | Origem por latitude/longitude | Origem passa a ser um Geohash e grade de CLAs | Melhoria de usabilidade descrita na fonte Geohash | Código transcrito; sem vínculo demonstrado com roteamento de pacotes |
| Roteamento preditivo | Seleção contextual com latência/perda | Bandits adaptativos, clusters e calibração | Relatórios e análises conceituais | Algoritmo e resultados não reproduzíveis no conjunto |
| Hipótese GSM mesh | Celular dependente de ERB | Rádio celular como transporte de nós ad hoc | Discussão de alcance e autonomia | Hipótese de futuro; desafios de espectro, sincronização e energia permanecem |
| Simulador | Interface interativa | Ajuste de dispositivos e dashboard | Captura e relato de testes local/publicado | Demonstração visual alegada; não valida a rede física |
| Auditoria F3.3/ID-229 (2026-10-27; prefixo do caminho bruto: 2026-04-22) | Tarefa Manus Lite para analisar `meshwave_simulator.py` | Análise interrompida a pedido do usuário; a interface mostra a reprodução da tarefa concluída | `content.txt`, `code_blocks.txt`, `FULL.png` | Apenas anexo anunciado e excerto incompleto; não é evidência de execução do simulador nem resolve se há encaminhamento |
| Auditoria F3.3/ID-206 (2026-10-28; prefixo do caminho bruto: 2026-04-22) | Desenvolvimento de interface de simulador e geração de imagens | Formulário visual com parâmetros de CPAs, usuários e mobilidade; transcrição Vite repetida; nenhum resultado executado | `content.txt`, `code_blocks.txt`, `FULL.png`, `img_000.jpg` | Interface/replay e código parcial; sem fonte Python/React completo, versão, dependências, testes, dados ou logs |
| Auditoria F3.3/ID-262 (2026-10-28; prefixo do caminho bruto: 2026-04-22) | Inconsistências entre resultados do simulador e código-fonte | Alegações de endpoints corrigidos, redeploy e teste 5×8; imagem mostra resultados tabulares, enquanto a transcrição registra falha gráfica recorrente e créditos esgotados | `content.txt`, `code_blocks.txt`, `FULL.png`, `img_000.jpg`, `links.txt` | Interface/replay e resultado alegado; sem código, commit, logs, CSV completo, gráfico de rotas ou reprodução independente |
| Auditoria F3.3/ID-120 (2026-10-28; integração publicada em 2026-10-31; prefixo do caminho bruto: 2026-04-22) | Possibilidade de criar app para simuladores; diagnóstico de PWA Vite + Vue | Host allowlist alegadamente ajustado, servidor Vite iniciado e frontend entregue para validação; captura móvel mostra tela branca persistente e replay termina aguardando usuário | `content.txt`, `code_blocks.txt`, `FULL.png`, `img_000.jpg`, `links.txt` | Sem código Vue, configuração, dependências, build de produção, logs, backend, teste de simulador ou resultado; não confirma execução nem encaminhamento |
| Auditoria F3.3/ID-117 (2026-10-31; prefixo do caminho bruto: 2026-04-22) | Criação de atalho para simulador gráfico de rede | `.desktop` declara comando para `~/Desktop/simulation_app/run_simulator_ubuntu.sh`; captura mostra instruções e tarefa concluída | `content.txt`, `code_blocks.txt`, `FULL.png`, `links.txt` | Sem script, diretório, fonte, dependências, logs, dados ou execução; não confirma simulador nem encaminhamento |
| Auditoria F3.3/ID-245 (2026-11-03; prefixo do caminho bruto: 2026-04-22) | Desenvolvimento de Simuladores Web / organização de base de conhecimento | READMEs placeholder, diretórios documentais, histórico de conversas e ZIP alegado na interface; sem pacote recuperável ou simulador | `content.txt`, `code_blocks.txt`, `FULL.png`, `links.txt` | Organização editorial/interface-replay com ruído e ausência crítica; sem projeto web, código, versão, dependências, testes, logs ou encaminhamento |
| Auditoria F3.3/ID-246 (2026-11-03; prefixo do caminho bruto: 2026-04-22) | Desenvolvimento de Simuladores para Web / portal colaborativo MeshWave | Plano de portal com abas, coleta de materiais e layout visual; indicador 4/9 e interrupções; fragmento de JavaScript para abas | `content.txt`, `code_blocks.txt`, `FULL.png`, `links.txt` | Proposta/interface-replay e protótipo incompleto; sem projeto, dependências, build, URL, logs, simulador, testes ou encaminhamento |
| Auditoria F3.3/ID-248 (2026-11-03; prefixo do caminho bruto: 2026-04-22) | Desenvolvimento de Simuladores Integrados em Página Web / projeto Android | Falha repetida do plugin `com.android.application:8.2.0`; sugestões de mover pasta, corrigir Gradle, rede/cache e modo offline; sem APK | `content.txt`, `code_blocks.txt`, `FULL.png`, `links.txt` | Diagnóstico de build e protótipo não compilado; sem projeto completo, código web, simulador, logs, testes ou encaminhamento |

## 10. Decisões tomadas

No âmbito do produto, as fontes registram como decisões ou direcionamentos históricos: abandonar descoberta passiva como mecanismo suficiente; criar/conectar grupos; manter sucessão no `ClaCache`; desacoplar Group Owner de gateway; usar reputação como critério futuro de sucessão; e buscar por Geohash em vez de exigir latitude/longitude no modo manual.

Nesta BCE, essas afirmações são classificadas como **decisões de design registradas na conversa**, não como decisões vigentes de implementação, porque não têm autoridade, versão, commit, critérios de aceite ou teste correspondente. As decisões de governança da curadoria permanecem em `BCE/REGISTRO_DECISOES.md`; nenhuma nova decisão BCE foi necessária para manter DOM-03 como documento único.

## 11. Alternativas, descartes e ideias não adotadas

A descoberta passiva foi considerada insuficiente para formar a malha. A eleição em tempo real foi substituída, no relato, por lista de sucessão pré-ordenada, embora o mecanismo de atualização e consenso não exista. O Group Owner não foi aceito como gateway obrigatório. A entrada manual por latitude/longitude foi substituída na ferramenta Geohash por um código de origem.

Bluetooth/Wi‑Fi Direct aparecem como alternativas locais de menor alcance; GSM/LTE/5G aparece como alternativa de maior alcance; laser/fibra aparece como estudo de transporte especializado. Nenhuma alternativa foi descartada com experimento comparativo. LEO, infraestrutura celular tradicional e gateways externos permanecem possibilidades de fallback, não contratos adotados.

A ideia de roteamento quântico, quando aparece no roadmap arquitetural, não é tratada aqui como capacidade do roteador. Também não se promove a imagem CLA a Geohash, nem se converte o desenho em algoritmo sem legenda e dados-fonte.

## 12. Otimizações, correções e melhorias

As otimizações propostas incluem cache por área para reduzir flooding, busca CP→CLA, seleção de rota por latência/perda/energia, bandits por cluster, heartbeat/TTL, divisão de tarefas entre nós ociosos e separação do gateway. Elas são melhorias de design, não resultados medidos.

As correções Android registradas atacam recursos XML ausentes, referências de UI antigas, passagem de `Handler` e `peers` para threads e chamada qualificada de `updateCacheLocal()`. Os próprios históricos registram novos erros de construtor e sessão interrompida; portanto, o resultado final permanece não confirmado.

## 13. Conflitos e incertezas

| ID | Questão | Fontes em conflito | Impacto | Resolução/ação |
|---|---|---|---|---|
| C03-D03 | Descentralização completa convive com Group Owner, gateway e possível controlador/edge. | `165238`, `165337`, DOM-02 | Pode haver ponto único de falha ou dependência externa. | Definir plano de controle distribuído, eleição, partições e operação sem gateway. |
| C07-D03 | A imagem CLA pode ser confundida com Geohash ou grade executável. | `165701`, `165509`, `omaci2008/172337` | Risco de inferir coordenadas, vizinhança e rota inexistentes. | Recuperar a planilha/contexto citado e publicar legenda, CRS, algoritmo e teste. |
| C08-D03 | Fallback celular/LEO/gateway não tem prioridade nem condição de acionamento. | DOM-02, `165238`, `174924` | Afeta custo, autonomia, privacidade e disponibilidade. | Definir máquina de estados, política de seleção e retorno à malha. |
| C11-D03 | “Compila sem erros”/“funcional” aparece junto a erros e testes futuros; ID-229 mostra anexo e código truncado, e ID-206 mostra interface de simulação com configuração Vite incompleta. | `165238`, `170852`, `174421`, ID-229, ID-206 | Rótulos de tarefa, interface e presença de código podem ser confundidos com execução funcional do app/simulador. | Exigir fonte completa, versão/commit, build ou execução reproduzível, dados, logs e teste físico. |
| C12-D03 | Alcance GSM de quilômetros é apresentado como capacidade teórica e como viabilidade futura. | `174924`, DOM-02 | Números podem ser lidos como desempenho medido. | Marcar como hipótese; medir com SDR/hardware autorizado e cenário definido. |
| C13-D03 | Gráficos de roteamento parecem resultados, mas não têm experimento reproduzível. | `omaci2008/172337`, `171217` | Pode promover ilustração ou simulação alegada a benchmark. | Localizar PDF/dataset/código, parâmetros, seed, baseline e logs. |
| C14-D03 | CLA, CPA, CP e localização atual alternam sem glossário formal. | `165701`, `165509`, `165238`, `165337` | Interfaces e cache podem ser incompatíveis. | Criar glossário normativo e esquema versionado. |
| C15-D03 | O conteúdo laser é vazio, enquanto a imagem representa estudo técnico. | `162042` | A relevância e o nível de detalhe não podem ser inferidos do título. | Tratar como contexto externo até recuperar fonte textual original. |

## 14. Lacunas e questões em aberto

1. Onde está o projeto Android, com versão, Gradle, dependências, permissões, APK e commit da v1.05?
2. Existe um teste de dois ou mais dispositivos que demonstre descoberta, criação de grupo, conexão e troca de dados por sockets?
3. Qual é o formato e a autoridade de escrita do `ClaCache`? Como são resolvidas concorrência, partição, replay, churn e TTL?
4. Qual é a definição formal de CLA, CPA e Geohash, e como a imagem colorida se relaciona com cada uma?
5. Qual algoritmo escolhe o próximo salto e como mede latência, perda, bateria, reputação, fila e qualidade de sinal?
6. Quais são os braços, priors, pesos, janelas e critérios de exploração/exploração do roteamento preditivo?
7. Há dataset, seed, baseline e logs para os gráficos de latência, sucesso, falsos positivos e falsos negativos?
8. Wi‑Fi Direct, Bluetooth, BLE, GSM/LTE/5G e D2D compartilham qual envelope de pacote, MTU, segurança e descoberta?
9. É tecnicamente possível e autorizado usar rádios celulares de aparelhos comerciais para comunicação direta sem ERB? Qual hardware/SDR e modo regulatório seriam necessários?
10. Como se resolvem sincronização de tempo/frequência, espectro, interferência, potência e bateria na hipótese GSM mesh?
11. Qual é a política formal de gateway/fallback, incluindo consentimento, privacidade, custo, retorno e comportamento sem conectividade externa?
12. O simulador publicado é apenas visual ou implementa encaminhamento; onde estão seus fontes, versão, testes e dados? ID-229 mostra na interface um anexo `meshwave_simulator.py` de 19,67 KB e um fragmento truncado, mas o arquivo completo não integra o pacote; a análise foi interrompida. ID-206 mostra uma interface de parâmetros para CPAs, usuários, raio, TTL, etapas e mobilidade, mas não contém o projeto, o simulador Python, saída ou logs. ID-262 mostra resultados tabulares alegados (40 CPAs, 280 usuários, 10 etapas e CSV com `SUCESSO`) e afirma correção de endpoints/redeploy, mas não fornece código, commit, logs, CSV completo ou gráfico de rotas; a fonte registra que a visualização gráfica continua inconsistente. ID-245 adiciona somente uma alegação de base documental/ZIP e nenhum artefato de simulador. ID-246 acrescenta um plano de portal colaborativo, um fragmento de abas e um replay interrompido, sem simulador ou encaminhamento. ID-248 acrescenta somente um projeto Android que não compila por falha de resolução do plugin Gradle e não entrega APK. Localizar o fonte auditável com versão/commit, dependências, entradas, testes, dados, logs e saída gráfica. Estados de reprodução, interfaces, ZIPs alegados, builds falhos e resultados não confirmam implementação ou encaminhamento.
13. O relatório Briar foi realmente publicado e qual é o conteúdo técnico do plugin; o material sensível histórico foi revogado?
14. Onde estão os arquivos `previous_task_context.md`, planilhas e roteiros citados pelas fontes?

## 15. Relações com outros documentos

- `DOM-01` — visão geral; recebe a síntese das capacidades de rede sem promovê-las a produção.
- `DOM-02` — arquitetura geral; DOM-03 detalha as lacunas de enlace, roteamento e fallback apontadas em C03, C07 e C08.
- `DOM-04` — identidade/DIDs; o vínculo DID/CPA e a privacidade de localização precisam ser separados da lógica de rota.
- `DOM-05` — ARC/Bayes; autenticação contextual e calibração aparecem como dependências do roteamento preditivo.
- `DOM-08` e `DOM-09` — aplicativo, simuladores e visualizações; o simulador e as telas Android são evidências de interface, não de rede.
- `DOM-10` — Android e compatibilidade; os erros de build, Bluetooth e Wi‑Fi Direct devem ser aprofundados ali.
- `DOM-11` — hardware; rádio celular, SDR, energia e nós dedicados dependem desse domínio.
- `DOM-14` — segurança/governança; gateway, cache, reputação, localização e material sensível requerem análise própria.
- `DOM-15` — APIs/protocolos; interfaces de sockets, transportes, fallback e integração devem ser formalizadas ali.
- `GOV-02` — controle mestre e continuidade; o próximo passo está registrado no fechamento F2.3.

## 16. Histórico de versões do documento

| Versão | Data | Alteração | Fontes/commit |
|---|---|---|---|
| `0.1.0` | `2026-10-08` | Primeira síntese F2.3 a partir de 12 fontes; registro de proposta versus implementação, arqueologia, conflitos e lacunas. | Lote `BCE/fontes/ESCOPO_F2_3_REDE_MESH.md`; commit de conteúdo a publicar |
| `0.1.1` | `2026-10-27` | Integrada a auditoria F3.3/ID-229; anexo e fragmento de código registrados sem confirmar execução ou encaminhamento; §14.12 permanece em aberto. | `BCE/fontes/CLASSIFICACAO_F3_3_ID229.md` (`38ea48a`) |
| `0.1.2` | `2026-10-28` | Integrada auditoria F3.3/ID-206; interface de parâmetros e código Vite parcial registrados; ausência de fonte Python, execução, testes e logs permanece. | `BCE/fontes/CLASSIFICACAO_F3_3_ID206.md` (`cc82908`) |
| `0.1.3` | `2026-10-28` | Integrada auditoria F3.3/ID-262; resultados tabulares e alegações de redeploy registrados como replay/resultado alegado; conflito gráfico e ausência de código, logs e reprodução permanecem. | `BCE/fontes/CLASSIFICACAO_F3_3_ID262.md` (`823ed6f`) |
| `0.1.4` | `2026-10-31` | Integrada auditoria F3.3/ID-120; PWA Vite/Vue, falha de tela branca no iPhone e validação pendente registrados; ausência de projeto, build, logs e simulador executável permanece. | `BCE/fontes/CLASSIFICACAO_F3_3_ID120.md` (`349b60a`) |
| `0.1.5` | `2026-10-31` | Integrada auditoria F3.3/ID-117; atalho `.desktop` e comando para script externo registrados como configuração/replay; ausência do script, código, logs e execução verificável permanece. | `BCE/fontes/CLASSIFICACAO_F3_3_ID117.md` (`8847661`) |
| `0.1.6` | `2026-10-31` | Reauditado ID-117 com launcher Bash recuperado; fluxo de venv/requirements/Flask/log foi documentado, sem elevar a evidência a execução ou implementação do simulador. | `BCE/fontes/CLASSIFICACAO_F3_3_ID117_R1.md` (`767ee0e`) |
| `0.1.7` | `2026-11-03` | Integrada auditoria F3.3/ID-245; organização documental, ZIP alegado e replay de interface registrados como ausência crítica, sem evidência de simulador, código ou encaminhamento. | `BCE/fontes/CLASSIFICACAO_F3_3_ID245.md` (`c6a0db8`) |
| `0.1.8` | `2026-11-03` | Integrada auditoria F3.3/ID-246; portal colaborativo proposto, fragmento de abas e replay interrompido registrados como protótipo incompleto, sem simulador, build ou encaminhamento. | `BCE/fontes/CLASSIFICACAO_F3_3_ID246.md` (`ee50aca`) |
| `0.1.9` | `2026-11-03` | Integrada auditoria F3.3/ID-248; falha de resolução do plugin Android, diagnóstico de Gradle e ausência de APK/simulador/encaminhamento registrados. | `BCE/fontes/CLASSIFICACAO_F3_3_ID248.md` (`1722b70`) |
| `0.2.0` | `2026-12-24` | Registrado relato externo de experimento mesh com Raspberry Pi 4 e Wi‑Fi HaLow, alcance informado de até 1,5 km em visada direta; classificado como pista não verificada, com lacunas de proveniência, desempenho e integração. | Relato do responsável pelo projeto nesta sessão; fonte primária e identidade dos desenvolvedores ainda pendentes. |

## 17. Próximo passo de curadoria

Como ação lateral, identificar e estabelecer contato com os desenvolvedores do experimento Raspberry Pi 4/Wi‑Fi HaLow, solicitar fonte primária e documentação técnica e avaliar colaboração/integração sem pressupor adoção. Para validar o relato, obter configuração exata, homologação/região de operação, antenas, potência, firmware, topologia, logs e medições reproduzíveis de alcance, estabilidade, throughput, latência e perda; distinguir enlace ponto a ponto de mesh multi-salto. Em paralelo, a fila F3.3 permanece sujeita ao controle mestre e não deve ser reordenada por esta atualização lateral. Manter `REVISÃO` até que haja evidência técnica suficiente para atualizar o estado de implementação.

## 18. Oportunidade externa — experimento Raspberry Pi 4 com Wi‑Fi HaLow (2026-12-24)

### 18.1 Relato recebido

O responsável pelo projeto informou ter identificado um entusiasta/desenvolvedor independente que criou uma conexão descrita como mesh utilizando Raspberry Pi 4 e Wi‑Fi HaLow, conectando dois equipamentos a uma distância informada de até 1,5 km em visada direta.

**Classificação curatorial:** relato externo de experimento, ainda não verificado. A BCE não recebeu nesta sessão nome dos desenvolvedores, link público, repositório, documentação, firmware, configuração de rádio, logs, vídeo ou medições. O número de 1,5 km deve permanecer atribuído ao relato e não ser apresentado como desempenho comprovado ou capacidade já integrada à NECO.

### 18.2 Relevância potencial para a NECO

O desenvolvimento pode ser relevante como implementação independente de uma tecnologia de enlace de maior alcance e baixo consumo, potencialmente útil à integração de recursos heterogêneos e à expansão de conectividade distribuída. A relevância efetiva dependerá de esclarecer:
- se há apenas comunicação ponto a ponto entre dois equipamentos ou encaminhamento mesh multi-salto;
- como são realizados descoberta, associação, endereçamento, roteamento e retransmissão;
- quais rádios/módulos HaLow, antenas, potência, canais e largura de banda são utilizados;
- qual firmware, software, protocolo e configuração executam nos Raspberry Pi 4;
- em que condições regulatórias e espectrais o teste foi realizado;
- se há resultados reproduzíveis de alcance, throughput, latência, perda, estabilidade, consumo energético e recuperação de falhas.

### 18.3 Integração dos desenvolvedores ao ecossistema

A oportunidade prioritária é estabelecer contato direto com os autores e convidá-los a apresentar o desenvolvimento, compartilhar documentação e discutir possibilidades de colaboração. A aproximação deve reconhecer a autoria original e buscar uma relação em que os desenvolvedores possam contribuir com o ecossistema NECO, mantendo visibilidade sobre suas contribuições e sobre as condições de eventual integração.

Possíveis formas de colaboração a explorar, sem compromisso prévio:
1. demonstração técnica conjunta e troca de documentação;
2. avaliação de interoperabilidade com a arquitetura de comunicação/coordenação NECO;
3. experimento controlado para verificar alcance, estabilidade e comportamento multi-salto;
4. eventual integração como tecnologia ou módulo de terceiro, preservando autoria, licenças e responsabilidades;
5. participação dos desenvolvedores como NecoWalkers por sua contribuição técnica ao ecossistema, sem que isso implique automaticamente vínculo societário, contratação ou adesão operacional formal.

### 18.4 Próximas verificações

| Ordem | Ação | Evidência necessária | Estado |
|---|---|---|---|
| 1 | Identificar autores e obter contato/fonte pública | Nome, perfil, publicação, vídeo ou repositório original | PENDENTE |
| 2 | Solicitar descrição técnica do experimento | Modelos dos rádios, antenas, potência, canais, firmware/software e topologia | PENDENTE |
| 3 | Esclarecer o significado de mesh no experimento | Evidência de encaminhamento multi-salto ou confirmação de enlace ponto a ponto | PENDENTE |
| 4 | Examinar o resultado de 1,5 km | Logs/medições, condições de visada, throughput, latência, perda, estabilidade e consumo | PENDENTE |
| 5 | Avaliar colaboração e integração | Demonstração conjunta, compatibilidade, licenças e responsabilidades | PENDENTE |

### 18.5 Limites e estado

Este registro não confirma que a tecnologia esteja homologada para uso pretendido, que o alcance relatado seja reproduzível, que exista uma rede mesh multi-salto ou que o desenvolvimento seja compatível com a arquitetura NECO. Também não autoriza copiar, incorporar ou redistribuir código, firmware ou projeto de terceiros. A oportunidade deve ser tratada como aproximação colaborativa e avaliação técnica, não como aquisição ou adoção já decidida.

