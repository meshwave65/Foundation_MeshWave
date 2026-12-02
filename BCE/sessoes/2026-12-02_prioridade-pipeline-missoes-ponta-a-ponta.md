# Checkpoint — Prioridade: pipeline de missões ponta a ponta antes da UI SOFIA

| Campo | Valor |
|---|---|
| Data | 2026-12-02 |
| Tipo | Decisão de prioridade de produto/execução; atualização lateral da BCE |
| Repositório | `meshwave65/Foundation_MeshWave` |
| Branch de destino | `main` |
| Tema canônico | [DOM-06 — SOFIA, agentes, missões e orquestração](../temas/sofia-agentes-missoes-e-oraculo.md), §19.22 |
| Decisão | [DEC-BCE-019](../REGISTRO_DECISOES.md#dec-bce-019--priorizar-a-estabilizacao-do-pipeline-de-missoes-ponta-a-ponta-antes-da-ui) |
| UI subordinada | [DOM-08 — Interface conversacional](../temas/sofia-interface-conversacional-e-modelo-operacional.md) |

## 1. Decisão do responsável

Antes de implementar lógica na UI conversacional/painéis EM/CT/DV, estabilizar e comprovar o pipeline operacional existente do SCP com uma missão real, da criação à conclusão e recuperação do resultado. A UI permanece em espera até o aceite ponta a ponta.

## 2. Ciclo funcional esperado

1. Criar a missão e persistir sua identidade/solicitação.
2. Produzir, apresentar e persistir TR e documentos obrigatórios aplicáveis, respeitando gates de aprovação.
3. Designar agente/executor conforme elegibilidade e disponibilidade.
4. Despachar e obter confirmação real de recebimento/aceite.
5. Executar etapas com estados baseados em eventos reais do executor.
6. Persistir artefatos/resultados e associá-los à missão.
7. Atualizar estados e registrar erros, pausas, retomadas e recuperação.
8. Concluir em estado terminal, com resultado e histórico recuperáveis.

## 3. Critério de aceite

Uma execução controlada e reproduzível de uma missão real percorre o ciclo completo. Cada transição relevante deve ter evidência correlacionável: ID de missão/tarefa, evento ou request/response, timestamp, estado persistido e artefatos. O resultado deve ser recuperável pela aplicação. Build/deploy, replay concluído, atualização manual de status ou sucesso isolado de uma etapa não são prova ponta a ponta.

## 4. Método e restrições

- Rastrear primeiro o fluxo implementado e os logs atuais, da criação à conclusão.
- Separar fatos observados, requisitos decididos, hipóteses e falhas reproduzidas.
- Identificar a ruptura real; uma intervenção por vez, priorizada e validada.
- Não simular aceite/execução, forçar estados, inserir resultados manualmente ou contornar o pipeline.
- Não manipular dados de produção para fabricar condições de teste.
- Mudanças técnicas devem decorrer do diagnóstico e ser verificadas por evidências.
- Não iniciar a implementação da UI antes do aceite do pipeline.

## 5. Linha de base histórica — requer revalidação

DOM-06 §§19.6–19.16 e os checkpoints de 2026-11-28 registraram divergências estáticas: transição STAGED→PROGRESS antes do POST/aceite Manus; ausência de DISPATCHED no enum consultado; falha de execução externa sem recuperação/redispatch completo; heartbeat sem reconciliação de todos os despachos parados; teste completo de geração, sincronização, integridade e download de artefato ainda pendente. São achados históricos, não diagnóstico confirmado do código/deploy atual.

## 6. Limites de escopo

Esta decisão não altera a fila de curadoria F3.3 nem a MISSION_0030 / SCP-TASK-000054, que mantém o escopo de auditoria de exposição pública. Não declara o pipeline corrigido ou uma missão ponta a ponta concluída.

## 7. Publicação e rastreabilidade

As alterações documentais foram publicadas na branch `main`:

| Artefato | Commit |
|---|---|
| DOM-06 v0.3.22, §19.22 | `6b261947c6688154a5720e49707da8f5d3a048ca` |
| DEC-BCE-019 | `db95516cc36aa60edd9d41c29c279bf0ef1d3345` |
| Índice curatorial | `38c4ae3a6de3596c4492702809f288c9c021c64f` |
| Controle mestre | `9d53825e891110e38b1f103a97d8448f3fbe90c4` |
| Este checkpoint | `71659a65009afcde3feec5bc9ecd60e0ccb5360c` |

DOM-08 e DEC-BCE-017/018 permanecem como visão conceitual, subordinada ao aceite do pipeline. Nenhum código, banco, missão de produção, agente ou deployment foi alterado por este checkpoint.
