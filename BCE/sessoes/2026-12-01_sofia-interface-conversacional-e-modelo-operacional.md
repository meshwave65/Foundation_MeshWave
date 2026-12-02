# SOFIA — interface conversacional e modelo operacional: checkpoint

- **Data:** 2026-12-01
- **Repositório/branch:** `meshwave65/Foundation_MeshWave` / `main`
- **Natureza:** atualização lateral de produto/UX e operação; não altera a fila principal de curadoria F3.3.
- **Origem:** visão e definições explícitas do responsável nesta conversa; mockup original anexado pelo responsável.

## Visão registrada

O usuário interage com o SCP principalmente por conversa natural com SOFIA, em texto ou voz. O usuário não precisa conhecer missões, tarefas, agentes, TR, dispatch, checkpoints, handoffs, BP, FR, FOR, APIs, endpoints, backends, bancos, storages ou mecanismos de autenticação. SOFIA interpreta a necessidade e conduz os fluxos internos, apresenta sua interpretação para validação e comunica resultados e situações que exigem atenção.

A interface possui três áreas:
1. navegação lateral;
2. conversa central;
3. SOFIA visual e contexto operacional (incluindo resumo do sistema).

No desktop, as três áreas podem coexistir, conforme o mockup oficial. No smartphone/PWA, uma área principal aparece por vez. No modo texto, a conversa é prioritária; o menu abre sob demanda como cortina e listas como missões podem ser acessadas contextualmente. No modo voz, a área visual de SOFIA assume o primeiro plano, mostrando a assistente enquanto ouve e responde. Alternar áreas ou modos não deve perder a sessão nem o contexto.

Uma aprovação natural só equivale à aprovação formal quando inequívoca e vinculada ao conteúdo, versão e escopo apresentados. Operações sensíveis, irreversíveis ou ambíguas exigem esclarecimento/confirmação específica. SOFIA deve verificar resultados antes de declarar ações concluídas.

## Classificação e limites

- **Visão de produto:** aceita conceitualmente pelo responsável.
- **Requisitos UX e operacionais:** consolidados no DOM-08.
- **Implementação:** não auditada nesta atualização; nenhum requisito foi declarado implementado.
- **Tecnologias:** não escolhidas. A próxima análise deve procurar soluções prontas, semi-prontas, bibliotecas e projetos open source antes de propor desenvolvimento próprio.
- **Fila principal:** F3.3 permanece inalterada e bloqueada no próximo passo já registrado no controle mestre.

## Referência visual exata

Arquivo recebido: `Dashboard futurista da SOFIA em neon(1).png` — PNG 1672 × 941; SHA-256 `df6fa43bcfb72f99b4e5492d3d21a56292251f051e7f81e75559e324d1f01c39`. O DOM-08 registra essa proveniência. O binário não foi incorporado ao repositório nesta atualização.

## Artefatos persistidos

- `BCE/temas/sofia-interface-conversacional-e-modelo-operacional.md` — DOM-08 v0.1.0, documento canônico.
- `BCE/INDICE_CURATORIAL.md` — DOM-08 apontado para a fonte canônica.
- `BCE/REGISTRO_DECISOES.md` — DEC-BCE-017.
- `BCE/CONTROLE_MESTRE.md` — atualização lateral registrada, sem alterar a tarefa principal.

## Próximo passo

Auditar o frontend e os fluxos atuais do `meshwave65/SofiaControlPanel`, mapear UX-01–UX-08 e OP-01–OP-05 contra o que já existe e pesquisar componentes maduros/open source reutilizáveis para chat, voz, PWA e apresentação de resultados. Não iniciar redesign nem selecionar tecnologia antes da comparação.
