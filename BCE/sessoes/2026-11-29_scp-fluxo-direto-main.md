# Fluxo direto na main para evolução do SCP — checkpoint

- **Data:** 2026-11-29
- **Repositório operacional:** `meshwave65/SofiaControlPanel`
- **Escopo:** registrar decisão explícita do responsável sobre o fluxo de desenvolvimento e corrigir a recontextualização que voltou indevidamente ao modelo de branches/PRs paralelos.
- **Decisão adotada:** trabalhar diretamente na branch `main` do SofiaControlPanel. Não criar branches paralelas de desenvolvimento/teste nem PRs intermediários como rotina.
- **Justificativa:** há dezenas de branches antigas que não foram incorporadas à main. Produzir correções isoladas nessas branches sem incorporá-las deixa o produto sem evolução efetiva e cria trabalho improdutivo de comparação e seleção técnica que o responsável não tem condições de executar.
- **Ciclo acordado:** (1) agente verifica estado real da main; (2) altera diretamente a main em commits pequenos e reversíveis; (3) CI e deploy configurados são acompanhados até resultado confirmado; (4) responsável testa o comportamento funcional em produção; (5) agente corrige na main ou restaura um commit estável, preservando histórico e rastreabilidade.
- **Responsabilidades:** agente assume análise técnica, implementação, testes automatizados, acompanhamento de CI/deploy, diagnóstico e reversão. Responsável avalia o resultado observável e informa se atende.
- **Salvaguardas:** sem force-push/rewrite de histórico; confirmar versão ativa e resultado do deploy; distinguir CI de aceite funcional; exceções de branch/PR somente diante de impedimento técnico concreto, exigência de proteção do repositório ou autorização explícita.
- **Limite:** decisão específica para o repositório SCP; não generalizar a outros projetos. Histórico de commits da main é mecanismo primário de recuperação; branches antigas não são consideradas incorporadas sem prova.
- **Fontes atualizadas:** DOM-06 §19.18 v0.3.17; DEC-BCE-016; entrada no índice curatorial; controle mestre.
- **Commits BCE:** DOM-06 `e592826ea8235ab3c15e9206e2a1a75f30913ed2`; DEC-BCE-016 `43ae290b2f70930f12272f62752bf4ca54150f99`; índice `88e27453d9122d8ba55c7ca0a8dfefe74fe538e4`.
- **Correção de continuidade imediata:** a branch `fix/pipeline-recovery-reconciliation-main-20261129` e PR #48 foram criados indevidamente pelo assistente nesta sessão, em desacordo com a decisão agora reafirmada. Devem ser encerrados/removidos para não aumentar o acúmulo de branches não incorporadas. Nenhuma alteração foi feita na produção por essa branch.
- **Próximo passo da tarefa principal:** após registrar e limpar o desvio de fluxo, retomar a correção do pipeline SCP diretamente na `main`, começando pela inspeção do estado atual da main e do CI/deploy. Não presumir que a correção preparada no PR #48 esteja aplicada ou validada.
- **Classificação:** decisão operacional adotada; execução do ciclo de correção do pipeline ainda pendente.


## Atualização de execução — correção aplicada diretamente na main

- **Repositório:** `meshwave65/SofiaControlPanel` / `main`.
- **Commits publicados diretamente na main:** `e6e528d12d5a52c0d5c34e6448179c94593808b4` (helper SQL atômico); `9c5eadcd057f2c51c21872d3961939ff9d186faa` (recuperação no heartbeat); `4af66f7e9a8eb2331ad917946867848d66b6121d` (testes do predicado); `cd695a22c28e762bf3e0454b198519d9bc27c883` (teste de exportação do helper).
- **Read-back:** `server/heartbeat.ts` na main confirma `isProgressAgentWaitRecoveryCandidate` e `recoverProgressTasksWaitingForAgent`; os quatro arquivos foram atualizados com os mesmos blobs que passaram na validação automatizada da branch temporária.
- **CI da branch de validação:** workflow `SOFIA validation` #600 concluiu com sucesso: TypeScript, testes unitários, build de produção e migrations/dispatch boundary em PostgreSQL descartável. Esse resultado valida o mesmo conteúdo de código, mas a execução ocorreu na branch temporária, não na main.
- **Deploy da main:** Vercel deployment `dpl_JATMhrrgKkD2wUySqQBgZ4Y721Xv`, commit `cd695a22c28e762bf3e0454b198519d9bc27c883`, target `production`, estado final `READY`; aliases de produção incluem `sofia-control-panel.vercel.app`. Build Vite concluído; avisos de bundle >500 kB e baseline-browser-mapping desatualizado, sem falha de build.
- **PR #48:** fechado sem merge; não foi usado para incorporar alterações.
- **Branch temporária:** `fix/pipeline-recovery-reconciliation-main-20261129` permanece no GitHub porque a integração disponível não expôs operação de exclusão de branch. O PR foi fechado e nenhuma alteração dessa branch foi mesclada; os commits equivalentes foram aplicados diretamente na main.
- **Estado funcional:** deploy pronto, mas a recuperação ainda aguarda teste funcional controlado no SCP; não declarar recuperação real comprovada antes de observar uma tarefa elegível sendo recuperada e despachada corretamente.
- **Próximo passo:** executar teste controlado com uma tarefa-folha em `PROGRESS`, `manusStatus` explicitamente `waiting_for_available_agent` ou `waiting_for_pinned_agent`, e `manusTaskId` nulo. Verificar retorno a `STAGED`, novo despacho, associação do Manus ID e transições subsequentes. Não usar `dispatch_pending` como fixture de recuperação.
