# Evidências de frontend do Checkpoint 4

Este registro reúne ensaios locais produzidos para o frontend do Checkpoint 4 e suas entregas subsequentes. Os resultados históricos da [matriz de rastreabilidade](../matriz.md) continuam vinculados ao SHA original.

## FE-05 · Estados das jornadas J1–J3

No Chrome, com FastAPI, Firebase Auth e Firestore locais, as requisições foram retidas no navegador para exibir o carregamento e depois liberadas. O estado vazio veio de respostas HTTP 200 sem itens. O erro veio de uma interrupção de rede controlada. As três consultas voltaram ao estado vazio após a restauração da conexão.

| Tela principal | Carregando | Vazio | Erro |
|---|---|---|---|
| J1 — Contratos | [Captura](frontend-cp4/j1-carregando.png) | [Captura](frontend-cp4/j1-vazio.png) | [Captura](frontend-cp4/j1-erro.png) |
| J2 — Trabalhadores | [Captura](frontend-cp4/j2-carregando.png) | [Captura](frontend-cp4/j2-vazio.png) | [Captura](frontend-cp4/j2-erro.png) |
| J3 — Fila de aprovação | [Captura](frontend-cp4/j3-carregando.png) | [Captura](frontend-cp4/j3-vazio.png) | [Captura](frontend-cp4/j3-erro.png) |

O ensaio ponta a ponta da issue registrou criação de contrato e gravação da matriz na J1, cadastro, vínculo e upload na J2, e aprovação e rejeição na J3. A listagem J2 iniciou no #131 e foi completada pelo #154. A J3 entrou no #132, e a J1 foi integrada pelo #167. As suítes `j1.test.mjs`, `j2.test.mjs` e `api.test.mjs` cobrem comportamentos de listagem, operação e falha. A #65 está concluída. A #69 e o aceite da cobertura das capturas pela QA seguem pendentes. [Issue #70 e ensaio](https://github.com/projeto-habilita/Habilita/issues/70#issuecomment-7381284110) · [J2 #131](https://github.com/projeto-habilita/Habilita/pull/131) · [J2 #154](https://github.com/projeto-habilita/Habilita/pull/154) · [J3 #132](https://github.com/projeto-habilita/Habilita/pull/132) · [J1 #167](https://github.com/projeto-habilita/Habilita/pull/167)

## FE-08 · Lighthouse nas telas principais

Medição local de **acessibilidade**, com Lighthouse 13.7.0, Chrome desktop e snapshots do DOM das telas autenticadas com contas de demonstração. A base corresponde ao código após o #167, no SHA `166c4e6`. A segunda medição corresponde à atualização visual do #170. A medição automatizada foi desktop. A navegação móvel foi conferida manualmente com teclado, Escape e retorno de foco.

| Tela | Base após #167 | Atualização visual #170 |
|---|---:|---:|
| Login | 100 | 100 |
| J1 — Lista de contratos | 100 | 100 |
| J1 — Cadastro de contrato | 100 | 100 |
| J1 — Detalhe e matriz | 100 | 100 |
| J2 — Lista de trabalhadores | 100 | 100 |
| J2 — Detalhe e envio de documento | 100 | 100 |
| J3 — Fila de aprovação | 100 | 100 |

A lista da J2 foi medida com o diálogo de cadastro fechado. Os sete snapshots ultrapassaram 90 em acessibilidade. Este registro não atribui pontuação a desempenho ou a telas fora da amostra. A #73 depende da #70 e da revisão deste relatório. [Issue #73](https://github.com/projeto-habilita/Habilita/issues/73) · [PR #170](https://github.com/projeto-habilita/Habilita/pull/170) · [CI do #170](https://github.com/projeto-habilita/Habilita/actions/runs/47156460481/job/144434414910)

## FE-06, FE-11 e FE-12

- **FE-06 (#71).** O ensaio local registrou fila, abertura do PDF pelo link temporário, aprovação, rejeição e fila vazia. A consulta calculada passou de vermelho a verde, inclusive após recarga e novo login. O campo materializado da alocação permaneceu vermelho na rodada registrada e segue sujeito a triagem do backend. A #71 depende da #70. [Ensaio](https://github.com/projeto-habilita/Habilita/issues/71#issuecomment-7381284936) · [PR #132](https://github.com/projeto-habilita/Habilita/pull/132) · [CI do #132](https://github.com/projeto-habilita/Habilita/actions/runs/46313486894/job/141505671705)
- **FE-11 (#76).** A captura de fixture mostra os três indicadores com cor, ícone e texto: verde regular, amarelo atenção e vermelho pendências. A fixture demonstra a apresentação na interface. A #76 depende da #69. [Captura](https://github.com/projeto-habilita/Habilita/blob/0bf6b7d2218ef30f5d024d56b6e4e8a2b01613d3/apps/web/tests/evidencias/fe-11-semaforo-fixture.png) · [PR #133](https://github.com/projeto-habilita/Habilita/pull/133) · [CI do #133](https://github.com/projeto-habilita/Habilita/actions/runs/46313806005/job/141506869853)
- **FE-12 (#77).** A validação com quatro usuários do Firebase Auth Emulator registrou a visibilidade de J1–J3 e as respostas HTTP 403 e 404 de autorização e escopo. A suíte `permissoes.test.mjs` cobre os quatro perfis e claims inválidas. A #77 depende da #70. [Ensaio](https://github.com/projeto-habilita/Habilita/issues/77#issuecomment-7381286066) · [PR #134](https://github.com/projeto-habilita/Habilita/pull/134) · [CI do #134](https://github.com/projeto-habilita/Habilita/actions/runs/46313822255/job/141506943244)
