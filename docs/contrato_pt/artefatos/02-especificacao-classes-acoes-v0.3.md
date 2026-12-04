---
artifact: especificacao-classes-acoes
version: 0.3
status: BLOCKED
created: 2026-12-04
supersedes: 02-especificacao-classes-acoes-v0.1.md
---

# Especificação preliminar das Classes A e B

## 1. Premissa societária corrigida

A estrutura de trabalho considera uma futura sociedade anónima portuguesa com **capital social subscrito de €50.000**. A realização inicial de referência é €15.000 e o saldo nominal de €35.000 será obrigação do fundador, sujeito ao pacto social e ao prazo legal aplicável. A rubrica de acompanhamento da integralização não é uma classe de ações nem um fundo de investimento.

## 2. Separação entre classes e UMS

As ações não são emitidas no momento da aquisição de UMS. A eventual Classe B somente será implementada após constituição válida da sociedade, definição do cap table e exercício válido da opção societária.

A configuração abaixo é uma hipótese de trabalho, não decisão final:

- Classe A: ações com voto e controle do fundador e/ou pessoas ou empresas por ele indicadas;
- Classe B: ações destinadas, se juridicamente possível, a participantes que exerçam a opção;
- UMS: unidade econômica interna, sem equivalência automática a ação.

## 3. Pontos a validar

A legislação portuguesa e os estatutos deverão validar, entre outros:

- quantidade máxima e proporção de ações preferenciais sem voto;
- direitos de voto que possam surgir por falta de dividendos ou outras hipóteses legais;
- dividendos prioritários, cumulativos ou não cumulativos;
- prioridade de liquidação;
- direitos de informação e auditoria;
- matérias reservadas e consentimento da classe;
- preferência em novas emissões e proteção contra diluição;
- conversão, tag-along, drag-along e transferência;
- limites para partes relacionadas e conflitos;
- forma de entrega das ações ao titular da opção.

## 4. Cap table de trabalho, ainda não aprovado

Não se deve fixar ainda uma divisão definitiva de 1.000.000 de ações, porque o 0,3% ainda é uma opção condicionada e a base de cálculo não foi aprovada. Um exemplo matemático pode ser usado apenas para testes:

```text
1.000.000 ações totais
0,3% de uma base totalmente emitida = 3.000 ações
3% = 30.000 ações
30% = 300.000 ações
```

Esse exemplo não autoriza emissão, promessa de entrega ou conclusão de que a Classe B será preferencial sem voto.

## 5. Responsabilidade de integralização

O fundador será identificado como responsável pelo saldo de capital subscrito e ainda não realizado, salvo instrumento societário posterior validamente aprovado. O adquirente de UMS não se torna responsável pelos €35.000 apenas por exercer ou não exercer a opção.

Se forem entregues ações ao titular da opção, o instrumento deverá esclarecer se elas estão integralizadas e livres de chamada de capital. É vedado deixar essa consequência implícita.

## 6. Decisões necessárias antes da minuta societária

1. confirmar jurisdição e tipo societário;
2. definir base de cálculo do percentual;
3. escolher Classe A/B ou outra configuração válida;
4. aprovar cap table pré e pós-opção;
5. definir direitos econômicos, políticos e de saída;
6. definir novas rondas e diluição;
7. definir transferência pelo fundador ou emissão pela sociedade;
8. confirmar aprovação jurídica portuguesa.

## Histórico

v0.3 — 2026-12-04: substitui a premissa de capital mínimo de €15.000 por capital subscrito de €50.000; separa a Classe B da aquisição de UMS; atribui a integralização diferida ao fundador; rebaixa o cap table a exemplo não aprovado.
