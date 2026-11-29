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
