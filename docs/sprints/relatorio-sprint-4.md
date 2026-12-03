# Relatório da Sprint 4 — Qualidade e Estabilização

| Atributo | Descrição |
| :--- | :--- |
| **Sprint** | Sprint 4 (Semanas S7 e S8) |
| **Período** | 16/11/2026 a 29/11/2026 (PRs mergeados de 17/11 a 29/11) |
| **Checkpoint** | Checkpoint 4 — Qualidade e Estabilização (gate em 29/11/2026) |
| **Cliente/Parceiro** | Startop LTDA — Julia Campos Santana |
| **Responsável pelo relatório** | _a preencher pela equipe_ |
| **Data de emissão** | 02/12/2026 |

---

## 1. Objetivo da Sprint

Estabilizar o Alçadas publicado no CP3. O foco foi fechar os critérios de aceite com testes automatizados, colocar CI/CD com preview e deploy automático, medir latência e custo e corrigir os bugs de RBAC e de regra de negócio encontrados na homologação, conforme o [Cronograma](../visao-produto/cronograma.md).

---

## 2. Resumo Executivo

Foram **28 PRs mergeados**: 27 no `alcadas-core` e 1 no `alcadas-docs`. O que a sprint entregou:

- **Testes:**
  - teste de contrato contra o OpenAPI (`#93`);
  - matriz de autorização das jornadas 1 a 3 (`#94`);
  - partição de equivalência e valor limite (`#95`);
  - critérios de aceite restantes das US-01 a US-05 (`#98`).
- **Esteira:**
  - CI/CD com preview em PRs, deploy automático e proteção da `main` (`#106`);
  - `gitleaks` (`#102`);
  - trilhas paralelas com varredura de dependências e da imagem e smoke pós-deploy (`#132`).
- **Operação:**
  - monitoramento com UptimeRobot e guia de deploy e rollback (`#127`);
  - exportação manual do Firestore e relatório FinOps do CP4 (`#133`);
  - carga local com p95 (`#134`).
- **Correções:**
  - teto do Gerente na primeira tentativa (BUG-005, `#128`);
  - reenvio acima do limite (`#135`);
  - associação entre departamento e unidade (`#136`);
  - RBAC da seed de produção (`#104`, `#105`).

Depois do gate (30/11 a 02/12) entraram:

- motor de riscos com exportação da trilha (`#140`, `#141`);
- categoria ligada ao fluxo de aprovação (`#146`);
- membros do departamento (`#145`);
- reorganização das configurações (`#147`);
- smoke test da URL publicada (`#148`).

Em 03/12 também foram entregues no `alcadas-core`:

- fluxos inteligentes por categoria e departamento + motor `aplicarFluxo()` (`#187`);
- melhorias de IHC e navegação (`#188`) e simplificação de fluxos, Modo Simples e catálogo de regras (`#189`);
- integração completa de regras vivas (`regraCatalogoId`), quórum `DUPLO`/`UNANIME`, `slaExpiraEm`, tela real de auditoria SHA-256, notificações e `DELETE /organizacao/regras/{id}` (`#192`);
- visualização da trilha de auditoria em grafo (`#206`);
- otimização do GitHub Actions com `nx affected`, E2E paralelo e reuso de artefato no deploy (`#207`);
- release `develop` → `main` em produção (`#208`);
- Navegação Onda 3 (`Ctrl+K`, 404, `/solicitacoes/nova`) e Torre de Controle de Fluxos (`#209`, aberto para revisão).

| Indicador | Valor |
| :--- | :-: |
| Pull Requests mergeados | 28 (27 no `alcadas-core`, 1 no `alcadas-docs`) |
| PRs com aprovação registrada de outra pessoa | 20 de 28 |
| Issues fechadas no período | 28 (26 no `alcadas-core`, 2 no `alcadas-docs`) |
| Marco "Checkpoint 4" no `alcadas-core` (em 02/12) | 22 fechadas · 1 aberta |
| Gasto em nuvem | US$ 0,00 ([FinOps](../finops/index.md)) |
| Resultado do Checkpoint 4 | _a preencher pela equipe_ |

Oito PRs foram mergeados sem aprovação registrada: `#99`, `#100`, `#101`, `#102`, `#104`, `#105`, `#127` e `#95`. A [DoD](../governanca/dod.md) exige uma aprovação, e a proteção da `develop` passou a barrar isso depois do `#106`.

---

## 3. Histórico de Pull Requests

| PR | Autor | Merge | Título | Aprovação |
| :-- | :-- | :-: | :-- | :-- |
| `alcadas-core#91` | Szervinsk | 17/11 | Release para main v2 | phenric26 |
| `alcadas-core#93` | leticiadsp | 19/11 | test(contrato): valida respostas da API contra o OpenAPI v0.1 | Szervinsk, phenric26 |
| `alcadas-core#94` | leticiadsp | 20/11 | test(autorizacao): matriz de acesso das jornadas 1 a 3 | Szervinsk, phenric26 |
| `alcadas-core#95` | leticiadsp | 20/11 | test(ep-bva): partição de equivalência e valor limite | — |
| `alcadas-core#98` | leticiadsp | 20/11 | test(criterios): CAs restantes das US-01 a US-05 | phenric26 |
| `alcadas-core#99` | phenric26 | 20/11 | Develop | — |
| `alcadas-core#100` | phenric26 | 20/11 | fix(limits): colisão de ID de nós e storage isolado nos testes | — |
| `alcadas-core#101` | phenric26 | 22/11 | feat(web): ambiente de produção sem atalhos de dev e com logs higienizados (`#38`) | — |
| `alcadas-core#102` | phenric26 | 22/11 | feat(ci): `gitleaks` e credencial com menor privilégio (`#51`) | — |
| `alcadas-core#103` | phenric26 | 22/11 | Develop | SchneiderCode1 |
| `alcadas-core#104` | phenric26 | 23/11 | fix(web): RBAC e SoD dos usuários da seed em produção | — |
| `alcadas-core#105` | phenric26 | 23/11 | Fix/rbac permissões seed produção | — |
| `alcadas-core#106` | phenric26 | 23/11 | feat(ci): CI/CD com preview, deploy automático e proteção da `main` (`#48`) | SchneiderCode1 |
| `alcadas-core#108` | anacllaraxy | 24/11 | Espera a API do Render acordar (`#40`) | Szervinsk |
| `alcadas-core#124` | anacllaraxy | 28/11 | Remove o botão de acesso à conta de terceiro (`#114`) | phenric26 |
| `alcadas-core#126` | anacllaraxy | 28/11 | Tutorial da primeira inicialização (`#109`) | phenric26 |
| `alcadas-core#127` | phenric26 | 28/11 | docs(cloud): UptimeRobot, deploy e rollback (`#53`) | — |
| `alcadas-core#128` | phenric26 | 29/11 | fix(api): Gerente acima do teto barrado na primeira tentativa (`#107`) | Szervinsk |
| `alcadas-core#132` | phenric26 | 29/11 | ci(cp4): trilhas paralelas, scans e smoke pós-deploy (`#129`) | Szervinsk |
| `alcadas-core#133` | phenric26 | 29/11 | feat(ops): exportação do Firestore e FinOps CP4 (`#130`) | Szervinsk |
| `alcadas-core#134` | phenric26 | 29/11 | test(cp4): carga local p95 e relatório de latência (`#131`) | Szervinsk |
| `alcadas-core#135` | LuizFelipe81 | 29/11 | fix(solicitacoes): bloqueia reenvio acima do limite e reavalia riscos | phenric26 |
| `alcadas-core#136` | LuizFelipe81 | 29/11 | Associação entre departamento e unidade (`#110`) | phenric26 |
| `alcadas-core#137` | anacllaraxy | 29/11 | Remove a busca da sidebar (`#112`) | phenric26 |
| `alcadas-core#142` | anacllaraxy | 29/11 | Remove os botões de calendário e alertas do page header | phenric26 |
| `alcadas-core#143` | LuizFelipe81 | 29/11 | Cargo único dos funcionários (`#114`) | phenric26 |
| `alcadas-core#144` | anacllaraxy | 29/11 | Ações do page header sem sobrepor as abas | phenric26 |
| `alcadas-docs#24` | leticiadsp | 22/11 | docs(rastreabilidade): cada CA das jornadas 1 a 3 ligado ao caso de teste | phenric26 |

---

## 4. Bugs

Os bugs encontrados e corrigidos estão no [Registro de Bugs](../testes/registro-bugs.md). Na sprint fecharam o BUG-005 (`#107`) e as correções de reenvio (`#109`) e de departamento e unidade (`#110`). Na revisão de 02/12 entraram quatro novos:

- BUG-006: RBAC de `/organizacao/fluxos` (`#152`);
- BUG-007: domínios de produção errados (`#153`);
- BUG-008: o T05 não conferia a autoria (`#154`);
- BUG-009: `npm audit` crítico no `websocket-driver` (`#161`), já corrigido na `develop`.

Na conferência com o app rodando, de 02 a 03/12, entraram mais seis. Todos estão na `develop` (PRs `#164`, `#166`, `#168`, `#171`, `#172` e `#174`):

- BUG-010: o dashboard chamava `GET /saas/tenants` para todos os papéis (`#163`);
- BUG-011: moeda e números no formato americano (`#165`);
- BUG-012: atalhos do dashboard para papéis sem acesso (`#167`);
- BUG-013: solicitação aceitava centro de custo inexistente no tenant (`#169`);
- BUG-014: `web-e2e` vermelho na `develop` depois da landing e do novo login (`#170`);
- BUG-015: solicitação rejeitada aparecia como "Etapa 1 de 2" (`#173`).

---

## 5. Pendências e Impedimentos

| Item | Situação |
| :--- | :--- |
| `alcadas-core#118`: uso do orçamento mensal do departamento | Decisão do PO e do cliente. O campo "Teto Orçamentário Mensal" continua só informativo. |
| `alcadas-core#123`: "Menu mais coletado" | Decisão do PO e do cliente. Precisa de esclarecimento. |
| `alcadas-core#111`: associação entre departamento e unidade | Corrigida no `#136`. Falta fechar a issue. |
| `alcadas-core#120` e `#121`: detalhes da solicitação e Galeria de Modelos | Na `develop` desde 02/12 (`#156` e `#150`). |
| `alcadas-core#122`: Kanban | Spike fora do escopo desta entrega. |
| `alcadas-docs#19`: aval do professor para as exceções da ADR-011 | Aguardando resposta. |

---

## 6. Feedback do Checkpoint 4 e Retrospectiva

_a preencher pela equipe_

---

## 7. Próximos Passos — Sprint 5 (Demo Day)

- `#120`, `#121`, `#152`, `#153`, `#154`, `#155`, `#163`, `#165`, `#167`, `#169`, `#170`, `#173` e `#175` já estão na `develop` (02 e 03/12). Falta a release para a `main`.
- Fechar as decisões `#118` e `#123` com o cliente.
- Ensaiar a demonstração na URL publicada (`https://alcadas-producao-f40ec.web.app`), acordando a API do Render antes.
