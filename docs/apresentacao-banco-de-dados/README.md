# Apresentacao tecnica de banco de dados

Esta documentacao apresenta os resultados de uma analise estatica do repositorio `ceuclides/Anamnese`. Ela cobre a persistencia implementada, os scripts de banco, a integracao da API e os recursos SQL encontrados.

## Visao geral

- **SGBD principal implementado:** Microsoft SQL Server 2022, conforme `docker-compose.yml` e scripts T-SQL.
- **Banco:** `ClinicaEscolaAnamnese`.
- **Driver Node.js:** pacote `mssql`/`tedious`, configurado pela biblioteca `mssql` em `server/src/db-mssql.ts`.
- **Contingencia efetivamente implementada:** SQLite 3, via modulo nativo `node:sqlite`.
- **Arquitetura:** React -> API HTTP Node.js -> camada de acesso a dados -> SQL Server ou SQLite.
- **Persistencia principal:** o backend tenta SQL Server quando `DB_TYPE=mssql` (valor padrao) e recorre ao SQLite se a conexao falhar.
- **Estrutura:** 11 tabelas SQL Server, com cabecalho compartilhado de fichas, detalhes facial/corporal e tabelas filhas.

## Tecnologias identificadas

| Tecnologia | Evidencia |
|---|---|
| Microsoft SQL Server 2022 | Imagem Docker oficial e scripts T-SQL |
| Node.js 22+ | `package.json`, executavel em `.ts` |
| pacote `mssql` | `package.json:19-20` e `server/src/db-mssql.ts:1-15` |
| React 19 | Interface e chamadas REST |
| SQLite 3 | `database/schema.sql:1-5` e `server/src/db.ts:1-15` |
| Docker Compose | `docker-compose.yml:1-21` |

## Principais recursos SQL encontrados

- DDL com `CREATE DATABASE`, `CREATE TABLE`, `CREATE INDEX`, `CREATE OR ALTER VIEW`.
- Chaves primarias, estrangeiras, unique, check e defaults.
- `IDENTITY`, `SYSUTCDATETIME`, tipos T-SQL `INT`, `NVARCHAR`, `TINYINT`, `DATETIME2`, `FLOAT`, `VARBINARY(MAX)` e `NVARCHAR(MAX)`.
- DML com `MERGE`, `INSERT`, `UPDATE`, `DELETE`, `SELECT`, `OUTPUT`.
- Relacionamentos por `JOIN` e transacoes de criacao/atualizacao.
- Consultas parametrizadas com `req.input()`.
- View `dbo.vw_fichas_resumo`.
- Fallback SQLite com `CREATE TABLE`, indexes, view e dois triggers.
- Controles transacionais no Node: `BEGIN IMMEDIATE/COMMIT/ROLLBACK` no SQLite e `Transaction.begin/commit/rollback` no SQL Server.

## Indice dos documentos

1. [01 - Visao geral da arquitetura](01-visao-geral-arquitetura.md)
2. [02 - Modelagem de dados](02-modelagem-de-dados.md)
3. [03 - Comandos SQL](03-comandos-sql.md)
4. [04 - Microsoft SQL Server](04-microsoft-sql-server.md)
5. [05 - Consultas e logica de negocio](05-consultas-e-logica-de-negocio.md)
6. [06 - Seguranca e integridade](06-seguranca-e-integridade.md)
7. [07 - Performance e otimizacao](07-performance-e-otimizacao.md)
8. [08 - Integracao aplicacao-banco](08-integracao-aplicacao-banco.md)
9. [09 - Boas praticas e melhorias](09-boas-praticas-e-melhorias.md)
10. [10 - Glossario tecnico](10-glossario-tecnico.md)
11. [11 - Resumo para apresentacao](11-resumo-para-apresentacao.md)

## Conclusoes da investigacao

O SQL Server e a plataforma principal. A implementacao contem inicializacao automatica dos scripts, pool de conexoes, view consolidada, transacoes e queries parametrizadas. O SQLite nao e apenas um modelo isolado: possui schema proprio e uma implementacao completa de CRUD e fallback no backend.

Nao foi executado SQL nem alterado banco/dados durante esta analise. Tambem nao havia arquivo `.env` no repositorio no momento da investigacao. O estado de uma instancia real ainda nao pode ser confirmado apenas pela estatica; existe, porem, um relato de testes em `docs/TESTES.md:1-30` afirmando acesso ao SQL Server 2022 e persistencia real.
