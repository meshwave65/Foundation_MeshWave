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

## 11. Alternativas, descartes e ideias não adotadas

Não remover ideias descartadas. Registrar o que foi considerado, por que não foi escolhido, em que condições poderia voltar a ser útil e qual fonte documenta o descarte.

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
