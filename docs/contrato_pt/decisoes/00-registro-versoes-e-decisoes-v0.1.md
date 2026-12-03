---
artifact: registro-versoes-e-decisoes
version: 0.1
status: DRAFT
created: 2026-12-03
---

# Registro de versões e decisões

## Convenção

- `v0.x`: rascunho ainda não liberado para assinatura.
- `v1.x`: documento revisado internamente, aguardando ou incorporando revisão externa.
- `v2.x+`: alterações posteriores após decisão formal.
- Nunca substituir uma versão publicada; criar novo arquivo e registrar o motivo.

## Snapshot inicial

| Data | Artefato | Versão | Estado | Mudança |
|---|---|---:|---|---|
| 2026-11 | Proposta comercial original | 1.0 | ARCHIVED | Documento-fonte preservado |
| 2026-12-03 | Análise jurídica/regulatória inicial | 1.0 | REVIEW | Identificados três bloqueios jurídicos |
| 2026-12-03 | Matriz de requisitos | 0.1 | DRAFT | Criado controle de saída |
| 2026-12-03 | Especificação 0,3% | 0.1 | BLOCKED | Requisitos para tornar o direito determinável |
| 2026-12-03 | Classes A/B | 0.1 | BLOCKED | Direitos estatutários e contratuais pendentes |
| 2026-12-03 | UMS | 0.1 | BLOCKED | Classificação e fórmula pendentes |
| 2026-12-03 | Due diligence | 0.1 | DRAFT | Checklist inicial |
| 2026-12-03 | Contrato individual | 0.1 | DRAFT | Template não assinável |

## Decisões pendentes

| ID | Decisão | Dono | Prazo | Estado |
|---|---|---|---|---|
| D-01 | Confirmar jurisdição e entidade emissora | Promotor + advogado | a definir | OPEN |
| D-02 | Fixar base do 0,3% e política de diluição | Promotor + societário | a definir | OPEN |
| D-03 | Aprovar direitos das Classes A/B | Promotor + societário | a definir | OPEN |
| D-04 | Classificar UMS/MWN | Regulatório | a definir | OPEN |
| D-05 | Definir se a ronda será pública, privada ou via plataforma autorizada | Regulatório | a definir | OPEN |

## Regra de aprovação

Nenhuma decisão deve ser marcada como `DONE` sem documento de evidência, data, responsável e referência ao commit que a materializou.
