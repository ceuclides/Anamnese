# Capitulo 6 - Seguranca e integridade dos dados

## Integridade relacional

O SQL Server utiliza:

- primary keys em todas as tabelas;
- foreign keys entre fichas/pessoas e tabelas dependentes;
- cascade em filhos;
- unique de CPF, email e versoes;
- check constraints de tipos, status e ranges.

Exemplos em `database/scripts/002_create_tables.sql:15-63`, `database/scripts/002_create_tables.sql:206-278`.

No SQLite, `PRAGMA foreign_keys = ON` e ativado em `server/src/db.ts:14-17` e `database/schema.sql:17-18`.

## Consultas parametrizadas

No SQL Server, valores sao ligados por `req.input(...)`, por exemplo em `server/src/fichas-mssql.ts:54-62` e `server/src/fichas-mssql.ts:234-243`. Isso reduz o risco de SQL injection. Uma atencao: existem interpolacoes controladas para nomes de tabelas/colunas vindas de constantes internas em `server/src/fichas-mssql.ts:115-126`.

No SQLite, prepared statements com placeholders `?` sao usados em `server/src/fichas.ts:65-97` e nas listagens em `server/src/fichas.ts:228-356`.

## Credenciais

Nao existe arquivo `.env` no repositorio. `server/src/config.ts:33-50` usa variaveis `DB_SERVER`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_ENCRYPT` e `DB_TRUST_SERVER_CERTIFICATE`, com fallback apenas em localhost/sa.

O Docker Compose aceita `DB_PASSWORD` e define um valor padrao no compose em `docker-compose.yml:8`. O valor nao deve ser considerado uma credencial segura para ambientes compartilhados.

`database/scripts/executar-migracoes.mjs:7-18` contem configuracao de script com usuario SA e credencial direta. Esta pratica deve ser considerada um problema de seguranca, mesmo que o valor seja local. Ele nao sera reproduzido nesta documentacao.

O `.gitignore` ignora `.env*`, mas isso nao protege um segredo que ja tenha sido versionado em outro arquivo.

## Controle de acesso

Nao foram encontrados usuarios SQL separados por perfil, roles, grants, permissoes de aplicacao ou segregacao dev/homol/prod. O padrao atual usa `sa` em scripts/configuracoes; nao foi confirmado se o banco de producao usa outra identidade.

Nao foi identificado middleware de autenticacao de usuario nas rotas da API.

## Protecao de dados

- anexos e assinatura PNG podem ser armazenados como binarios no banco.
- dados de pacientes sao enviados pela API.
- nao foi encontrada criptografia aplicacional de colunas sensiveis.
- SSL/TLS da conexao depende de `DB_ENCRYPT`; o trust certificate depende de `DB_TRUST_SERVER_CERTIFICATE`.
- o Docker nao expõe a porta publicamente fora do host por configuracao do compose, mas isso nao substitui controle de rede.

## Tratamento de falhas

O backend transacional faz rollback em SQL Server em `server/src/fichas-mssql.ts:260-266` e `server/src/fichas-mssql.ts:318-325`. No SQLite, `emTransacao` faz rollback em `server/src/db.ts:44-53`. Erros de API sao convertidos para status HTTP em `server/src/index.ts:146-151`.
