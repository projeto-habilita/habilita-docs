# ADR 0013 — Host da API na Vercel Hobby e limite de upload de 4,4 MB

| Campo | Valor |
|---|---|
| Status | **Aceito** em 30/11/2026 pelo Tech Lead (habilita-docs#67) e **aceito pelo tutor** em 01/12/2026 para o ciclo acadêmico, mantido o Plano Custo Zero ([HB-01](https://github.com/projeto-habilita/habilita-docs/issues/76)) |
| Data | 30/11/2026 |
| Decisores | Tech Lead (aprovou a Vercel Hobby e o limite de 4.400.000 bytes em 30/11/2026) |
| Consultados | DevOps e Backend |
| Relacionados | [ADR 0003](0003-ci-cd.md), [ADR 0006](0006-armazenamento-de-documentos.md), [ADR 0010](0010-plano-custo-zero.md), [ADR 0011](0011-divergencias-caderno.md), [Operação](../../operacao/index.md), tarefa `TL-12` |

> Esta ADR **substitui parcialmente** a [ADR 0010](0010-plano-custo-zero.md) e a [ADR 0003](0003-ci-cd.md) no **host da API** (antes, Render), e a [ADR 0006](0006-armazenamento-de-documentos.md) no **limite de upload**. O restante dessas decisões continua valendo.

## 1. Contexto

A ADR 0010 previa a API no Render. No Checkpoint 3, o Render e o Hugging Face Spaces exigiram cartão de crédito ou plano pago, o que a regra de ouro nº 1 proíbe. A API ficou sem host e a demonstração rodou localmente (ADR 0011, D4 e D5). A tarefa `TL-12` pede a escolha de um host sem cartão, registrada em ADR.

A Vercel limita o corpo de uma requisição a uma função a **4,5 MB** ([Vercel Functions Limits](https://vercel.com/docs/functions/limitations)). O upload do Habilita passa pela API em `multipart/form-data` e aceitava arquivos de até 5.000.000 bytes, que ultrapassam esse teto.

## 2. Opções consideradas

### 2.1 Host

1. **Render** (ADR 0010): exigiu cartão. Descartado.
2. **Hugging Face Spaces (Docker):** exigiu cartão ou plano pago. Descartado.
3. **Só demonstração local:** não custa nada, mas deixa o projeto sem URL pública da API.
4. **Vercel Hobby:** plano gratuito; segundo a equipe, ativado sem cartão. *Escolhida.*

### 2.2 Limite de upload na Vercel

1. **Reduzir o limite para 4.400.000 bytes:** mantém a validação pela API antes de gravar e deixa margem para o envelope `multipart`. *Escolhida.*
2. **Enviar o arquivo direto ao Supabase por URL assinada:** mantém os 5 MB, mas muda o fluxo da ADR 0006 e a validação antes de gravar.
3. **Procurar outro host sem esse teto:** adia a publicação da API.

## 3. Decisão

1. **Host da API:** Vercel, plano **Hobby**, como função Python. O ponto de entrada é `apps/api/app.py`, que reexporta a aplicação FastAPI. Em produção **não** se usa a imagem do `Dockerfile` (muda a ADR 0003, seção 3.2); o `Dockerfile` continua valendo para o ambiente local e o CI.
2. **Deploy:** GitHub Actions com a Vercel CLI em versão fixa (`pull`, `build`, `deploy --prebuilt`). O deploy automático só roda depois do CI verde de um **push na `main` do próprio repositório**.
3. **Configuração:** o deploy falha se `APP_ENV` não for `prod`. `APP_ENV` é cadastrada como variável comum, porque um valor secreto não pode ser lido de volta. Os segredos da API ficam nas variáveis do projeto na Vercel; o token de deploy fica nos secrets do GitHub.
4. **Região:** nos Estados Unidos (ADR 0011, I8). O padrão da Vercel é `iad1`; o DevOps confirma no painel e registra.
5. **Limite de upload:** **4.400.000 bytes**. 4.399.999 e 4.400.000 bytes → 201; 4.400.001 bytes → 413. Vale para a API, o contrato OpenAPI e o `file_size_limit` do bucket. A tela recusa o arquivo grande **antes** do envio. A divergência em relação ao Caderno é registrada na ADR 0011.

## 4. Consequências

### Positivas

- A API ganha URL pública sem custo e sem cartão.
- A validação de tamanho e de tipo continua na API, antes de gravar.

### Negativas

- Um PDF entre 4.400.001 e 5.000.000 bytes, aceito pelo Caderno, passa a ser recusado.
- A resposta 413 em Problem Details só é garantida para o que chega à API. Acima do teto de 4,5 MB, quem responde é a Vercel, em outro formato; por isso a checagem na tela é necessária.
- O limite de consultas da portaria fica na memória de cada instância. Com várias instâncias, o teto por usuário **não é garantido**.
- Os logs de execução ficam disponíveis por **1 hora** no Hobby ([plano Hobby](https://vercel.com/docs/plans/hobby)). A investigação de uma falha precisa ser feita logo.
- O rollback no Hobby volta **apenas ao deploy de produção imediatamente anterior** ([rollback](https://vercel.com/docs/deployments/rollback-production-deployment)).
- A Vercel passa a tratar dados em nome do projeto, nos EUA. Vale a análise de transferência internacional da ADR 0003, seção 3.1; o MVP usa só dados fictícios.

## 5. Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Os termos restringem o Hobby a **uso pessoal ou não comercial** ([Terms of Service](https://vercel.com/legal/terms), seção 4) | O Tech Lead confirmou as definições do plano Hobby em 30/11/2026: MVP acadêmico, com dados fictícios. Uso comercial exige plano pago ou outro host, em nova ADR |
| O deploy usa uma cópia sem `.git` para contornar o bloqueio por autor de commit do Hobby (descrito no PR do deploy): a equipe publica em um plano pensado para uso pessoal | Incluído na confirmação de 30/11/2026; se o provedor bloquear esse uso, escolher outro host em nova ADR |
| Estourar a cota gratuita: em geral é preciso esperar 30 dias para voltar a usar o recurso ([plano Hobby](https://vercel.com/docs/plans/hobby)) | Sem teste de carga em produção além da ADR 0012; a demonstração local (`docker compose up`) é o plano B do Demo Day |
| API publicada em modo local, com chaves de demonstração | Trava de `APP_ENV=prod` no deploy; testar `/readyz` depois de publicar |
| Token da Vercel exposto no CI | Deploy automático restrito a push na `main` do próprio repositório; revogar e trocar o token em caso de suspeita |

## 6. Validação da decisão

- [ ] Evidência do plano Hobby sem cartão no [Registro de gasto](../../finops/gasto.md).
- [ ] `/healthz` e `/readyz` respondem 200 na URL pública.
- [ ] Rota protegida sem token responde 401; CORS aceita só os domínios do Hosting.
- [ ] BVA de tamanho: 4.399.999 e 4.400.000 bytes → 201; 4.400.001 bytes → 413, testado também **na URL publicada**.
- [ ] A tela recusa arquivo acima de 4.400.000 bytes antes do envio.
- [ ] Job diário executa com sucesso contra a URL pública.
- [ ] Região confirmada no painel.
- [ ] Rollback ensaiado e descrito no runbook.
- [x] Plano Hobby e limite de 4,4 MB confirmados pelo Tech Lead (30/11/2026).
- [x] Host Vercel Hobby e limite de 4.400.000 bytes aceitos pelo tutor (01/12/2026, HB-01), com a condição de anexar à homologação o upload no limite (201) e com um byte a mais (413), e de tela e API informarem o mesmo limite.

## Histórico de versões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 1.0 | 30/11/2026 | @osamuelleite | Versão inicial (`TL-12`): host da API na Vercel Hobby e limite de upload de 4.400.000 bytes. |
| 1.1 | 30/11/2026 | @osamuelleite | Aceita pelo Tech Lead, com as definições do plano Hobby confirmadas. |
| 1.2 | 01/12/2026 | @Lelafeta | Aceite do tutor (HB-01): host na Vercel Hobby e limite de 4.400.000 bytes para o ciclo acadêmico. |
