# Protocolo de recontextualização e continuidade do trabalho

## 1. Finalidade e abrangência

Este protocolo é permanente e independente de missão, projeto, produto, repositório de execução ou tipo de atividade. Seu objetivo é permitir que uma nova sessão ou agente recupere o contexto necessário, preserve a continuidade do trabalho e evite que ideias surgidas durante a execução provoquem desvios involuntários de escopo.

Aplica-se tanto a trabalhos formalizados em missões quanto a tarefas avulsas, análises, desenvolvimento, auditorias, documentação, operação e decisões.

Este documento orienta a retomada e a disciplina de execução. Não substitui as fontes canônicas específicas de cada projeto, os controles de missão, os procedimentos de segurança, as autorizações do responsável ou os critérios técnicos próprios de cada atividade.

## 2. Princípio central: continuidade com preservação do contexto lateral

Toda sessão deve distinguir:

- **Tarefa principal:** trabalho que estava em andamento, com objetivo, escopo, estado, critérios de conclusão e próximo passo próprios.
- **Formulação lateral:** ideia, melhoria, otimização, hipótese, correção conceitual, oportunidade ou decisão que surge durante a tarefa, mas não é necessária para executar o próximo passo já definido.

Formulações laterais não devem ser ignoradas nem descartadas. Devem ser preservadas na fonte documental canônica adequada, com classificação explícita e proveniência suficiente para avaliação posterior.

Entretanto, registrar uma formulação lateral **não significa** incorporá-la à tarefa principal, iniciar sua implementação, alterar sua prioridade ou ampliar o escopo em andamento.

Após registrar o conteúdo lateral, a sessão deve retornar à tarefa principal e continuar do ponto exato em que foi interrompida.

A regra é: **capturar o conhecimento lateral sem perder a continuidade da execução principal.**

## 3. Como tratar uma formulação lateral

Quando surgir um assunto lateral:

1. Identificar se ele pertence realmente à tarefa em andamento ou se constitui uma frente independente.
2. Se for lateral, registrar seu conteúdo na fonte canônica do assunto, evitando criar documentos ou estruturas duplicadas.
3. Classificar o registro, conforme aplicável, como fato observado, proposta, hipótese, requisito, decisão aprovada, pendência ou oportunidade.
4. Registrar contexto, justificativa, relações, limitações e questões em aberto suficientes para que o assunto possa ser retomado sem depender da conversa.
5. Não converter proposta em decisão, requisito em implementação ou possibilidade em fato confirmado.
6. Não iniciar trabalho adicional, abrir nova missão, alterar código, infraestrutura, dados ou prioridades apenas porque a ideia foi registrada. Essas ações dependem do fluxo de aprovação aplicável e de autorização quando necessária.
7. Atualizar índices, referências e checkpoints exigidos pela governança da fonte canônica.
8. Confirmar que o registro foi efetivamente persistido e publicado, quando aplicável.

Se não for possível identificar com segurança a fonte canônica ou o estado de aprovação, registrar a pendência no local de continuidade apropriado e solicitar esclarecimento. Não criar uma fonte concorrente por conveniência.

## 4. Retorno obrigatório à tarefa principal

Concluído o registro lateral:

1. Reabrir o registro/checkpoint da tarefa principal.
2. Recuperar o objetivo, o escopo aprovado, os critérios de aceite, o estado observado, as validações já realizadas e o próximo passo.
3. Verificar se o estado remoto ou os arquivos relevantes mudaram durante a interrupção.
4. Retomar a execução pelo próximo passo já estabelecido, sem recomeçar análises concluídas e sem incorporar automaticamente o assunto lateral.
5. Se a formulação lateral revelar uma dependência ou risco que torne inseguro ou tecnicamente incorreto prosseguir, registrar a evidência e explicitar o bloqueio. Não usar isso como justificativa para migrar silenciosamente para outra frente.
6. Se o responsável decidir alterar a prioridade ou o escopo, registrar essa orientação e atualizar os controles pertinentes antes de agir.

O retorno deve ser explícito no checkpoint: qual era a tarefa principal, qual formulação lateral foi registrada, onde foi persistida e qual passo da tarefa principal foi retomado.

## 5. Recontextualização ao iniciar ou retomar uma sessão

Ao receber uma solicitação para recontextualizar, o agente deve:

1. Ler este protocolo e as orientações de entrada indicadas no README.
2. Identificar o projeto, repositório e domínio da tarefa referida pelo responsável.
3. Localizar a fonte canônica do assunto, os documentos de orientação, decisões, controles, estado da tarefa e checkpoint mais recente.
4. Consultar os arquivos de missão, planos, tarefas, handoffs, issues ou registros equivalentes quando existirem; não presumir que toda atividade possui uma missão formal.
5. Verificar o estado efetivamente publicado nos sistemas pertinentes, incluindo branch, commits, alterações pendentes, estado remoto, execuções, logs, dados e artefatos, conforme o escopo e as permissões disponíveis.
6. Distinguir o que está documentado, proposto, implementado, executado, testado e comprovado. Documentação ou código, isoladamente, não provam funcionamento.
7. Identificar a tarefa principal que estava em andamento e seu próximo passo inequívoco.
8. Identificar formulações laterais já registradas e pendências relacionadas, sem promovê-las automaticamente a tarefas prioritárias.
9. Informar lacunas de acesso, divergências ou impossibilidade de verificação. Não preencher lacunas com inferências.
10. Retomar somente após estabelecer um estado de continuidade confiável; se houver ambiguidade relevante, preservar o ponto seguro e pedir a informação ou autorização necessária.

O histórico conversacional pode ajudar a localizar referências, mas não substitui os registros canônicos nem a verificação do estado real.

## 6. Disciplina de execução

Durante qualquer tarefa:

- Manter o objetivo e o escopo acordados visíveis como referência.
- Executar primeiro o necessário para cumprir a finalidade da tarefa; otimizações não essenciais ficam registradas para avaliação separada.
- Não introduzir funcionalidades, refatorações, migrações ou mudanças arquiteturais apenas por parecerem interessantes.
- Não misturar tarefas, missões, proprietários, ambientes, credenciais, artefatos ou históricos distintos.
- Não presumir autorização para ações externas, custos, consumo de créditos, publicação, deploy, alteração de dados ou mudanças irreversíveis.
- Trabalhar com evidências reais e declarar claramente o que não foi possível verificar.
- Preservar decisões anteriores até que sejam explicitamente revistas por quem tem autoridade para fazê-lo.
- Não marcar como concluído um trabalho cujo critério de aceite não tenha sido verificado.

Estas regras não impedem melhorias necessárias à correção, segurança ou conclusão da tarefa. Exigem que sua necessidade seja demonstrada, seu impacto delimitado e sua autorização respeitada.

## 7. Registro mínimo de continuidade

Ao interromper, concluir ou transferir uma sessão, registrar no mecanismo canônico aplicável:

- tarefa principal e objetivo;
- escopo e critérios de aceite;
- estado real observado e data/hora;
- repositórios, sistemas, branches e commits relevantes;
- arquivos, dados, execuções e artefatos verificados;
- ações realizadas e resultados comprovados;
- formulações laterais surgidas e seus destinos documentais;
- decisões aprovadas, propostas, hipóteses e pendências, sem misturá-las;
- bloqueios, riscos, dependências e autorizações necessárias;
- último passo concluído;
- próximo passo único e inequívoco;
- confirmação de persistência/publicação ou declaração explícita do que permaneceu local/não persistido.

O checkpoint deve permitir que outro agente retome o trabalho sem depender da memória da sessão anterior.

## 8. Critério de continuidade e conclusão

Uma sessão só deve declarar a continuidade recuperada quando tiver identificado a tarefa principal, consultado suas fontes canônicas e confirmado o estado disponível.

Uma tarefa só deve ser declarada concluída quando seus próprios critérios de aceite tiverem sido verificados e os registros e artefatos exigidos estiverem persistidos nos destinos corretos. O simples registro de uma ideia lateral, a criação de documentação, um commit, um deploy ou uma mensagem de sucesso não substituem essas verificações.

## 9. Comando curto de reentrada

O responsável pode solicitar a retomada com uma instrução simples, por exemplo:

> Consulte o README.md e o PROTOCOLO_RECONTEXTUALIZACAO.md no Foundation_MeshWave. Recontextualize-se a partir das fontes canônicas, confira o estado real da tarefa principal e retome do próximo passo inequívoco. Preserve formulações laterais na documentação apropriada, sem desviar a execução principal.

A instrução é genérica: o agente deve descobrir qual trabalho estava em andamento e quais documentos são aplicáveis. Não deve presumir uma missão, projeto, pipeline ou prioridade específica.


## 10. Protocolo obrigatório de continuidade com registro de contexto

Quando o responsável solicitar atualização da BCE seguida de recontextualização — ou quando a continuidade entre sessões for essencial — a recontextualização não deve depender apenas do histórico da conversa, de memória do modelo ou de um checkpoint genérico de projeto. Deve existir um **Registro de Contexto da Frente de Trabalho (RCFT)**, específico para o trabalho que está efetivamente em andamento.

### 10.1 Ordem obrigatória: contexto primeiro, BCE depois

A sequência é obrigatória:

1. **Identificar a frente de trabalho atual.** Determinar projeto, tarefa/mission ID quando houver, objetivo, escopo, estado real, artefatos, decisões e próximo passo. Não presumir que a última missão consultada ou uma missão recorrente seja o alvo atual.
2. **Criar e persistir o RCFT antes de alterar a BCE.** O registro deve capturar o contexto completo necessário para continuar o trabalho, incluindo decisões desta conversa ainda não incorporadas à BCE, estado técnico verificado, ações realizadas, pendências, restrições, autorizações e próximo passo inequívoco.
3. **Atualizar a BCE.** Incorporar as decisões e conhecimentos permanentes nos documentos canônicos apropriados, atualizando os documentos existentes ou criando DOM/documento equivalente somente quando não houver destino adequado. Não duplicar fontes canônicas nem promover propostas a decisões.
4. **Atualizar o RCFT após a persistência na BCE.** Acrescentar os documentos, IDs, versões, commits, caminhos e referências efetivamente criados/atualizados, bem como registrar o que não foi persistido e por quê. O RCFT deve apontar para a BCE, não competir com ela.
5. **Recontextualizar a partir do RCFT.** Na retomada, ler primeiro o RCFT mais recente da frente de trabalho identificada; em seguida abrir as fontes canônicas nele referenciadas e verificar o estado vivo dos sistemas antes de continuar.
6. **Retomar do ponto registrado.** Não reiniciar pela missão mais conhecida, pelo projeto mais frequente ou pelo primeiro checkpoint encontrado. Continuar a tarefa principal e o próximo passo inequívoco do RCFT.

Não atualizar a BCE primeiro para só depois tentar reconstruir o que aconteceu. O contexto da sessão deve ser preservado antes de qualquer curadoria, reorganização ou atualização documental.

### 10.2 Conteúdo mínimo obrigatório do RCFT

O RCFT deve conter, em linguagem objetiva e suficiente para outro agente/sessão:

- identificador e título da frente de trabalho; projeto, repositório, branch, ambiente e missão/tarefa vinculada, quando existirem;
- declaração explícita do que é a tarefa principal atual e do que **não** é o alvo atual;
- objetivo, escopo acordado, critérios de aceite e restrições;
- decisões confirmadas, requisitos, hipóteses, propostas e questões abertas, cada qual claramente classificada;
- resumo do raciocínio e das distinções conceituais necessárias para não reinterpretar decisões já tomadas;
- estado real verificado, com data/hora e referências a código, arquivos, dados, logs, versões, commits, deployments e artefatos relevantes;
- alterações realizadas e seus resultados; ações não realizadas; autorizações concedidas ou ainda necessárias;
- dependências, bloqueios, riscos e divergências conhecidas;
- ponto exato em que o trabalho parou;
- próximo passo único, concreto e executável;
- mapa das atualizações da BCE realizadas após a criação inicial do RCFT, com tipo documental, caminho/ID, versão e estado de publicação;
- indicação clara de qualquer conteúdo que permaneceu apenas temporário ou não persistido.

O RCFT não é uma transcrição integral da conversa nem um resumo genérico do projeto. É um pacote de transferência operacional: deve preservar as informações que mudariam a decisão ou a próxima ação de quem assumir o trabalho.

### 10.3 Local e durabilidade

- Preferir persistência versionada no repositório BCE, no diretório apropriado de continuidade/sessões, ou no mecanismo canônico da própria frente de trabalho.
- Um arquivo na sandbox pode ser usado como rascunho ou staging, mas **não é persistência durável** e não pode ser a única cópia usada para garantir retomada entre conversas.
- Se o RCFT for inicialmente criado na sandbox, deve ser copiado para o destino durável antes de declarar a operação concluída.
- Cada frente de trabalho deve ter seu próprio registro. Não misturar projetos, missões ou assuntos independentes num único contexto.
- Ao continuar a mesma frente, atualizar o RCFT correspondente com histórico/versionamento adequado; não criar registros concorrentes que deixem dúvida sobre qual é o atual.
- O registro deve ter nome e metadados que permitam localizar a frente sem depender da data ou da memória da sessão.

### 10.4 Regra anti-retomada no contexto errado

A existência de uma missão, projeto ou documento frequentemente consultado não o torna automaticamente o alvo da retomada.

Antes de recontextualizar, identificar a frente de trabalho a partir da solicitação atual e do RCFT correspondente. Se houver vários registros possíveis, comparar projeto, objetivo, tarefa principal e último próximo passo; não escolher apenas o mais recente ou mais familiar.

Em particular, uma missão anterior usada como exemplo, diagnóstico ou fonte de evidência não deve substituir a frente de trabalho atual. Se o RCFT indicar que uma missão não é o alvo atual, respeitar essa exclusão.

Se não for possível identificar o RCFT correto ou houver conflito entre registros, não inventar continuidade nem voltar automaticamente a uma missão conhecida: expor a ambiguidade específica e pedir somente o esclarecimento indispensável.

### 10.5 Critério de conclusão do ciclo

O ciclo “atualizar BCE e recontextualizar” só está concluído quando:
- o RCFT inicial foi criado e persistido antes das alterações da BCE;
- os documentos canônicos foram atualizados/criados e sua persistência foi confirmada;
- o RCFT foi complementado com referências exatas dessas atualizações;
- a recontextualização foi feita a partir desse RCFT e conferida contra as fontes e o estado atual;
- o próximo passo foi identificado sem confundir a frente de trabalho com outra missão.

A resposta ao responsável deve informar os destinos e identificadores efetivamente confirmados, distinguir persistência durável de rascunho temporário e declarar o ponto exato de continuidade.
