# 11. Ferramentas e ambiente

## Comandos definidos no projeto

| Comando | Uso |
| --- | --- |
| `pnpm dev` | Vite em desenvolvimento; inicia API local automaticamente por padrão |
| `pnpm build` | Build estático do front-end |
| `pnpm preview` | Preview local do build |
| `pnpm typecheck` | `tsc --noEmit -p tsconfig.json` |
| `pnpm api` | Inicia API Node diretamente |
| `pnpm db:init` | Inicializa o banco SQLite |

Evidência: `package.json:10-16`. Não há script `test`, `lint`, `format` ou `clean`.

## Qualidade e testes

- `tsconfig.json` ativa `strict`, `noEmit`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch` e resolução `bundler`.
- `database/scripts/testar-facial.mjs` e `testar-corporal.mjs` são scripts manuais de integração HTTP e exigem API ativa; não estão ligados a um runner automatizado no package scripts.
- Não há configuração rastreada de Jest, Vitest, Playwright, ESLint, Prettier, coverage ou análise estática adicional.
- `docs/TESTES.md` contém resultados históricos relatados; não são resultado desta auditoria.

## Editor, versão e variáveis

Não foi localizado `.vscode/`, recomendação de extensões ou configuração de depuração. `package.json` fixa `pnpm@10.34.3` e Node mínimo `22.18`. `.figma/make/mise.toml` declara Node 22 e pnpm 10.34.3 para ambiente Figma.

Variáveis lidas no código incluem `API_HOST`, `API_PORT`, `API_AUTO`, `API_BODY_LIMIT`, `DB_TYPE`, `DB_SERVER`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_ENCRYPT`, `DB_TRUST_SERVER_CERTIFICATE`, `DB_CONNECT_TIMEOUT`, `DB_PATH`, `CORS_ORIGINS` e `VITE_API_URL`. `server/src/config.ts` carrega `.env` com parser simples; não foi encontrado `.env.example` rastreado. O `.gitignore` exclui `.env*` e arquivos SQLite locais.

## Versionamento e colaboração

**CONFIRMADO** — Repositório Git usa branch local `main` rastreando `origin/main`; existe um workflow de Pages em `.github/workflows/deploy-pages.yml`. `.gitattributes` define filtros Git LFS para tipos binários comuns; uso efetivo do LFS para arquivos ou no servidor remoto não foi verificado. **NÃO VERIFICADO** — política de branches, revisão obrigatória, CODEOWNERS, issues/PR process, branches remotas disponíveis e histórico/execução do workflow. Não há templates de contribuição nem instruções de agente em `.github` entre os arquivos versionados consultados; existe `INTRUCTIONS.md`, documento de projeto.
