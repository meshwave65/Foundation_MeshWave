# Checkpoint — TR, BP, Oráculo e recontextualização

- **Data:** 2026-12-03
- **Classificação:** registro lateral conceitual, persistido conforme o Protocolo de recontextualização e continuidade.
- **Fonte temática canônica:** [DOM-06 §19.24](../temas/sofia-agentes-missoes-e-oraculo.md#1924-tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo-2026-12-03).
- **Decisão:** [DEC-BCE-020](../REGISTRO_DECISOES.md#dec-bce-020--tr-como-otimizador-da-solicitacao-autonomia-do-bp-e-oraculo-evolutivo).

## 1. Síntese persistida

1. O TR é um otimizador de prompt/solicitação: transforma progressivamente a intenção humana em uma descrição contextualizada e executável.
2. Se a intenção estiver ambígua, a primeira versão do TR deve conter somente a pergunta necessária para esclarecer; não gerar relatório exaustivo antes de entender a demanda.
3. Cada esclarecimento relevante gera nova versão do TR. O usuário deve visualizar principalmente a síntese do entendimento atual da SOFIA.
4. O TR não define metodologia, etapas, ferramentas ou estratégia de execução.
5. O agente elabora autonomamente seu BP a partir do TR consolidado.
6. O Oráculo mantém e evolui o acervo de Skills, ferramentas, procedimentos, protocolos e conhecimento operacional que apoia os agentes.
7. Correções e aprendizados devem preservar contexto e proveniência, sem generalização indevida.
8. A confirmação do entendimento não equivale automaticamente à aprovação do BP ou a autorização irrestrita de ações.
9. A recontextualização segue o documento canônico `PROTOCOLO_RECONTEXTUALIZACAO.md`; a cadeia `parent_id` deve ser percorrida recursivamente para reconstruir o contexto e recuperar os artefatos pertinentes, sem confundir histórico e escopo vigente.

## 2. Estado da persistência

- DOM-06 atualizado para v0.3.24, seção §19.24.
- DEC-BCE-020 registrada como adotada, com implementação e validação técnica pendentes.
- Índice curatorial atualizado.
- Protocolo de recontextualização consultado e aplicado; não foi alterado, pois já contém as regras necessárias para preservar assuntos laterais e retornar à tarefa principal.
- Nenhum código, banco, infraestrutura, configuração ou deployment foi alterado nesta atualização.

## 3. Tarefa principal preservada

**Tarefa principal:** evolução do SCP com a Nova SOFIA como segunda interface do mesmo sistema, mantendo o Ambiente Clássico e o Novo Ambiente Gráfico como formas distintas de acessar o mesmo backend, identidade, permissões, missões, agentes, mensagens e estado operacional.

**Direção já definida pelo responsável:**
- Login unificado.
- Após autenticação, apresentar escolha visual entre “Ambiente Clássico” (SCP atual) e “Novo Ambiente Gráfico” (Nova SOFIA), com miniaturas das interfaces.
- Disponibilizar alternância entre ambientes.
- No SCP, incluir “Ambiente Gráfico” no menu.
- Na Nova SOFIA, aceitar comandos conversacionais como “mude para o ambiente clássico” ou “mude para a interface SCP”.
- A alternância muda somente a interface; não cria sessão, identidade, regras de negócio ou motor operacional separado.
- Comandos textuais e verbais, botões e outras interfaces devem acionar as mesmas operações do backend.

**Próximo passo ao retomar:** recontextualizar o estado real do repositório SCP e do deploy; inspecionar o fluxo atual de autenticação, rotas e layout de entrada; então implementar, no escopo autorizado, o seletor pós-login e os pontos de alternância, preservando a rota padrão e o SCP atual.

## 4. Limites

Este checkpoint não declara que o seletor de ambientes, a alternância conversacional ou a arquitetura compartilhada já estejam implementados. A atualização lateral não altera prioridade, escopo técnico, arquivos de produto ou estado de deploy da tarefa principal.
