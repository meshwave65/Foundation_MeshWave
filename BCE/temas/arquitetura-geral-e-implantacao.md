# Arquitetura geral e implantação do MeshWave

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `DOM-02` |
| Status | `REVISÃO` — síntese conceitual; arquitetura, cronograma e implantação não validados |
| Versão do documento | `0.1.5` |
| Última atualização | `2026-12-16` |
| Curador | `Manus — curadoria BCE MeshWave` |
| Confiança geral | Média para a existência da proposta arquitetural; baixa para vigência, implantação e funcionamento |
| Documento relacionado no índice | `BCE/INDICE_CURATORIAL.md` — DOM-02 |

## 1. Resumo executivo

A descrição técnica histórica na raiz (`01_arquitetura_geral_meshwave.md`, rotulada “Sistema MeshWave Versão 1.0” e datada no próprio arquivo de 2025-05-21) propõe cinco camadas — aplicação, rede mesh, otimização/IA distribuída, integração e segurança/blockchain — mais um controlador SDN logicamente centralizado e fisicamente distribuído. Essa decomposição permanece como proposta histórica auditada, mas não é a arquitetura normativa vigente: em 2026-12-16, a definição conceitual passou a ser a orquestração oportunista de conexões e recursos heterogêneos, conforme DOM-01 §14. Ela lista tecnologias, responsabilidades e possíveis pontos de execução, mas não fornece implementação, especificações de interface nem um desenho de implantação executável.

As imagens associadas a duas fontes de `KNOWLEDGE/` mostram principalmente **um roadmap por segmentos e fases**, não uma arquitetura implantada. Esse roadmap distribui itens entre quatro fases e uma escala temporal aproximada de 2025 a 2032. Uma captura textual ainda afirma que existiria um módulo Python de prova de conceito e descreve a transição de um protótipo para a Fase 2, mas nenhum código, commit, build ou resultado correspondente está anexado às fontes examinadas. Os conteúdos de “módulos faltantes” relatam a preparação de roteiros explicativos; os próprios roteiros não foram localizados nos artefatos da fonte.

Portanto, DOM-02 registra uma **arquitetura conceitual proposta e um roadmap**, não uma arquitetura de produção ou plano de implantação validado. A auditoria direta F3.1/E003 confirma que a fonte CLA contém uma grade visual, mas a conversa e a imagem não fornecem legenda, CRS ou algoritmo que permitam reproduzir a hierarquia. As escolhas de transporte, criptografia, IA, DLT, LEO, 6G, computação quântica e armazenamento P2P abaixo devem permanecer classificadas como componentes propostos até serem associadas a artefatos rastreáveis e testes.

## 2. Escopo e limites

A síntese original de F2.2 processou o arquivo arquitetural listado como candidato no índice e os três conjuntos que então estavam definidos no §13 da versão vigente de DOM-01. Em F3.1, E003/L001-03 foi reauditada diretamente em cinco artefatos, com pré-registro e hashes 5/5 confirmados; a atualização abaixo incorpora essa verificação sem alterar as fontes brutas:

1. `01_arquitetura_geral_meshwave.md`;
2. `KNOWLEDGE/info/20260422_165052_Fonte para Arquitetura e Operação da Rede MeshWave - Manus/`;
3. `KNOWLEDGE/info/20260422_174348_Complementar Módulos Faltantes do Diagrama de Implantação - Manus/`;
4. `KNOWLEDGE/info/20260422_165701_Hierarquia de CLA Continental e Roteamento - Manus/`.

Foram lidos os textos e blocos de código associados; imagens `FULL.png` e anexos visuais foram inspecionados. Os três `links.txt` estão vazios. A fonte de roadmap tem transcrição extensa e repetitiva; foram comparados os trechos únicos para não tratar duplicações de interface como evidência independente.

**Fora do escopo desta versão:** validar protocolos em repositório ou rede; encontrar hardware ou serviços ativos; testar código; confirmar tecnologias externamente; aprovar arquitetura; fazer dimensionamento, threat model completo, orçamento ou plano de projeto com datas comprometidas. Não foi alterado nenhum arquivo em `KNOWLEDGE/`.

## 3. Terminologia e estatuto das afirmações

| Termo | Uso nesta documentação | Estatuto/limite |
|---|---|---|
| Camadas | Decomposição lógica apresentada no documento de arquitetura da raiz. | Especificação conceitual; sem deployment unit, interfaces ou runtime identificados. |
| Controlador SDN | Controlador descrito como logicamente centralizado, fisicamente distribuído; pode residir em nós capazes ou servidores “MCP”. | Papel proposto; consistência, eleição, disponibilidade e divisão do controle não especificadas. |
| MCP | Rótulo usado na fonte para “Multi-access Edge Computing” e para servidores/orquestração edge. | O significado e o contrato técnico pretendidos precisam de confirmação documental; não presumir componente já existente. |
| Rede mesh / P2P | Nós próximos descobrem-se, mantêm enlaces e encaminham pacotes; a descrição cita BLE, Wi‑Fi Direct e 5G/6G Sidelink/D2D. | Tecnologias candidatas na especificação; não há teste de interoperabilidade anexado. |
| DLT / Blockchain | Registro distribuído para identidades, hashes de transações/reputação e smart contracts. | Proposta; plataforma, consenso, dados, governança e custos ausentes. |
| LEO / 6G / quântico | Integrações e capacidades listadas principalmente em fases avançadas do roadmap. | Roadmap aspiracional; não são requisitos de curto prazo ou capacidades comprovadas. |
| CLA / CPA / Geohash | Vocabulário de uma representação visual de regiões/células e de um resumo de contexto sobre hierarquia de cache. | Modelo espacial sem legenda, sistema de coordenadas, regra de agregação ou algoritmo formal nesta fonte. |

Nesta versão, **relatado** significa que a afirmação aparece em documento/transcrição; **proposto** significa que descreve uma intenção de desenho; **roadmap** significa que foi alocado a uma fase planejada; **não verificado** significa que não há artefato operacional correspondente nas evidências processadas.

## 4. Estado da arte nas fontes revisadas

### 4.1 Arquitetura lógica proposta

O documento `01_arquitetura_geral_meshwave.md` descreve cinco camadas e um controlador transversal:

1. **Aplicação** — UI do aplicativo, APIs para desenvolvedores, middleware para serviços como VoIP e uma plataforma transitória de comunicação nativa.
2. **Rede Mesh** — descoberta de vizinhos, gestão de enlaces e encaminhamento básico de pacotes. São citados Bluetooth LE, Wi‑Fi Direct e 5G/6G Sidelink/D2D. O roteamento efetivo é atribuído à camada de otimização.
3. **Otimização e IA distribuída** — energia/bateria, otimização de rotas e QoS, TinyML embarcado, aprendizado federado, cache cooperativo preditivo, orquestração edge e gestão de processamento/armazenamento compartilhados.
4. **Integração** — fallback para redes celulares, sistemas legados, conectores LEO e interfaces SDN, com OpenFlow adaptado como exemplo.
5. **Segurança e Blockchain** — criptografia fim a fim (ECC/AES e preparação PQC), autenticação SSI/DIDs, proteção de metadados/localização e subcamada DLT para identidades, hashes, reputação e smart contracts.

O **controlador SDN** é apresentado à parte como logicamente centralizado, mas fisicamente distribuído. Ele coletaria informação, faria decisões de otimização global e programaria nós; poderia residir em nós com maior capacidade ou servidores edge referidos como MCP. Essa posição é uma descrição no documento, não prova de que haja uma rede de controladores ou serviço implantado.

As camadas são uma organização documental conceitual. Não há esquema de componentes, topologia física, separação entre control plane/data plane, contratos de API, protocolo de mensagens, plano de endereçamento, política de seleção de transporte, estratégia de consenso, artefato de provisionamento ou procedimento de recuperação que permita reconstruir uma implantação real.

### 4.2 Distribuição funcional sugerida

| Domínio | Elementos descritos | Evidência e limite |
|---|---|---|
| Aplicação e APIs | App MeshWave, comunicação nativa, APIs externas, integração VoIP; compartilhamento opcional de recursos do dispositivo. | Componentes enumerados em texto; sem interfaces, versão de API ou app verificável nestas fontes. |
| Enlace e encaminhamento | Descoberta BLE/Wi‑Fi Direct/5G‑6G D2D, gestão e término de conexões, encaminhamento inicial. | Requisitos/alternativas; nenhum log de descoberta ou teste entre nós. |
| Otimização e edge | Rotas, QoS, bateria, TinyML, aprendizado federado, cache preditivo, offload e alocação de armazenamento/processamento. | Lista conceitual; sem modelo, métrica, política de recursos ou nó edge identificado. |
| Integração externa | Redes celulares/legadas, LEO e controlador SDN. | Direção de integração; sem gateway/configuração ou prova de conectividade. |
| Segurança e identidade | ECC/AES, PQC futuro, SSI/DID, ofuscação/minimização, localização cifrada em DLT. | Intenção declarada; sem protocolo, threat model, gestão de chaves ou revisão criptográfica. |
| Registro/governança | DLT, reputação, smart contracts, consenso e tokenização. | Componentes propostos e em parte alocados a fases futuras; sem ledger, contrato ou teste. |

### 4.3 Modelo de implantação sugerido pelo texto

A especificação sugere nós de usuário participando da rede e compartilhando, sob prioridade da experiência do usuário, capacidade computacional ou armazenamento ocioso. Alguns nós capazes e/ou servidores edge/MCP poderiam hospedar o controlador ou tarefas descarregadas. Redes celulares, infraestrutura legada e LEO são caminhos de integração/fallback.

Isso **não permite afirmar** que esses papéis tenham sido implementados nem definir quais são obrigatórios. Permanecem ausentes: número/tipo mínimo de nós, níveis de confiança, topologia de controladores, gestão de churn, região de operação, hardware-alvo, sistema operacional, empacotamento, localização dos serviços, implantação cloud/edge, observabilidade, atualizações, rollback, custos e SLA.

### 4.4 Roadmap representado na imagem

A imagem intitulada “Evolução e Implantação dos Módulos do Projeto MeshWave” organiza segmentos por quatro fases. O eixo temporal mostra rótulos de 2025 a 2032; as faixas de duração são aproximadas e não devem ser interpretadas como cronograma comprometido.

| Segmento | Fase 1 — fundação/integração | Fase 2 — otimização inteligente/edge | Fase 3 — descentralização/serviços | Fase 4 — ecossistema/tecnologias emergentes |
|---|---|---|---|---|
| Aplicação | App MeshWave, comunicação nativa, APIs de desenvolvedor | Interoperabilidade, interface MCP, aplicativos otimizados | Marketplace, DApps básicos, serviços descentralizados | Ecossistema, interoperabilidade universal, aplicações quânticas |
| Rede mesh | Descoberta de vizinhos, gestão de conexões, roteamento básico | Roteamento preditivo, cache de localização, compartilhamento cooperativo | Roteamento avançado, otimização global, resiliência distribuída | Integração 6G, roteamento quântico, cobertura global |
| Otimização de IA | Sem itens visíveis na primeira fase do diagrama | Energia adaptativa, modelos preditivos, TinyML embarcado | Aprendizado federado, processamento distribuído, orquestração edge | IA generativa, computação quântica, otimização multiobjetivo |
| Integração | Middleware, bridges Wi‑Fi/celular, adaptadores de serviço | Integração MCP, adaptadores IoT, conectores avançados | Integração Q-CyPIA, conectores LEO, interface SDN | Estratégia terrestre/LEO, integração SATSI, interface terahertz |
| Segurança | Criptografia E2E, autenticação básica, privacidade fundamental | SSI/DIDs, ofuscação de metadados, privacidade de localização | Reputação, anonimização de consultas, privacidade diferencial | Criptografia/segurança quântica, identidade universal |
| Blockchain | Sem item explícito no diagrama da Fase 1 | Preparação Blockchain | Blockchain DLT, Smart Contracts, MeshCrypto | Governança participativa, serviços financeiros, economia autônoma |
| Hardware | Otimização do dispositivo | Adaptadores especiais e otimização de bateria | Hardware MeshWave e aceleradores de IA | Hardware otimizado, módulo quântico, conectividade mesh |
| Armazenamento/processamento | Sem item explícito no diagrama da Fase 1 | Armazenamento e processamento cooperativos, fragmentação básica, redundância | Armazenamento avançado, Erasure Coding, hardware e processamento distribuído | Armazenamento quântico, backup distribuído, P2P e processamento quântico |

Os itens descrevem **planejamento gráfico**, não entregas realizadas. “Roteamento quântico”, “computação quântica”, “interface terahertz”, “segurança quântica”, “identidade universal” e termos semelhantes são mantidos como visão futura, sem inferência sobre viabilidade ou maturidade.

A auditoria direta F3.1/L002-03 confirma, em seis artefatos e hashes 6/6, a matriz visual de quatro fases e oito segmentos, além da repetição da narrativa sobre roteiros. `img_000.jpg` e `img_001.jpg` são duplicatas byte a byte; `code_blocks.txt` contém somente narração sobre armazenamento P2P e `links.txt` está vazio. A transcrição enumera arquivos de roteiro e relata sua conclusão, mas esses documentos não aparecem na lista de artefatos do conjunto nem foram encontrados no repositório pesquisado. O texto alterna alegações de cobertura das Fases 2–4 com títulos de roteiros encontrados sobretudo para Fases 3–4 e uma indicação de `8/8`; a contagem/abrangência não é reconciliável com os nomes listados. Logo, os roteiros são **artefatos mencionados, não anexos verificáveis**, e o diagrama permanece roadmap, não implantação.

### 4.5 Implementado, prototipado ou apenas proposto

- **Implementado e verificável nesta revisão:** nenhum elemento arquitetural ou implantação end-to-end demonstrado pelas fontes F2.2.
- **Especificado conceitualmente:** cinco camadas, responsabilidades, controlador SDN, candidatos de conexão e tecnologias no documento Markdown da raiz.
- **Proposta/roadmap:** módulos da figura e fases 1–4; a presença visual de um item não significa que esteja desenvolvido ou pronto.
- **Protótipo alegado:** a captura `FULL.png` de L001-02 menciona um módulo Python como prova de conceito e uma futura evolução para produção; código, commit, teste e resultado não estão anexados. Não classificar como protótipo inspecionado.
- **Referência visual de topologia:** imagem CLA com grid e polígonos coloridos; comprova que uma representação foi registrada e aprovada como referência de conversa, não o algoritmo de roteamento ou a geografia executável.

## 5. Diagrama conceitual

```mermaid
flowchart TB
    APP[Aplicação<br/>UI · APIs · serviços]
    NET[Rede mesh<br/>descoberta · enlaces · encaminhamento]
    OPT[Otimização distribuída<br/>rotas · QoS · energia · edge]
    INT[Integração<br/>celular · legado · LEO]
    SEC[Segurança / DLT<br/>identidade · privacidade · regras]
    SDN[Controlador SDN<br/>logicamente centralizado<br/>fisicamente distribuído — proposta]
    NODES[Nós de usuário<br/>papéis e recursos não validados]
    EDGE[Servidores/nós edge MCP<br/>localização e capacidade não especificadas]

    APP -. fluxos descritos conceitualmente .-> NET
    NET -. dados de rede e encaminhamento .-> OPT
    OPT -. decisões de rota/recursos; API ausente .-> NET
    INT -. fallback/conectores propostos .-> NET
    SEC -. proteção transversal proposta .-> APP
    SEC -. proteção transversal proposta .-> NET
    SDN -. programação/otimização alegadas .-> NODES
    SDN -. possível hospedagem .-> EDGE
    NODES -. enlaces e recursos pretendidos .-> NET
    EDGE -. offload e cache propostos .-> OPT
```

Este diagrama é uma síntese BCE, não uma figura original nem configuração. As setas tracejadas indicam relações textualmente propostas; interfaces e funcionamento não foram verificados. A sequência e fronteiras reais entre camadas permanecem abertas.

## 6. Fluxo arquitetural e operação

O documento sugere, sem especificação executável, que a aplicação solicite comunicação; a rede descubra nós próximos, estabeleça enlaces e encaminhe pacotes; a camada de otimização use dados de rede para ajustar rota/QoS/energia e eventualmente descarregue tarefas; a camada de integração forneça conectores/fallback; e a camada de segurança proteja identidade, comunicação e dados.

Não há, contudo, uma sequência de mensagens, estado de conexão, algoritmo de rota, política de fallback, modelo de consistência do controlador, handshake de identidade, ciclo de chaves ou procedimento de recuperação. Essa cadeia deve ser tratada como **fluxo pretendido**, não como fluxo que existe em produção.

## 7. Código, algoritmos e parâmetros

As três fontes brutas indicadas pelo DOM-01 não fornecem código de arquitetura executável:

- `165052/.../code_blocks.txt` está vazio, e `links.txt` também; a captura menciona Python, mas o arquivo e os resultados não acompanham a fonte.
- `174348/.../code_blocks.txt` contém uma passagem de narração sobre armazenamento P2P, não código; `links.txt` vazio.
- `165701/.../code_blocks.txt` repete um excerto textual de `previous_task_context.md`; não é algoritmo; `links.txt` vazio. A auditoria direta E003 encontrou cinco arquivos no diretório, sem planilha ou `previous_task_context.md` entre eles.
- `01_arquitetura_geral_meshwave.md` é uma especificação em prosa; não inclui repositório de implementação, configurações, testes ou parâmetros suficientes para reprodução.

A imagem CLA usa células rotuladas por valores decimais e sobreposições poligonais, mas não fornece eixos, CRS, legenda, mapeamento de coordenadas, vizinhança, regra de seleção, precisão ou atualização. Não se converte o desenho em uma fórmula de Geohash/CLA.

## 8. Evolução, decisões e alternativas

| Data/versão registrada | Formulação | Interpretação e resultado conhecido |
|---|---|---|
| 2025-05-19, rótulo visual na captura | A imagem do roadmap aparece na interface com data 2025/5/19. | Metadado visível de tarefa/arquivo; não comprova publicação ou baseline formal. |
| 2025-05-21, rótulo no arquivo raiz | Documento intitulado “Sistema MeshWave Versão 1.0” propõe arquitetura de cinco camadas e SDN transversal. | Versão declarada no cabeçalho; sem tag/commit que confirme release de software. |
| Sem data técnica independente | Captura de L001-02 descreve Fase 1 como design/autenticação básica/preparação Blockchain e alega protótipo Python; Fase 2 traria P2P, criptografia de chave pública, consenso e SSI/DIDs. | Plano/alegação de progresso. A imagem não contém o protótipo, versão, teste ou confirmação de entrega. |
| Roadmap gráfico, horizonte 2025–2032 | Quatro fases, com durações indicadas de 12–18, 12–18, 18–24 e 24–36 meses. | Estimativas amplas; início/fim e sobreposições não estão definidos. |
| Fonte CLA, tarefa de referência visual (E003/L001-03) | A transcrição registra a preferência do usuário pela imagem como referência e afirma que ela foi gerada a partir de uma planilha; a inspeção direta mostra grade numerada, regiões coloridas e sobreposições poligonais. | Preferência registrada no replay; não decisão de protocolo. Planilha/contexto não estão no conjunto e a imagem não possui legenda, CRS, escala ou algoritmo. |

### Decisões técnicas

Nenhuma decisão técnica aprovada, com ID, autoridade, data de vigência e critérios de aceitação foi localizada nas fontes desta unidade. A escolha de cinco camadas e o posicionamento do SDN são **decisões/descrições da especificação**; não devem ser transformadas em decisão vigente do produto sem validação pelo responsável técnico e fonte identificável.

O usuário identificou o desenho CLA como referência visual para continuidade, mas a própria captura diz que ele não é esteticamente perfeito e não publica sua legenda. A decisão de preservar essa imagem como evidência não equivale a adotá-la como especificação final.

## 9. Problemas, conflitos e incertezas

| ID | Questão | Evidências | Impacto | Ação |
|---|---|---|---|---|
| C01 | O diagrama de fases é confundido com diagrama de implantação. | `img_000.jpg` em 165052/174348 | Pode levar a declarar componentes ou sequências implantadas apenas por aparecerem no roadmap. | Rotular a figura como roadmap; obter diagrama lógico/físico aprovado. |
| C02 | O texto da captura diz que há protótipo Python, mas nenhum arquivo/resultado acompanha as fontes. | `165052/FULL.png`, `code_blocks.txt` vazio | Não é possível verificar conteúdo, build, teste ou relação com versão 1.0. | Localizar repositório, commit, ambiente e logs; manter “alegado/não verificado”. |
| C03 | “Descentralização completa” convive com controlador SDN logicamente centralizado e integração com redes/servidores externos. | `01_arquitetura_geral_meshwave.md` §§1, 7 e características; roadmap | Poderá haver tensão de disponibilidade, governança, dependência ou ameaça. Não é contradição resolvida. | Definir o que é descentralizado, papel do controle e funcionamento sem controlador/conectividade externa. |
| C04 | Modelo de camadas (5 + SDN) e figura por segmentos/fases usam taxonomias diferentes. | Documento raiz e `img_000.jpg` | Relações e responsabilidades podem se sobrepor ou ficar sem dono. | Criar matriz rastreável de camadas × segmentos × módulos após validação. |
| C05 | Cronologia do roadmap não está reconciliada com a captura sobre Fase 1 até meados de 2026/Fase 2 em 2026–2027. | `165052/FULL.png` e figura `174348/img_000.jpg` | Risco de usar datas diferentes como compromisso. | Confirmar baseline, datas de início/fim, predecessoras, duração e estado real. |
| C06 | Transcrição relata roteiros concluídos/`8/8`, mas nomes, fases e arquivos disponíveis não reconciliam. | `174348/content.txt`, anexos enumerados | Pode haver incompletude do material ou texto de interface/entrega sem artefato. | Localizar os roteiros originais e registrar hashes/revisões; não inferir completude. |
| C07 | A imagem CLA não tem legenda nem referência espacial. | `165701/img_000.jpg`, captura `FULL.png`; classificação direta `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E003.md` | Não se sabe se as células representam Geohash, cache, níveis de CLA/CPA ou outra indexação; impossível reproduzir rota. | Recuperar a planilha e o `previous_task_context.md` citados ou obter definição técnica e teste; confirmar a identidade do arquivo de imagem citado no replay. |
| C08 | A formulação histórica de fallback celular/LEO e de operação “sem infraestrutura de operadoras” não representa a definição conceitual vigente; políticas de seleção e prioridade continuam sem especificação. | Documento raiz e DOM-01 L001-01; atualização conceitual DOM-01 §14 (2026-12-16) | A leitura antiga excluía indevidamente provedores/operadoras de uma arquitetura que agora prevê integração cooperativa e heterogênea. | Considerar enlaces e recursos próprios, de participantes e de terceiros; especificar em DOM-03/DOM-15 seleção, prioridade, custo, qualidade, failover e limites contratuais. |
| C09 | Há um campo de contato pessoal no cabeçalho do documento arquitetural da raiz. | `01_arquitetura_geral_meshwave.md` | Dado não necessário para a síntese e potencialmente inadequado para redistribuição. | O valor não foi reproduzido nesta BCE; revisar necessidade de exposição no documento-fonte com o responsável. |
| C10 | Sigla MCP é usada para computação de borda, sem contrato ou glossário. | `01_arquitetura_geral_meshwave.md` | Ambiguidade de camada/servidor e risco de interpretação errada. | Confirmar significado e terminologia normativa com fonte técnica. |
| C11 | L002-03 afirma conclusão de roteiros e apresenta horizontes/fases, mas não entrega os roteiros nem evidência de implantação. | L002-03; `CLASSIFICACAO_F3_1_L002-03.md` | Risco de converter roadmap em inventário de componentes e cronograma aprovado. | Localizar roteiros versionados, critérios de aceite, código, testes e deployment; manter os módulos como proposta. |

## 10. Lacunas e questões abertas

1. Qual é a versão vigente/aprovada da arquitetura e onde estão o commit, a autoria institucional e o processo de decisão?
2. Existe uma figura oficial de arquitetura distinta do roadmap por fases? Ela mostra fronteiras, fluxos e componentes reais?
3. Quais camadas são módulos/deployments concretos; quais processos executam em dispositivo, edge, servidor, celular ou LEO?
4. Qual é o contrato de descoberta, enlace, encaminhamento, roteamento e fallback entre BLE, Wi‑Fi Direct e D2D?
5. Como o SDN é particionado, sincronizado, tolerante a partições e disponível sem conectividade ao edge?
6. Como tarefas e armazenamento compartilhados são consentidos, isolados, priorizados, limitados e auditados?
7. Quais são os protocolos e formatos de chaves/DIDs, como se faz rotação/revogação e quais dados de localização entram em DLT?
8. Qual baseline do roadmap é atual; quais itens foram concluídos, cancelados, adiados ou substituídos?
9. Onde estão o alegado protótipo Python, os roteiros, o contexto anterior e a fonte/planilha da imagem CLA? A auditoria E003 confirma apenas que planilha e `previous_task_context.md` não estão nos cinco arquivos desta fonte.
10. Como se harmonizam descentralização, control plane SDN, provedores celulares e servidores edge sem comprometer a promessa de autonomia?
11. Que medidas, testes e critérios definem QoS, resiliência, bateria, anonimato, privacidade, disponibilidade e capacidade?

## 11. Relações com outros documentos

- `DOM-01` — visão geral; relaciona a arquitetura em camadas e conserva a síntese de ecossistema em estado provisório.
- `DOM-03` — definir enlaces, encaminhamento, CLA/CPA/Geohash, roteamento e fallback.
- `DOM-04` — SSI/DIDs, identidade de nós e privacidade de dados contextuais.
- `DOM-05` — ARC, Bayes, reputação e segurança contextual.
- `DOM-06` — SOFIA e seus papéis de agentes/orquestração; a proposta de modularização lógica interna (SCP como core de controle/orquestração e execução fatorável) está detalhada em [DOM-06 §19.19](sofia-agentes-missoes-e-oraculo.md#1919-modularizacao-logica-interna-da-sofia). O modelo operacional de Workers generalistas que assumem Personas e carregam Skills/ferramentas por missão, com evolução orientada por OR/FOR/Oráculo, está registrado em [DOM-06 §19.21](sofia-agentes-missoes-e-oraculo.md#1921-modelo-operacional-de-workers-generalistas-personas-e-evolucao-continua). São definições conceituais; não implicam microsserviços nem comprovam implementação.
- `DOM-11` — hardware/dispositivos e recursos edge.
- `DOM-12` — repositórios, versões e alegado protótipo Python.
- `DOM-14` — segurança, privacidade e governança.
- `DOM-15` — APIs e conectores celulares, LEO, SDN e edge.
- `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E003.md` — auditoria direta dos artefatos de CLA, hashes e limites de interpretação.

## 12. Evidências e proveniência

| ID | Caminho relativo | Tipo | O que sustenta | Limitação / integridade |
|---|---|---|---|---|
| E01 | `01_arquitetura_geral_meshwave.md` | Especificação em Markdown | Cinco camadas, controlador SDN, responsabilidades e tecnologias propostas. | Cabeçalho declara “Versão 1.0”/2025-05-21; não há tag de software, código ou testes no documento. Campo de contato foi omitido desta síntese. |
| E02 | `KNOWLEDGE/info/20260422_165052_Fonte para Arquitetura e Operação da Rede MeshWave - Manus/content.txt` e `FULL.png` | Transcrição e captura | A captura relata Fase 1/Fase 2, design de autenticação/Blockchain, POC Python alegada e entrega SSI/DIDs futura. | `content.txt` é majoritariamente UI repetida; `code_blocks.txt` e `links.txt` vazios; nenhuma evidência do POC anexada. |
| E03 | `KNOWLEDGE/info/20260422_165052_Fonte para Arquitetura e Operação da Rede MeshWave - Manus/img_000.jpg` | Roadmap em imagem | Segmentos e fases da evolução/implantação; horizonte visual 2025–2032. | Imagem 1024×768 JPEG; planejamento, não estado executado. |
| E04 | `KNOWLEDGE/info/20260422_174348_Complementar Módulos Faltantes do Diagrama de Implantação - Manus/content.txt` | Transcrição de tarefa | Roteiros explicativos planejados para módulos e afirmações de conclusão. | 2.035 linhas com repetição; roteiros não aparecem como arquivos anexos nem foram localizados sob os nomes citados. |
| E05 | `KNOWLEDGE/info/20260422_174348_Complementar Módulos Faltantes do Diagrama de Implantação - Manus/img_000.jpg`, `img_001.jpg`, `FULL.png` | Roadmap/captura | Mesma matriz de segmentos/fases que a figura anterior. | `img_000.jpg` e `img_001.jpg` são WEBP 1024×768 com a mesma SHA-256 `6c81d6ebbb082cbc85078c7c064b8d9acd61bbeb268830e0421e038eddd80968`; extensão `.jpg` não corresponde ao formato interno. Não contar como episódios/imagens distintos. |
| E06 | `KNOWLEDGE/info/20260422_165701_Hierarquia de CLA Continental e Roteamento - Manus/content.txt`, `code_blocks.txt`, `links.txt` e `FULL.png` | Transcrição/captura auditada diretamente em F3.1 | A conversa registra preferência pela figura e afirma que ela foi gerada após análise de planilha; `FULL.png` mostra a entrega/transferência de `previous_task_context.md`, não a geração técnica nem a imagem CLA. | Hashes 5/5 no checkpoint E003; `content.txt` tem 788 linhas, 627 não vazias e 28 literais distintas. `previous_task_context.md` e a planilha não estão entre os cinco arquivos; `code_blocks.txt` é textual e `links.txt` vazio. Ver `CLASSIFICACAO_F3_1_DOM01_E003.md`. |
| E07 | `KNOWLEDGE/info/20260422_165701_Hierarquia de CLA Continental e Roteamento - Manus/img_000.jpg` | Imagem/grade raster auditada diretamente em F3.1 | Grade de células com rótulos decimais, áreas verdes/laranjas, contornos poligonais vermelhos e traçados escuros. | 853×379; bytes identificados como PNG apesar da extensão `.jpg`; sem legenda, eixos, escala, CRS, semântica, algoritmo, parâmetros ou dados-fonte. |
| E08 | `BCE/fontes/CLASSIFICACAO_LOTE_001.md`, `BCE/fontes/CLASSIFICACAO_LOTE_002.md`, `BCE/fontes/RELATORIO_LACUNAS_E_QUALIDADE_F1_7.md` | Sínteses curatoriais | Qualidade e classificação prévias das fontes e limites da amostra. | São sínteses, não substituem arquivos brutos nem validam os componentes. |
| E09 | `KNOWLEDGE/info/20260422_174348_Complementar Módulos Faltantes do Diagrama de Implantação - Manus/` (`content.txt`, `code_blocks.txt`, `links.txt`, `FULL.png`, `img_000.jpg`, `img_001.jpg`) | Roadmap, transcript e captura auditados em F3.1 | Fases, segmentos e módulos candidatos; narrativa de roteiros explicativos. | Seis artefatos/864.937 bytes; `content.txt` 2.035 linhas/64 literais distintas; hashes 6/6; duas imagens duplicadas; sem código, links, teste, cronograma aprovado ou implantação. Ver `CLASSIFICACAO_F3_1_L002-03.md`. |

Os `links.txt` de E02, E04 e E06 têm zero bytes. Busca no repositório não localizou `previous_task_context.md` nem os arquivos de roteiro citados. Nenhum valor pessoal foi copiado. Os originais em `KNOWLEDGE/` foram mantidos intactos.

## 13. Histórico de versões

| Versão | Data | Alteração | Fontes/commit |
|---|---|---|---|
| `0.1.0` | 2026-10-08 | Primeira síntese F2.2 da arquitetura conceitual, roadmap e fontes indicadas pelo DOM-01. | `864d357`; ver checkpoint `BCE/sessoes/2026-10-08_f2-2.md`. |
| `0.1.1` | 2026-10-19 | Integra a auditoria direta F3.1/E003, confirma a natureza visual da grade e qualifica como ausentes a planilha, o contexto e parâmetros que definiriam a interpretação. | Classificação `BCE/fontes/CLASSIFICACAO_F3_1_DOM01_E003.md`; pré-registro `BCE/sessoes/2026-10-19_f3-1-dom01-e003-abertura.md`; atualização desta sessão. |
| `0.1.2` | 2026-10-26 | Integra a auditoria direta F3.1/L002-03: confirma matriz de fases/segmentos, duplicação visual e ausência dos roteiros/código; reforça a classificação de roadmap não implantado e acrescenta C11/E09. | `BCE/fontes/CLASSIFICACAO_F3_1_L002-03.md`; `BCE/sessoes/2026-10-26_f3-1-l002-03-abertura.md`; commit desta atualização. |
| `0.1.3` | 2026-11-29 | Acrescenta referência cruzada à proposta conceitual de modularização lógica interna da SOFIA, cuja fonte canônica é DOM-06 §19.19; não altera a arquitetura geral nem declara módulos implementados. | DOM-06 §19.19; checkpoint `BCE/sessoes/2026-11-29_sofia-modularizacao-logica.md`. |
| `0.1.4` | 2026-12-01 | Acrescenta referência cruzada ao modelo operacional conceitual de Workers generalistas, Personas por missão, Skills/ferramentas contextuais e evolução OR/FOR/Oráculo, cuja fonte canônica é DOM-06 §19.21; não altera a arquitetura geral nem declara implementação. | DOM-06 §19.21; checkpoint `BCE/sessoes/2026-12-01_modelo-operacional-sofia-e-comparacao-anthropic.md`. |

## 14. Próximo passo de curadoria

Fechar o claim F3.1/L002-03 e manter DOM-02 em `REVISÃO`. A próxima fonte somente deve ser aberta após reconciliação explícita da fila no controle mestre; preservar o diagrama como roadmap e não promover módulos a implantação sem artefatos rastreáveis.


## 5. Módulo conceitual de roadmap: aferição de serviços

Em 2026-11-08 foi registrado um módulo conceitual para aferição opcional de qualidade, disponibilidade e cumprimento de serviços contratados. A solução poderá ser oferecida pela MeshWave ou por terceiros homologados, apoiada em protocolos abertos e verificáveis e em uma comissão permanente com representantes das empresas participantes.

A aferição individual depende da adesão do cliente. Sem adesão, a telemetria individual identificável não deve ser persistida nem recuperável; o monitoramento sistêmico agregado pode continuar. Com adesão, medição e possíveis ajustes devem obedecer a critérios contratuais prévios. A proposta busca criar incentivos sistêmicos para maior conformidade dos fornecedores com o que foi contratado.

Referência: [DOM-23 — Aferição de Serviços, Qualidade e Privacidade por Adesão](afericao-servicos-qualidade-e-privacidade.md).

**Classificação:** proposta conceitual de roadmap, sem fase, cronograma, protocolo final, comissão constituída ou implementação confirmada. Não altera o roadmap gráfico/horizonte temporal anteriormente registrado como não validado.

## 15. Atualização conceitual — arquitetura de orquestração heterogênea (2026-12-16)

**Classificação:** arquitetura-alvo conceitual expressa pelo responsável; não representa implantação verificada. A definição institucional está no [DOM-01 §14](visao-geral-ecossistema-meshwave.md#14-atualizacao-conceitual--identidade-da-meshwave-e-principio-be-the-network-2026-12-16).

### 15.1 Princípio arquitetural

A arquitetura deve ser entendida como uma **orquestração de conexões e recursos**, não como uma rede mesh de topologia fixa ou como uma infraestrutura integralmente possuída pela MeshWave. A rede pode compor enlaces heterogêneos e utilizar mais de uma tecnologia em paralelo quando isso for adequado à necessidade e às políticas aplicáveis.

As tecnologias candidatas incluem Bluetooth, Wi-Fi Direct, Wi-Fi, fibra, GSM/celular, RF e satélite. Nenhuma tecnologia ou combinação é declarada como transporte obrigatório ou já implantado. A rede mesh permanece uma topologia possível entre outras.

### 15.2 Planos de conectividade e recursos

A orquestração conceitual deve considerar pelo menos duas dimensões relacionadas, mas distintas:

- **Conectividade:** enlaces, caminhos e tecnologias usados para transportar dados entre dispositivos, serviços e provedores.
- **Recursos:** armazenamento, processamento, CPU/GPU, serviços, sensores, câmeras e dispositivos IoT que podem ser disponibilizados ou consumidos pelos participantes e provedores.

Uma mesma entidade pode oferecer conectividade e recursos, consumir capacidades da rede ou desempenhar ambas as funções. O inventário, a descoberta, a autorização, a seleção, a alocação, a aferição e a contabilização desses elementos são responsabilidades arquiteturais a especificar; os nomes e componentes de software para realizá-las não estão aprovados por esta atualização.

### 15.3 Critérios de orquestração

A escolha de enlaces e recursos não deve ser reduzida à distância geográfica ou à preferência por uma tecnologia. Entre os atributos candidatos estão disponibilidade, qualidade, latência, largura de banda, perda de pacotes, energia, custo, segurança, privacidade, resiliência, redundância, compatibilidade e políticas de cada provedor.

A arquitetura pode compor mais de um enlace ou provedor em uma conexão lógica. Regras de seleção, pesos, prioridades, negociação, transição, fallback e failover permanecem pendentes de especificação e teste. Não se presume que a combinação simultânea, a troca automática ou a continuidade já funcionem.

### 15.4 Integração com provedores e soluções existentes

A camada física pode integrar soluções próprias, projetos open source e serviços comerciais de terceiros. A estratégia é evitar reinventar componentes disponíveis e manter adaptadores/interfaces que permitam substituir ou complementar provedores sem acoplamento definitivo.

AWS, operadoras e outros provedores podem atuar como participantes da rede: disponibilizar capacidade excedente e, em contrapartida, acessar capacidade adicional quando necessário. Isso é cooperação e extensão de capacidade, não substituição obrigatória da infraestrutura existente. A MeshWave coordena o uso autorizado; não adquire automaticamente controle sobre os recursos, não garante a disponibilidade de terceiros e não elimina a necessidade de contratos, capacidade dedicada ou SLAs.

### 15.5 Revisão da interpretação histórica C08

A formulação “sem infraestrutura de operadoras” e a apresentação de fallback celular/LEO como única relação com infraestrutura externa são preservadas como histórico da proposta anterior, mas deixam de definir a arquitetura-alvo. A integração com redes e provedores externos é compatível com a visão atual e pode ser parte constitutiva da orquestração.

A resolução conceitual de C08 não resolve as questões técnicas que motivaram o conflito. Permanecem em aberto: seleção e priorização de múltiplos enlaces; coordenação de recursos; descoberta e autorização; roteamento; fallback/failover; custos; QoS; segurança; privacidade; políticas dos provedores; contratos e aferição. Essas questões devem ser detalhadas nos DOM-03, DOM-11, DOM-14 e DOM-15.

### 15.6 Limites AS-IS / TO-BE

**AS-IS constatado nesta BCE:** existe uma especificação histórica em prosa e um roadmap gráfico por fases; a amostra auditada não demonstrou código executável, topologia implantada, integração com operadoras/provedores, contratos de conectividade, mecanismo de orquestração ou testes reproduzíveis.

**TO-BE conceitual:** orquestração dinâmica e oportunista de conectividade e recursos heterogêneos, com participantes e provedores próprios/terceiros, composição substituível e acesso coletivo a capacidades autorizadas.

A aprovação conceitual desta visão não promove qualquer elemento a implementado, implantado, executado, testado ou validado.
