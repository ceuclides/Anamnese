# 01. Visão geral do projeto

## Escopo funcional observado

**CONFIRMADO** — A aplicação oferece dois formulários: anamnese facial e corporal. Ambos compartilham identificação, queixa/HDA, anexos e TCLE; o formulário corporal acrescenta perfil morfológico, cálculos, medidas e marcações anatômicas. A composição está em `src/pages/FichaFacial.tsx:14-48` e `src/pages/FichaCorporal.tsx:24-73`; os tipos de payload estão em `shared/types.ts:1-122`.

O estado da ficha vive no React durante a edição. O salvamento envia JSON à API quando configurada; se a API estiver indisponível, a ficha fica no armazenamento do navegador e é marcada para sincronização (`src/hooks/useFicha.ts:160-291`, `src/services/fichas.ts:25-72`, `src/services/armazenamentoLocal.ts:1-81`).

## Tecnologias centrais

| Camada | Composição comprovada | Papel |
| --- | --- | --- |
| Apresentação | HTML, CSS, TypeScript, React 19 | SPA responsiva com navegação por hash e formulários |
| Compartilhamento | TypeScript em `shared/` | Contratos, definições dos campos e mapeamentos |
| Aplicação/API | Node.js, `node:http` | Rotas HTTP, validação e coordenação de operações |
| Persistência | SQL Server via `mssql` ou SQLite via `node:sqlite` | Dados relacionais, anexos e assinaturas |
| Execução/publicação | Vite, Docker Compose para SQL Server, GitHub Actions/Pages | Desenvolvimento, serviço local de banco e publicação estática |

Referências: `package.json:6-30`, `server/src/index.ts:1-157`, `server/src/config.ts:25-64`, `vite.config.ts:1-61`, `.github/workflows/deploy-pages.yml:1-46`.

## Arquitetura e limites operacionais

- **CONFIRMADO** — A configuração seleciona SQL Server por padrão (`DB_TYPE` ausente), mas a API abre SQLite se o SQL Server falhar na inicialização (`server/src/config.ts:30-32`, `server/src/index.ts:25-41`).
- **CONFIRMADO** — A API escuta por padrão em `127.0.0.1:3333`; o Vite encaminha `/api` para esse endereço em desenvolvimento (`server/src/config.ts:27-28`, `vite.config.ts:54-58`).
- **CONFIRMADO** — O workflow de publicação constrói e envia `dist` ao GitHub Pages; não há etapa de deploy do servidor ou do banco (`.github/workflows/deploy-pages.yml:17-46`).
- **NÃO VERIFICADO** — Não se pode concluir somente pelo workflow se o Pages está habilitado, se o deploy atual funciona ou qual valor externo é atribuído a `VITE_API_URL`.

## Divergências entre código e documentação preexistente

`docs/README.md`, `docs/CONFIGURACAO_LOCAL.md` e `docs/DIAGNOSTICO_TECNICO.md` incluem instruções e afirmações que não são evidência de configuração corrente. O código e os scripts atuais declaram `pnpm`, scripts `db:init`/`api`, implementação SQL Server e fallback SQLite. A referência a `.env.example` não está respaldada por arquivo rastreado. `docs/TESTES.md` registra execuções passadas, mas esta auditoria não as reproduziu.

Esta auditoria não substitui os documentos existentes: os 14 arquivos aqui criados são uma visão rastreável do estado observado, sem alterar documentação anterior.
