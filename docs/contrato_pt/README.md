# Dossiê contratual MeshWave

Este diretório concentra a documentação versionada para transformar a proposta de investimento MeshWave em um conjunto de documentos informativamente completo e juridicamente revisável.

## Status atual

**Estado:** em revisão — não pronto para assinatura ou captação.  
**Versão de referência:** proposta comercial 1.0, novembro de 2026.  
**Primeiro marco de análise:** 2026-12-03, análise jurídica e regulatória inicial.

A proposta original permanece preservada em [`contrato_pt.md`](./contrato_pt.md) e em [`versoes/2026-11-proposta-original-v1.0.md`](./versoes/2026-11-proposta-original-v1.0.md). Ela não deve ser alterada diretamente durante a revisão.

## Estrutura

- [`analises/`](./analises/) — análises, pareceres de triagem e relatórios de revisão.
- [`artefatos/`](./artefatos/) — especificações e rascunhos controlados de cada documento necessário.
- [`versoes/`](./versoes/) — cópias imutáveis das versões de referência e snapshots publicados.
- [`decisoes/`](./decisoes/) — decisões de escopo, bloqueios e aprovações pendentes.
- [`diagramas/`](./diagramas/) — fontes Mermaid e imagens renderizadas dos fluxos documentais.

### Novos artefatos de consolidação — 2026-12-04

- [`BCE/temas/tese-patrimonial-pouw-genesis-e-capitalizacao-investidores-v0.2.md`](../../BCE/temas/tese-patrimonial-pouw-genesis-e-capitalizacao-investidores-v0.2.md) — DOM-25 atualizado: capital social de €50.000, integralização diferida do fundador e separação entre UMS, opção e sociedade.
- [`artefatos/01-especificacao-direito-0-3-v0.3.md`](./artefatos/01-especificacao-direito-0-3-v0.3.md) — opção condicionada de 0,3% por unidade.
- [`artefatos/02-especificacao-classes-acoes-v0.3.md`](./artefatos/02-especificacao-classes-acoes-v0.3.md) — Classes A/B e responsabilidade de integralização.
- [`artefatos/03-especificacao-ums-v0.3.md`](./artefatos/03-especificacao-ums-v0.3.md) — UMS separada de ações e MWN.
- [`artefatos/06-instrumento-contribuicao-ums-opcao-societaria-v0.1.md`](./artefatos/06-instrumento-contribuicao-ums-opcao-societaria-v0.1.md) — minuta preliminar do instrumento-base.
- [`artefatos/07-matriz-operacional-contribuicao-opcao-eventos-v0.1.md`](./artefatos/07-matriz-operacional-contribuicao-opcao-eventos-v0.1.md) — matriz dos três blocos operacionais.

## Visão visual

O mapa abaixo mostra as dependências entre a proposta, os documentos societários, a UMS e os gates de revisão:

![Mapa de dependências do dossiê contratual](./diagramas/mapa-dependencias-v0.1.png)

O fluxo seguinte mostra quando um artefato permanece bloqueado e quando pode avançar para revisão externa e assinatura:

![Gate de publicação da proposta revisada](./diagramas/gate-publicacao-v0.1.png)

## Ordem recomendada de trabalho

1. Resolver a identificação do emissor, a jurisdição e a natureza da captação.
2. Fechar a especificação dos 0,3% e o cap table de referência.
3. Fechar os direitos das Classes A e B no estatuto e no acordo de acionistas.
4. Classificar a UMS e decidir se ela permanece nesta ronda.
5. Realizar due diligence técnica, patrimonial, societária, fiscal e regulatória.
6. Redigir a proposta comercial revisada, o contrato individual e os instrumentos societários.
7. Fazer revisão jurídica externa antes de qualquer assinatura, publicidade de oferta ou recebimento.

## Regra de versionamento

Cada artefato deve conter versão, data, estado, responsável pela próxima ação e lista de mudanças. Versões publicadas não devem ser sobrescritas; uma alteração cria novo arquivo ou novo commit. As versões `v0.2` dos arquivos em [`artefatos/`](./artefatos/) são os documentos de trabalho para as respostas do promotor. Elas contêm blocos identificados como **PROMOTOR — OBSERVAÇÃO EM CAIXA ALTA**; escreva diretamente nesses blocos, sem criar um arquivo separado de respostas. A versão `v0.1` permanece como histórico.

## Legenda de estados

- **DRAFT:** rascunho de trabalho.
- **REVIEW:** aguardando revisão jurídica, técnica ou financeira.
- **BLOCKED:** não pode avançar sem uma decisão ou evidência.
- **APPROVED:** aprovado para integrar uma versão consolidada, sem significar aprovação legal externa.
- **ARCHIVED:** preservado apenas para histórico.

## Proveniência

A análise inicial foi preparada a partir do conteúdo publicado no repositório em `docs/contrato_pt/contrato_pt.md`, da legislação portuguesa e de fontes oficiais europeias consultadas em 03/12/2026. As fontes estão registradas no relatório de análise e devem ser reconfirmadas antes da assinatura.
