# Relatório — Definição do ciclo de conhecimento por MeshWalker

## Metadados

| Campo | Valor |
|---|---|
| Data | 2026-11-28 |
| Tipo | Registro de definição arquitetural |
| Estado | Definições consolidadas; implementação a verificar |
| DOM principal | DOM-07 — Persistência, memória e bases de conhecimento |
| Repositório | `meshwave65/Foundation_MeshWave` |
| Artefatos associados | DOM-07 e `BCE/artefatos/Ciclo de Conhecimento do MeshWalker.png` |

## 1. Objetivo

Registrar as definições sobre o papel do SWE, a separação SWE/SCP, a distinção entre extrações externas transitórias e artefatos internos permanentes, e a propriedade individual das BCEs por MeshWalker.

## 2. Definições consolidadas

### 2.1 Uma BCE por MeshWalker

O SOFIA cria e mantém BCEs individuais. Não existe uma BCE global da MeshWave que agregue automaticamente o conhecimento de todos os participantes.

Cada pessoa, corporação e a própria MeshWave constitui um MeshWalker com identidade, contexto, BBC interna e BCE próprias. Corporações são usuários corporativos, não apenas departamentos ou coleções de usuários individuais.

### 2.2 SWE: extração externa transitória

O SWE é o módulo que permite extrair conteúdo externo ao SOFIA e disponibilizá-lo à curadoria. Suas fontes incluem interações com outras IAs, conversas em redes sociais, e-mails, transcrições, arquivos originais de videoconferências, gravações/transcrições de ligações e outros arquivos/conteúdos escolhidos pelo MeshWalker.

A extração é uma cópia temporária de trabalho. Como o conteúdo original permanece em fontes externas, não faz sentido duplicar indefinidamente todo esse material por padrão. Após o Curador concluir o processamento e a atualização da BCE estar efetivamente persistida e validada, a cópia transitória pode ser eliminada.

Se houver falha, processamento parcial ou ausência de confirmação da persistência da BCE, o conteúdo não pode ser descartado. Deve permanecer disponível para retry/reconciliação.

### 2.3 Retenção externa adicional é serviço opcional

Backup, redundância, arquivamento e retenção prolongada de extrações podem ser oferecidos como serviços adicionais ao MeshWalker. Não fazem parte do ciclo natural do SOFIA, cuja finalidade é criar e gerir a BCE, e não manter cópias permanentes de fontes externas.

Esses serviços exigem política explícita e não devem ser presumidos como comportamento padrão do SWE.

### 2.4 SCP e BBC interna: preservação

A regra é diferente para os artefatos produzidos internamente pelo SOFIA, seus agentes e missões. Eles integram a estrutura de conhecimento e a história operacional do MeshWalker.

TR, BP, FR, FOR, OR, CHECKPOINT, HANDOFF, relatórios, código, imagens e demais entregáveis internos devem permanecer preservados, com metadados, proveniência, autoria, relações e histórico auditável. A curadoria não autoriza a eliminação desses originais.

### 2.5 Curador: atualização individual e isolamento

O Curador processa tanto conteúdos externos entregues pelo SWE quanto artefatos internos registrados na BBC interna. Em ambos os casos, atualiza a BCE do MeshWalker proprietário.

A infraestrutura pode ser compartilhada, mas a propriedade e o escopo de acesso não. Não há consolidação automática entre BCEs. Compartilhamento ou federação de conhecimento exige autorização explícita.

## 3. Dois ciclos de vida

**Ciclo externo:** fonte original → SWE (captura temporária) → Curador → BCE do MeshWalker → confirmação de persistência → descarte da cópia extraída.

**Ciclo interno:** SOFIA/agentes/missões → SCP → BBC interna (preservação permanente e auditável) → Curador → BCE do MeshWalker. Os artefatos internos permanecem preservados após a curadoria.

O infográfico associado representa os dois fluxos e a separação por identidade.

## 4. Matriz de responsabilidades

| Responsabilidade | SWE | SCP | Curador |
|---|---|---|---|
| Captura externa | Responsável | Não é função básica | Consome |
| Retenção transitória | Responsável | Não absorve por padrão | Durante processamento |
| Missões e agentes | — | Responsável | Consome/participa |
| Artefatos internos | — | Persistência e gestão | Consome |
| Atualização da BCE | Entrega insumo | Entrega insumo interno | Responsável |
| Confirmação para descarte externo | Executa após confirmação | — | Emite confirmação verificável |
| Retenção adicional externa | Opcional | Pode orquestrar serviço contratado | — |

## 5. Requisitos e salvaguardas

1. Identificar o MeshWalker proprietário antes da curadoria.
2. Preservar esse vínculo em filas, lotes, jobs, registros e confirmações.
3. Processar lotes completos e evitar triggers redundantes por arquivo individual.
4. Confirmar a persistência da BCE antes do descarte da extração.
5. Manter conteúdo temporário em caso de falha ou resultado parcial.
6. Registrar proveniência e evidência de processamento/descarte sem reter indefinidamente a cópia externa.
7. Preservar os originais internos e sua trilha auditável.
8. Não compartilhar nem consolidar BCEs sem autorização.
9. Manter SWE e SCP independentes quanto a responsabilidade e ciclo de vida.
10. Tratar backup/redundância externa como serviço opcional com política explícita.

## 6. Impacto na auditoria técnica

A auditoria SWE–SCP–Curador deve avaliar três domínios separados:

- **SWE:** ingestão, propriedade, temporariedade, lotes, entrega, confirmação e descarte.
- **SCP/BBC interna:** persistência permanente, proveniência, integridade, histórico e recuperação de artefatos internos.
- **Curador/BCE:** isolamento por MeshWalker, processamento completo, atualização persistida e confirmação segura para descarte.

Não se deve converter o bucket transitório do SWE em repositório permanente do SCP, nem fazer o ciclo de persistência interna depender da retenção do SWE. A arquitetura real de buckets, tabelas, triggers e políticas ainda precisa ser confrontada com código e configuração existentes.

## 7. Estado da decisão

As definições acima foram explicitadas pelo responsável e consolidadas no DOM-07 v0.1.0. Este registro é conceitual/normativo; não afirma que a implementação esteja concluída ou validada.

O DOM-07 passa a ser o documento temático de referência para persistência e bases de conhecimento, substituindo a condição anterior de documento pendente no índice curatorial.

## 8. Arquivos publicados

- `BCE/temas/persistencia-memoria-e-base-vetorial.md` — DOM-07 v0.1.0.
- `BCE/artefatos/ciclo-conhecimento-meshwalker.svg` — infográfico vetorial.
- `BCE/sessoes/2026-11-28_definicao-ciclo-conhecimento-swe-scp-bbc-bce.md` — este relatório.
- `BCE/INDICE_CURATORIAL.md` — atualizado para reconhecer o DOM-07.



## 9. Correção da referência visual e padrão de persistência

A referência visual canônica desta definição é agora:

- `BCE/artefatos/Ciclo de Conhecimento do MeshWalker.png` — PNG original apresentado na conversa e posteriormente salvo no repositório.

O SVG simplificado anteriormente publicado não corresponde à imagem apresentada na conversa e, por isso, não deve ser tratado como o artefato original nem como referência concorrente.

Fica registrado como padrão geral para o ecossistema MeshWave/SOFIA que todo artefato apresentado como resultado na conversa deve ser persistido em sua forma original no destino canônico, com vínculo documental e verificação de recuperação. Derivados devem ser identificados como derivados; não podem substituir silenciosamente o original. A conclusão de uma atividade que produza arquivos depende da persistência efetiva e verificável desses arquivos. Se isso não for possível, a limitação deve ser declarada e a atividade não pode ser apresentada como integralmente concluída.

A regra foi incorporada ao DOM-07, seção 12. O PNG foi localizado no caminho informado pelo responsável no branch `main`; a leitura binária integral e a comparação SHA-256 entre a cópia apresentada na conversa e a cópia do GitHub não foram executadas nesta atualização.
