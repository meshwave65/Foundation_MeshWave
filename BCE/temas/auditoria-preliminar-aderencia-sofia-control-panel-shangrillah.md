# Auditoria preliminar de aderência do SofiaControlPanel à visão Shangrillah

## Metadados

- **Referência:** DOM-08 — SOFIA: interface conversacional e modelo operacional
- **Versão:** 0.1.0
- **Data:** 2026-12-02
- **Escopo:** inspeção estática do código-fonte disponível na branch `main` de `meshwave65/SofiaControlPanel` e pesquisa inicial de componentes open source.
- **Natureza:** diagnóstico preliminar; não é auditoria de produção, teste funcional ou autorização para modificar o código.
- **Resultado:** há componentes e fluxos úteis já existentes. A direção recomendada é adaptar e integrar, não recomeçar o SCP.

## 1. Evidências encontradas no SCP

### 1.1 Stack existente

O `README.md` e `package.json` registram:

- React 19 e Vite;
- Tailwind CSS 4 e componentes shadcn/ui/Radix;
- Express 4 e tRPC 11;
- Drizzle ORM e PostgreSQL no schema `sofia`;
- Supabase Auth (`@supabase/supabase-js`);
- `vite-plugin-pwa`;
- Recharts, Framer Motion e Lucide.

**Implicação:** não há justificativa para trocar o framework frontend, reconstruir a API ou criar uma PWA do zero para iniciar a evolução da interface. A base tecnológica já atende ao formato geral pretendido.

### 1.2 Navegação e layout

Arquivo inspecionado: `client/src/components/DashboardLayout.tsx`.

O SCP já usa o componente Sidebar do shadcn/ui, com:
- recolhimento no desktop;
- controle de largura persistido no navegador;
- acionador de menu no mobile;
- navegação inferior fixa no mobile;
- itens atuais: Painel, Agentes, Missões e Mensagens.

**Diferença para DOM-08:** o layout ainda é um shell de painel administrativo. No mobile, a navegação lateral já usa o componente Sheet (drawer) do shadcn/ui, mas também mantém uma navegação inferior fixa com quatro destinos; portanto, ainda não implementa o modelo de três áreas mutuamente apresentadas (Navegação, Conversação e SOFIA). Não foi encontrado, nos arquivos examinados, o painel visual lateral de SOFIA.

### 1.3 Home autenticada

Arquivo inspecionado: `client/src/pages/Home.tsx`.

A Home autenticada apresenta um Command Center com indicadores operacionais, créditos, agentes e missões. A página também contém a experiência pública de entrada/autenticação.

**Diferença para DOM-08:** a tela autenticada prioriza o dashboard e indicadores, não a conversa como tela principal.

### 1.4 Conversação e capacidades atuais da SOFIA

Arquivos inspecionados:
- `client/src/pages/Messages.tsx`
- `server/routers.ts`
- `server/messageService.ts`
- `client/src/pages/TaskDetail.tsx` (apresentação, correção e aprovação formal do TR).

Já existe uma base funcional importante:
- conversa geral sem missão vinculada;
- conversas associadas a missões;
- persistência das mensagens do usuário e das respostas da SOFIA;
- contexto de mensagens anteriores;
- chamadas ao modelo com ferramentas;
- consulta de visão geral das missões;
- inspeção de missão e elegibilidade de agentes;
- encaminhamento de instruções a uma execução ativa;
- criação de missão a partir da conversa geral, com geração inicial de TR e estado de validação humana.

**Diferenças para DOM-08:**
- A tela exige selecionar um tipo de interação (Mensagem, Ordem, Resposta, Relatório ou Criar missão).
- A interface expõe a seleção de contexto/missão como controle operacional.
- Para uma missão operacional criada por usuário, o caminho observado depende do tipo explícito `create-task`; a criação é uma ramificação própria, não uma interpretação indistinta de qualquer intenção natural. O tool call geral `create_system_mission` é separado e exige administrador.
- A resposta é processada em uma mutation tRPC e persistida; a tela consulta novamente as mensagens em intervalos de cinco segundos. O fluxo inspecionado não é uma experiência de resposta em streaming.
- A tela de detalhe da missão já apresenta o TR, permite editar/corrigir seu conteúdo criando nova versão e oferece o botão explícito “Aprovar TR e despachar automaticamente”. A mutation `validateTR` atualiza documentos e missão; a interface informa que o TR foi validado, o FR inicial criado e a missão encaminhada ao despacho automático.
- A aprovação conversacional natural do TR ainda não foi encontrada: o fluxo observado depende do botão formal na tela de detalhe. A equivalência segura entre “sim” e a aprovação precisa ser implementada vinculando a confirmação à versão exata apresentada.

**Conclusão:** o SCP já possui uma semente real de SOFIA conversacional e chamadas de ferramentas. O trabalho não começa do zero. O principal descompasso está na experiência e na mediação da intenção, não na inexistência de backend conversacional.

### 1.5 PWA

Arquivo inspecionado: `vite.config.ts`.

O plugin `vite-plugin-pwa` já está instalado e configurado, com manifesto e apresentação `standalone`.

**Limite da evidência:** isso comprova a configuração PWA básica, mas não comprova uma estratégia completa de operação offline, cache de dados autenticados, sincronização em segundo plano ou notificações push. Esses pontos não foram auditados.

### 1.6 Voz e avatar

No `package.json` inspecionado não há dependência explícita de LiveKit, SDK de voz em tempo real ou biblioteca de avatar conversacional. A inspeção realizada não comprova que nenhum protótipo ou uso de API nativa exista em outros arquivos; apenas não foi encontrada uma integração dedicada nos arquivos examinados.

O mockup de SOFIA foi identificado no DOM-08 por nome e hash, mas o binário ainda não foi incorporado ao repositório.

## 2. Pesquisa inicial de soluções existentes

### 2.1 assistant-ui — candidato prioritário para avaliação da conversa

- Repositório: https://github.com/assistant-ui/assistant-ui
- Licença declarada: MIT.
- É uma biblioteca TypeScript/React voltada a interfaces de chat de IA.
- Oferece primitivas composáveis para mensagens, composer, threads, anexos, Markdown, auto-scroll, retries, acessibilidade e renderização de tool calls.
- Oferece mecanismos de aprovação humana inline e adaptadores para diferentes backends, incluindo runtime customizado.
- O projeto já utiliza React 19 e shadcn/ui; o repositório declara integração com o ecossistema React e fornece componentes personalizáveis.

**Detalhe técnico confirmado na documentação oficial:** o `LocalRuntime` conecta um backend próprio por meio de um `ChatModelAdapter`, sem exigir reescrita do backend. O runtime pode gerir a experiência de chat e o adaptador traduzir a solicitação para a API existente. Para persistência durável, é necessário configurar um adapter de histórico ou integrar o runtime ao estado externo já mantido pelo SCP. Os adapters de speech/dictation cobrem leitura de respostas em voz alta e ditado no composer; isso não equivale, por si só, a uma conversa full-duplex em tempo real.

**Avaliação preliminar:** é o candidato mais aderente para evitar construir manualmente a camada de chat. Deve ser testado em uma rota/protótipo isolado, preservando a identidade visual do mockup. A integração com o backend tRPC e a persistência atual é tecnicamente plausível via adaptador customizado; precisa ser comprovada em um spike pequeno. Não adotar automaticamente o backend Vercel AI SDK.

Fontes: README/repositório oficial e documentação do projeto, consultados em 2026-12-02.

### 2.2 LiveKit — candidato para a etapa de voz em tempo real

- Repositório: https://github.com/livekit/agents
- Licença declarada do framework: Apache 2.0.
- Oferece infraestrutura e SDKs para agentes de voz em tempo real, WebRTC, streaming de áudio, turn detection, interrupções, integração com STT/LLM/TTS e ferramentas.
- Há componentes React e starter apps para interfaces de agentes de voz.

**Avaliação preliminar:** candidato forte para a fase de voz conversacional, não requisito para a primeira entrega textual. Adicioná-lo agora aumentaria a superfície de infraestrutura antes de a experiência de texto estar consolidada. Deve ser avaliado quando definirmos requisitos de latência, interrupção, voz e hospedagem.

Fontes: documentação oficial LiveKit Agents e frontends, consultadas em 2026-12-02.

### 2.3 Vercel AI SDK — não assumir como obrigatório

O AI SDK fornece hooks como `useChat` para streaming e estado de conversação. Porém, o SCP já possui um wrapper de LLM e endpoints tRPC com persistência de mensagens e ferramentas.

**Avaliação preliminar:** não adicionar por padrão. Só considerar se o teste demonstrar benefício concreto em streaming/adaptação que não seja obtido com o runtime customizado do assistant-ui ou com uma extensão pontual do backend existente.

Fonte: documentação oficial AI SDK UI, consultada em 2026-12-02.

## 3. Matriz preliminar de aderência ao DOM-08

| Requisito DOM-08 | Situação observada | Lacuna principal |
|---|---|---|
| UX-01 Conversa como experiência principal | Parcial | Home autenticada ainda é Command Center; conversa está em Messages |
| UX-02 Três áreas | Parcial | Sidebar existe; painel visual SOFIA não foi encontrado nos arquivos examinados |
| UX-03 Três áreas simultâneas no desktop | Não demonstrado | Layout atual não corresponde ao mockup |
| UX-04 Uma área por vez no smartphone | Não aderente | Mobile usa páginas e barra inferior com quatro destinos |
| UX-05 Menu lateral como cortina | Parcial | Sidebar mobile existe; comportamento final deve ser comparado ao mockup |
| UX-06 Texto prioriza conversa | Parcial | Conversa existe, mas não é a Home principal |
| UX-07 Voz prioriza SOFIA visual | Não demonstrado | Nenhuma integração dedicada identificada |
| UX-08 Alternância preserva sessão | Parcial | Conversas persistem; alternância entre três áreas/modos ainda não existe |
| OP-01 Usuário não precisa conhecer estruturas internas | Parcial | Seletores de tipo e missão expõem conceitos operacionais |
| OP-02 SOFIA interpreta e conduz fluxos | Parcial | Tool calls e criação de missão existem, mas a entrada ainda depende de tipos explícitos |
| OP-03 Aprovação conversacional | Não verificado integralmente | É necessário auditar ciclo do TR, versão apresentada e aprovação |
| OP-04 Comunicação proativa | Não verificado nesta inspeção | Requer auditoria de eventos, notificações e monitoramento |
| OP-05 Resultados em conversa e arquivos | Parcial / não auditado | Mensagens existem; renderização rica/exportação precisam ser mapeadas |

“Não demonstrado” significa que não foi comprovado pelos arquivos inspecionados; não equivale a afirmar que inexiste em todo o repositório ou em produção.

## 4. Recomendação de menor esforço

1. **Preservar a base atual:** React/Vite, Tailwind, shadcn/ui, tRPC, Supabase Auth, Drizzle e PWA.
2. **Prototipar assistant-ui isoladamente:** usar `LocalRuntime` com `ChatModelAdapter` customizado ou `ExternalStoreRuntime`, conforme o teste de integração indicar; preservar persistência, procedimentos tRPC e serviço de IA. O adapter de histórico deve ser testado para garantir continuidade entre sessões.
3. **Usar a conversa geral existente como ponto de integração:** evitar criar um segundo sistema de mensagens antes de avaliar os limites do modelo atual.
4. **Evoluir o layout a partir do DashboardLayout:** avaliar a composição de três áreas, sem reescrever navegação ou rotas administrativas que já funcionam.
5. **Manter as áreas administrativas acessíveis:** Missões, Agentes e Message Manager continuam disponíveis como visões especializadas, mas deixam de ser a interface obrigatória para o usuário comum.
6. **Adiar voz em tempo real:** avaliar LiveKit quando o fluxo textual estiver validado; não introduzir infraestrutura de voz na primeira etapa.
7. **Não migrar o backend de IA sem prova:** testar runtime customizado sobre tRPC antes de adicionar Vercel AI SDK ou outro framework de orquestração.

## 5. O que ainda falta auditar antes de especificar implementação

- Testes funcionais do fluxo completo de apresentação, edição/correção e aprovação do TR, incluindo concorrência e versão exata aprovada.
- Revisão de segurança e autorização das ferramentas de `messageService.ts` e do fluxo de confirmação conversacional.
- Persistência e recuperação de histórico/conversas por usuário.
- Uploads e apresentação de anexos na conversa.
- Componentes de tarefas, detalhes, documentos e artefatos.
- Estado real da PWA, service worker, cache e comportamento instalado.
- Serviços e deploy efetivos do SCP no Render; este relatório não inspecionou configuração ou variáveis de produção.
- Fluxos de notificações e alertas proativos.
- Testes funcionais em viewport desktop e smartphone.

## 6. Conclusão

A hipótese de que precisamos construir todo o Shangrillah do zero está incorreta. O SCP já contém a base tecnológica, navegação recolhível, PWA inicial, autenticação Supabase, persistência de mensagens e ferramentas de SOFIA para consultar e operar o sistema.

A maior oportunidade de reutilização identificada é **assistant-ui para a experiência de chat**, conectado inicialmente ao backend existente por um adapter customizado. A documentação oficial descreve exatamente esse cenário: chat em cima de uma API própria, sem reescrever o backend. A persistência existente deve continuar sendo a fonte durável do histórico; o protótipo precisa comprovar essa integração antes de qualquer adoção.

Os adapters de speech/dictation do assistant-ui podem cobrir leitura de respostas e ditado, mas não resolvem a experiência de voz conversacional em tempo real. Para essa etapa posterior, **LiveKit** é candidato a avaliação.

Nenhuma alteração foi feita no repositório SofiaControlPanel. Este relatório registra apenas evidências de código e pesquisa; as recomendações ainda precisam ser validadas por um protótipo técnico pequeno e pelos testes dos fluxos pendentes.
