# Relatório Consolidado de QA — v1 (Checkpoint 4)

| Campo | Valor |
|---|---|
| **Versão do Relatório** | `v1` — Checkpoint 4 (atualizado em 29/11/2026) |
| **Laudo por SHA** | [relatorio-848cbe4.md](../relatorio-848cbe4.md) |
| **Repositório / Branch** | `projeto-habilita/Habilita` · `test/hab-cp4-suites-qa` (`848cbe412acec87418511c6e7c00fdf0415d5030`) |
| **Base Auditada** | `origin/main` @ `11c0a19` (inclui `#118`, `#130`–`#134`, `#136`–`#139`) + suítes QA CP3/CP4 |
| **CI Oficial (`PR #117`)** | [Execução verde CI](https://github.com/projeto-habilita/Habilita/actions/runs/46343375118) |
| **Matriz de Rastreabilidade** | [Matriz de Rastreabilidade — 100% Must (78 CAs)](../matriz.md) |
| **Artefatos Exportados (`[QA-10]`)** | [JUnit XML](junit-cp4.xml) · [Coverage XML](coverage-cp4.xml) · [k6 JSON](k6-resumo-cp4.json) · [Homologação E2E JSON](homologacao-e2e-cp4.json) |

---

## 1. Resumo dos Resultados por Categoria (CP4)

| Categoria | Suíte / Ferramenta | Resultado Real | Meta CP4 | Status |
|---|---|---|---|:---:|
| **1. Unidade, Integração & Limites** | `pytest` (`-m "not integration"`) + `pytest-cov` (`[QA-11]`, `[QA-13]`, `[QA-14]`, `[QA-15]`) | **426 passed**, **33 xfailed**, **0 failed**, **0 skipped** (`2 deselected`) · Domínio: **91,80%** (`97,96%` núcleo) · Global: **93,06%** (`1.744/1.874` stmts) | Domínio `>= 80%`, Global `>= 60%` | ✅ |
| **2. Contrato OpenAPI & RFC 9457** | `test_contrato_openapi.py` (`29` operações / `25` caminhos) | **32 passed**, **5 xfailed (`strict=True`)** (`3` ops J4/Auditoria ausentes + `Pendencia.tipoNome` + `statusRevisao`) | Contrato sincronizado e RFC 9457 | ⚠️ |
| **3. Autorização & Multi-tenant (100% rotas)** | `test_autorizacao_rotas.py` + `test_h19_isolamento_tenant.py` (`[QA-09]` / `[QA-08]`) | **197 passed**, **27 xfailed** (`4` eixos: sem token `401`, inválido `401`, RBAC `403`, cross-tenant/terceirizada `404`; guardrails `HABILITA_BASE_URL` verificados) | 100% rotas testadas | ✅ |
| **4. Falhas e Timeouts** | `test_falhas_e_timeouts.py` | **32 passed**, **0 xfailed** (Firestore `503`, timeouts/erros Supabase Storage, payloads inválidos, regressões `#112` e `#114` passando) | Tratamento resiliente sem vazar stack trace | ✅ |
| **5. Carga Local (`k6` 20 VUs × 60 s, 26/11)** | `carga/k6_carga_local.js` (ADR 0010 / ADR 0012) | **2.509 reqs** (`41,01 req/s`), **0,00% falhas**, `p95` escrita **`1.063,27 ms`** (`<= 1.500 ms` ✅), `p95` leitura **`1.507,45 ms`** (`> 800 ms` ⚠️) | `p95` leitura `<= 800 ms`, escrita `<= 1.500 ms`, erro `< 1%` | ⚠️ |
| **6. Homologação E2E via API (`[QA-05]`, 26/11)** | `carga/executar_homologacao_e2e.py` (Docker Compose + Firebase Auth Emulator) | **38/38 verificações aprovadas** (`0` falhas) nos 4 perfis (`admin_contratante`, `analista_sst`, `terceirizada`, `porteiro`), RBAC e isolamento | Fluxos J1–J3 + isolamento e RBAC aprovados | ✅ |

---

## 2. Detalhamento da Cobertura de Código (`coverage-cp4.xml`)

| Módulo | Statements | Miss | Cobertura |
|---|---:|---:|---:|
| `src/habilita/armazenamento/porta.py` | 50 | 0 | 100% |
| `src/habilita/armazenamento/supabase.py` | 93 | 0 | 100% |
| `src/habilita/cadastros/repositorio.py` | 250 | 1 | 99,60% |
| `src/habilita/cadastros/rotas.py` | 51 | 0 | 100% |
| `src/habilita/cadastros/schemas.py` | 76 | 0 | 100% |
| `src/habilita/trabalhadores/repositorio.py` | 397 | 18 | 95,47% |
| `src/habilita/trabalhadores/rotas.py` | 112 | 1 | 99,11% |
| `src/habilita/trabalhadores/schemas.py` | 92 | 1 | 98,91% |
| `src/habilita/jobs/rotas.py` | 227 | 71 | 68,72% |
| `src/habilita/portaria/rotas.py` | 184 | 26 | 85,87% |
| `src/habilita/comum/auth.py` | 51 | 0 | 100% |
| `src/habilita/comum/erros.py` | 66 | 0 | 100% |
| `src/habilita/comum/firestore.py` | 62 | 5 | 91,94% |
| `src/habilita/config.py` / `main.py` / `saude` / `sessao` | 153 | 0 | 100% |
| `src/habilita/__main__.py` | 7 | 7 | 0% |
| **Domínio Núcleo** (`cadastros/*` + `trabalhadores/*` + `armazenamento/porta.py`) | **1.028** | **21** | **97,96%** |
| **Total Domínio** (incluindo `jobs/rotas.py` e `portaria/rotas.py`) | **1.439** | **118** | **91,80%** *(meta `>= 80%`)* |
| **Total Global** | **1.874** | **130** | **93,06%** *(meta `>= 60%`)* |

---

## 3. Catálogo de Defeitos (`BUG-001`..`BUG-015`) e Triagem (`[PO-15]`)

Classificação de severidade conforme [Estratégia de Testes §11](../estrategia.md#11-severidade-de-defeitos): **0 Críticos abertos** (`BUG-015` / `#135` já resolvido no `#136`), **1 Alto aberto** (`BUG-010` / `#119`), **4 Médios abertos** (`#116`, `#120`–`#122`), **1 Baixo aberto** (`#123`) e **9 Resolvidos** (`BUG-001`..`BUG-008` e `BUG-015` em `b7da8bf`/`b8fef43` e `#136`/`#118`).

| ID | Severidade | Componente / Jornada | Descrição / Passos / Esperado vs Obtido | Regressão / Evidência | Status |
|---|---|---|---|---|---|
| `BUG-001` | **Alta** | `cadastros/repositorio.py` · J1 (`H01.CA3`) | `criar_contrato` fixava `vigente=True` para `dataFim` no passado (esperado `vigente=False`, RN-10) | `test_h01_ca3_contrato_com_data_fim_no_passado_nao_fica_vigente` | ✅ **Resolvido (`b8fef43`)** |
| `BUG-002` | **Média** | `cadastros/repositorio.py` · J1 (`H08.CA3`) | `POST /terceirizadas` permitia CNPJ duplicado no tenant (`201` em vez de `409`) | `test_h08_ca3_cnpj_duplicado_no_mesmo_tenant_retorna_409` | ✅ **Resolvido (`b8fef43`)** |
| `BUG-003` | **Média** | `trabalhadores/repositorio.py` · J2 (`H10.CA3`) | `POST /contratos/{id}/alocacoes` permitia vínculo duplicado (`201` em vez de `409`) | `test_h10_ca3_vincular_trabalhador_duplicado_no_mesmo_contrato_retorna_409` | ✅ **Resolvido (`b8fef43`)** |
| `BUG-004` | **Alta** | `trabalhadores/rotas.py` · J3 (`H13.CA3`) | `POST /documentos/{id}/aprovacao` aceitava `validoAte < dataEmissao` (`200` em vez de `400`) | `test_h13_ca3_aprovar_documento_com_valido_ate_anterior_data_emissao_rejeitado` | ✅ **Resolvido (`b8fef43`)** |
| `BUG-005` | **Alta** | `trabalhadores/schemas.py` · J2/J3 (`H02.CA8`, `H02.CA10`, `H03.CA2`) | Upload aceitava `dataEmissao` futura e `validoAte < dataEmissao`; rejeição aceitava só espaços | `test_j1_j3_criterios_complementares.py` e `test_pr32_revisao_criterios.py` | ✅ **Resolvido (`b7da8bf`)** |
| `BUG-006` | **Alta** | `trabalhadores/repositorio.py` · J2 (`H02`) | `criar_documento` engolia `ArmazenamentoError` com `app_env == "local"` e gravava metadado órfão | `test_regressao_112_criar_documento_nao_engole_armazenamento_error_nem_grava_orfao` | ✅ **Resolvido (`#112` via `#118`)** |
| `BUG-007` | **Alta** | `trabalhadores/repositorio.py` · J3 (`H13`, `H03`) | Aprovação/rejeição e recálculo de semáforo sem `WriteBatch` atômico | `test_issue_113_aprovar_documento_usa_write_batch_e_bloqueia_concorrencia` | ✅ **Resolvido (`#113` via `#118`)** |
| `BUG-008` | **Média** | `comum/auth.py` · Transversal (`H07.CA3`) | `extrair_usuario` expunha mensagem crua de exceção Firebase no `detail` do HTTP `401` | `test_regressao_114_auth_401_nao_expoe_mensagem_crua_de_excecao_firebase` | ✅ **Resolvido (`#114` via `#136`/`#118`)** |
| `BUG-009` | **Média** | `.github/workflows/job-diario.yml` · J4 (`H15`) | Timeout de 10 min ajustado (`#139`); keep-alive Supabase sem `API_URL` pública segue em `#116` | Issue `#116` (`#139` mesclado) | 🔴 **Aberto (parcial)** |
| `BUG-010` | **Alta** | `trabalhadores/rotas.py:95,211` · RBAC (`H19.CA2`) | `POST /trabalhadores` e `POST /trabalhadores/{id}/documentos` aceitam `analista_sst` (diverge de `x-papeis` no `openapi.yaml`) | `test_autorizacao_rotas.py` (`xfail strict=True`) | 🔴 **Aberto (`#119`)** |
| `BUG-011` | **Média** | `trabalhadores/schemas.py:68` · Contrato J2/J3 | `Pendencia` retorna `tipoNome` em vez de `tipoDocumentoNome` do `openapi.yaml` | `test_contrato_schema_pendencia_usa_tipo_documento_nome` (`xfail`) | 🔴 **Aberto (`#120`)** |
| `BUG-012` | **Média** | `trabalhadores/rotas.py:289` · Contrato J3 | `GET /documentos` usa query param `statusRevisao` em vez de `status` do `openapi.yaml` | `test_contrato_get_documentos_filtra_por_query_param_status` (`xfail`) | 🔴 **Aberto (`#121`)** |
| `BUG-013` | **Média** | `trabalhadores/repositorio.py` · Carga (`RNF04`) | `p95` leitura `1.507,45 ms` (`> 800 ms`) com 20 VUs por `.stream()` sem `.limit()` sob `cpus: 0.5` | [k6-resumo-cp4.json](k6-resumo-cp4.json) | 🔴 **Aberto (`#122`)** |
| `BUG-014` | **Baixa** | `trabalhadores/repositorio.py` · J3 (`H12.CA1`, `H12.CA3`) | Fila ordena por `id` em vez de `enviadoEm`; fallback em memória usa 15 min (Supabase usa `<= 300 s`) | `test_h03_ca1_analista_revisa_fila_e_gera_url_download` | 🔴 **Aberto (`#123`)** |
| `BUG-015` | **Crítica** | `comum/auth.py` · Transversal (`H07`) | Após o boot da API, `extrair_usuario` chamava `verify_id_token` antes de inicializar o Firebase Admin (`401 "The default Firebase app does not exist"` até acessar `/readyz`/Firestore; [homologação A1](../homologacao-po-cp4.md#3-achados)) | `test_issue_135_extrair_usuario_inicializa_firebase_admin_antes_de_validar_token` | ✅ **Resolvido (`#135` via `#136`)** |

---

## 4. Escopo Pendente Dependente de Terceiros e Links para Artefatos

- **Validação E2E da Interface Web (`PRs #130`–`#134` mesclados em 29/11):** execução E2E Playwright/visual de `H02.CA11`, `H09.CA3`, `H12.CA2`, `H07.CA1` e Lighthouse `>= 90` (`#83`).
- **Rotas de Backend Pendentes (3/29 operações OpenAPI):** `/contratos/{contratoId}/conformidade`, `/painel/contratos`, `/auditoria`. A portaria (`#137`) está na `main`, mas a carga e a E2E de 26/11 não a cobrem.
- **Ambiente Publicado no Render (`[QA-08]` #84 / `#142`):** execução somente leitura (`GET`) de `test_autorizacao_rotas.py` com `HABILITA_BASE_URL` e smoke leve conforme [ADR 0012](../../arquitetura/adr/0012-teto-teste-carga-producao.md) após publicação da API.
- **Artefatos brutos (`[QA-10]`):** [junit-cp4.xml](junit-cp4.xml) · [coverage-cp4.xml](coverage-cp4.xml) · [k6-resumo-cp4.json](k6-resumo-cp4.json) · [homologacao-e2e-cp4.json](homologacao-e2e-cp4.json).

> Veja a análise detalhada e os passos completos de reprodução de cada defeito em [relatorio-848cbe4.md](../relatorio-848cbe4.md).

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 26/11/2026 | @CauaRVeloso | Consolidação v1 do Checkpoint 4 com métricas das 5 categorias, homologação E2E `[QA-05]`, catálogo `BUG-001`..`BUG-014` (`[PO-15]`) e artefatos exportados (`[QA-10]`). |
| 1.1 | 29/11/2026 | @CauaRVeloso | Sincronização pós-rebase sobre `origin/main` (`d9c8938` / `8823272`), atualização dos bugs resolvidos em `#118`/`#136`, vínculo `#119`–`#123`, troca para **Render** e referência às telas Web (`#130`–`#134`). |
| 1.2 | 29/11/2026 | @CauaRVeloso | Inclusão do `BUG-015` (Crítica — achado A1 da [homologação da PO](../homologacao-po-cp4.md#3-achados) / `#135`, já resolvido no `#136`) no catálogo e contagens (`9` resolvidos, `6` abertos). |
| 1.3 | 29/11/2026 | @osamuelleite | Atualização para o commit final do `#117` (`848cbe4`, com `main` @ `11c0a19`) após o merge da J5 (`#137`): JUnit, cobertura, contagens e status. |
