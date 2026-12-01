# Registro de gasto — Checkpoints 2 e 3

| Campo | Valor |
|---|---|
| Status | Conforme (US$ 0,00 acumulado) |
| Data da declaração | 31/10/2026 (CP2) · atualizada em 15/11/2026 (CP3) |
| Responsável | @pedrolmelo (DevOps) |
| Aprovação | Tech Lead (@osamuelleite) |
| Relacionados | [FinOps](index.md), [Cotas dos planos gratuitos](cotas-gratuitas.md), [ADR 0010](../arquitetura/adr/0010-plano-custo-zero.md) |

## Declaração de gasto (Checkpoint 2 — 31/10/2026)

Em conformidade com as diretrizes do **Plano Custo Zero** ([ADR 0010](../arquitetura/adr/0010-plano-custo-zero.md)) e os requisitos do Checkpoint 2 (01/11/2026), o DevOps (@pedrolmelo) declara que:

> O gasto acumulado da plataforma Habilita em **31/10/2026** é de estritamente **US$ 0,00**, operando exclusivamente no plano **Spark** do projeto Firebase `habilita`, sem conta de faturamento vinculada e sem qualquer cartão de crédito cadastrado em nenhum serviço da infraestrutura.

## Checkpoint 3 (15/11/2026)

Em **15/11/2026**, para o Checkpoint 3, o gasto acumulado da plataforma Habilita permanece em estritamente **US$ 0,00**. Nenhum cartão de crédito ou conta de faturamento foi cadastrado em nenhum provedor.

> **Débito técnico registrado no Checkpoint 3 (API pública):** a publicação da API FastAPI em nuvem não foi realizada neste gate porque tanto o **Render** (mesmo na criação de serviço no plano Free) quanto o **Hugging Face Spaces** (Docker) exigiram cadastro de cartão de crédito ou assinatura paga na conta da equipe. Em cumprimento estrito à Regra de Ouro nº 1 do Plano Custo Zero ([ADR 0010 §3.1](../arquitetura/adr/0010-plano-custo-zero.md): *"Nunca cadastrar cartão em nenhum serviço"*), a API não foi ativada nessas plataformas. O frontend está configurado no Firebase Hosting (`habilita-eb7ca`), o banco e autenticação operam no plano Spark, o armazenamento em nuvem foi criado no plano Free do Supabase e a demonstração oficial ponta a ponta do CP3 ocorre localmente via `docker compose up` ([ADR 0011, D5](../arquitetura/adr/0011-divergencias-caderno.md)).

### Serviços do Checkpoint 3

| Serviço | Provedor | Plano | Estado no CP3 (15/11/2026) | Gasto acumulado |
|---|---|---|---|---|
| **Firebase Auth, Firestore, Hosting** | Google Firebase | Spark (Gratuito) | Ativo no projeto `habilita-eb7ca` (`https://habilita-eb7ca.web.app` e `https://habilita-eb7ca.firebaseapp.com`), sem faturamento vinculado | US$ 0,00 |
| **Supabase Storage (Arquivos)** | Supabase | Free Plan (1 GB) | Ativo na organização `Habilita` com bucket privado, sem método de pagamento | US$ 0,00 |
| **GitHub Actions e Pages** | GitHub | Free | Ativo (CI `ci-ok`, deploy do Hosting `deploy-web.yml`, agendamento `job-diario.yml` e documentação) | US$ 0,00 |
| **UptimeRobot (Monitoramento)** | UptimeRobot | Free 50 (50 monitores, 5 min) | Conta ativa no plano gratuito sem cartão; monitor HTTP configurado após o primeiro deploy da `main` no Hosting | US$ 0,00 |
| **API pública (Render / HF Spaces)** | — | — | **Não ativado (débito técnico do CP3):** provedores exigiram cartão de crédito/plano pago; demo ponta a ponta executada via `docker compose up` local | US$ 0,00 |

## Tabela de evidências

| Arquivo | O que prova | Data | Responsável | Estado |
|---|---|---|---|---|
| `evidencias/spark-plano.png` | Console do Firebase exibindo o selo do plano gratuito Spark ("Spark plan"). | 31/10/2026 | @pedrolmelo | **Existe** |
| `evidencias/firebase-plano.png` | Aba "Utilização e faturamento" do Firebase mostrando "Custo do projeto Spark: Sem custos financeiros" e cotas diárias do Cloud Firestore em 0%. | 15/11/2026 | @pedrolmelo | **Existe** |
| `evidencias/supabase-plano.png` | Painel de faturamento (*Billing*) da organização `Habilita` no Supabase comprovando assinatura no **Free Plan** limitada à cota gratuita incluída. | 15/11/2026 | @pedrolmelo | **Existe** |
| `evidencias/uptimerobot-plano.png` | Aba *Billing, plan & subscription* do UptimeRobot comprovando operação no plano **Free 50** (50 monitores, intervalo de 300 s) sem faturamento. | 15/11/2026 | @pedrolmelo | **Existe** |
| `evidencias/uptimerobot-monitor.png` | Painel do monitor HTTP(S) ativo no UptimeRobot para `https://habilita-eb7ca.web.app/` (status **Up**, checagem a cada 5 min). | 17/11/2026 | @pedrolmelo | **Existe** |
| `evidencias/render-plano.png` | Workspace do Render sem cartão de crédito. | — | @pedrolmelo | **Não aplicável (débito do CP3):** Render exigiu cartão de crédito no cadastro do serviço gratuito e não foi ativado |

### Evidências do plano Firebase Spark (CP2 e CP3)

![Plano Spark no Firebase](evidencias/spark-plano.png)
*Figura 1: Captura do console do Firebase evidenciando o selo Spark plan (CP2).*

![Utilização e faturamento Firebase Spark](evidencias/firebase-plano.png)
*Figura 2: Tela "Utilização e faturamento" do Firebase comprovando "Sem custos financeiros" no plano Spark e consumo de cotas dentro do limite gratuito (CP3).*

### Evidência do plano Supabase Free (CP3)

![Plano Free no Supabase](evidencias/supabase-plano.png)
*Figura 3: Painel de Billing da organização Habilita no Supabase operando no Free Plan sem método de pagamento (CP3).*

### Evidência do plano UptimeRobot Free (CP3)

![Plano Free 50 no UptimeRobot](evidencias/uptimerobot-plano.png)
*Figura 4: Painel Billing, plan & subscription do UptimeRobot operando no plano Free 50 (CP3).*

![Monitor ativo no UptimeRobot](evidencias/uptimerobot-monitor.png)
*Figura 5: Monitor HTTP(S) ativo no UptimeRobot acompanhando https://habilita-eb7ca.web.app/ com status Up (CP3).*

---

## Checkpoint 4 (29/11–30/11/2026)

Em **29/11/2026** (com evidências coletadas e atualizadas em **30/11/2026**), o gasto acumulado da plataforma Habilita permanece em estritamente **US$ 0,00**, sem nenhum cartão de crédito cadastrado em qualquer serviço e com a **reserva de US$ 10,00 intacta** (teto do Plano Custo Zero: US$ 0,00).

| Data | Total acumulado | Cartão cadastrado? | Reserva de US$ 10 | 3 maiores consumos de cota | Contingência da ficha |
|---|---|---|---|---|---|
| **29/11/2026** | **US$ 0,00** | **Não** (nenhum serviço) | **Intacta (US$ 10,00 / 100%)** | 1. **Cloud Firestore:** 0% (0/50 mil leituras/dia; 0/20 mil escritas/dia)<br>2. **Supabase:** Storage `0,00 GB / 1 GB` (0%); Database `24,96 MB / 0,5 GB` (~4,9%)<br>3. **GitHub Actions:** uso dentro da cota gratuita (CI/CD em repositório público) | `UPLOADS_HABILITADOS=false` + demonstração com `seed` local |

### Serviços e evidências no Checkpoint 4

| Serviço / Controle | Evidência | Estado em 30/11/2026 | Gasto |
|---|---|---|---|
| **Firebase (Spark)** | [firebase-plano-cp4.png](evidencias/firebase-plano-cp4.png) | Plano Spark ("Sem custos financeiros"); Firestore 0%; Hosting `3,2 MB / 10 GB/mês` (downloads) e `4,3 MB / 10 GB` (armazenamento) | US$ 0,00 |
| **Supabase (Free Plan)** | [supabase-plano-cp4.png](evidencias/supabase-plano-cp4.png) · [supabase-uso-cp4.png](evidencias/supabase-uso-cp4.png) | Free Plan sem método de pagamento; bucket privado `documentos` (`file_size_limit = 4.400.000` bytes); Storage `0,00 GB / 1 GB`; DB `24,96 MB / 0,5 GB` | US$ 0,00 |
| **Vercel (Hobby — API)** | [vercel-plano-cp4.png](evidencias/vercel-plano-cp4.png) | **Hobby Plan Active**, *No payment methods added* (ADR 0013); projeto `habilita-api` criado e aguardando merge de `Habilita#155` para servir `/healthz` e `/readyz` | US$ 0,00 |
| **UptimeRobot (Free 50)** | [uptimerobot-plano.png](evidencias/uptimerobot-plano.png) · [uptimerobot-monitor.png](evidencias/uptimerobot-monitor.png) | Plano Free 50 sem cartão; monitor do Hosting ativo (monitor `/readyz` da API entra após conclusão do `Habilita#155`) | US$ 0,00 |
| **IAM mínimo (`DO-06`)** | [iam-github-hosting-deploy.png](evidencias/iam-github-hosting-deploy.png) | Conta `github-hosting-deploy` restrita aos papéis padrão do `firebase init hosting:github`: `Administrador do Firebase Hosting`, `Leitor de chaves de API` e `Administrador do Firebase Authentication` (necessário para a action `action-hosting-deploy` registrar automaticamente os domínios temporários de preview de PR nos domínios autorizados do Auth) | — |
| **2ª pessoa nos serviços (`DO-15`)** | [firebase-membros.png](evidencias/firebase-membros.png) · [supabase-membros.png](evidencias/supabase-membros.png) | **Firebase:** 5 membros (2 Proprietários, 3 Editores).<br>**Supabase:** 3 membros (2 Owners, 1 Developer convidado).<br>**Vercel Hobby:** exceção aprovada pelo Tech Lead (`@osamuelleite`) em 29/11 usando e-mail compartilhado da organização (membro extra é pago no Hobby).<br>**UptimeRobot Free 50:** plano gratuito não possui assentos de equipe (*Login seats: 0*), operando com a conta da organização | — |

![Firebase Spark e cotas no CP4](evidencias/firebase-plano-cp4.png)
*Figura 6: Utilização e faturamento do Firebase Spark em novembro/2026 sem custos financeiros.*

![Supabase Free Plan no CP4](evidencias/supabase-plano-cp4.png)
*Figura 7: Billing da organização Habilita no Supabase no Free Plan.*

![Uso do Supabase no CP4](evidencias/supabase-uso-cp4.png)
*Figura 8: Uso de Storage (0,00 GB / 1 GB) e Database (24,96 MB / 0,5 GB) no Supabase (15 Nov – 15 Dec 2026).*

![Vercel Hobby sem cartão no CP4](evidencias/vercel-plano-cp4.png)
*Figura 9: Team Settings / Billing na Vercel mostrando Hobby Plan Active e nenhum método de pagamento cadastrado.*

![IAM mínimo de github-hosting-deploy](evidencias/iam-github-hosting-deploy.png)
*Figura 10: Console do IAM confirmando os papéis mínimos da conta de serviço `github-hosting-deploy` (`DO-06`).*

![Membros no Firebase](evidencias/firebase-membros.png)
*Figura 11: Usuários e permissões do projeto `habilita-eb7ca` no Firebase com múltiplos membros (`DO-15`).*

![Membros no Supabase](evidencias/supabase-membros.png)
*Figura 12: Equipe da organização Habilita no Supabase (`DO-15`).*

## Como outra pessoa confere

Para reproduzir a verificação de custo zero de forma independente:

1. Acessar o [Console do Firebase](https://console.firebase.google.com/) com uma conta membro do projeto `habilita-eb7ca`.
2. No menu lateral esquerdo inferior, ou acessando o ícone de engrenagem (**Configurações do projeto**) → aba **Utilização e faturamento**.
3. Confirmar que o plano ativo exibido é o **Spark** ("Sem custos financeiros").
4. No painel do **Supabase** (organização `Habilita` → *Organization Settings → Billing*), confirmar que o *Subscription Plan* exibido é **Free Plan**.
5. No painel do **UptimeRobot** (*Account settings → Billing, plan & subscription*), confirmar que o *Current plan* é **Free 50**.

## Se algum dia o gasto deixar de ser zero

Caso ocorra qualquer cobrança ou desvio inesperado que resulte em gasto superior a zero (substituindo o campo "motivo e contenção" do checklist do Caderno):

1. **Registro imediato:** o responsável deve documentar imediatamente a data, o serviço originador e o montante financeiro incorrido.
2. **Identificação da causa raiz:** apurar se houve clique acidental em upgrade de plano, provisionamento fora do tier gratuito ou vazamento de chave.
3. **Ação de contenção imediata:** desligar ou rebaixar imediatamente o recurso gerador de custo para a modalidade gratuita no mesmo instante.
4. **Comunicação:** notificar no mesmo dia o Tech Lead (@osamuelleite) e os tutores do AI Lab / Makers sobre a ocorrência e as medidas tomadas.
5. **Auditoria:** registrar o incidente no relatório semanal de FinOps com a devida ação corretiva para evitar reincidência.

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 31/10/2026 | @pedrolmelo | Versão inicial: registro de gasto US$ 0,00 no Checkpoint 2, declaração do DevOps e evidência do plano Spark. |
| 1.1 | 15/11/2026 | @pedrolmelo | Seção do Checkpoint 3 com gasto US$ 0,00, evidências do Firebase Spark (`firebase-plano.png`), Supabase Free (`supabase-plano.png`) e UptimeRobot Free (`uptimerobot-plano.png`), e registro do débito técnico da API pública por exigência de cartão no Render/HF Spaces. |
| 1.2 | 30/11/2026 | @pedrolmelo | Registro do Checkpoint 4 (linha de 29/11, gasto US$ 0,00, reserva de US$ 10 intacta, 3 maiores consumos de cota, contingência `UPLOADS_HABILITADOS=false` + seed), print da Vercel Hobby (`vercel-plano-cp4.png`), evidência de IAM mínimo (`DO-06`) e 2ª pessoa nos serviços (`DO-15`). |
