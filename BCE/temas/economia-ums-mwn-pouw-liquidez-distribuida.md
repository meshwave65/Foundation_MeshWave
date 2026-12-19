# Modelo econômico da MeshWave: PoUW, UMS, MWN e liquidez distribuída

**Tipo de documento:** registro conceitual e arquitetural  
**Data de elaboração:** 2026-10-25  
**Última atualização:** 2026-12-18  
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

Na MeshWave, a conversão UMS→MWN é protocolar e seu processo inverso recebe o nome próprio de reconversão: MWN pode ser reconvertido em UMS. A reconversão não é uma impossibilidade física nem requer que se trate o ativo como energia física consumida. Ela depende das regras contábeis e econômicas do sistema.

Por isso, a analogia representa o fluxo, o estoque e a gestão de potencial — não uma equivalência física entre UMS e MWN.

### 4.2 A “chuva” de PoUW

A geração de PoUW é a fonte contínua potencial de novas UMS: quando a rede recebe trabalho útil comprovado, o protocolo deve atribuir a remuneração correspondente.

A chuva pode variar em intensidade. A emissão de UMS depende de trabalho útil efetivamente realizado, não de uma promessa de fluxo invariável. O volume de PoUW e a quantidade de UMS geradas dependem da atividade real da rede e das regras de mensuração e remuneração.

### 4.3 Consequência estrutural

A MeshWave não precisa manter todo o potencial econômico contabilizado em UMS permanentemente materializado em MWN. A conversão pode ocorrer conforme a demanda por transferências e a disponibilidade elegível.

Assim, o tamanho do saldo interno em UMS pode ser diferente do estoque de MWN em circulação.

## 5. Separação entre UMS interna e circulação externa por MWN

A regra arquitetural vigente é mais restritiva do que a formulação inicial desta seção: UMS é pessoal, vinculada à carteira individual do Meshwalker e não circula entre carteiras de participantes. A UMS permanece integralmente no ambiente interno da MeshWave; para atravessar a fronteira externa, precisa ser convertida em MWN pelo Gateway Gateway. O ativo que circula fora do ecossistema é MWN, nunca UMS.

O fluxo e os limites completos estão registrados na seção [19 — Isolamento operacional das UMS e pacote MWN](#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).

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
- **Reconversão MWN → UMS:** retira MWN da função circulante daquele participante e devolve o valor correspondente à contabilização interna, segundo as regras do protocolo.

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
4. **UMS é contabilização e utilidade interna:** representa valor reconhecido e utilizável dentro da economia da rede, vinculado à carteira individual do Meshwalker.
5. **MWN é o ativo digital externo e transferível:** não é sinônimo de UMS nem da economia interna.
6. **Isolamento da UMS:** UMS não circula entre carteiras de MeshWalkers e não atravessa a fronteira da MeshWave como UMS.
7. **Conversão de fronteira:** a passagem de capacidade entre titulares exige conversão UMS→MWN no Gateway Gateway e transferência externa do MWN.
8. **Reconversão no destino:** eventual reconversão MWN→UMS depende das funcionalidades e regras efetivamente disponíveis; não se presume uma capacidade não confirmada.
9. **Gateway é gateway, não mercado interno:** não oferece livro de ofertas, matching, negociação entre participantes ou liquidação financeira de acordos privados.
10. **Materialização sob demanda:** UMS elegíveis podem permanecer no ambiente interno até que exista necessidade autorizada de conversão.
11. **Gestão individual de UMS:** o participante pode optar por gestão manual ou automática, conforme as funcionalidades oferecidas.
12. **Reserva pessoal antes do excedente:** em modo automatizado, somente UMS elegíveis após reservas e obrigações podem ser consideradas para conversão.
13. **Prevenção de demanda artificial:** a remuneração depende de utilidade efetiva e demanda legítima, não do volume bruto de atividade.
14. **Liquidez e cotação externas são dimensões próprias do MWN:** não decorrem automaticamente do saldo interno em UMS.
15. **Equilíbrio não garantido:** mecanismos de feedback podem moderar escassez ou excesso, mas não garantem preço estável nem valorização.
16. **Cotação externa não é garantia fiduciária:** preço de mercado e conversão interna são dimensões distintas.
17. **Validação de consenso é trabalho elegível à PoUW:** a avaliação e o voto sobre operações e blocos podem constituir uma categoria própria de trabalho útil, desde que a participação seja registrada conforme o protocolo.
18. **O voto comprova a participação:** um voto autenticado, vinculado à operação designada e registrado dentro do prazo é a evidência operacional da execução da tarefa de validação.
19. **Ausência de voto não gera UMS pela tarefa:** se o validador não registrar resposta dentro do prazo, não recebe a recompensa de validação daquela requisição.
20. **A recompensa não depende de concordar com a maioria:** votos válidos pela aprovação ou rejeição podem ser remuneráveis.
21. **Credibilidade dinâmica dos validadores:** respostas válidas e consistentes preservam ou recuperam credibilidade; ausências recorrentes podem reduzir prioridade e elegibilidade.
22. **Crédito único e atribuição verificável:** votos devem ser autenticados, vinculados à tarefa e contabilizados de forma idempotente.
23. **Consenso não basta para provar utilidade econômica da operação:** o protocolo deve distinguir validade formal da transação e elegibilidade econômica do trabalho que ela representa.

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

## 13. Formulação histórica do módulo Mercado como exchange de fronteira — 2026-10-27 (SUPERADA EM 2026-12-06)

**Estado histórico:** a formulação abaixo preserva a concepção discutida em 2026-10-27. Ela foi superada pela definição posterior do Gateway Gateway como fronteira técnica de conversão e transferência, sem mercado interno, livro de ofertas, matching, negociação ou liquidação financeira. Para a arquitetura vigente, prevalece a seção [19 — Isolamento operacional das UMS e pacote MWN](#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06). O texto histórico é mantido para rastreabilidade, não como descrição atual do produto.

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


## 19. Isolamento operacional das UMS e pacote MWN — 2026-12-06

**Classificação:** decisão conceitual/arquitetural expressa pelo responsável. A descrição registra o comportamento e os limites pretendidos do modelo; não constitui, por si só, auditoria independente do código de produção.

### 19.1 UMS permanece dentro do ecossistema

A UMS é uma unidade de utilidade e contabilização interna, pessoal e vinculada à carteira individual de cada Meshwalker. O titular utiliza suas UMS dentro do próprio ambiente MeshWave. Não existe mecanismo de transferência direta de UMS entre carteiras de diferentes participantes.

A UMS não sai do ecossistema como UMS. Fora da fronteira MeshWave, não circula nem é apresentada como UMS. O que pode atravessar a fronteira é o ativo MWN, após a conversão realizada no Gateway Gateway.

A distinção é entre **uso/contabilização interna** e **circulação externa de ativo digital**. A utilização de UMS pelo próprio titular dentro da rede não representa circulação entre titulares.

### 19.2 O pacote MWN

A imagem conceitual adotada é a de um pacote: a UMS não é transportada diretamente para fora de seu ambiente. Quando há necessidade de levar capacidade ou valor contabilizado a outro titular, o montante autorizado é convertido em MWN no Gateway Gateway. O pacote que atravessa a fronteira é MWN; a UMS permanece no ambiente interno, sem aparecer do lado externo.

> **A UMS não atravessa a fronteira da MeshWave. Ela só pode chegar a outro titular depois de ser convertida e embalada em MWN. O que circula externamente é o pacote MWN, nunca a UMS.**

### 19.3 Fluxo entre titulares

1. O Meshwalker de origem mantém UMS em sua carteira individual.
2. Quando pretende transferir capacidade/valor a outro titular, a operação passa pelo Gateway Gateway.
3. O Gateway converte a quantidade autorizada de UMS em MWN, segundo as regras aplicáveis.
4. O MWN é transferido no ambiente externo para a carteira de destino.
5. O destinatário recebe MWN. A eventual reconversão MWN→UMS, para utilização no ambiente interno de destino, depende de funcionalidade efetivamente disponível e das regras vigentes; não se afirma aqui que toda transferência permita reconversão automática ou obrigatória.

Não há transferência direta de UMS entre as carteiras individuais. A passagem de valor entre titulares ocorre pelo ativo externo MWN, e não por circulação interna de UMS.

### 19.4 Natureza do Gateway Gateway

O Gateway é a porta/corredor de passagem entre o ambiente interno da MeshWave e o ambiente externo. Sua função, neste modelo, é executar a conversão autorizada e a interface técnica necessária à entrada/saída do ativo MWN.

O Gateway **não é um mercado interno ou marketplace entre MeshWalkers**. O modelo descrito não inclui livro de ofertas, registro de intenções de compra e venda, matching de contrapartes, negociação de preços entre usuários ou mecanismo de liquidação financeira de acordos privados.

Se dois MeshWalkers desejarem realizar uma transação privada envolvendo MWN, negociam e acertam eventual contraprestação fora do ecossistema e por meios próprios. O Gateway não participa da negociação, não define o preço privado, não conhece necessariamente a causa da transferência e não executa a liquidação financeira do acordo. O sistema realiza a transferência técnica do ativo conforme as funcionalidades disponíveis.

### 19.5 Analogia dos quartos e do corredor

Cada carteira individual pode ser comparada a um quarto de hotel. As UMS são recursos de utilidade que permanecem no quarto e podem ser utilizados por seu titular. Não há passagem direta de UMS de um quarto para outro.

O Gateway Gateway é o corredor de circulação. Para levar capacidade de um titular a outro, ela é convertida e acondicionada em um pacote MWN, que atravessa o corredor e chega à carteira de destino. A UMS não sai do quarto nem circula pelo corredor como UMS.

A analogia descreve a separação lógica entre os ambientes e os ativos; não substitui a especificação técnica de custódia, conversão, emissão, queima ou reconversão.

### 19.6 Estado e limites da definição

- **Definido conceitualmente:** UMS pessoal e vinculada à carteira; ausência de transferência direta entre carteiras de participantes; UMS não sai nem circula externamente como UMS; conversão em MWN pelo Gateway Gateway; MWN é o ativo que atravessa a fronteira.
- **Definido pelo responsável para o Gateway:** gateway de conversão/transferência, sem livro de ofertas, matching, marketplace interno ou liquidação financeira de negociações privadas.
- **Condicionado às funcionalidades vigentes:** reconversão de MWN em UMS na carteira de destino; não presumir disponibilidade, automatismo ou equivalência sem confirmação técnica.
- **Não verificado nesta atualização:** auditoria de código, contratos de custódia, mecanismo de emissão/queima, taxas, limites, controles de autorização e demonstração ponta a ponta do fluxo em produção.
- **Referência relacionada:** [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](cooperativa-capacidade-computacional-agentes-ums.md), que mantém somente o contexto cooperativo e remete a esta seção para a definição canônica da fronteira UMS/MWN.



### 19.7 Convenção terminológica: conversão e reconversão

Para manter a precisão conceitual e evitar ambiguidades, os termos são usados de forma direcional e assimétrica:

- **Conversão:** exclusivamente o processo UMS → MWN, pelo qual a unidade interna é transformada no ativo digital que pode atravessar a fronteira do ecossistema.
- **Reconversão:** exclusivamente o processo inverso MWN → UMS, pelo qual o ativo recebido no ambiente interno retorna à representação de utilidade/contabilização em UMS, conforme as regras do protocolo.

Não usar “conversão de MWN em UMS”. A expressão correta é “reconversão de MWN em UMS”. Da mesma forma, evitar “conversão inversa” ou “conversão de retorno” quando o termo preciso “reconversão” estiver disponível.

A analogia do ouro esclarece a intenção conceitual: ao derreter um anel, não se cria ouro; altera-se sua forma/apresentação. A partir do ouro, pode-se produzir um anel ou outro objeto. De modo análogo, a reconversão não deve ser descrita como nova criação de UMS, mas como retorno à representação interna correspondente, segundo as regras contábeis e econômicas do protocolo. A analogia é explicativa e não presume, por si só, identidade material, equivalência automática ou mecanismo técnico específico de emissão/queima.


## 20. Referência econômica dinâmica UMS/MWN e estoque soberano — 2026-12-06

**Classificação:** definição conceitual informada expressamente pelo responsável. Não constitui auditoria de mercado, especificação de formação de preço nem comprovação de mecanismo de estabilização implementado.

### 20.1 Natureza econômica da UMS

A UMS não possui valor fiduciário próprio e independente. É uma unidade interna de contabilização de serviços, recursos e contribuições do ecossistema. Seu valor econômico é referencial e incidental em relação à MWN, segundo a relação econômica vigente entre os dois ativos.

Os serviços internos são precificados em UMS. Por exemplo, se a manutenção de 1 TB de armazenamento custa determinada quantidade de UMS, essa quantidade contábil pode permanecer estável ao longo do tempo, ainda que a equivalência externa em moeda fiduciária se altere.

Portanto, a estabilidade dos preços internos em UMS não significa garantia de estabilidade do preço externo da MWN nem atribuição de valor fiduciário autônomo à UMS.

### 20.2 Paridade operacional e alterações permitidas

A paridade operacional inicial indicada pelo responsável é de **1.000 UMS = 1 MWN**. Essa relação não é imutável e poderá ser revista após a conclusão da auditoria final, inclusive para incorporar correções e ajustes necessários.

A MeshWave não deverá alterar discricionariamente o valor referencial da UMS. As únicas hipóteses indicadas para atualização são:

1. conclusão da auditoria final prevista, cujo resultado estabeleça novo valor auditado para a UMS e/ou nova relação de paridade;
2. listagem da MWN em mercado, quando a referência econômica passará a observar a relação efetiva de mercado entre MWN e UMS.

Os ajustes de paridade decorrentes da auditoria deverão ser aplicados sem prejuízo dos direitos já constituídos pelos Meshwalkers. A forma técnica de preservar esses direitos deverá ser especificada antes da execução dos ajustes.

### 20.3 Prevalência da referência de mercado

Após a listagem da MWN, a referência de mercado prevalecerá em caso de conflito entre fontes de cotação, estimativas internas, referências históricas ou valores auditados anteriores, desde que se trate de mercado efetivo e observável e que a metodologia de apuração seja verificável.

A referência da UMS deriva da relação MWN/UMS vigente; não se deve atribuir à UMS uma cotação fiduciária independente nem presumir que os dois ativos sejam equivalentes.

A metodologia de seleção de mercados, tratamento de liquidez insuficiente, consolidação de preços, conversão cambial, horários de referência e eventos de interrupção ainda precisa ser especificada.

### 20.4 Estoque soberano e amortecimento econômico

A MeshWave manterá estoque soberano próprio de MWN e UMS para necessidades operacionais e para atuar como amortecedor diante de oscilações bruscas ou tentativas externas de manipulação.

Conforme as condições de mercado e as regras aplicáveis, a MeshWave poderá utilizar suas reservas para:
- disponibilizar MWN ao mercado quando houver pressão de escassez ou liquidez insuficiente;
- absorver MWN quando houver excesso de oferta ou movimentos abruptos de desvalorização;
- realizar conversões UMS→MWN e reconversões MWN→UMS em suas próprias reservas;
- recompor os estoques soberanos conforme as necessidades operacionais e as condições de mercado.

A finalidade é amortecer movimentos abruptos e proteger a continuidade operacional da economia, não fixar artificialmente preços, garantir cotação, impedir movimentos legítimos de valorização/desvalorização ou substituir a formação de mercado.

A atuação soberana deve ser transparente, rastreável e compatível com as regras de prioridade dos Meshwalkers no mercado operado pela MeshWave. O estoque soberano não confere à MeshWave prioridade de execução sobre ordens de usuários.

### 20.5 Dinâmica de mercado pretendida

O modelo considera que movimentos de preço podem gerar forças de compensação: escassez de MWN pode elevar sua cotação e estimular conversões UMS→MWN, aumentando a oferta; pressão de baixa pode motivar operações de absorção e recomposição de reservas. Essas relações descrevem a dinâmica econômica pretendida, não uma garantia de que as forças serão suficientes para estabilizar o preço em qualquer condição.

### 20.6 Estado e limites

- **Definido conceitualmente:** UMS como unidade interna sem valor fiduciário independente; preços internos expressos em UMS; valor referencial derivado da relação com MWN; paridade inicial de 1.000 UMS por MWN, sujeita à auditoria; mercado como referência prevalente após listagem; estoque soberano como amortecedor.
- **Não definido:** fórmula final de paridade pós-auditoria; metodologia de preço de mercado; mercados/fontes elegíveis; frequência de atualização; limites, gatilhos, governança e transparência das operações soberanas.
- **Não verificado:** reservas efetivamente existentes, saldos, custódia, conversibilidade, mecanismos de emissão/queima, liquidez, operações de mercado e qualquer capacidade real de estabilização.
- **Relações canônicas:** [DOM-21 — Governança do Mercado MWN e prioridade dos Meshwalkers](governanca-mercado-mwn-prioridade-meshwalkers.md); [DOM-25 — Oferta Genesis UMS, aquisição e direitos por cota](oferta-genesis-ums-aquisicao-e-direitos-por-cota.md).



## 21. Referência econômica em EUR, conversão cambial e dashboard comparativo — 2026-12-06

**Classificação:** princípio conceitual definido expressamente pelo responsável. Esta seção estabelece a base de cálculo e a representação comparativa; não afirma que o serviço cambial ou dashboard já estejam implementados.

### 21.1 Euro como referência econômica única

O euro é a unidade de referência econômica do sistema para a relação referencial MWN/UMS. A referência MWN/EUR permanece estável enquanto os parâmetros econômicos internos aplicáveis não forem formalmente alterados por hipótese prevista (por exemplo, auditoria final ou entrada efetiva da MWN em mercado, conforme §20). A variação do EUR frente a outras moedas ou ativos não altera, por si só, a relação MWN/EUR nem a relação UMS/EUR.

### 21.2 Referência histórica de constituição

Para a constituição inicial da referência em euros, adota-se a taxa PTAX de venda do Banco Central do Brasil de **26/10/2026: R$ 6,1487 por EUR**. Essa é a taxa histórica aprovada pelo responsável nesta sessão. O valor em reais é uma expressão cambial da referência em EUR, não uma segunda cotação econômica independente da UMS.

### 21.3 Conversão dinâmica para moedas nacionais

Valores apresentados em BRL ou outras moedas serão calculados a partir da referência única em EUR, utilizando taxas atualizadas de fonte cambial definida para cada moeda. Para BRL, a fonte definida é a série PTAX oficial do BACEN. A aplicação deve consumir um serviço compartilhado de cotação, evitando fontes ou taxas divergentes entre página de aquisição e carteira.

Não haverá uma cotação EUR/BRL paralela, mantida manualmente como referência econômica da UMS no Supabase. A taxa atual pode ser obtida da fonte oficial e mantida em cache técnico temporário. Ao emitir uma operação de aquisição, devem ser registrados no próprio documento/operação o valor em EUR, a taxa efetivamente aplicada, fonte e instante/data de referência, além do valor final em BRL. Esse registro é um snapshot histórico da operação, não uma segunda cotação corrente do sistema.

Se a fonte estiver indisponível, a interface deve identificar claramente a data/hora da última taxa válida; não pode apresentá-la como cotação atual.

### 21.4 Comparação com moedas e ativos externos

O cálculo subjacente de qualquer comparação externa parte do EUR/ativo, pois o euro é a base econômica do sistema. A interface poderá representar a perspectiva do patrimônio do usuário como MWN/ativo ou UMS/ativo, usando o saldo individual como escala visual. Essa representação não cria uma cotação independente de MWN ou UMS contra cada ativo.

Exemplos de perspectivas: patrimônio em MWN ou UMS expresso em USD, BRL, ouro, petróleo, índices de bolsa e outros ativos, sempre convertendo o preço externo para EUR antes de comparar com a referência interna. Um MeshWalker em Portugal não verá mudança no equivalente EUR apenas porque o EUR/BRL variou; verá mudança ao consultar a perspectiva em BRL.

### 21.5 Séries históricas e estados da referência MWN

A série histórica deve distinguir claramente: referência interna (valor de MWN/EUR registrado no sistema enquanto não houver mercado externo efetivo); preço de mercado (cotação observável após existir mercado efetivo, com fonte e metodologia identificadas); e expressões comparativas calculadas a partir do EUR. Antes de existir mercado, a referência MWN será o valor registrado no Supabase. Quando houver mercado efetivo, a referência de mercado prevalecerá conforme §20.3. Os registros históricos anteriores não serão sobrescritos: a transição entre referência interna e preço de mercado deverá permanecer identificável.

### 21.6 Dashboard comparativo — visão futura

Fica definida como visão futura a possibilidade de um dashboard informativo que permita ao MeshWalker acompanhar o saldo em UMS/MWN e compará-lo com moedas, commodities e índices/ativos (por exemplo, USD, BRL, ouro, petróleo e bolsas). A experiência pode gerar curiosidade e engajamento antes da operação plena do ecossistema, sem exigir que o usuário execute operações financeiras.

O dashboard deverá distinguir claramente: saldo efetivo de UMS; saldo efetivo de MWN; referência econômica interna em EUR; equivalentes cambiais/comparativos; e simulações hipotéticas. Comparação ou valor equivalente não significa liquidez, conversibilidade, preço realizável, rendimento ou garantia de valorização. UMS permanece unidade interna sem valor fiduciário independente; MWN permanece o ativo externo de circulação.

### 21.7 Princípios consolidados

1. EUR é a referência econômica única da relação MWN/UMS.
2. A taxa histórica aprovada para a constituição inicial é PTAX venda de 26/10/2026, R$ 6,1487/EUR.
3. BRL e demais moedas são expressões cambiais derivadas, não referências econômicas independentes.
4. Página Genesis e carteira devem consumir a mesma fonte/serviço cambial.
5. A taxa aplicada a cada aquisição fica congelada como snapshot da operação; não como cotação corrente paralela no Supabase.
6. Comparações visualmente rotuladas MWN/ativo ou UMS/ativo são calculadas matematicamente a partir de EUR/ativo.
7. Antes do mercado, MWN usa a referência interna registrada no Supabase; após mercado efetivo, usa-se a cotação observável de mercado, preservando o histórico e a origem de cada série.
8. Dashboard comparativo é uma experiência informativa futura e não implica operação financeira.

**Limite de implementação:** serviço BACEN, cache, snapshots de aquisição, séries históricas e dashboard ainda precisam ser verificados/implementados no código e banco; esta decisão documental não afirma que já existam.

## 22. Contribuição mínima da rede, contribuição voluntária e reconhecimento em UMS — 2026-12-16

**Classificação:** princípio econômico-operacional conceitual expresso pelo responsável. Não constitui regra técnica implementada nem validação jurídica/tributária.

### 22.1 Parcela mínima compulsória

Todo Meshwalker contribui para a própria existência e funcionamento da rede com pelo menos **1% de armazenamento e 1% de capacidade de processamento**. Essa parcela mínima pertence à rede e não gera UMS individual ao participante.

A contribuição mínima é uma obrigação constitutiva de participação, distinta de uma prestação voluntária remunerada. Não deve ser contabilizada como crédito individual apenas por existir ou ser exigida como condição de participação.

### 22.2 Contribuições voluntárias adicionais

Além da parcela mínima, o Meshwalker pode disponibilizar voluntariamente percentuais ou capacidades adicionais, incluindo armazenamento, CPU, GPU, processamento, conectividade, sensores, câmeras e dispositivos IoT. A contribuição adicional pode gerar UMS ao participante, de acordo com os critérios de utilidade, aferição, qualidade, disponibilidade e integridade econômica do PoUW.

A capacidade declarada ou reservada não basta, por si só, para gerar UMS. O reconhecimento deve corresponder à contribuição efetivamente prestada e útil, conforme regras que ainda precisam ser especificadas.

### 22.3 Provedor e consumidor na mesma unidade econômica

O Meshwalker é simultaneamente provedor e consumidor da rede. A condição de provedor não depende de saldo líquido positivo, nem a condição de consumidor depende de ausência de contribuição. A contabilização deve preservar a origem dos eventos de oferta e consumo e consolidar os efeitos econômicos segundo a carteira unificada por DID definida no DOM-22.

Mesmo um dispositivo fixo pode consumir UMS ao manter conexão, anunciar presença e transmitir pacotes. Pode também contribuir com recursos e obter saldo líquido superavitário. O detalhe da tarifação desses eventos, as exceções e os critérios de aferição permanecem pendentes.

### 22.4 Relações e limites

- [DOM-01 §14.3 — Contribuição mínima e contribuição voluntária](visao-geral-ecossistema-meshwave.md) é a fonte canônica do princípio institucional.
- [DOM-22 — Economia centrada no MeshWalker e carteira unificada](economia-centrada-no-meshwalker-carteira-unificada.md) define a unidade de contabilização por DID.
- [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](cooperativa-capacidade-computacional-agentes-ums.md) permanece específica à contribuição de agentes/serviços de IA.
- A base de cálculo do percentual, a medição, a cobrança/consumo de UMS, a contabilização, a política de retirada e a implementação permanecem pendentes.


## 23. Ethereum como camada de materialização externa da MWN — 2026-12-17

**Classificação:** estado conceitual e arquitetural consolidado pelo responsável nesta data. Não constitui especificação técnica final, parecer jurídico ou comprovação de implementação. As definições desta seção complementam os §§19–22 e prevalecem sobre formulações anteriores incompatíveis quanto ao momento de materialização externa.

### 23.1 Finalidade econômica da UMS

A UMS é uma unidade interna de utilidade e contabilização econômica do ecossistema MeshWave. Sua finalidade é reconhecer contribuições úteis e possibilitar capacidade operacional, consumo de serviços e acesso a recursos dentro do ecossistema.

A MeshWave:
- não oferece UMS para aquisição com moeda fiduciária;
- não promete preço, valorização, liquidez ou resgate financeiro externo para UMS;
- não aceita moeda fiduciária ou outros ativos externos como substitutos da UMS para adquirir capacidade operacional interna;
- não oferece UMS como investimento ou instrumento de pagamento em mercados externos.

A capacidade operacional é garantida segundo as regras internas do ecossistema e depende da disponibilidade e das condições operacionais aplicáveis. A posse de moeda fiduciária ou de MWN em ambiente externo não substitui a UMS para esse fim: a capacidade interna somente é restabelecida pelo caminho de reconversão MWN→UMS previsto no Gateway.

A eventual atribuição de preço ou negociação especulativa por terceiros não altera, por si só, a finalidade para a qual a MeshWave emite e utiliza UMS. A tese de enquadramento da UMS na exclusão legal aplicável a instrumentos de acesso a produtos, serviços ou benefícios especificados é uma posição jurídica a sustentar com base nas características e no funcionamento efetivo do sistema; não é apresentada como decisão administrativa ou judicial já obtida.

### 23.2 Função da MWN e motivo da separação

MWN não foi criada para atribuir valor financeiro à UMS nem para oferecer capacidade operacional mediante pagamento externo. Foi criada para estabelecer uma representação transferível que permita atravessar a fronteira entre o ambiente interno MeshWave e o ambiente externo.

A distinção é funcional:
- dentro do ecossistema, a unidade de utilidade é UMS;
- no Gateway, UMS pode permanecer contabilmente empacotada sob a denominação MWN, ainda sob controle operacional da MeshWave;
- fora do Gateway, a representação é materializada como token ERC-20 MWN na Ethereum e pode circular no ambiente externo.

A MWN não possui geração econômica independente. O `mint` do contrato ERC-20 materializa tecnicamente uma representação externa de UMS previamente existente; não constitui criação autônoma de novas unidades econômicas. A reconversão extingue essa representação externa por `burn` e restaura a correspondente UMS na carteira interna.

### 23.3 Três estados da unidade

1. **UMS livre na carteira interna:** unidade de utilidade e contabilização do MeshWalker, destinada exclusivamente às operações internas.
2. **UMS empacotada no Gateway sob a denominação MWN:** saldo representativo mantido no ambiente interno, sob controle do ecossistema. A conversão contábil UMS→MWN dentro do Gateway não executa, por si só, `mint` na Ethereum e não externaliza o token.
3. **MWN externalizada na Ethereum:** representação ERC-20 materializada para envio ao ambiente externo, inclusive para depósito na conta do Necowalker em uma Exchange independente. A partir daí, a MWN pode circular entre endereços externos e ser submetida às regras e operações desse ambiente.

A denominação MWN no segundo estado identifica o pacote contábil interno; não significa que já exista um ERC-20 circulante na Ethereum.

### 23.4 Ethereum como camada entre Gateway e Exchange

A Ethereum é adotada conceitualmente como a camada pública de materialização e circulação externa da MWN, posicionada entre o Gateway e as Exchanges independentes.

O fluxo de externalização definido é:

1. O Necowalker solicita ao Gateway o envio de determinada quantidade de MWN para sua conta em uma Exchange.
2. A ordem de externalização é o gatilho lógico para registrar a operação e solicitar a criação da representação ERC-20 correspondente.
3. O contrato canônico da MWN executa o `mint` na Ethereum, materializando os tokens correspondentes à quantidade autorizada.
4. A MWN materializada é transferida para o endereço de depósito da Exchange associado à conta do Necowalker.
5. A Exchange credita a quantidade recebida na conta do usuário, segundo seus próprios procedimentos.

No modelo operacional atualmente descrito, o Necowalker deverá possuir conta em uma Exchange para receber a MWN externalizada por esse fluxo. A Exchange é um participante externo e independente; não integra o núcleo funcional do Gateway.

A transferência entre Gateway e Exchange não pressupõe compra, venda ou liquidação em moeda fiduciária. O Gateway não recebe FIAT, não paga FIAT, não forma preço e não liquida financeiramente a operação externa. A transferência de MWN é uma movimentação de representação digital, não uma contraprestação monetária entre Gateway e Exchange.

A ordem é o gatilho lógico, mas a criação efetiva somente ocorre quando a transação de `mint` é executada e confirmada na Ethereum. Uma ordem pendente ou não executada não cria tokens.

### 23.5 Circulação externa e responsabilidade funcional

Depois de materializada, a MWN pode circular como ERC-20 entre endereços externos e ser recebida, custodiada ou negociada por serviços independentes, conforme as funcionalidades que esses serviços ofereçam.

A MeshWave não promete nem garante:
- preço ou valorização da MWN;
- liquidez, compradores ou possibilidade de venda;
- listagem ou aceitação por Exchanges;
- conversibilidade em FIAT;
- retorno financeiro ou vantagem de investimento.

Se terceiros atribuírem preço à MWN, negociarem o token ou assumirem expectativas de valorização, isso não altera automaticamente a finalidade interna da UMS nem constitui promessa financeira feita pela MeshWave. A MeshWave garante, nos limites de suas regras e capacidades operacionais, a utilidade interna da UMS; não garante resultado financeiro decorrente de negociações externas.

A Exchange responde pelas atividades que efetivamente oferece em seu próprio ambiente, como custódia e negociação. Essa separação funcional não antecipa nem elimina eventual responsabilidade legal de qualquer participante: o enquadramento de cada atividade depende da legislação aplicável e da operação concreta.

### 23.6 Reconversão e gatilho de burn

O caminho de retorno é assimétrico e preserva a terminologia definida no §19.7:

1. O Necowalker solicita a reconversão de MWN para UMS por meio do Gateway.
2. A quantidade correspondente de MWN é encaminhada ao fluxo de reconversão.
3. Quando a reconversão é efetivamente executada, o contrato ERC-20 realiza o `burn` da representação externa correspondente.
4. O Gateway restaura a quantidade correspondente de UMS na carteira interna do Necowalker.

O simples depósito ou recebimento de MWN no Gateway não constitui, isoladamente, reconversão nem gatilho de `burn`. Enquanto não houver solicitação e execução efetiva da reconversão, a MWN recebida permanece registrada na conta do Gateway, sob controle do ecossistema.

A MWN recebida pode ser reconvertida independentemente de o destinatário ter sido o responsável pela externalização original, desde que a quantidade seja validamente recebida e apresentada ao processo de reconversão.

### 23.7 Invariantes econômicos e técnicos

- A UMS é a unidade originária e interna; sua geração decorre das regras de PoUW e demais regras internas de reconhecimento já documentadas.
- A MWN não possui emissão econômica independente.
- Conversão UMS→MWN no Gateway empacota a unidade internamente; não implica `mint` na Ethereum.
- A ordem de externalização inicia o processo de `mint`; a criação efetiva depende da confirmação da transação na Ethereum.
- Transferências externas comuns de ERC-20 não representam nova emissão econômica e não dependem de nova conversão UMS.
- O `burn` ocorre na execução efetiva da reconversão, não no mero depósito de MWN no Gateway.
- A reconversão restaura UMS; não cria uma nova unidade econômica.
- O controle de emissão e queima deve preservar a correspondência contábil entre UMS empacotada, MWN externalizada, MWN queimada e UMS restaurada, sem pressupor uma reserva paralela ou um modelo de bloqueio de UMS ainda não definido.
- A Ethereum valida as transações do contrato segundo seu próprio consenso. Isso não equivale ao consenso NECO/MeshWave nem transfere à Ethereum a validação PoUW do ecossistema.

### 23.8 Hipótese sobre a fronteira econômica, regulatória e tributária

O modelo identifica a externalização — quando a MWN é materializada na Ethereum e deixa o controle operacional do Gateway — como marco de entrada da representação no ambiente externo. A negociação posterior em Exchange constitui evento econômico distinto.

A hipótese do responsável é que a UMS e sua representação ainda empacotada no Gateway preservam a finalidade interna de utilidade, enquanto a MWN externalizada passa a participar de um ambiente em que pode assumir expressão de mercado e ser tratada segundo as regras aplicáveis aos criptoativos.

Essa hipótese distingue:
- a natureza e finalidade interna da UMS;
- a representação contábil mantida pelo Gateway;
- a materialização e circulação externa da MWN;
- a atividade de custódia, transferência ou negociação exercida por terceiros.

A hipótese não deve ser convertida em afirmação de que a classificação jurídica muda automaticamente por causa do endereço de destino ou de que somente a Exchange pode ter obrigações regulatórias. A classificação do token e o enquadramento das atividades de cada participante são análises relacionadas, mas distintas. A natureza da UMS, a exclusão legal aplicável a instrumentos de acesso a serviços e o alcance das atividades do Gateway precisam ser avaliados a partir dos direitos, restrições e funcionamento efetivo do modelo.

Para análise tributária, a externalização é proposta como marco econômico relevante em que a representação deixa o ambiente interno e passa a integrar o ambiente externo. Se esse marco constitui fato gerador, e qual evento posterior produz eventual incidência, permanece tese sujeita à legislação tributária e à manifestação da RFB. Não se registra aqui conclusão fiscal oficial.

### 23.9 Estado de definição e pendências

**Definido conceitualmente nesta atualização:**
- Ethereum como camada pública entre Gateway e Exchanges;
- externalização sob demanda, acionada por ordem do Necowalker;
- `mint` como materialização técnica da MWN na Ethereum no processo de envio externo;
- transferência da MWN materializada para a conta do Necowalker em Exchange independente;
- ausência de liquidação fiduciária entre Gateway e Exchange;
- `burn` no momento da execução efetiva da reconversão;
- restauração de UMS após a reconversão;
- distinção entre saldo MWN empacotado no Gateway e ERC-20 efetivamente externalizado;
- ausência de promessa da MeshWave de preço, liquidez, valorização ou retorno financeiro.

**Ainda não decidido ou especificado:**
- escolha definitiva entre Ethereum Mainnet e eventual rede de testes para cada fase;
- endereço canônico, código e parâmetros finais do contrato ERC-20;
- administração, permissões e controles técnicos de `mint` e `burn`;
- detalhes de custódia e integração com Exchanges;
- taxas, limites, precisão decimal e reconciliação histórica entre MWC legado e MWN;
- critérios técnicos de confirmação, falha e recuperação das operações;
- enquadramento jurídico definitivo da UMS, da MWN externalizada e das atividades do Gateway;
- tratamento tributário da externalização e das operações posteriores.

**Estado de implementação:** esta seção registra arquitetura conceitual. Não declara contrato ERC-20 implantado, integração Ethereum–Gateway, ponte operacional, endereço canônico, integração com Exchange ou consenso NECO implementados. O estado técnico conhecido da blockchain MeshWave continua sendo o de uma blockchain rudimentar, sem consenso distribuído.

### 23.10 Relações documentais

- [§19 — Isolamento operacional das UMS e pacote MWN](#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).
- [§20 — Referência econômica dinâmica UMS/MWN e estoque soberano](#20-referencia-economica-dinamica-ums-mwn-e-estoque-soberano-2026-12-06).
- [Consulta tributária UMS/MWN — tese e estado da consulta](consulta-rfb-ums-mwn-natureza-tributaria.md).
- [DEC-BCE-021 — Isolamento operacional das UMS e circulação externa exclusivamente por MWN](../REGISTRO_DECISOES.md).


### 24. Autorização distribuída de operações MWN e prioridade a validadores reais — 2026-12-17

A autorização das operações de materialização externa (`mint`) e reconversão (`burn`) da MWN deverá considerar uma arquitetura híbrida de validação, integrada à lógica participativa e econômica da MeshWave.

**Diretriz conceitual adotada:**

1. **Prioridade a nós reais de Necowalkers:** a participação de nós físicos pertencentes a Necowalkers deve ser priorizada na execução das validações. Quando realizarem trabalho de validação efetivo, tecnicamente válido e comprovável, esses participantes poderão receber UMS segundo as regras de PoUW aplicáveis.
2. **Infraestrutura virtual complementar:** web services, VSNs e outras infraestruturas virtuais poderão complementar a capacidade de validação e a continuidade operacional. Sua presença como instâncias de execução não as transforma automaticamente em participantes independentes nem lhes confere, por si só, identidade econômica própria.
3. **Separação entre participante e executor:** a identidade reconhecida como validador pela MeshWave não precisa estar vinculada exclusivamente a uma máquina física específica. A execução poderá ocorrer em nó real ou infraestrutura virtual elegível, preservando a identificação do participante responsável e a comprovação da execução.
4. **PoUW por trabalho realizado:** convocação, disponibilidade ou simples resposta não geram UMS por si mesmas. O reconhecimento depende da execução efetiva de uma validação e da produção de resultado tecnicamente válido, seja ele favorável ou contrário à solicitação avaliada.
5. **Ciclo econômico demonstrável:** priorizar nós reais permite que a própria operação de autorização contribua para demonstrar um ciclo funcional do ecossistema: recursos de participantes, trabalho útil distribuído, reconhecimento PoUW em UMS e utilização dessas unidades nos serviços internos da MeshWave.

A arquitetura híbrida deve buscar continuidade operacional sem substituir a participação econômica real dos Necowalkers por uma infraestrutura exclusivamente virtual. A infraestrutura virtual é complementar; não deve ser contabilizada automaticamente como diversidade ou independência de participantes.

**Ainda não decidido:** quantidade de validadores por operação; quórum ou limiar de autorização; método de seleção e substituição; prazos e tratamento de indisponibilidade; se a autorização de `mint`/`burn` utilizará exatamente o mesmo conjunto e protocolo do consenso geral NECO ou um processo específico; mecanismos criptográficos e forma de agregação das autorizações; critérios de elegibilidade de web services e VSNs; e parâmetros de remuneração PoUW.

**Limites e estado:** esta seção registra uma diretriz arquitetural conceitual. Não declara que a autorização distribuída de MWN, o consenso NECO, a seleção de validadores, a remuneração por essas operações ou a integração com o contrato ERC-20 estejam implementados. O estado técnico conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.


## 25. Separação preferencial entre consenso NECO e autorização de operações MWN — 2026-12-17

A participação na validação do consenso geral da blockchain NECO e a participação na autorização das operações de `mint` e `burn` da MWN devem constituir, como regra geral, grupos distintos.

**Diretriz conceitual adotada:**

1. **Separação como regra:** os nós participantes do consenso NECO não devem integrar, por padrão, o grupo responsável pela autorização de `mint` e `burn` da MWN. A separação funcional busca ampliar a independência entre processos, reduzir a concentração de autoridade e fortalecer a segurança.
2. **Participação ampla:** a organização em grupos separados deve favorecer a democratização das oportunidades de participação e de reconhecimento de trabalho útil em UMS, evitando que a autorização de operações MWN se torne uma função concentrada no mesmo conjunto de nós que valida continuamente os blocos.
3. **Exceção por insuficiência:** a separação não é absoluta. Se a disponibilidade de Necowalkers reais elegíveis para a autorização MWN for insuficiente, um nó que também participe do consenso NECO poderá ser admitido no grupo de autorização, conforme os critérios aplicáveis. Essa possibilidade é uma contingência operacional, não a regra de composição.
4. **Arquitetura híbrida preservada:** a prioridade continua sendo a participação de nós reais de Necowalkers. Web services, VSNs e outras infraestruturas virtuais podem complementar a capacidade e manter a operacionalidade quando os participantes reais estiverem indisponíveis ou forem insuficientes. A execução virtual não deve ser confundida automaticamente com novos participantes independentes.
5. **PoUW permanece baseado no trabalho:** integrar qualquer um dos grupos não gera UMS automaticamente. O reconhecimento depende da execução efetiva de trabalho útil e tecnicamente válido, conforme as regras gerais de PoUW. A separação dos grupos, por si só, não define remuneração nem cria uma emissão adicional.

A distinção entre os grupos é uma regra de independência organizacional, não uma proibição absoluta de sobreposição em situações de escassez. A contingência deve preservar a prioridade dos nós reais e a continuidade operacional, sem transformar a exceção em composição permanente ou indistinta dos grupos.

**Ainda não decidido:** critérios objetivos para caracterizar insuficiência de participantes reais; como e por quem a exceção será ativada; duração da sobreposição; composição e seleção dos grupos por operação; quantidade de participantes, quórum e limiares; e eventual relação entre os mecanismos de autorização MWN e o protocolo geral de consenso NECO.

**Limites e estado:** esta seção registra uma diretriz conceitual. Não declara implementados grupos separados, seleção dinâmica, critérios de contingência, autorização distribuída de MWN ou consenso NECO. O estado técnico conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.


## 26. Grupos de autorização independentes para cada operação MWN — 2026-12-17

A autorização de cada operação de 'mint' e de 'burn' da MWN deverá possuir seu próprio grupo temporário, selecionado dinamicamente para aquela operação específica.

**Diretriz conceitual adotada:**

1. **Grupo de Mint:** cada operação de 'mint' terá um grupo de autorização próprio, selecionado para avaliar e autorizar aquela operação.
2. **Grupo de Burn:** cada operação de 'burn' terá um grupo de autorização próprio, selecionado para avaliar e autorizar aquela operação.
3. **Granularidade por operação:** os grupos de 'mint' e 'burn' são distintos e não compartilham automaticamente sua composição. A seleção é feita de forma independente para cada operação, e não por meio de um único grupo permanente responsável por todas as operações.
4. **Regras gerais preservadas:** ambos os processos mantêm a arquitetura híbrida, a prioridade aos Necowalkers reais e a separação preferencial em relação ao grupo de consenso NECO. A sobreposição excepcional de um validador NECO continua sujeita à contingência por insuficiência de participantes reais elegíveis, conforme a seção 25.
5. **PoUW:** a seleção ou inclusão em um grupo não gera UMS por si só. O reconhecimento depende do trabalho útil efetivamente executado e tecnicamente válido, conforme as regras gerais de PoUW.

A composição concreta, os critérios de seleção e a eventual coincidência de participantes entre grupos formados para operações diferentes permanecem sujeitos às regras operacionais ainda não especificadas. O princípio adotado é a independência da seleção e a ausência de compartilhamento automático de composição.

**Ainda não decidido:** quantidade de participantes por operação; quórum e limiares; critérios de seleção e substituição; duração da autorização; critérios de elegibilidade; e tratamento de indisponibilidade.

**Limites e estado:** esta seção registra uma diretriz conceitual. Não declara implementados grupos de autorização separados por operação, seleção dinâmica, autorização distribuída de MWN, contrato ERC-20 ou consenso NECO. O estado técnico conhecido da blockchain MeshWave permanece rudimentar e sem consenso distribuído.


## 27. Hipóteses exploratórias: identificadores internos reutilizáveis e rastreabilidade externa — 2026-12-18

**Classificação:** exploração conceitual; hipóteses e possibilidades em discussão. Esta seção não constitui definição aprovada, requisito, decisão arquitetural, especificação técnica ou autorização de implementação.

### 27.1 Pool reutilizável de identificadores internos

Foi levantada a possibilidade de manter no Gateway um conjunto de identificadores internos reutilizáveis para as MWN que estejam representadas internamente.

A hipótese parte da distinção entre:
- **UMS:** saldo agregado na carteira interna, sem identificação unitária de cada crédito;
- **MWN interna:** unidade criada pelo processo de conversão UMS→MWN e à qual o Gateway atribui um identificador interno único enquanto estiver atribuída;
- **MWN externalizada:** representação pública materializada na Ethereum, com referências próprias da rede externa.

Quando uma conversão UMS→MWN criar unidades internas, o Gateway poderia procurar primeiro identificadores sem atribuição e reutilizá-los. Novos identificadores seriam criados somente quando o conjunto disponível não fosse suficiente. O responsável considerou indiferente a ordem de escolha entre identificadores livres; FIFO não é requisito desta hipótese.

### 27.2 Liberação do identificador na externalização e reatribuição no retorno

A possibilidade discutida difere de um modelo em que o identificador interno fica reservado durante toda a circulação externa:

1. Na conversão UMS→MWN, o Gateway atribui um identificador interno disponível.
2. Quando a MWN é materializada externamente por uma MINT confirmada na Ethereum, a representação interna sofre BURN e o identificador interno é liberado para reutilização.
3. Enquanto a representação pública circula externamente, não há necessidade, nesta hipótese, de manter reservado o identificador interno anterior.
4. Quando uma MWN retorna ao Gateway após o BURN externo correspondente, o Gateway pode atribuir-lhe qualquer identificador interno livre. Não é necessário recuperar o identificador que a unidade possuía antes da externalização.
5. Se uma MWN interna for reconvertida diretamente em UMS, o BURN interno libera seu identificador para reutilização.

Assim, o identificador interno seria uma referência operacional temporária de uma MWN atribuída no Gateway, e não uma identidade permanente que acompanha a representação externa. A liberação pressupõe que a operação externa correspondente tenha sido confirmada; o mecanismo de confirmação e conciliação não foi definido.

### 27.3 Histórico separado do cadastro de identificadores

A reutilização do identificador não significaria apagar o histórico. Foi considerada a separação conceitual entre:
- cadastro enxuto dos identificadores disponíveis ou atualmente atribuídos;
- registros dos períodos de atribuição de cada identificador;
- histórico das operações MINT/BURN e demais eventos associados.

Essa separação poderia permitir que o mesmo identificador fosse utilizado em diferentes períodos, mantendo os metadados de cada atribuição e operação. Foram mencionados como metadados possíveis: titular/carteira, quantidade, datas, origem/destino, tipo e estado da operação, referências externas e resultado da confirmação.

A hipótese busca fazer a quantidade de identificadores depender principalmente do volume simultâneo de MWN atribuídas internamente, e não do número histórico de conversões. Não foi estabelecida uma proporção fixa entre UMS e identificadores; a referência a um identificador por 1.000 UMS foi apenas um exemplo não validado. A reutilização do cadastro não elimina o crescimento legítimo do histórico de operações.

### 27.4 Possível rastreabilidade e conciliação da circulação externa

Também foi considerada a possibilidade de acompanhar movimentações públicas da MWN e comparar a trajetória observada com as operações esperadas e autorizadas pelo Gateway, buscando identificar inconsistências.

Metadados candidatos discutidos:
- identificação da rede e do contrato/token público;
- hash da transação;
- endereços de origem e destino;
- número e hash do bloco;
- posição do evento na transação, quando aplicável;
- timestamp e quantidade movimentada;
- referência à operação do Gateway que autorizou ou originou a movimentação.

Esses campos são possibilidades para estudo, não um esquema definido. Em um token fungível ERC-20, normalmente não há um identificador serial individual para cada unidade; a rastreabilidade pode depender da análise dos eventos de transferência, endereços, quantidades e transações. Portanto, não se presume que seja possível seguir uma unidade individual em qualquer cenário de custódia ou movimentação agregada.

O objetivo exploratório seria conciliar o histórico conhecido com a circulação observável e sinalizar movimentações inesperadas, lacunas ou divergências. Não foi decidido se esse acompanhamento seria contínuo ou acionado apenas em operações de retorno ao Gateway, nem como seriam tratados endereços de custódia compartilhada, intermediários ou informações insuficientes para atribuir uma movimentação a uma entidade.

### 27.5 Motivação de eficiência e limites

A motivação expressa foi evitar a criação redundante de identificadores e o crescimento desnecessário de estruturas operacionais, preservando os registros necessários para auditoria. O princípio exploratório é reutilizar recursos de identificação liberados e evitar duplicação de metadados, sem confundir economia no cadastro com eliminação do histórico.

**Questões ainda abertas:** viabilidade conforme o padrão de token adotado; forma de reconciliar retornos de ativos fungíveis; condições seguras para liberar e reatribuir identificadores; estrutura mínima de histórico; fontes e frequência de observação da blockchain; e critérios para classificar divergências.

**Limites e estado:** nenhuma destas hipóteses foi validada tecnicamente ou adotada como regra. Esta atualização não altera o ciclo conceitual já registrado nas seções anteriores, não modifica a tarefa de implementação em andamento e não declara pool de identificadores, rastreamento externo, indexador de blockchain ou mecanismo de conciliação implementados.


## 28. Genesis UMS, liquidez de entrada e antecipação de expansão pela NECO — 2026-12-19

**Classificação:** tese econômica estrutural identificada e registrada para continuidade; seus princípios orientadores são relevantes para o modelo, mas o mecanismo operacional, os limites e a contabilização ainda dependem de especificação. Esta seção não declara qualquer mecanismo implementado.

### 28.1 O problema de partida e expansão

A rede enfrenta uma dependência circular de liquidez: o participante precisa de UMS para contratar e consumir serviços; ao mesmo tempo, sua capacidade de gerar UMS depende de realizar contribuições úteis à rede, reconhecidas por PoUW. Um novo participante pode, portanto, precisar de capacidade econômica antes de ter histórico ou condições de produzir UMS.

A emissão/alocação Genesis de UMS tem relevância estrutural porque permite formar a base econômica inicial a partir da qual a rede pode começar a operar. A mesma questão reaparece durante a expansão: novos participantes precisam ingressar com capacidade de consumir serviços antes que suas próprias contribuições tenham sido executadas e remuneradas.

A Genesis inicial resolve o bootstrap original, mas não garante, por si só, liquidez suficiente para todas as etapas futuras de crescimento.

### 28.2 Duas fontes conceitualmente distintas

É necessário distinguir:

1. **UMS reconhecidas por PoUW:** remuneração decorrente de contribuição útil efetivamente realizada e comprovada. É a fonte ordinária de reconhecimento econômico da atividade da rede.
2. **Liquidez antecipada para expansão:** capacidade disponibilizada antes da produção correspondente, para permitir a entrada de participantes e atender ao crescimento quando a liquidez já existente for insuficiente.

A antecipação não comprova trabalho realizado e não deve ser confundida com remuneração PoUW. Ela representa financiamento/adiantamento de capacidade econômica futura, com obrigação de liquidação segundo regras próprias.

### 28.3 Papel potencial da NECO como provedora de liquidez antecipada

Foi identificada a possibilidade de a NECO atuar como provedora de liquidez para a expansão do ecossistema:

1. O novo participante procura obter MWN já disponíveis no mercado.
2. Se a oferta de MWN disponível for insuficiente para atender à necessidade legítima de entrada ou expansão, a NECO poderá disponibilizar/emitar MWN antecipadamente, dentro de limites e condições protocolados.
3. A rede passa a operar e os participantes realizam contribuições úteis.
4. A produção reconhecida por PoUW gera UMS segundo as regras ordinárias.
5. A liquidez antecipada é liquidada conforme a rede remunera a NECO em UMS; as MWN correspondentes à antecipação são posteriormente queimadas, retirando-as de circulação.

A ideia foi descrita como uma espécie de antecipação de receita/capacidade produtiva futura: a expansão não precisa aguardar que toda a liquidez necessária seja previamente acumulada pela atividade da própria rede.

### 28.4 Relação entre Genesis e antecipação

A emissão Genesis e a antecipação de liquidez cumprem funções diferentes e complementares:

- Genesis: estabelece a base inicial de capacidade econômica para o nascimento da rede.
- Mercado de MWN: pode atender à demanda posterior de novos participantes usando unidades já disponíveis em circulação.
- Antecipação pela NECO: mecanismo potencial para suprir insuficiência de oferta de MWN quando a expansão exigir liquidez adicional.
- PoUW: gera a remuneração ordinária por contribuições úteis realizadas.
- Liquidação e queima: mecanismo proposto para encerrar a antecipação, retirando de circulação as MWN antecipadas à medida que a obrigação seja liquidada.

A necessidade de uma base Genesis não implica, por si só, que toda expansão deva ocorrer por novas emissões Genesis de UMS. A hipótese de antecipação descrita nesta seção refere-se à disponibilização antecipada de MWN pela NECO, com liquidação futura em UMS e queima das MWN correspondentes. A terminologia e o tratamento contábil definitivos ainda precisam ser fechados.

### 28.5 Princípios e controles a preservar

O desenho futuro deverá distinguir de forma auditável:
- estoque e distribuição Genesis de UMS;
- UMS produzidas por PoUW;
- MWN adquiridas no mercado por novos participantes;
- MWN antecipadas/emitas pela NECO;
- saldo de antecipações ainda não liquidado;
- UMS efetivamente recebidas pela NECO como liquidação;
- MWN efetivamente queimadas em decorrência da liquidação.

A antecipação não deve ser ilimitada nem presumida como receita realizada. Deverá possuir registro próprio, limites de exposição, identificação de origem, condições de liquidação e conciliação entre MWN antecipadas, UMS recebidas e MWN queimadas. A existência de demanda por expansão, isoladamente, não prova capacidade futura de liquidação.

### 28.6 Questões ainda abertas

Permanecem sem decisão:
1. se a antecipação será contabilizada como emissão de MWN, empréstimo de liquidez, adiantamento ou outra categoria protocolar;
2. critérios objetivos para determinar insuficiência de MWN no mercado e autorizar a antecipação;
3. limites por operação, participante, período e exposição total da NECO;
4. como a NECO receberá UMS para liquidar a antecipação, respeitando o princípio de que UMS são pessoais e não circulam entre carteiras;
5. relação entre UMS Genesis, reservas iniciais, UMS PoUW e eventual necessidade de novas alocações excepcionais;
6. taxa, proporção ou regra de liquidação e momento de queima das MWN antecipadas;
7. tratamento de antecipações parcialmente liquidadas, vencidas ou não recuperáveis;
8. governança, autorização, transparência e auditoria do mecanismo.

**Limites e estado:** esta seção registra uma tese econômica relevante para o modelo MeshWave e uma hipótese de mecanismo de expansão. Não estabelece parâmetros, direitos de emissão, garantia de resgate ou obrigação jurídica definitiva; não declara emissão antecipada pela NECO, liquidação em UMS ou queima correspondente implementadas. Nenhuma alteração de código, contrato, Gateway ou infraestrutura decorre deste registro.


### 28.7 Vedação ao uso da liquidez antecipada como financiamento da NECO — liquidação imediata e neutralidade patrimonial

A antecipação de liquidez é instrumento estritamente sistêmico. **Não pode ser utilizada para financiar a NECO, formar caixa livre, reforçar seu patrimônio disponível, custear suas atividades próprias ou gerar receita apropriável pela entidade.** Sua finalidade exclusiva é suprir insuficiência temporária de liquidez da rede e preservar sua capacidade de operação e expansão.

O mecanismo deverá separar contabilmente o fluxo bruto de remuneração da NECO do valor imediatamente destinado à liquidação/queima da antecipação. A NECO pode receber créditos identificáveis em sua carteira para preservar a rastreabilidade e o histórico de cada operação, mas o montante correspondente deve ser simultaneamente destinado à queima ou baixa vinculada à manutenção de liquidez. Esses créditos não constituem saldo livre ou recurso disponível para uso da NECO.

**Exemplo ilustrativo apresentado na discussão:** supondo que a NECO receba 1.000 UMS por segundo como remuneração de operações da rede e que seja identificada necessidade de disponibilizar 10.000 UMS para atender participantes ou outra demanda sistêmica sem liquidez suficiente, o mecanismo poderá registrar a disponibilização dessas 10.000 UMS como crédito de manutenção de liquidez. Nos dez segundos seguintes, os créditos de 1.000 UMS por segundo na carteira da NECO seriam registrados individualmente e, em cada ocorrência, o equivalente seria imediatamente queimado/baixado como débito de manutenção de liquidez, até a liquidação dos 10.000 UMS antecipados.

O exemplo ilustra a lógica de rastreabilidade: registrar cada crédito e seu débito correspondente, sem permitir que a NECO acumule ou utilize o fluxo como financiamento. A equivalência temporal e quantitativa do exemplo não define, por si só, parâmetros universais do protocolo.

Devem existir lançamentos distintos e vinculados, por exemplo:
- **CRÉDITO DE MANUTENÇÃO DE LIQUIDEZ:** registro da remuneração/entrada contabilizada na carteira NECO e vinculada à liquidação da antecipação;
- **DÉBITO / QUEIMA DE MANUTENÇÃO DE LIQUIDEZ:** baixa imediata do mesmo montante, vinculada ao crédito e à antecipação que está sendo liquidada.

A nomenclatura final dos eventos e sua classificação contábil/protocolar permanecem sujeitas à especificação. O registro desses créditos e débitos não deve ser confundido com UMS livremente disponíveis à NECO. **A manutenção da liquidez e da estabilidade sistêmica é, ela própria, uma contribuição útil à rede e constitui uma modalidade de PoUW operacional.** O trabalho útil não se limita à prestação direta de serviços a participantes: inclui também atividades necessárias à continuidade, ao equilíbrio operacional e à capacidade de atendimento da rede. Portanto, quando o mecanismo de manutenção de liquidez executa efetivamente essa função sistêmica, sua classificação é PoUW operacional e a UMS correspondente decorre dessa contribuição útil. O crédito de manutenção de liquidez identifica a finalidade econômica e o registro protocolar dessa modalidade de PoUW; não é uma exceção à regra de que somente PoUW gera UMS.

**Regra central:** a NECO atua como administradora do mecanismo de estabilidade de liquidez, não como beneficiária financeira da antecipação. O fluxo deve ser rastreável operação por operação e neutralizado imediatamente, sem saldo apropriável pela NECO.

Esta diretriz complementa e restringe a hipótese registrada nos §§28.2–28.6: qualquer referência anterior a UMS recebidas pela NECO para liquidar antecipações deve ser interpretada sob esta regra de crédito vinculado e baixa/queima imediata, e nunca como receita acumulável ou financiamento da própria NECO.

### 28.8 Questões específicas ainda abertas

1. Definir se a queima é executada na mesma transação atômica do crédito vinculado ou por duas transações imediatamente sequenciais, com bloqueio de uso entre ambas.
2. Definir a ordem de prioridade quando a remuneração da NECO for inferior ao saldo antecipado ainda pendente.
3. Definir se o mecanismo liquida antecipações por ordem cronológica (FIFO) ou por outro critério determinístico.
4. Definir o tratamento de falha parcial entre crédito e queima, garantindo que nenhum crédito vinculado permaneça utilizável.
5. Definir a representação contábil e os eventos auditáveis, mantendo separados o fluxo bruto, o valor liquidado e o saldo de antecipação.
6. Esclarecer a relação entre o exemplo de emissão/crédito de UMS para liquidez e a hipótese anterior de antecipação/emissão de MWN, evitando misturar unidades e obrigações distintas no protocolo final.


### 28.9 Manutenção de liquidez como PoUW operacional — correção conceitual (2026-12-19)

A manutenção da liquidez e da estabilidade sistêmica é reconhecida como **PoUW operacional**. Trata-se de trabalho útil porque sustenta a continuidade da rede, permite atender demandas legítimas e evita que insuficiência de liquidez comprometa seu funcionamento ou sua expansão. O conceito de trabalho útil abrange tanto contribuições que atendem diretamente a usuários quanto contribuições operacionais e estruturais indispensáveis à própria rede.

A criação/disponibilização de UMS pelo mecanismo especial de manutenção de liquidez é, portanto, reconhecida dentro do PoUW, e não como geração externa ou exceção à regra. A classificação PoUW operacional depende da finalidade e da função sistêmica efetivamente desempenhada pelo mecanismo. A rubrica de crédito de manutenção de liquidez registra essa modalidade de trabalho útil; os lançamentos de remuneração da NECO e sua baixa/queima vinculada continuam sujeitos à regra de neutralidade patrimonial do §28.7. A NECO não pode acumular ou apropriar-se desses valores como financiamento próprio.

**Regra consolidada:** somente PoUW gera UMS; PoUW inclui trabalho útil direto, operacional e estrutural. A manutenção da liquidez e da estabilidade da rede enquadra-se como PoUW operacional quando efetivamente desempenha essa função.
