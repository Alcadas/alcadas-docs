# ADR-013: Rota de Simulação de Fluxo, Teto e Fracionamento

## Status
**Proposta** (segunda leva da simplificação, item 4 do [checklist](../../visao-produto/segunda-leva-simplificacao.md)). Precisa da aprovação da equipe antes de virar issue. Nada desta ADR está implementado.

## Data
2026-12-03

---

## Contexto

O formulário de criação avisa, antes do envio, o que vai acontecer com o pedido. Hoje são dois avisos, e os dois são calculados no navegador:

- **Quantas aprovações** (`alcadas-core#179`): `previaDeAprovadores()` da lib compartilhada `@alcadas-core/models`, com um teste de paridade contra a API (`solicitacoes.service.spec.ts`).
- **Janela de 30 dias** (`alcadas-core#202`, "Pedir novamente"):
    - `janelaDeFracionamento()` soma, a partir da lista que a tela já carregou, os pedidos do mesmo centro de custo e categoria;
    - repete a conta do `RiscosService`: de qualquer autor do tenant e sem os rejeitados.

As duas cópias funcionam, mas têm limites:

1. **O teto só a API sabe.** A tela lê o `valueMax` dos nós `CONDITION_VALUE` ou o `ceilingAmount`. A API usa só o `ceilingAmount` e o teto da alçada do centro de custo (`obterTetoReferencia`). O pré-aviso pode errar o "acima do limite" (achado do item 5 do checklist).
2. **A janela de 30 dias depende da lista carregada.** A tela pede `GET /solicitacoes?page=1&limit=50`. Num tenant com mais de 50 pedidos recentes, o aviso conta menos do que a API.
3. **A lista ainda não é filtrada por autor.** O `GET /solicitacoes` devolve os pedidos do tenant inteiro para qualquer papel. O aviso usa isso a seu favor, mas se a lista passar a ser só do autor (achado registrado no checklist), o aviso perde os pedidos dos colegas.
4. **Cada regra existe duas vezes.** Mudar a faixa por valor (`#194`) exigiu mudar a API e a lib juntas, com um teste de paridade para não se separarem.

---

## Decisão proposta

1. **Rota de leitura** `POST /solicitacoes/simulacao`, com o mesmo corpo do `POST /solicitacoes` (`centroCustoId`, `categoria`, `valor`, `justificativa` opcional). Ela não grava nada (nem pedido, nem elo na trilha) e responde `200`:

    ```json
    {
      "fluxoId": "ALC-102",
      "totalAprovacoes": 2,
      "teto": 5000,
      "acimaDoTeto": false,
      "fracionamento": { "quantidade": 1, "soma": 300, "janelaDias": 30, "escalaria": false },
      "duplicidade": false
    }
    ```

2. **Mesmo código do envio.** A rota chama o mesmo `avaliarFluxoCompativel` e o mesmo `RiscosService.avaliar` do `POST /solicitacoes`. Não existe uma terceira cópia da regra.
3. **Mesma segurança do envio:**
    - `@Roles` igual ao do `POST /solicitacoes`, porque o `RolesGuard` libera rota sem `@Roles` (ADR-007);
    - tenant tirado do token (ADR-009);
    - centro de custo conferido como no `#169`.
4. **Chamada econômica no formulário.** A tela chama a rota:
    - quando o valor fica estável por 600 ms (*debounce*), ou quando o campo perde o foco;
    - de novo só se o centro, a categoria ou o valor mudarem.

    Sem resposta (offline, `429` ou `5xx`), o formulário volta aos cálculos locais de hoje, com a frase "a conferência é feita ao enviar".
5. **Contrato:** a rota entra no `openapi.yaml` com `x-implementado: false` até o PR existir. A cópia v0.1 do teste de contrato no `alcadas-core` não muda.

---

## Consequências

### Positivas
- O aviso de teto e de fracionamento fica igual à decisão da API, porque é o mesmo código.
- A lib deixa de precisar espelhar o `totalEtapas`. O teste de paridade pode ser trocado por um teste da rota.
- A janela de 30 dias deixa de depender da página carregada e do filtro da lista.

### Negativas / Mitigações
- **Leituras do Firestore (Plano Custo Zero, ADR-011).** Hoje o `RiscosService.avaliar` lê a coleção `requests` inteira do tenant (`listTenantCollection`) a cada avaliação. Com 300 pedidos no tenant, cada simulação custaria cerca de 300 leituras. A cota do Spark é de 50 mil leituras por dia ([FinOps](../../finops/cotas-firestore.md)), e 170 simulações bastariam para gastá-la.
  *Mitigação, antes de expor a rota:*
    - trocar a leitura por uma consulta com `centroCustoId ==`, `categoria ==` e `createdAt >=` (agora − 30 dias), o que exige um índice composto no `firestore.indexes.json`;
    - o *debounce* do item 4;
    - medir as leituras por simulação no emulador e registrar o número em `cotas-firestore.md`.
- **Mais uma rota para manter e testar.**
  *Mitigação:* `api-e2e` com os mesmos casos do CA-06.1 a CA-06.3, comparando a simulação com o resultado do `POST /solicitacoes` logo em seguida.
- **Usar a rota para sondar o teto.** Um usuário poderia descobrir o teto testando valores.
  *Mitigação:* o pré-aviso de hoje já mostra o teto quando o valor passa dele, e um limite de chamadas por usuário (por exemplo, 30 por minuto) trava uma varredura automática.

---

## Alternativas consideradas

- **Manter só os cálculos no navegador (situação atual).** Não custa nada, mas mantém as quatro limitações do contexto. É o que fica valendo se esta ADR for recusada.
- **Avisar só depois do envio**, com o `alertaRisco` que a API já grava. Não custa nada, mas o solicitante só descobre o escalonamento depois de enviar, que é o que o item 3 do checklist quer evitar.

---

## Referências
- [Checklist da segunda leva](../../visao-produto/segunda-leva-simplificacao.md), itens 3, 4 e 5.
- `alcadas-core`:
    - `#179` (pré-aviso de aprovações);
    - `#194` (faixa por valor na regra de categoria);
    - `#202` ("Pedir novamente" e aviso da janela de 30 dias).
- [ADR-007](ADR-007-rbac-e-sod.md), [ADR-009](ADR-009-contrato-api-v0-2.md) e [ADR-011](ADR-011-hospedagem-render-firebase-spark.md).
- `US-06` (CA-06.1 a CA-06.3) em [Histórias de Usuário](../../historias-usuario.md).
