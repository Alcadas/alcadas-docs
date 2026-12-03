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
| BUG-006 | [`#152`](https://github.com/Alcadas/alcadas-core/issues/152) | Qualquer papel autenticado gravava ou excluía os fluxos de aprovação da organização | RBAC (ADR-007) | PR `#157` | `saas.controller.spec.ts` (RBAC de `PUT`/`DELETE /organizacao/fluxos`) | ✅ |
| BUG-007 | [`#153`](https://github.com/Alcadas/alcadas-core/issues/153) | O `render.yaml` e a documentação apontavam para domínios que não são os de produção, o que quebraria o CORS num novo blueprint | ADR-011 | PR `#158` | Smoke test da URL publicada (`#148`) | ✅ |
| BUG-008 | [`#154`](https://github.com/Alcadas/alcadas-core/issues/154) | O T05 (`PUT /solicitacoes/{id}`) não conferia a autoria: aprovador ou auditor do mesmo tenant reescrevia o pedido de outra pessoa | SoD (ADR-007) | PR `#159` | `decisoes.service.spec.ts` (T05 só pelo autor) | ✅ |
| BUG-009 | [`#161`](https://github.com/Alcadas/alcadas-core/issues/161) | Aviso crítico novo no `websocket-driver < 0.8.0` (GHSA-v36f-rjg3-3v46), dependência de produção via `faye-websocket` (Firebase), reprovava o `npm audit` do CI em todos os PRs | Segurança (CI, CP4) | `a0569d5` (`overrides` global → `websocket-driver ^0.8.1`, entrou pelo PR `#150`) | Jobs "Varredura de Dependências" e "Varredura da Imagem Docker" do CI | ✅ |
| BUG-010 | [`#163`](https://github.com/Alcadas/alcadas-core/issues/163) | O dashboard chamava `GET /saas/tenants` para todos os papéis; quem não era `SUPER_USER` recebia `403` a cada abertura da tela | RBAC (ADR-007) | PR `#164` | `settings.service.spec.ts` (carga de tenants só para o `SUPER_USER`) | ✅ |
| BUG-011 | [`#165`](https://github.com/Alcadas/alcadas-core/issues/165) | Valores e números saíam no formato americano (`R$3,200.00`) porque o app não registrava o locale `pt-BR` | RNF de usabilidade (moeda BRL) | PR `#166` | `app.config.spec.ts` (`R$ 1.400,00`, `2.000,50`) | ✅ |
| BUG-012 | [`#167`](https://github.com/Alcadas/alcadas-core/issues/167) | O banner do dashboard mostrava "Ir para Aprovações" e "Nova Solicitação" a papéis sem acesso; o clique voltava ao dashboard sem aviso | SoD (ADR-007) | PR `#168` | `dashboard.component.spec.ts` (atalhos por papel) | ✅ |
| BUG-013 | [`#169`](https://github.com/Alcadas/alcadas-core/issues/169) | `POST /solicitacoes` e a troca de centro no T05 aceitavam um `centroCustoId` inexistente, de outro tenant ou inativo; o pedido fugia das regras do centro e caía nas faixas padrão | CA-02.1 / RN01 | PR `#172` | `solicitacoes.service.spec.ts` e `decisoes.service.spec.ts` (describes do #169) | ✅ |
| BUG-014 | [`#170`](https://github.com/Alcadas/alcadas-core/issues/170) | Os 8 testes de tela (`web-e2e`) falhavam na `develop` depois da landing e do novo login (#151), e isso reprovava todos os PRs | CI (DoD) | PR `#171` | O próprio `web-e2e` (8 testes) | ✅ |
| BUG-015 | [`#173`](https://github.com/Alcadas/alcadas-core/issues/173) | Solicitação rejeitada aparecia como "Etapa 1 de 2" num card "Fluxo em Andamento" | Tela de detalhes (#120) | PR `#174` | `requests.mapper.spec.ts` e `requests.component.spec.ts` (#173) | ✅ |
| BUG-016 | [`#184`](https://github.com/Alcadas/alcadas-core/issues/184) | "Editar Solicitação" aparece para aprovador que não é o autor; a API recusa o envio com `403` (T05) | CA-12.3 / SoD (ADR-007) | PR [`#204`](https://github.com/Alcadas/alcadas-core/pull/204) | `requests.component.spec.ts` (CA-12.3) | ⏳ |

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

### Conferência com o app rodando (02/12/2026)

Os bugs BUG-010 a BUG-013 e o BUG-015 apareceram ao rodar a `develop` com os emuladores (`demo-alcadas`), o seed, a API e o frontend. O BUG-014 apareceu ao rodar o `web-e2e` como o CI roda. A conferência entrou com cada usuário do seed (`admin`, `solicitante`, `gerente` e `auditor` da StartOp, e o `solicitante` da Empresa B) e chamou a API direto com o token de cada um. O que passou:

- **T05 só pelo autor:**
    - gerente e auditor recebem `403`;
    - outro tenant recebe `404`;
    - o autor recebe `200`.
- **T06 (cancelamento):**
    - `409` fora de `EM_AJUSTE`;
    - `403` para quem não é o autor;
    - `409 CONFLITO_VERSAO` com `versao` ausente ou desatualizada;
    - `200` → `REJEITADA`;
    - a trilha ganha o elo `REJEICAO` com `desistencia: true` e continua `INTEGRA`.
- **Exportação da trilha:**
    - CSV `200`;
    - formato inválido `400`;
    - solicitante `403`.
- **Fluxos:**
    - solicitante e gerente recebem `403` no `PUT`/`DELETE`;
    - admin recebe `200`;
    - faixas inválidas `400`.
- **Sem token e outro tenant:** sem token, `401`; outro tenant, `404`.
- **Telas:**
    - dashboard;
    - lista e detalhes de solicitação (o Esc fecha o modal);
    - nova solicitação;
    - Kanban de aprovações;
    - trilha;
    - fluxo da Galeria de Modelos: prévia, ajuste e salvar, com a regra persistida na API com 3 faixas.

### BUG-010: `GET /saas/tenants` para todos os papéis

- **Causa:** o construtor do dashboard chamava `carregarOuSincronizarTenantsComBackend()` sem olhar o papel. A rota é exclusiva do `SUPER_USER` (`#28`), então os demais papéis geravam um `403` no console e no log da API a cada abertura da tela.
- **Correção:**
    - a função só chama a API quando `isPlatformSuperAdmin()` é verdadeiro;
    - os demais papéis seguem com os tenants da sessão.

### BUG-011: moeda e números fora do padrão brasileiro

- **Causa:** o `app.config.ts` não registrava o locale `pt-BR` nem definia `LOCALE_ID` e `DEFAULT_CURRENCY_CODE`. Os pipes `currency` e `number` usavam o padrão `en-US`, e as telas misturavam `R$3,200.00` com `R$ 3.200,00` (formatado à mão com `Intl`).
- **Correção:**
    - `registerLocaleData(localePt, 'pt-BR')`;
    - `LOCALE_ID = 'pt-BR'` e `DEFAULT_CURRENCY_CODE = 'BRL'`;
    - o Jest passa a transformar `@angular/common/locales/` (ESM).

### BUG-012: atalhos do dashboard para papéis sem acesso

- **Causa:** os botões do banner não consultavam o papel. O guard de rota barrava a navegação e devolvia o usuário ao dashboard sem mensagem.
- **Correção:** cada botão só aparece quando `canCurrentUserAccessUrl()` (a mesma regra do guard) libera o destino:
    - o solicitante não vê "Ir para Aprovações";
    - gerente e auditor não veem "Nova Solicitação".

### BUG-013: centro de custo inexistente aceito

- **Causa:** a criação só conferia o centro quando o token trazia `costCenterId`/`departmentId`. Os usuários do seed não trazem, e o T05 não conferia nada. A conferência manual criou um pedido com `centroCustoId: "cc-clinica-centro"`, que não existe na StartOp, e recebeu `201`. O modal mostrava o ID cru e o "Departamento" vazio.
- **Impacto:** o centro decide o fluxo customizado, as faixas de `approval_tiers` com `costCenterId` e o isolamento do aprovador. Com um ID inventado, nada disso casava, e o pedido caía nas faixas padrão.
- **Correção:**
    - `garantirCentroDeCustoAtivo()` lê `tenants/{tenantId}/cost_centers/{id}`;
    - centro ausente (inclusive o de outro tenant) ou inativo → `400` citando o campo;
    - no T05 a conferência só roda quando o centro muda.
- **Testes e2e:** as suítes que inventavam IDs para isolar a janela de risco passaram a cadastrar o próprio centro pela API.

### BUG-014: `web-e2e` vermelho depois do #151

- **Causa:** o #151 trouxe a landing em `/` e o novo login, e mudou o botão de "Entrar na plataforma" para "Entrar". Também trocou o rótulo "Fluxo de aprovação" do modal de detalhes pelo card "Fluxo em Andamento". Os testes de tela não acompanharam.
- **Correção:** só nos testes, porque a interface nova é o design aprovado:
    - o login usa o botão "Entrar" (nome exato);
    - o teste sem login confere a landing e o redirecionamento de `/dashboard` para `/login`;
    - o modal é conferido pelos rótulos novos.
- **Resultado:** 8 de 8 passando com emuladores novos.

### BUG-015: etapa de solicitação finalizada

- **Causa:** no fluxo padrão de 2 etapas, `fluxoDaAlcada()` só punha na etapa 2 a solicitação `APROVADA`. O cabeçalho do card do fluxo era fixo em "Fluxo em Andamento".
- **Correção:**
    - `APROVADA` e `REJEITADA` ficam na etapa da decisão (2 de 2);
    - o card mostra "Fluxo Encerrado" nos drawers de Solicitações e Aprovações.

### Contrato do T06 com `versao` opcional (sem issue)

- **Causa:** a OpenAPI v0.4.0 publicada neste site marcava `versao` como opcional em `POST /solicitacoes/{id}/cancelar`. A API exige o campo (OCC, CA-05.1), como nas decisões, e responde `409 CONFLITO_VERSAO` sem ele.
- **Correção:** o `CancelamentoSolicitacaoDto` passa a ter `required: [versao]`, e a [página da API](../api/index.md) explica a regra. O código não mudou.

### Teste quebrado na branch do `#120` (sem issue)

- **Causa:** o spec do modal de detalhes usava `fakeAsync`, que precisa do `zone.js/testing`. O app é *zoneless*, então o teste falhava no CI.
- **Correção:** o teste foi trocado para esperar com `await fixture.whenStable()`. Foi corrigido na própria branch do `#120`.

## Detalhes dos bugs de 03/12/2026

### BUG-016: "Editar Solicitação" para quem não é o autor

- **Causa:** o botão usa `canEditRequest()`, que chama `isRequestOwnedByCurrentUser()`. Esse método devolve `true` para administradores e aprovadores, porque também decide o que a lista mostra.
- **Impacto:** o aprovador preenche a edição e recebe `403` no envio. A API está certa: o T05 só aceita o autor (`#154`, BUG-008). Nada é gravado.
- **Encontrado em:** conferência da primeira leva da simplificação (`alcadas-core#180`). O botão novo "Corrigir pedido" (PR `#183`) já confere a autoria do jeito certo.
- **Correção sugerida:** editar só quando `solicitante.id` é o usuário atual, como em `canCancelSelected`.
- **Situação em 03/12:** a issue `#184` foi fechada sem PR, e o botão continuava na `develop`. O PR `#204` aplica a correção sugerida. O status passa a ✅ quando ele for mesclado.

