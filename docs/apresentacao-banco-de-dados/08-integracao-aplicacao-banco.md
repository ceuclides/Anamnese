# Capitulo 8 - Integracao entre aplicacao e banco

## Inicializacao

Na inicializacao da API, o backend:

1. escolhe SQL Server ou SQLite pela configuracao;
2. cria/verifica o banco SQL Server e executa scripts DDL;
3. abre o pool de conexoes;
4. recorre ao SQLite em caso de falha.

Evidencia: `server/src/index.ts:28-40` e `server/src/db-mssql.ts:25-62`.

## Conexao SQL Server

`ConnectionPool(config.mssql)` recebe server, porta, usuario, senha, banco e opcoes em `server/src/db-mssql.ts:10-15` e `server/src/config.ts:33-50`.

O script de migracao cria primeiro o banco em conexao com `master`, fecha o pool e abre uma segunda conexao para o banco alvo em `server/src/db-mssql.ts:25-62`.

## Execucao de consultas

- `pool.request()` cria request sem transacao;
- `tx.request()` participa da transacao;
- `req.input()` define tipo e valor;
- `req.query()` envia SQL/T-SQL;
- `recordset` recebe os registros.

Exemplo em `server/src/fichas-mssql.ts:54-67`.

## Conversao de dados

O backend transforma resultados em:

- booleans e numeros;
- arrays de opcoes;
- anexos convertidos para data URL;
- marcacoes e medidas tipadas;
- objetos `FichaPayload`.

A conversao esta em `server/src/fichas-mssql.ts:14-52` e `server/src/fichas-mssql.ts:334-467`.

## Operacao completa de criacao

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Node API
    participant TX as sql.Transaction
    participant DB as SQL Server

    UI->>API: POST /api/fichas JSON
    API->>API: validar payload
    API->>TX: begin
    TX->>DB: MERGE aluno
    TX->>DB: MERGE paciente
    TX->>DB: SELECT MAX versao
    TX->>DB: INSERT ficha + OUTPUT
    TX->>DB: INSERT detalhes/filhos
    alt sucesso
        TX->>DB: COMMIT
        DB-->>API: resultado
        API-->>UI: 201 + id/versao/status
    else erro
        TX->>DB: ROLLBACK
        API-->>UI: erro HTTP
    end
```

Fluxo confirmado em `server/src/fichas-mssql.ts:230-266`.

## Transacoes

Criacao e atualizacao usam `sql.Transaction`, `begin`, `commit` e `rollback`. O SQLite possui analogia com `BEGIN IMMEDIATE`, `COMMIT` e `ROLLBACK` em `server/src/db.ts:44-53`.

## Falha de conexao

Se SQL Server falhar durante inicializacao, a API abre SQLite em `server/src/index.ts:28-40`. Durante operacoes posteriores, nao existe reconexao automatica por pool; o pool ja aberto falharia para o roteamento SQL Server. O fallback nao troca engine dinamicamente a cada requisicao depois da inicializacao.
