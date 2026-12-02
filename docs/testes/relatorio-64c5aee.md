# Relatório de Execução e Laudo de QA — HB-11 (`64c5aee`)

| Campo | Valor |
|---|---|
| **Marco / Gate** | HB-11 — Laudo de QA por SHA (Pré-Demo Day / Pós-Deploy Público) |
| **Status** | 🟡 **Rascunho / Parcial** — QA-08 live autenticado executado com 5/7 contas demo (`93 passed, 6 failed, 118 skipped` no branch `3401618`); aguardando provisionamento de 2 contas no Firebase (`analista.beta` / `terceirizada2.alfa`), merge do fix `bearer_vazio` (`3401618`) e PRs `#153`/`#154`, QA-12 pós-deploy e artefatos finais JUnit/cobertura do SHA congelado |
| **Data da Execução** | 02/12/2026 |
| **Repositório Alvo** | `projeto-habilita/Habilita` (`apps/api`) |
| **Commit / SHA Auditado (`main`)** | `64c5aee` (`64c5aee4ec3b3a782d8cf1329b09153995ff4318`) — inclui `#155`, `#156`, `#157`, `#158`, `#159`, `#160`, `#161`; `#153` (`BUG-010`) e `#154` (Web J2) ainda abertos |
| **URL Pública da API (Verificada em 02/12/2026)** | `https://makers-habilita-api.vercel.app` (`GET /healthz` `200`, `GET /readyz` `200`, `GET /openapi.json` versão `0.2.0` com **25 caminhos / 29 operações**) |
| **Entregas Vinculadas** | `[HB-11]`, `[QA-08]` (`#84`), `[QA-12]` (`#87`), `[GT-02]` (`#141`), `[PO-15]` (`#28`) |
| **Laudo Anterior (CP4)** | [Laudo por SHA (`848cbe4`)](relatorio-848cbe4.md) |
| **Matriz de Rastreabilidade** | [Matriz 100% Must](matriz.md) |
| **Estratégia de Testes** | [Estratégia de Testes](estrategia.md) |

!!! warning "Documento em estado parcial (`Rascunho / Parcial`)"
    Os resultados registrados abaixo correspondem exclusivamente às verificações efetivamente executadas em `02/12/2026` sobre o SHA `64c5aee` (`main`), a correção `bearer_vazio` no branch `fix/hab-84-qa08-e-trava-cobertura` (`3401618`) e a API publicada em `https://makers-habilita-api.vercel.app`. A execução remota autenticada do QA-08 validou integralmente os Eixos 1, 2 (em `3401618`), 3 e 7 casos do Eixo 4 (`0` defeitos de autorização na API publicada); permanecem pendentes as 2 contas demo ausentes no Firebase Auth (`analista.beta` e `terceirizada2.alfa`), a execução pós-deploy (`[QA-12]`), os merges de `#153`/`#154`/`3401618` e a exportação final de artefatos do CI no SHA congelado.

---

## 1. Sumário Executivo (Aprovados × `xfail` × Não Executados / Pulados)

Para cumprir os critérios de transparência do **HB-11**, os resultados são apresentados separando explicitamente **Aprovados**, **`xfail` (com motivo e issue)**, **Falhas / Bloqueios** e **Não executados / Pulados (com motivo e bloqueio)**.

| Escopo / Suíte | Aprovados (`passed`) | `xfail` (Motivo / Issue) | Falhas (`failed`) | Não executados / Pulados (`skipped` / pendente) | Total / Situação |
|---|---:|---|---:|---|---|
| **QA-08 (`#84`) — Autorização Local (`TestClient`)** (`test_autorizacao_rotas.py` em `64c5aee`) | **215** | **2** (`strict=True` — `analista_sst` aceito em `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos`, `BUG-010` / `#119`, aguardando merge `#153`) | **0** | **0** | **217** · ✅ Baseline local íntegro |
| **QA-08 (`#84`) — Remoto: Eixo 1 (Sem token)** (`makers-habilita-api.vercel.app`) | **15** | **0** | **0** | **14 pulados** (rotas não-`GET` puladas pelo guardrail somente leitura) | **29** · ✅ `GET` público/protegido validado (`64c5aee` e `3401618`) |
| **QA-08 (`#84`) — Remoto: Eixo 2 (Token inválido/expirado) — `main` (`64c5aee`)** | **39** | **0** | **13** (`bearer_vazio`: `httpx.LocalProtocolError` no cliente HTTP do teste; `curl` confirmou `HTTP/2 401 application/problem+json` na API publicada) | **56 pulados** (rotas não-`GET` em modo somente leitura) | **108** · ⚠️ Corrigido no branch `3401618` |
| **QA-08 (`#84`) — Remoto: Eixo 2 (Token inválido/expirado) — branch `3401618`** | **52** | **0** | **0** | **56 pulados** (rotas não-`GET` em modo somente leitura) | **108** · ✅ 100% dos `GET` validados (aguardando merge na `main`) |
| **QA-08 (`#84`) — Remoto: Eixo 3 (Perfil não autorizado + Job interno) — autenticado (`3401618`)** | **18** | **0** | **0** | **36 pulados** (rotas não-`GET` em modo somente leitura) | **54** · ✅ 100% dos `GET` RBAC validados em produção |
| **QA-08 (`#84`) — Remoto: Eixo 4 (Cross-tenant / cross-terceirizada / listagens) — autenticado (`3401618`)** | **7** | **0** | **6** (exclusivamente fail-fast por 2 contas ausentes no Firebase Auth: `1` exigindo `HABILITA_TOKEN_ANALISTA_B` e `5` exigindo `HABILITA_TOKEN_TERCEIRIZADA_2`) | **12 pulados** (rotas não-`GET` em modo somente leitura) | **25** · ⚠️ 7/7 casos com credencial disponível aprovados (`0` falhas na API) |
| **QA-08 (`#84`) — Remoto: Guardrail** | **1** | **0** | **0** | **0** | **1** · ✅ Aprovado |
| **Suíte Completa (Unidade, Integração, Contrato, Upload, Falhas/Timeouts)** | *Pendente* | *Pendente* | *Pendente* | *Não executado no SHA congelado* (aguardando merge `#153`/`#154` e rodada final de CI) | ⏳ Pendente |
| **Smoke E2E Pós-Deploy (`[QA-12]` / `#87`)** | *Pendente* | *Pendente* | *Pendente* | *Não executado* (aguardando execução pós-deploy com credenciais de ambiente) | ⏳ Pendente |

---

## 2. Portão de Cobertura e Bloqueio de Publicação no CI (`#141` / `GT-02`)

### 2.1 Metas Obrigatórias (Hard Gates)

Conforme [Estratégia de Testes §7](estrategia.md#7-metas-de-qualidade-checkpoint-4), o pipeline de qualidade exige dois patamares mínimos não negociáveis:

| Escopo de Cobertura | Meta Mínima (Hard Gate) | Medição no SHA Congelado (`64c5aee` / final) | Status |
|---|---:|---:|:---:|
| **Cobertura Global (`habilita`)** | `>= 60%` | *Pendente — aguarda artefato final do CI após merge `#153`/`#154`* | ⏳ Pendente |
| **Cobertura de Domínio** | `>= 80%` | *Pendente — aguarda artefato final do CI após merge `#153`/`#154`* | ⏳ Pendente |

> Como referência histórica anterior, o laudo do Checkpoint 4 ([relatorio-848cbe4.md](relatorio-848cbe4.md)) registrou `93,06%` global e `91,80%` no domínio completo (`97,96%` no núcleo). Os números definitivos do HB-11 serão preenchidos exclusivamente a partir do XML de cobertura gerado pelo CI no SHA congelado.

### 2.2 Evidência de Bloqueio de Publicação no CI (`#141` `GT-02` + Gate Automatizado de 80% no Domínio)

- **Requisito:** comprovar que o workflow de CI bloqueia a publicação/merge caso a cobertura global fique abaixo de `60%` ou a cobertura do domínio fique abaixo de `80%` (issue `#141` / `GT-02` e gate automatizado de `80%` no domínio).
- **Evidência do workflow / execução CI:** *Pendente — inserir link da execução do GitHub Actions e trecho do job de cobertura (`#141` / `GT-02`) comprovando a falha controlada / enforcement dos gates `60%` global e `80%` domínio no SHA congelado.*

---

## 3. Autorização Pública — QA-08 (`#84`) nos 4 Eixos

### 3.1 Verificação de Saúde e Contrato na API Publicada (`02/12/2026`)

Ambiente alvo (ver [ADR 0013](../arquitetura/adr/0013-host-da-api-vercel-hobby.md)):

- **Base URL:** `https://makers-habilita-api.vercel.app`
- **`GET /healthz`:** `HTTP 200`
- **`GET /readyz`:** `HTTP 200`
- **`GET /openapi.json`:** versão `0.2.0`, expondo **25 caminhos** e **29 operações**

### 3.2 Baseline Local (`TestClient`) em `64c5aee`

- **Resultado:** **`215 passed`, `2 xfailed`, `0 failed`, `0 skipped`** (total de **217** casos em `test_autorizacao_rotas.py`).
- **Casos `xfail` (`strict=True`):**
  1. `POST /trabalhadores` permitindo `analista_sst` (`BUG-010` / `#119` — aguardando merge do PR `#153`).
  2. `POST /trabalhadores/{trabalhadorId}/documentos` permitindo `analista_sst` (`BUG-010` / `#119` — aguardando merge do PR `#153`).

### 3.3 Execução Remota (`HABILITA_BASE_URL=https://makers-habilita-api.vercel.app`)

As execuções remotas operam sob o guardrail estrito de modo somente leitura (operações mutáveis `POST`/`PUT`/`PATCH`/`DELETE` ignoradas com `pytest.skip` para não alterar dados publicados, alinhado à [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md)).

#### 3.3.1 Comparativo por Eixo (`main` `64c5aee` sem tokens × `fix/hab-84-qa08-e-trava-cobertura` `3401618` autenticado)

Na rodada autenticada em `02/12/2026` sobre o branch `fix/hab-84-qa08-e-trava-cobertura` (`3401618`, contendo a correção do cabeçalho `bearer_vazio`) contra `https://makers-habilita-api.vercel.app`, o `pytest` coletou **217** itens e concluiu com **`93 passed`, `6 failed`, `118 skipped`** (`0` falhas na API publicada — todas as `6` falhas decorrem exclusivamente da ausência de 2 contas demo no Firebase Auth).

| Eixo | Passed | Failed | Skipped | Diagnóstico / Observação |
|---|---:|---:|---:|---|
| **Eixo 1 — Sem token (`401` / `200` público)** | **15** | **0** | **14** | Idêntico em `main` (`64c5aee`) e `3401618`: 2 rotas públicas (`200`) e 13 rotas `GET` protegidas (`401 application/problem+json`) validadas; 14 não-`GET` puladas. |
| **Eixo 2 — Token inválido/expirado (`401`) — `main` (`64c5aee`)** | **39** | **13** | **56** | Em `64c5aee`, as 13 falhas ocorreram apenas em `bearer_vazio` por `httpx.LocalProtocolError` no cliente HTTP do teste (cabeçalho rejeitado localmente antes da rede; `curl` já confirmava `HTTP/2 401 application/problem+json`). |
| **Eixo 2 — Token inválido/expirado (`401`) — branch `3401618`** | **52** | **0** | **56** | Com o fix `bearer_vazio` (`3401618`), todos os **52/52** casos `GET` (13 rotas protegidas × 4 tokens inválidos) passaram contra a API publicada. |
| **Eixo 3 — Perfil não autorizado + Job interno (`403`/`401`)** | **18** | **0** | **36** | Antes sem tokens (`64c5aee`): `0 passed, 18 failed, 36 skipped`. Com as contas demo autenticadas (`3401618`): **18/18** casos `GET` RBAC retornaram `403 application/problem+json` (100% aprovados). Os 3 casos do job interno (`POST`) e 33 operações não-`GET` foram pulados pelo guardrail somente leitura. |
| **Eixo 4 — Cross-tenant / cross-terceirizada / listagens (`404`/isolamento)** | **7** | **6** | **12** | Antes sem tokens (`64c5aee`): `0 passed, 13 failed, 12 skipped`. Com as 5 contas demo autenticadas (`3401618`): **7/7** casos com credenciais disponíveis passaram (`404` anti-enumeração conforme ADR 0002) e **6** falharam por fail-fast de 2 variáveis sem conta provisionada (`HABILITA_TOKEN_ANALISTA_B` e `HABILITA_TOKEN_TERCEIRIZADA_2`). |
| **Guardrail remoto** | **1** | **0** | **0** | Proteção de modo somente leitura e fail-fast verificada (`test_modo_remoto_exige_token_real_e_bloqueia_mutacoes`). |
| **Total — Rodada live autenticada (`3401618`)** | **93** | **6** | **118** | **217** coletados · **93/93** verificações efetivamente executáveis aprovadas (**0** defeitos de autorização observados em produção). |

#### 3.3.2 Contas Demo Sondadas no Firebase Auth (`habilita-eb7ca`)

A autenticação utilizou tokens efêmeros em memória via Firebase Identity Toolkit (nenhuma senha, chave de API ou JWT foi registrada em disco ou relatório):

| Conta de Teste | Variável de Ambiente | Status no Firebase Auth | Claims Decodificadas (`tenantId` / `papel` / `terceirizadaId`) |
|---|---|---|---|
| `admin.alfa@demo.habilita.test` | `HABILITA_TOKEN_ADMIN` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='admin_contratante'`, `terceirizadaId=None` |
| `analista.alfa@demo.habilita.test` | `HABILITA_TOKEN_ANALISTA` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='analista_sst'`, `terceirizadaId=None` |
| `terceirizada1.alfa@demo.habilita.test` | `HABILITA_TOKEN_TERCEIRIZADA` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='terceirizada'`, `terceirizadaId='ter_alfa_1'` |
| `porteiro.alfa@demo.habilita.test` | `HABILITA_TOKEN_PORTEIRO` | ✅ Autenticada | `tenantId='tnt_alfa'`, `papel='porteiro'`, `terceirizadaId=None` |
| `admin.beta@demo.habilita.test` | `HABILITA_TOKEN_ADMIN_B` | ✅ Autenticada | `tenantId='tnt_beta'`, `papel='admin_contratante'`, `terceirizadaId=None` |
| `terceirizada2.alfa@demo.habilita.test` | `HABILITA_TOKEN_TERCEIRIZADA_2` | ❌ `HTTP 400: INVALID_LOGIN_CREDENTIALS` | *Não provisionada / indisponível no projeto `habilita-eb7ca`* |
| `analista.beta@demo.habilita.test` | `HABILITA_TOKEN_ANALISTA_B` | ❌ `HTTP 400: INVALID_LOGIN_CREDENTIALS` | *Não provisionada / indisponível no projeto `habilita-eb7ca`* |

#### 3.3.3 Detalhamento do Eixo 4 (`7 passed`, `6 failed`, `12 skipped`)

- **7 casos aprovados em produção (`HTTP 404 application/problem+json` anti-enumeração):**
  - Cross-tenant (**6 passed**): `obterContrato` (`tnt_beta` → `ctr_alfa_1`), `obterTrabalhador` (`tnt_beta` → `trb_alfa_1`), `obterConformidadeContrato` (`tnt_beta` → `ctr_alfa_1/conformidade`), `obterContrato` (`tnt_alfa` → `ctr_beta_1`), `obterTrabalhador` (`tnt_alfa` → `trb_beta_1`) e `obterDocumento` (`analista_sst` de `tnt_alfa` → `doc_beta_1_aso`).
  - Cross-terceirizada (**1 passed**): `obterTrabalhador` (`ter_alfa_1` → `/trabalhadores/trb_alfa_y1`).
- **6 falhas remanescentes (100% causadas pelo fail-fast local por ausência de conta no Firebase Auth, antes de qualquer chamada HTTP):**
  1. `test_eixo4_acesso_cross_tenant_retorna_404_anti_enumeracao[obterDocumento-analista_sst-tnt_beta-/documentos/doc_alfa_1_aso-None]` — exige `HABILITA_TOKEN_ANALISTA_B`.
  2. `test_eixo4_acesso_cross_terceirizada_retorna_404_anti_enumeracao[obterContrato-ter_alfa_2-/contratos/ctr_alfa_1]` — exige `HABILITA_TOKEN_TERCEIRIZADA_2`.
  3. `test_eixo4_acesso_cross_terceirizada_retorna_404_anti_enumeracao[obterTrabalhador-ter_alfa_2-/trabalhadores/trb_alfa_1]` — exige `HABILITA_TOKEN_TERCEIRIZADA_2`.
  4. `test_eixo4_acesso_cross_terceirizada_retorna_404_anti_enumeracao[obterDocumento-ter_alfa_2-/documentos/doc_alfa_1_aso]` — exige `HABILITA_TOKEN_TERCEIRIZADA_2`.
  5. `test_eixo4_acesso_cross_terceirizada_retorna_404_anti_enumeracao[obterConformidadeContrato-ter_alfa_2-/contratos/ctr_alfa_1/conformidade]` — exige `HABILITA_TOKEN_TERCEIRIZADA_2`.
  6. `test_eixo4_listagens_isoladas_por_tenant_e_terceirizada` — falha na inicialização por exigir `HABILITA_TOKEN_TERCEIRIZADA_2`.

**Pendências para encerramento do QA-08 (`#84`):**

1. Integrar na `main` a correção do caso `bearer_vazio` já validada no branch `fix/hab-84-qa08-e-trava-cobertura` (`3401618`).
2. Provisionar no Firebase Auth (`habilita-eb7ca`) as 2 contas complementares (`analista.beta@demo.habilita.test` com `tenantId='tnt_beta'`/`papel='analista_sst'` e `terceirizada2.alfa@demo.habilita.test` com `tenantId='tnt_alfa'`/`papel='terceirizada'`/`terceirizadaId='ter_alfa_2'`) e reexecutar o Eixo 4 para alcançar `99 passed, 0 failed, 118 skipped`.
3. Após merge do PR `#153`, confirmar a remoção dos `2 xfailed` no baseline local (`217 passed, 0 xfailed`).

---

## 4. Smoke E2E Pós-Deploy (`[QA-12]` / `#87`)

- **Status:** ⏳ **Pendente** — aguardando execução pós-deploy contra o ambiente publicado (`https://makers-habilita-api.vercel.app` e interface Web publicada) após fechamento das pendências `#153`/`#154`.
- **Escopo previsto para preenchimento:**
  - [ ] Verificação de saúde (`/healthz`, `/readyz`) e autenticação nos perfis canônicos.
  - [ ] Fluxo crítico E2E das jornadas da demo (incluindo reuso documental e consulta de portaria) respeitando os limites operacionais da [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md).
  - [ ] Registro de evidência (log/JSON/CI run) vinculado ao SHA congelado.

---

## 5. Matriz de Rastreabilidade (`matriz.md`)

- **Documento de referência:** [Matriz de Rastreabilidade (100% Must)](matriz.md).
- **Status de conciliação para `64c5aee` / SHA final:** ⏳ **Pendente** — após o merge de `#153` (RBAC `analista_sst`) e `#154` (Web J2) e a rodada final de testes no CI, reconciliar os status dos critérios afetados na [matriz.md](matriz.md) e registrar abaixo os links de execução verde no GitHub Actions.

---

## 6. Triagem de Severidade de Defeitos (`[PO-15]` / Critério `0 Críticos`)

Classificação segundo [Estratégia de Testes §11](estrategia.md#11-severidade-de-defeitos):

| Severidade | Critério de Gate (Demo Day) | Situação Atual em `64c5aee` | Observações |
|---|---|---|---|
| **Crítica** | **0 abertos** (bloqueia deploy/demo) | **0 abertos** *(verificado até a base `64c5aee`)* | Nenhum defeito crítico aberto após correção do `BUG-015` (`#135` / `#136`). |
| **Alta** | Resolver antes do congelamento | **1 em andamento (`#153` — `BUG-010` / `#119`)** | PR `#153` aberto para restringir `analista_sst` em `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos`. |
| **Média / Baixa** | Priorizado / backlog documentado | *Pendente de conciliação final* | Atualizar contagem consolidada após merge `#153`/`#154` e encerramento do QA-08/QA-12. |

---

## 7. Artefatos Exportados (HB-11)

- **Relatório JUnit XML (SHA congelado):** *Pendente — exportar após execução final no CI*
- **Relatório de Cobertura XML (SHA congelado):** *Pendente — exportar após execução final no CI*
- **Evidência QA-08 Remoto (4 eixos com `HABILITA_TOKEN_*`):** *Parcialmente concluída em `02/12/2026` no branch `3401618` (`93 passed, 6 failed por 2 contas demo ausentes, 118 skipped`; `0` defeitos na API) — exportar evidência final após provisionar `analista.beta` e `terceirizada2.alfa` e realizar merge na `main`*
- **Evidência Smoke E2E Pós-Deploy (`[QA-12]` / `#87`):** *Pendente — exportar após execução pós-deploy*
- **Índice de Relatórios:** [Relatórios de Testes e Qualidade](relatorios/index.md)

---

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 0.1 | 02/12/2026 | @CauaRVeloso | Estrutura inicial do laudo HB-11 para o SHA `64c5aee` (`main`) com verificação live de `https://makers-habilita-api.vercel.app`, resultados verificados do QA-08 (`#84`) local e remoto, portões de cobertura (`60%` global / `80%` domínio) e seções preparadas para Smoke E2E (`#87`), matriz e triagem final. |
| 0.2 | 02/12/2026 | @CauaRVeloso | Registro da execução live autenticada do QA-08 (`#84`) no branch `fix/hab-84-qa08-e-trava-cobertura` (`3401618`) contra `https://makers-habilita-api.vercel.app` com 5/7 contas demo (`93 passed, 6 failed, 118 skipped`): Eixo 1 (`15/15 GET`), Eixo 2 com fix `bearer_vazio` (`52/52 GET` vs `39/52` em `64c5aee`), Eixo 3 (`18/18 GET` RBAC), Eixo 4 (`7 passed`, `6 failed` por ausência de `analista.beta` e `terceirizada2.alfa`, `12 skipped`) e Guardrail (`1/1`). |
