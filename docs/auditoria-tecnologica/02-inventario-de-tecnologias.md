# 02. Inventário de tecnologias

## Matriz consolidada

| Tecnologia | Categoria / importância | Finalidade | Local de utilização | Estado e evidência |
| --- | --- | --- | --- | --- |
| TypeScript | Linguagem / essencial | Tipagem estática da UI, API e contratos | `src/`, `server/src/`, `shared/`, `vite.config.ts` | **CONFIRMADO**, `tsconfig.json`, `package.json:24-30` |
| JavaScript (ES modules) | Linguagem / operacional | Scripts de integração e migração | `database/scripts/*.mjs`, configuração Node | **CONFIRMADO**; scripts são `.mjs`, apesar de não haver código principal `.js` |
| SQL / T-SQL | Linguagem / essencial | Definição e consulta do schema SQLite e SQL Server | `database/schema.sql`, `database/scripts/*.sql`, persistência | **CONFIRMADO** |
| Bash | Linguagem de script / operacional | Instalação, desenvolvimento e deploy de Figma Make | `.figma/make/install`, `dev`, `deploy`, `deploy-preview` | **CONFIRMADO** |
| HTML | Linguagem de marcação / essencial | Documento inicial e montagem da SPA | `index.html` | **CONFIRMADO** |
| CSS | Estilização / essencial | Tokens, componentes, layout, responsividade e impressão | `src/styles/*.css` | **CONFIRMADO**, sem framework CSS declarado |
| YAML | Configuração / operacional | Workflow CI/CD e resolução pnpm | `.github/workflows/deploy-pages.yml`, `pnpm-lock.yaml`, `docker-compose.yml` | **CONFIRMADO** |
| JSON | Configuração / operacional | Manifestos npm, TypeScript, Vite/Figma e configuração de diagrama | `package.json`, `tsconfig.json`, `.figma/make/*.json`, `database/schema.dbdiagram` | **CONFIRMADO** |
| DBML | Modelagem / complementar | Descrição declarativa do modelo relacional | `database/schema.dbml` | **CONFIRMADO**, documentação, não executada pelo servidor |
| React 19 + React DOM | UI / essencial | Componentes, hooks e renderização | `src/`, `package.json:21-22` | **CONFIRMADO** |
| Vite 8 | Build/dev server / estrutural | Servidor de desenvolvimento, build e preview | `vite.config.ts`, scripts do pacote | **CONFIRMADO** |
| `@vitejs/plugin-react` | Build / operacional | Integração React no Vite | `vite.config.ts:1-2,50` | **CONFIRMADO** |
| Node.js HTTP nativo | Back-end / essencial | API sem Express/Fastify | `server/src/index.ts:1,136-157` | **CONFIRMADO** |
| `mssql` + `tedious` | Driver / essencial no modo SQL Server | Pool e consultas ao SQL Server | `server/src/db-mssql.ts`, `server/src/fichas-mssql.ts` | `mssql` é direto; `tedious` está no lock npm como transitivo |
| `node:sqlite` | Persistência / essencial no modo SQLite | Banco SQLite síncrono embutido no Node | `server/src/db.ts`, `server/src/fichas.ts` | **CONFIRMADO** |
| Microsoft SQL Server 2022 | SGBD / essencial no modo padrão | Persistência SQL configurada por padrão | scripts T-SQL e `docker-compose.yml` | **CONFIRMADO como alvo/configuração**, operação real **NÃO VERIFICADA** |
| SQLite | SGBD / essencial como contingência | Persistência local em arquivo | `database/schema.sql`, `server/src/db.ts` | **CONFIRMADO** |
| `localStorage` | Armazenamento cliente / complementar | Rascunho offline e sincronização posterior | `src/services/armazenamentoLocal.ts` | **CONFIRMADO** |
| GitHub Actions + GitHub Pages | CI/CD / operacional | Verificação de tipos, build e publicação de `dist` | `.github/workflows/deploy-pages.yml` | **Configurado**, execução/estado atual **NÃO VERIFICADO** |
| Docker Compose | Infraestrutura / operacional | Sobe um serviço SQL Server com volume | `docker-compose.yml` | **Configurado**; daemon e container não verificados |
| Figma Make / Code Layers | Ferramenta auxiliar / complementar | Scripts de install, preview e deploy do ambiente Figma | `.figma/make/`, `.figma/README.md` | **Configurado**, dependência da aplicação em runtime não observada |
| Rubik, Noto Sans, Material Symbols Rounded | Recursos visuais / complementar | Fontes e ícones baixados do serviço Figma | `src/styles/fonts.css` | **Referenciados** a URLs externas; carregamento atual não verificado |

## Ausências relevantes no repositório

Na lista rastreada não há framework CSS (Tailwind/Bootstrap), router React, biblioteca de estado externa, ORM, framework HTTP, ferramenta de migrations, GraphQL, testes unitários automatizados, ESLint, Prettier, Dockerfile, configuração de VS Code ou arquivo `.env.example`. Há scripts manuais de integração, mas não script `test` em `package.json`.

## Elementos apenas documentados ou com uso não confirmado

- Documentos existentes descrevem teste de integração aprovado e conexão SQL Server ativa (`docs/TESTES.md`), mas esse relato não foi revalidado.
- Instruções antigas mencionam `npm`, `.env.example` e comandos que não correspondem exatamente aos scripts do `package.json`; use as configurações atuais como fonte primária.
- Entradas de lockfile representam resolução de dependências, não prova de importação em runtime.

Evidências: estrutura rastreada do repositório; `package.json:1-31`; `vite.config.ts:1-61`; `server/src/index.ts:1-157`; `.github/workflows/deploy-pages.yml:1-46`.
