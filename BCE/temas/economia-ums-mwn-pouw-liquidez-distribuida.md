# Modelo econômico da MeshWave: PoUW, UMS, MWN e liquidez distribuída

**Tipo de documento:** registro conceitual e arquitetural  
**Data de elaboração:** 2026-10-25  
**Estado:** consolidação de conclusões conceituais discutidas; não constitui especificação final nem comprovação de implementação  
**Escopo:** princípios de remuneração por trabalho útil, contabilização em UMS, conversão e circulação de MWN, gestão automática de saldos e integridade econômica.

---

## 1. Objetivo

Registrar de forma rastreável as conclusões conceituais alcançadas sobre a relação entre Proof of Useful Work (PoUW), UMS e MWN no ecossistema MeshWave, incluindo a analogia do reservatório hidrelétrico, os modos de gestão de saldo dos MeshWalkers, o reconhecimento de contribuições úteis de diferentes naturezas — inclusive contribuições financeiras ao desenvolvimento do ecossistema — e os riscos de fabricação artificial de demanda.

O documento distingue:
- **Princípios conceituais estabelecidos nesta discussão**;
- **Consequências arquiteturais derivadas desses princípios**;
- **Questões ainda abertas**, que precisam ser especificadas antes de qualquer implementação ou afirmação de garantia econômica.

Este registro não afirma que os mecanismos descritos já estejam implementados.

## 2. Conceitos fundamentais

### 2.1 PoW e PoUW não são equivalentes

**PoW (Proof of Work)**, no contexto desta discussão, comprova que determinado trabalho computacional foi realizado. A execução pode ser real, mensurável e tecnicamente correta, mas isso não demonstra, por si só, que a rede obteve utilidade.

**PoUW (Proof of Useful Work)** comprova que uma contribuição realizada foi útil para a rede, atendendo a uma necessidade legítima e produzindo benefício efetivo verificável. Na MeshWave, o conceito não se limita à execução de trabalho computacional: pode abranger qualquer contribuição mensurável que gere utilidade para o ecossistema, observados os critérios de reconhecimento definidos pelo protocolo e pela governança.

A distinção fundamental não é entre trabalho real e trabalho fictício apenas. Um trabalho pode ser computacionalmente real e ainda assim não ser útil ou economicamente legítimo para a rede.

### 2.2 Regra de remuneração por PoUW

Princípio estabelecido:

> Todo PoUW gera UMS. Se o trabalho foi comprovadamente útil para a rede, sua remuneração é obrigatória.

O critério de elegibilidade é a utilidade comprovada, e não o mero consumo de CPU, armazenamento, largura de banda, energia ou volume de pacotes.

A comprovação de utilidade determina que o trabalho é remunerável. Ela não implica, por si só, que todos os trabalhos úteis devam receber quantidades idênticas de UMS. A métrica e a escala de remuneração ainda precisam ser definidas.

Em contrapartida, nem todo PoW gera UMS: a execução computacional que não comprova utilidade efetiva não gera créditos apenas por ter ocorrido.

### 2.3 UMS

A UMS é a unidade interna de contabilização econômica do ecossistema. Registra valor atribuído a contribuições úteis e permite contabilizar o consumo ou a transferência de valor segundo as regras do protocolo.

Para a analogia usada nesta discussão, UMS representa **potencial econômico acumulado**. Não deve ser confundida com MWN em circulação nem com dinheiro fiduciário disponível.

### 2.4 MWN

MWN é o ativo fungível destinado à circulação de valor entre participantes e à conexão entre a economia interna da MeshWave e o mercado externo.

Nesta concepção, MWN não é a própria economia interna nem precisa representar todo o saldo de UMS existente. Sua função inclui servir como meio obrigatório para transferências entre participantes, se essa regra for adotada no protocolo.

A cotação externa de MWN é distinta da unidade de contabilização interna UMS. O preço em reais, dólares, euros ou outra moeda é determinado pelas condições de mercado e não fica automaticamente garantido por uma equivalência contábil interna.

### 2.5 Moedas e saldos distintos na carteira

A carteira de um MeshWalker pode expor pelo menos três saldos conceitualmente distintos:
1. UMS — contabilização interna;
2. MWN — ativo de circulação/conversão;
3. Saldos fiduciários — reais, dólares, euros ou outras moedas, quando efetivamente disponíveis por operações de liquidação.

A representação de um saldo em moeda fiduciária não deve ser confundida com a capacidade de resgatar esse valor sem recursos, comprador ou liquidez efetivamente disponíveis.

## 3. PoUW como base de integridade econômica

O sistema não deve remunerar simplesmente o volume de atividade computacional. Caso contrário, seria possível tentar produzir UMS artificialmente por meio de transferências fictícias, tráfego redundante, solicitações sem finalidade ou processamento repetido sem benefício adicional.

O protocolo precisa distinguir pelo menos três dimensões:

1. **Execução:** o trabalho foi realmente realizado?
2. **Utilidade:** a tarefa respondeu a uma necessidade legítima da rede e produziu um resultado útil verificável?
3. **Integridade econômica:** a demanda foi criada legitimamente ou foi fabricada para extrair remuneração do sistema?

A existência de execução verificável não prova automaticamente utilidade. A utilidade alegada também não deve ser aceita apenas porque há dispositivos, pacotes, tarefas ou registros diferentes envolvidos.

### 3.1 Trabalho entre dispositivos do mesmo participante

Se um participante gera uma solicitação em um dispositivo sob seu controle e a atende por outro dispositivo também sob seu controle, a atividade pode representar apenas uma movimentação interna de custos e receitas. Se não houver utilidade efetiva para a rede, não deve gerar UMS líquidas por mera produção de demanda.

A análise deve considerar a operação em seu conjunto, sem presumir que todo trabalho entre dispositivos do mesmo titular seja inútil. Se existir uma necessidade legítima e benefício verificável para a rede, a relação de titularidade, isoladamente, não invalida o trabalho.

### 3.2 Exploração de dispositivos de terceiros

Um risco mais sofisticado ocorre quando um participante induz demanda computacional em dispositivos de terceiros e direciona a execução remunerada para dispositivos que controla. O processamento pode ser real, mas a demanda pode ter sido artificialmente provocada para capturar remuneração enquanto terceiros suportam os custos.

O protocolo deve procurar evidências de autorização, legitimidade da demanda, benefício produzido e padrões de coordenação abusiva. A análise não deve classificar automaticamente toda operação entre participantes distintos como fraude, nem presumir fraude apenas porque um participante obtém lucro.

### 3.3 Consequência

O princípio é:

> A MeshWave remunera a contribuição útil comprovada, e não a capacidade de provocar consumo computacional ou fabricar demanda.

A prevenção de fraude deve também considerar duplicidade de contabilização, repetição de resultados, autoindução de demanda e conluio. Os critérios de detecção, contestação e resolução continuam pendentes de especificação técnica.

## 4. UMS como potencial econômico: analogia do reservatório hidrelétrico

A analogia construída na discussão é a de uma hidrelétrica:

| Elemento da analogia | Correspondência conceitual na MeshWave |
|---|---|
| Chuva | Fluxo de PoUW realizado continuamente, conforme a atividade real da rede |
| Reservatório de água | Saldo acumulado de UMS |
| Água potencialmente disponível para geração | UMS elegíveis para conversão, depois de reservas e obrigações |
| Comportas | Regras, autorizações, limites e mecanismo de conversão |
| Turbinas/geração | Materialização ou disponibilização de MWN para atender às necessidades de circulação |
| Distribuição de eletricidade | Circulação de MWN entre participantes e, quando possível, interação com o mercado externo |
| Água que pode retornar ao reservatório | Reconversão de MWN em UMS, conforme as regras do protocolo |

### 4.1 A diferença decisiva em relação à hidrelétrica

Na hidrelétrica convencional, a água que passou pelas turbinas não retorna ao reservatório espontaneamente em condições economicamente equivalentes; bombeá-la de volta exige energia.

Na MeshWave, a conversão é protocolar e pode ter um caminho inverso: MWN pode ser reconvertido em UMS. A reconversão não é uma impossibilidade física nem requer que se trate o ativo como energia física consumida. Ela depende das regras contábeis e econômicas do sistema.

Por isso, a analogia representa o fluxo, o estoque e a gestão de potencial — não uma equivalência física entre UMS e MWN.

### 4.2 A “chuva” de PoUW

A geração de PoUW é a fonte contínua potencial de novas UMS: quando a rede recebe trabalho útil comprovado, o protocolo deve atribuir a remuneração correspondente.

A chuva pode variar em intensidade. A emissão de UMS depende de trabalho útil efetivamente realizado, não de uma promessa de fluxo invariável. O volume de PoUW e a quantidade de UMS geradas dependem da atividade real da rede e das regras de mensuração e remuneração.

### 4.3 Consequência estrutural

A MeshWave não precisa manter todo o potencial econômico contabilizado em UMS permanentemente materializado em MWN. A conversão pode ocorrer conforme a demanda por transferências e a disponibilidade elegível.

Assim, o tamanho do saldo interno em UMS pode ser diferente do estoque de MWN em circulação.

## 5. Transferências entre participantes por meio de MWN

Uma regra considerada nesta discussão é que UMS não podem ser transferidas diretamente de um participante para outro. A transferência de valor deve passar obrigatoriamente pela conversão em MWN.

Fluxo conceitual:
1. O participante remetente possui UMS elegíveis.
2. O protocolo converte o montante autorizado em MWN.
3. O MWN é transferido ao destinatário.
4. O destinatário pode manter MWN ou reconvertê-lo em UMS, conforme as regras.
5. Se a conversão de retorno for realizada, o saldo interno do destinatário é atualizado segundo a regra de conversão.

Essa regra torna MWN o instrumento obrigatório de circulação entre participantes, e não apenas uma ponte opcional para o mercado externo.

### 5.1 Demanda transacional não significa saldo obrigatório

Como conversão e reconversão podem ser automáticas, o participante não precisa manter um saldo positivo permanente de MWN. Pode manter saldo zero e autorizar o protocolo a converter UMS elegíveis quando houver demanda e capacidade para atender à operação.

É necessário distinguir:
- **Demanda transacional:** MWN necessário para executar uma transferência;
- **Estoque circulante:** MWN efetivamente disponível em determinado momento;
- **Saldo mínimo de MWN:** parâmetro opcional configurado pelo participante;
- **Demanda especulativa:** compra de MWN motivada pela expectativa de valorização.

A obrigatoriedade de utilizar MWN em transferências cria uma necessidade de uso transacional. Não garante, isoladamente, um estoque mínimo permanente, uma demanda constante por saldo, liquidez externa ou valorização do ativo.

## 6. Gestão de saldos pelo MeshWalker

A gestão de UMS e MWN é independente. O participante pode optar por administração manual ou automática de cada saldo, de acordo com as funcionalidades oferecidas pelo protocolo.

### 6.1 Gestão de MWN

O participante pode, por exemplo, definir um saldo mínimo de 2 MWN e máximo de 5 MWN. Também pode definir saldo mínimo e máximo iguais a zero e permitir conversões sob demanda, desde que possua UMS elegíveis suficientes e tenha autorizado as operações.

Os limites configurados são políticas de saldo; não significam garantia de execução se faltarem UMS, demanda atendível, capacidade operacional ou condições exigidas pelo protocolo.

### 6.2 Gestão de UMS

O participante também escolhe entre:
- **Modo manual:** administra suas próprias conversões e reservas. Pode ficar sem UMS utilizáveis para uma operação interna, mesmo que tenha MWN ou saldo fiduciário, se não realizar a conversão necessária. Isso pode levar a uma requisição não atendida até que ele próprio intervenha.
- **Modo automatizado:** autoriza o protocolo a administrar reservas e conversões dentro de limites definidos. O sistema pode estimar a necessidade pessoal com base no histórico de consumo e preservar uma reserva mínima, disponibilizando apenas o excedente elegível para atender às demandas de conversão da rede.

### 6.3 Exemplo de reserva pessoal

Um MeshWalker tem 180.000 UMS e configura ou autoriza uma reserva pessoal de 100.000 UMS:
- Reserva pessoal: 100.000 UMS;
- Excedente potencialmente elegível: 80.000 UMS.

O excedente não é automaticamente convertido. A conversão depende da demanda efetiva, das regras, das autorizações e de outras obrigações.

Se o histórico de consumo indicar que a necessidade pessoal pode aumentar, o sistema pode recomendar ou, quando expressamente autorizado, ajustar a reserva. O protocolo deve deixar claro se a reserva é um limite rígido ou uma recomendação adaptativa.

### 6.4 Condições mínimas para conversão automática

A conversão automática deve considerar, no mínimo:
1. demanda real por MWN;
2. saldo de UMS disponível;
3. reservas pessoais e obrigações;
4. autorização e limites definidos pelo participante;
5. disponibilidade operacional e regras de conversão;
6. prevenção de dupla utilização do mesmo saldo em operações concorrentes.

A automação é uma opção de gestão, não uma garantia de que toda requisição será atendida.

## 7. Conversão, reconversão e equilíbrio econômico

O modelo contempla dois sentidos de ajuste:

- **UMS → MWN:** materializa parte do saldo interno quando é necessário atender a transferências ou outras operações autorizadas;
- **MWN → UMS:** retira MWN da função circulante daquele participante e devolve o valor correspondente à contabilização interna, segundo as regras do protocolo.

Se MWN estiver escasso diante de demanda real, o preço externo pode subir. Isso pode tornar a conversão de UMS em MWN mais atrativa para participantes que tenham autorizado a operação. A conversão pode aumentar a oferta circulante e atenuar a escassez.

Se houver excesso de MWN ou baixa demanda, o preço pode cair e alguns titulares podem preferir reconverter MWN em UMS, reduzindo o estoque circulante, se as regras permitirem.

Esses são mecanismos potenciais de feedback, não garantias de equilíbrio automático. O resultado depende de utilidade real, demanda, liquidez, regras de conversão e reconversão, incentivos, limites de emissão e capacidade da rede.

### 7.1 UMS interna e preço externo de MWN

A unidade de contabilização interna e a cotação externa não devem ser confundidas. Um parâmetro interno de conversão não fixa necessariamente o preço de MWN no mercado externo.

Uma taxa protocolar fixa e incondicional entre UMS e MWN, combinada com preço de mercado livre, pode criar oportunidades persistentes de arbitragem, pressão de conversão ou resgate. O desenho definitivo precisa explicar como os dois lados se conciliam.

### 7.2 Circulação zero

É conceitualmente possível que o estoque circulante de MWN chegue a zero se todos os tokens forem reconvertidos e invalidados/queimados, caso esse seja o mecanismo adotado. Se os tokens retornarem a uma reserva para reemissão futura, o estoque circulante pode ser zero sem que a oferta total do protocolo seja zero.

A economia interna em UMS poderia continuar operando sem MWN circulante somente se o protocolo permitir essa operação e houver outro caminho para as atividades internas que não exijam transferências entre participantes. Como transferências diretas de UMS foram consideradas proibidas neste modelo, o comportamento do sistema sem MWN circulante precisa ser especificado para evitar contradição operacional.

## 8. Registro monetário em reais, dólares ou euros

A carteira pode mostrar saldos fiduciários associados a operações, mas uma conversão interna UMS/MWN não cria, por si só, dinheiro fiduciário.

É preciso distinguir:
- valor de mercado estimado do MWN;
- valor fiduciário efetivamente recebido por uma venda;
- crédito de remuneração concedido pelo protocolo;
- saldo fiduciário liquidado e disponível para saque ou pagamento.

Se o participante recebe moeda fiduciária pela venda efetiva de MWN ou por uma remuneração definida pelo sistema, o saldo pode aumentar conforme a operação realizada. Não se deve creditar automaticamente moeda fiduciária apenas porque houve uma conversão interna ou porque o MWN tem uma cotação observável.

## 9. Princípios conceituais consolidados

1. **Utilidade antes da remuneração:** PoUW é trabalho útil comprovado, não apenas trabalho computacional realizado.
2. **Remuneração obrigatória:** todo PoUW elegível gera UMS; a remuneração é parte da definição operacional do PoUW na MeshWave.
3. **PoW não é suficiente:** trabalho computacional sem utilidade comprovada não gera UMS apenas por consumir recursos.
4. **UMS é contabilização interna:** representa valor reconhecido dentro da economia da rede.
5. **MWN é ativo de circulação e conexão externa:** não é sinônimo de UMS nem da economia inteira.
6. **Materialização sob demanda:** UMS elegíveis podem permanecer não convertidas até que exista necessidade.
7. **Conversão reversível:** o protocolo pode converter UMS em MWN e reconverter MWN em UMS segundo suas regras.
8. **Transferência obrigatoriamente via MWN:** conforme a regra considerada, UMS não são transferidas diretamente entre participantes.
9. **Saldo MWN opcional:** automação permite saldo zero ou limites mínimos/máximos configurados, sujeito à disponibilidade de UMS.
10. **Gestão individual de UMS:** o participante pode optar por gestão manual ou automática, com consequências operacionais distintas.
11. **Reserva pessoal antes do excedente:** em modo automatizado, somente UMS elegíveis após reservas e obrigações podem ser consideradas para conversão a serviço da rede.
12. **Prevenção de demanda artificial:** a remuneração depende de utilidade efetiva e demanda legítima, não do volume bruto de atividade.
13. **Liquidez distribuída potencial:** os participantes podem autorizar a disponibilização de UMS elegíveis, sem exigir uma reserva central única de MWN.
14. **Equilíbrio não garantido:** mecanismos de feedback podem moderar escassez ou excesso, mas não garantem preço estável nem valorização.
15. **Cotação externa não é garantia fiduciária:** preço de mercado e conversão interna são dimensões distintas.
16. **Validação de consenso é trabalho elegível à PoUW:** a avaliação e o voto sobre operações e blocos podem constituir uma categoria própria de trabalho útil, desde que a participação seja registrada conforme o protocolo.
17. **O voto comprova a participação:** um voto autenticado, vinculado à operação designada e registrado dentro do prazo é a evidência operacional da execução da tarefa de validação. Não se exige uma segunda prova independente de que o validador analisou a operação.
18. **Ausência de voto não gera UMS pela tarefa:** se o validador não registrar resposta dentro do prazo, não recebe a recompensa de validação daquela requisição; a ausência também alimenta a avaliação de disponibilidade e credibilidade.
19. **A recompensa não depende de concordar com a maioria:** votos válidos pela aprovação ou rejeição podem ser remuneráveis. O resultado coletivo do consenso e o reconhecimento econômico da participação são decisões distintas.
20. **Credibilidade dinâmica dos validadores:** respostas válidas e consistentes preservam ou recuperam credibilidade; ausências recorrentes podem reduzir prioridade, suspender a condição de validador primário e, abaixo de um limite, retirar a elegibilidade para validar.
21. **Crédito único e atribuição verificável:** votos devem ser autenticados, vinculados à tarefa e contabilizados de forma idempotente, para que retransmissões não gerem UMS duplicadas.
22. **Consenso não basta para provar utilidade econômica da operação:** o protocolo deve distinguir a validade formal de uma transação/bloco da elegibilidade econômica do trabalho que ela representa, para limitar operações fabricadas ou conluio voltado à obtenção de UMS.

## 10. Questões em aberto para especificação futura

Este relatório registra conceitos, não fecha as regras de implementação. Os seguintes pontos permanecem abertos:

### 10.1 Remuneração de PoUW
- Como medir a utilidade e atribuir a quantidade de UMS por tipo de trabalho?
- Como evitar duplicidade de créditos para um mesmo resultado?
- Como tratar utilidade parcial, tarefas compostas, falhas, retrabalho e resultados posteriormente invalidados?

### 10.2 Legitimidade da demanda e antifraude
- Como provar autorização e finalidade de uma tarefa?
- Quais evidências serão usadas para distinguir demanda genuína de autoindução ou conluio?
- Como lidar com privacidade, falsos positivos, contestação e recurso?
- Como contabilizar custos e receitas entre dispositivos ou participantes relacionados sem presumir que toda relação seja abusiva?

### 10.3 Regras de conversão
- A conversão UMS/MWN terá taxa fixa, variável ou combinação?
- Como são calculadas taxas, arredondamentos, custos e limites?
- A reconversão destrói/queima MWN, devolve-o a uma reserva ou utiliza outro mecanismo?
- Como tratar conversões simultâneas e impedir dupla utilização de UMS?

### 10.4 Liquidez e atendimento de demanda
- O que ocorre quando a demanda por MWN excede todas as UMS elegíveis autorizadas?
- Qual é a ordem de prioridade entre requisições?
- Existem limites por participante, por período ou por concentração?
- Como se define o comportamento quando o estoque circulante de MWN é zero?

### 10.5 Gestão automatizada
- A reserva baseada no histórico é rígida, adaptativa ou recomendada?
- Como o usuário autoriza alterações automáticas?
- Como o protocolo protege saldos reservados contra operações concorrentes?
- Como são apresentados consentimento, histórico, limites e possibilidade de interrupção da automação?

### 10.6 Validação de consenso e credibilidade dos nós
- Quais são os prazos de resposta, os critérios para considerar um voto válido e o tratamento de votos tardios?
- Como serão calculados os níveis de credibilidade, as janelas de avaliação, os limites de prioridade, a suspensão e a remoção de validadores?
- Como o sistema distingue indisponibilidade do nó de falhas de comunicação ou de infraestrutura compartilhada, sem conceder UMS por uma tarefa sem voto registrado?
- Como a seleção e a distribuição de tarefas reduzem o risco de identidades sob controle comum formarem um quórum para fabricar operações remuneráveis?
- Qual será a política de recompensa por participação, sem vincular o pagamento à aprovação da operação nem permitir crédito duplicado?

### 10.6 Liquidação fiduciária e mercado externo
- Como se distinguem cotação indicativa, ordem de venda e liquidação efetiva?
- Quem provê liquidez fiduciária e sob quais condições?
- Como a interface evita sugerir que MWN garante resgate ou poder de compra externo?

## 11. Conclusão

O modelo conceitual discutido separa a geração de valor útil, sua contabilização interna e sua materialização para circulação:

**PoUW útil comprovado → remuneração obrigatória em UMS → conversão de UMS elegíveis em MWN conforme a demanda → transferência de MWN → eventual reconversão para UMS.**

A analogia do reservatório expressa a ideia de que a economia interna pode acumular potencial em UMS sem materializar todo esse valor em MWN ao mesmo tempo. O PoUW alimenta o reservatório; as regras de conversão controlam a passagem para a circulação; e a reconversão permite o retorno contábil do valor.

A validação de consenso também pode ser reconhecida como categoria própria de PoUW: o voto autenticado e registrado comprova a participação do validador; a ausência de voto não gera UMS pela tarefa e afeta sua credibilidade. A credibilidade determina a prioridade e a permanência no conjunto de validadores, enquanto o consenso determina a validade da operação. Essas funções devem permanecer separadas.

A integridade do modelo depende de remunerar a utilidade efetiva e impedir que atividade computacional ou demanda fabricada seja confundida com contribuição útil. A gestão automatizada de reservas e conversões pode distribuir a liquidez entre participantes, preservando a autonomia de quem escolhe o modo manual.

Essas conclusões formam uma base conceitual para especificação posterior. Não equivalem a prova de viabilidade econômica, garantia de estabilidade de preço ou descrição de mecanismos já implementados.

---

## 12. Proveniência e limite deste registro

Este documento foi elaborado a partir da discussão conceitual realizada em 25 de outubro de 2026. Ele registra as definições e hipóteses explicitamente estabelecidas durante essa conversa, organiza suas consequências arquiteturais e lista questões ainda não resolvidas.

Não foram realizadas, como parte deste registro, validação de código, auditoria de contratos inteligentes, simulação quantitativa, parecer jurídico/financeiro ou verificação independente de implementação.

## 13. Clarificação do módulo Mercado como exchange de fronteira — 2026-10-27

**Origem:** esclarecimento do responsável pelo projeto nesta sessão. Esta seção registra a arquitetura pretendida; não é evidência de implementação nem substitui a especificação operacional.

### 13.1 Posição arquitetural

O módulo denominado **Mercado** no simulador é entendido como uma exchange/integrador de fronteira do ecossistema MeshWave. Faz parte da arquitetura do produto, mas não da economia operacional interna. Sua função é conectar saldos UMS isolados por usuário ao mercado externo de MWN e, quando aplicável, à liquidação fiduciária.

Dentro do ecossistema, serviços, geração de demanda e disponibilização de recursos dos nós são contabilizados em UMS. MWN não é unidade de pagamento desses serviços internos. A UMS de um usuário não é transferida diretamente para outro usuário. Uma transferência de valor entre contas exige a passagem pela fronteira: UMS elegível do remetente → MWN negociável externamente → MWN adquirido para o destinatário → UMS creditada na conta interna do destinatário, conforme as regras de conversão.

### 13.2 Operação com provedores externos

O Mercado pode operar uma exchange MeshWave própria, integrar uma ou mais exchanges parceiras, ou combinar esses modelos. Um parceiro como a Binance é apenas um exemplo de executor externo e não precisa operar nem conhecer UMS. A escolha do operador não altera a separação entre UMS interna e MWN na fronteira.

**Disponibilização/venda:** o usuário autoriza disponibilizar MWN. O Mercado registra a quantidade como disponível ou vinculada a uma ordem. Enquanto a ordem não for executada e liquidada, ela permanece pendente; não deve ser apresentada como moeda fiduciária recebida. Após confirmação da execução e liquidação externa, o Mercado atualiza o estado da operação e o saldo fiduciário correspondente, conforme o arranjo de custódia e liquidação adotado.

**Compra/recomposição:** quando uma conta precisa recompor UMS para manter suas operações internas, o Mercado pode, se autorizado e dentro dos limites do usuário, usar saldo fiduciário disponível para solicitar a compra de MWN no provedor externo. Depois de confirmar a compra e o recebimento de MWN, o módulo converte o montante segundo as regras vigentes e credita UMS na conta interna do usuário. O serviço interno continua liquidado em UMS.

### 13.3 Estados e controles necessários

A implementação deve distinguir pelo menos: (a) MWN disponibilizada; (b) ordem aberta; (c) execução confirmada; (d) liquidação fiduciária confirmada; (e) MWN comprada/recebida; e (f) UMS convertida e creditada. Cada transição deve manter referência idempotente à ordem/operação externa para evitar crédito ou conversão duplicados, permitir reconciliação de estados e tratar execução parcial, cancelamento, falha e atraso do provedor.

O parceiro não recebe autoridade para creditar UMS. Somente o módulo de fronteira, após validar a operação externa e aplicar os limites/autorização do usuário, pode solicitar a conversão interna. A custódia de MWN, a titularidade dos saldos fiduciários, o tratamento de taxas, execução parcial, falhas e reconciliação entre exchanges permanecem requisitos a especificar.

### 13.4 Estado da evidência

O responsável pelo projeto esclareceu que essa é a lógica pretendida para o Mercado e considera possível que o ciclo já esteja operacional no simulador. A árvore e a documentação técnica do repositório examinadas nesta análise não expõem código do simulador nem uma implementação verificável desse fluxo. Portanto, o desenho acima é **clarificação arquitetural fornecida pelo responsável**; a existência e o comportamento do fluxo no simulador permanecem **não confirmados** até inspeção do código executável ou demonstração reproduzível.



## 14. PoUW ampliada: contribuições mensuráveis e emissão Genesis de UMS — 2026-11-01

**Origem:** esclarecimento do responsável pelo projeto nesta sessão. Esta seção registra a definição conceitual pretendida; não constitui especificação técnica final, decisão tributária, nem comprovação de implementação.

### 14.1 Princípio geral

Na MeshWave, **Proof of Useful Work (PoUW) não se limita a trabalho computacional**. PoUW é o reconhecimento de toda contribuição mensurável que produza utilidade efetiva para o ecossistema, conforme critérios de elegibilidade, mensuração e validação que serão definidos pelo protocolo e pela governança.

A contribuição pode consistir, entre outras possibilidades, em:
- processamento computacional (CPU/GPU) para tarefas legítimas da rede;
- armazenamento, disponibilidade e preservação de dados;
- banda, roteamento e compartilhamento de conectividade;
- infraestrutura, equipamentos ou capacidade operacional disponibilizados;
- desenvolvimento de software, protocolos, documentação ou componentes úteis;
- serviços técnicos, operacionais, científicos, institucionais ou de integração;
- contribuição financeira destinada ao desenvolvimento e à expansão do ecossistema;
- outras contribuições que demonstrem utilidade mensurável para a MeshWave.

**Esta enumeração é exemplificativa e não exaustiva.** A natureza financeira, por si só, não torna uma contribuição automaticamente elegível: sua finalidade, registro, mensuração e reconhecimento devem obedecer às regras aplicáveis. Da mesma forma, a simples execução, despesa ou transferência de recursos não constitui PoUW sem reconhecimento de utilidade.

### 14.2 Reconhecimento e remuneração em UMS

Quando uma contribuição for reconhecida como PoUW segundo as regras do sistema, sua remuneração/recompensa é contabilizada em UMS, de acordo com a métrica e a escala definidas para aquela modalidade. A UMS continua sendo a unidade interna comum de reconhecimento de contribuição útil; a modalidade de contribuição explica a origem do reconhecimento, não cria necessariamente uma espécie distinta de UMS.

As categorias, evidências exigidas, métodos de mensuração, limites, fatores de remuneração, prevenção de duplicidade, validação e procedimentos de contestação serão definidos oportunamente pela governança de forma **clara, objetiva e verificável**. Até essa definição, os exemplos desta seção não devem ser tratados como uma lista normativa fechada nem como regras já implementadas.

### 14.3 Contribuições financeiras para o desenvolvimento

Uma contribuição financeira voluntária destinada ao desenvolvimento do ecossistema pode, conceitualmente, ser reconhecida como uma modalidade de PoUW: o MeshWalker fornece um recurso útil ao desenvolvimento da rede e, após o reconhecimento protocolar dessa contribuição, recebe UMS como recompensa.

O enquadramento conceitual separa a contribuição recebida pela MeshWave da UMS concedida pelo protocolo e da eventual conversão posterior UMS → MWN. Ele não determina, por si só, a classificação jurídica ou tributária da contribuição, nem antecipa a resposta da consulta apresentada à Receita Federal. A operação efetiva, os direitos atribuídos e as regras de conversão precisam permanecer consistentes com os documentos jurídicos e operacionais aplicáveis.

### 14.4 Critério da emissão Genesis

A emissão Genesis de UMS é conceitualmente fundamentada no mesmo princípio: reconhecer contribuições úteis que viabilizaram a formação inicial e o desenvolvimento do ecossistema MeshWave. Portanto, a Genesis não é apresentada como emissão arbitrária ou desvinculada de PoUW, mas como reconhecimento inicial de contribuições mensuráveis e úteis já realizadas para constituir a rede.

A definição do inventário de contribuições reconhecidas na Genesis, sua mensuração, atribuição, documentação e eventuais limites deve ser especificada e registrada pela governança. Esta clarificação registra o critério conceitual indicado pelo responsável; não confirma que a emissão Genesis tenha sido tecnicamente executada, nem fecha sua distribuição ou cálculo.

### 14.5 Relação com os princípios anteriores e estado de definição

Esta ampliação refina a expressão “trabalho útil” usada nas seções anteriores para abranger contribuições úteis de natureza computacional, material, técnica, operacional, institucional ou financeira. Os princípios de integridade permanecem: utilidade real, mensuração, evidência, reconhecimento, atribuição única e prevenção de demanda ou contribuição artificial.

O princípio geral está estabelecido conceitualmente pelo responsável do projeto. As categorias formais e seus critérios objetivos permanecem sob definição futura da governança. Não se deve inferir elegibilidade automática, taxa fixa de UMS, equivalência monetária ou tratamento tributário a partir dos exemplos.


## 15. Governança do mercado próprio e prioridade dos Meshwalkers — 2026-11-01

O responsável definiu que a plataforma MeshWave poderá coexistir como canal de aquisição primária, carteira, mercado próprio de compra/venda (quando implementado) e integração a exchanges externas. A integração externa não deverá monopolizar os canais de aquisição ou negociação próprios.

Foi estabelecido o princípio de que **ordens de usuários (Meshwalkers) têm prioridade sobre ordens próprias da MeshWave**. A organização não poderá priorizar a venda de reservas próprias nem suas ordens de compra enquanto existirem ordens de usuários compatíveis e executáveis que devam ser atendidas primeiro segundo as regras publicadas. O princípio inclui operações associadas a Genesis, tesouraria e reservas sob controle direto ou indireto da MeshWave.

A regra deverá residir no mecanismo de correspondência de ordens (*matching engine*) e produzir registros auditáveis; não basta uma indicação na interface ou uma política manual. O regulamento deverá definir o tratamento de preço/tempo, compatibilidade, execução parcial, cancelamento, liquidação, taxas, ordens próprias, contas relacionadas e falhas.

Documentos específicos:
- [Governança do Mercado MWN — Prioridade dos Meshwalkers](governanca-mercado-mwn-prioridade-meshwalkers.md)
- [Documento-base preliminar para investidores](documento-base-investidores-mwn.md)
- [Checkpoint documental de 2026-11-01](../sessoes/2026-11-01_governanca-e-mercado-mwn.md)

**Limite de evidência:** este registro formaliza a regra pretendida; não afirma que o matching engine, mercado secundário, compra/venda entre usuários ou controles de prioridade já estejam implementados. Aquisições primárias da MeshWave devem permanecer separadas de volume secundário entre participantes. A implementação e a operação requerem especificação e avaliação jurídica/regulatória aplicável.


## 16. Consulta tributária UMS → MWN — 2025-10-14

A consulta apresentada à Receita Federal do Brasil (RFB), no processo e-Processo nº 10265.426240/2025-40, submete a tese de que a conversão UMS → MWN representa a realização da receita da atividade produtiva, enquanto eventual ganho ou perda de capital seria apurado em alienação posterior do MWN. A fundamentação apresentada inclui analogia com programas de fidelidade/milhagem e distinção entre crédito de utilidade e ativo com valor de mercado.

**Estado:** consulta protocolada em 14/10/2025; não há, no registro documental atual, resposta formal positiva ou negativa da RFB. A tese deve ser descrita como posição submetida pela consulente, não como entendimento oficial confirmado.

A consulta é referência para compreender a separação entre economia interna e externa, mas seu texto original descreve principalmente a geração de UMS associada a recursos da rede. A ampliação conceitual posterior de PoUW para contribuições financeiras úteis ao ecossistema permanece registrada na seção 14 e não deve ser apresentada como objeto especificamente validado por resposta da RFB.

Ver [Consulta à Receita Federal: UMS, MWN e realização econômica](consulta-rfb-ums-mwn-natureza-tributaria.md), que documenta a tese, a analogia, a situação processual e os limites de interpretação.


## 16. Consulta tributária UMS → MWN — 2025-10-14

A consulta apresentada à Receita Federal do Brasil (RFB), no processo e-Processo nº 10265.426240/2025-40, submete a tese de que a conversão UMS → MWN representa a realização da receita da atividade produtiva, enquanto eventual ganho ou perda de capital seria apurado em alienação posterior do MWN. A fundamentação apresentada inclui analogia com programas de fidelidade/milhagem e distinção entre crédito de utilidade e ativo com valor de mercado.

**Estado:** consulta protocolada em 14/10/2025; não há, no registro documental atual, resposta formal positiva ou negativa da RFB. A tese deve ser descrita como posição submetida pela consulente, não como entendimento oficial confirmado.

A consulta é referência para compreender a separação entre economia interna e externa, mas seu texto original descreve principalmente a geração de UMS associada a recursos da rede. A ampliação conceitual posterior de PoUW para contribuições financeiras úteis ao ecossistema permanece registrada na seção 14 e não deve ser apresentada como objeto especificamente validado por resposta da RFB.

Ver [Consulta à Receita Federal: UMS, MWN e realização econômica](consulta-rfb-ums-mwn-natureza-tributaria.md), que documenta a tese, a analogia, a situação processual e os limites de interpretação.

## 9. Unidade econômica: MeshWalker e carteira unificada por DID

A unidade de contabilização econômica é o MeshWalker identificado por um DID único, e não cada equipamento agregado. Um DID pode reunir vários nós, com produção e consumo de UMS consolidados em uma carteira lógica unificada. Um nó superavitário pode compensar contabilmente o consumo de outro nó do mesmo titular sem que ocorra transferência entre carteiras.

A contabilização deve preservar a origem de cada evento por nó para auditoria, mas não deve exigir carteiras ou gestão de saldo separadas por equipamento. A carteira permanece vinculada ao DID.

A regra de segregação permanece: UMS não pode ser transferida diretamente entre carteiras comuns de MeshWalkers. Movimentações permitidas envolvendo UMS devem passar por carteiras institucionais/administrativas do sistema explicitamente autorizadas; estornos e correções seguem fluxo administrativo auditável. A agregação de nós no mesmo DID é consolidação contábil, não transferência entre usuários.

O exemplo, os requisitos derivados e os limites entre princípio e implementação estão no documento específico [Economia centrada no MeshWalker e carteira unificada por DID](economia-centrada-no-meshwalker-carteira-unificada.md).


## 17. PoUW aplicada à aferição opcional de serviços — 2026-11-08

O responsável acrescentou a possibilidade de PoUW abranger um módulo de aferição de serviços contínuos ou amostrais. A aferição pode medir disponibilidade, qualidade e cumprimento de compromissos contratados; pode ser oferecida pela MeshWave ou por terceiros homologados, com protocolos abertos e verificáveis.

A contratação da aferição individual é opcional. Sem adesão, o cliente aceita tacitamente a prestação conforme os termos contratados e não terá redução dos valores contratados por falhas individualmente aferidas. A MeshWave mantém monitoramento sistêmico, mas a telemetria específica do usuário sem adesão não deve ser persistida de forma identificável e não pode ser recuperada posteriormente. Com adesão, a medição individual e eventuais ajustes seguem os critérios previamente acordados.

A aferição pode ser atividade útil elegível a reconhecimento por PoUW e remuneração em UMS, mas somente conforme critérios formais futuros. Protocolos, métricas, regras contratuais, comissão permanente com representantes das empresas, homologação, contestação e salvaguardas contra reidentificação permanecem propostas a especificar. A existência do conceito não confirma implementação.

Documento de referência: [Módulo de Aferição de Serviços, Qualidade e Privacidade por Adesão](afericao-servicos-qualidade-e-privacidade.md).


## 18. Cooperativa de capacidade computacional e natureza interna da UMS — 2026-11-27

O detalhamento da contribuição cooperativa de agentes/capacidade e a clarificação consolidada sobre a natureza, restrições e conversão da UMS estão no documento canônico [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](cooperativa-capacidade-computacional-agentes-ums.md#5-natureza-e-limites-da-ums-no-modelo-cooperativo).

Esta seção é apenas uma referência temática; não replica as definições do DOM-24. O histórico anterior deste DOM permanece preservado.


## 19. Referência comparativa: VeloxCoin (VLX) e possíveis aplicações à UMS — 2026-12-02

**Classificação:** análise comparativa externa e recomendações para avaliação; não constitui adoção do modelo VLX, decisão de emissão, especificação final da UMS ou comprovação de implementação.

**Fonte examinada:** [Whitepaper oficial VeloxCoin (VLX)](https://veloxgroup.app/veloxcoin/whitepaper/), versão 1.2, publicada em 2026-11-29. O site publica o SHA-256 do PDF: `34684ab202ff548fdb183d60ffd3a82c22e48f6b92619eb6dd3c4d9506f28b1e`. A análise considera as declarações do whitepaper; não realizou auditoria independente dos contratos, das carteiras ou das operações on-chain.

### 19.1 Síntese do modelo VeloxCoin

O whitepaper descreve a VLX como token de utilidade comum aos produtos Velox Group, com oferta fixa de 1.000.000.000 unidades, padrão ERC-20 na Polygon PoS, 18 casas decimais e contrato sem função de emissão adicional, administrador, pausa, congelamento ou atualização por proxy. O documento também descreve queima voluntária pelo titular, autorização por assinatura EIP-2612 e um contrato separado, VeloxLock, para bloqueios com liberação programada ao beneficiário.

A distribuição declarada divide a oferta em sete destinações: rodada privada 1 (6,8%), rodadas futuras (23,2%), liquidez (10%), uso no ecossistema (15%), fundador/equipe (15%), parcerias/marketing (10%) e reserva da empresa (20%). Cada fatia possui endereço publicado na Polygon. A VeloxWallet é descrita como não custodial.

A utilidade projetada é transversal: pagamentos, transferências, corridas/serviços, assinaturas e créditos de IA. O whitepaper anuncia desconto de 15% para pagamentos em VLX. A integração dos produtos ocorre por fases; portanto, a lista de utilidades não deve ser interpretada como prova de que todos os aplicativos já aceitam VLX em produção. O próprio documento declara que os contratos ainda não passaram por auditoria externa e reconhece riscos de concentração, dependência da Polygon e imutabilidade sem possibilidade de correção do contrato.

### 19.2 Paralelos e diferenças estruturais

| Dimensão | VeloxCoin (conforme whitepaper) | MeshWave / UMS |
|---|---|---|
| Unidade comum | Um token de utilidade para os aplicativos do grupo | Uma unidade interna comum de contabilização e pagamento dos produtos e serviços da MeshWave |
| Origem do saldo | Oferta fixa pré-criada e distribuída por destinações | Reconhecimento de contribuições úteis comprovadas por PoUW; Genesis também vinculada a contribuições úteis iniciais |
| Natureza | Token ERC-20 transferível na Polygon | Unidade interna; não é, por si só, ativo cripto livremente transferível ou negociável |
| Circulação interna | A VLX é o próprio meio de pagamento/transferência | Produtos e serviços internos são cotados e pagos em UMS; movimentação direta entre carteiras comuns de participantes é vedada |
| Fronteira externa | O token opera diretamente na rede Polygon e pode ser negociado onde houver mercado | MWN é o ativo cripto de fronteira; MWX é o gateway exclusivo MeshWave para a passagem UMS↔MWN |
| Emissão | Oferta fixa de 1 bilhão, sem mint futuro | UMS reconhecida conforme PoUW elegível e regras de Genesis; não importar oferta fixa ou alocação de token como se fosse regra da UMS |
| Governança | Contrato descrito como imutável e sem administrador; decisões dos aplicativos permanecem com a empresa | Regras de reconhecimento, mensuração, contestação e governança de PoUW/UMS ainda exigem especificação verificável |
| Incentivo comercial | Desconto de 15% para pagamentos em VLX | Não há necessidade de duplicar preço ou criar desconto por moeda: a UMS é a unidade obrigatória de cotação e pagamento interno |
| Bloqueios | VeloxLock bloqueia VLX até datas fixadas | Mecanismo potencialmente reutilizável para MWN, vesting e incentivos; não transforma UMS interna em token bloqueado |
| Carteira | Carteira não custodial descrita pela Velox | Carteira MeshWalker deve consolidar a economia de todos os nós associados ao DID, preservando rastreabilidade por nó |

### 19.3 Componentes que podem ser aproveitados

1. **Unidade de conta comum entre produtos:** aproveitar o princípio de uma unidade econômica compartilhada por todo o ecossistema. Na MeshWave isso já é mais estrito: todo produto ou serviço interno, inclusive de parceiros externos integrados, deve ser denominado e pago exclusivamente em UMS.
2. **Carteira e experiência unificadas:** aproveitar a experiência de um saldo comum e de pagamentos simples. A implementação MeshWave deve respeitar a carteira lógica do MeshWalker/DID, consolidando nós do mesmo titular sem criar carteiras econômicas independentes por equipamento.
3. **Transparência verificável:** publicar endereços, regras, eventos, alocações e trilhas de auditoria para os ativos e contratos que efetivamente existirem. Aplicar versionamento documental, data e hash criptográfico às versões de whitepapers e especificações.
4. **Bloqueios programáveis:** avaliar um contrato de lock independente para MWN, alocações de parceiros, vesting e incentivos com cronograma público. O desenho deve prever recuperação de acesso, beneficiário, falha operacional e auditoria antes de qualquer implantação.
5. **Separação entre contrato e produto:** separar as regras técnicas do ativo de fronteira das regras comerciais dos aplicativos. Na MeshWave, isso também exige separar o ledger interno UMS, o ativo MWN e o gateway MWX.
6. **Autorizações por assinatura:** avaliar padrões como EIP-2612 para operações compatíveis com tokens EVM, especialmente MWN, caso a rede e a carteira escolhidas suportem o padrão. Não é requisito para a contabilização interna de UMS.
7. **Roteiro faseado e comunicação de riscos:** aproveitar a estrutura de fases, os riscos explícitos, a indicação do que está implementado versus planejado e a publicação de versões verificáveis.

### 19.4 Componentes que não devem ser copiados para a UMS

- **Oferta fixa pré-mintada:** incompatível com o conceito de UMS reconhecida por contribuições úteis PoUW. A Genesis deve reconhecer contribuições úteis iniciais; não deve ser confundida com uma distribuição arbitrária de token.
- **Contrato ERC-20 público para a própria UMS:** não é a arquitetura conceitual vigente. A UMS é unidade interna de contabilização; o ativo transferível/negociável de fronteira é MWN.
- **Transferência direta entre participantes:** não deve ser importada da VLX. A UMS não é vendida nem transferida diretamente entre participantes.
- **Conversão direta VLX→UMS ou de qualquer outro token→UMS:** proibida pela arquitetura vigente. A entrada externa deve seguir ativo externo → MWN → UMS, processada pelo gateway exclusivo MWX; a saída segue UMS → MWN. Nenhum token de terceiro recebe conversão direta para UMS.
- **Desconto de 15% como mecanismo de adoção:** não é necessário quando todos os preços internos já são denominados em UMS. A política de preço não deve criar duas tabelas ou sugerir equivalência monetária externa garantida.
- **Ausência absoluta de governança para o ledger UMS:** não copiar a imutabilidade como dogma. As regras de PoUW, mensuração, contestação e integridade precisam de governança auditável; eventual imutabilidade de contratos MWN é decisão separada.
- **Distribuição percentual da VLX:** não importar percentuais ou categorias de alocação da Velox. Qualquer reserva, vesting ou distribuição MeshWave deve decorrer de necessidades e regras próprias, sem confundir UMS reconhecida por PoUW com token de captação.

### 19.5 Arquitetura de referência recomendada para avaliação

A comparação sugere manter três componentes distintos:

- **Ledger UMS interno:** registro contábil auditável por MeshWalker/DID, com eventos de crédito por PoUW validado, débitos por consumo de serviços, ajustes autorizados, reservas e trilha de proveniência. A UMS permanece unidade de conta e liquidação interna, não token livremente transferível.
- **Ativo MWN:** ativo cripto de fronteira, sujeito à especificação própria de emissão, oferta, custódia, transferência, liquidez, contratos, segurança e governança. Recursos como contrato ERC-20, lock, autorização por assinatura e endereços públicos podem ser avaliados aqui, sem presumir adoção da Polygon ou de qualquer padrão específico.
- **Gateway MWX:** plataforma permanente de negócios vinculada à MeshWave, responsável exclusivamente pela ponte entre a economia interna e o ativo de fronteira. Entrada: ativo externo → MWN → UMS. Saída: UMS → MWN. O gateway valida operações, autorizações, liquidação, limites e reconciliação. Não deve ser confundido com um token adicional nem com uma exchange genérica.

A implementação do ledger pode ser inicialmente centralizada/operacional, desde que mantenha livro-razão consistente, eventos idempotentes, segregação de permissões, reconciliação e possibilidade de auditoria. O uso de blockchain para MWN ou para ancorar provas/hashes não exige que cada lançamento interno de UMS seja uma transação on-chain. Esta é uma recomendação arquitetural a avaliar, não uma decisão de implementação já aprovada.

### 19.6 Oportunidade de integração com a Velox Group

A Velox pode ser avaliada como participante/provedora de serviços do ecossistema MeshWave. Produtos, assinaturas, créditos de IA ou serviços que venham a ser integrados seriam ofertados e pagos em UMS, sob os contratos e regras aplicáveis. A Velox poderia receber UMS como receita interna e, se desejar realizar valor fora da rede, utilizar o fluxo institucional MWX → MWN, sujeito a autorização, liquidação e condições vigentes.

A VLX não deve ser convertida diretamente em UMS. Uma eventual integração de VLX como ativo externo aceito pelo gateway exigiria análise própria de suporte, liquidez, risco, compliance e liquidação; não decorre automaticamente desta comparação nem altera a rota obrigatória via MWN.

A experiência da Velox em carteira, contratos, locks, pagamentos e integração de aplicativos pode ser explorada como colaboração técnica. Isso não significa adotar a VLX como moeda da MeshWave, compartilhar governança ou fundir os dois ecossistemas.

### 19.7 Lacunas para uma especificação própria da UMS

Antes de implementação, ainda será necessário definir e validar: (a) esquema e invariantes do ledger UMS; (b) catálogo de categorias PoUW, evidências e critérios de utilidade; (c) mensuração e escala de remuneração por categoria; (d) Genesis e inventário de contribuições reconhecidas; (e) prevenção de fraude, duplicidade e demanda artificial; (f) regras de reservas, débitos, ajustes e contestação; (g) contrato, oferta, custódia e liquidez de MWN; (h) responsabilidades, estados, autorizações e reconciliação do gateway MWX; (i) integração com carteiras e provedores externos; e (j) avaliação jurídica/tributária das operações concretas.

**Conclusão:** VeloxCoin é uma referência útil de tokenização, transparência, carteira, locks e integração de pagamentos. A UMS deve preservar sua natureza distinta: unidade interna originada de contribuições úteis reconhecidas, usada para precificar e liquidar serviços dentro da MeshWave. O que pode ser reaproveitado é principalmente a infraestrutura e a disciplina de transparência — não o modelo de emissão, circulação ou oferta fixa da VLX.
