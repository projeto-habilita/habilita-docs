# Relatórios de Testes e Qualidade

Relatórios de validação, qualidade e conformidade do Habilita organizados por marco de entrega (Checkpoint).

| Gate / Marco | Tipo de Relatório | Documento | Status |
|---|---|---|:---:|
| **CP1** (18/10) | QA & Isolamento Multi-tenant | [Checklist de QA e Testes de Isolamento (H19)](cp1-checklist-qa.md) | ✅ Concluído |
| **CP2 / CP3** (01/11–17/11) | Suíte EP/BVA & Critérios J1–J3 | [Matriz de Rastreabilidade](../matriz.md) | ✅ Concluído |
| **CP4** (29/11) | 5 Categorias, Carga `k6`, E2E API & Triagem de Bugs | [Relatório v1 (CP4)](relatorio-v1.md) · [Laudo por SHA (`8823272`)](../relatorio-8823272.md) | ✅ Concluído |

---

## Relatórios Disponíveis

- **[Checkpoint 4 — Relatório Consolidado v1](relatorio-v1.md)** e **[Laudo de Execução (`8823272`)](../relatorio-8823272.md)**: evidência sobre `test/hab-cp4-suites-qa` (`8823272787069873dbca5e042d1a256917d47166`, rebased em `origin/main` @ `d9c8938`), com **398 passed / 51 xfailed (`strict=True`) / 0 failed / 0 skipped**, **92,66%** de cobertura no domínio (**97,95%** no núcleo `cadastros`/`trabalhadores`/`porta`), **93,83%** global, homologação E2E via API nos 4 perfis (**38/38**), carga `k6` (`20 VUs × 60 s`) e catálogo `BUG-001`..`BUG-015` (`[PO-15]`).
- **[Checkpoint 1 — Checklist de QA e Testes de Isolamento Multi-tenant](cp1-checklist-qa.md)**: evidência dos testes `T-ISO-01` a `T-ISO-10` da história `H19` e conformidade arquitetural.

## Artefatos Exportados (`[QA-10]`)

| Gate | JUnit | Cobertura | Carga (`k6`) | Homologação E2E (4 Perfis) | Lighthouse |
|---|---|---|---|---|---|
| **CP4 (`8823272`)** | [junit-cp4.xml](junit-cp4.xml) | [coverage-cp4.xml](coverage-cp4.xml) | [k6-resumo-cp4.json](k6-resumo-cp4.json) | [homologacao-e2e-cp4.json](homologacao-e2e-cp4.json) | *Pendente (telas Web `#130`–`#134`)* |

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 14/10/2026 | @osamuelleite | Versão inicial, conciliação PO + Tech Lead. Página para os relatórios gerados pelo CI em cada gate. |
| 1.1 | 26/11/2026 | @CauaRVeloso | Inclusão dos relatórios do Checkpoint 4 (`relatorio-v1.md`) e links para os artefatos XML/JSON exportados (`[QA-10]`). |
| 1.2 | 29/11/2026 | @CauaRVeloso | Sincronização pós-rebase com `origin/main` (`d9c8938` / `8823272`) e correção da referência às telas Web (`#130`–`#134`). |
