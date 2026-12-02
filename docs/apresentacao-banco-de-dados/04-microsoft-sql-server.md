# Capitulo 4 - Microsoft SQL Server

## Confirmacao

O projeto efetivamente contem implementacao SQL Server, nao apenas SQL pretendido. Os scripts em `database/scripts/` usam sintaxe T-SQL, o Docker Compose usa SQL Server 2022 e o backend usa a biblioteca `mssql`.

Existe uma base SQLite paralela. Ela deve ser entendida como fallback/operacao local, nao como substituto do SQL Server quando o banco principal esta ativo.

## Recursos T-SQL encontrados

| Recurso | Evidencia |
|---|---|
| `CREATE DATABASE` e `USE` | `database/scripts/001_create_database.sql:6-10` |
| `IDENTITY(1,1)` | `database/scripts/002_create_tables.sql:15-278` |
| `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `DEFAULT` | Script de tabelas |
| `SYSUTCDATETIME()` | Defaults e atualizacoes |
| `MERGE` | `server/src/fichas-mssql.ts:54-113` |
| `INSERTED.*` / `OUTPUT` | Criacao e atualizacao |
| `CREATE OR ALTER VIEW` | `database/scripts/003_create_indexes_views.sql:35-54` |
| `ISNULL`, `CASE WHEN` | View de resumo |
| `TOP 1` | Ultima versao |
| `INFORMATION_SCHEMA.TABLES` | Verificacao em `database/scripts/executar-migracoes.mjs:49-55` |
| `sys.databases`, `sys.indexes` | Scripts de inicializacao e indices |
| `OBJECT_ID` | Criacao condicional de tabelas |

## Tipos de dados

- `INT` para IDs e versoes.
- `NVARCHAR(n)` para textos curtos e datas historicas.
- `NVARCHAR(MAX)` para textos grandes.
- `TINYINT` para flags 0/1.
- `DATETIME2` para timestamps de auditoria.
- `FLOAT` para medidas e coordenadas.
- `VARBINARY(MAX)` para assinaturas e anexos.

Exemplos em `database/scripts/002_create_tables.sql:15-45`, `database/scripts/002_create_tables.sql:68-90`, `database/scripts/002_create_tables.sql:206-278`.

## Indices

Os indices sao NONCLUSTERED por definicao no script, pois nao usam `CLUSTERED`. O PRIMARY KEY gera indexador clustered por padrao em SQL Server, salvo configuracao nao definida.

Indices explicitamente encontrados:

- `IX_fichas_paciente_tipo`;
- `IX_ficha_opcoes_ficha`;
- `IX_ficha_anexos_ficha`;
- `IX_mapa_marcacoes_ficha`;
- `IX_medidas_ficha`;
- `IX_evolucoes_ficha`.

Evidencia: `database/scripts/003_create_indexes_views.sql:8-32`.

## Recursos nao encontrados

Nao foram identificados no SQL Server: stored procedures, functions, triggers, schemas customizados adicionais, TRY/CATCH, transacoes T-SQL explicitamente escritas em SQL, temp tables, table variables, CTEs, window functions, cursor, particionamento ou jobs.

As transacoes existem na API via objeto `sql.Transaction`, nao como blocos `BEGIN TRANSACTION` no script T-SQL.

## SQL padrao x T-SQL

O uso de `CREATE OR ALTER VIEW`, `IDENTITY`, `TOP 1`, `SYSUTCDATETIME`, `MERGE`, `OUTPUT`, `N'...'`, `OBJECT_ID`, `ISNULL` e `VARBINARY(MAX)` depende de dialeto Microsoft. `SELECT`, `JOIN`, `WHERE`, `CHECK`, `UNIQUE`, `INSERT`, `UPDATE` e `DELETE` pertencem ao conjunto relacional mais amplo.
