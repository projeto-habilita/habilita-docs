# Relatório de Execução e Laudo de QA — HB-11 (`64c5aee`)

| Campo | Valor |
|---|---|
| **Marco / Gate** | HB-11 — Laudo de QA por SHA (Pré-Demo Day / Pós-Deploy Público) |
| **Status** | 🟡 **Rascunho / Parcial** — QA-08 live autenticado **100% aprovado** nos 4 eixos com as 5 contas demo de produção (`98 passed, 0 failed, 117 skipped` no PR `#164` / `93e03ec`); aguardando merge dos PRs `#164`, `#153` e `#154`, QA-12 pós-deploy e artefatos finais JUnit/cobertura do SHA congelado |
| **Data da Execução** | 02/12/2026 |
| **Repositório Alvo** | `projeto-habilita/Habilita` (`apps/api`) |
| **Commit / SHA Auditado (`main`)** | `64c5aee` (`64c5aee4ec3b3a782d8cf1329b09153995ff4318`) — inclui `#155`, `#156`, `#157`, `#158`, `#159`, `#160`, `#161`; PRs `#164` (`93e03ec`, QA-08 + trava de cobertura), `#153` (`BUG-010`) e `#154` (Web J2) abertos para integração |
| **URL Pública da API (Verificada em 02/12/2026)** | `https://makers-habilita-api.vercel.app` (`GET /healthz` `200`, `GET /readyz` `200`, `GET /openapi.json` versão `0.2.0` com **25 caminhos / 29 operações**) |
| **Entregas Vinculadas** | `[HB-11]`, `[QA-08]` (`#84`), `[QA-12]` (`#87`), `[GT-02]` (`#141`), `[PO-15]` (`#28`) |
| **Laudo Anterior (CP4)** | [Laudo por SHA (`848cbe4`)](relatorio-848cbe4.md) |
| **Matriz de Rastreabilidade** | [Matriz 100% Must](matriz.md) |
| **Estratégia de Testes** | [Estratégia de Testes](estrategia.md) |

!!! warning "Documento em estado parcial (`Rascunho / Parcial`)"
    Os resultados registrados abaixo correspondem exclusivamente às verificações efetivamente executadas em `02/12/2026` sobre o SHA `64c5aee` (`main`), o PR `#164` (`fix/hab-84-qa08-e-trava-cobertura`, commit `93e03ec`, com correção `bearer_vazio` e alinhamento da suíte às 5 contas demo de produção) e a API publicada em `https://makers-habilita-api.vercel.app`. A execução remota autenticada do QA-08 validou integralmente os 4 eixos (**`98 passed, 0 failed, 117 skipped`**; `0` defeitos de autorização na API publicada); permanecem pendentes a execução pós-deploy (`[QA-12]`), os merges de `#164`/`#153`/`#154` e a exportação final de artefatos do CI no SHA congelado.

---

## 1. Sumário Executivo (Aprovados × `xfail` × Não Executados / Pulados)

Para cumprir os critérios de transparência do **HB-11**, os resultados são apresentados separando explicitamente **Aprovados**, **`xfail` (com motivo e issue)**, **Falhas / Bloqueios** e **Não executados / Pulados (com motivo e bloqueio)**.

| Escopo / Suíte | Aprovados (`passed`) | `xfail` (Motivo / Issue) | Falhas (`failed`) | Não executados / Pulados (`skipped` / pendente) | Total / Situação |
|---|---:|---|---:|---|---|
| **QA-08 (`#84`) — Autorização Local (`TestClient`)** (`test_autorizacao_rotas.py`, PR `#164` / `93e03ec`) | **213** | **2** (`strict=True` — `analista_sst` aceito em `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos`, `BUG-010` / `#119`, aguardando merge `#153`) | **0** | **0** | **215** · ✅ Baseline local íntegro (suíte alinhada às 5 contas demo; `64c5aee` registrava `215/217`) |
| **QA-08 (`#84`) — Remoto: Eixo 1 (Sem token)** (`makers-habilita-api.vercel.app`) | **15** | **0** | **0** | **14 pulados** (rotas não-`GET` puladas pelo guardrail somente leitura) | **29** · ✅ `GET` público/protegido validado (`64c5aee` e `93e03ec`) |
| **QA-08 (`#84`) — Remoto: Eixo 2 (Token inválido/expirado) — `main` (`64c5aee`)** | **39** | **0** | **13** (`bearer_vazio`: `httpx.LocalProtocolError` no cliente HTTP do teste; `curl` confirmou `HTTP/2 401 application/problem+json` na API publicada) | **56 pulados** (rotas não-`GET` em modo somente leitura) | **108** · ⚠️ Corrigido no PR `#164` (`93e03ec`) |
| **QA-08 (`#84`) — Remoto: Eixo 2 (Token inválido/expirado) — PR `#164` (`93e03ec`)** | **52** | **0** | **0** | **56 pulados** (rotas não-`GET` em modo somente leitura) | **108** · ✅ 100% dos `GET` validados (aguardando merge na `main`) |
| **QA-08 (`#84`) — Remoto: Eixo 3 (Perfil não autorizado + Job interno) — PR `#164` (`93e03ec`)** | **18** | **0** | **0** | **36 pulados** (`33` perfis não-`GET` + `3` job interno `POST` em modo somente leitura) | **54** · ✅ 100% dos `GET` RBAC validados em produção |
| **QA-08 (`#84`) — Remoto: Eixo 4 (Cross-tenant / cross-terceirizada / listagens) — PR `#164` (`93e03ec`)** | **12** | **0** | **0** | **11 pulados** (`8` cross-tenant + `3` cross-terceirizada não-`GET` em modo somente leitura) | **23** · ✅ 100% dos `GET` de isolamento validados em produção com as 5 contas demo |
| **QA-08 (`#84`) — Remoto: Guardrail** | **1** | **0** | **0** | **0** | **1** · ✅ Aprovado |
| **Suíte Unitária e Cobertura (`apps/api`, `-m "not integration"`, PR `#164` / `93e03ec`)** | **467** | **3** | **0** | **2 deselected** (testes de integração; rodada final no SHA congelado após merge `#164`/`#153`/`#154`) | **470 executados** · ✅ `92,42%` global / `91%` domínio (`ruff` e `mypy` sem erros; CI PR `#164` verde) |
| **Smoke E2E Pós-Deploy (`[QA-12]` / `#87`)** | *Pendente* | *Pendente* | *Pendente* | *Não executado* (aguardando execução pós-deploy com credenciais de ambiente) | ⏳ Pendente |

---

## 2. Portão de Cobertura e Bloqueio de Publicação no CI (`#141` / `GT-02`)

### 2.1 Metas Obrigatórias (Hard Gates)

Conforme [Estratégia de Testes §7](estrategia.md#7-metas-de-qualidade-checkpoint-4), o pipeline de qualidade exige dois patamares mínimos não negociáveis:

| Escopo de Cobertura | Meta Mínima (Hard Gate) | Medição no PR `#164` (`93e03ec`) | Medição no SHA Congelado (`main` final) | Status |
|---|---:|---:|---:|:---:|
| **Cobertura Global (`habilita`)** | `>= 60%` | **`92,42%`** (`2363` stmts, `179` miss) | *Pendente — aguarda artefato final do CI após merge `#164`/`#153`/`#154`* | ⏳ Pendente (SHA congelado) |
| **Cobertura de Domínio** | `>= 80%` | **`91%`** (`1926` stmts, `167` miss — `cadastros`, `trabalhadores`, `conformidade`, `portaria`, `jobs`, `armazenamento/porta.py`) | *Pendente — aguarda artefato final do CI após merge `#164`/`#153`/`#154`* | ⏳ Pendente (SHA congelado) |

> Como referência histórica anterior, o laudo do Checkpoint 4 ([relatorio-848cbe4.md](relatorio-848cbe4.md)) registrou `93,06%` global e `91,80%` no domínio completo (`97,96%` no núcleo). Os números definitivos do HB-11 serão consolidados a partir do XML de cobertura gerado pelo CI no SHA congelado pós-merge.

### 2.2 Evidência de Bloqueio de Publicação no CI (`#141` `GT-02` + Gate Automatizado de 80% no Domínio)

- **Requisito:** comprovar que o workflow de CI bloqueia a publicação/merge caso a cobertura global fique abaixo de `60%` ou a cobertura do domínio fique abaixo de `80%` (issue `#141` / `GT-02` e gate automatizado de `80%` no domínio).
- **Situação no PR `#164` (`93e03ec`):** checks de CI integralmente verdes (`api-testes: SUCCESS`, `compose-smoke: SUCCESS`, `api-qualidade: SUCCESS`, `ci-ok: SUCCESS`, `mergeable: MERGEABLE`), com `ruff check`, `ruff format --check` e `mypy src` em `0` erros.
- **Evidência final do workflow no SHA congelado:** *Pendente — inserir link da execução do GitHub Actions na `main` após merge de `#164`/`#153`/`#154` comprovando o enforcement dos gates `60%` global e `80%` domínio no SHA congelado.*

---

## 3. Autorização Pública — QA-08 (`#84`) nos 4 Eixos

### 3.1 Verificação de Saúde e Contrato na API Publicada (`02/12/2026`)

Ambiente alvo (ver [ADR 0013](../arquitetura/adr/0013-host-da-api-vercel-hobby.md)):

- **Base URL:** `https://makers-habilita-api.vercel.app`
- **`GET /healthz`:** `HTTP 200`
- **`GET /readyz`:** `HTTP 200`
- **`GET /openapi.json`:** versão `0.2.0`, expondo **25 caminhos** e **29 operações**

### 3.2 Baseline Local (`TestClient`) em `PR #164` (`93e03ec`)

Com o alinhamento de `apps/api/tests/test_autorizacao_rotas.py` às 5 contas demo provisionadas em produção no PR `#164` (`93e03ecd6c2180ab36d586536092b31ea84fc2ed`), o baseline local (`TestClient`) registra:

- **Resultado:** **`213 passed`, `2 xfailed`, `0 failed`, `0 skipped`** (total de **215** casos; na base anterior `64c5aee` eram `215 passed, 2 xfailed` de `217`):
  - **Eixo 1 (sem token):** `29 passed`
  - **Eixo 2 (token inválido/expirado):** `108 passed`
  - **Eixo 3 (perfil não autorizado + job interno):** `49 passed, 2 xfailed` (perfis) + `3 passed` (job interno)
  - **Eixo 4 (cross-tenant `15` + cross-terceirizada `7` + listagens `1`):** `23 passed`
  - **Guardrail modo remoto:** `1 passed`
- **Casos `xfail` (`strict=True`):**
  1. `POST /trabalhadores` permitindo `analista_sst` (`BUG-010` / `#119` — aguardando merge do PR `#153`).
  2. `POST /trabalhadores/{trabalhadorId}/documentos` permitindo `analista_sst` (`BUG-010` / `#119` — aguardando merge do PR `#153`).

### 3.3 Execução Remota (`HABILITA_BASE_URL=https://makers-habilita-api.vercel.app`)

As execuções remotas operam sob o guardrail estrito de modo somente leitura (operações mutáveis `POST`/`PUT`/`PATCH`/`DELETE` ignoradas com `pytest.skip` para não alterar dados publicados, alinhado à [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md)).

#### 3.3.1 Comparativo por Eixo (`main` `64c5aee` sem tokens × PR `#164` `93e03ec` autenticado com as 5 contas demo)

Na rodada autenticada em `02/12/2026` sobre o PR `#164` (`fix/hab-84-qa08-e-trava-cobertura`, commit `93e03ec`, contendo a correção do cabeçalho `bearer_vazio` e o alinhamento da suíte às 5 contas demo de produção) contra `https://makers-habilita-api.vercel.app`, o `pytest` coletou **215** itens e concluiu em `25,33s` com **`98 passed`, `0 failed`, `117 skipped`** (**0 falhas** nos 4 eixos).

| Eixo | Passed | Failed | Skipped | Diagnóstico / Observação |
|---|---:|---:|---:|---|
| **Eixo 1 — Sem token (`401` / `200` público)** | **15** | **0** | **14** | Idêntico em `main` (`64c5aee`) e `93e03ec`: 2 rotas públicas (`200`) e 13 rotas `GET` protegidas (`401 application/problem+json`) validadas; 14 não-`GET` puladas. |
| **Eixo 2 — Token inválido/expirado (`401`) — `main` (`64c5aee`)** | **39** | **13** | **56** | Em `64c5aee`, as 13 falhas ocorreram apenas em `bearer_vazio` por `httpx.LocalProtocolError` no cliente HTTP do teste (cabeçalho rejeitado localmente antes da rede; `curl` já confirmava `HTTP/2 401 application/problem+json`). |
| **Eixo 2 — Token inválido/expirado (`401`) — PR `#164` (`93e03ec`)** | **52** | **0** | **56** | Com o fix `bearer_vazio`, todos os **52/52** casos `GET` (13 rotas protegidas × 4 tokens inválidos) passaram contra a API publicada. |
| **Eixo 3 — Perfil não autorizado + Job interno (`403`/`401`)** | **18** | **0** | **36** | Antes sem tokens (`64c5aee`): `0 passed, 18 failed, 36 skipped`. Com as 5 contas demo autenticadas (`93e03ec`): **18/18** casos `GET` RBAC retornaram `403 application/problem+json` (100% aprovados). Os 3 casos do job interno (`POST`) e 33 operações não-`GET` foram pulados pelo guardrail somente leitura. |
| **Eixo 4 — Cross-tenant / cross-terceirizada / listagens (`404`/isolamento)** | **12** | **0** | **11** | Antes sem tokens (`64c5aee`): `0 passed, 13 failed, 12 skipped`. Com a suíte alinhada às 5 contas demo de produção (`93e03ec`): **12/12** casos `GET` de isolamento passaram (**0 falhas**): `7` cross-tenant (`8` não-`GET` pulados), `4` cross-terceirizada (`3` não-`GET` pulados) e `1` listagem isolada. |
| **Guardrail remoto** | **1** | **0** | **0** | Proteção de modo somente leitura e fail-fast verificada (`test_modo_remoto_exige_token_real_e_bloqueia_mutacoes`). |
| **Total — Rodada live autenticada (PR `#164` / `93e03ec`)** | **98** | **0** | **117** | **215** coletados · **98/98** verificações efetivamente executáveis aprovadas (**0** falhas e **0** defeitos de autorização observados em produção). |

#### 3.3.2 Alinhamento da Suíte às 5 Contas Demo Provisionadas em Produção (`habilita-eb7ca`)

No PR `#164` (`93e03ec`), `apps/api/tests/test_autorizacao_rotas.py` foi alinhado às **5 contas demo efetivamente provisionadas em produção** no Firebase Auth (`habilita-eb7ca`), removendo de `mapa_env` as variáveis inexistentes em produção (`HABILITA_TOKEN_TERCEIRIZADA_2`, `HABILITA_TOKEN_ANALISTA_B` e `HABILITA_TOKEN_TERCEIRIZADA_B`). A autenticação utilizou tokens efêmeros em memória via Firebase Identity Toolkit (nenhuma senha, chave de API ou JWT foi registrada em disco ou relatório):

| Conta Demo de Produção | Variável de Ambiente | Status no Firebase Auth | Claims Decodificadas (`tenantId` / `papel` / `terceirizadaId`) |
|---|---|---|---|
| `admin.alfa@demo.habilita.test` | `HABILITA_TOKEN_ADMIN` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='admin_contratante'`, `terceirizadaId=None` |
| `analista.alfa@demo.habilita.test` | `HABILITA_TOKEN_ANALISTA` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='analista_sst'`, `terceirizadaId=None` |
| `terceirizada1.alfa@demo.habilita.test` | `HABILITA_TOKEN_TERCEIRIZADA` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='terceirizada'`, `terceirizadaId='ter_alfa_1'` |
| `porteiro.alfa@demo.habilita.test` | `HABILITA_TOKEN_PORTEIRO` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='porteiro'`, `terceirizadaId=None` |
| `admin.beta@demo.habilita.test` | `HABILITA_TOKEN_ADMIN_B` | ✅ Autenticada | `tenantId='tnt_beta'`, `papel='admin_contratante'`, `terceirizadaId=None` |

#### 3.3.3 Detalhamento do Eixo 4 (`12 passed`, `0 failed`, `11 skipped`)

- **Cross-tenant (`7 passed`, `8 skipped` não-`GET` — `HTTP 404 application/problem+json` anti-enumeração conforme ADR 0002):**
  - Valida o isolamento bidirecional entre `tnt_beta` e `tnt_alfa` em `obterContrato`, `obterTrabalhador`, `obterConformidadeContrato` e `obterDocumento`.
  - No PR `#164` (`93e03ec`), os casos `TNT_BETA` → `DOC_ALFA_1_ASO` (`obterDocumento`, `gerarUrlDownload`, `aprovarDocumento`, `rejeitarDocumento`) utilizam `admin_contratante` em `TNT_BETA` (`HABILITA_TOKEN_ADMIN_B`).
- **Cross-terceirizada (`4 passed`, `3 skipped` não-`GET` — `HTTP 404 application/problem+json` anti-enumeração):**
  - As 7 rotas de isolamento cross-terceirizada utilizam `TER_ALFA_1` (`HABILITA_TOKEN_TERCEIRIZADA`) contra os registros reais de `ter_alfa_2` (`ctr_alfa_3`, `trb_alfa_y1`, `doc_alfa_y1_aso`), com fixture local `autouse` garantindo os registros canônicos em memória no modo offline.
- **Listagens isoladas (`1 passed`):**
  - `test_eixo4_listagens_isoladas_por_tenant_e_terceirizada` validada integralmente em produção utilizando `HABILITA_TOKEN_TERCEIRIZADA` (`ter_alfa_1`) e as demais contas demo, sem vazamento entre tenants ou terceirizadas.

**Pendências para encerramento do QA-08 (`#84`):**

1. Integrar na `main` o PR `#164` (`fix/hab-84-qa08-e-trava-cobertura`, commit `93e03ec`), que já entrega a correção `bearer_vazio`, o alinhamento às 5 contas demo de produção e o CI integralmente verde (`api-testes`, `compose-smoke`, `api-qualidade`, `ci-ok`: `SUCCESS`).
2. Após merge do PR `#153`, confirmar a remoção dos `2 xfailed` no baseline local (`215 passed, 0 xfailed`).

---

## 4. Smoke E2E Pós-Deploy (`[QA-12]` / `#87`)

- **Status:** ⏳ **Pendente** — aguardando execução pós-deploy contra o ambiente publicado (`https://makers-habilita-api.vercel.app` e interface Web publicada) após fechamento das pendências `#164`/`#153`/`#154`.
- **Escopo previsto para preenchimento:**
  - [ ] Verificação de saúde (`/healthz`, `/readyz`) e autenticação nos perfis canônicos.
  - [ ] Fluxo crítico E2E das jornadas da demo (incluindo reuso documental e consulta de portaria) respeitando os limites operacionais da [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md).
  - [ ] Registro de evidência (log/JSON/CI run) vinculado ao SHA congelado.

---

## 5. Matriz de Rastreabilidade (`matriz.md`)

- **Documento de referência:** [Matriz de Rastreabilidade (100% Must)](matriz.md).
- **Status de conciliação para `64c5aee` / SHA final:** ⏳ **Pendente** — após o merge de `#164` (QA-08 + trava de cobertura), `#153` (RBAC `analista_sst`) e `#154` (Web J2) e a rodada final de testes no CI, reconciliar os status dos critérios afetados na [matriz.md](matriz.md) e registrar abaixo os links de execução verde no GitHub Actions.

---

## 6. Triagem de Severidade de Defeitos (`[PO-15]` / Critério `0 Críticos`)

Classificação segundo [Estratégia de Testes §11](estrategia.md#11-severidade-de-defeitos):

| Severidade | Critério de Gate (Demo Day) | Situação Atual em `64c5aee` | Observações |
|---|---|---|---|
| **Crítica** | **0 abertos** (bloqueia deploy/demo) | **0 abertos** *(verificado até a base `64c5aee`)* | Nenhum defeito crítico aberto após correção do `BUG-015` (`#135` / `#136`). |
| **Alta** | Resolver antes do congelamento | **1 em andamento (`#153` — `BUG-010` / `#119`)** | PR `#153` aberto para restringir `analista_sst` em `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos`. |
| **Média / Baixa** | Priorizado / backlog documentado | *Pendente de conciliação final* | Atualizar contagem consolidada após merge `#164`/`#153`/`#154` e encerramento do QA-12. |

---

## 7. Artefatos Exportados (HB-11)

- **Relatório JUnit XML (SHA congelado):** *Pendente — exportar após execução final no CI*
- **Relatório de Cobertura XML (SHA congelado):** *Pendente — exportar após execução final no CI (prévia verificada no PR `#164` / `93e03ec`: `92,42%` global e `91%` domínio)*
- **Evidência QA-08 Remoto (4 eixos com as 5 contas demo `HABILITA_TOKEN_*`):** ✅ **Concluída em `02/12/2026` no PR `#164` (`93e03ec`)** contra `https://makers-habilita-api.vercel.app` (`98 passed, 0 failed, 117 skipped` em `25,33s`; `0` defeitos na API) — aguardando apenas o merge do PR `#164` na `main`
- **Evidência Smoke E2E Pós-Deploy (`[QA-12]` / `#87`):** *Pendente — exportar após execução pós-deploy*
- **Índice de Relatórios:** [Relatórios de Testes e Qualidade](relatorios/index.md)

---

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 0.1 | 02/12/2026 | @CauaRVeloso | Estrutura inicial do laudo HB-11 para o SHA `64c5aee` (`main`) com verificação live de `https://makers-habilita-api.vercel.app`, resultados verificados do QA-08 (`#84`) local e remoto, portões de cobertura (`60%` global / `80%` domínio) e seções preparadas para Smoke E2E (`#87`), matriz e triagem final. |
| 0.2 | 02/12/2026 | @CauaRVeloso | Registro da execução live autenticada do QA-08 (`#84`) no branch `fix/hab-84-qa08-e-trava-cobertura` (`3401618`) contra `https://makers-habilita-api.vercel.app` com 5/7 contas demo (`93 passed, 6 failed, 118 skipped`): Eixo 1 (`15/15 GET`), Eixo 2 com fix `bearer_vazio` (`52/52 GET` vs `39/52` em `64c5aee`), Eixo 3 (`18/18 GET` RBAC), Eixo 4 (`7 passed`, `6 failed` por ausência de `analista.beta` e `terceirizada2.alfa`, `12 skipped`) e Guardrail (`1/1`). |
| 0.3 | 02/12/2026 | @CauaRVeloso | Atualização com a execução live autenticada do QA-08 (`#84`) no PR `#164` (`93e03ec`) após alinhamento da suíte às 5 contas demo provisionadas em produção: `98 passed, 0 failed, 117 skipped` nos 4 eixos (Eixo 1 `15/15`, Eixo 2 `52/52`, Eixo 3 `18/18`, Eixo 4 `12/12`, Guardrail `1/1`), baseline local `213 passed, 2 xfailed` (`215` casos) e suíte unitária/cobertura do PR `#164` (`467 passed, 3 xfailed`, `92,42%` global / `91%` domínio, CI verde). |
