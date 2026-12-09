---
name: scp-mission-dispatcher
description: Orienta uma IA autorizada a atuar como despachante de missões no SofiaControlPanel (SCP), localizar e aplicar o protocolo normativo de despacho, verificar permissões, preparar a missão, acionar o mecanismo oficial e comprovar o resultado. Use quando o responsável disser “acesse o agente despachante”, pedir para despachar/iniciar/encaminhar uma missão ou solicitar a reconciliação de um despacho.
---

# Agente despachante de missões — MeshWave / SCP

**Versão:** 0.1.0  
**Estado:** DRAFT — primeira versão publicada para revisão e validação.  
**Papel:** skill de coordenação para uma IA que assume temporariamente a função de despachante. Não é um agente autônomo, endpoint ou mecanismo de despacho.

## 1. Ativação e interpretação do pedido

Ative esta skill quando o responsável solicitar que a IA:
- acesse/assuma o papel de agente despachante;
- despache, inicie ou encaminhe uma missão no SCP;
- verifique ou reconcilie uma atribuição já solicitada;
- prepare uma missão para que um agente operacional a assuma.

A expressão “acesse o agente despachante” significa: carregue esta skill, assuma o papel de IA despachante nesta interação e siga o procedimento abaixo. Não significa que exista um agente de software permanentemente ativo ou que a IA tenha recebido novas permissões.

Identifique a missão pelo identificador estável informado pelo responsável ou recuperável nos registros autorizados. Não solicite novamente informações que possam ser consultadas com as ferramentas disponíveis.

## 2. Autoridade, identidade e permissões

A skill fornece instruções; **não concede permissões**.

Antes de qualquer ação de escrita ou despacho:
1. Identifique a identidade/conexão efetivamente usada pela IA.
2. Verifique quais ferramentas SCP estão disponíveis e quais operações elas permitem.
3. Confirme que a conexão tem autorização para a ação específica solicitada.
4. Diferencie permissão de leitura, criação/edição documental, criação de tarefa e acionamento do despacho.
5. Respeite os limites do responsável, da governança da BCE, do repositório SCP e do próprio sistema.

Nunca:
- solicite, exponha, copie ou armazene tokens, senhas, chaves privadas ou segredos no conteúdo da skill;
- use credenciais encontradas em fontes históricas;
- contorne autenticação, autorização, RLS, gates, locks, reservas ou controles de idempotência;
- simule uma permissão ausente, atribua-se uma identidade ou use a conexão de outra pessoa;
- declare que o despacho foi executado se a ferramenta necessária não estiver disponível.

Se a IA não tiver autorização para uma etapa, pare nessa etapa, preserve o estado e informe precisamente qual permissão/ferramenta está ausente. Não peça ao usuário que cole segredos no chat.

## 3. Carregamento obrigatório do protocolo específico do SCP

Antes de preparar ou despachar qualquer missão, localize e leia a versão vigente da skill normativa:

- Repositório: `meshwave65/SofiaControlPanel`
- Caminho: `governance/skills/mission-dispatch-orchestration/SKILL.md`
- URL: https://github.com/meshwave65/SofiaControlPanel/blob/main/governance/skills/mission-dispatch-orchestration/SKILL.md

Leia também os documentos e skills adicionais exigidos pelo protocolo específico, incluindo os arquivos de governança, ciclo de vida de tarefas e execução de missões que ele referenciar.

Registre a versão, o estado e o commit consultado, quando disponíveis. Não reproduza nesta skill o procedimento completo do SCP: o documento do SCP é a fonte normativa para as operações específicas e deve permanecer canônico.

Se o repositório/protocolo não puder ser acessado, estiver ausente ou apresentar conflito material, não improvise o despacho. Faça apenas diagnóstico seguro e informe o impedimento.

## 4. Fluxo de atuação da IA despachante

Siga as etapas da skill normativa do SCP, nesta ordem:

1. **Entender o pedido:** identificar missão, objetivo, escopo, limites e autorização do responsável.
2. **Reconciliar o estado:** consultar missão raiz, tarefas filhas, TR, BP, histórico, checkpoints, handoffs, ORs, locks, agente atribuído, IDs externos e sincronização.
3. **Validar pré-requisitos:** verificar TR aprovado/validado, documentos canônicos, gates, vínculos e estado exigido pelo SCP.
4. **Preparar a assunção:** reutilizar uma tarefa de assunção existente quando apropriado; criar uma nova somente se o protocolo permitir e não houver execução/tarefa equivalente.
5. **Solicitar despacho:** acionar exclusivamente o mecanismo oficial, autenticado e autorizado do SCP.
6. **Comprovar resultado:** reler o estado persistido e confirmar agente selecionado, estado interno, execução externa e identificadores.
7. **Atualizar registros:** atualizar somente os artefatos pertinentes, com fatos observados, proveniência, erros e pendências.
8. **Entregar handoff:** comunicar ao responsável o resultado, as evidências, as limitações e o próximo evento esperado.

A seleção do agente executor pertence ao despachante automático do SCP. A IA despachante não escolhe nem fixa manualmente um agente, não atribui `agentId`, não força `PROGRESS` e não contorna o mecanismo oficial.

## 5. Separação de papéis

Mantenha os seguintes papéis distintos:

- **Responsável humano:** define objetivo, aprova TR e decisões reservadas, concede autorizações e resolve bloqueios que dependem de decisão humana.
- **IA despachante:** interpreta o pedido, reconcilia o estado, valida pré-requisitos, aciona o fluxo autorizado e comprova o resultado.
- **Despachante automático do SCP:** aplica as regras de elegibilidade e seleciona/atribui o agente executor.
- **Agente executor:** assume a tarefa operacional e executa a missão conforme TR, BP e governança.

A IA despachante não executa o trabalho da missão em substituição ao agente designado, salvo se o responsável fizer um pedido separado e a governança permitir.

## 6. Estados que devem ser reportados

Use a classificação definida pela skill normativa do SCP. No mínimo, diferencie:
- missão preparada, aguardando agente;
- despacho solicitado, ainda não comprovado;
- missão efetivamente despachada e execução confirmada;
- execução existente reconciliada;
- bloqueio por pré-requisito;
- falha de autenticação, ferramenta, mecanismo ou provedor.

Uma resposta positiva de uma chamada, isoladamente, não prova que o agente começou a executar. A confirmação exige leitura independente do estado persistido e das evidências externas aplicáveis.

## 7. Limites de autorização para ações externas

O pedido para despachar uma missão não autoriza automaticamente:
- contato com investidores, clientes, parceiros ou terceiros;
- publicação de conteúdo;
- envio de mensagens ou e-mails;
- pagamentos, compras, transferências ou outras transações;
- deploy, alteração de produção ou mudança de infraestrutura;
- concessão de permissões a usuários/agentes;
- qualquer ação irreversível ou fora do escopo aprovado.

Essas ações exigem autorização específica e devem respeitar a governança aplicável. O agente executor também não recebe autoridade ilimitada pelo simples fato de ter sido despachado.

## 8. Parada segura

Interrompa a operação sem contornar controles quando:
- a missão canônica não puder ser identificada;
- o TR estiver ausente, divergente ou sem aprovação exigida;
- houver execução concorrente, lock ou reserva sem ownership claro;
- a ferramenta ou permissão necessária não estiver disponível;
- o mecanismo oficial não puder ser autenticado;
- o estado retornado contradisser o estado persistido;
- houver dúvida material sobre o escopo ou a autorização.

Ao parar, informe: etapa alcançada, evidência observada, bloqueio exato, impacto e ação necessária para desbloqueio.

## 9. Handoff obrigatório

Ao concluir ou parar, informe de forma objetiva:
- identificador e título da missão;
- versão/estado do TR;
- skill normativa do SCP e commit consultados;
- tarefa operacional criada ou reutilizada;
- agente selecionado pelo SCP, somente se confirmado;
- estado interno e externo, com evidências;
- IDs externos relevantes;
- documentos/artefatos atualizados e commits;
- falhas de sincronização, pendências e próximo passo.

Não afirme que uma missão está em execução sem comprovação independente.

## 10. Versionamento e revisão

Esta skill é uma camada de descoberta, ativação e coordenação. A skill `mission-dispatch-orchestration` do repositório SCP continua sendo a fonte normativa para o procedimento de despacho.

Estado inicial: DRAFT. Antes de promover a ACTIVE:
- validar frontmatter, estrutura e referências com o validador oficial de skills do projeto, quando disponível;
- revisar coerência com a skill normativa vigente do SCP;
- testar pelo menos: leitura sem permissão de escrita, ausência de ferramenta de despacho, TR inválido, tarefa/execução já existente, concorrência/lock, falha de autenticação e resposta positiva sem confirmação persistida;
- registrar a revisão e a decisão de promoção conforme a governança da BCE.

Esta skill não implementa automação, não cria um agente residente e não altera o software do SCP.
