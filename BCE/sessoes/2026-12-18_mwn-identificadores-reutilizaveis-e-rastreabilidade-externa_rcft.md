# RCFT — Gateway MWN: identificadores reutilizáveis e rastreabilidade externa

## Identificação
- **Frente de trabalho principal:** evolução do Gateway no simulador MWN/UMS.
- **Projeto/repositório:** `meshwave65/mwc-ums-sim`.
- **Branch de referência:** `main`.
- **Commit remoto verificado:** `ef4c641b7c28a99a4d8d51a36865c5f33bf3b312` — `fix: separate reconversion financial accounting`.
- **Data do registro:** 2026-12-18.
- **Registro:** contexto inicial criado antes da atualização temática da BCE, conforme §10 do PROTOCOLO_RECONTEXTUALIZACAO.md.

## Tarefa principal — não confundir com a discussão lateral
Prosseguir com a evolução incremental do Gateway no simulador, após a auditoria já realizada do estado atual de MINT/BURN e da cadeia Ethereum_sim. O foco permanece em materializar o fluxo operacional já definido para Gateway → Ethereum_sim → persistência, sem ampliar o escopo para novas funcionalidades conceituais.

### Estado técnico conhecido na interrupção
Auditoria do repositório `mwc-ums-sim` realizada anteriormente, sem alterações de código após o PR #5:
- UMS→MWN ainda é tratado pelo motor como se gerasse MINT na Ethereum_sim, em desacordo com a separação conceitual mais recente.
- O fluxo atual deriva transações Ethereum_sim de `state.ethereumTransactions`; não há fila independente de ordens externas executadas.
- A cadeia Ethereum_sim registra MINT, mas não implementa BURN.
- Não existe ledger interno do Gateway com identificadores individuais e eventos MINT/BURN.
- Persistência de cadeias usa a fila existente do Supabase; o envio depende de autenticação no App.
- A auditoria foi somente leitura; nenhum código, branch ou PR foi alterado após o PR #5.

### Próximo passo da tarefa principal
Retomar a implementação do ledger interno do Gateway, começando pelo desenho mínimo necessário para substituir o comportamento atual de UMS→MWN como MINT externo. Não iniciar monitoramento externo, integração com exchanges, MW-Ex, transferências ou outras possibilidades discutidas lateralmente.

## Formulações laterais preservadas nesta sessão
**Classificação geral: hipóteses e possibilidades conceituais em discussão. Não são definições aprovadas, requisitos, decisões arquiteturais nem autorização de implementação.**

1. **Pool de identificadores internos reutilizáveis**
   - UMS representa saldo agregado em carteira e não exige identificador unitário.
   - Ao converter UMS em MWN interna, o Gateway atribuiria um identificador único à unidade MWN.
   - Após BURN interno de reconversão, o identificador não seria apagado: ficaria sem atribuição e disponível para reutilização.
   - Na criação de MWN, o Gateway procuraria primeiro identificadores livres e só criaria novos quando não houvesse disponíveis.
   - A ordem de escolha entre identificadores livres foi considerada indiferente pelo responsável; FIFO não é requisito.

2. **Independência entre identificador interno e representação externa**
   - Na materialização externa, a hipótese é executar BURN da representação interna e MINT na Ethereum.
   - O identificador interno seria liberado nesse momento, sem permanecer reservado durante a circulação externa.
   - Uma MWN que retorne da Ethereum ao Gateway poderia receber qualquer identificador interno livre; não precisaria recuperar o identificador que possuía antes da saída.
   - Portanto, o identificador interno seria uma referência operacional reutilizável do Gateway, não uma identidade permanente do ativo externo.

3. **Histórico de atribuições e operações**
   - A liberação/reutilização do identificador não apagaria o histórico.
   - Atribuições sucessivas e operações MINT/BURN poderiam manter metadados próprios, associados ao identificador e à operação correspondente.
   - A separação entre cadastro do identificador, períodos de atribuição e eventos operacionais foi discutida como possibilidade, não como esquema aprovado.

4. **Rastreabilidade externa e conciliação**
   - Foi levantada a possibilidade de acompanhar a circulação externa de um ativo e conciliar o histórico esperado pelo Gateway com movimentações observáveis na blockchain.
   - Metadados candidatos discutidos: identificador público do ativo (quando individualizado), hash da transação, endereços de origem/destino, número do bloco, timestamp e referência à operação autorizadora.
   - O objetivo hipotético seria detectar movimentações inesperadas ou inconsistências de trajetória.
   - Não se decidiu se o acompanhamento seria contínuo ou apenas acionado no retorno ao Gateway.
   - Não se definiu mecanismo de identificação de exchanges nem se presumiu que todos os ativos públicos sejam individualizados.

5. **Eficiência de recursos**
   - Motivação: reduzir criação redundante de identificadores e limitar o conjunto interno ao necessário para a quantidade simultânea de MWN atribuídas, reutilizando os identificadores liberados.
   - A hipótese de um identificador por determinada quantidade fixa de UMS (ex.: 1.000) foi mencionada apenas como exemplo e não foi validada.
   - Reutilização do cadastro não elimina o crescimento legítimo do histórico de operações; evitar duplicação de metadados foi apontado como possibilidade adicional.

## Limites e questões em aberto
- Não foi validada a viabilidade técnica do modelo em relação ao padrão de token/contrato que venha a representar MWN na Ethereum.
- Não foi definido se a MWN externa é fungível ou individualizada, nem como reconciliar unidades em custódia agregada.
- Não foram definidos esquema de dados, política de retenção, indexação, monitoramento, frequência de consulta ou mecanismo de prova.
- Nenhuma das hipóteses acima deve alterar o próximo passo da tarefa principal sem nova orientação explícita.

## Mapa de persistência BCE
- Fonte temática canônica identificada: `Foundation_MeshWave/BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` (DOM-20), pois já cobre UMS, MWN, Gateway e materialização Ethereum.
- Índice curatorial a atualizar: `BCE/INDICE_CURATORIAL.md`.
- Controle/checkpoint a atualizar: `BCE/CONTROLE_MESTRE.md` e este RCFT, após confirmação das referências e commits.
- Não criar novo DOM nem nova decisão formal: o conteúdo permanece exploratório e o DOM-20 é o destino canônico adequado.

## Retomada
Após a atualização documental, retornar à tarefa principal no repositório `mwc-ums-sim`: implementar incrementalmente o ledger interno do Gateway conforme as regras operacionais já explicitamente definidas antes desta discussão lateral. Antes de alterar código, conferir novamente o estado real de `main` e os arquivos relevantes.

## Complemento após persistência BCE

### Artefatos efetivamente publicados
- **DOM-20 §27:** `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` — hipóteses exploratórias registradas; commit `66362092ab6a0adb6551b38f50d46e88932d6639`.
- **Índice curatorial:** `BCE/INDICE_CURATORIAL.md` — DOM-20 atualizado para referenciar §27 e sua classificação exploratória; commit `71ac82b79a9e25f31d2a141313be6a26e8ecc6c4`.
- **Controle mestre:** `BCE/CONTROLE_MESTRE.md` — atualização lateral registrada, tarefa principal preservada; commit `fc806af31911532124b457cee391572dcde012f9`.
- **RCFT inicial:** commit `24a1326ba1fbf3f4a240253abe975de7565e84a3`; este complemento documenta as referências publicadas.

### Estado de publicação e retorno
- Os quatro arquivos foram gravados na branch `main` do repositório `meshwave65/Foundation_MeshWave`.
- Nenhuma decisão formal foi adicionada ao Registro de Decisões, pois o conteúdo permanece hipotético.
- Nenhum código ou infraestrutura do simulador foi alterado.
- **Frente principal retomada:** `meshwave65/mwc-ums-sim`, branch `main`; commit observado na consulta inicial `ef4c641b7c28a99a4d8d51a36865c5f33bf3b312`.
- **Próximo passo:** retomar a implementação incremental do ledger interno do Gateway, conferindo novamente o estado remoto e os arquivos relevantes antes de qualquer alteração.


## Verificação da retomada da tarefa principal — 2026-12-18

- Estado remoto do simulador conferido novamente: `meshwave65/mwc-ums-sim/main` permanece em `ef4c641b7c28a99a4d8d51a36865c5f33bf3b312`.
- Branch de trabalho criada a partir dessa `main`: `feature/gateway-internal-ledger`.
- Nenhum arquivo do simulador foi alterado nesta retomada; a branch está preparada, ainda sem commits de implementação.
- A proposta exploratória registrada na §27 do DOM-20 não será tratada como regra de implementação. A tarefa principal deve seguir as regras operacionais previamente estabelecidas, até que o responsável aprove uma revisão conceitual.
- Próxima ação única: implementar e testar o ledger interno do Gateway na branch criada, sem adicionar externalização, monitoramento de circulação ou reutilização de identificadores provenientes apenas da hipótese lateral.


## Progresso da retomada — implementação em revisão

- **Branch:** `feature/gateway-internal-ledger`.
- **PR aberto:** [#6 — feat: add internal Gateway MWN ledger](https://github.com/meshwave65/mwc-ums-sim/pull/6).
- **Head:** `539a10a9a962187625a5b88175799bf4a23aa064`.
- **Alterações:** conversão UMS→MWN passou a gerar MINT interno no Gateway; cada unidade recebe ID interno único; reconversão gera BURN interno e remove as unidades ativas correspondentes; eventos e IDs entram nos blocos MWBlockchain; Ethereum_sim não recebe MINT durante conversão interna e continua validando MINT externo por ordem explícita.
- **Persistência:** reutilizado o pipeline existente da MWBlockchain/Supabase; nenhum schema novo.
- **Testes:** atualizados para cobrir MINT interno, BURN, correspondência entre IDs criados/queimados/ativos e validação independente de MINT externo.
- **CI:** workflow `50382083827` estava `queued` na última consulta. Resultado ainda não confirmado.
- **Integração/deploy:** PR não integrado; nenhum deploy manual ou alteração de produção.
- **Limite de escopo:** pool de IDs reutilizáveis e rastreabilidade de movimentações externas continuam apenas hipóteses do DOM-20 §27; não foram implementados.
- **Próximo passo único:** obter o resultado do CI do PR #6 e corrigir qualquer falha antes de integrar.


## Resultado final da implementação — 2026-12-18

- **PR #6:** https://github.com/meshwave65/mwc-ums-sim/pull/6 — MERGED.
- **Commit em `main`:** `9f94f1ccce1be8d1a54a7d6622c1064dad10ab5a`.
- **CI:** workflow `50382083827` concluído com sucesso; etapas Build e Regression tests aprovadas.
- **Deploy automático:** Vercel `neco-gateway-sim`, target `production`, estado `READY`, commit SHA conferido; URL https://neco-gateway-sim.vercel.app/.
- **Resultado técnico:** UMS→MWN agora cria MINT interno no Gateway e IDs únicos por unidade; MWN→UMS consome unidades ativas e registra BURN interno; eventos e referências dos IDs entram na MWBlockchain e seguem pelo pipeline de persistência já existente. Ethereum_sim não recebe MINT na conversão interna e continua aceitando MINT externo por ordem explícita.
- **Economia:** testes de regressão preservaram a projeção econômica e a contabilização BRL existentes.
- **Hipóteses do DOM-20 §27:** continuam exclusivamente conceituais; pool de IDs reutilizáveis e monitoramento/rastreabilidade externa não foram implementados.
- **Estado da tarefa:** etapa do ledger interno concluída e integrada. Próxima evolução deve começar por nova auditoria do estado real de `main` e permanecer dentro do próximo escopo já definido, sem puxar as hipóteses laterais automaticamente.
