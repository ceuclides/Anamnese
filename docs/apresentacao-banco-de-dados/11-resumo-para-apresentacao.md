# Capitulo 11 - Resumo executivo para apresentacao

## Slides em formato oral

### 1. Banco utilizado

O projeto usa Microsoft SQL Server 2022 como banco principal, com banco chamado `ClinicaEscolaAnamnese`. Ha um fallback funcional em SQLite e a interface pode usar armazenamento local caso a API nao esteja disponivel.

### 2. Organizacao dos dados

Existem 11 tabelas: pessoas, cabecalho da ficha, detalhes facial e corporal, opcoes, anexos, marcacoes, medidas, evolucoes e TCLE. O modelo separa cabecalho compartilhado dos tipos de ficha e normaliza dados filhos.

### 3. Relacionamentos

Pacientes e alunos possuem diversas fichas. Cada ficha pode ter uma extensao facial ou corporal, uma estrutura 1:1. Opcoes, anexos, marcacoes, medidas e evolucoes sao filhos 1:N. TCLE e 1:1.

### 4. SQL utilizado

Foram encontrados DDL, constraints, identidade, MERGE, INSERT/UPDATE/DELETE, joins, TOP, view, indexes e transacoes. O SQL Server usa recursos T-SQL como `SYSUTCDATETIME`, `OUTPUT`, `MERGE`, `CREATE OR ALTER VIEW` e `ISNULL`.

### 5. Integracao

React chama uma API Node.js. A API usa pacote `mssql`, cria pool e converte registros em objetos TypeScript. Cada criacao/atualizacao usa transacao. A consulta passa por validacao e requests parametrizados.

### 6. Recursos SQL Server

O projeto contem Docker Compose SQL Server 2022, scripts numerados de banco/tabelas/indexes/dados iniciais, view consolidada e 11 tabelas. Stored procedures, functions e triggers T-SQL nao foram encontrados.

### 7. Destaques

- implementacao real da camada SQL Server;
- fallback SQLite efetivo;
- integridade relacional e constraints;
- versionamento de ficha por paciente/tipo;
- transacoes e rollback;
- acesso parametrizado;
- view para listagem.

### 8. Melhorias

Prioridades: remover credencial hardcoded, trocar SA por conta dedicada, criar migrations de alteracao, documentar ambientes, separar ou limitar anexos binarios e adicionar paginacao. Precisam de infraestrutura real para avaliar backup, HA, auditoria e custo.
