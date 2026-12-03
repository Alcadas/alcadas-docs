# Simplificação: segunda leva

Checklist do que ficou para validação de design e de produto depois da primeira leva da simplificação da criação e do acompanhamento de solicitações. Nenhum item desta página foi implementado. Cada um precisa de uma decisão antes de virar issue.

Legenda: ⬜ a decidir · 🟨 decidido, sem issue · ✅ virou issue

## Primeira leva (entregue em PR)

A primeira leva não muda a API. Os PRs vão para a `develop` do `alcadas-core` e aguardam revisão.

| Issue | PR | O que muda |
| :-- | :-- | :-- |
| [`#178`](https://github.com/Alcadas/alcadas-core/issues/178) | [`#181`](https://github.com/Alcadas/alcadas-core/pull/181) | Em 360 px, a barra lateral começa recolhida e o modal de criação ocupa a tela sem cortar campos. |
| [`#179`](https://github.com/Alcadas/alcadas-core/issues/179) | [`#182`](https://github.com/Alcadas/alcadas-core/pull/182) | O formulário fica sem o anexo fictício e sem a prioridade. O contador de 30 caracteres só aparece acima do limite da categoria. Aparecem o valor por extenso e o pré-aviso de aprovações (categoria + valor), com a regra compartilhada com a API. |
| [`#180`](https://github.com/Alcadas/alcadas-core/issues/180) | [`#183`](https://github.com/Alcadas/alcadas-core/pull/183) | O motivo do ajuste fica no topo do detalhe, com "Corrigir pedido". Papéis aparecem pelo nome, e saem os códigos de centro de custo e os termos "SoD" e "SHA-256" das telas. |

## Itens para design e produto

### ⬜ 1. Painel do solicitante

- **Hoje:** o solicitante abre o mesmo dashboard da gestão, com orçamento comprometido, fila de aprovação e integridade da trilha. Essas métricas não respondem à pergunta dele: "como estão os meus pedidos?".
- **Proposta:** um painel próprio com três blocos:
    - "precisa de você": pedidos em ajuste, cada um com o motivo e o botão "Corrigir pedido";
    - "em análise": com quem está cada pedido e há quanto tempo;
    - "concluídos recentemente".
- **Validar com design:** o layout no Figma e o que entra em cada bloco.
- **Validar com produto:** se o painel de gestão some para o solicitante ou só vai para outra aba.
- **Depende de:** nenhuma rota nova. O `GET /solicitacoes` já filtra pelo autor.

### ⬜ 2. Menos colunas na lista

- **Hoje:** a coluna "Solicitante" repete o próprio usuário quando ele está em "Minhas solicitações". Em 360 px, a tabela rola na horizontal dentro do cartão.
- **Antes de tirar qualquer coluna:** conferir para que servem as caixas de seleção da lista. Se a exportação usa só as linhas marcadas, elas ficam. Se exporta tudo, viram ruído e podem sair.
- **Proposta:**
    - esconder "Solicitante" na visão do próprio solicitante;
    - em telas estreitas, trocar a tabela por cartões empilhados (título, valor, status e próxima ação).
- **Validar com design:** o cartão de 360 px no Figma.

### ⬜ 3. "Pedir novamente"

- **Proposta:** um botão no detalhe de um pedido aprovado ou rejeitado que abre o formulário já preenchido (centro, categoria, título e justificativa), com o valor em branco.
- **Validar com produto:** se a justificativa vai copiada ou fica em branco. Copiar facilita, mas pode gerar justificativas automáticas que o aprovador não lê.
- **Cuidado:** pedidos repetidos em sequência acionam o alerta de fracionamento (janela de 30 dias). O formulário deve avisar antes do envio, o que leva ao item 4.

### ⬜ 4. ADR: rota de simulação de fracionamento e teto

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

### ⬜ 5. Achados da primeira leva

| Achado | Onde | O que decidir |
| :-- | :-- | :-- |
| Fluxos criados pelo construtor sempre têm 4 `steps`. Com regra ativa na categoria, a API grava `totalEtapas = 4`, que na prática são 3 aprovações para qualquer valor, até para R$ 50. O pré-aviso mostra isso como é. | `SolicitacoesService.avaliarFluxoCompativel` | Produto: a faixa de valor (até R$ 1.000 → 1 aprovação, até R$ 5.000 → 2) deve valer também dentro da regra da categoria? |
| A tela conta "Submissão" como etapa ("Etapa 1 de 2" num fluxo de 1 aprovação), e a API não conta. | `fluxoDaAlcada` (web) × `totalEtapas` (API) | Design: mostrar "aprovação 1 de N" em vez de etapas. |
| O teto do pré-aviso pode divergir: a tela lê o `valueMax` dos nós `CONDITION_VALUE` ou o `ceilingAmount`, e a API só o `ceilingAmount`. | `avaliarSolicitacaoNoFluxo` × API | Técnico: uma fonte só (resolvido pela rota do item 4). |
| A API não guarda anexos, mas o `CA-12.4` fala de anexos de até 5 MB. | US-11 | Produto e ADR: onde guardar arquivos dentro do Plano Custo Zero, ou tirar os anexos do critério. |
| A prioridade da lista é inferida do valor; o seletor saiu do formulário no `#179`. | `inferirPrioridade` | Produto: se precisar de prioridade real, ela entra no contrato da API. |
| O histórico mostra o ID técnico do autor (ex.: `dev-master`), não o nome. | `etapasDaTrilha` | Técnico: a trilha grava só o ID, então o nome precisa vir de uma consulta. |
| A página `create-request` não tem rota: o formulário real é o modal da lista. | `apps/web/.../pages/create-request/` | Técnico: remover o código morto. |
| "Editar Solicitação" aparece para aprovadores que não são autores, e a API recusa. | [BUG-016](../testes/registro-bugs.md) | Corrigir (`#184`). |

## Como um item sai daqui

1. A equipe decide (design, produto ou ADR) e registra a decisão nesta página.
2. O item vira issue no `alcadas-core`, com o critério de aceite (`CA-xx.y`) a cumprir.
3. A linha passa a ✅ com o link da issue.
