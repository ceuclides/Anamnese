# 08. Infraestrutura e DevOps

## Desenvolvimento local

- `pnpm dev`: inicia Vite; plugin do Vite inicia a API Node automaticamente, salvo `API_AUTO=0`.
- Porta padrão do front-end: definida pelo Vite (5173 em execução padrão); proxy `/api` mira `127.0.0.1:3333`.
- `pnpm api`: inicia a API.
- `pnpm db:init`: inicializa schema SQLite local.
- `pnpm build` / `pnpm preview`: build e preview do front-end.

Referências: `package.json:10-16`, `vite.config.ts:6-40,54-58`, `server/src/config.ts:27-28`.

## Docker

`docker-compose.yml` define um único serviço `sqlserver`, imagem SQL Server 2022, porta host padrão 1433, volume nomeado persistente e healthcheck `sqlcmd`. Não há Dockerfile, imagem da aplicação ou serviço da API/front-end no Compose. O valor de senha de fallback configurado no Compose não é repetido nesta documentação; substitua-o por configuração segura antes de qualquer uso real.

O arquivo não prova que Docker está instalado, daemon ativo, container executado ou banco acessível.

## CI/CD e publicação

`.github/workflows/deploy-pages.yml` roda em push para `main` ou execução manual. O job de build usa Ubuntu, setup Node 22 e pnpm, instala com `--frozen-lockfile`, roda `pnpm typecheck` e `pnpm build`, envia `dist` como artefato; job dependente publica no Pages. O workflow define permissões mínimas declaradas e concorrência que cancela execução anterior.

**Risco de configuração confirmado:** o `pnpm-lock.yaml` não lista `mssql` e `@types/mssql` no importer raiz, embora estejam em `package.json`; o workflow exige instalação congelada. O impacto sobre a execução do job é **PROVÁVEL**, não executado nesta auditoria. Ver [Dependências](10-dependencias-e-compatibilidade.md).

## Logs, monitoramento e operação

Mensagens de inicialização e erros são enviadas a `console.log`/`console.error`. Há rota `/health`, mas não há monitoramento, exportação de métricas, tracing, agregação de logs ou alertas configurados. O healthcheck do Compose verifica o processo do SQL Server, não a API.

## Figma Make

`.figma/make/install`, `dev`, `deploy` e `deploy-preview` são scripts Bash que instalam dependências, executam Vite ou build/deploy por CLI Figma. São configurados como camada auxiliar, sem participação necessária no caminho de execução Node/Pages comprovado.
