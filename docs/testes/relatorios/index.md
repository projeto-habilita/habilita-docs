# Relatórios de Testes e Qualidade

Relatórios de validação, qualidade e conformidade do Habilita organizados por marco de entrega (Checkpoint).

| Gate / Marco | Tipo de Relatório | Documento | Status |
|---|---|---|:---:|
| **CP1** (18/10) | QA & Isolamento Multi-tenant | [Checklist de QA e Testes de Isolamento (H19)](cp1-checklist-qa.md) | ✅ Concluído |
| **CP2 / CP3** (01/11–17/11) | Suíte EP/BVA & Critérios J1–J3 | [Matriz de Rastreabilidade](../matriz.md) | ✅ Concluído |
| **CP4** (29/11) | 5 Categorias, Carga `k6`, E2E API & Triagem de Bugs | [Relatório v1 (CP4)](relatorio-v1.md) · [Laudo por SHA (`848cbe4`)](../relatorio-848cbe4.md) · [Homologação da PO](../homologacao-po-cp4.md) | ✅ Concluído |
| **HB-11** (02/12) | Laudo por SHA, QA-08 Público (`#84`), Portões de Cobertura & Pós-Deploy (`#87`) | [Laudo por SHA (`64c5aee`)](../relatorio-64c5aee.md) | 🟡 Parcial (rascunho) |

---

## Relatórios Disponíveis

- **[HB-11 — Laudo de Execução (`64c5aee`)](../relatorio-64c5aee.md)**: rascunho parcial sobre `main` (`64c5aee4ec3b3a782d8cf1329b09153995ff4318`) e API publicada (`https://makers-habilita-api.vercel.app`), contendo resultados verificados do **QA-08 (`#84`)** (baseline local `215 passed / 2 xfailed` + remoto nos 4 eixos), estrutura de portões de cobertura (`60%` global / `80%` domínio) e seções prontas para **QA-12 (`#87`)**, matriz e triagem final.
- **[Checkpoint 4 — Relatório Consolidado v1](relatorio-v1.md)** e **[Laudo de Execução (`848cbe4`)](../relatorio-848cbe4.md)**: evidência sobre `test/hab-cp4-suites-qa` (`848cbe412acec87418511c6e7c00fdf0415d5030`, com `origin/main` @ `11c0a19`), com **426 passed / 33 xfailed / 0 failed / 0 skipped**, **91,80%** de cobertura no domínio (**97,96%** no núcleo `cadastros`/`trabalhadores`/`porta`), **93,06%** global, homologação E2E via API nos 4 perfis (**38/38**), carga `k6` (`20 VUs × 60 s`) e catálogo `BUG-001`..`BUG-015` (`[PO-15]`).
- **[Checkpoint 4 — Homologação da PO](../homologacao-po-cp4.md)**: validação funcional de J1 a J3, métrica de reuso e isolamento executada pela PO em ambiente local.
- **[Checkpoint 1 — Checklist de QA e Testes de Isolamento Multi-tenant](cp1-checklist-qa.md)**: evidência dos testes `T-ISO-01` a `T-ISO-10` da história `H19` e conformidade arquitetural.

## Artefatos Exportados (`[QA-10]`)

| Gate | JUnit | Cobertura | Carga (`k6`) | Homologação E2E (4 Perfis) | Lighthouse |
|---|---|---|---|---|---|
| **CP4 (`848cbe4`)** | [junit-cp4.xml](junit-cp4.xml) | [coverage-cp4.xml](coverage-cp4.xml) | [k6-resumo-cp4.json](k6-resumo-cp4.json) *(exceção `DO-08`: ver [Operação §8](../../operacao/index.md#8-excecao-de-teste-de-carga-em-producao-do-08))* | [homologacao-e2e-cp4.json](homologacao-e2e-cp4.json) | *Pendente (telas Web `#130`–`#134`)* |
| **HB-11 (`64c5aee`)** | *Pendente (SHA congelado)* | *Pendente (SHA congelado)* | *N/A (ver exceção `DO-08` / ADR 0012)* | *Pendente (`[QA-12]` `#87` pós-deploy)* | *Pendente* |

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 14/10/2026 | @osamuelleite | Versão inicial, conciliação PO + Tech Lead. Página para os relatórios gerados pelo CI em cada gate. |
| 1.1 | 26/11/2026 | @CauaRVeloso | Inclusão dos relatórios do Checkpoint 4 (`relatorio-v1.md`) e links para os artefatos XML/JSON exportados (`[QA-10]`). |
| 1.2 | 29/11/2026 | @CauaRVeloso | Sincronização pós-rebase com `origin/main` (`d9c8938` / `8823272`) e correção da referência às telas Web (`#130`–`#134`). |
| 1.3 | 29/11/2026 | @osamuelleite | Atualização para o commit final do `#117` (`848cbe4`, com `main` @ `11c0a19`) após o merge da J5 (`#137`): JUnit, cobertura, contagens e status. |
| 1.4 | 02/12/2026 | @CauaRVeloso | Inclusão do laudo parcial HB-11 (`relatorio-64c5aee.md`) e link explícito para a homologação da PO (`homologacao-po-cp4.md`). |
