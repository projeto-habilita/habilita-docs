# Operação (Runbook)

| Campo | Valor |
|---|---|
| Status | Ativo (Checkpoint 4 — versão Plano Custo Zero) |
| Responsável | @pedrolmelo (DevOps) e @osamuelleite (Tech Lead) |
| Última atualização | 01/12/2026 |
| Relacionados | [ADR 0003](../arquitetura/adr/0003-ci-cd.md), [ADR 0007](../arquitetura/adr/0007-recalculo-idempotente.md), [ADR 0010](../arquitetura/adr/0010-plano-custo-zero.md), [ADR 0013](../arquitetura/adr/0013-host-da-api-vercel-hobby.md), [FinOps](../finops/index.md), [Cotas gratuitas](../finops/cotas-gratuitas.md) |

## 1. Estado operacional

Este runbook descreve apenas os procedimentos operacionais que **existem de fato**. Todas as linhas de produção (API, job diário, monitoramento `/readyz` e rollback) refletem o estado verificado em 01/12/2026.

| Componente | Estado | Onde roda / URL |
|---|---|---|
| **Frontend (SPA React + Vite)** | **Ativo** (workflow `.github/workflows/deploy-web.yml` e `firebase.json`) | Firebase Hosting (plano Spark, projeto `habilita-eb7ca`): `https://habilita-eb7ca.web.app` e `https://habilita-eb7ca.firebaseapp.com`, além de canais de preview por PR (`expires: 7d`) |
| **Banco de dados e Autenticação** | **Ativo** | Cloud Firestore (`us-central1`, regras `deny-all`) e Firebase Authentication no projeto `habilita-eb7ca` (plano Spark) |
| **Armazenamento de documentos** | **Ativo** (bucket criado em nuvem; emulador/serviço local no Compose) | Supabase Storage (plano Free, 1 GB, bucket privado sem políticas para `anon`/`authenticated`) |
| **Job diário de recálculo** | **Ativo** (`.github/workflows/job-diario.yml` validado na nuvem em 01/12/2026 com idempotência: [`46738088804`](https://github.com/projeto-habilita/Habilita/actions/runs/46738088804) → [`46738231621`](https://github.com/projeto-habilita/Habilita/actions/runs/46738231621) e teste de falha [`46745984809`](https://github.com/projeto-habilita/Habilita/actions/runs/46745984809)) | GitHub Actions (`cron: "0 6 * * *"` = 03:00 BRT e `workflow_dispatch`) chamando `POST https://makers-habilita-api.vercel.app/internal/jobs/recalculo-vencimentos` |
| **Monitoramento externo** | **Ativo** (monitores no Firebase Hosting e em `GET https://makers-habilita-api.vercel.app/readyz` via Keyword `ok`, `Up`, alerta por e-mail testado em 01/12/2026) | UptimeRobot (conta Free 50, intervalo de 5 minutos, alerta por e-mail) |
| **API FastAPI em nuvem** | **Ativo** (deploy em produção via `.github/workflows/deploy-api.yml` com job `smoke-pos-deploy` verde em [execução `46699618750`](https://github.com/projeto-habilita/Habilita/actions/runs/46699618750)) | **Vercel Hobby** ([ADR 0013](../arquitetura/adr/0013-host-da-api-vercel-hobby.md)): `https://makers-habilita-api.vercel.app` (variável `API_URL`) |

---

## 2. Verificações de saúde (`/healthz` e `/readyz`)

- **`GET /healthz` (verificação de vida — *liveness*):**
  - **Estado:** ativo em produção (`apps/api/src/habilita/saude/rotas.py` e `https://makers-habilita-api.vercel.app/healthz`).
  - **Comportamento:** responde `200 OK` com `{"status": "ok"}` sem consultar Firestore ou Supabase Storage, e sem retornar dados pessoais.
  - **Como verificar localmente ou em produção:**
    ```bash
    curl -sS -f http://127.0.0.1:8000/healthz
    curl -sS -f https://makers-habilita-api.vercel.app/healthz
    ```
- **`GET /readyz` (verificação de prontidão — *readiness*):**
  - **Estado:** ativo em produção (`https://makers-habilita-api.vercel.app/readyz`, validado no `smoke-pos-deploy` e nos ensaios de 01/12/2026 respondendo `200 OK` com `{"status": "ok"}`): faz uma consulta curta ao Firestore real e responde `200` ou `503`. Fora do ambiente local, a falta do cliente do Firestore também responde `503`.

---

## 3. Monitoramento externo (UptimeRobot)

- **Configuração atual:**
  - Conta no plano **Free 50** (sem cartão de crédito, até 50 monitores com checagem a cada 5 minutos / 300 segundos e notificação por e-mail).
  - Monitor HTTP(S) ativo acompanhando a disponibilidade do frontend publicado no Firebase Hosting (`https://habilita-eb7ca.web.app`), respondendo **Up** com checagens a cada 5 minutos.
  - Monitor **Keyword** (`ok`) ativo em `GET https://makers-habilita-api.vercel.app/readyz` (**Up**, 5 min): utiliza o tipo Keyword no plano gratuito porque o monitor HTTP(S) padrão envia `HEAD` (que retorna `405` no FastAPI `@router.get`), enquanto o Keyword envia `GET`. Alerta por e-mail validado em `01/12/2026` (`17:58:34 GMT-3`).

![Monitor UptimeRobot ativo em habilita-eb7ca.web.app](../finops/evidencias/uptimerobot-monitor.png)
*Evidência do monitor HTTP(S) ativo no UptimeRobot para `https://habilita-eb7ca.web.app/` (status Up, checagem a cada 5 min).*

---

## 4. Procedimento de Rollback

### 4.1 Rollback do Frontend no Firebase Hosting (ativo)

O workflow `.github/workflows/deploy-web.yml` publica uma nova versão no canal `live` a cada execução bem-sucedida do workflow `CI` na branch `main`. Caso uma versão publicada apresente regressão visual ou falha:

**Opção A — Rollback imediato pelo Console do Firebase (em segundos, sem novo build):**

1. Acessar o [Console do Firebase](https://console.firebase.google.com/project/habilita-eb7ca/hosting/sites) com uma conta autorizada do projeto `habilita-eb7ca`.
2. No menu lateral, abrir **Criação → Hosting** e clicar em **Ver** no domínio principal (`habilita-eb7ca.web.app`).
3. Na aba **Histórico de versões** (*Release history*), localizar a versão estável imediatamente anterior.
4. Clicar no menu de três pontos (`⋮`) à direita da versão anterior e selecionar **Fazer rollback** (*Rollback*) → confirmar.
5. Verificar imediatamente no navegador (`https://habilita-eb7ca.web.app`) que a versão anterior voltou a ser servida (o `index.html` usa `Cache-Control: no-cache`, garantindo atualização imediata).

**Opção B — Rollback via Git (reversão rastreável na `main`):**

1. Criar uma branch de reversão (`fix/hab-NN-revert-deploy-web`) com `git revert <sha-do-commit-com-defeito>`.
2. Abrir Pull Request para a `main`, aguardar o check obrigatório `ci-ok` e as 2 aprovações.
3. Após o squash merge na `main`, a conclusão do workflow `CI` acionará automaticamente o job `live` do `deploy-web.yml`, republicando a versão revertida.

**Ensaio realizado (30/11/2026):** reversão executada via histórico de versões no Console do Firebase Hosting (`habilita-eb7ca`) por `@pedrolmelo`, com troca instantânea (`< 5 s`) por tratar-se de conteúdo estático em CDN.

### 4.2 Rollback da API na Vercel (ensaiado em 01/12/2026)

- **Estado:** ativo e ensaiado em produção com **rollback e retorno** em `01/12/2026` (tarefa `DO-12`).
- **Limite do plano:** no Hobby, o rollback imediato volta **apenas ao deploy de produção imediatamente anterior** ([documentação da Vercel](https://vercel.com/docs/deployments/rollback-production-deployment)).
- **Opção A, pelo painel (instantâneo, sem novo build):** abrir o projeto na Vercel (`Deployments`), clicar no menu `...` do deploy de produção anterior (ou usar *Instant Rollback*), confirmar a promoção e validar `/healthz`, `/readyz`, `/me` (`401`) e CORS. Para retornar à versão mais nova, promover novamente o deploy recente via `...` → *Promote to Production*.
- **Opção B, pelo Git:** `git revert` do commit com defeito, PR para a `main`, `ci-ok` e aprovações. Depois do merge, o CI verde aciona o `deploy-api.yml` (`vercel deploy --prebuilt --prod`).
- **Comportamento após retorno:** na promoção explícita pelo painel e no workflow via CLI (`vercel deploy --prebuilt --prod`), o ambiente voltou ao normal sem exigir reativação manual de promoção automática.

**Registro do ensaio em produção (`01/12/2026`, executado por `@pedrolmelo`):**

| Etapa | Horário (BRT / UTC) | Deployment / Alteração | Duração | Verificação / Resultado |
|---|---|---|---|---|
| **Linha de base** | `14:33:06 BRT` (`17:33:06 UTC`) | `EL3kSsoZe` (`https://habilita-lpgscbnx4-habilita2.vercel.app`, SHA `8dea855`) | — | `GET /healthz` → `200`, `GET /readyz` → `200` |
| **Rollback** | `14:38 BRT` (`17:38 UTC`) | `EL3kSsoZe` → `4eWqa72nn` (deploy anterior via painel Vercel) | `8 s` | `17:38:53 UTC`: `/healthz` → `200`, `/readyz` → `200`, `/me` sem token → `401`, CORS Hosting → `200` |
| **Retorno** | `14:40 BRT` (`17:40 UTC`) | `4eWqa72nn` → `EL3kSsoZe` (promoção de volta via painel Vercel) | `1 s` | `17:40:18 UTC`: `/healthz` → `200`, `/readyz` → `200`, `/me` sem token → `401`, CORS Hosting → `200`, CORS `evil.example` → `400` |

### 4.3 Publicação da API

1. O workflow `deploy-api.yml` roda depois do CI verde de um push na `main` do próprio repositório, ou por disparo manual (`workflow_dispatch`). Rode manualmente **só a partir da `main`**.
2. Ele para se faltar `VERCEL_TOKEN`, `VERCEL_ORG_ID` ou `VERCEL_PROJECT_ID`, ou se `APP_ENV` não for `prod`.
3. O job `smoke-pos-deploy` (`DO-09`, `needs: deploy-prod`) valida automaticamente após cada publicação `/healthz` (`200`), `/readyz` (`200`), `/me` sem token (`401`) e CORS permitido/recusado, registrando o SHA publicado e o link do deployment no resumo da execução.
4. Os logs de execução do Hobby ficam disponíveis por 1 hora: investigue uma falha logo.

**Falha `APP_ENV ... (encontrado: '[SENSITIVE]')`:** a variável foi marcada como *Sensitive* na Vercel, e o `vercel pull` não devolve o valor. No painel do projeto, apague `APP_ENV`, crie-a de novo com o valor `prod`, **sem** marcar *Sensitive*, no ambiente de produção, e rode o workflow outra vez. Não remova a trava do workflow.

---

## 5. Execução manual do Job Diário (`workflow_dispatch`)

O workflow `.github/workflows/job-diario.yml` agenda a execução diária para `06:00 UTC` (`03:00` em `America/Sao_Paulo`, conforme [ADR 0007 §3.1](../arquitetura/adr/0007-recalculo-idempotente.md)) e permite disparo manual para testes, demonstrações ou reprocessamento (seguro por ser idempotente).

### Como disparar manualmente no GitHub

1. No repositório `projeto-habilita/Habilita`, abrir a aba **Actions**.
2. Na barra lateral esquerda, selecionar o workflow **Job Diário (Recálculo de Vencimentos)**.
3. Clicar no botão **Run workflow** (canto direito):
   - **Branch:** `main`
   - **`dataReferencia` (opcional):** informar uma data no formato `YYYY-MM-DD` (ex.: `2026-11-15`) ou deixar em branco para usar a data atual em `America/Sao_Paulo`.
4. Clicar em **Run workflow** e acompanhar o log do job `recalculo-vencimentos`.

### Comportamento do workflow

- **Se a variável `API_URL` não estiver configurada:**
  - Nas execuções agendadas (`schedule`), o workflow emite `::notice::API pública não configurada, job ignorado: débito do CP3` e encerra com código `0` (evitando falsos alertas de falha).
  - Nas execuções manuais (`workflow_dispatch`), o workflow falha cedo com `::error::` em português explicando que a variável `API_URL` precisa ser configurada.
- **Com `API_URL` configurada e API publicada** (situação atual: `https://makers-habilita-api.vercel.app`):
  - O workflow envia `POST <API_URL>/internal/jobs/recalculo-vencimentos` com cabeçalho `Authorization: Bearer <JOB_TOKEN>` (sem nunca imprimir o segredo no log) e `curl --fail --retry 3 --max-time 120` (validado em `01/12/2026` na [execução `46682414943`](https://github.com/projeto-habilita/Habilita/actions/runs/46682414943)).

---

## 6. Rotação de chaves e segredos

Nenhum segredo fica no código ou no histórico do Git (verificado pelo Gitleaks em todo commit e PR). Caso haja suspeita de exposição ou necessidade de rotação periódica:

| Segredo / Variável | Onde fica guardado | Como rotacionar |
|---|---|---|
| **`FIREBASE_SERVICE_ACCOUNT`** | GitHub Secrets (`projeto-habilita/Habilita`) | 1. No Console do IAM/Firebase (`habilita-eb7ca`), localizar a conta de serviço `github-hosting-deploy` (papéis restritos ao deploy).<br>2. Gerar uma nova chave JSON e excluir imediatamente a chave anterior.<br>3. Atualizar o secret `FIREBASE_SERVICE_ACCOUNT` em *Settings → Secrets and variables → Actions* no GitHub e apagar o arquivo JSON local. |
| **`JOB_TOKEN`** | GitHub Secrets e variável do projeto na Vercel | 1. Gerar um novo valor aleatório de pelo menos 32 bytes (`openssl rand -hex 32`).<br>2. Atualizar o secret no GitHub e a variável na Vercel.<br>3. Publicar a API de novo para a variável valer. |
| **`CPF_HMAC_KEY`** | Variável do projeto na Vercel (e `.env` local, com outro valor) | ⚠️ **Atenção:** trocar a chave HMAC invalida a busca pelos hashes de CPF já gravados no Firestore. Em caso de comprometimento, rotacionar a chave e reprocessar os cadastros de trabalhadores. |
| **`SUPABASE_SERVICE_KEY`** | Variável do projeto na Vercel (nunca no navegador) | 1. No painel do Supabase (*Project Settings → API*), gerar nova chave `service_role`.<br>2. Atualizar a variável na Vercel e publicar a API de novo. |
| **`FIREBASE_SERVICE_ACCOUNT_JSON`** | Variável do projeto na Vercel | Gerar nova chave da conta de serviço da API (papel mínimo), atualizar a variável, publicar de novo e excluir a chave antiga. |
| **`VERCEL_TOKEN`** | GitHub Secrets | Revogar o token na Vercel, criar outro e atualizar o secret. |

### Variáveis do projeto da API na Vercel

Nomes lidos por `apps/api/src/habilita/config.py`. Os valores ficam só na Vercel.

- **Comuns:** `APP_ENV` (obrigatoriamente `prod`; não marcar como sensível, porque o workflow precisa ler), `FIREBASE_PROJECT_ID`, `CORS_ORIGINS` (só os domínios HTTPS do Hosting), `STORAGE_URL`, `STORAGE_PUBLIC_URL` e `STORAGE_BUCKET`.
- **Sensíveis:** `CPF_HMAC_KEY`, `JOB_TOKEN`, `SUPABASE_SERVICE_KEY` e `FIREBASE_SERVICE_ACCOUNT_JSON`.
- **No bucket do Supabase de produção:** `file_size_limit` igual a 4.400.000 bytes.

---

## 7. Plano de corte e contenção por cotas gratuitas

Como o projeto opera sem cartão de crédito e sem conta de faturamento ([ADR 0010](../arquitetura/adr/0010-plano-custo-zero.md)), não há risco de cobrança financeira, mas o esgotamento de uma cota gratuita interrompe temporariamente o serviço. Os gatilhos e ações de contenção (Firestore 50 mil leituras/dia, Supabase 1 GB e pausa por inatividade de 7 dias, GitHub Actions) estão detalhados em:

- [FinOps — Plano de corte por esgotamento de cotas](../finops/index.md#plano-de-corte-por-esgotamento-de-cotas)
- [Cotas dos planos gratuitos — Guia para o PO](../finops/cotas-gratuitas.md)

---

## 8. Exceção de teste de carga em produção (DO-08)

- **Situação da exceção:** aprovada pelo Tech Lead (`@osamuelleite`) em **29/11/2026**, **sem confirmação do tutor** para o teto proposto na [ADR 0012](../arquitetura/adr/0012-teto-teste-carga-producao.md) (que permanece com status **Proposto**).
- **Regra aplicada:** a ADR 0012 proíbe testes de carga em produção a partir de **28/11/2026** e em dias de gate, para preservar a cota diária do Cloud Firestore Spark (50.000 leituras/dia) antes do Demo Day.
- **Evidência adotada (`k6` local):** execução local realizada pelo QA (`@CauaRVeloso`) em `127.0.0.1:8000` (Docker Compose com `cpus: 0.5`), registrada em [Laudo de Execução (`848cbe4`)](../testes/relatorio-848cbe4.md) e [k6-resumo-cp4.json](../testes/relatorios/k6-resumo-cp4.json) (mergeado em `projeto-habilita/habilita-docs#62`):
  - **Volume:** `2.509` requisições (`20 VUs × 60 s`), `0,00%` de falhas HTTP.
  - **Escrita (`p95`):** **`1.063,27 ms`** — aprovada (meta `≤ 1.500 ms`).
  - **Leitura (`p95`):** **`1.507,45 ms`** — **não atingiu a meta** de `≤ 800 ms` (débito aberto em [Habilita#122](https://github.com/projeto-habilita/Habilita/issues/122) / `BUG-013`).
- **Smoke pós-deploy (`DO-09`):** não executa carga nem `k6` em produção; trata-se exclusivamente de uma **verificação funcional leve** com poucas requisições no tenant de smoke (`tnt_smoke`).

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 14/10/2026 | @osamuelleite | Versão inicial, conciliação PO + Tech Lead. Itens de operação previstos para o CP3 e o CP4. |
| 1.1 | 15/11/2026 | @pedrolmelo | Substituição do aviso `todo` pelo runbook real do Checkpoint 3 (Plano Custo Zero): estado dos componentes, `/healthz` e `/readyz`, UptimeRobot, rollback do Firebase Hosting, execução manual do job diário (`workflow_dispatch`), rotação de segredos e registro das pendências da API pública. |
| 1.2 | 30/11/2026 | @osamuelleite | Host da API passa a ser a Vercel Hobby (ADR 0013): estado, publicação, rollback e variáveis (`TL-06`). |
| 1.3 | 30/11/2026 | @pedrolmelo | Registro do ensaio de rollback do Firebase Hosting (30/11/2026, `< 5 s`) e da exceção do teste de carga em produção (`DO-08`, evidência k6 local de `#62` com leitura acima da meta em `Habilita#122`). |
| 1.4 | 01/12/2026 | @pedrolmelo | Registro do ensaio de rollback e retorno da API na Vercel (`8 s` / `1 s`, `DO-12`), atualização do estado ativo da API (`smoke-pos-deploy` `46699618750`), `/readyz` e job diário (`46682414943`). |
