# CLAUDE.md — alcadas-docs

Site MkDocs Material publicado no GitHub Pages. Ele guarda a documentação do Alçadas: requisitos, ADRs, contrato OpenAPI, testes, governança, FinOps e relatórios de sprint. O código fica no [`alcadas-core`](https://github.com/Alcadas/alcadas-core), que tem o próprio `CLAUDE.md`.

## Comandos (iguais ao CI)

```bash
pip install -r requirements.txt
mkdocs build --strict          # link quebrado ou página fora do nav reprova o PR
mkdocs serve                   # http://127.0.0.1:8000
npx --yes @apidevtools/swagger-cli@4.0.4 validate docs/api/openapi.yaml
```

O deploy (`deploy-docs.yml`) roda só a partir da `main`.

## Regras

- **Branches:** `docs/#<issue>-descricao` a partir da `main`, que é a única branch longa deste repositório. Os PRs vão para a `main`, que é protegida (1 aprovação e CI verde).
- **Commits:** Conventional Commits em português. Preencha o `.github/PULL_REQUEST_TEMPLATE.md` com a DoD.
- **Página nova:** entra no `nav` do `mkdocs.yml`.
- **Rota da API mudou:**
    - atualize o `docs/api/openapi.yaml`, a `info.version` e o "Histórico de versões" de `docs/api/index.md`;
    - marque `x-implementado` como `true` (na `develop`), `em-revisao` (PR aberto) ou `false` (futuro).
- **Decisão técnica nova ou contrária a uma anterior:** vira ADR em `docs/arquitetura/adrs/` e entra no catálogo `adrs/index.md`.
- **Dados pessoais:** nenhum dado pessoal de entrevistados, nenhum segredo.
- **Relatórios de sprint:** use só dados conferidos no GitHub (PRs, aprovações, issues). O que depende da equipe (gate, feedback, retrospectiva) fica _a preencher pela equipe_.

## Fatos que costumam sair errado

- **Produção:**
    - API: `https://alcadas-core.onrender.com/api`
    - frontend: `https://alcadas-producao-f40ec.web.app`
    - `alcadas-api.onrender.com` e `alcadas-app.web.app` **não existem** (`alcadas-core#153`). As menções na ADR-012 são históricas.
- **Teste de contrato:** o `alcadas-core` usa a cópia v0.1 do contrato em `apps/api-e2e/contrato/openapi.yaml`. Mudar este arquivo não quebra o CI do core.
- **Bugs:** a lista viva fica em `docs/testes/registro-bugs.md` (BUG-00x ↔ issue ↔ teste). O `relatorio-v1.md` é uma foto de 24/11.

## Registro de mudanças significativas

- **02/12/2026:**
    - OpenAPI v0.4.0 com os domínios reais e as rotas novas: T05, T06, `/organizacao/fluxos`, membros de departamento e a exportação da trilha implementada.
    - Relatório da Sprint 4.
    - Registro de Bugs, com BUG-010 a BUG-014, da conferência com o app rodando.
    - OpenAPI v0.4.1: centro de custo precisa existir e estar ativo no tenant (`alcadas-core#169`), e `versao` é obrigatória no cancelamento.
    - Domínios corrigidos na ADR-011.
- **03/12/2026:**
    - Checklist da segunda leva da simplificação (`docs/visao-produto/segunda-leva-simplificacao.md`): itens que dependem de design ou produto, e os achados da primeira leva (`alcadas-core#178` a `#180`).
    - BUG-016 no Registro de Bugs (`alcadas-core#184`), em aberto.
    - Itens 6 a 9 do checklist: cabeçalho e campo "Unidade" do Editor de Fluxo, modo inicial (contraria o `alcadas-core#189`) e trilha do pedido. Aguardam validação da equipe antes de virar código.
- **03/12/2026 (decisões da segunda leva):**
    - Itens 1, 3 e 6 a 9 do checklist e parte dos achados do item 5 marcados com a decisão, a issue e o PR (`alcadas-core#194` a `#204`). O item 4 virou a ADR-013, e o item 2 continua a decidir.
    - ADR-013 (proposta): rota `POST /solicitacoes/simulacao`, que depende de trocar a leitura da coleção inteira no `RiscosService` por consulta indexada.
    - `CA-12.4` (anexos) suspenso em Histórias de Usuário, Rastreabilidade e RF10.
    - Achado: o `GET /solicitacoes` devolve o tenant inteiro para qualquer papel. Decisão pendente.
    - BUG-016: a `#184` foi fechada sem correção. O PR `alcadas-core#204` corrigiu e foi mesclado.
- **03/12/2026 (OpenAPI v0.5.0 e ADR-014):** contrato `docs/api/openapi.yaml` atualizado para `v0.5.0` (`DELETE /organizacao/regras/{id}`, campos de fluxo/quórum/SLA em `SolicitacaoResponseDto`, `409` de assinatura duplicada e validações `400`/`409` em `PUT /organizacao/fluxos`); criada `ADR-014` (fluxos inteligentes por categoria/departamento e catálogo de regras); atualizados `modelo-dados.md`, `tabela-transicoes.md`, `regras-repositorio.md`, `estrategia_de_testes.md`, `relatorio-sprint-4.md` e `segunda-leva-simplificacao.md` com as entregas `#187`–`#209`.
