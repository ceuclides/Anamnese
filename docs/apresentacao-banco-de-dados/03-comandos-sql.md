# Capitulo 3 - Comandos e recursos SQL

## DDL

### CREATE DATABASE

`CREATE DATABASE ClinicaEscolaAnamnese` aparece protegido por verificacao em `database/scripts/001_create_database.sql:6-10`.

```sql
IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = N'ClinicaEscolaAnamnese')
BEGIN
    CREATE DATABASE ClinicaEscolaAnamnese;
END;
```

### CREATE TABLE e ALTERacoes estruturais

O script cria 11 tabelas em `database/scripts/002_create_tables.sql:9-278`. As execucoes usam `IF OBJECT_ID(...) IS NULL`, oferecendo inicializacao idempotente parcial. O projeto nao possui um conjunto de migrations numeradas para alteracoes posteriores; os scripts atuais criam estruturas somente se ausentes.

### CREATE INDEX

Seis indices SQL Server sao criados em `database/scripts/003_create_indexes_views.sql:8-32`: fichas por paciente/tipo/versao, opcoes, anexos, marcacoes, medidas e evolucoes.

### CREATE VIEW

A view `dbo.vw_fichas_resumo` e criada com `CREATE OR ALTER VIEW` em `database/scripts/003_create_indexes_views.sql:35-54`, combinando fichas, pacientes, alunos e TCLE.

O SQLite possui view equivalente em `database/schema.sql:316-339` e triggers de atualizacao em `database/schema.sql:292-314`.

## DML

`MERGE` atualiza ou cria aluno/paciente em `server/src/fichas-mssql.ts:54-113`. `INSERT`, `UPDATE` e `DELETE` aparecem no gravacao de detalhes em `server/src/fichas-mssql.ts:115-220` e em criacao/atualizacao em `server/src/fichas-mssql.ts:230-320`.

Exemplo real:

```sql
MERGE dbo.pacientes AS target
USING (SELECT @cpf AS cpf) AS source
ON (target.cpf = source.cpf)
WHEN MATCHED THEN UPDATE SET nome = @nome, atualizado_em = SYSUTCDATETIME()
WHEN NOT MATCHED THEN INSERT (cpf, nome) VALUES (@cpf, @nome);
```

`INSERT ... OUTPUT INSERTED.*` foi usado para retornar a identidade e estado da ficha em `server/src/fichas-mssql.ts:252-260` e `server/src/fichas-mssql.ts:302-313`.

O `DELETE` em `gravarDetalhesSql` remove filhos antes de reinseri-los para manter idempotencia da atualizacao em `server/src/fichas-mssql.ts:115-126`.

## DQL

O projeto usa `SELECT`, `WHERE`, `ORDER BY`, `ISNULL`, `TOP 1`, `MAX`, `OUTPUT`, `JOIN` e `LEFT JOIN`.

- `SELECT TOP 1` busca a ultima versao em `server/src/fichas-mssql.ts:470-477`.
- Listagem filtrada usa WHERE dinamico em `server/src/fichas-mssql.ts:486-501`.
- Recuperacao de ficha usa INNER JOIN em `server/src/fichas-mssql.ts:334-342`.
- View usa LEFT JOIN para TCLE em `database/scripts/003_create_indexes_views.sql:35-54`.

Recursos nao encontrados: `DISTINCT`, `GROUP BY`, `HAVING`, `OFFSET/FETCH`, `UNION`, subqueries correlacionadas, CTE, funcoes de janela, `ROW_NUMBER`, `RANK`, procedures, functions, triggers T-SQL e TRY/CATCH T-SQL.
