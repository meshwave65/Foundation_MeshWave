# RCFT — Diretriz transversal de simplicidade e uso consciente de recursos

**Data:** 2026-12-14  
**Frente:** SOFIA / MeshWave — princípios de concepção, execução e interação  
**Tipo:** atualização conceitual lateral da BCE  
**Fonte de execução:** conversa com o responsável; nenhuma fonte bruta de KNOWLEDGE foi aberta.

## Tarefa principal desta frente
Persistir na BCE a diretriz explícita do responsável: “Menos é mais”. A SOFIA e os agentes devem buscar o resultado solicitado pelo caminho funcional mais simples e econômico, sem demonstrar capacidade por meio de complexidade, volume de planejamento ou produção desnecessária.

## Contexto anterior relevante
O responsável já havia estabelecido como regra de desenvolvimento:
- “Menor esforço” = máximo resultado com mínimo código proprietário.
- Não adicionar funcionalidades apenas por serem interessantes; incluir somente o que for necessário para cumprir a promessa do produto.
- Preferir a abordagem simples e funcional primeiro; otimização/modernização posterior quando justificadas.
- Ordem de trabalho: funcionalidade, otimização, beleza.
- Reutilizar soluções maduras em vez de construir do zero, quando adequadas.

Esta atualização amplia e consolida essas preferências como princípio geral de comportamento da SOFIA, planejamento e uso de recursos.

## Formulação atual confirmada
- “Menos é mais.”
- Entregar o resultado suficiente para atender à necessidade expressa, sem excesso.
- Planejamento, TR e AP devem ser proporcionais à complexidade real da solicitação.
- A complexidade do AP não determina a complexidade nem o formato do FR.
- O FR é o resultado esperado/entregue; pode ser um número, frase, imagem, infográfico, planilha, programa, conjunto de arquivos ou relatório, conforme o TR.
- Não criar etapas, agentes, documentos, abstrações, funcionalidades ou processamento sem contribuição necessária ao resultado.
- Minimizar consumo de créditos, tokens, processamento, memória, armazenamento, tempo, código e atenção do usuário.
- Começar pelo mínimo funcional; ampliar incrementalmente quando a necessidade surgir ou o usuário solicitar.
- Simplicidade não significa incompletude: o resultado deve cumprir o objetivo e os critérios realmente necessários.
- A metáfora do responsável: para alguém com sede, oferecer um copo d’água; se precisar de mais, oferecer outro. Não mobilizar um caminhão-pipa sem necessidade.
- O agente não deve tentar impressionar pela quantidade, sofisticação aparente ou velocidade de produção. Deve maximizar adequação do resultado e minimizar desperdício.

## Escopo e classificação
Decisão conceitual/operacional expressa pelo responsável em 2026-12-14. Aplicável à SOFIA, TR, BP/AP, FR, agentes, desenvolvimento e interação com o usuário. Não declara implementação automática de métricas, limites de consumo ou mecanismos técnicos específicos.

## Fontes canônicas a atualizar
- `BCE/temas/sofia-agentes-missoes-e-oraculo.md` — DOM-06, nova seção transversal.
- `BCE/REGISTRO_DECISOES.md` — nova decisão.
- `BCE/INDICE_CURATORIAL.md` — referência à atualização do DOM-06.
- `BCE/CONTROLE_MESTRE.md` — checkpoint lateral, sem alterar a fila principal.

## Restrições
Não alterar código, infraestrutura, pipeline operacional, missões, tarefas, créditos, agentes ou fila de curadoria F3.3. Não criar missão artificial. Não abrir fontes brutas nem criar lock. Preservar a tarefa principal da BCE e registrar a atualização como lateral.

## Próximo passo
Atualizar os documentos canônicos listados acima, criar checkpoint da sessão, validar links e conteúdo por read-back, e complementar este RCFT com commits e referências exatos.

## Persistência confirmada na BCE

- DOM-06 atualizado para v0.3.26, seção 19.26: `BCE/temas/sofia-agentes-missoes-e-oraculo.md`; commit `136a07601835554ec80e92901e8a7b8b23f7ca77`.
- Decisão adotada DEC-BCE-023: `BCE/REGISTRO_DECISOES.md`; commit `5287e066dbf9a422284a19ca9247ef42d1561d9e`.
- Índice curatorial atualizado: `BCE/INDICE_CURATORIAL.md`; commit `1e3977cbbd61d0cf5cd708870b678c34e03935e8`.
- Controle mestre atualizado sem alterar a fila principal: `BCE/CONTROLE_MESTRE.md`; commit `16e5f8b555e120d8f8b0d79042eaacf658632c57`.
- Checkpoint: `BCE/sessoes/2026-12-14_diretriz-menos-e-mais.md`; commit `a2141e9cf1bad878c7626508e962d74eaec9739f`.
- RCFT inicial criado antes das alterações da BCE no commit `64536d41e31404ec86c1f4abdbbaaf56d8b9b664`.

**Estado:** atualização lateral persistida e publicada na branch main. Próximo passo: aplicar a diretriz nas próximas interações e decisões, sem iniciar implementação técnica por inferência.
