# Capitulo 1 - Visao geral da arquitetura de dados

## SGBDs utilizados

**Microsoft SQL Server** e o banco primario pretendido e implementado. `docker-compose.yml:2-13` usa `mcr.microsoft.com/mssql/server:2022-latest`, volume persistente `sqlserver_data` e porta configuravel 1433. `server/src/config.ts:30-50` define `mssql` como engine padrao e banco `ClinicaEscolaAnamnese`.

**SQLite** e uma contingencia efetiva, nao apenas material de referencia. `server/src/db.ts:9-20` abre/cria `database/clinica.db`, aplica `database/schema.sql` e ativa chaves estrangeiras. `server/src/index.ts:28-40` seleciona SQL Server por padrao ou SQLite para ambiente configurado como fallback/contingencia.

Existe um terceiro fluxo: o frontend pode gravar no `localStorage` quando a API nao esta configurada ou indisponivel. Isso esta em `src/services/fichas.ts:14-47`, mas nao corresponde a um SGBD servidor.

## Tecnologias e conexao

- React 19 envia JSON para a API (`src/services/api.ts:38-66`).
- Node.js cria um servidor HTTP em `server/src/index.ts:140-154`.
- A biblioteca `mssql` cria um `ConnectionPool` em `server/src/db-mssql.ts:10-17`.
- O banco recebe batchs DDL e requests parametrizados.
- SQLite usa `node:sqlite` e `DatabaseSync` em `server/src/db.ts:1-20`.

## Fluxo de arquitetura

```mermaid
flowchart LR
    UI[React 19] -->|JSON /api| API[API Node.js]
    API --> VALID[Validacao]
    VALID --> MSSQL[Servico fichas-mssql]
    VALID -. falha/configuracao local .-> SQLITE[Servico fichas.ts]
    MSSQL --> POOL[Pool mssql]
    POOL --> SQL[(SQL Server 2022<br/>ClinicaEscolaAnamnese)]
    SQLITE --> DB[(SQLite 3<br/>clinica.db)]
    UI -. sem API .-> LOCAL[(localStorage)]
```

O fluxo primario esta implementado em `server/src/index.ts:28-40` e `server/src/index.ts:91-128`: a API escolhe entre pools/servicos conforme `poolMssql`.

## Componentes de persistencia

| Componente | Responsabilidade |
|---|---|
| `server/src/config.ts` | Host, porta, credenciais, banco e caminho SQLite |
| `server/src/db-mssql.ts` | Pool, inicializacao DDL e fechamento |
| `server/src/fichas-mssql.ts` | CRUD e regras transacionais SQL Server |
| `database/scripts/*.sql` | Criacao e estrutura SQL Server |
| `server/src/db.ts` | Inicializacao SQLite |
| `server/src/fichas.ts` | CRUD SQLite |
| `src/services/fichas.ts` | Fallback do navegador e sincronizacao posterior |

## Estrategia de ambiente

Nao foram encontrados arquivos `.env`, nem configuracoes distintas verificadas para desenvolvimento, homologacao e producao. Os ambientes sao determinados por variaveis de processo, com default de `DB_TYPE=mssql`, `localhost:1433` e banco `ClinicaEscolaAnamnese` em `server/src/config.ts:23-53`. Docker Compose usa valores substituiveis por variaveis em `docker-compose.yml:6-13`.
