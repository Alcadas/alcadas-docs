# ADR-014: Fluxos Inteligentes por Categoria, Departamento e Catálogo Reutilizável de Regras

## Status
**Aceito** (implementado em `alcadas-core#187`, `#189` e `#192`).

## Data
2026-12-03

---

## Contexto

No modelo inicial do MVP (`approval_tiers`), o roteamento de aprovações dependia apenas do centro de custo e do valor da despesa. Na prática corporativa, despesas da mesma faixa de valor exigem governança diferente conforme a **categoria** (por exemplo, `TI` e `INFRAESTRUTURA` versus `VIAGENS`) e o **departamento** solicitante, além de recursos como:

- **Quórum reforçado** (`DUPLO` ou `UNANIME`) para compras sensíveis;
- **Prazo de SLA** (`slaHoras` e `slaExpiraEm`) com escalonamento automático;
- **Checagem de risco embutida** (`RISK_CHECK`) integrada ao `RiscosService` (janela de 30 dias para fracionamento e 7 dias para duplicidade);
- **Reutilização de faixas de valor** entre múltiplos fluxos sem duplicação manual de parâmetros;
- **Paridade de simulação** entre o backend (NestJS) e o frontend (Angular) para que o gestor consiga simular o impacto de uma regra antes de salvá-la e o solicitante veja a prévia antes de enviar.

---

## Decisão

1. **Resolução determinística por `categoria + departamento` com fallback hierárquico:**
   - Ao criar (`POST /solicitacoes`) ou reenviar com alteração de valor, categoria ou centro de custo (`PATCH /solicitacoes/{id}/reenviar`), a API procura um fluxo ativo em `/tenants/{tenantId}/workflows` nesta ordem:
     1. Correspondência exata `(categoria, departamento)`;
     2. Fallback da categoria `(categoria, "TODOS")`;
     3. Fallback para a alçada padrão do centro de custo (`approval_tiers`, registrando `origemFluxo = "PADRAO"`).
2. **Motor de avaliação compartilhado (`aplicarFluxo()`) em `@alcadas-core/models`:**
   - O motor de nós (`START`, `CONDITION_VALUE`, `RISK_CHECK`, `APPROVAL_LEVEL`, `ESCALATION`, `END`) vive na biblioteca compartilhada `@alcadas-core/models` (ADR-001).
   - O backend executa o motor para materializar `etapasFluxo`, `quorumFluxo`, `slaHoras`, `slaExpiraEm` e `tetoMaximo` no pedido; o frontend reutiliza o mesmo motor no Modo Simples, no Simulador de Impacto e na Torre de Controle de Fluxos.
3. **Catálogo reutilizável de regras com propagação viva (`regraCatalogoId`):**
   - Regras persistidas em `/tenants/{tenantId}/rules_catalog` podem ser referenciadas por nós de qualquer fluxo via `regraCatalogoId`.
   - Alterações nas faixas ou parâmetros de uma regra do catálogo propagam-se automaticamente na avaliação dos fluxos vinculados, sem exigir reedição manual de cada fluxo.
   - A exclusão (`DELETE /organizacao/regras/{id}`) valida integridade e impede ou limpa vínculos inconsistentes.
4. **Competência de aprovação orientada ao fluxo personalizado:**
   - Quando `origemFluxo == "CATEGORIA"`, a autorização da etapa atual respeita o cargo definido em `etapasFluxo` e o quórum configurado (`UNICO`, `DUPLO` ou `UNANIME`), preservando integralmente o bloqueio de Segregação de Funções (`SoD`, ADR-007) e o controle de concorrência otimista (`OCC`, ADR-005).
   - Em quórum `DUPLO` ou `UNANIME`, assinaturas parciais são registradas em `aprovacoesEtapaAtual` mantendo o pedido em `PENDENTE` até que aprovadores distintos completem o quórum exigido; tentativa de assinatura repetida pelo mesmo usuário retorna `409 Conflict`.

---

## Consequências

### Positivas
- **Governança granular sem código:** administradores configuram fluxos por categoria/departamento, quórum e SLA diretamente pela interface (assistente de 3 passos e editor visual), com validação de contrato (`400`/`409` em `PUT /organizacao/fluxos`).
- **Fonte única de verdade para a lógica de nós:** manter `aplicarFluxo()` em `@alcadas-core/models` reduz divergência entre a simulação na UI e a execução na API.
- **Rastreabilidade completa:** cada solicitação carrega o snapshot do fluxo resolvido (`origemFluxo`, `etapasFluxo`, `quorumFluxo`, `slaExpiraEm`), garantindo que alterações futuras nos fluxos não corrompam pedidos já em andamento nem a auditoria SHA-256.

### Negativas / Mitigações
- **Maior superfície de validação nos fluxos:** grafos malformados, ciclos ou nós desconexos podem quebrar o roteamento.
  *Mitigação:* validação estrutural estrita no `PUT /organizacao/fluxos` retornando `400 Bad Request` / `409 Conflict`, além de cobertura unitária em `libs/shared/models` e `apps/api`.
- **Diferença residual no cálculo de teto/fracionamento no navegador:** o pré-aviso de fracionamento no cliente ainda depende da janela carregada em tela até que a rota de simulação no servidor ([ADR-013](ADR-013-rota-de-simulacao.md)) seja aprovada e implementada.

---

## Referências
- `alcadas-core`:
  - `#187` (fluxos inteligentes por categoria e departamento + `aplicarFluxo()`);
  - `#189` (faixa de cobertura por categoria, Modo Simples e catálogo de regras);
  - `#192` (propagação viva `regraCatalogoId`, quórum `DUPLO`/`UNANIME`, `slaExpiraEm`, `RISK_CHECK` integrado ao `RiscosService` e `DELETE /organizacao/regras/{id}`);
  - `#209` (Torre de Controle de Fluxos, funil por etapa e Simulador de Impacto).
- [Modelo de Dados](../modelo-dados.md), [Tabela de Transições](../tabela-transicoes.md) e [ADR-013](ADR-013-rota-de-simulacao.md).
