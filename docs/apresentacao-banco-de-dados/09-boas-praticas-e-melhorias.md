# Capitulo 9 - Boas praticas e oportunidades de melhoria

## Boas praticas implementadas

- separacao entre API, validacao, persistencia SQL Server e persistencia SQLite;
- scripts SQL versionados por numeracao;
- uso de schema `dbo`;
- constraints e foreign keys;
- inicializacao idempotente parcial;
- consulta parametrizada;
- pool de conexoes;
- transacoes no CRUD principal;
- view de resumo;
- indices em relacionamentos;
- fallback e armazenamento local do frontend;
- testes documentados de integracao ponta a ponta.

## Problemas identificados

1. Credencial hardcoded em `database/scripts/executar-migracoes.mjs:7-18`.
2. Default de senha no Docker Compose em `docker-compose.yml:8`.
3. Uso de conta `sa` em lugar de usuario SQL dedicado com minimo privilegio.
4. Ausencia de `.env` e ambientes homologacao/producao documentados e separados.
5. Migrations SQL nao cobrem alteracoes futuras apos a primeira criacao: os scripts usam verificacoes que nao alteram tabelas existentes.
6. Scripts numerados nao tem registro formal de versionamento/schema history.
7. Nomes do SQLite usam convencoes semelhantes, mas existem divergencias menores de relacao; por exemplo, SQLite restringe cabecalho com RESTRICT enquanto SQL Server nao define delete action padrao no script.
8. Listagens sem paginacao.
9. Varias consultas separadas para montar uma ficha.
10. Anexos binarios dentro do banco.

## Melhoria recomendada

- criar usuario SQL e somente login da aplicacao, sem privilegio SA;
- mover todos os valores sensiveis para secret manager ou variaveis protegidas;
- implementar migrations sequenciais de altera/rollback;
- adicionar schema history e ambiente dev/homol/prod;
- padronizar valores temporais como `DATETIME2` em lugar de NVARCHAR quando datas nao precisam de formato livre;
- implementar paginacao por cursor/ID/atualizacao;
- considerar object storage para anexos grandes;
- medir planos e indices antes de criar mais indices;
- adicionar TRY/CATCH T-SQL ou stored procedures apenas quando houver necessidade real;
- testar o fallback SQLite em ambiente isolado e impedir drift com SQL Server.

## Recursos nao avaliados

Nao foi avaliada uma instancia real ativa, planos de consulta, volume de dados, backup/recovery, HA/DR, roles SQL, auditoria, mascaramento ou criptografia de dados em repouso. Esses itens dependem da infraestrutura de execucao.
