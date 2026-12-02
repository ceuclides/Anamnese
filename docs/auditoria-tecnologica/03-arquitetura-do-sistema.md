# 03. Arquitetura do sistema

## Visão por camadas

1. **Apresentação:** SPA React, páginas facial/corporal, componentes de formulário e CSS.
2. **Aplicação/estado:** `useFicha`, `FichaContext`, serviços HTTP e fallback de armazenamento.
3. **Regras de negócio:** validação da ficha, pendências para concluir, versionamento, imutabilidade de ficha concluída e cálculos corporais.
4. **Persistência:** repositórios paralelos para SQL Server e SQLite, ambos implementados no servidor.
5. **Infraestrutura:** processo Node local, Vite em desenvolvimento, SQL Server em Compose opcional e publicação estática do front-end no Pages.

Evidências: `src/pages/PaginaFicha.tsx:29-130`, `src/hooks/useFicha.ts:160-291`, `server/src/validacao.ts:13-53`, `server/src/fichas.ts:161-224`, `server/src/fichas-mssql.ts:230-349`, `server/src/db.ts:10-55`.

## Arquitetura geral

```mermaid
flowchart LR
  Browser["Navegador"]
  UI["SPA React + TypeScript"]
  State["useFicha + Context"]
  Client["Serviços HTTP"]
  Local[("localStorage")]
  API["API Node.js node:http"]
  Validate["Validação e regras"]
  MSSQL[("SQL Server")]
  SQLite[("SQLite local")]
  Pages["GitHub Actions → GitHub Pages"]
  Fonts["static.figma.com<br/>fontes"]

  Browser --> UI
  UI --> State
  State --> Client
  Client -->|API indisponível| Local
  Client -->|HTTP JSON /api| API
  Local -. "sincronização posterior" .-> Client
  API --> Validate
  Validate -->|DB_TYPE=mssql e conexão disponível| MSSQL
  Validate -->|SQLite ou fallback ao iniciar| SQLite
  Pages -->|arquivos estáticos| Browser
  Browser -. "fontes remotas" .-> Fonts
```

O diagrama representa caminhos descritos no código, não afirma que SQL Server, Pages ou fontes estejam atualmente disponíveis. Em particular, Actions/Pages publicam o bundle estático, não o backend.

## Fluxo principal de gravação

```mermaid
sequenceDiagram
  actor Pessoa
  participant UI as React / useFicha
  participant Client as src/services/fichas
  participant API as Node HTTP API
  participant Validator as validarFicha
  participant DB as Persistência escolhida

  Pessoa->>UI: Preenche e solicita salvar
  UI->>UI: Calcula status e monta FichaPayload
  UI->>Client: salvarFicha(payload, referência)
  alt API configurada e responde
    Client->>API: POST /fichas ou PUT /fichas/:id (JSON)
    API->>Validator: valida estrutura e regras de conclusão
    Validator-->>API: payload validado ou erro HTTP
    API->>DB: transação e grava cabeçalho/detalhes
    DB-->>API: id, versão, status
    API-->>Client: JSON e código HTTP
    Client-->>UI: origem API
  else API indisponível
    Client->>Client: grava e marca como pendente no localStorage
    Client-->>UI: origem local
  end
```

## Fluxo de inicialização e persistência

`pnpm dev` inicia o Vite e, por padrão, seu plugin `api-local` inicia Node para `server/src/index.ts`; o proxy Vite mapeia `/api` para `127.0.0.1:API_PORT`. A API tenta inicializar o banco configurado; em caso de falha de inicialização do SQL Server, abre SQLite. O ramo SQLite aplica `database/schema.sql` ao abrir o arquivo.

Referências: `vite.config.ts:6-40,54-58`; `server/src/index.ts:25-41,146-157`; `server/src/db.ts:10-24`.

## Limites de separação

O código separa interface, camada de serviço, tipos compartilhados, API e adaptadores de persistência por diretório. As duas implementações de persistência, contudo, duplicam lógica de mapeamento e salvamento (`fichas.ts` e `fichas-mssql.ts`), criando risco de divergência. Não há camada de domínio independente nomeada como `services` no servidor nem ORM.
