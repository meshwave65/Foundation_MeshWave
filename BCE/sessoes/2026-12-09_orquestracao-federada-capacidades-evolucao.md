# Checkpoint — Orquestração federada de capacidades e evolução por evidências

- **Data:** 2026-12-09
- **Tipo:** registro conceitual lateral na BCE.
- **Documento canônico:** `BCE/temas/sofia-agentes-missoes-e-oraculo.md`, DOM-06 §19.25.
- **Contexto:** discussão iniciada a partir da limitação observada na missão SCP-TASK-000051 / MISSION_0028, em que o agente executor não dispunha dos conectores/recursos externos necessários. A conversa ampliou o conceito para capacidades especializadas de qualquer modalidade, não apenas conectores e privilégios.

## 1. Síntese do conhecimento registrado

A capacidade operacional efetiva da SOFIA/MeshWave deve resultar da composição de capacidades distribuídas, e não da autossuficiência de cada agente. Um agente generalista pode permanecer responsável pela missão e solicitar à SOFIA a execução de operações específicas por provedores mais adequados, como agentes especialistas, modelos de IA, serviços, ferramentas, workers ou recursos computacionais.

Foi preservada a distinção entre:
- delegação de missão, que transfere responsabilidade por uma unidade de trabalho;
- delegação de capacidade/operação, que mantém a responsabilidade no agente solicitante e delega apenas uma operação delimitada.

O inventário federado deve registrar capacidade, provedor, especialização/contexto, qualidade demonstrada, recursos/dependências, autorização/escopo, disponibilidade, custo e latência. Declarações de competência não comprovam qualidade; autorização, capacidade e disponibilidade são dimensões independentes.

## 2. Evidências, feedback e evolução

Cada provedor especializado produz seus próprios ORs/FORs; o agente responsável também registra coordenação e integração. Os registros devem permitir avaliar o provedor, o resultado, a integração e a composição de capacidades, preservando contexto, proveniência e evidências.

O operador humano fornece sinais qualitativos que métricas técnicas podem não capturar: o que falhou, onde o resultado ficou aquém da expectativa e qual divergência existe entre o desejado e o entregue. A orientação deve ser vinculada ao contexto e não generalizada automaticamente como preferência universal.

OR/FOR e feedback humano alimentam o Oráculo/BCE para aprimorar a seleção de provedores, capacidades e métodos, decomposição de missões, composição/ordenação de operações e integração dos resultados. O sistema deve identificar a origem provável da insuficiência e preservar versões, confiança, proveniência e governança de mudanças.

## 3. Classificação e limites

- **Classificação:** visão/proposta arquitetural do responsável, registrada para avaliação e evolução.
- **Não declarado como implementado:** catálogo estruturado de capacidades, protocolo de delegação granular, roteamento por qualidade contextual ou ciclo automático de aprendizado.
- **Não alterado:** software SCP/SOFIA, banco, pipeline, despacho, critérios de créditos, permissões ou produção.
- **Relação arquitetural:** amplia os modelos registrados em DOM-06 §19.21 (Workers generalistas, Personas, Skills, ferramentas, OR/FOR e Oráculo) e §19.24 (TR, BP e Oráculo evolutivo).
- **Fila principal:** a discussão é lateral e não altera a tarefa SCP em andamento nem sua prioridade.

## 4. Próximo passo de continuidade

Retornar à tarefa SCP que estava em andamento antes desta discussão, recuperar seu checkpoint e verificar o estado real antes de qualquer ação. A especificação e eventual implementação da orquestração federada devem ser tratadas separadamente, sem desviar o pipeline atual.
