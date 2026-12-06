# Checkpoint — Isolamento operacional das UMS, pacote MWN e retorno ao tema principal

- **Data:** 2026-12-06
- **Classificação:** atualização lateral conceitual/arquitetural e recontextualização conforme o Protocolo de recontextualização e continuidade.
- **Branch:** `main`
- **Commit-base observado:** `34b610afeb88bdef4725213b4abfe6fb4ae4aecd`
- **Fonte temática canônica:** [DOM-20 §19 — Isolamento operacional das UMS e pacote MWN](../temas/economia-ums-mwn-pouw-liquidez-distribuida.md#19-isolamento-operacional-das-ums-e-pacote-mwn-2026-12-06).
- **Documento relacionado:** [DOM-24 §5 — Natureza e limites da UMS no modelo cooperativo](../temas/cooperativa-capacidade-computacional-agentes-ums.md#5-natureza-e-limites-da-ums-no-modelo-cooperativo).
- **Decisão:** [DEC-BCE-021 — Isolamento operacional das UMS e circulação externa exclusivamente por MWN](../REGISTRO_DECISOES.md#dec-bce-021--isolamento-operacional-das-ums-e-circulacao-externa-exclusivamente-por-mwn).

## 1. Síntese persistida

1. UMS é pessoal e vinculada à carteira individual de cada Meshwalker.
2. Não existe transferência direta de UMS entre carteiras de participantes.
3. UMS permanece no ambiente interno MeshWave: não atravessa a fronteira externa nem circula externamente como UMS.
4. Para transportar capacidade/valor de um titular a outro, a UMS autorizada é convertida em MWN pelo Gateway MW-Ex. O ativo que atravessa a fronteira é MWN — o “pacote” — e não UMS.
5. A eventual reconversão MWN→UMS na carteira de destino depende das funcionalidades e regras efetivamente disponíveis; não foi presumida como automática ou obrigatória. A terminologia é direcional: conversão UMS→MWN; reconversão MWN→UMS.
6. MW-Ex é gateway/corredor técnico, não marketplace interno: não há livro de ofertas, matching, negociação entre participantes ou liquidação financeira de acordos privados. Eventual contraprestação é combinada externamente pelos participantes.
7. A analogia dos quartos de hotel foi incorporada: cada carteira é um quarto; UMS permanece no quarto; MW-Ex é o corredor; MWN é o pacote que pode atravessar o corredor.
8. A formulação histórica de “exchange de fronteira” do DOM-20 §13 foi preservada como arqueologia, mas marcada como superada para descrever o modelo vigente.

## 2. Arquivos e commits

- DOM-20 §5, §9, §13 e §19: `c998ce7591fb7bf348221213ed993be33198e5f8`.
- DOM-24 §5: `a43be643f41e6244cb3875a3a8a64563261de9de`.
- Índice curatorial: `d5351e8a4d1f0105df2325fd9c6c3ed575e8e465`.
- Registro de decisões, DEC-BCE-021: `9949347580b6544b6bfca95ec8f6f220aea68424`.
- Controle mestre e este checkpoint serão registrados em commits próprios após esta atualização.

## 3. Classificação e limites

- **Decisão conceitual/arquitetural expressa pelo responsável:** isolamento de UMS e passagem externa por MWN via MW-Ex.
- **Não verificado nesta atualização:** código de produção, custódia, emissão/queima, taxas, limites, autorização e execução ponta a ponta.
- **Reconversão no destino:** processo MWN→UMS, condicional às funcionalidades e regras vigentes.
- **Fontes brutas:** nenhuma fonte em `KNOWLEDGE/` foi aberta; atualização baseada na clarificação expressa do responsável e na reconciliação dos DOMs já existentes. Não foi necessário criar DOM novo nem abrir lock de contato.

## 4. Recontextualização e retorno ao tema principal

A formulação sobre o isolamento UMS/MWN surgiu como assunto lateral durante a discussão principal e foi persistida na fonte canônica, sem ser transformada em nova frente de implementação.

**Tema principal a retomar na conversa:** preparação da primeira conversa exploratória com o **Velox Group** e mapeamento interno dos cenários de parceria possíveis com a MeshWave. A abordagem deve ser inicialmente de escuta e identificação de convergências, com atenção especial à eventual operação/infraestrutura de carteiras, UMS e MWN, sem transferir ao parceiro a governança econômica da MeshWave.

**Próximo passo conversacional:** retomar a preparação dessa conversa com o Velox Group, partindo da arquitetura econômica agora recontextualizada: UMS interna e isolada; MWN como ativo externo; MW-Ex como gateway, não mercado interno.

**Fila operacional da BCE:** permanece inalterada. O item oficial F3.3/MISSION_0011 continua bloqueado aguardando seleção/aprovação formal de um único caminho físico, conforme o controle mestre. A prioridade de execução SCP registrada no controle também não foi alterada por esta atualização lateral.

## 5. Convenção terminológica registrada

- **Conversão:** UMS→MWN.
- **Reconversão:** MWN→UMS.
- Não usar “conversão de MWN em UMS”, “conversão inversa” ou “conversão de retorno”.
- A analogia do ouro registra que a reconversão é retorno à representação interna, não uma nova criação de UMS.

## 6. Protocolo aplicado

Foi aplicado o [Protocolo de recontextualização e continuidade](../../PROTOCOLO_RECONTEXTUALIZACAO.md): capturar o assunto lateral na fonte canônica, atualizar referências e decisão, registrar checkpoint e retornar explicitamente ao tema principal, sem misturar a atualização conceitual com a fila operacional de curadoria ou com tarefas técnicas do SCP.
