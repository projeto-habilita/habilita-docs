# Relatório de Execução e Laudo de QA — CP4 (`848cbe4`)

| Campo | Valor |
|---|---|
| **Marco / Gate** | Checkpoint 4 — Qualidade, Segurança, Carga e Homologação E2E |
| **Data da Execução** | 29/11/2026 (suítes/cobertura pós-rebase) · 26/11/2026 (carga `k6` e E2E API locais) |
| **Repositório Alvo** | `projeto-habilita/Habilita` (`apps/api`) |
| **Base Auditada** | `origin/main` @ `11c0a19` (inclui `#118`, `#130`–`#134`, `#136`–`#139`) |
| **Branch / Commit QA** | `test/hab-cp4-suites-qa` (`848cbe4` / `848cbe412acec87418511c6e7c00fdf0415d5030`) |
| **CI Oficial (`PR #117`)** | [Execução verde CI](https://github.com/projeto-habilita/Habilita/actions/runs/46343375118) |
| **Entregas Vinculadas** | `[QA-05]` (#83), `[QA-06]` (#34), `[QA-07]` (#35), `[QA-08]` (#84), `[QA-09]` (#85), `[QA-10]` (#36), `[QA-11]` (#86/#115), `[QA-13]` (#88), `[QA-14]` (#89), `[QA-15]` (#90), `[PO-15]` (#28) |
| **Relatório Consolidado** | [Relatório v1 (CP4)](relatorios/relatorio-v1.md) |
| **Matriz de Rastreabilidade** | [Matriz 100% Must (78 CAs)](matriz.md) |

---

## 1. Sumário Executivo e Parecer de QA

A execução da suíte consolidada do Checkpoint 4 no commit `848cbe4` (com `origin/main` @ `11c0a19`) atingiu **100% de aprovação nos testes automatizados ativos** (**426 passed**, **33 xfailed**, **0 failed**, **0 skipped**, além de 2 testes marcados `@pytest.mark.integration` deselecionados nesta rodada), com **91,80% de cobertura no domínio completo** (`1.321/1.439` stmts, incluindo `jobs` e `portaria`; **97,96%** no núcleo `cadastros/*` + `trabalhadores/*` + `armazenamento/porta.py`, meta `>= 80%`) e **93,06% de cobertura global** (`1.744/1.874` stmts, meta `>= 60%`).

Em Docker Compose completo (API + Firebase Auth/Firestore Emulators + Supabase Storage local, sessão de 26/11 sobre a base `b8fef43`), a homologação E2E via API nos 4 perfis canônicos (`[QA-05]`) aprovou **38/38 verificações** sem falhas, e o teste de carga `k6` (`20 VUs × 60 s`) processou **2.509 requisições com 0,00% de erro**, aprovando o `p95` de escrita (**1.063,27 ms** `<= 1.500 ms`), mas identificando **violação do `p95` de leitura** (**1.507,45 ms** `> 800 ms`) devido a consultas `.stream()` sem `.limit()` sob container limitado a `0.5` CPU (`BUG-013` / `#122`).

Para a triagem `[PO-15]` (#28), após os merges de `#118` e `#136`, restam **0 defeitos de severidade Crítica abertos** (`BUG-015` / `#135` já corrigido em `#136`), **1 defeito de severidade Alta aberto** (`BUG-010` / `#119` — divergência RBAC `analista_sst`), **4 Médios abertos** (`#116`, `#120`, `#121`, `#122`) e **1 Baixo aberto** (`#123`), além de **9 defeitos já resolvidos** (`BUG-001`..`BUG-008` e `BUG-015`). O escopo dependente de terceiros consiste na validação E2E das telas Web recentemente mescladas (`PRs #130`–`#134`), nas 3 operações restantes da API (`/contratos/{contratoId}/conformidade`, `/painel/contratos` e `/auditoria`; a portaria entrou com o `#137`) e na URL pública da API no **Render** (`#142` / `[QA-08]`).

---

## 2. Resultados das 5 Categorias do CP4

### 2.1 Categoria 1 — Unidade, Integração, Limites de Upload e Cobertura (`[QA-11]`, `[QA-13]`, `[QA-14]`, `[QA-15]`)

- **Comando executado:** `uv run --with pytest-cov pytest -m "not integration" --cov=habilita --cov-report=term-missing --cov-report=xml:coverage-cp4.xml --junitxml=junit-cp4.xml` (Linux, com `HABILITA_OPENAPI_PATH` apontando para o `openapi.yaml` da `main`).
- **Totais:** **459 testes executados** (`426 passed`, `33 xfailed`, `0 failed`, `0 skipped`, `2 deselected`) em `29,250 s`.
- **Verificações estáticas e segurança:** `uv run lint-imports` (`1 kept, 0 broken`) na mesma execução; no [CI](https://github.com/projeto-habilita/Habilita/actions/runs/46343375118) do `848cbe4`, concluído com sucesso (inclui `api-qualidade`, `segredos`, `api-testes` e `ci-ok`).

| Suíte | Total | Passed | Xfailed | Escopo |
|---|---:|---:|---:|---|
| `test_armazenamento_memoria.py` | 20 | 20 | 0 | Validação de caminhos, traversal e bucket em memória |
| `test_autorizacao_rotas.py` | 217 | 192 | 25 | Matriz 100% rotas × papéis × multi-tenant + guardrails `HABILITA_BASE_URL` |
| `test_cobertura_dominio_qa11.py` | 10 | 10 | 0 | Ramos descobertos de domínio, repositórios e storage (`[QA-11]`) |
| `test_contrato_openapi.py` | 37 | 32 | 5 | Conformidade OpenAPI e RFC 9457 (`[QA-09]`) |
| `test_cors.py` | 6 | 6 | 0 | Política CORS e preflight |
| `test_do14_exportar_firestore.py` | 5 | 5 | 0 | Exportação manual somente leitura do Firestore (`#138` `[DO-14]`) |
| `test_falhas_e_timeouts.py` | 32 | 32 | 0 | Falhas Firestore/Supabase, timeouts e regressões `#112`/`#114` ativas e passando |
| `test_firestore_repositorios.py` | 5 | 5 | 0 | Repositórios Firestore e HMAC CPF |
| `test_h19_isolamento_tenant.py` | 7 | 5 | 2 | Isolamento multi-tenant e Rules deny-all (`H19`) |
| `test_j1_contratos_cadastros.py` | 11 | 11 | 0 | Jornada J1 (terceirizadas, tipos, contratos, matriz) |
| `test_j1_j3_criterios_complementares.py` | 21 | 20 | 1 | Critérios complementares J1–J3 e reuso `H11` (só `H01.CA6` `/auditoria` em `xfail`) |
| `test_j2_j3_trabalhadores_documentos.py` | 17 | 17 | 0 | Jornadas J2 e J3 (trabalhadores, upload, fila, revisão) |
| `test_j4_j5_especificacao_qa14_qa15.py` | 4 | 4 | 0 | `[QA-14]` job diário (`#118`) e `[QA-15]` sigilo da portaria (`#137`) passando |
| `test_job_diario_e_logs_json.py` | 12 | 12 | 0 | Job diário, logs JSON e correções `#112`–`#114` (`#118`) |
| `test_portaria_j5.py` | 10 | 10 | 0 | Consulta de liberação e registro de acesso (J5, `#137`) |
| `test_pr32_revisao_criterios.py` | 18 | 18 | 0 | Critérios de revisão J1–J3 e `H07.CA4` |
| `test_saude_sessao_e_erros.py` | 6 | 6 | 0 | `/healthz`, `/readyz`, `/me`, paginação e `Problem Details` |
| `test_upload_limites_qa13.py` | 21 | 21 | 0 | BVA upload: 4,9 MB / 4.999.999 / 5.000.000 (`201`), `5.000.001` / 5,1 MB (`413`), 0 B (`400`), magic bytes (`415`) |
| **Total** | **459** | **426** | **33** | **0 falhas, 0 skips** |

> **Nota (01/12/2026):** os valores de BVA de upload acima (4.999.999 / 5.000.000 / 5.000.001 bytes) refletem o limite vigente na execução deste laudo. Após este laudo, o teto passou para **4.400.000 bytes (4,4 MB)** por causa do limite de corpo da Vercel ([ADR 0011 — D6](../arquitetura/adr/0011-divergencias-caderno.md), [Habilita #145](https://github.com/projeto-habilita/Habilita/pull/145)). Os testes foram atualizados e o CI passou ([execução](https://github.com/projeto-habilita/Habilita/actions/runs/46453689356)). Casos vigentes em [Estratégia de testes](estrategia.md) (T-UPL-02, T-UPL-03, T-UPL-11).

#### Cobertura de Código (`coverage-cp4.xml`)

| Módulo | Statements | Miss | Cobertura |
|---|---:|---:|---:|
| `src/habilita/__init__.py` | 0 | 0 | 100% |
| `src/habilita/__main__.py` | 7 | 7 | 0% |
| `src/habilita/armazenamento/__init__.py` | 3 | 0 | 100% |
| `src/habilita/armazenamento/porta.py` | 50 | 0 | 100% |
| `src/habilita/armazenamento/supabase.py` | 93 | 0 | 100% |
| `src/habilita/cadastros/repositorio.py` | 250 | 1 | 99,60% |
| `src/habilita/cadastros/rotas.py` | 51 | 0 | 100% |
| `src/habilita/cadastros/schemas.py` | 76 | 0 | 100% |
| `src/habilita/comum/auth.py` | 51 | 0 | 100% |
| `src/habilita/comum/erros.py` | 66 | 0 | 100% |
| `src/habilita/comum/firestore.py` | 62 | 5 | 91,94% |
| `src/habilita/config.py` | 61 | 0 | 100% |
| `src/habilita/jobs/__init__.py` | 0 | 0 | 100% |
| `src/habilita/jobs/rotas.py` | 227 | 71 | 68,72% |
| `src/habilita/main.py` | 49 | 0 | 100% |
| `src/habilita/portaria/__init__.py` | 0 | 0 | 100% |
| `src/habilita/portaria/rotas.py` | 184 | 26 | 85,87% |
| `src/habilita/saude/__init__.py` | 0 | 0 | 100% |
| `src/habilita/saude/rotas.py` | 28 | 0 | 100% |
| `src/habilita/sessao/rotas.py` | 15 | 0 | 100% |
| `src/habilita/trabalhadores/repositorio.py` | 397 | 18 | 95,47% |
| `src/habilita/trabalhadores/rotas.py` | 112 | 1 | 99,11% |
| `src/habilita/trabalhadores/schemas.py` | 92 | 1 | 98,91% |
| **Domínio Núcleo (`cadastros/*` + `trabalhadores/*` + `armazenamento/porta.py`)** | **1.028** | **21** | **97,96%** |
| **Domínio Completo (com `jobs/rotas.py` e `portaria/rotas.py`)** | **1.439** | **118** | **91,80%** *(meta >= 80%)* |
| **Global (`TOTAL`)** | **1.874** | **130** | **93,06%** *(meta >= 60%)* |

---

### 2.2 Categoria 2 — Contrato OpenAPI (`test_contrato_openapi.py`)

- Validação das **29 operações (25 caminhos)** do `openapi.yaml` contra `/openapi.json` e chamadas HTTP reais com verificação de **RFC 9457** (`application/problem+json`: `type`, `title`, `status`, `detail`, `instance`): **32 passed, 5 xfailed (`strict=True`)**.
- **Divergências ainda abertas:**
  - `3` operações ainda ausentes em `11c0a19` (`GET /contratos/{contratoId}/conformidade`, `GET /painel/contratos`, `GET /auditoria`). `POST /liberacoes/consultas` e `POST /acessos` entraram com o `#137`.
  - Schema `Pendencia` retorna `tipoNome` em vez de `tipoDocumentoNome` (`BUG-011` / `#120`).
  - `GET /documentos` aceita query param `statusRevisao` em vez de `status` (`BUG-012` / `#121`).

---

### 2.3 Categoria 3 — Matriz 100% Rotas × Autorização / Multi-tenant (`test_autorizacao_rotas.py` + `test_h19_isolamento_tenant.py`)

- **217 casos parametrizados** em `test_autorizacao_rotas.py` cobrindo todas as **29 operações** nos 4 eixos obrigatórios (`sem token -> 401`, `token inválido/expirado -> 401`, `papel não autorizado -> 403`, `cross-tenant / cross-terceirizada -> 404` conforme ADR 0002) + verificação unitária dos guardrails remotos: **192 passed, 25 xfailed (`strict=True`)**.
- **Prontidão Render (`[QA-08]` #84):** suporte a `HABILITA_BASE_URL` via `httpx.Client` operando estritamente em modo somente leitura (operações mutáveis ignoradas com `pytest.skip` e ausência de `HABILITA_TOKEN_*` falha imediatamente com `pytest.fail` sem fallback simulado).
- **Divergência detectada:** `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos` aceitam `analista_sst` na API, contrariando `x-papeis: [admin_contratante, terceirizada]` no `openapi.yaml` (`BUG-010` / `#119`).
- **Teste desatualizado:** `test_h19_ca1_t_iso_04_portaria_consulta_cpf_outro_tenant_retorna_nao_cadastrado` segue em `xfail` (`strict=False`) porque exige o campo `contratosAptos: []`, que não está na resposta definida no `openapi.yaml`; pela ADR 0008, a portaria não recebe dado de contrato. Executado com `--runxfail`, ele falha nessa asserção, depois de passar pelas verificações de `200`, `NAO_CADASTRADO` e ausência do trabalhador. O isolamento é coberto por `test_h04_ca3_porteiro_consulta_cpf_nao_cadastrado_ou_outro_tenant`.

---

### 2.4 Categoria 4 — Falhas, Timeouts e Resiliência (`test_falhas_e_timeouts.py`)

- **32 casos executados (`32 passed, 0 xfailed`)**:
  - Indisponibilidade e timeouts do Firestore no `/readyz` (`503` sem vazar stack trace) e propagação segura nos repositórios;
  - Bloqueio de fallback em memória fora de `app_env == "local"` (`ci` e `prod`);
  - Falhas em `SupabaseArmazenamento`: `httpx.TimeoutException`, `httpx.ConnectError`, HTTP `500/502/403`, JSON inválido/truncado em signed URL e redirecionamento inesperado;
  - Payloads malformados, CPFs inválidos, datas inválidas e `Content-Type` incorreto tratados em `application/problem+json` sem stack trace.
  - Regressões **`#112` (`BUG-006`) e `#114` (`BUG-008`)** ativas e **passando** após os merges de `#118` e `#136`.

---

### 2.5 Categoria 5 — Carga Local `k6` (ADR 0010 / ADR 0012)

- Execução contra Docker Compose local (`http://127.0.0.1:8000`, rodada de 26/11 sobre a base `b8fef43`) com **20 VUs concorrentes por 60 s**, autenticação real via Firebase Auth Emulator e guardrails ADR 0012 ativos (`ALVO=local` obrigatório; `ALVO=producao` limitado a `<= 5 VUs`, `<= 5 req/s`, `<= 500 reqs`):

| Métrica | Resultado Medido | Meta (RNF04 / Estratégia) | Status |
|---|---:|---:|:---:|
| Requisições totais / Iterações | `2.509` / `471` | — | ℹ️ |
| Vazão média (`rps`) | `41,01 req/s` | — | ℹ️ |
| Taxa de falha HTTP (`http_req_failed`) | `0,00%` (`0/2.509`) | `< 1,00%` | ✅ |
| Checks aprovados | `2.503/2.503` (`100%`) | `100%` | ✅ |
| `p95` escrita (`tipo:escrita`) | **`1.063,27 ms`** (`avg: 520,15 ms`, `max: 1.551,21 ms`) | `<= 1.500 ms` | ✅ |
| `p95` leitura (`tipo:leitura`) | **`1.507,45 ms`** (`avg: 426,02 ms`, `max: 2.585,49 ms`) | `<= 800 ms` | ⚠️ **Violado (`BUG-013` / `#122`)** |
| `p95` global | `1.462,30 ms` (`avg: 448,25 ms`) | — | ℹ️ |

---

## 3. Homologação E2E via API nos 4 Perfis (`[QA-05]` #83)

Executada em Docker Compose completo via `apps/api/tests/carga/executar_homologacao_e2e.py` com tokens reais do Firebase Auth Emulator (`127.0.0.1:9099`, base `b8fef43` em 26/11):

- **Resultado geral:** **38/38 verificações aprovadas (`0` falhas)** ([homologacao-e2e-cp4.json](relatorios/homologacao-e2e-cp4.json)).
- **Cobertura validada ponta a ponta:**
  - `/healthz` (`200`), `/readyz` (`200`) e `GET /me` nos 4 perfis (`admin_contratante`, `analista_sst`, `terceirizada`, `porteiro`).
  - **J1 (`admin_contratante`):** criação de terceirizada, tipo de documento, contrato e definição de exigências (`versaoMatriz=1`).
  - **J2 (`terceirizada`):** cadastro de trabalhador com CPF mascarado (`***.663.337-**`), alocação (`VERMELHO`, 2 pendências), uploads PDF fictícios no Supabase Storage local + download via signed URL (`200`, `sha256_match=True`).
  - **J3 (`analista_sst`):** listagem da fila (`total_pendentes=6`), bloqueio de motivo `< 10` chars (`400`), rejeição válida (`200`), conflito `409` ao aprovar documento rejeitado, aprovação de ASO/NR10 e recálculo de semáforo (`VERMELHO -> VERDE`).
  - **RBAC e Isolamento:** `porteiro` bloqueado (`403`) em rotas de gestão; `terceirizada` bloqueada (`403`) em aprovação; cross-tenant (`tnt_beta -> tnt_alfa`) e cross-terceirizada (`ter_alfa_2 -> ter_alfa_1`) retornando `404` em todas as rotas; sonda J5 `POST /liberacoes/consultas` retornando `404` naquela rodada, anterior ao merge do `#137`. A carga e a E2E **não cobrem a portaria**.

---

## 4. Catálogo Padronizado de Defeitos (`BUG-001`..`BUG-015`) e Triagem (`[PO-15]` #28)

Severidades classificadas conforme [Estratégia de Testes §11](estrategia.md#11-severidade-de-defeitos): **Crítica** (bloqueia merge/deploy), **Alta** (corrigir na sprint corrente), **Média** (priorizar no backlog), **Baixa** (backlog).

### 4.1 Resumo Executivo para Triagem (`[PO-15]`)

| Severidade | Resolvidos | Abertos | Bloqueia Demo Day / Deploy? |
|---|---:|---:|---|
| **Crítica** | 1 | **0** | Não há defeito crítico aberto (`BUG-015` / `#135` já corrigido em `#136`; isolamento multi-tenant, upload privado e CPF protegidos) |
| **Alta** | 5 | **1** | Restou apenas divergência RBAC `analista_sst` (`BUG-010` / `#119`); `#112` e `#113` já resolvidos em `#118` |
| **Média** | 3 | **4** | `#114` já resolvido (`#118`/`#136`). Abertos: `#116` (keep-alive), `#120`/`#121` (contrato) e `#122` (`p95` leitura `k6`) |
| **Baixa** | 0 | **1** | Backlog: ordenação fila por `id` / fallback memória 15 min (`BUG-014` / `#123`) |
| **Total** | **9** | **6** | **15 registros catalogados (`BUG-001`..`BUG-015`)** |

### 4.2 Tabela Consolidada (`BUG-001`..`BUG-015`)

| ID | Severidade | Componente / Jornada | Resumo | Status | Issue / Commit / Regressão |
|---|---|---|---|---|---|
| `BUG-001` | **Alta** | `cadastros/repositorio.py` · J1 (`H01.CA3`) | `criar_contrato` fixava `vigente=True` ignorando `dataFim` no passado | ✅ **Resolvido** | Corrigido em `b8fef43` · `test_h01_ca3_contrato_com_data_fim_no_passado_nao_fica_vigente` |
| `BUG-002` | **Média** | `cadastros/repositorio.py` · J1 (`H08.CA3`) | Cadastro de terceirizada não verificava CNPJ duplicado no tenant (`201` vs `409`) | ✅ **Resolvido** | Corrigido em `b8fef43` · `test_h08_ca3_cnpj_duplicado_no_mesmo_tenant_retorna_409` |
| `BUG-003` | **Média** | `trabalhadores/repositorio.py` · J2 (`H10.CA3`) | Alocação duplicada no mesmo contrato retornava `201` em vez de `409` | ✅ **Resolvido** | Corrigido em `b8fef43` · `test_h10_ca3_vincular_trabalhador_duplicado_no_mesmo_contrato_retorna_409` |
| `BUG-004` | **Alta** | `trabalhadores/rotas.py` · J3 (`H13.CA3`) | Aprovação aceitava `validoAte < dataEmissao` sem rejeitar com `400` | ✅ **Resolvido** | Corrigido em `b8fef43` · `test_h13_ca3_aprovar_documento_com_valido_ate_anterior_data_emissao_rejeitado` |
| `BUG-005` | **Alta** | `trabalhadores/schemas.py` · J2/J3 (`H02.CA8`, `H02.CA10`, `H03.CA2`) | Upload aceitava `dataEmissao` futura e `validoAte < dataEmissao`; rejeição aceitava só espaços | ✅ **Resolvido** | Corrigido em `b7da8bf` · `test_j1_j3_criterios_complementares.py` e `test_pr32_revisao_criterios.py` |
| `BUG-006` | **Alta** | `trabalhadores/repositorio.py` · J2 (`H02`) | `criar_documento` engolia `ArmazenamentoError` com `app_env == "local"` e gravava metadado órfão | ✅ **Resolvido** | Fechada `#112` via `#118` (`d9c8938`) · `test_regressao_112_...` e `test_issue_112_...` passando |
| `BUG-007` | **Alta** | `trabalhadores/repositorio.py` · J3 (`H13`, `H03`) | Aprovação/rejeição sem transação atômica (`WriteBatch`) | ✅ **Resolvido** | Fechada `#113` via `#118` (`d9c8938`) · `test_issue_113_...` passando |
| `BUG-008` | **Média** | `comum/auth.py` · Transversal (`H07.CA3`) | `extrair_usuario` expunha mensagem crua Firebase no `detail` do HTTP `401` | ✅ **Resolvido** | Fechada `#114` via `#136`/`#118` (`d9c8938`) · `test_regressao_114_...` e `test_issue_114_...` passando |
| `BUG-009` | **Média** | `.github/workflows/job-diario.yml` · J4 (`H15`) | Timeout de 10 min corrigido (`#139`); keep-alive Supabase sem `API_URL` pública segue em `#116` | 🔴 **Aberto (parcial)** | Issue `#116` (`#139` aumentou timeout para 10 min) |
| `BUG-010` | **Alta** | `trabalhadores/rotas.py` · RBAC (`H19.CA2`) | `POST /trabalhadores` e `POST /trabalhadores/{id}/documentos` aceitam `analista_sst`, divergindo do `openapi.yaml` | 🔴 **Aberto** | Issue `#119` · `test_eixo3_perfil_nao_autorizado_retorna_403[...negado_analista_sst]` (`xfail`) |
| `BUG-011` | **Média** | `trabalhadores/schemas.py` · Contrato J2/J3 | Schema `Pendencia` retorna `tipoNome` em vez de `tipoDocumentoNome` (`openapi.yaml`) | 🔴 **Aberto** | Issue `#120` · `test_contrato_schema_pendencia_usa_tipo_documento_nome` (`xfail`) |
| `BUG-012` | **Média** | `trabalhadores/rotas.py` · Contrato J3 | `GET /documentos` usa query param `statusRevisao` em vez de `status` (`openapi.yaml`) | 🔴 **Aberto** | Issue `#121` · `test_contrato_get_documentos_filtra_por_query_param_status` (`xfail`) |
| `BUG-013` | **Média** | `trabalhadores/repositorio.py` · Desempenho (`RNF04`) | `p95` leitura em `k6` atingiu `1.507,45 ms` (`> 800 ms`) por `.stream()` sem `.limit()` sob `cpus: 0.5` | 🔴 **Aberto** | Issue `#122` · evidência `k6-resumo-cp4.json` (0% erros HTTP; escrita OK `1.063,27 ms`) |
| `BUG-014` | **Baixa** | `trabalhadores/repositorio.py` · J3 (`H12.CA1`, `H12.CA3`) | Fila ordena por `id` em vez de `enviadoEm`; fallback local em memória assina por 15 min (Supabase usa `<= 300 s`) | 🔴 **Aberto** | Issue `#123` · evidência `test_h03_ca1_analista_revisa_fila_e_gera_url_download` |
| `BUG-015` | **Crítica** | `comum/auth.py` · Transversal (`H07`) | Após o boot da API, `extrair_usuario` validava o token antes de o Firebase Admin ser inicializado pelo primeiro acesso ao Firestore (`401 "The default Firebase app does not exist"` até chamar `/readyz`; [homologação A1](homologacao-po-cp4.md#3-achados)) | ✅ **Resolvido** | Fechada `#135` via `#136` (`e18d669`) · `test_issue_135_extrair_usuario_inicializa_firebase_admin_antes_de_validar_token` passando |

### 4.3 Detalhamento Técnico dos Defeitos (`BUG-001`..`BUG-015`)

- **`BUG-001` [Alta · Resolvido (`b8fef43`)]:** Em `cadastros/repositorio.py` (J1), `criar_contrato` persistia `vigente=True` mesmo com `dataFim < hoje`. Regressão: `test_h01_ca3_contrato_com_data_fim_no_passado_nao_fica_vigente` (aprovado).
- **`BUG-002` [Média · Resolvido (`b8fef43`)]:** Em `cadastros/repositorio.py` (J1), `POST /terceirizadas` com mesmo CNPJ no mesmo tenant criava registro duplicado (`201`) em vez de `409`. Regressão: `test_h08_ca3_cnpj_duplicado_no_mesmo_tenant_retorna_409` (aprovado).
- **`BUG-003` [Média · Resolvido (`b8fef43`)]:** Em `trabalhadores/repositorio.py` (J2), `POST /contratos/{id}/alocacoes` para par já alocado retornava `201` em vez de `409`. Regressão: `test_h10_ca3_vincular_trabalhador_duplicado_no_mesmo_contrato_retorna_409` (aprovado).
- **`BUG-004` [Alta · Resolvido (`b8fef43`)]:** Em `trabalhadores/rotas.py` (J3), `POST /documentos/{id}/aprovacao` aceitava `validoAte < dataEmissao`. Esperado: HTTP `400` RFC 9457 (RN-09). Regressão: `test_h13_ca3_aprovar_documento_com_valido_ate_anterior_data_emissao_rejeitado` (aprovado).
- **`BUG-005` [Alta · Resolvido (`b7da8bf`)]:** Em `trabalhadores/schemas.py` (J2/J3), validações de `dataEmissao` futura (`H02.CA8`), `validoAte < dataEmissao` (`H02.CA10`) e motivo apenas com espaços (`H03.CA2`) falhavam no PR #102; corrigidas em `b7da8bf` e aprovadas.
- **`BUG-006` [Alta · Resolvido (`#112` via `#118`)]:** Em `trabalhadores/repositorio.py`, falha de armazenamento durante `criar_documento` passou a propagar HTTP `503` (Problem Details) sem persistir metadado órfão. Regressão ativa e passando em `test_regressao_112_criar_documento_nao_engole_armazenamento_error_nem_grava_orfao`.
- **`BUG-007` [Alta · Resolvido (`#113` via `#118`)]:** `criar_documento`, `aprovar_documento` e `rejeitar_documento` passaram a usar `WriteBatch` atômico no Firestore em `_atualizar_status_revisao_atomico`. Regressão ativa em `test_issue_113_aprovar_documento_usa_write_batch_e_bloqueia_concorrencia`.
- **`BUG-008` [Média · Resolvido (`#114` via `#136`/`#118`)]:** `comum/auth.py` passou a responder mensagem fixa `"Token inválido ou expirado."` no HTTP `401`, logando `erroTipo` sem PII. Regressão ativa e passando em `test_regressao_114_auth_401_nao_expoe_mensagem_crua_de_excecao_firebase`.
- **`BUG-009` [Média · Aberto parcial (`#116`)]:** `#139` elevou o timeout do workflow diário para 10 min; o keep-alive do Supabase enquanto a API pública não entra no ar segue aberto na issue `#116`.
- **`BUG-010` [Alta · Aberto (`#119`)]:** Em `src/habilita/trabalhadores/rotas.py:95,211`, as rotas `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos` permitem `analista_sst`, enquanto `openapi.yaml` (`x-papeis`) restringe ambas a `["admin_contratante", "terceirizada"]`. Regressão: `test_autorizacao_rotas.py` (`xfail strict=True`).
- **`BUG-011` [Média · Aberto (`#120`)]:** Em `src/habilita/trabalhadores/schemas.py:68`, `Pendencia` expõe `tipoNome` em vez de `tipoDocumentoNome` definido no `openapi.yaml`. Regressão: `test_contrato_schema_pendencia_usa_tipo_documento_nome` (`xfail strict=True`).
- **`BUG-012` [Média · Aberto (`#121`)]:** Em `src/habilita/trabalhadores/rotas.py:289`, `GET /documentos` declara query param `statusRevisao` em vez de `status` definido no `openapi.yaml`. Regressão: `test_contrato_get_documentos_filtra_por_query_param_status` (`xfail strict=True`).
- **`BUG-013` [Média · Aberto (`#122`)]:** Sob 20 VUs × 60 s no Compose (`cpus: 0.5`), `GET /documentos` e `GET /trabalhadores/{id}` usam `.stream()` sem `.limit()` no Firestore, elevando `p95` de leitura para `1.507,45 ms` (`> 800 ms`, `k6` exit code 99).
- **`BUG-014` [Baixa · Aberto (`#123`)]:** Fila de pendentes ordena em memória por `id` e não por `enviadoEm` (`H12.CA1`), e o adapter local em memória gera URL simulada de 15 min enquanto `SupabaseArmazenamento` respeita `<= 300 s` (`H12.CA3`).
- **`BUG-015` [Crítica · Resolvido (`#135` via `#136` / `e18d669`)]:** Na inicialização da API antes do primeiro acesso ao Firestore (`comum/firestore.py`), `extrair_usuario` (`comum/auth.py`) chamava `auth.verify_id_token` sem inicializar o Firebase Admin, retornando HTTP `401` (`"The default Firebase app does not exist"`) para qualquer token válido até que `GET /readyz` fosse chamado (achado A1 em [homologacao-po-cp4.md](homologacao-po-cp4.md#3-achados)). Corrigido em `#136` invocando `obter_firebase_app()` antes da verificação do token; regressão ativa e passando em `test_issue_135_extrair_usuario_inicializa_firebase_admin_antes_de_validar_token`.

---

## 5. Escopo Pendente Dependente de Terceiros

1. **Validação E2E da Interface Web (`PRs #130`–`#134` mesclados em 29/11):** as telas foram integradas na `main`, restando executar a validação E2E Playwright/visual e Lighthouse `>= 90` para `H02.CA11`, `H09.CA3`, `H12.CA2` e `H07.CA1` (`#83`).
2. **Rotas de Backend pendentes na `main` (3 de 29 operações OpenAPI):** `/contratos/{contratoId}/conformidade` (`H16.CA4`, `H23`), `/painel/contratos` (`H23`) e `/auditoria` (`H01.CA6`, `H20`).
3. **Lacunas de teste na J5:** `H04.CA1` sem cenário amarelo; `H18.CA2` sem caso de `ENTRADA` para `NAO_CADASTRADO`; `H04.CA5` (p95 com 1.000 trabalhadores) não medido; `H18.CA4` sem teste de concorrência. O teste `test_h04_ca4_t_rl_01_02_rate_limit_30_consultas_por_minuto_por_usuario` verifica o limite de consultas, não o `H04.CA4`.
4. **Deploy Público da API (`[QA-08]` #84 / `#142`):** aguardando publicação da API no **Render** (ou host escolhido pela equipe conforme ADR 0010) para executar `HABILITA_BASE_URL=<url> uv run pytest tests/test_autorizacao_rotas.py` (em modo somente leitura `GET` com tokens reais) e smoke leve pós-deploy sob os tetos da [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md).

---

## 6. Artefatos Exportados (`[QA-10]` #36)

- **Relatório JUnit XML:** [junit-cp4.xml](relatorios/junit-cp4.xml)
- **Relatório de Cobertura XML:** [coverage-cp4.xml](relatorios/coverage-cp4.xml)
- **Resumo de Carga `k6` (JSON):** [k6-resumo-cp4.json](relatorios/k6-resumo-cp4.json)
- **Evidência Homologação E2E 4 Perfis (JSON):** [homologacao-e2e-cp4.json](relatorios/homologacao-e2e-cp4.json)
- **Relatório Consolidado CP4 (v1):** [relatorio-v1.md](relatorios/relatorio-v1.md)

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 26/11/2026 | @CauaRVeloso | Laudo inicial do Checkpoint 4 sobre `test/hab-cp4-suites-qa`, cobrindo as 5 categorias, homologação E2E `[QA-05]`, catálogo `BUG-001`..`BUG-014` (`[PO-15]`) e artefatos (`[QA-10]`). |
| 1.1 | 29/11/2026 | @CauaRVeloso | Sincronização pós-rebase sobre `origin/main` (`d9c8938` / `8823272`), atualização de `BUG-006`–`BUG-008` como resolvidos após `#118`/`#136`, vínculo `#119`–`#123`, troca para **Render** (ADR 0010) e referência correta às telas Web (`#130`–`#134`). |
| 1.2 | 29/11/2026 | @CauaRVeloso | Registro do `BUG-015` (Crítica — achado A1 da [homologação da PO](homologacao-po-cp4.md#3-achados) / issue `#135`, já resolvido no `#136`) no catálogo e contagens (`9` resolvidos, `6` abertos). |
| 1.3 | 29/11/2026 | @osamuelleite | Atualização para o commit final do `#117` (`848cbe4`, com `main` @ `11c0a19`) após o merge da J5 (`#137`): JUnit, cobertura, contagens e status. |
| 1.4 | 01/12/2026 | @Lelafeta | Nota sobre a mudança do limite de upload para 4,4 MB (ADR 0011 D6, Habilita #145), sem alterar os resultados registrados no laudo. |
