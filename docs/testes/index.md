# Testes

Seção de garantia de qualidade, estratégia de testes, rastreabilidade de requisitos e evidências de execução do Habilita.

## Navegação da seção

- **[Estratégia de testes](estrategia.md):** riscos priorizados, níveis de teste, tabelas EP/BVA (`T-VAL-*`, `T-SEM-*`, `T-UPL-*`, `T-REJ-*`, `T-CPF-*`, `T-ACE-*`, `T-RL-*`, `T-J1..J3-*`), matriz de autorização e severidade de defeitos.
- **[Matriz de rastreabilidade](matriz.md):** cobertura **100% dos 78 critérios de aceite Must** (`H01..H05`, `H07..H16`, `H18..H20`, `H23`), ligando cada critério às suítes, categorias, resultados reais, relatórios e CI.
- **[Relatórios de testes e qualidade](relatorios/index.md):**
  - **[CP4 — Laudo de QA (`848cbe4`)](relatorio-848cbe4.md)** e **[Relatório Consolidado v1](relatorios/relatorio-v1.md)** (5 categorias, homologação E2E 4 perfis, catálogo `BUG-001`..`BUG-015` e artefatos XML/JSON).
  - **[CP1 — Checklist de QA e Isolamento Multi-tenant](relatorios/cp1-checklist-qa.md)**.

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 14/10/2026 | @osamuelleite | Versão inicial, conciliação PO + Tech Lead. Página de entrada da seção Testes. |
| 1.1 | 26/11/2026 | @CauaRVeloso | Inclusão dos links para a matriz 100% Must (`[QA-06]`) e para os laudos e artefatos do Checkpoint 4 (`relatorio-v1.md`). |
| 1.2 | 29/11/2026 | @CauaRVeloso | Sincronização com o laudo final pós-rebase (`relatorio-8823272.md` sobre `origin/main` @ `d9c8938`). |
| 1.3 | 29/11/2026 | @osamuelleite | Atualização para o commit final do `#117` (`848cbe4`, com `main` @ `11c0a19`) após o merge da J5 (`#137`): JUnit, cobertura, contagens e status. |
