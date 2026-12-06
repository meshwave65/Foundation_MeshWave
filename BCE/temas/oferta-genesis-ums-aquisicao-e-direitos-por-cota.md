# Oferta Genesis UMS, aquisição e direitos por cota

**Tipo:** documento curado de estado conceitual e regras propostas para a oferta  
**ID curatorial:** DOM-25  
**Versão:** 0.2.0  
**Última atualização:** 2026-12-06  
**Estado:** CONCEITO CONSOLIDADO — especificação contratual, jurídica, econômica e operacional pendente  
**Origem principal:** esclarecimentos expressos do responsável durante a sessão de 2026-12-06; proposta contratual anterior em `docs/contrato_pt/contrato_pt.md`.  
**Escopo:** oferta Genesis UMS, limite de cotas, aquisição formal, direitos de preferência de Meshwalkers, fila temporal, opção societária ou bônus em UMS e relação com a referência econômica UMS/MWN.

## PARTE I — REALIDADE DOCUMENTAL CONSTATADA (AS-IS)

## 1. Resumo executivo

O repositório contém uma proposta contratual anterior de primeira ronda, com captação-alvo de €146.340, distribuída em 100 unidades de €1.463,40 cada. A proposta descreve participação potencial de 0,3% por unidade, até 30% no total, atribuição inicial de UMS e uma prerrogativa facultativa de participação societária ou renúncia mediante UMS adicional. A própria proposta identifica pontos ainda não fechados para assinatura, incluindo a forma de assegurar os 0,3%, direitos das classes de ações e metodologia de conversão adicional em UMS.

Fonte documental: [proposta contratual PT v1.0](../../docs/contrato_pt/contrato_pt.md).

A conversa de 2026-12-06 acrescentou e refinou regras para a apresentação da oferta e o funcionamento pretendido da aquisição e dos direitos. Essas definições são registradas na Parte II como decisões conceituais do responsável; não devem ser confundidas com cláusulas já incorporadas ao contrato anterior, implementação ou validação jurídica.

## 2. Escopo e limites

Este DOM trata de:
- oferta Genesis UMS e sua apresentação na aba existente **Investidores** do site oficial;
- limite total de 100 cotas e numeração individual;
- aquisição formal por documento, pagamento, comprovante e confirmação;
- preferência condicional de Meshwalkers com UMS suficientes;
- formação e ordenação temporal da fila;
- referência econômica de €1.463,40 por cota e quantidade variável de UMS;
- opção por participação societária ou bônus em UMS;
- prazos de março/abril de 2027.

Não trata de implementação do site, emissão ou custódia técnica de ativos, constituição efetiva da sociedade, matching de mercado, parecer jurídico ou validação tributária. Esses estados devem ser verificados em suas fontes e sistemas próprios.

## 3. Terminologia

| Termo | Definição adotada neste estado conceitual |
|---|---|
| Cota | Unidade individual da oferta, com referência econômica de €1.463,40 e numeração dentro do limite de 100 |
| Cota formalmente adquirida | Cota cuja aquisição foi confirmada pela MeshWave após cumprimento do procedimento de pagamento e envio do comprovante |
| Cota disponível | Cota ainda não formalmente adquirida, sujeita às reservas temporárias e às regras de preferência |
| Direito de preferência | Possibilidade condicionada de MeshWalker que alcançou UMS suficientes exercer direito sobre cotas ainda disponíveis |
| Elegibilidade | Condição econômica alcançada quando o saldo de UMS equivale ao valor de uma ou mais cotas na referência vigente |
| Timestamp de elegibilidade | Registro temporal do instante em que o saldo alcança o valor econômico necessário para cada cota completa |
| Bônus em UMS | Quantidade variável de UMS calculada pela equivalência econômica de €1.463,40 por cota na referência aplicável à liquidação |
| Estoque soberano | Reservas próprias de MWN e UMS mantidas pela MeshWave para operação e amortecimento econômico; definição detalhada no DOM-20 |

## PARTE II — VISÃO, REGRAS E PROPOSTAS (TO-BE)

## 4. Oferta e limite absoluto

A apresentação deve começar pela oferta Genesis UMS, e não pela exposição extensa da infraestrutura MeshWave. A MeshWave é apresentada como ecossistema de sustentação; o foco da oferta é a criptomoeda Genesis UMS.

A oferta considerada nesta sessão mantém como referência:
- captação total: **€146.340**;
- quantidade máxima: **100 cotas**;
- valor econômico por cota: **€1.463,40**;
- numeração individual no intervalo de 1/100 a 100/100.

O limite de 100 cotas é absoluto para esta oferta. A existência de direitos de preferência não cria cotas adicionais nem amplia a quantidade total.

A proposta contratual anterior registra 0,3% de participação potencial por unidade e até 30% no conjunto. Essa condição permanece referenciada como proposta anterior e deve ser reconciliada com o instrumento atualizado antes de ser apresentada como direito definitivo.

## 5. Aquisição formal e documento numerado

A CTA no encerramento da apresentação da oferta deve iniciar um fluxo de aquisição efetiva, não apenas um formulário de contato.

Fluxo pretendido:

1. O interessado seleciona a quantidade de cotas.
2. O sistema verifica disponibilidade e sequência de numeração.
3. É emitido documento individualizado e numerado, identificando cada cota. Exemplo: **7 cotas, numeradas de 18/100 a 24/100**.
4. O documento informa o valor total, os dados das contas autorizadas para depósito, o prazo de confirmação e os canais específicos para envio do comprovante.
5. O interessado efetua o depósito e envia o comprovante ao e-mail ou WhatsApp indicado.
6. A MeshWave confirma a aquisição pelo mesmo meio de contato utilizado para o envio do comprovante.
7. Somente após a confirmação da MeshWave a aquisição é considerada confirmada e as cotas são registradas como adquiridas, deixando de estar disponíveis.

O documento emitido antes da confirmação deve distinguir claramente a operação pendente/reservada da aquisição confirmada. O sistema deve impedir atribuição concorrente da mesma numeração durante a reserva.

### 5.1 Prazos operacionais e estados da aquisição

Os prazos são contados a partir da emissão do documento numerado, usando o horário oficial registrado pelo sistema:

- **T0 — emissão da aquisição:** documento emitido e cotas reservadas; inicia a contagem.
- **T+24h — transferência:** o comprador deve realizar a transferência até 23:59:59 do dia seguinte ao limite de 24 horas. O prazo refere-se à realização da transferência, não ao envio do comprovante.
- **T+48h — comprovante:** o comprador deve enviar o comprovante até 23:59:59 do segundo dia seguinte à emissão. O não envio até esse limite provoca o cancelamento automático da operação e a liberação das cotas reservadas.
- **T+72h — confirmação MeshWave:** a MeshWave deve procurar confirmar a operação em até 24 horas após o envio do comprovante, cujo prazo máximo ordinário é T+48h.

Exemplo: aquisição emitida às 12:00 de 06/12. A transferência deve ser realizada até 11:59:59 de 07/12; o comprovante deve ser enviado até 11:59:59 de 08/12; e a MeshWave deve procurar concluir sua confirmação até 11:59:59 de 09/12.

**A confirmação da MeshWave é uma atribuição administrativa da própria MeshWave.** O descumprimento do prazo interno de confirmação não cancela, não extingue e não prejudica o direito do MeshWalker. A operação permanece pendente de validação até decisão da MeshWave, mesmo que essa decisão ocorra depois do prazo operacional de 24 horas.

O prazo de 24 horas para transferência é uma condição cujo eventual descumprimento pode ser relevado pela MeshWave, a seu critério. Se o comprovante for enviado dentro das 48 horas, a operação não é automaticamente cancelada apenas porque a transferência ocorreu após as primeiras 24 horas; a MeshWave avaliará a data efetiva da transferência e poderá aceitá-la ou recusá-la.

O prazo de 48 horas para envio do comprovante é o gatilho de cancelamento automático do sistema. Se o comprovante não for enviado dentro desse prazo, a operação é cancelada e suas cotas liberadas, mesmo que a transferência tenha sido feita tempestivamente. Nessa situação, o usuário deverá iniciar nova operação; a transferência anterior poderá ser apresentada e considerada pela MeshWave na análise da nova operação.

A eventual tolerância a prazo não altera os registros originais: emissão, horário efetivo da transferência, envio do comprovante, análise, decisão e eventual cancelamento devem permanecer auditáveis.

A rotina de validação da transferência permanece manual nesta fase. A possibilidade de automatizar a identificação e conciliação de pagamentos — por exemplo, usando identificadores específicos de PIX — fica registrada como evolução futura, sem alterar o fluxo manual atual.

Para operações iniciadas em **31/03/2027**, mantém-se a regra especial já definida: a confirmação da aquisição pela MeshWave deverá ocorrer até **23:59:59 do próprio dia**. Essa regra especial deve ser aplicada sem retirar do MeshWalker o direito quando eventual atraso decorrer exclusivamente da atuação interna da MeshWave.

## 6. Elegibilidade de Meshwalkers sem aquisição formal

Além da aquisição formal, um MeshWalker poderá alcançar preferência sobre uma ou mais cotas ao acumular UMS suficientes para representar o valor econômico correspondente.

Essa possibilidade:
- não equivale à compra formal de uma cota;
- não assegura direito incondicional enquanto a cota não for formalmente adquirida;
- somente pode ser exercida enquanto existirem cotas disponíveis;
- deixa de existir para novas pretensões quando todas as 100 cotas estiverem formalmente adquiridas;
- não cria cotas adicionais.

A aquisição formal é o único meio de assegurar antecipadamente a cota. A elegibilidade por saldo de UMS é uma possibilidade condicionada à disponibilidade remanescente.

## 7. Valor econômico e quantidade dinâmica de UMS

Cada cota tem referência econômica fixa de **€1.463,40**. A quantidade de UMS necessária não é fixa: é calculada pela equivalência entre esse valor e a referência econômica vigente da UMS no instante em que o direito é constituído.

A quantidade de **191.085.298 UMS por cota** foi mencionada na conversa como equivalência de referência atual de trabalho. Deve ser tratada como valor indicativo sujeito à confirmação da cotação e metodologia vigentes, não como quantidade contratual imutável.

A UMS não possui valor fiduciário independente. Sua referência econômica deriva da relação com a MWN. A paridade operacional inicial indicada é 1.000 UMS = 1 MWN, sujeita à auditoria final. Após listagem da MWN, prevalece a relação efetiva de mercado MWN/UMS. Em caso de conflito entre fontes, prevalece a referência de mercado, conforme o DOM-20 §20.

A MeshWave não poderá alterar discricionariamente a referência. As únicas hipóteses indicadas para atualização são conclusão da auditoria final e listagem da MWN em mercado. Ajustes da paridade após auditoria devem preservar direitos já constituídos.

## 8. Constituição e congelamento do direito

O direito de preferência sobre cada cota é constituído quando o saldo disponível do MeshWalker alcança, pela referência econômica vigente naquele instante, o equivalente a €1.463,40 por cota completa.

No instante de constituição:
- registra-se timestamp individual para cada cota completa;
- registra-se a quantidade de cotas elegíveis;
- o direito constituído fica preservado, sem recálculo retroativo por oscilações posteriores da UMS/MWN;
- valorização posterior não retira cotas já elegíveis;
- desvalorização posterior não aumenta retroativamente a quantidade de cotas já elegíveis.

As oscilações de preço afetam apenas a constituição de novos direitos. Se a UMS valorizar, novos usuários poderão atingir o valor de uma cota com menos UMS; se desvalorizar, precisarão de mais UMS. Direitos anteriormente constituídos permanecem intactos.

A implementação deve registrar a referência aplicada, a fonte, a versão da paridade, o saldo considerado e o timestamp, permitindo reconstrução auditável.

## 9. Fila de preferência e quantidade de cotas

A fila é ordenada pelo timestamp em que cada cota completa se tornou elegível. A prioridade é por posição de cota, não apenas por usuário.

Um MeshWalker elegível para dez cotas possui preferência sobre dez posições; outro elegível para três possui preferência sobre três. A quantidade de cotas completas é considerada juntamente com a ordem temporal.

Exemplo conceitual: se os três primeiros usuários da fila possuírem preferência sobre cinco cotas cada, suas posições precedem as posições dos usuários seguintes. A precedência não se limita a uma cota por pessoa.

O sistema deve manter uma fila auditável, com timestamp, quantidade elegível, posições atendidas, opções exercidas e saldo remanescente.

Critérios para timestamps idênticos, elegibilidade simultânea causada por atualização da cotação e tratamento de eventos concorrentes ainda precisam ser definidos.

## 10. Opção societária ou bônus em UMS

O titular poderá optar entre:
- exercer a prerrogativa de participação societária correspondente às cotas elegíveis, nos termos do instrumento societário aplicável; ou
- renunciar à participação societária e receber bônus em UMS.

A referência econômica é a mesma para cada cota: **€1.463,40**. O beneficiário não recebe uma quantidade fixa e imutável de UMS. A quantidade creditada como bônus será calculada pela equivalência desse valor na cotação/referência aplicável no momento da liquidação do bônus.

A opção poderá ser manifestada a qualquer momento. Se o titular declarar expressamente que não deseja participação societária e escolhe o bônus, o crédito de UMS deverá ocorrer imediatamente após o processamento da opção, segundo a referência aplicável.

A bonificação poderá resultar em quantidade extraordinariamente diferente da referência histórica em UMS quando houver multiplicação ou queda do valor econômico da moeda. O valor de referência por cota permanece €1.463,40; o número de UMS varia.

### 10.1 Exercício parcial

O titular com preferência sobre várias cotas poderá escolher participação societária apenas para parte delas e bônus em UMS para as demais.

Exemplo discutido: três Meshwalkers com preferência sobre cinco cotas cada escolhem converter duas cotas cada em participação societária e recebem bônus em UMS pelas três cotas restantes de cada um.

O exemplo demonstra exercício parcial, mas ainda precisa ser definida a consequência operacional das posições destinadas a bônus: se elas são definitivamente consumidas, liberadas para atendimento de outros usuários ou tratadas por outro mecanismo. Essa regra altera a contagem de cotas ainda disponíveis e não deve ser presumida.

## 11. Prazos e liquidação das opções

Calendário informado pelo responsável:

- **31/03/2027:** encerramento da oferta/aquisição formal; para operações desse dia, confirmação da MeshWave até 23:59:59.
- **02/04/2027:** prazo final para manifestação da opção entre participação societária e bônus em UMS.
- **09/04/2027:** prazo final para entrega da documentação necessária à formalização como acionista.
- **09/04/2027:** Meshwalkers titulares de direitos que não tenham manifestado opção até o prazo terão creditadas as quantidades de UMS correspondentes aos direitos conversíveis, calculadas pela referência aplicável à liquidação.

A inércia até 02/04 caracteriza opção pelo bônus em UMS. O crédito automático dos titulares omissos ocorre em 09/04. A opção expressa pelo bônus pode ser feita antes e gera crédito imediato, conforme §10.

Quem optar por participação societária deve fornecer a documentação necessária até 09/04. A documentação, os critérios de elegibilidade societária e o procedimento de formalização precisam constar do instrumento complementar.

## 12. Relações com a economia MeshWave

A UMS permanece unidade interna de utilidade/contabilização, e MWN é o ativo que circula externamente. O bônus em UMS é crédito na economia interna; não deve ser descrito como transferência externa de UMS.

A referência econômica dinâmica, a paridade inicial, a prevalência de mercado após listagem e o estoque soberano são definidos no [DOM-20 §20](economia-ums-mwn-pouw-liquidez-distribuida.md#20-referencia-economica-dinamica-ums-mwn-e-estoque-soberano-2026-12-06).

A governança de mercado, incluindo a prioridade das ordens de Meshwalkers sobre operações próprias da MeshWave, está no [DOM-21](governanca-mercado-mwn-prioridade-meshwalkers.md).

## 13. Decisões e estado de aprovação

As regras descritas na Parte II são definições conceituais informadas pelo responsável nesta sessão. A persistência neste DOM não significa que:
- o contrato individual já foi revisado para refletir todas as regras;
- os mecanismos de cotação, fila, reserva, numeração e crédito estejam implementados;
- os 0,3% por cota estejam juridicamente assegurados;
- a opção societária, as classes de ações ou a sociedade já estejam formalizadas;
- o procedimento de pagamento/confirmacão esteja operacional;
- a classificação jurídica, regulatória ou tributária esteja validada.

A proposta contratual anterior é fonte histórica relevante, mas deve ser reconciliada com as regras atualizadas deste DOM antes de ser usada como instrumento definitivo.

## 14. Conflitos, lacunas e questões em aberto

| ID | Questão | Impacto | Próxima ação |
|---|---|---|---|
| C-25-01 | A proposta v1.0 prevê atribuição inicial de UMS independente da prerrogativa societária e uma segunda posição adicional de UMS na renúncia; a formulação atual descreve escolha entre participação e bônus por cota | Pode alterar substancialmente o benefício econômico e a apresentação da oferta | Reconciliar expressamente a estrutura anterior com o modelo atualizado |
| C-25-02 | A proposta v1.0 registra 0,3% potencial por unidade, mas declara pendente a forma de assegurar esse direito | Não apresentar como participação garantida antes da definição jurídica | Atualizar instrumento de opção e estrutura societária |
| C-25-03 | Quantidade de 191.085.298 UMS por cota não foi confirmada nesta sessão por fonte de cotação auditável | Evitar tratá-la como valor fixo | Registrar metodologia e snapshot oficial de referência |
| C-25-04 | Critério de prioridade em timestamp idêntico ou elegibilidade simultânea | Pode gerar disputa na fila | Definir desempate objetivo e auditável |
| C-25-05 | Destino das posições para as quais o titular escolhe bônus em UMS no exercício parcial | Altera disponibilidade das cotas para os próximos da fila | Definir se posições são consumidas, liberadas ou tratadas de outra forma |
| C-25-06 | Definir fuso horário oficial, regras de fronteira de segundos e eventual tratamento de comprovante recebido exatamente no limite | Afeta a interpretação dos prazos | Fixar o fuso e o protocolo técnico de timestamp no sistema e no documento |
| C-25-07 | Metodologia de preço/paridade, mercado elegível e conversão cambial | Afeta constituição e liquidação dos direitos | Especificar metodologia no DOM-20 e no instrumento complementar |
| C-25-08 | Documentação, elegibilidade e forma jurídica de ingresso societário | Afeta execução da opção por ações | Definir documentação e procedimento até 09/04/2027 |
| C-25-09 | Mecanismo de reserva, cancelamento automático em T+48h por falta de comprovante e tratamento de transferências fora de T+24h | Afeta concorrência por cotas e integridade da aquisição | Implementar estados separados para prazo de transferência, prazo de comprovante e validação administrativa |
| C-25-10 | Relação entre direito por saldo de UMS e aquisição formal de cota quando as cotas disponíveis são menores que a fila elegível | Afeta exercício e alocação | Definir processamento sequencial, parcial e encerramento da fila |

## 15. Relações com outros documentos

- [DOM-20 — Modelo econômico: PoUW, UMS, MWN e liquidez distribuída](economia-ums-mwn-pouw-liquidez-distribuida.md) — fonte canônica para natureza da UMS, relação econômica MWN/UMS e estoque soberano.
- [DOM-21 — Governança do Mercado MWN — Prioridade dos Meshwalkers](governanca-mercado-mwn-prioridade-meshwalkers.md) — prioridade de usuários no mercado e limites às operações próprias da MeshWave.
- [Proposta contratual PT v1.0](../../docs/contrato_pt/contrato_pt.md) — versão anterior da primeira ronda; preservar como fonte histórica até reconciliação.
- [Índice curatorial](../INDICE_CURATORIAL.md) — localização e status do DOM-25.

## 16. Histórico de versões

| Versão | Data | Alteração | Fonte |
|---|---|---|---|
| 0.1.0 | 2026-12-06 | Consolidação inicial da oferta, aquisição, preferência, fila, referência dinâmica, opção societária/bônus e prazos a partir das definições do responsável | Sessão 2026-12-06; proposta contratual PT v1.0 como fonte histórica |\n| 0.2.0 | 2026-12-06 | Separação dos prazos T+24h para transferência, T+48h para envio do comprovante e até 24h adicionais para confirmação administrativa; confirmação tardia da MeshWave não prejudica o MeshWalker; tolerância discricionária para transferência fora do prazo; cancelamento automático somente por ausência de comprovante no limite | Esclarecimentos do responsável na sessão de 2026-12-06 |

## 17. Próximo passo de curadoria

Reconciliar a proposta contratual PT v1.0 com as definições deste DOM, começando pela divergência entre atribuição inicial de UMS + UMS adicional na renúncia e a estrutura atual de opção societária ou bônus por cota. Em seguida, definir os pontos C-25-04 a C-25-10 antes de redigir o instrumento definitivo. Não alterar o site nem afirmar implementação como parte desta unidade documental.


## 12. Referência EUR, conversão cambial e visualização patrimonial

A unidade de referência econômica da oferta é o euro. A taxa histórica aprovada para a constituição inicial é a PTAX de venda do BACEN de **26/10/2026: R$ 6,1487 por EUR**. A taxa histórica fundamenta a conversão inicial do valor em reais para euros; não cria uma segunda referência cambial independente para UMS.

O valor por cota permanece **€1.463,40**. Para uma operação paga em BRL, o valor em reais deverá ser calculado pela taxa PTAX atualizada aplicável no momento de emissão do documento, usando o serviço cambial compartilhado com a carteira. O documento deve registrar o snapshot da taxa utilizada (valor, fonte, data/hora) e o total em BRL. A taxa congelada vale apenas para aquela operação; não deve ser armazenada como uma cotação corrente paralela da UMS no Supabase.

A mesma referência em EUR alimentará a carteira e eventual dashboard comparativo. O saldo em EUR não se altera pela variação EUR/BRL; a expressão em BRL varia com a taxa cambial. Comparações apresentadas como MWN/ativo ou UMS/ativo serão calculadas matematicamente a partir da relação EUR/ativo, sem criar cotações independentes para cada par.

Enquanto não houver mercado externo efetivo, a referência MWN/EUR será o valor interno registrado no Supabase. Depois de existir mercado efetivo, a cotação observável de mercado será a referência principal, preservando a série histórica e identificando a origem dos dados. Um dashboard futuro poderá comparar o patrimônio referencial com moedas, ouro, petróleo, bolsas e outros ativos, sem implicar liquidez, conversibilidade ou operação financeira.

A separação entre saldo efetivo, referência interna, conversão cambial e simulação comparativa deverá ser explícita na interface e nos documentos da oferta.
