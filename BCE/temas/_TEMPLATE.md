# [Nome do tema]

> Documento curado da BCE MeshWave. Substituir os campos entre colchetes e remover instruções editoriais antes de considerar o documento pronto.

## Metadados

| Campo | Valor |
|---|---|
| ID curatorial | `[DOM-XX]` |
| Status | `PENDENTE / EM_CURADORIA / REVISÃO / CONCLUÍDO` |
| Versão do documento | `0.1.0` |
| Última atualização | `[AAAA-MM-DD]` |
| Curador(es) | `[agente/identificador]` |
| Confiança geral | `baixa / média / alta` |
| Documento relacionado no índice | `[link relativo]` |

## PARTE I — REALIDADE CONSTATADA (AS-IS)

Esta parte descreve exclusivamente o que existe ou existiu de forma verificável: implementação, configuração, protótipo, testes, operação e limitações. Toda afirmação relevante deve indicar data, ambiente, versão/commit e evidência, além do grau de confirmação. Não preencher lacunas com a arquitetura desejada.

## 1. Resumo executivo

Descrever o que é o tema, por que ele importa e qual é o estado atual conhecido. Separar claramente fatos observados de propostas ou hipóteses.

## 2. Escopo e limites

Definir o que entra e o que não entra neste documento. Registrar temas próximos que devem ser consultados em outros documentos.

## 3. Terminologia

| Termo | Definição adotada | Sinônimos/variações | Fonte |
|---|---|---|---|
| `[termo]` | `[definição]` | `[variações]` | `[caminho]` |

## 4. Estado da arte atual

### 4.1 Capacidades e comportamento

### 4.2 Componentes e responsabilidades

### 4.3 Interfaces, entradas e saídas

### 4.4 Requisitos, restrições e premissas

### 4.5 O que está implementado, prototipado ou apenas proposto

Usar marcadores de evidência:

- **Implementado:** há código/configuração verificável.
- **Prototipado:** há demonstração, mockup ou experimento, mas não evidência de produção.
- **Especificado:** há descrição/requisito, sem implementação confirmada.
- **Hipótese:** ideia ou possibilidade ainda não validada.
- **Contraditório:** as fontes não permitem uma conclusão única.

## PARTE II — VISÕES, PROPOSTAS E EVOLUÇÃO (TO-BE)

Esta parte reúne as visões sobre a estrutura atual e futura do tema: propostas, hipóteses, alternativas, decisões conceituais e arquiteturas desejadas. Não apagar nem fundir visões conflitantes. Cada visão deve manter autoria/proveniência, data, classificação, pressupostos, relação com a realidade constatada, impactos e estado (em discussão, aceita conceitualmente, aprovada, rejeitada, suspensa ou superada). Uma visão aprovada conceitualmente não é, por si só, implementação.

## 5. Arquitetura e modelo conceitual

Separar explicitamente: (a) arquitetura observada/confirmada, referenciando a Parte I; (b) cada visão/proposta de arquitetura, identificada individualmente; e (c) divergências entre elas. Descrever componentes, relações, fluxos, estados e limites. Incluir Mermaid/D2 ou referência aos diagramas quando isso melhorar a compreensão.

### 5.1 Registro de visões e propostas

| ID | Visão/proposta | Origem e data | Classificação/estado | Pressupostos | Relação com o AS-IS | Conflitos/impactos |
|---|---|---|---|---|---|---|
| `[V-XX]` | `[formulação sem apagar alternativas]` | `[fonte/proveniência]` | `[hipótese/proposta/decisão; estado]` | `[pressupostos]` | `[diferença para o implementado]` | `[IDs relacionados]` |

Visões incompatíveis devem permanecer identificáveis em paralelo até haver decisão explícita de resolução. Registrar convergências sem apagar diferenças residuais.

## 6. Fluxos e casos de uso

Para cada fluxo:

1. pré-condições;
2. atores e componentes;
3. sequência de eventos;
4. dados envolvidos;
5. resultado esperado;
6. falhas e recuperação;
7. evidência de que o fluxo existe.

## 7. Código, algoritmos e parâmetros

Incluir somente trechos necessários para explicar o estado da arte. Referenciar arquivos de código e indicar se o trecho é histórico, atual, experimental ou incompleto.

## 8. Evidências e fontes

| Evidência | Tipo | Caminho relativo | O que sustenta | Limitações |
|---|---|---|---|---|
| `[ID]` | `texto/código/imagem/link` | `KNOWLEDGE/...` | `[afirmação]` | `[limitação]` |

Nunca copiar credenciais, tokens ou dados pessoais. Descrever material sensível sem reproduzi-lo.

## 9. Evolução arqueológica

Reconstruir a trajetória do tema em ordem temporal ou por versões:

| Período/versão | Formulação/estado | Mudança | Motivo/evidência | Resultado |
|---|---|---|---|---|
| `[data]` | `[estado anterior]` | `[mudança]` | `[fonte/decisão]` | `[estado posterior]` |

## 10. Decisões tomadas

Para cada decisão, registrar o problema, alternativas, escolha, justificativa, consequências e evidências. Referenciar `BCE/REGISTRO_DECISOES.md` quando houver um ID.

## 11. Propostas abandonadas, alternativas descartadas e caminhos sem saída

Esta seção é obrigatória, mesmo quando o inventário ainda estiver pendente. Seu objetivo é preservar conhecimento negativo e evitar repetir caminhos já percorridos. Não presumir que uma proposta abandonada seja inválida para sempre.

| ID | Proposta/caminho e formulação original | Origem/data/contexto | Classificação/estado | O que foi efetivamente tentado | Resultado e evidências | Motivo do encerramento | Aprendizados/limitações | Condições para reconsiderar | Sucessora/substituta |
|---|---|---|---|---|---|---|---|---|---|
| [AB-XX] | [descrição fiel] | [fonte, autoria, data e problema] | [não adotada/rejeitada/abandonada/experimento inconclusivo/substituída] | [ações comprovadas] | [resultado, fonte e limites] | [motivo comprovado ou desconhecido] | [o que aprendemos] | [o que precisaria mudar] | [ID/link ou nenhum] |

Regras de preenchimento:

- Diferenciar proposta nunca adotada, alternativa rejeitada antes da execução, caminho abandonado após início, experimento inconclusivo e solução substituída.
- Preservar a formulação original, o contexto histórico e a proveniência. Registrar separadamente fatos, relatos, inferências e motivos ainda desconhecidos.
- Descrever o percurso real e as evidências: código, commits, configurações, testes, logs, custos e resultados, quando disponíveis. Não transformar tentativa narrada em execução comprovada.
- Explicar por que o caminho foi encerrado e quais condições/pressupostos falharam. Se a razão não estiver documentada, escrever explicitamente “motivo desconhecido/não confirmado”.
- Registrar o aprendizado reutilizável e o risco de repetir o mesmo beco sem saída.
- Indicar se, e sob quais mudanças verificáveis, o caminho poderia ser reconsiderado. A classificação “abandonada” não significa proibição eterna.
- Vincular decisões, propostas sucessoras e DOMs relacionados sem duplicar o conteúdo canônico.
- Se nenhum caso tiver sido identificado, registrar o limite da auditoria e declarar “inventário pendente” ou “nenhum caso identificado na cobertura realizada”; não declarar inexistência histórica sem cobertura suficiente.

## 12. Otimizações, correções e melhorias

Documentar problema original, intervenção, trade-offs, resultado conhecido e riscos introduzidos.

## 13. Conflitos e incertezas

| ID | Questão | Fontes em conflito | Impacto | Resolução/ação |
|---|---|---|---|---|
| `[C-XX]` | `[questão]` | `[caminhos]` | `[impacto]` | `[ação]` |

## 14. Lacunas e questões em aberto

Priorizar as perguntas que impedem validação ou implementação. Cada lacuna deve ter uma próxima ação concreta e, quando possível, uma fonte a consultar.

## 15. Relações com outros documentos

- Incluir somente referências necessárias, com links Markdown relativos que abram diretamente o documento e, quando útil, a seção específica.
- Identificar em uma frase a relação/dependência; não reproduzir conteúdo, definições, requisitos ou decisões que tenham documento canônico próprio.
- Antes de criar uma seção ou documento novo, pesquisar se o assunto já está coberto. Se estiver, atualizar a fonte canônica e acrescentar referência cruzada no documento relacionado; criar novo DOM somente quando houver domínio coeso e conteúdo próprio que justifique separação.
- `[DOM-XX]` — `[relação objetiva]` — `[link relativo para documento/seção canônica]`
- `[GOV-XX]` — `[relação objetiva]` — `[link relativo]`

## 16. Histórico de versões do documento

| Versão | Data | Alteração | Fontes/commit |
|---|---|---|---|
| `0.1.0` | `[data]` | Estrutura inicial | `[commit]` |

## 17. Próximo passo de curadoria

Escrever uma única ação inequívoca para o próximo agente, incluindo os caminhos das fontes que devem ser lidos e o resultado esperado.
