# Auditoria tecnológica — Clínica-Escola Anamnese

## Síntese

O repositório contém uma aplicação web de fichas de anamnese facial e corporal. O front-end é uma SPA em React 19 e TypeScript, compilada por Vite; o código compartilhado entre interface e API descreve campos, tipos e contratos. A API usa o servidor HTTP nativo do Node.js, valida payloads e oferece persistência alternativa em Microsoft SQL Server ou SQLite. Quando a API não está disponível, o navegador mantém rascunhos em `localStorage` e tenta sincronizá-los posteriormente.

O SQL Server é o banco selecionado por padrão na configuração da API, mas não é a única persistência implementada: há também um schema SQLite e um caminho de contingência. GitHub Actions compila e publica os arquivos estáticos no GitHub Pages; o workflow não publica a API nem o banco. Fontes tipográficas são carregadas de `static.figma.com`.

**Limites importantes do levantamento:** análise prioritariamente estática, sem instalar dependências, iniciar serviços ou repetir testes de integração. Afirmações de execução em documentos preexistentes não foram tratadas como verificação atual. Não foram encontrados autenticação/autorização da API, nem configuração de editor, linter ou framework de testes.

## Como ler os resultados

- **CONFIRMADO**: presente em código ou configuração versionada.
- **PROVÁVEL**: indício presente, sem prova de uso ou operação.
- **NÃO VERIFICADO**: depende de execução, acesso externo ou configuração fora do repositório.
- **RECOMENDAÇÃO**: oportunidade de melhoria; não está implementada.

“Utilizado” significa que há referência ou chamada no código, não que o serviço esteja ativo em produção. Uma declaração de dependência ou registro em lockfile não prova que o pacote seja carregado em tempo de execução. “Essencial”, “estrutural”, “complementar” e “operacional” qualificam o papel arquitetural, não a criticidade de segurança.

## Índice

1. [Visão geral do projeto](01-visao-geral-do-projeto.md)
2. [Inventário de tecnologias](02-inventario-de-tecnologias.md)
3. [Arquitetura do sistema](03-arquitetura-do-sistema.md)
4. [Front-end](04-frontend.md)
5. [Back-end](05-backend.md)
6. [Banco de dados e persistência](06-banco-de-dados-e-persistencia.md)
7. [APIs e integrações](07-apis-e-integracoes.md)
8. [Infraestrutura e DevOps](08-infraestrutura-e-devops.md)
9. [Segurança](09-seguranca.md)
10. [Dependências e compatibilidade](10-dependencias-e-compatibilidade.md)
11. [Ferramentas e ambiente](11-ferramentas-e-ambiente.md)
12. [Qualidade e melhorias](12-qualidade-e-melhorias.md)
13. [Glossário tecnológico](13-glossario-tecnologico.md)
14. [Resumo para apresentação](14-resumo-para-apresentacao.md)

## Evidências centrais

| Componente | Evidência principal |
| --- | --- |
| Front-end | `package.json:18-30`, `src/main.tsx:1-14`, `src/App.tsx:1-30` |
| API e validação | `server/src/index.ts:1-157`, `server/src/validacao.ts:1-53` |
| Persistência | `server/src/db.ts:1-55`, `server/src/db-mssql.ts:1-61`, `database/schema.sql:1-337`, `database/scripts/` |
| Estado offline | `src/services/fichas.ts:1-72`, `src/services/armazenamentoLocal.ts:1-81` |
| Build e publicação | `vite.config.ts:1-61`, `.github/workflows/deploy-pages.yml:1-46` |

O código executável e as configurações versionadas prevalecem sobre descrições antigas. Por exemplo, documentação existente cita configuração `.env.example` e resultados de testes; esse arquivo de exemplo não aparece entre os arquivos rastreados, e os resultados descritos não foram executados novamente nesta auditoria.
