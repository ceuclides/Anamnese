# 14. Resumo para apresentação (10–15 minutos)

## Roteiro sugerido

| Tempo | Tópico | Mensagem principal |
| --- | --- | --- |
| 1 min | Visão geral | Aplicação para registrar anamneses facial e corporal, com rascunhos, versões e TCLE |
| 1 min | Arquitetura | SPA React/TypeScript, contratos compartilhados, API Node nativa e dois adaptadores de banco |
| 1 min | Front-end | Componentes React, estado via hooks/context, navegação hash, CSS próprio responsivo |
| 1 min | Back-end | API REST sem framework HTTP, validação server-side e persistência transacional |
| 1 min | Dados | SQL Server padrão e SQLite de contingência; modelo relacional com tabelas de detalhe e anexos |
| 1 min | APIs/integrações | JSON via HTTP, armazenamento local offline, fontes Figma remotas |
| 1 min | Infraestrutura | Vite e Compose para desenvolvimento; Actions publica bundle estático em Pages |
| 2 min | Segurança | Sem autenticação; CORS aberto por padrão; credencial embutida em script/configuração; dados clínicos exigem controles adicionais |
| 1 min | Ferramentas | pnpm/Node, typecheck, scripts manuais de integração; ausência de linter/runner de testes |
| 1–2 min | Decisões e qualidade | Tipos compartilhados, duas engines e fallback offline; duplicação de persistência e locks inconsistentes |
| 1–2 min | Próximos passos | Fechar segurança e credenciais, alinhar lockfile/CI, automatizar testes e definir operação/retention |

## Texto-base

O projeto é uma aplicação web de Clínica-Escola para preenchimento de duas fichas clínicas, facial e corporal. O front-end é uma SPA em React 19 e TypeScript. Componentes e definições de campos são reutilizados; o estado é controlado por hooks e Context API, e a navegação entre formulários usa hash na URL. O CSS é próprio, com responsividade e estilos de impressão.

O navegador envia JSON à API local em Node.js, construída com `node:http`, sem framework de servidor. A API valida payloads e aplica regras como exigir queixa, aceite e assinatura para concluir. A persistência é implementada para SQL Server e SQLite: SQL Server é a escolha padrão, com SQLite como opção e fallback durante inicialização. Rascunhos também podem permanecer no `localStorage` quando a API está indisponível.

O modelo relacional separa pessoas, cabeçalho da ficha, detalhes facial/corporal e registros relacionados, como medidas, evoluções, anexos e TCLE. Há chaves, restrições, índices e transações. A lógica de persistência é duplicada entre os dois bancos, e ambos os schemas precisam evoluir em conjunto.

O pipeline de GitHub Actions verifica tipos, cria o bundle e publica arquivos estáticos no GitHub Pages. Ele não hospeda API ou banco; portanto, a URL da API precisa apontar a um serviço alcançável quando o front-end publicado usar backend. Fontes tipográficas são carregadas de serviço externo Figma.

Os pontos positivos são separação por camadas, contratos compartilhados, validação no servidor, persistência transacional e suporte offline. As prioridades são proteger dados clínicos com autenticação/autorização, remover segredos de arquivos, restringir CORS, habilitar TLS adequado, corrigir a divergência do lock pnpm e instituir testes automatizados/observabilidade.

## Decisões comprovadas versus recomendações

- **Comprovadas:** React/TypeScript; API HTTP Node nativa; SQL Server e SQLite; rascunho offline; workflow de Pages.
- **Não comprovadas:** implantação atual, conectividade de banco em produção e sucesso atual do workflow.
- **Recomendações:** controle de acesso, gestão segura de segredos, consistência do lockfile, testes automatizados, monitoramento e política de dados.

Consulte [Arquitetura](03-arquitetura-do-sistema.md), [Segurança](09-seguranca.md) e [Qualidade](12-qualidade-e-melhorias.md) para evidências detalhadas.
