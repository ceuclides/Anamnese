# 05. Back-end

## Runtime e organização

O servidor é TypeScript executado diretamente pelo Node.js, usa `node:http` e roteamento implementado manualmente. Não há Express, Fastify ou framework de API. O script `pnpm api` executa `server/src/index.ts`; em desenvolvimento o plugin Vite inicia o mesmo ponto de entrada como subprocesso.

| Arquivo | Responsabilidade |
| --- | --- |
| `server/src/index.ts` | Inicialização do banco, CORS, leitura JSON limitada, rotas, respostas e encerramento |
| `server/src/config.ts` | Variáveis de ambiente e valores padrão |
| `server/src/validacao.ts` | Validação do payload e regras de conclusão |
| `server/src/erros.ts` | Erro HTTP tipado com status/detalhes |
| `server/src/fichas.ts` | Persistência SQLite |
| `server/src/fichas-mssql.ts` | Persistência SQL Server |
| `server/src/db.ts`, `db-mssql.ts` | Abertura/transações SQLite e pool/inicialização SQL Server |

Referências: `package.json:10-16`, `server/src/index.ts:1-157`, `server/src/config.ts:1-64`.

## Endpoints implementados

Prefixo `/api` é aceito e removido pelo roteador; o Vite também encaminha esse prefixo em desenvolvimento (`server/src/index.ts:79-85`, `vite.config.ts:54-58`).

| Método | Caminho | Comportamento |
| --- | --- | --- |
| `GET` | `/api/health` | Estado do processo e persistência ativa |
| `GET` | `/api/fichas?cpf=&tipo=` | Lista fichas com filtros opcionais |
| `POST` | `/api/fichas` | Valida e cria versão |
| `GET` | `/api/fichas/ultima?cpf=&tipo=` | Busca última versão, tipo obrigatório |
| `GET` | `/api/fichas/:id` | Carrega documento por ID |
| `PUT` | `/api/fichas/:id` | Atualiza rascunho; não permite alterar tipo nem ficha concluída |
| `OPTIONS` | qualquer rota | Resposta de preflight |

Evidência: `server/src/index.ts:88-134`. O cliente front-end usa especificamente `health`, `ultima`, `POST` e `PUT` (`src/services/api.ts:1-74`); listagem e leitura por ID não são chamadas por esse cliente nos fluxos observados.

## Validação, negócio e erros

O servidor limita o corpo JSON por `API_BODY_LIMIT` (padrão 30 MiB), rejeita JSON inválido, valida tipo/status/campos/listas e exige queixa, aceite do TCLE e assinatura para concluir (`server/src/index.ts:61-77`, `server/src/validacao.ts:13-53`). Salvamentos envolvem cabeçalho e tabelas filhas; as implementações usam transações no SQLite e SQL Server (`server/src/db.ts:45-55`, `server/src/fichas-mssql.ts:230-349`).

Erros esperados são transformados em respostas JSON com status e detalhes; erros inesperados são registrados com `console.error` e recebem HTTP 500 sem expor stack ao cliente (`server/src/index.ts:136-144`). O processo fecha servidor, pool SQL e banco SQLite ao receber SIGINT/SIGTERM.

Não foram encontrados middlewares de framework, autenticação, autorização, sessão ou controle de acesso por usuário. A aplicação tem dados de aluno/paciente predefinidos no cliente (`shared/constants/common.ts`), mas isso não constitui identidade autenticada.
