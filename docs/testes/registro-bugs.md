# Registro de Bugs

Lista única dos bugs do `alcadas-core`, com causa, correção e o teste que impede a regressão. O [Relatório de Testes v1](relatorio-v1.md) é uma foto de 24/11/2026. Esta página é a lista viva.

Legenda: ✅ corrigido na `develop` · 🔍 correção em PR aberto · ⏳ aberto

| Bug | Issue | Resumo | Critério / regra | Correção | Teste de regressão | Situação |
| :-- | :-- | :-- | :-- | :-- | :-- | :-: |
| BUG-001 | [`#86`](https://github.com/Alcadas/alcadas-core/issues/86) | `POST /solicitacoes` aceitava valor zero, negativo e com mais de 2 casas decimais | CA-02.3 | `076457c` | CT-02 | ✅ |
| BUG-002 | [`#92`](https://github.com/Alcadas/alcadas-core/issues/92) | A rota `GET /solicitacoes/{id}` não existia | CA-16.1 / contrato | `ee104dd` | Isolamento de tenant, contrato | ✅ |
| BUG-003 | [`#96`](https://github.com/Alcadas/alcadas-core/issues/96) | A API criava solicitação sem `centroCustoId`, `valor` ou `justificativa` | CA-02.1 | `2956228` | CT-10 | ✅ |
| BUG-004 | [`#97`](https://github.com/Alcadas/alcadas-core/issues/97) | Um centro de custo novo só aparecia no formulário depois de recarregar a página | CA-01.3 | `2956228` | CT-09 | ✅ |
| BUG-005 | [`#107`](https://github.com/Alcadas/alcadas-core/issues/107) | O Gerente aprovava a própria etapa acima do teto e recebia `200` | CA-01.2 | PR `#128` | CT-01 | ✅ |
| BUG-006 | [`#152`](https://github.com/Alcadas/alcadas-core/issues/152) | Qualquer papel autenticado gravava ou excluía os fluxos de aprovação da organização | RBAC (ADR-007) | Branch `fix/#152-rbac-fluxos-organizacao` | `saas.controller.spec.ts` (RBAC de `PUT`/`DELETE /organizacao/fluxos`) | 🔍 |
| BUG-007 | [`#153`](https://github.com/Alcadas/alcadas-core/issues/153) | O `render.yaml` e a documentação apontavam para domínios que não são os de produção, o que quebraria o CORS num novo blueprint | ADR-011 | Branch `fix/#153-dominios-producao` | Smoke test da URL publicada (`#148`) | 🔍 |
| BUG-008 | [`#154`](https://github.com/Alcadas/alcadas-core/issues/154) | O T05 (`PUT /solicitacoes/{id}`) não conferia a autoria: aprovador ou auditor do mesmo tenant reescrevia o pedido de outra pessoa | SoD (ADR-007) | Branch `fix/#154-t05-somente-autor` | `decisoes.service.spec.ts` (T05 só pelo autor) | 🔍 |
| BUG-009 | [`#161`](https://github.com/Alcadas/alcadas-core/issues/161) | Aviso crítico novo no `websocket-driver < 0.8.0` (GHSA-v36f-rjg3-3v46), dependência de produção via `faye-websocket` (Firebase), reprovava o `npm audit` do CI em todos os PRs | Segurança (CI, CP4) | `a0569d5` (`overrides` global → `websocket-driver ^0.8.1`, entrou pelo PR `#150`) | Jobs "Varredura de Dependências" e "Varredura da Imagem Docker" do CI | ✅ |

---

## Detalhes dos bugs de 02/12/2026

### BUG-006: RBAC de `/organizacao/fluxos`

- **Causa:** as rotas `PUT /organizacao/fluxos` e `DELETE /organizacao/fluxos/{id}` não tinham `@Roles`. Pela ADR-007, o `RolesGuard` libera a rota quando ela não declara papel.
- **Impacto:** um `SOLICITANTE` conseguia trocar os fluxos que decidem quem aprova o próprio pedido.
- **Correção:**
    - as duas rotas passam a exigir `ADMIN`, `DIRETOR_CFO` ou `SUPER_USER`;
    - o `GET` continua aberto, porque as telas de solicitação e aprovação leem o fluxo aplicado.

### BUG-007: domínios de produção

- **Causa:** o `render.yaml` definia `WEB_URL` e `FIREBASE_HOSTING_SITE` com o site `alcadas-app`, e a documentação citava `alcadas-api.onrender.com`. Nenhum dos dois é o ambiente publicado.
- **Ambiente real** (conferido com `curl` em 02/12):
    - API: `https://alcadas-core.onrender.com/api`
    - frontend: `https://alcadas-producao-f40ec.web.app`
- **Correção:**
    - `render.yaml` e `docs/cloud/api-producao-cp3.md` no `alcadas-core`;
    - neste site: OpenAPI v0.4.0, [página da API](../api/index.md) e ADR-011.

### BUG-008: T05 sem conferência de autoria

- **Causa:** a rota libera `PAPEIS_LEITURA_TRILHA`, que inclui aprovadores e `AUDITOR`. O caso de uso só recusava solicitações finalizadas.
- **Correção:**
    - `403` quando quem chama não é o `solicitanteId`, a mesma regra do cancelamento T06 (`#120`);
    - o frontend só chama a rota para as solicitações do próprio usuário, então nada muda para o autor.

### BUG-009: `npm audit` crítico no `websocket-driver`

- **Causa:** em 02/12/2026 saiu o GHSA-v36f-rjg3-3v46 (crítico) para o `websocket-driver < 0.8.0`. A versão 0.7.5 chegava na produção pelo `faye-websocket`, e o CI bloqueia `critical` em `npm audit --omit=dev`. Todos os PRs para a `develop` ficaram vermelhos.
- **Correção:** o commit `a0569d5` adicionou um `overrides` global `websocket-driver ^0.8.1` e entrou na `develop` pelo PR `#150`. Uma correção equivalente, aberta em paralelo no PR `#162` (restrita ao `faye-websocket`), foi fechada como redundante. As varreduras passaram na `develop` em 02/12.

### Teste quebrado na branch do `#120` (sem issue)

- **Causa:** o spec do modal de detalhes usava `fakeAsync`, que precisa do `zone.js/testing`. O app é *zoneless*, então o teste falhava no CI.
- **Correção:** o teste foi trocado para esperar com `await fixture.whenStable()`. Foi corrigido na própria branch do `#120`.
