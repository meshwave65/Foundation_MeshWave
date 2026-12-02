# Checkpoint — comparação VeloxCoin e UMS

**Data:** 2026-12-02  
**Escopo:** atualização documental lateral solicitada pelo responsável; comparação de referência externa com o modelo econômico MeshWave.  
**Repositório:** `meshwave65/Foundation_MeshWave`  
**Branch:** `docs/veloxcoin-ums-comparativo-2026-12-02`  
**Commit-base:** `a8b44fd61d8404bd988f57eb4a0d1200223504c2`

## Objetivo e resultado

Analisar o whitepaper VeloxCoin e registrar paralelos, diferenças e componentes que podem ser avaliados no desenvolvimento da UMS, sem copiar o modelo de token da Velox.

Fonte examinada: [Whitepaper oficial VeloxCoin](https://veloxgroup.app/veloxcoin/whitepaper/), versão 1.2, publicada em 2026-11-29. SHA-256 do PDF publicado no site: `34684ab202ff548fdb183d60ffd3a82c22e48f6b92619eb6dd3c4d9506f28b1e`. A análise trata o whitepaper como declaração do projeto; não houve auditoria independente de contratos, carteiras ou dados on-chain.

## Síntese curada

- A VLX é descrita como token ERC-20 na Polygon, oferta fixa de 1 bilhão, sem função de mint, administrador ou proxy; o whitepaper também descreve VeloxLock, carteira não custodial, alocações públicas e integração de pagamentos entre aplicativos.
- A UMS permanece unidade interna de contabilização e pagamento, reconhecida por PoUW; não é token ERC-20 nem ativo livremente transferível.
- O princípio de uma unidade comum e a disciplina de transparência são paralelos úteis.
- Carteira, locks, autorizações por assinatura, publicação de alocações/endereço e versionamento de whitepaper podem ser avaliados para componentes apropriados, principalmente MWN e incentivos, não como conversão da UMS em token.
- Não importar para UMS oferta fixa pré-mintada, transferibilidade direta, desconto de 15%, percentuais de distribuição VLX ou ausência absoluta de governança.
- A arquitetura a preservar separa ledger UMS, ativo MWN e gateway MWX. Entrada externa: ativo externo → MWN → UMS; saída: UMS → MWN. Nenhum token de terceiro converte diretamente em UMS.
- A Velox pode ser avaliada como provedora/parceira: serviços integrados seriam cotados e pagos em UMS; eventual saída de valor ocorre pelo fluxo MWX/MWN, sujeito às regras e validações aplicáveis.

## Arquivos alterados

1. `BCE/temas/economia-ums-mwn-pouw-liquidez-distribuida.md` — nova seção 19 com análise comparativa e recomendações.
2. `BCE/INDICE_CURATORIAL.md` — referência para localizar a seção 19.
3. `BCE/CONTROLE_MESTRE.md` — atualização lateral; fila principal F3.3/MISSION_0030 preservada.
4. Este checkpoint.

## Decisões e limites

Nenhuma decisão de adoção da VLX, alteração de regra monetária, definição de supply MWN, escolha de blockchain, implementação de ledger ou integração comercial foi tomada. Não foi criado registro de decisão novo porque o resultado é análise comparativa/recomendação, não aprovação de arquitetura. Não foram alterados contratos, código, banco, carteiras ou serviços.

## Validação e publicação

- Alterações realizadas por GitHub API na branch dedicada, partindo do commit-base acima.
- PR documental #1 aberto: https://github.com/meshwave65/Foundation_MeshWave/pull/1.
- Comparação `main...branch`: 4 commits antes da abertura do PR, 4 arquivos, 121 inserções e nenhuma exclusão; `behind 0`. O PR foi reconsultado e reportou `mergeable: true`.
- A branch/PR ainda não foi incorporada a `main`; nenhuma publicação em `main` é declarada.
- Fila de curadoria F3.3 e MISSION_0030 permanecem inalteradas.
- Próximo passo único: revisão e merge do PR #1 para incorporar o registro à `main`.
