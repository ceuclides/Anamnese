# 12. Qualidade e melhorias

## Pontos fortes observados

- **Separação por áreas:** UI, API, `shared/` e schemas SQL em diretórios distintos.
- **Contratos compartilhados:** tipos e declarações de formulário são aproveitados pelo cliente e servidor (`shared/types.ts`, `shared/forms.ts`).
- **Tipagem rigorosa:** `strict` e verificações de símbolos/parâmetros não usados no `tsconfig.json`.
- **Integridade transacional:** gravação de cabeçalho/detalhes envolta em transação nas duas implementações.
- **Resiliência offline:** rascunhos armazenados no navegador e sincronização posterior.
- **Modelo relacional:** chaves, restrições, índices e versionamento explícito de fichas.
- **Experiência de uso:** componentes reutilizáveis, CSS responsivo, impressão e consideração de movimento reduzido.

As características acima são evidências de desenho no repositório; não constituem prova de escala, disponibilidade ou qualidade validada por testes.

## Problemas comprovados

| Achado | Evidência | Impacto |
| --- | --- | --- |
| `pnpm-lock.yaml` omite dependências declaradas `mssql` e `@types/mssql` no importer | `package.json:18-20`, `pnpm-lock.yaml:8-35` | Instalação CI congelada provavelmente inconsistente |
| Credencial literal no script de migração e fallback de senha no Compose | `database/scripts/executar-migracoes.mjs:8-14`, `docker-compose.yml:8` | Risco de vazamento/uso indevido de credenciais |
| API sem autenticação/autorização e CORS padrão `*` | `server/src/index.ts:88-134`, `server/src/config.ts:56-60` | Dados acessíveis se API ficar exposta |
| Persistência e contratos de dados duplicados para SQL Server/SQLite | `server/src/fichas.ts`, `server/src/fichas-mssql.ts` | Risco de divergência de comportamento |
| SQL Server e SQLite têm diferenças de schema/execução | `database/schema.sql`, `database/scripts/*.sql` | Operação e evolução precisam manter os dois dialetos alinhados |
| Sem runner de testes, lint ou formatter configurado | `package.json:10-30`, árvore versionada | Regressões e padronização menos automatizadas |
| Documentação preexistente descreve `.env.example` e resultados de teste não revalidados | `docs/CONFIGURACAO_LOCAL.md`, `docs/TESTES.md`; arquivo de exemplo não rastreado | Risco de instruções desatualizadas |

## Oportunidades de evolução (não implementadas)

1. **RECOMENDAÇÃO — Segurança:** autenticação e autorização, CORS estrito, remoção/rotação de segredos, TLS validado e política de dados clínicos/retention.
2. **RECOMENDAÇÃO — CI:** alinhar manifest e lock pnpm; adicionar verificação automatizada de instalação congelada, build e testes.
3. **RECOMENDAÇÃO — Testabilidade:** testes unitários para validação, versionamento, cálculos e transações; testes de integração com banco isolado; testes de interface/acessibilidade.
4. **RECOMENDAÇÃO — Persistência:** concentrar domínio e mapeamento comum, mantendo adaptadores DB separados; definir migrations numeradas por dialeto e teste de paridade.
5. **RECOMENDAÇÃO — Arquivos:** validar uploads no servidor, limites agregados, armazenamento seguro separado e tratamento de anexos fora do `localStorage`.
6. **RECOMENDAÇÃO — Operação:** health/readiness distinto, logs estruturados, métricas/alertas, backups e teste de restauração.
7. **RECOMENDAÇÃO — Front-end:** fornecer alternativa acessível para assinatura em canvas e auditar conformidade WCAG completa.
8. **RECOMENDAÇÃO — Configuração:** centralizar documentação das variáveis, remover valores de exemplo do bundle e definir comportamento de deploy Pages sem endpoint de API alcançável.

## Escalabilidade e complexidade

A API é monolítica e pequena, adequada à escala funcional aparente, mas `node:sqlite` usa API síncrona e o fallback local por navegador não coordena concorrência entre clientes. O pool MSSQL tem máximo 10 conexões; não há limites de listagem/paginação observados. Não há evidência suficiente para afirmar requisitos reais de carga, SLA ou número de usuários.
