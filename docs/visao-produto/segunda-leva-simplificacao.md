# Simplificação: segunda leva

Checklist do que ficou para validação de design e de produto depois da primeira leva da simplificação da criação e do acompanhamento de solicitações. Os itens 6 a 9 (Editor de Fluxo e trilha do pedido) entraram em 03/12.

Ainda em 03/12, as recomendações desta página foram aplicadas como decisão:

- cada item decidido diz o que foi escolhido e aponta a issue e o PR;
- a equipe confirma cada decisão na revisão do PR, e um PR recusado devolve o item para ⬜;
- o item 2 continua sem decisão.

Legenda: ⬜ a decidir · 🟨 decidido, sem issue · ✅ virou issue

## Segunda leva (decisões de 03/12)

Nenhuma rota da API mudou. Os PRs vão para a `develop` do `alcadas-core`.

| Item | Issue | PR | Situação |
| :-- | :-- | :-- | :-- |
| 5 (faixa por valor) | [`#194`](https://github.com/Alcadas/alcadas-core/issues/194) | [`#195`](https://github.com/Alcadas/alcadas-core/pull/195) | Mesclado |
| 6, 7 e 8 (Editor de Fluxo) | [`#196`](https://github.com/Alcadas/alcadas-core/issues/196) | [`#197`](https://github.com/Alcadas/alcadas-core/pull/197) | Mesclado |
| 9 (andamento das aprovações) | [`#198`](https://github.com/Alcadas/alcadas-core/issues/198) | [`#199`](https://github.com/Alcadas/alcadas-core/pull/199) | Mesclado |
| 1 (painel do solicitante) | [`#200`](https://github.com/Alcadas/alcadas-core/issues/200) | [`#201`](https://github.com/Alcadas/alcadas-core/pull/201) | Mesclado |
| 3 ("Pedir novamente") | [`#202`](https://github.com/Alcadas/alcadas-core/issues/202) | [`#203`](https://github.com/Alcadas/alcadas-core/pull/203) | Mesclado |
| 5 (BUG-016) | [`#184`](https://github.com/Alcadas/alcadas-core/issues/184) | [`#204`](https://github.com/Alcadas/alcadas-core/pull/204) | Mesclado |
| 4 (rota de simulação) | — | — | [ADR-013](../arquitetura/adrs/ADR-013-rota-de-simulacao.md) proposta |

## Entregas complementares de plataforma e UX (03/12)

Em paralelo e logo após a segunda leva, entraram no `alcadas-core` entregas de motor de fluxos, auditoria visual, CI/CD e governança operacional:

| PR | Escopo | Situação |
| :-- | :-- | :-- |
| [`#187`](https://github.com/Alcadas/alcadas-core/pull/187) | Fluxos inteligentes por categoria + departamento e motor compartilhado `aplicarFluxo()` ([ADR-014](../arquitetura/adrs/ADR-014-fluxos-inteligentes-por-categoria.md)) | Mesclado |
| [`#188`](https://github.com/Alcadas/alcadas-core/pull/188) | Navegação reorganizada em Operação/Governança, KPIs acionáveis e "Limpar filtros" | Mesclado |
| [`#189`](https://github.com/Alcadas/alcadas-core/pull/189) | Cobertura por categoria, Modo Simples com simulador ao vivo e catálogo reutilizável de regras | Mesclado |
| [`#192`](https://github.com/Alcadas/alcadas-core/pull/192) | Propagação viva `regraCatalogoId`, quórum `DUPLO`/`UNANIME`, `slaExpiraEm`, auditoria SHA-256 real, notificações, exportação CSV real e `DELETE /organizacao/regras/{id}` | Mesclado |
| [`#206`](https://github.com/Alcadas/alcadas-core/pull/206) | Componente de trilha em grafo (`AuditTrailGraph`) integrado em Auditoria, Solicitações e Aprovações | Mesclado |
| [`#207`](https://github.com/Alcadas/alcadas-core/pull/207) | CI otimizado (`changes`, `nx affected`, E2E paralelo, `concurrency` e reuso de artefato no deploy) | Mesclado |
| [`#208`](https://github.com/Alcadas/alcadas-core/pull/208) | Release `develop` → `main` em produção | Mesclado |
| [`#209`](https://github.com/Alcadas/alcadas-core/pull/209) | Navegação Onda 3 (`Ctrl+K`, títulos de rota, 404, `/solicitacoes/nova`, Tabela/Kanban persistido) + Torre de Controle de Fluxos (telemetria ao vivo, funil por etapa e Simulador de Impacto) | Aberto |

## Primeira leva (entregue em PR)

A primeira leva não muda a API. Os PRs foram mesclados na `develop` do `alcadas-core` (a correção do `web-e2e` que veio depois deles está no [`#186`](https://github.com/Alcadas/alcadas-core/pull/186)).

| Issue | PR | O que muda |
| :-- | :-- | :-- |
| [`#178`](https://github.com/Alcadas/alcadas-core/issues/178) | [`#181`](https://github.com/Alcadas/alcadas-core/pull/181) | Em 360 px, a barra lateral começa recolhida e o modal de criação ocupa a tela sem cortar campos. |
| [`#179`](https://github.com/Alcadas/alcadas-core/issues/179) | [`#182`](https://github.com/Alcadas/alcadas-core/pull/182) | O formulário fica sem o anexo fictício e sem a prioridade. O contador de 30 caracteres só aparece acima do limite da categoria. Aparecem o valor por extenso e o pré-aviso de aprovações (categoria + valor), com a regra compartilhada com a API. |
| [`#180`](https://github.com/Alcadas/alcadas-core/issues/180) | [`#183`](https://github.com/Alcadas/alcadas-core/pull/183) | O motivo do ajuste fica no topo do detalhe, com "Corrigir pedido". Papéis aparecem pelo nome, e saem os códigos de centro de custo e os termos "SoD" e "SHA-256" das telas. |

## Itens para design e produto

### ✅ 1. Painel do solicitante

- **Hoje:** o solicitante abre o mesmo dashboard da gestão, com orçamento comprometido, fila de aprovação e integridade da trilha. Essas métricas não respondem à pergunta dele: "como estão os meus pedidos?".
- **Proposta:** um painel próprio com três blocos:
    - "precisa de você": pedidos em ajuste, cada um com o motivo e o botão "Corrigir pedido";
    - "em análise": com quem está cada pedido e há quanto tempo;
    - "concluídos recentemente".
- **Validar com design:** o layout no Figma e o que entra em cada bloco.
- **Validar com produto:** se o painel de gestão some para o solicitante ou só vai para outra aba.
- **Depende de:** nenhuma rota nova.
- **Decisão (03/12, [`#200`](https://github.com/Alcadas/alcadas-core/issues/200)):**
    - quem cria pedidos e não aprova vê o painel próprio no lugar dos indicadores de gestão;
    - o auditor e quem aprova continuam no painel de gestão;
    - cada pedido do painel abre o detalhe na lista de solicitações.
- **Correção da premissa:** o `GET /solicitacoes` **não** filtra pelo autor. Ele devolve os pedidos do tenant inteiro para qualquer papel. O painel filtra na tela, pelo `solicitante.id` (ver o achado no item 5).

### ⬜ 2. Menos colunas na lista

- **Hoje:** a coluna "Solicitante" repete o próprio usuário quando ele está em "Minhas solicitações". Em 360 px, a tabela rola na horizontal dentro do cartão.
- **Antes de tirar qualquer coluna:** conferir para que servem as caixas de seleção da lista. Se a exportação usa só as linhas marcadas, elas ficam. Se exporta tudo, viram ruído e podem sair.
  - *Atualização (03/12, [`#192`](https://github.com/Alcadas/alcadas-core/pull/192)):* a exportação CSV real exporta todas as linhas filtradas da consulta (não depende das caixas de seleção individuais).
- **Proposta:**
    - esconder "Solicitante" na visão do próprio solicitante;
    - em telas estreitas, trocar a tabela por cartões empilhados (título, valor, status e próxima ação).
- **Validar com design:** o cartão de 360 px no Figma.

### ✅ 3. "Pedir novamente"

- **Proposta:** um botão no detalhe de um pedido aprovado ou rejeitado que abre o formulário já preenchido (centro, categoria, título e justificativa), com o valor em branco.
- **Validar com produto:** se a justificativa vai copiada ou fica em branco. Copiar facilita, mas pode gerar justificativas automáticas que o aprovador não lê.
- **Cuidado:** pedidos repetidos em sequência acionam o alerta de fracionamento (janela de 30 dias). O formulário deve avisar antes do envio, o que leva ao item 4.
- **Decisão (03/12, [`#202`](https://github.com/Alcadas/alcadas-core/issues/202)):**
    - o botão aparece só para o autor, com o pedido aprovado ou rejeitado;
    - vêm preenchidos o título, o centro de custo e a categoria;
    - o valor e a justificativa ficam em branco, e a justificativa anterior aparece só como referência;
    - um aviso mostra quantos pedidos do mesmo centro e categoria entraram em 30 dias e quanto somam. A conta é a mesma do `RiscosService`, mas a decisão continua na API, no envio.

### 🟨 4. ADR: rota de simulação de fracionamento e teto

- **Hoje:** o pré-aviso de aprovações do `#179` calcula no navegador, com `previaDeAprovadores` da lib compartilhada e um teste de paridade com a API. O teto e o fracionamento (soma da janela de 30 dias por centro e categoria) só a API sabe de verdade.
- **Proposta a decidir em ADR:** uma rota de leitura, por exemplo `POST /solicitacoes/simulacao`, que responde sem gravar nada:
    - o fluxo;
    - o total de etapas;
    - se passa do teto;
    - se cai na janela de fracionamento.
- **A ADR precisa responder:**
    - custo em leituras do Firestore (Plano Custo Zero, ADR-011);
    - limite de chamadas (o formulário chamaria a rota a cada mudança de valor, com *debounce*);
    - como fica o contrato OpenAPI e o teste de contrato.
- **Decisão (03/12):** a ADR fica junto com o "Pedir novamente", como proposta, e não vira código agora. É a [ADR-013](../arquitetura/adrs/ADR-013-rota-de-simulacao.md). A condição para aprovar é trocar a leitura da coleção inteira no `RiscosService` por uma consulta indexada.

### ⬜ 5. Achados da primeira leva

| Achado | Onde | O que decidir | Situação em 03/12 |
| :-- | :-- | :-- | :-- |
| Fluxos criados pelo construtor sempre têm 4 `steps`. Com regra ativa na categoria, a API grava `totalEtapas = 4`, que na prática são 3 aprovações para qualquer valor, até para R$ 50. O pré-aviso mostra isso como é. | `SolicitacoesService.avaliarFluxoCompativel` | Produto: a faixa de valor (até R$ 1.000 → 1 aprovação, até R$ 5.000 → 2) deve valer também dentro da regra da categoria? | ✅ Sim, sem passar do número de etapas da regra ([`#194`](https://github.com/Alcadas/alcadas-core/issues/194)). |
| A tela conta "Submissão" como etapa ("Etapa 1 de 2" num fluxo de 1 aprovação), e a API não conta. | `fluxoDaAlcada` (web) × `totalEtapas` (API) | Design: mostrar "aprovação 1 de N" em vez de etapas. | ✅ "Aprovação 1 de N", com a Submissão como ponto de partida ([`#198`](https://github.com/Alcadas/alcadas-core/issues/198)). |
| O teto do pré-aviso pode divergir: a tela lê o `valueMax` dos nós `CONDITION_VALUE` ou o `ceilingAmount`, e a API só o `ceilingAmount`. | `avaliarSolicitacaoNoFluxo` × API | Técnico: uma fonte só (resolvido pela rota do item 4). | 🟨 Depende da [ADR-013](../arquitetura/adrs/ADR-013-rota-de-simulacao.md). |
| A API não guarda anexos, mas o `CA-12.4` fala de anexos de até 5 MB. | US-11 | Produto e ADR: onde guardar arquivos dentro do Plano Custo Zero, ou tirar os anexos do critério. | 🟨 `CA-12.4` suspenso em [Histórias de Usuário](../historias-usuario.md). Volta com ADR se a cliente pedir. |
| A prioridade da lista é inferida do valor; o seletor saiu do formulário no `#179`. | `inferirPrioridade` | Produto: se precisar de prioridade real, ela entra no contrato da API. | ⬜ |
| O histórico mostra o ID técnico do autor (ex.: `dev-master`), não o nome. | `etapasDaTrilha` | Técnico: a trilha grava só o ID, então o nome precisa vir de uma consulta. | ⬜ |
| A página `create-request` não tem rota: o formulário real é o modal da lista. | `apps/web/.../pages/create-request/` | Técnico: remover o código morto. | ⬜ |
| "Editar Solicitação" aparece para aprovadores que não são autores, e a API recusa. | [BUG-016](../testes/registro-bugs.md) | Corrigir (`#184`). | ✅ A issue foi fechada sem correção. O PR [`#204`](https://github.com/Alcadas/alcadas-core/pull/204) corrigiu (mesclado em 03/12). |
| **Novo (03/12):** o `GET /solicitacoes` devolve os pedidos do tenant inteiro para qualquer papel, inclusive para o solicitante, que vê os pedidos dos colegas. | `SolicitacoesController.listar` | Produto e segurança: a lista do solicitante deve ser só dele? Filtrar na API muda o contrato e o aviso de 30 dias do item 3 (ver a [ADR-013](../arquitetura/adrs/ADR-013-rota-de-simulacao.md)). | ⬜ |

### ✅ 6. Cabeçalho do Editor de Fluxo

- **Hoje:** o título do fluxo é um `input` (`.flow-name-input`) seguido dos chips do código (`#ALC-102`) e da versão (`v2.4`), na linha de cima da `.flow-meta-toolbar`. Na captura de 03/12, o grupo do título fica encostado nos rótulos da linha de baixo ("Departamento", "Unidade"), sem respiro entre as duas linhas.
- **Proposta:** espaço fixo entre `.toolbar-row-top` e `.toolbar-row-fields`, título, código e versão alinhados pela linha de base, e o título com reticências quando não couber, sem empurrar os botões.
- **Validar com design:** o espaçamento no Figma (o editor ainda não tem frame próprio) e se o código e a versão continuam visíveis para o solicitante comum.
- **Onde:** `apps/web/src/app/features/limits/limits.component.html` e `.scss` (hoje com 32 kB, longe do limite de 64 kB).
- **Teste a escrever:** `web-e2e` que mede, com `boundingBox`, que o grupo do título termina acima dos rótulos da grade, em 1366 px e em 360 px.
- **Decisão (03/12, [`#196`](https://github.com/Alcadas/alcadas-core/issues/196)):** o código e a versão continuam visíveis, e só o espaçamento muda. O título fica sem caixa até receber o mouse ou o foco. Em 360 px, os chips descem para baixo do título. O `web-e2e` exige pelo menos 8 px entre o grupo do título e os rótulos.

### ✅ 7. Tirar o campo "Unidade" do Editor de Fluxo

- **Hoje:** "Unidade" (`flowCompany`, padrão "Matriz Corporativa SP") não é só um rótulo:
    - ele filtra a lista de departamentos (`getDepartmentsByUnit`);
    - ele é gravado na regra como `company`, e regras antigas usam o `locationOrCenter`.
- **Proposta:** tirar o seletor e deixar a grade com 4 campos: Departamento, Categoria, Status e Teto calculado.
- **Validar com produto:** o que acontece com o valor:
    - **(a)** todo fluxo passa a valer para todas as unidades ("Todas as Unidades (Global)"), e o filtro de departamentos mostra todos os do tenant;
    - **(b)** a unidade sai da tela, mas continua no dado, herdada do departamento escolhido.
    - Nos dois casos, as regras já gravadas com outra unidade continuam funcionando. A migração delas precisa de decisão.
- **Onde:** `limits.component.ts` (`flowCompany`, `availableDepartments`, `onCompanyChange` e o `company` no salvamento) e a grade `repeat(5, …)` do `.scss`.
- **Teste a escrever:** spec do componente sem o `#flowCompSelect` e com a lista de departamentos esperada pela opção escolhida.
- **Decisão (03/12, [`#196`](https://github.com/Alcadas/alcadas-core/issues/196)):**
    - opção **(a)**: todo fluxo vale para todas as unidades, e a lista mostra todos os departamentos do tenant;
    - as regras antigas continuam funcionando com a unidade gravada e passam a globais quando forem salvas de novo, sem migração em lote.

### ✅ 8. Editor de Fluxo abrindo no modo "Avançado"

- **Hoje:** o editor abre no modo "Simples" (`editorMode = signal('simple')`). Isso foi decidido há pouco, no [`alcadas-core#189`](https://github.com/Alcadas/alcadas-core/pull/189) (03/12), que criou o modo "Simples" com simulador ao vivo como padrão.
- **Proposta:** abrir no "Avançado", com o canvas de Gatilho, Regras Automáticas e Faixas de Aprovação.
- **Validar com a equipe, antes de tudo:** esta proposta contraria o `#189`. Como alternativa, o editor pode lembrar o último modo usado (`localStorage`), abrindo no "Avançado" para quem já o escolheu.
- **Onde:** `limits.component.ts` (estado inicial) e o spec `limits.component.spec.ts`, que hoje espera `'simple'` ao abrir. O `web-e2e` `fluxos-por-categoria.spec.ts` clica em "Avançado" antes de editar e não quebra.
- **Teste a escrever:** spec do estado inicial e `web-e2e` que abre um fluxo e encontra o canvas sem clicar em nada.
- **Decisão (03/12, [`#196`](https://github.com/Alcadas/alcadas-core/issues/196)):** o editor lembra o último modo usado (`localStorage`). Na primeira vez abre no "Simples", como no `#189`, e quem escolhe o "Avançado" volta direto para ele.

### ✅ 9. Trilha do fluxo no detalhe do pedido

- **Hoje:** existem duas trilhas, e a captura de 03/12 é a da tela do aprovador:
    - **aprovador** (`approvals.component.html`, "Trilha do Fluxo de Alçada"): coluna vertical com as etapas planejadas do fluxo (`fluxoDestinado.etapas`), só com o círculo, o nome e o papel de cada etapa. Concluída, atual e pendente se distinguem pouco, e não aparece "com quem está" nem há quanto tempo;
    - **solicitante** (`requests.component.html`, "Histórico do pedido", desde o `#180`): cartões com os eventos gravados na trilha de auditoria.
- **Proposta (referência visual enviada em 03/12):** um *stepper* horizontal com:
    - Submissão, N1, N2 e N3 numerados;
    - o conector verde até a etapa concluída e tracejado depois;
    - a etapa atual em destaque (borda e número na cor primária);
    - dois selos por etapa: o papel e o estado ("Concluído", "Aguardando ajuste", "Pendente").
    - Em 360 px, ele volta a ser vertical.
- **Validar com design:**
    - o frame no Figma;
    - se o mesmo componente serve às duas telas (as etapas planejadas em cima e os eventos da trilha embaixo);
    - como mostrar "Etapa 2 de 4" sem contar a Submissão como aprovação (ver o achado do item 5).
- **Validar com produto:** se o selo da etapa atual mostra há quanto tempo o pedido está parado nela.
- **Cuidado com o orçamento de estilo:** o `approvals.component.scss` tem 39 kB e o `requests.component.scss` tem 56 kB, perto do limite de 64 kB. Um componente compartilhado (`shared/`) com o próprio `.scss` resolve as duas telas sem estourar o limite.
- **Teste a escrever:** `web-e2e` com um pedido em ajuste, conferindo os estados "Concluído", "Aguardando ajuste" e "Pendente" e o `aria-current="step"` na etapa atual.
- **Decisão (03/12, [`#198`](https://github.com/Alcadas/alcadas-core/issues/198)):**
    - um componente compartilhado (`ProgressoAprovacaoComponent`) nas telas do solicitante e do aprovador, com o próprio `.scss`;
    - o texto é "Aprovação 1 de 3", e a Submissão aparece como "Envio do pedido", sem número;
    - a etapa atual mostra há quanto tempo o pedido está parado nela;
    - abaixo de 480 px, o stepper fica vertical.

## Como um item sai daqui

1. A equipe decide (design, produto ou ADR) e registra a decisão nesta página.
2. O item vira issue no `alcadas-core`, com o critério de aceite (`CA-xx.y`) a cumprir.
3. A linha passa a ✅ com o link da issue.
