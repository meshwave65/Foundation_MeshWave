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
