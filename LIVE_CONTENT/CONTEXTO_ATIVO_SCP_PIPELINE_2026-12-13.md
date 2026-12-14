# CONTEXTO DE CONTINUIDADE — SCP: PIPELINE DE EXECUÇÃO E SUBSTITUIÇÃO DE AGENTES

**Data de referência:** 2026-12-13  
**Projeto em andamento:** SofiaControlPanel (SCP), ecossistema SOFIA/MeshWave do usuário.  
**Repositório de execução:** `meshwave65/SofiaControlPanel`, branch `main`.  
**Finalidade deste registro:** permitir que uma nova sessão retome exatamente a discussão e o trabalho atuais, sem confundir o assunto com outras missões ou voltar automaticamente à missão #51.

## 1. Tarefa principal atual

Estamos definindo e preparando a correção do pipeline do SCP para que ele execute missões continuamente, administre gestores e executores como recursos substituíveis e mantenha toda a continuidade na BCE.

O problema que motivou a discussão: missões ficam paradas quando um agente esgota os créditos, aguardando que os créditos desse mesmo agente sejam restaurados. Esse não é o comportamento desejado. Também há casos em que uma etapa termina e o pipeline não avança corretamente.

**Não assumir que a missão #51 é a tarefa principal desta conversa.** A #51 é uma missão anterior de confiabilidade do SCP e pode conter evidências/código relevantes, mas não deve ser escolhida automaticamente como alvo da retomada. Antes de implementar, identificar no estado real do SCP qual tarefa/escopo de código está sendo tratado. Se não houver uma missão formal associada, continuar como frente de trabalho de engenharia do SCP, sem inventar um número de missão.

## 2. Decisões conceituais confirmadas pelo responsável

### 2.1 A missão pertence ao sistema
- A missão pertence ao SCP durante todo o ciclo de vida, nunca a um agente.
- Agentes recebem responsabilidades temporárias.
- O SCP mantém planejamento, estado, dependências, resultados e continuidade.

### 2.2 Gestor da missão (pai) e executores (filhos)
- O primeiro agente selecionado normalmente recebe a missão principal, interpreta a solicitação e elabora o ACTION_PLAN (AP).
- O agente gestor acompanha o trabalho e consolida a entrega final.
- O AP pode ser linear/sequencial ou decompor o trabalho em tarefas filhas paralelas.
- Em AP sequencial, o executor avança pelas etapas dependentes na ordem definida.
- Em AP paralelo, tarefas independentes são criadas como tarefas filhas e despachadas para agentes próprios.
- A conclusão de uma filha atualiza o estado da missão-pai. O gestor aguarda as filhas necessárias e consolida o resultado final.
- Se o gestor for substituído, as filhas que já estão em execução continuam com seus respectivos executores. O novo gestor reconhece as filhas, acompanha seus resultados e consolida; não refaz AP nem redistribui filhas apenas porque houve troca do pai.

### 2.3 Transferência por falta de créditos
- Falta de créditos provoca liberação da responsabilidade e redistribuição, não espera pela restauração do mesmo agente.
- Se o gestor ficar sem créditos, o SCP elege outro agente elegível para assumir a gestão da missão principal.
- Se um executor ficar sem créditos, sua tarefa é redistribuída a outro agente elegível.
- O agente anterior não fica reservado à missão.
- Quando recuperar créditos, volta à fila geral de elegibilidade.
- Recuperar créditos não restaura automaticamente sua função anterior.
- Um antigo gestor pode, circunstancialmente, voltar a ser gestor se o gestor atual também ficar sem créditos e o antigo gestor estiver elegível no momento da nova seleção. Isso decorre da seleção normal, sem preferência por histórico.
- Um antigo gestor também pode ser selecionado para uma tarefa filha da mesma missão.
- A seleção deve seguir o mecanismo normal de elegibilidade/despacho do SCP, sem papéis permanentes ou preferência por participação anterior.

### 2.4 Limite temporal desejado
- Regra operacional proposta e confirmada: se uma etapa permanecer sem conclusão por mais de cinco minutos, o SCP retira a responsabilidade do agente atual e redistribui a tarefa.
- Preservar e usar o último checkpoint válido.
- Investigar/registrar a razão da demora não pode bloquear a redistribuição.
- A troca de executor não troca automaticamente o gestor.
- A implementação deve evitar que uma execução antiga, após perder a atribuição, continue gravando resultados conflitantes.
- O limite de cinco minutos é uma regra desejada ainda a implementar/testar; não afirmar que já está ativo. O desenho técnico deve distinguir ausência de conclusão de uma simples etapa longa que esteja efetivamente produzindo progresso, sem enfraquecer o limite aprovado; qualquer ajuste deve ser submetido ao responsável.

### 2.5 Memória pertence ao sistema
- Agentes, sessões, modelos, provedores e ferramentas são recursos computacionais substituíveis, não fontes de verdade nem armazenamento de conhecimento.
- Toda invocação começa sem depender da memória interna ou histórico de sessão do agente, mesmo quando o agente já participou daquela missão.
- O agente reconstrói contexto lendo os registros persistidos na BCE/SCP, como se nunca tivesse participado.
- O conhecimento e o estado não podem depender da continuidade de uma sessão ou identidade de agente.
- A BCE é a memória persistente e evolutiva do sistema.

### 2.6 Recontextualização de cada invocação/transferência
Conforme a tarefa, o agente deve receber e consultar:
- solicitação original/TR e critérios de aceite;
- BP/Blueprint e fundamentação;
- AP/ACTION_PLAN com etapas, dependências e tarefas filhas;
- CHECKPOINT com progresso real e último ponto válido;
- HANDOFF com instruções de continuidade;
- OR/FR/FOR e demais artefatos e evidências;
- estado operacional atual do SCP, incluindo gestor, filhas, executores, estados e dependências.

Documentos históricos devem ser confrontados com o estado operacional vivo. O agente não deve replanejar sem motivo, repetir trabalho concluído, assumir que artefato existente prova conclusão, nem invalidar resultados válidos.

## 3. Comportamento operacional esperado

1. Despachar a missão para um agente elegível.
2. Agente gestor elabora AP.
3. SCP executa AP respeitando dependências: sequencial quando etapas são dependentes; paralelo quando há tarefas independentes decompostas em filhas.
4. Monitorar atribuições e tempo de execução.
5. Ao ultrapassar cinco minutos sem conclusão, liberar e redistribuir a tarefa pelo checkpoint; investigar a demora sem bloquear a continuidade.
6. Se faltar crédito ao gestor, transferir a gestão da missão para outro agente elegível, mantendo as filhas em andamento.
7. Quando agente recupera créditos, volta à elegibilidade geral, sem recuperar automaticamente papéis anteriores.
8. Quando todas as tarefas/etapas necessárias terminarem, gestor atual consolida e persiste a entrega final.
9. Repetir até a missão estar concluída ou não haver agente elegível; neste último caso, aguardar disponibilidade do pool, sem reservar a missão a um agente específico.

## 4. Estado do trabalho nesta conversa

- Foram discutidas e consolidadas as regras acima.
- Foi criado no Supabase/SCP um documento DOM sob a missão #51 (documento 207, versão 1, publicada; versão ID 1805) contendo parte dos princípios de continuidade e memória. Esse registro é uma persistência relacionada à discussão, mas **não substitui esta diretriz global no repositório BCE nem este registro de continuidade**.
- Ainda não foi feita implementação de código para o comportamento descrito.
- Não houve alteração de estados de missões, tarefas, agentes, atribuições, despachos ou consumo de créditos nesta discussão.
- A análise anterior identificou que o SCP tem heartbeat e rotinas parciais, mas não um ciclo geral completo que assegure substituição de gestores e executores e continuidade automática da missão. Essa conclusão precisa ser confirmada contra o código atual antes de implementar.
- Houve investigações anteriores da missão #51 com divergências entre estado de unidades ACTION_PLAN e tarefas operacionais. Não usar essa investigação como substituto para identificar o alvo correto da implementação atual.

## 5. Ambiente conhecido (verificar antes de agir)

- Repositório: `meshwave65/SofiaControlPanel`, branch `main`.
- Serviço Render: `SofiaControlPanel`, URL `https://sofiacontrolpanel-bgpm.onrender.com`.
- AutoDeploy em `main`; não executar deploy manual.
- Supabase projeto `ufylccbdjfzydbwhpmpp`, schema `sofia`.
- Supabase é persistência operacional atual; GitHub é espelho/fallback. Arquitetura futura deve permanecer agnóstica a fornecedor.
- Último commit/deploy observado em contexto anterior: `446253c` LIVE. Houve commit `c01a642` para botão de retomada em tarefa interrompida, mas seu estado LIVE não foi confirmado. Verificar estado real antes de assumir.
- Não alterar dispatcher, storage, heartbeat, documentos ou status fora do escopo que for explicitamente aprovado.

## 6. Restrições de trabalho
- Foco: fazer o pipeline executar missões continuamente. Não transformar o trabalho em auditoria ampla.
- Não ampliar escopo com módulos, relatórios ou governança desnecessários.
- Inspecionar o código e dados reais necessários para localizar o ponto de implementação; não inferir.
- Preservar funcionalidades existentes.
- Implementar o menor conjunto de mudanças que satisfaça o comportamento aprovado.
- Não retomar missões, reatribuir tarefas, enviar mensagens a agentes, consumir créditos ou alterar estados operacionais sem autorização explícita.
- Para alterações de código, trabalhar diretamente na `main` quando autorizado, mudanças limitadas ao escopo, commit; Render AutoDeploy faz o deploy. Não executar deploy manual.
- Distinguir regra conceitual aprovada de funcionalidade já implementada/testada.

## 7. Próximo passo inequívoco

Retomar no SCP, não na missão #51 por padrão:

1. Abrir o repositório `meshwave65/SofiaControlPanel` na branch `main` e verificar o HEAD atual.
2. Identificar, no código atual, os pontos existentes de despacho, heartbeat/monitoramento, detecção de falta de créditos, transferência de atribuição/gestão, persistência de checkpoints e avanço/coordenação das filhas.
3. Delimitar a menor alteração necessária para realizar as regras deste contexto, sem reauditar toda a plataforma.
4. Apresentar o plano de implementação estritamente limitado ao pipeline e aguardar autorização antes de modificar código ou estado operacional.

**Não voltar automaticamente à missão #51.** Se a retomada não identificar um escopo formal mais específico, tratar esta frente como trabalho de engenharia do pipeline do SCP e perguntar apenas o necessário para resolver eventual ambiguidade real.


## 8. Persistência e diretriz de recontextualização

- Este registro foi criado antes da atualização da diretriz geral, conforme o novo protocolo.
- Diretriz canônica atualizada: `PROTOCOLO_RECONTEXTUALIZACAO.md`, seção 10 — “Protocolo obrigatório de continuidade com registro de contexto”.
- Commit da atualização da diretriz: `69f375770fda59c3af843d6b3678e70fa34a7e49`.
- Registro de contexto criado no commit: `ebbb45f3855e21861cc5db3bcb3185cdfeb97bb7`.
- Na próxima retomada, abrir este RCFT primeiro; depois ler a seção 10 do protocolo e verificar o estado atual do repositório SCP. Não iniciar pela missão #51 por padrão.
- O protocolo também foi tornado obrigatório nas instruções gerais dos agentes em `AGENTS.md`; commit: `ecc16a900c71f81a087ce99dda20db2196d460de`.


## 9. Correção autorizada — recuperação da missão #156 (2026-12-14)

**Correção de contexto:** a frente operacional concreta que motivou a retomada é a missão **#156**, não a #51. A #156 está PAUSED porque seu gestor anterior, DINELSON, ficou sem créditos; o requisito é transferir a gestão para outro agente elegível, sem aguardar a restauração dos créditos do agente anterior.

### Estado operacional observado antes da correção
- Missão #156: agente DINELSON (agentId 3), PAUSED, `manusStatus=execution_interrupted`, `manusTaskId=9YaVU2Qve6mSsUsGkzLqbJ`, sem pin.
- Filha #159: agente `meshwave` (agentId 4), PAUSED, `manusStatus=execution_interrupted`, `manusTaskId=CbCsx25MtnoW5VuFhj4PMT`.
- A fila de elegibilidade consultada continha agentes com saldo positivo, incluindo `sevenrock`, `SERGINHO MANUS` e `meshwave`; portanto, havia alternativas elegíveis.
- Documentação da #156: TR v3 validado (versionId 1668); CHECKPOINT v11 publicado; OR-S02 v2 publicado; S01 concluída; S02 atual e ainda não concluída.
- A filha #159 deve ser preservada; transferência da missão principal não deve recriá-la nem redistribuí-la automaticamente.

### Causa localizada no código
- `resumeCreditBlockedTasks()` já continha o caminho para substituir um agente sem créditos, usando a fila de elegibilidade, checkpoint e criação de nova execução Manus.
- Porém, o filtro inicial só incluía `waiting_credit`; a missão #156 estava em `execution_interrupted` e, por isso, nunca entrava nesse fluxo.
- O comportamento anterior também poderia retomar a execução antiga do mesmo agente quando os créditos voltassem. Para uma execução explicitamente marcada `execution_interrupted`, isso contraria a regra aprovada de não restaurar automaticamente a responsabilidade anterior.

### Alteração de código aplicada
Repositório `meshwave65/SofiaControlPanel`, branch `main`:
- `server/sofiaOrchestrator.ts`: incluir `execution_interrupted` no conjunto de tarefas processadas por `resumeCreditBlockedTasks()`.
- Para `execution_interrupted`, forçar a rota de transferência para agente substituto mesmo que o saldo do agente anterior volte a ser positivo; não enviar mensagem de retomada à execução Manus antiga.
- Manter o caminho existente para `waiting_credit`: se o agente original recuperar créditos, a execução pode ser retomada conforme o fluxo anterior; se continuar sem créditos, segue a transferência.
- A transferência utiliza o mecanismo já existente: remove o agente anterior da elegibilidade, seleciona o primeiro agente do pool, recupera o checkpoint, reatribui a missão, cria nova execução Manus e sincroniza o espelho.
- `server/sofiaOrchestrator.dispatch.test.ts`: testes unitários para confirmar que `execution_interrupted` sempre transfere e que `waiting_credit` mantém o comportamento anterior.

Commits:
- `754c18f7ee553cb9670a822aeff573d15c8ea824` — transferência de execução interrompida.
- `bda0be8b34113ccd470652b98cc2fd886496e6ed` — testes da regra de substituição.
- `bffd41012c918fa5f2c1516cd16331b82938c917` — inclusão de `execution_interrupted` no filtro de recuperação; HEAD observado após a alteração.

### Limites e estado da validação
- Não houve alteração direta no Supabase: nenhuma tarefa, status, agente, atribuição, fila ou despacho foi mutado nesta operação.
- Não foi enviada mensagem à Manus nem criada execução nova; a transferência efetiva ainda depende do código atualizado estar ativo e do heartbeat executar a rotina.
- O GitHub Actions `SOFIA validation`, run 972, ID `49194159536`, concluiu: validação PostgreSQL e TypeScript passaram; 157 testes passaram e 1 teste falhou em `server/manusExecutionService.test.ts:1012`, por expectativa de teste fora dos arquivos alterados: exige `updateAgentStatus(7, "offline")`, enquanto a implementação atual não faz essa atualização. Os 4 testes de `server/sofiaOrchestrator.dispatch.test.ts` passaram. O build de produção foi pulado porque a etapa global de testes falhou. Não alterar status de agente para satisfazer esse teste sem tratar o escopo próprio.
- Render `SofiaControlPanel`: o deploy do commit `754c18f7ee553cb9670a822aeff573d15c8ea824` ficou LIVE; o deploy do commit final `bffd41012c918fa5f2c1516cd16331b82938c917` iniciou automaticamente e estava `build_in_progress` no último check (`dep-dcfklsrt0ekc73f9fhmg`). Não executar deploy manual; aguardar o commit final ficar LIVE.
- A filha #159 permanece PAUSED e não foi tratada por esta alteração. Sua recuperação é um fluxo separado, a ser verificado após a gestão da #156 ser transferida, sem misturar os papéis.

### Próximo passo exato
1. Aguardar e conferir o resultado completo do GitHub Actions run 972.
2. Confirmar o deploy automático do commit `bffd41012c918fa5f2c1516cd16331b82938c917` no Render.
3. Só então, com autorização do responsável, acompanhar a rotina normal do heartbeat para verificar se a #156 foi transferida para o primeiro agente elegível, se recebeu nova execução Manus e se o checkpoint/documentos foram preservados.
4. Verificar separadamente o estado da #159. Não redispatch manual, não enviar mensagens e não consumir créditos fora da autorização explícita.

- Render `SofiaControlPanel` foi localizado na conta OMACI; `autoDeploy=yes`, branch `main`. Deploy do commit `bffd41012c918fa5f2c1516cd16331b82938c917` foi criado automaticamente (`dep-dcfklsrt0ekc73f9fhmg`, status `queued` no último check); o deploy do commit anterior `754c18f7ee553cb9670a822aeff573d15c8ea824` estava `update_in_progress`. Não executar deploy manual; aguardar a fila automática e confirmar o commit final LIVE.
