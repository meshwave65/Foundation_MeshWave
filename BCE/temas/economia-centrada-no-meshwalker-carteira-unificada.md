# Economia centrada no MeshWalker e carteira unificada por DID

**Tipo:** princípio arquitetural e econômico informado pelo responsável  
**Data de registro:** 2026-11-05  
**Estado:** conceito registrado; atualização conceitual de 2026-12-16; especificação técnica e implementação não verificadas  
**Escopo:** relação entre DID, MeshWalker, nós/equipamentos agregados e contabilização de UMS.

## 1. Princípio central

A unidade econômica operacional da MeshWave é o **MeshWalker identificado por um DID único**, e não cada equipamento ou nó individualmente.

Cada identidade humana ou institucional possui uma carteira lógica unificada vinculada ao seu DID. Um MeshWalker pode agregar N nós/equipamentos — por exemplo, smartphone, PC gamer, servidores ou outros recursos —, mas esses nós não criam carteiras independentes nem exigem que o titular administre saldos separados.

A carteira unificada recebe os créditos e processa as necessidades econômicas de todos os nós associados àquela identidade.

> Nós são unidades operacionais de contribuição e consumo. O DID identifica o MeshWalker. A carteira unificada é a unidade de contabilização econômica.

## 2. Exemplo: nó superavitário e nó consumidor

Considere um MeshWalker que agrega:
- um PC gamer ligado continuamente, oferecendo capacidade significativa de CPU/GPU, armazenamento em vários TB e banda larga à rede;
- um smartphone que utiliza intensamente serviços de streaming e outros recursos, consumindo mais UMS do que produz individualmente.

O PC pode produzir um excedente de UMS enquanto o smartphone apresenta consumo líquido. Como ambos estão associados ao mesmo DID e à mesma carteira, o excedente de um nó cobre contabilmente as necessidades do outro.

Esse equilíbrio ocorre **dentro da carteira unificada**. Não há transferência de UMS entre os nós, porque eles não são titulares econômicos independentes: são recursos operacionais agregados ao mesmo MeshWalker.

O MeshWalker não precisa escolher, mover ou administrar manualmente UMS por equipamento para manter os nós operacionais.

## 3. Identidade, nós e carteira: responsabilidades

| Elemento | Responsabilidade |
|---|---|
| DID | Identificador único do MeshWalker humano ou institucional; não deve duplicar a identidade do titular |
| MeshWalker | Unidade de identidade e titularidade econômica do conjunto agregado |
| Carteira unificada | Consolida créditos, consumo, saldo e obrigações de UMS dos nós associados ao DID |
| Nó/equipamento | Unidade operacional que contribui com recursos, solicita serviços ou consome capacidade |
| Agregação de nós | Associação autorizada de múltiplos equipamentos à mesma identidade e carteira |
| Livro-razão/ledger | Registra eventos de crédito e consumo atribuídos à carteira, preservando a origem operacional do evento |

A identificação de um equipamento ou nó não deve ser confundida com o DID do MeshWalker nem com o identificador da carteira. A associação de um nó à identidade deve ser autorizada e auditável.

## 4. Regra de contabilização

A produção e o consumo são registrados no nível da carteira unificada, mantendo referência ao nó que originou cada evento para fins de medição, auditoria, atribuição e diagnóstico.

Em termos conceituais:
- contribuição útil de qualquer nó associado → crédito na carteira do DID;
- consumo de qualquer nó associado → débito/obrigação na carteira do DID;
- saldo econômico consolidado → resultado agregado dos eventos de todos os nós associados;
- compensação entre nós do mesmo DID → contabilização interna, não transferência entre carteiras.

A associação de titularidade, por si só, não torna uma atividade útil nem remunerável. Os critérios de PoUW, utilidade comprovada, prevenção de demanda artificial e contabilização íntegra continuam aplicáveis.

## 5. Segregação de UMS e movimentações entre carteiras

A carteira unificada não revoga a regra de segregação de UMS:
- a natureza interna da UMS e a vedação de venda ou transferência direta entre participantes seguem a regra canônica do [DOM-24, seção 5 — Natureza e limites da UMS](cooperativa-capacidade-computacional-agentes-ums.md#5-natureza-e-limites-da-ums-no-modelo-cooperativo);
- somente carteiras institucionais/administrativas do sistema, explicitamente autorizadas, podem enviar ou receber UMS em operações permitidas;
- correções, estornos ou modificações de operações devem seguir fluxo administrativo autorizado e auditável, sem migrar UMS diretamente entre carteiras comuns;
- a Genesis é uma carteira institucional do sistema; futuras carteiras institucionais devem ser cadastradas e autorizadas como tais, sem exceções genéricas baseadas apenas em nome ou tipo de operação.

O equilíbrio entre nós pertencentes ao mesmo DID não é uma transferência entre usuários: é o efeito da consolidação de contribuições e consumo em uma única carteira lógica.

## 6. Requisitos arquiteturais derivados

1. **Unicidade da identidade:** um MeshWalker humano ou institucional deve corresponder a um DID único, segundo o método de identidade aprovado.
2. **Carteira por DID:** a carteira lógica é vinculada à identidade, não ao hardware.
3. **Agregação múltipla:** o DID pode associar vários nós, com associação, desassociação e autorização controladas.
4. **Contabilização consolidada:** crédito e consumo dos nós associados afetam o saldo unificado.
5. **Proveniência preservada:** cada evento financeiro conserva identificação do nó, tarefa, tipo de evento e evidência de contribuição/consumo quando aplicável.
6. **Sem carteiras por equipamento:** equipamentos agregados não devem criar carteiras econômicas separadas automaticamente.
7. **Sem transferência comum-para-comum:** o ledger e as funções de movimentação devem impor estruturalmente a proibição de transferência direta entre MeshWalkers comuns.
8. **Operações institucionais autorizadas:** a legitimidade de envio/recebimento de UMS depende da classificação e permissão explícita da carteira institucional.
9. **Atomicidade e idempotência:** operações compostas, como aquisição e bônus, devem ser processadas sem créditos parciais e sem duplicação.
10. **Reconciliação:** saldo consolidado deve ser reconciliável com o histórico de eventos, incluindo ajustes administrativos.

## 7. Distinção entre princípio e implementação

Este documento registra uma definição arquitetural do responsável. Ele não afirma que o modelo de DID único, agregação de nós, carteira unificada, controle de autorização ou ledger já estejam completamente implementados ou verificados.

A especificação técnica deverá definir, entre outros pontos: esquema de associação DID↔nó, gestão de chaves e delegação, autorização de equipamentos, evento contábil de contribuição/consumo, política de nós offline, tratamento de nó desassociado, prevenção de dupla contabilização e operação administrativa de estorno.

## 8. Documentos relacionados

- [Identidade, DIDs e identificador de equipamento](identidade-dids-e-identificador-de-equipamento.md)
- [Modelo econômico da MeshWave: PoUW, UMS, MWN e liquidez distribuída](economia-ums-mwn-pouw-liquidez-distribuida.md)
- [Arquitetura geral e implantação](arquitetura-geral-e-implantacao.md)
- [Registro de decisões curatoriais](../REGISTRO_DECISOES.md)
- [DOM-24 — Cooperativa de capacidade computacional e contribuição voluntária de agentes](cooperativa-capacidade-computacional-agentes-ums.md#3-modelo-conceitual-de-funcionamento) — referência para a relação entre participantes, contribuição de agentes e capacidade coletiva; detalhes permanecem no DOM-24.

## 9. MeshWalker como provedor e consumidor permanente — 2026-12-16

O Meshwalker é sempre, simultaneamente, provedor e consumidor da rede. A contribuição mínima compulsória de pelo menos 1% de armazenamento e 1% de capacidade de processamento pertence à rede e não gera UMS individual. Capacidades voluntárias adicionais podem gerar UMS segundo os critérios PoUW e de aferição.

A carteira unificada por DID consolida os eventos econômicos dos nós associados, preservando a origem de cada contribuição e consumo. Um nó pode ser superavitário e outro consumidor; a condição econômica é consolidada no Meshwalker, sem transformar cada equipamento em titular independente de UMS.

Até mesmo um dispositivo fixo pode consumir UMS ao manter conectividade, anunciar presença e transmitir pacotes, ainda que também ofereça recursos e termine com saldo líquido positivo. A definição completa da parcela mínima, das contribuições voluntárias e dos limites de remuneração está na fonte canônica [DOM-20 §22](economia-ums-mwn-pouw-liquidez-distribuida.md).

**Limite:** esta atualização é conceitual. Não confirma que associação DID↔nós, carteira unificada, medição da parcela mínima, contabilização ou ledger estejam implementados.


## 10. Todos os NECOwalkers são simultaneamente consumidores e contribuintes — nós deficitários e superavitários (2026-12-19)

Não existem duas categorias de usuários, uma de consumidores e outra de contribuintes. **Todo NECOwalker é, ao mesmo tempo, consumidor e contribuinte da MeshWave.** A participação na rede pressupõe consumo de recursos e serviços necessários à própria conexão e operação, mesmo quando o dispositivo parece estar apenas disponibilizando capacidade.

Todo participante contribui, no mínimo, com a parcela compulsória de 1% de armazenamento e 1% de processamento destinada à rede. Essa parcela pertence à rede e não gera UMS individual. Além dela, o participante pode disponibilizar voluntariamente capacidades adicionais, cuja contribuição útil poderá ser reconhecida e remunerada por PoUW.

Mesmo um nó dedicado predominantemente à oferta de recursos consome algo da rede: precisa conectar-se, anunciar e atualizar seus serviços, comunicar sua disponibilidade, participar da coordenação e realizar operações necessárias à validação de suas próprias contribuições. Por isso, não deve ser classificado como exclusivamente contribuinte ou como consumidor zero.

A distinção econômica pertinente ocorre no nível dos nós:

- **Nó deficitário:** o consumo de UMS associado à sua operação supera a remuneração em UMS gerada por suas contribuições úteis.
- **Nó superavitário:** a remuneração em UMS gerada por suas contribuições úteis supera o consumo associado à sua operação.

Um mesmo NECOwalker pode possuir nós deficitários e superavitários simultaneamente. A carteira unificada por DID consolida os créditos e débitos de todos os dispositivos associados; o resultado líquido do conjunto determina se o saldo da carteira aumenta ou diminui. Não há carteiras econômicas independentes por dispositivo nem transferência de UMS entre os nós do mesmo titular.

**Regra central:** todos contribuem e consomem; o que varia é o saldo líquido de cada nó e o resultado consolidado da carteira unificada. “Consumidor” e “contribuinte” não são perfis mutuamente exclusivos de NECOwalker.

O bônus inicial de boas-vindas deve ser compreendido nesse contexto: oferece ao novo participante capacidade operacional inicial para conectar e ativar seus dispositivos, iniciar o consumo e a contribuição e permitir que o resultado econômico consolidado comece a se formar, sem impor uma compra imediata de MWN como condição de entrada.

**Limite:** esta seção consolida o princípio econômico e a classificação conceitual. Não declara implementados o bônus de boas-vindas, a associação de múltiplos dispositivos, a medição individual por nó, a contabilização consolidada ou os mecanismos de PoUW.


### 10.1. Compensação econômica consolidada e excedente monetizável da carteira — 2026-12-19

A consolidação dos créditos e débitos de todos os nós associados ao mesmo DID permite que o resultado superavitário de determinados dispositivos absorva economicamente o consumo deficitário de outros, sem que o titular precise administrar saldos ou realizar transferências entre equipamentos.

Assim, um nó deficitário não precisa, por si só, provocar uma despesa adicional ou interromper sua operação para o titular quando os demais nós da mesma carteira produzem excedentes suficientes para cobrir o consumo consolidado. O que importa é o resultado líquido da carteira unificada, e não o desempenho isolado de cada dispositivo.

Quando, depois de contabilizado o consumo de todos os nós associados, ainda houver excedente de UMS, esse saldo poderá permanecer na carteira ou, observadas as regras de conversibilidade e acesso ao mercado, ser convertido em MWN e vendido. Dessa forma, a contribuição superavitária de alguns dispositivos pode não apenas compensar o custo operacional dos demais, mas também transformar o conjunto de dispositivos em fonte de receita para o titular.

A consolidação é contábil no nível da carteira: não representa transferência de UMS entre nós ou carteiras independentes por equipamento. A origem dos créditos e débitos continua identificável por nó para medição, auditoria e atribuição.

**Regra econômica:** o custo ou resultado econômico relevante para o NECOwalker é o saldo líquido consolidado de sua carteira. Nós deficitários podem ser sustentados pelos excedentes de nós superavitários do mesmo titular; excedentes remanescentes podem constituir saldo acumulado e, se permitido pelas regras vigentes, fonte de receita mediante conversão e venda de MWN.

**Limite:** a possibilidade de conversão e venda depende das regras de conversibilidade, disponibilidade de mercado e demais controles aplicáveis. Esta definição não garante preço, liquidez de mercado ou receita determinada, nem declara esses mecanismos implementados.
