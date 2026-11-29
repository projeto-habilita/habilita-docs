# Homologação da PO — Checkpoint 4

| Campo | Valor |
|---|---|
| Data | 29/11/2026 |
| Responsável | @Lelafeta (PO) |
| Versão testada | `main` do repositório Habilita (commit `4a6dd7a`) |
| Ambiente | Local, `docker compose up -d --build` + seed (`docker compose --profile seed run --rm seed`) |
| Forma de teste | Chamadas diretas à API (PowerShell), com tokens do emulador de Auth para cada papel |
| Jornadas cobertas | J1, J2, J3, métrica de reuso e isolamento entre clientes |
| Fora do escopo | J4 (PR #118 ainda não mesclado) e J5 (sem implementação); telas (PRs #130 a #134 ainda não mesclados) |

## 1. Resultado por passo

| # | Jornada | Rota | Usuário | Esperado | Obtido |
|---|---|---|---|---|---|
| 1 | Sessão | `GET /me` | admin.alfa | 200, `admin_contratante`, `tnt_alfa` | ✅ 200, **somente após chamar `/readyz`** (ver achado A1) |
| 2 | J1 | `GET /terceirizadas` | admin.alfa | 200, só terceirizadas do Alfa | ✅ 200 (`ter_alfa_1`, `ter_alfa_2`) |
| 3 | J1 | `GET /tipos-documento` | admin.alfa | 200 | ✅ 200 (`tdoc_aso`, `tdoc_nr35`) |
| 4 | J1 | `POST /tipos-documento` (NR-10, 24 meses) | admin.alfa | 201 | ✅ 201 (`tip_e911fc85`) |
| 5 | J1 | `POST /contratos` | admin.alfa | 201, vigente | ✅ 201 (`ctr_9281a5ab`, `vigente: true`) |
| 6 | J1 | `PUT /contratos/{id}/exigencias` (ASO, NR-35, NR-10) | admin.alfa | 200, `versaoMatriz` 1 | ✅ 200, 3 exigências |
| 7 | J1 | `POST /contratos` com `dataFim < dataInicio` | admin.alfa | 400 | ✅ 400, "dataFim não pode ser anterior a dataInicio" |
| 8 | J2 | `POST /contratos/{id}/alocacoes` (`trb_alfa_1`) | terceirizada1.alfa | 201, só NR-10 pendente | ✅ 201, VERMELHO com pendência única NR-10 `AUSENTE` |
| 9 | J2 | `POST /trabalhadores/{id}/documentos` (PDF válido) | terceirizada1.alfa | 201 `PENDENTE` | ✅ 201 (`doc_fd5f1884`) |
| 10 | J2 | Mesmo arquivo reenviado | terceirizada1.alfa | Recusar duplicata (Documento único §4.7) | ⚠️ 201, duplicata aceita (ver achado A3) |
| 11 | J2 | Upload de 6 MB | terceirizada1.alfa | 413 | ✅ 413, "excede o limite máximo permitido de 5000000 bytes" |
| 12 | J3 | `POST /documentos/{id}/aprovacao` | analista.alfa | 200 `APROVADO` | ✅ 200 |
| 13 | J3 | `GET /trabalhadores/trb_alfa_1` | admin.alfa | Semáforo VERDE no contrato novo | ✅ VERDE, `pendencias: []` |
| 14 | Isolamento | `GET /trabalhadores/trb_alfa_1` | admin.beta | 404 | ✅ 404, sem vazar dados |

**Resumo:** 13 de 14 passos conforme o esperado. Nenhum bloqueio de jornada depois do contorno do achado A1.

## 2. Métrica de defensibilidade (reuso)

Cena: o trabalhador `trb_alfa_1`, já aprovado em outro contrato com ASO e NR-35, é alocado num contrato novo que exige ASO, NR-35 e NR-10.

| Medida | Valor |
|---|---|
| Exigências do contrato novo | 3 |
| Atendidas por reuso, sem reenvio | **2 de 3 (67%)** — ASO e NR-35 |
| Enviado de novo | 1 (NR-10) |
| Tempo da alocação até o semáforo verde | **5 min 42 s** (16h40:11 → 16h45:53, horários gravados pela API; inclui o tempo de digitar os comandos) |

## 3. Achados

| ID | Achado | Severidade proposta | Encaminhamento |
|---|---|---|---|
| A1 | Logo após a API subir, todo login retorna 401 "The default Firebase app does not exist". O `extrair_usuario` (`comum/auth.py`) valida o token antes de o Firebase ser inicializado, o que só acontece no primeiro acesso ao Firestore (`comum/firestore.py`). Contorno: chamar `GET /readyz` uma vez. A resposta 401 também expõe a mensagem interna do SDK (BUG-008). | **Crítica** (quebra todas as jornadas após cada reinício). Severidade validada pelo tutor em 29/11 | Issue #135 (aberta por @ArthurFeitosa05). Correção: Gustavo. Registro no laudo como BUG-015: Cauã. Contorno documentado no runbook da demo, por rastreabilidade, a pedido do tutor |
| A2 | O seed usa a data de referência fixa 20/10/2026 (`--hoje`). Em 29/11, o ASO do `trb_alfa_2` (D+20) já aparece VENCIDO. A API calcula corretamente; o problema é a data do seed. | Média (afeta a demo) | Rodar o seed com `--hoje <data do dia>` no ensaio e no Demo Day e registrar no runbook da demo: Pedro e Cauã |
| A3 | Upload do mesmo arquivo (mesmo `sha256`) para o mesmo trabalhador e tipo é aceito e gera dois documentos pendentes na fila do analista. | Baixa | Backlog: recusar ou sinalizar duplicata pelo hash |
| A4 | A mensagem do 413 mostra "5000000 bytes". | Baixa (texto) | Tela deve exibir "5 MB": Arthur |
| A5 | O detalhe de `trb_alfa_1` lista só a alocação criada no teste, sem as de `ctr_alfa_1` e `ctr_alfa_2` previstas no seed. | A confirmar | Conferir se é esperado: Cauã |
| A6 | O Swagger (`/docs`) não envia o token, porque a API não declara esquema de segurança; o campo `authorization` é ignorado pela especificação OpenAPI. | Baixa | Declarar `HTTPBearer` para habilitar o botão Authorize: Gustavo (S9) |

## 4. Situação do frontend (informada por @ArthurFeitosa05 em 29/11)

| Jornada | API | Tela |
|---|---|---|
| J1 Contratos e matriz | ✅ Homologada | ❌ Não implementada (FE-05, #70) |
| J2 Trabalhadores e documentos | ✅ Homologada | 🟡 Lista com semáforo, paginação e estados; sem cadastro, alocação e upload |
| J3 Aprovação | ✅ Homologada | 🟡 Fila, visualização, aprovação e rejeição prontas; falta validar com a API |

Os PRs do frontend estão em cadeia e aguardam revisão: #130 (login) → #131 (J2) → #132 (J3 e semáforo) → #133 (semáforo acessível) e #134 (permissões por papel). Por isso, a cena de reuso da demo ainda não pode ser feita pela interface. A conclusão das telas Must atrasadas na S9 depende de consulta ao tutor.

## 5. Como reproduzir

```powershell
docker compose up -d --build
docker compose --profile seed run --rm seed
Invoke-RestMethod http://localhost:8000/readyz   # contorno do achado A1
```

Token de cada papel (senha do emulador `SenhaDemo123!`, ver `seed/README.md`):

```powershell
function Token($email) {
  (Invoke-RestMethod -Method Post -Uri "http://localhost:9099/identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=fake-api-key" -ContentType "application/json" -Body (@{email=$email; password="SenhaDemo123!"; returnSecureToken=$true} | ConvertTo-Json)).idToken
}
```

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 29/11/2026 | @Lelafeta | Homologação de J1 a J3, métrica de reuso e isolamento no ambiente local para o CP4. |
| 1.1 | 29/11/2026 | @Lelafeta | Severidade do A1 validada pelo tutor, contorno documentado e situação do frontend por jornada. |
