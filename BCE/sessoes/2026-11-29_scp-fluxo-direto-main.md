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
