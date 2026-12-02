# Checkpoint — SOFIA: painéis responsivos redimensionáveis

| Campo | Valor |
|---|---|
| Data | 2026-12-02 |
| Tipo | Atualização lateral de conhecimento/decisão; fora da fila de curadoria de fontes |
| Repositório | `meshwave65/Foundation_MeshWave` |
| Branch de destino | `main` |
| Tema canônico | [DOM-08 — SOFIA: interface conversacional e modelo operacional](../temas/sofia-interface-conversacional-e-modelo-operacional.md) |
| Decisão | [DEC-BCE-018](../REGISTRO_DECISOES.md#dec-bce-018--definir-paineis-responsivos-redimensionaveis-da-interface-sofia) |
| Decisão anterior relacionada | [DEC-BCE-017](../REGISTRO_DECISOES.md#dec-bce-017--adotar-a-visao-conversacional-e-as-tres-areas-responsivas-da-sofia) |

## 1. Origem e escopo

Refinamento explícito do responsável em conversa de 2026-12-02 sobre o comportamento responsivo da interface SOFIA. O escopo desta atualização é somente consolidar a geometria e a interação dos três painéis no DOM-08 e nos registros de continuidade. Não houve auditoria do frontend nem alteração de código do SofiaControlPanel.

## 2. Decisão consolidada

A interface possui três painéis adjacentes na ordem fixa **EM → CT → DV**:

- **EM — Esquerda/Menu:** painel de navegação à esquerda.
- **CT — Centro/Texto:** painel de conversação central, que permanece sempre visível.
- **DV — Direita/Voz:** painel de interação por voz à direita.

EM e DV têm abas persistentes e são recolhidos/expandidos independentemente. O recolhimento não sobrepõe outro painel: redimensiona os painéis e transfere ao CT o espaço liberado. A mesma regra vale para desktop e smartphone/PWA, adaptada à largura física disponível. O conteúdo, a sessão e o contexto permanecem preservados.

### Referência geométrica normalizada

Considerando 100 unidades de largura total, cada painel aberto ocupa nominalmente 33 unidades e cada aba lateral recolhida conserva 3 unidades:

| Estado | EM | CT | DV |
|---|---:|---:|---:|
| Todos abertos | 33 | 33 | 33 |
| EM recolhida | 3 | 63 | 33 |
| DV recolhida | 33 | 63 | 3 |
| EM e DV recolhidas | 3 | 94 | 3 |

Os valores 33 são aproximações de 1/3; nos estados com uma lateral recolhida, a representação inteira soma 99. A implementação deverá resolver a fração residual por dimensionamento proporcional/flexível, preservando os valores de referência e a transferência integral do espaço liberado ao CT.

## 3. Efeito sobre o entendimento anterior

A formulação de 2026-12-01 descrevia genericamente áreas que poderiam assumir o primeiro plano no smartphone e uma navegação lateral tipo cortina/drawer. O responsável esclareceu que não se trata de sobreposição nem de substituição de telas: os três painéis permanecem adjacentes, e o centro nunca desaparece. A atualização de DOM-08 v0.2.0 e DEC-BCE-018 torna essa geometria explícita e refina a decisão anterior, sem alterar os princípios de continuidade da mesma sessão e conversa.

## 4. Artefatos BCE atualizados

- `BCE/temas/sofia-interface-conversacional-e-modelo-operacional.md` — DOM-08 v0.2.0; definições EM/CT/DV, regras comuns a desktop e PWA, dimensionamento, abas, transição sem sobreposição e requisitos UX.
- `BCE/REGISTRO_DECISOES.md` — DEC-BCE-018; decisão adotada e relação com DEC-BCE-017.
- `BCE/INDICE_CURATORIAL.md` — estado e resumo do DOM-08 atualizados.
- `BCE/CONTROLE_MESTRE.md` — atualização lateral e checkpoint registrados.

## 5. Classificação e limites

- **Decisão explícita do responsável:** geometria, nomes EM/CT/DV, abas de 3 unidades, transferência de 30 unidades ao CT e ausência de sobreposição.
- **Especificação conceitual:** proporções de referência e comportamento responsivo documentados.
- **Implementação:** não verificada nesta atualização; nenhum código foi alterado.
- **Pendências:** auditar o frontend real antes de planejar implementação; definir larguras mínimas e comportamento em telas extremas sem contrariar a regra de CT sempre visível.

## 6. Continuidade

A atualização é lateral e não altera a fila principal F3.3, o item em andamento ou seu próximo caminho exato. O próximo trabalho de implementação deverá começar por inspeção do frontend atual do SofiaControlPanel, comparando a composição existente com os requisitos UX-02 a UX-10 do DOM-08, sem presumir que drawers existentes satisfaçam o modelo aprovado.

## 7. Publicação

Os commits de cada arquivo atualizado serão registrados após a publicação. Este checkpoint será atualizado com os hashes efetivos e o estado final da branch `main`.
