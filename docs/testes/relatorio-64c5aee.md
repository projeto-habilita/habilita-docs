# Relatório de Execução e Laudo de QA — HB-11 (`64c5aee`)

| Campo | Valor |
|---|---|
| **Marco / Gate** | HB-11 — Laudo de QA por SHA (Pré-Demo Day / Pós-Deploy Público) |
| **Status** | 🟡 **Rascunho / Parcial** — aguardando tokens QA-08 Eixos 3–4, QA-12 pós-deploy, merge `#153`/`#154` e artefatos finais JUnit/cobertura do SHA congelado |
| **Data da Execução** | 02/12/2026 |
| **Repositório Alvo** | `projeto-habilita/Habilita` (`apps/api`) |
| **Commit / SHA Auditado (`main`)** | `64c5aee` (`64c5aee4ec3b3a782d8cf1329b09153995ff4318`) — inclui `#155`, `#156`, `#157`, `#158`, `#159`, `#160`, `#161`; `#153` (`BUG-010`) e `#154` (Web J2) ainda abertos |
| **URL Pública da API (Verificada em 02/12/2026)** | `https://makers-habilita-api.vercel.app` (`GET /healthz` `200`, `GET /readyz` `200`, `GET /openapi.json` versão `0.2.0` com **25 caminhos / 29 operações**) |
| **Entregas Vinculadas** | `[HB-11]`, `[QA-08]` (`#84`), `[QA-12]` (`#87`), `[GT-02]` (`#141`), `[PO-15]` (`#28`) |
| **Laudo Anterior (CP4)** | [Laudo por SHA (`848cbe4`)](relatorio-848cbe4.md) |
| **Matriz de Rastreabilidade** | [Matriz 100% Must](matriz.md) |
| **Estratégia de Testes** | [Estratégia de Testes](estrategia.md) |

!!! warning "Documento em estado parcial (`Rascunho / Parcial`)"
    Os resultados registrados abaixo correspondem exclusivamente às verificações efetivamente executadas em `02/12/2026` sobre o SHA `64c5aee` e a API publicada em `https://makers-habilita-api.vercel.app`. As seções dependentes de tokens reais (`HABILITA_TOKEN_*`), execução pós-deploy (`[QA-12]`), merge de `#153`/`#154` e exportação final de artefatos do CI permanecem marcadas como **Pendentes** até o congelamento do SHA final.

---

## 1. Sumário Executivo (Aprovados × `xfail` × Não Executados / Pulados)

Para cumprir os critérios de transparência do **HB-11**, os resultados são apresentados separando explicitamente **Aprovados**, **`xfail` (com motivo e issue)**, **Falhas / Bloqueios** e **Não executados / Pulados (com motivo e bloqueio)**.

| Escopo / Suíte | Aprovados (`passed`) | `xfail` (Motivo / Issue) | Falhas (`failed`) | Não executados / Pulados (`skipped` / pendente) | Total / Situação |
|---|---:|---|---:|---|---|
| **QA-08 (`#84`) — Autorização Local (`TestClient`)** (`test_autorizacao_rotas.py` em `64c5aee`) | **215** | **2** (`strict=True` — `analista_sst` aceito em `POST /trabalhadores` e `POST /trabalhadores/{trabalhadorId}/documentos`, `BUG-010` / `#119`, aguardando merge `#153`) | **0** | **0** | **217** · ✅ Baseline local íntegro |
| **QA-08 (`#84`) — Remoto: Eixo 1 (Sem token)** (`makers-habilita-api.vercel.app`) | **15** | **0** | **0** | **14 pulados** (rotas não-`GET` puladas pelo guardrail somente leitura) | **29** · ✅ `GET` público validado |
| **QA-08 (`#84`) — Remoto: Eixo 2 (Token inválido/expirado)** | **39** | **0** | **13** (`bearer_vazio`: `httpx.LocalProtocolError` no cliente HTTP do teste; `curl` confirmou `HTTP/2 401 application/problem+json` na API publicada — correção preparada em branch) | **56 pulados** (rotas não-`GET` em modo somente leitura) | **108** · ⚠️ Reexecutar após fix `bearer_vazio` |
| **QA-08 (`#84`) — Remoto: Eixo 3 (Perfil não autorizado + Job interno)** | **0** | **0** | **18** (bloqueio: execução sem `HABILITA_TOKEN_*` reais) | **36 pulados** (rotas não-`GET` em modo somente leitura) | **54** · ⏳ Aguardando tokens `HABILITA_TOKEN_*` |
| **QA-08 (`#84`) — Remoto: Eixo 4 (Cross-tenant / cross-terceirizada / listagens)** | **0** | **0** | **13** (bloqueio: execução sem `HABILITA_TOKEN_*` reais) | **12 pulados** (rotas não-`GET` em modo somente leitura) | **25** · ⏳ Aguardando tokens `HABILITA_TOKEN_*` |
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

### 3.3 Execução Remota (`HABILITA_BASE_URL=https://makers-habilita-api.vercel.app`, sem `HABILITA_TOKEN_*`)

Execução realizada sob o guardrail estrito de modo somente leitura (operações mutáveis `POST`/`PUT`/`PATCH`/`DELETE` ignoradas com `pytest.skip` para não alterar dados publicados, alinhado à [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md)):

| Eixo | Passed | Failed | Skipped | Diagnóstico / Observação |
|---|---:|---:|---:|---|
| **Eixo 1 — Sem token (`401`)** | **15** | **0** | **14** | Rotas `GET` protegidas validaram `401` corretamente; 14 rotas não-`GET` puladas em modo somente leitura. |
| **Eixo 2 — Token inválido/expirado (`401`)** | **39** | **13** | **56** | As 13 falhas ocorreram exclusivamente no caso `bearer_vazio` por `httpx.LocalProtocolError` no cliente HTTP do teste (cabeçalho inválido rejeitado localmente antes da rede). Validação direta com `curl` confirmou **`HTTP/2 401` em `application/problem+json`** na API publicada; correção do teste preparada em branch. |
| **Eixo 3 — Perfil não autorizado + Job interno (`403`/`401`)** | **0** | **18** | **36** | Falhas esperadas por ausência de tokens reais `HABILITA_TOKEN_*` no ambiente de execução (fail-fast sem fallback simulado). |
| **Eixo 4 — Cross-tenant / cross-terceirizada / listagens (`404`/isolamento)** | **0** | **13** | **12** | Falhas esperadas por ausência de tokens reais `HABILITA_TOKEN_*` no ambiente de execução. |
| **Guardrail remoto** | **1** | **0** | **0** | Proteção de modo somente leitura e fail-fast verificada. |

**Pendências para encerramento do QA-08 (`#84`):**

1. Integrar a correção do caso `bearer_vazio` no cliente HTTP do teste e reexecutar o Eixo 2 contra `https://makers-habilita-api.vercel.app`.
2. Reexecutar os Eixos 3 e 4 contra `https://makers-habilita-api.vercel.app` com tokens reais (`HABILITA_TOKEN_*`) de todos os perfis canônicos.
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
- **Evidência QA-08 Remoto (4 eixos com `HABILITA_TOKEN_*`):** *Pendente — exportar após reexecução com tokens reais*
- **Evidência Smoke E2E Pós-Deploy (`[QA-12]` / `#87`):** *Pendente — exportar após execução pós-deploy*
- **Índice de Relatórios:** [Relatórios de Testes e Qualidade](relatorios/index.md)

---

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 0.1 | 02/12/2026 | @CauaRVeloso | Estrutura inicial do laudo HB-11 para o SHA `64c5aee` (`main`) com verificação live de `https://makers-habilita-api.vercel.app`, resultados verificados do QA-08 (`#84`) local e remoto, portões de cobertura (`60%` global / `80%` domínio) e seções preparadas para Smoke E2E (`#87`), matriz e triagem final. |
