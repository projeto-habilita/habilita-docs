# Demo Day

Roteiro: problema → hipótese de valor → jornada principal → critérios comprovados → segurança → qualidade → custo → defensibilidade.

Cena central: **um trabalhador que já está no contrato 1 entra no contrato 2 sem reenviar documento válido, fica verde e passa pela portaria.**

> **Situação atual (01/12/2026):** as jornadas J1 a J3 estão entregues e homologadas na API (ver [Homologação da PO — CP4](../testes/homologacao-po-cp4.md)). No frontend, login via Firebase Auth (`Habilita#161`), lista de trabalhadores com semáforo (J2) e fila de aprovação (J3) estão publicados em produção. Em 01/12/2026, a **API foi publicada na Vercel Hobby** (`https://makers-habilita-api.vercel.app`) conectada ao Cloud Firestore, Firebase Authentication e Supabase Storage de produção, com smoke automático pós-deploy (`Habilita#160`), rollback/retorno ensaiados e monitor `/readyz` ativo.

| Evidência | Link |
|---|---|
| Produção (frontend) | [https://habilita-eb7ca.web.app](https://habilita-eb7ca.web.app) — Firebase Hosting, publicado pelo workflow [`deploy-web.yml`](https://github.com/projeto-habilita/Habilita/actions/runs/46699618947) |
| Produção (API) | [https://makers-habilita-api.vercel.app](https://makers-habilita-api.vercel.app) — Vercel Hobby (`deploy-api.yml`), `/healthz` e `/readyz` em `200 OK` com Firestore real ([Operação](../operacao/index.md)) |
| Smoke pós-deploy (`DO-09`) | Job `smoke-pos-deploy` (`Habilita#160`) verde em [`deploy-api.yml` (`46699618750`)](https://github.com/projeto-habilita/Habilita/actions/runs/46699618750) |
| Monitoramento e backup | Monitor Keyword `/readyz` **Up** no UptimeRobot (`5 min`, alerta por e-mail validado em 01/12/2026); job diário validado em produção ([`46738088804`](https://github.com/projeto-habilita/Habilita/actions/runs/46738088804) → [`46738231621`](https://github.com/projeto-habilita/Habilita/actions/runs/46738231621)); export do Firestore concluído ([`Habilita#97`](https://github.com/projeto-habilita/Habilita/issues/97)) |
| CI | [Workflow `CI` (`projeto-habilita/Habilita`)](https://github.com/projeto-habilita/Habilita/actions/workflows/ci.yml) e [Workflow `docs` (`projeto-habilita/habilita-docs`)](https://github.com/projeto-habilita/habilita-docs/actions/workflows/docs.yml) |
| Testes e cobertura | [Estratégia de testes](../testes/estrategia.md), [Matriz de rastreabilidade](../testes/matriz.md) e [Homologação da PO — CP4](../testes/homologacao-po-cp4.md) |
| Métrica de reuso medida | **2 de 3 exigências (67%)** atendidas sem reenvio; semáforo verde em **5 min 42 s** ([Homologação da PO — CP4, §2](../testes/homologacao-po-cp4.md#2-metrica-de-defensibilidade-reuso)) |
| Lighthouse | *(pendente: Frontend)* |
| Custos | [FinOps](../finops/index.md) e [Registro de gasto](../finops/gasto.md) — US$ 0,00 acumulado |
| Rollback | [Runbook de Operação — Procedimento de Rollback](../operacao/index.md#4-procedimento-de-rollback) (Hosting e Vercel ensaiados) |

## Preparação (antes de cada ensaio e no dia)

1. Acordar e conferir a API publicada e o Supabase verificando `200 OK` em `GET https://makers-habilita-api.vercel.app/healthz` e `GET https://makers-habilita-api.vercel.app/readyz`.
2. Abrir o frontend publicado em [https://habilita-eb7ca.web.app](https://habilita-eb7ca.web.app) e confirmar `API no ar: ok` e o acesso com os logins de demonstração (`@demo.habilita.test`) com datas calculadas a partir de `05/12/2026`.
3. Separar um PDF acima de 4,4 MB (4.400.000 bytes) para a cena do upload recusado.
4. *(Contingência local, se necessário)* Subir `docker compose up -d --build`, rodar `docker compose --profile seed run --rm seed --hoje 2026-12-05` e conferir `curl -sS -f http://127.0.0.1:8000/readyz`.
5. Ter o vídeo de backup gravado. **Nenhum deploy no dia.**

## Roteiro da apresentação (15 min)

Baseado na seção 11 do *Documento único de melhoria do produto* (tutor, 28/10/2026). São cinco blocos em 14 minutos, com 1 minuto de folga.

| # | Bloco | Tempo | Quem fala ou opera |
|---|---|---|---|
| 1 | Abertura: a dor com número real | 2 min | Letícia (PO) |
| 2 | Mercado e o espaço do Habilita | 2 min | Letícia (PO) |
| 3 | Demo ao vivo: J1 a J5 e isolamento | 6 min | Arthur opera, Gustavo narra, Cauã no cronômetro |
| 4 | Engenharia, segurança e custo | 2 min | Samuel (TL) e Pedro Oliveira (DevOps) |
| 5 | Diferenciais, visão e fechamento | 2 min | Letícia (PO) |

### Bloco 1 · Abertura (2 min)

- **Fala:** "Conversamos com `[N]` profissionais da área. Hoje, o controle de documentos de terceirizados é feito em planilha e pastas, e o vencimento costuma ser descoberto só em auditoria, denúncia ou processo."
- **Base real até 29/11:** 1 entrevista real (E03, advogada trabalhista, relato indireto): controle em planilha é "muito comum", vencimento sem ninguém perceber "acontece sempre", e na portaria leva de 3 a 4 dias até o supervisor saber de uma pendência ([Entrevistas](../produto/estrategia/entrevistas.md)).
- **Pendente:** o baseline `[X dias]` para liberar um terceirizado num contrato novo depende da 2ª entrevista (PO-10).
- **Não fazer:** apresentar as personas E1 e E2 como entrevistas.

### Bloco 2 · Mercado (2 min)

- **Fala:** "O mercado existe: a wehandle, líder brasileira, captou R$ 36 milhões em 2025. Mas os líderes vendem para empresas grandes; o ISNetworld cobra US$ 50 mil por ano do contratante. Quem tem de 50 a 500 terceirizados ainda vive de planilha. É para ele que construímos o Habilita."
- **Contraste:** a prestadora usa de graça e reaproveita o que já enviou; a validação é por regra no envio, e não por equipe de analistas.
- **Fontes:** Documento único §1, §9.1 e §9.2.

### Bloco 3 · Demo ao vivo (6 min)

| Cena | O que mostrar | Situação em 29/11 |
|---|---|---|
| **3.1 J1** (1 min) | O gestor cria o contrato 2 e define a matriz (ASO, NR-35 e NR-10) | ✅ API · ❌ tela (FE-05) |
| **3.2 J2 e reuso** (1 min 30 s) | A terceirizada aloca no contrato 2 um trabalhador que já está no contrato 1: só o NR-10 aparece pendente. Envia o NR-10. Tenta um PDF de 6 MB e recebe a recusa com mensagem clara | ✅ API (reuso 2/3, 413) · 🟡 tela (sem alocação e upload) |
| **3.3 J3, a cena da métrica** (1 min) | O analista aprova; o trabalhador fica verde sem nenhum reenvio. Parar o cronômetro | ✅ API (verde em 5 min 42 s) · 🟡 tela (fila pronta, falta validar com a API) |
| **3.4 J4** (1 min) | Rodar o job com um documento do seed que vence amanhã: semáforo amarelo e alerta | ⏳ depende do PR #118 |
| **3.5 J5** (1 min) | O porteiro consulta dois CPFs no celular: um LIBERADO e um BLOQUEADO, sem nenhum dado de documento | ⏳ sem implementação em 29/11 |
| **3.6 Isolamento** (30 s) | O gestor do tenant Beta tenta abrir dado do Alfa e recebe 404 | ✅ API |

- **Fala da cena 3.3:** "Verde em `[Y minutos]`, sem nenhum reenvio de documento válido. Duas de três exigências atendidas por reuso."
- **Semáforo:** sempre com cor, ícone e texto, nunca só cor.
- **Se J4 ou J5 não entrarem até o congelamento:** a cena correspondente sai da demo ao vivo e vira "próximo passo" no Bloco 5, com o registro em [Backlog](../backlog/index.md). As cenas 3.1 a 3.3 e 3.6 continuam, pela tela se as telas estiverem prontas, ou pela API como no CP3.

### Bloco 4 · Engenharia, segurança e custo (2 min)

- Pipeline verde, com testes de isolamento e cobertura (98% no domínio no laudo do CP4).
- Rollback ao vivo, já ensaiado (runbook com data e tempo).
- Custo do ciclo: **US$ 0,00** contra o teto de US$ 50 (Plano Custo Zero).
- **Honestidade conta ponto:** contar o atalho de autenticação encontrado no CP2 e como foi corrigido, e o bug de inicialização do Firebase encontrado na homologação do CP4 ([Habilita#135](https://github.com/projeto-habilita/Habilita/issues/135)).
- LGPD: CPF só como hash e máscara; o ASO é dado de saúde e a portaria nunca o vê.

### Bloco 5 · Fechamento (2 min)

- **Posicionamento:** "Os líderes cobram da prestadora e validam com gente. Nós deixamos a prestadora de graça, validamos por regra no envio e fazemos o documento valer em todo contrato."
- **Modelo de negócio:** SaaS por trabalhador ativo por mês, em faixas; a prestadora não paga. Faixa de preço: `[pendente das entrevistas]`.
- **Próximo passo (visão, não MVP):** a carteira da prestadora, com acesso concedido por consentimento a cada contratante.
- **Pedido:** um piloto com 1 contratante e 2 prestadoras por 4 semanas.

## Rascunho do pitch (CP4)

Versão de trabalho para a S9. Os campos entre colchetes só podem ser preenchidos com dados reais.

| Parte | Conteúdo | Evidência |
|---|---|---|
| **Problema** | Contratantes médios controlam documentos de SST de terceirizados em planilha e pastas; o vencimento passa despercebido e só aparece em auditoria, denúncia ou processo | E03 (1 entrevista real, relato indireto). Baseline `[X dias]` pendente (PO-10) |
| **Solução** | Semáforo de conformidade por trabalhador e contrato, alertas de vencimento e consulta na portaria | Jornadas J1 a J3 homologadas; J4 e J5 conforme o [Backlog](../backlog/index.md) |
| **Evidência das entrevistas** | HP1 a HP3 parcialmente validadas; **HP5 parcialmente refutada**: na E03, quem decide a compra é o financeiro, com influência do jurídico e da segurança do trabalho, e não só a gestão de SST | [Síntese das hipóteses](../produto/estrategia/entrevistas.md) |
| **Demo** | Reuso entre dois contratos, semáforo e isolamento | Bloco 3 |
| **Monetização** | Por trabalhador ativo por mês, em faixas; prestadora grátis | Faixa `[pendente]` |
| **Defensibilidade** | O documento vale em todo contrato do cliente: **2 de 3 exigências (67%) atendidas sem reenvio** e verde em **5 min 42 s** na homologação local | [Homologação da PO — CP4](../testes/homologacao-po-cp4.md) |
| **Custo** | US$ 0,00 no ciclo, contra teto de US$ 50 | [Registro de gasto](../finops/gasto.md) |

## O que não dizer nem mostrar

- Números de marketing de concorrentes ("até 60%", "95% menos tempo").
- Personas sintéticas como se fossem entrevistas.
- Qualquer dado de documento na tela da portaria.
- OCR, IA ou compartilhamento entre contratantes como funcionalidade pronta.
- Que o Habilita libera ou bloqueia sozinho: ele apoia a decisão; o analista aprova e o porteiro registra.
- Deploy no dia da apresentação.

## Roteiro do gate do CP3 (15/11) — histórico

No CP3 a demonstração rodou localmente, pela API, como combinado com o tutor (exceção D5 da [ADR 0011](../arquitetura/adr/0011-divergencias-caderno.md)): preparação com `docker compose up` e seed, autenticação com um usuário de cada papel, execução das jornadas pelas rotas da API (incluindo o upload acima de 5 MB recusado com 413) e isolamento entre tenants com 404.

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 14/10/2026 | @osamuelleite | Versão inicial, conciliação PO + Tech Lead. Roteiro e cena do Demo Day, com tabela de evidências a preencher. |
| 1.1 | 02/11/2026 | @Lelafeta | Inclusão da seção Roteiro da demo com passos numerados das jornadas J1 a J3, portaria e caso de erro de upload acima de 5 MB. |
| 1.2 | 15/11/2026 | @Lelafeta | Inclusão do roteiro do gate do CP3 pela API, com passo 0 de preparação e aquecimento do Render. |
| 1.3 | 16/11/2026 | @Lelafeta | Feedback do Checkpoint 3: papéis alinhados à ADR 0002 (`admin_contratante` e `analista_sst`), Render retirado do passo 0 e passo de preview do frontend. |
| 1.4 | 15/11/2026 | @pedrolmelo | Preenchimento dos links verificáveis no Checkpoint 3 (CI, testes, custos US$ 0,00 e runbook de rollback) e nota sobre a demonstração local (ADR 0011, D5) e o débito técnico da API pública. |
| 1.5 | 29/11/2026 | @Lelafeta | Checkpoint 4: roteiro do Demo Day em 5 blocos (15 min), situação de cada cena em 29/11, preparação com seed datado e contorno da Habilita#135, link do preview, métrica de reuso medida (2/3, 5 min 42 s) e rascunho do pitch. Roteiro do CP3 mantido como histórico. |
| 1.6 | 01/12/2026 | @pedrolmelo | Atualização para produção publicada: API na Vercel (`https://makers-habilita-api.vercel.app`), `/readyz` público conferido, smoke pós-deploy (`Habilita#160`), monitoramento UptimeRobot, job diário, export do Firestore (`Habilita#97`) e preparação da demo na nuvem. |
