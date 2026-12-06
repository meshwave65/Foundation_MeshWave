# Checkpoint — Oferta Genesis UMS e consolidação econômica UMS/MWN

- **Data:** 2026-12-06
- **Tipo:** persistência de formulações laterais e decisões conceituais; sem auditoria de implementação.
- **Repositório canônico:** `meshwave65/Foundation_MeshWave`, branch `main`.
- **Base Git confirmada antes da atualização:** `6d8ca250105c6939e3e5ad30e630c46395ee1d61`.
- **Tarefa principal interrompida:** estruturar a oferta Genesis UMS no conteúdo da aba existente **Investidores** do site oficial, reordenando a página para iniciar pela oferta, inserir CTA de aquisição no final da oferta e preservar/aprimorar o material ROB/MWN existente depois dela. Repositório de execução: `meshwave65/newsite`. Nenhuma alteração foi feita no site nesta unidade.
- **Formulações laterais persistidas:**
  - DOM-20 §20: UMS como unidade interna sem valor fiduciário independente; relação econômica derivada de MWN; paridade inicial 1.000 UMS = 1 MWN sujeita à auditoria; referência de mercado prevalece após listagem; estoque soberano como amortecedor.
  - DOM-21 §10: estoque soberano não afasta a prioridade das ordens de Meshwalkers sobre operações próprias da MeshWave.
  - DOM-25: oferta limitada a 100 cotas, aquisição numerada e confirmada, preferência condicionada por saldo UMS, fila por timestamp e quantidade, opção societária ou bônus, prazos de 31/03, 02/04 e 09/04/2027.
  - DEC-BCE-022: registro das definições conceituais e limites.
- **Conflitos e pendências preservados:** diferença entre a proposta contratual v1.0 (atribuição inicial de UMS independente mais UMS adicional na renúncia) e a estrutura atual de opção societária ou bônus; destino das posições exercidas como bônus em casos parciais; desempate de timestamps; fórmula e fonte da cotação; marcos do prazo de 24 horas; reserva temporária; documentação societária.
- **Fontes documentais consultadas:** `BCE/INDICE_CURATORIAL.md`, `BCE/CONTROLE_MESTRE.md`, `BCE/REGISTRO_DECISOES.md`, `BCE/ORIENTACAO_AGENTES.md`, `PROTOCOLO_RECONTEXTUALIZACAO.md`, `AGENTS.md`, `skills/meshwave-bce-curation/SKILL.md`, DOM-20, DOM-21, template de DOM e `docs/contrato_pt/contrato_pt.md`.
- **Fontes brutas em KNOWLEDGE:** nenhuma foi aberta; não houve necessidade de claim/lock nesta atualização documental lateral.
- **Último passo concluído:** publicação das atualizações temáticas, índice, decisão, controle e checkpoint (commits a registrar após confirmação).
- **Retorno obrigatório à tarefa principal:** aplicar o protocolo `PROTOCOLO_RECONTEXTUALIZACAO.md`: reabrir o contexto de `meshwave65/newsite`, confirmar branch/commit e estado atual de `src/pages/InvestorMaterialPage.jsx`, CSS, rota e navegação; então retomar a estruturação da oferta no início da aba existente Investidores, com CTA de aquisição numerada ao fim da oferta, sem criar nova aba e sem alterar o escopo por conta própria.
- **Próximo passo único:** recontextualizar a tarefa do site em `meshwave65/newsite` e verificar o estado publicado antes de editar qualquer arquivo.


## 7. Complemento — referência EUR e dashboard comparativo (2026-12-06)

O responsável definiu o EUR como referência econômica única da relação MWN/UMS. A taxa histórica aprovada para a constituição inicial é a PTAX de venda BACEN de 26/10/2026, R$ 6,1487/EUR. BRL e outras moedas serão expressões cambiais derivadas da referência EUR, não cotações independentes da UMS. Página Genesis e carteira deverão compartilhar a mesma fonte/serviço cambial; cada operação de aquisição registrará um snapshot da taxa utilizada, sem criar cotação corrente paralela no Supabase.

O cálculo comparativo será EUR/ativo. A interface poderá apresentar o resultado sob a perspectiva do patrimônio do MeshWalker como MWN/ativo ou UMS/ativo. Antes de mercado externo, a referência MWN será o valor registrado no Supabase; após mercado efetivo, prevalecerá a cotação observável, preservando a série histórica e a origem dos dados. Um dashboard futuro poderá comparar saldos referenciais com moedas, ouro, petróleo, bolsas e outros ativos, sem representar operação financeira, liquidez ou garantia de conversibilidade.

**Retomada de implementação:** continuar em `meshwave65/newsite`, branch `main`, pela página existente `/investidores`, inserindo Genesis UMS antes do material ROB/MWN, preservando o documento existente e investigando o fluxo real de aquisição/pagamento antes de alterar backend.
