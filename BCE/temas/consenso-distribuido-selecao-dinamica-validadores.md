# Consenso distribuído: elegibilidade, reputação dinâmica e seleção de validadores

**Tipo de documento:** registro conceitual e arquitetural  
**Data de elaboração:** 2026-12-17  
**Estado:** consolidação de princípios informados pelo responsável; não constitui especificação final nem comprovação de implementação  
**Escopo:** elegibilidade dos MeshWalkers, seleção contextual de pools validadores, reputação reversível, criticidade das validações, contribuição efetiva para o consenso e implicações de segurança.

---

## 1. Objetivo e relação com a documentação existente

Este documento consolida os princípios do modelo de participação dos MeshWalkers no consenso da MeshWave, com ênfase na seleção dinâmica dos nós validadores e na prevenção de uma elite permanente.

Ele complementa o documento **[Modelo econômico da MeshWave: PoUW, UMS, MWN e liquidez distribuída](economia-ums-mwn-pouw-liquidez-distribuida.md)**, especialmente os princípios já registrados sobre validação de consenso como trabalho elegível a PoUW.

As regras aqui descritas refinam a interpretação de credibilidade dinâmica: reputação não constitui título permanente de validador nem exclusão automática do processo. Ela funciona como critério contextual para selecionar nós adequados a cada validação.

**Importante:** a arquitetura e suas regras estão em estágio conceitual/documental. A blockchain nativa ainda é um protótipo rudimentar, sem mecanismo de consenso implementado. Este registro não afirma a existência de pools operacionais, seleção automatizada, módulo validador instalado ou reputação calculada em produção.

## 2. Elegibilidade inicial e contribuição mínima

Todo nó MeshWalker começa como potencial participante do processo de validação, sujeito aos requisitos técnicos e operacionais aplicáveis.

A contribuição mínima compulsória de **1% de armazenamento e 1% de capacidade de processamento** é uma disponibilização estrutural em favor da rede e não gera, por si só, UMS individual. O módulo instalado no MeshWalker que disponibiliza essa capacidade também poderá habilitar a execução das funções de validação quando o nó for selecionado e convocado.

Devem ser distinguidos três estados:

1. **Disponibilidade de recursos:** o nó disponibiliza a parcela mínima e atende aos requisitos básicos para ser considerado.
2. **Elegibilidade contextual:** reputação e condições técnicas tornam o nó compatível com determinada classe de validação.
3. **Participação efetiva:** o nó executa a validação designada e entrega um resultado válido.

A disponibilidade de recursos ou a elegibilidade não equivalem à execução de trabalho de validação e não geram automaticamente PoUW de consenso.

## 3. Reputação dinâmica e reversível

A reputação do nó é um atributo dinâmico, sujeito a evolução ao longo de sua participação na rede. Ela influencia a seleção e o nível de criticidade das validações para as quais o nó pode ser convocado.

A reputação pode aumentar ou diminuir. Nenhum nível elevado constitui garantia de permanência, imunidade à revisão ou autoridade permanente sobre o consenso.

O sistema pode formar, conforme o crescimento da rede, conjuntos ou pools de nós com níveis distintos de credibilidade. Esses agrupamentos são instrumentos dinâmicos de seleção, não classes fechadas nem castas de validadores.

### 3.1 Progressão e recuperação

Um nó com reputação reduzida não deve ser automaticamente excluído de toda validação. Ele pode continuar participando de tarefas menos críticas, compatíveis com seu nível atual, e recuperar reputação por meio de participações efetivas e resultados válidos.

Essa progressão permite que a confiança seja reconstruída por desempenho observado, em vez de depender de um privilégio histórico ou de uma designação permanente.

### 3.2 Regressão

Nós de reputação elevada também podem perder credibilidade e ser rebaixados progressivamente para níveis inferiores. O histórico positivo não cria imunidade contra perda de reputação.

### 3.3 Banimento

A reputação, isoladamente, não retira um nó do processo de validação. Mesmo um nó de reputação baixa pode continuar elegível para validações de criticidade compatível.

A exclusão do processo ocorre quando há banimento intencional pelo sistema. Os fundamentos, a autoridade competente, os procedimentos de revisão e eventual recurso do banimento dependem de especificação própria; não são definidos neste documento.

## 4. Seleção contextual do pool validador

Quando uma validação é necessária, o sistema seleciona os nós que formarão o pool validador considerando a necessidade concreta e os requisitos daquela tarefa.

Entre os critérios já identificados estão:

- **Latência/proximidade:** preferência por nós próximos em termos de latência, de modo a atender aos requisitos de comunicação e prazo.
- **Reputação compatível:** o nível de confiança do nó deve ser compatível com a importância e a criticidade da validação.
- **Condição energética:** o equipamento deve atender a um nível mínimo de bateria ou à condição energética exigida para a tarefa.
- **Capacidade e condições técnicas:** disponibilidade de processamento, armazenamento, conectividade e demais requisitos pertinentes.
- **Outros critérios operacionais:** condições adicionais podem ser consideradas conforme a natureza da validação.

A seleção é feita para a necessidade específica. Não se presume que o mesmo conjunto de nós participe de todas as validações, nem que a ordem de reputação, isoladamente, determine o pool.

Os critérios acima registram dimensões já identificadas, mas seus pesos, limiares, prioridade relativa, algoritmo de seleção, tamanho do pool e tratamento de empates permanecem pendentes de especificação.

## 5. Criticidade variável e ausência de elite permanente

As validações podem ter diferentes níveis de importância ou criticidade. O nível de reputação exigido deve ser compatível com a criticidade da tarefa.

Essa política permite que nós de reputação inferior participem de validações menos críticas, acumulem histórico válido e recuperem credibilidade. Ao mesmo tempo, validações mais sensíveis podem exigir nós com reputação mais elevada.

O modelo evita transformar a reputação em uma barreira absoluta de entrada ou em um privilégio vitalício. A posição de um nó pode mudar nos dois sentidos, e os nós de maior reputação permanecem sujeitos a avaliação e rebaixamento.

## 6. Participação efetiva e PoUW de consenso

A convocação ou o recebimento de uma consulta não caracteriza, por si só, contribuição efetiva para o consenso.

Para que exista PoUW correspondente à validação, o nó precisa:

1. receber a tarefa de validação para a qual foi selecionado;
2. executar efetivamente o processamento/avaliação solicitado;
3. produzir e entregar um resultado válido, associado à tarefa e dentro das condições aplicáveis.

O resultado válido pode ser **SIM** ou **NÃO**. A remuneração não depende de concordar com a proposta, com a maioria ou com o resultado posteriormente adotado. Uma rejeição tecnicamente válida pode ser tão relevante quanto uma aprovação válida.

Em contrapartida:

- ausência de resposta não é validação;
- resposta vazia não é resultado;
- resposta inválida não comprova trabalho de validação útil;
- mera convocação, disponibilidade ou presença no pool não gera PoUW de consenso.

O reconhecimento econômico deve corresponder à execução efetiva e comprovável da tarefa, segundo os critérios do protocolo. A regra geral de que todo PoUW reconhecido gera UMS permanece referenciada no documento econômico; fórmula, escala, orçamento e mecanismo de contabilização não são definidos aqui.

## 7. Implicações de segurança: mutabilidade e resistência à captura

A composição dinâmica dos pools e a reputação reversível são também propriedades pretendidas de segurança.

Um atacante poderia tentar comprometer temporariamente nós que tenham alcançado reputação elevada e utilizar esse acesso para direcionar artificialmente resultados de validações. Se os validadores fossem um conjunto fixo e previsível, a captura desses participantes poderia produzir influência persistente sobre o consenso.

No modelo descrito:

- a composição dos pools varia conforme cada necessidade;
- os nós selecionados dependem de critérios contextuais, e não apenas de uma lista fixa;
- a reputação pode ser revista e reduzida;
- nós de menor reputação podem recuperar espaço por meio de validações menos críticas;
- nós de alta reputação não possuem autoridade permanente nem imunidade a rebaixamento.

Essa mutabilidade aumenta a dificuldade de manter controle persistente sobre o processo de validação e reduz a dependência estrutural de um grupo imutável.

**Limite de segurança:** a rotação de pools e a reputação dinâmica, isoladamente, não garantem resistência a ataques coordenados, comprometimento simultâneo, conluio, manipulação de reputação ou identidades múltiplas. A segurança efetiva dependerá também da verificação dos resultados, da integridade das identidades, da composição dos pools, da independência entre participantes e dos mecanismos de detecção e resposta a comportamentos maliciosos. Esses mecanismos ainda precisam ser especificados e testados.

## 8. Relação futura com ARC/PGC

O ARC/PGC poderá reforçar a avaliação contextual, a identidade e a confiança associadas aos nós, conforme sua especificação futura.

Esta relação é uma possibilidade de evolução arquitetural. Não se afirma que ARC/PGC já implemente reputação de validadores, seleção de pools, atestação de hardware ou qualquer mecanismo de consenso. A integração deverá ser definida sem confundir autenticação/contexto do nó com a avaliação de seu desempenho efetivo como validador.

## 9. Princípios consolidados

1. Todos os nós MeshWalkers começam como validadores potenciais, sujeitos aos requisitos aplicáveis.
2. A disponibilização compulsória de 1% de armazenamento e 1% de processamento é contribuição estrutural à rede e não gera UMS individual por si só.
3. A disponibilidade de recursos não equivale à execução de uma validação.
4. A reputação é dinâmica, contextual e reversível.
5. A reputação é critério de seleção e adequação à criticidade, não privilégio permanente nem exclusão automática.
6. Nós com reputação menor podem participar de validações menos críticas e recuperar credibilidade por desempenho válido.
7. Nós de reputação elevada também podem ser rebaixados.
8. Somente o banimento intencional pelo sistema retira um nó do processo de validação; os procedimentos de banimento ainda precisam ser especificados.
9. A formação do pool considera latência/proximidade, reputação compatível, condição mínima de bateria, capacidade técnica e outros requisitos da tarefa.
10. A composição do pool é contextual e pode variar entre validações.
11. Convocação ou consulta, sem execução, não gera PoUW de consenso.
12. A validação efetiva exige processamento e entrega de resultado válido.
13. Resultados válidos SIM e NÃO podem gerar PoUW; a recompensa não depende de concordância com a maioria.
14. Silêncio, ausência de resposta, resposta vazia ou resultado inválido não geram PoUW pela validação.
15. A mutabilidade dos pools e da reputação dificulta a captura persistente de validadores, mas não constitui, isoladamente, garantia de segurança.
16. ARC/PGC poderá reforçar a confiança contextual no futuro, sem ser tratado como mecanismo já implementado.

## 10. Pendências para especificação e validação

Permanecem em aberto, entre outros pontos:

- escalas, estados e critérios objetivos de reputação;
- evidências utilizadas para atualizar reputação e prevenção de manipulação;
- classificação das validações por criticidade;
- algoritmo de seleção e composição dos pools;
- tamanho do pool, quórum e regra de decisão do consenso;
- limiares de latência, bateria e capacidade;
- prazos, timeout e tratamento de indisponibilidade;
- verificação independente dos resultados SIM/NÃO;
- tratamento de divergência, conluio, comprometimento e identidades múltiplas;
- regras de banimento, revisão e eventual recurso;
- cálculo, contabilização e orçamento de UMS por PoUW de consenso;
- integração futura com ARC/PGC;
- testes de segurança, desempenho e operação distribuída.

A definição desses parâmetros deve preservar os princípios estabelecidos neste documento, sem transformar reputação em autoridade permanente nem remunerar a mera disponibilidade ou convocação.

---

## 11. Estado de maturidade

- **Conceito definido:** elegibilidade inicial ampla, reputação dinâmica e reversível, criticidade variável, seleção contextual de pools, recuperação por validações menos críticas e distinção entre convocação e participação efetiva.
- **Documentação conceitual existente:** princípios econômicos de PoUW e validação de consenso registrados no documento econômico relacionado.
- **Ainda não especificado integralmente:** algoritmo de consenso, métricas e atualização de reputação, seleção quantitativa dos pools, quórum, penalidades e fórmula de recompensa.
- **Não implementado/confirmado:** módulo validador nos MeshWalkers, formação operacional de pools, reputação automatizada e consenso distribuído na blockchain nativa.
- **Estado da blockchain nativa:** protótipo rudimentar, ainda sem mecanismo de consenso implementado.

