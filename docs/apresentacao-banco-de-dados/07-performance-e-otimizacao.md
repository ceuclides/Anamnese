# Capitulo 7 - Performance e otimizacao

## Evidencias positivas

- Pool `mssql.ConnectionPool` reduz abertura constante de conexoes em `server/src/db-mssql.ts:10-17`.
- Pool configura maximo 10, minimo 0 e timeout ocioso em `server/src/config.ts:43-50`.
- Indices existem em dimensoes usadas por filtros e filhos em `database/scripts/003_create_indexes_views.sql:8-32`.
- Unicas em paciente/tipo/versao e em opcoes evitam duplicacao.
- A view `vw_fichas_resumo` reduz repeticao de joins na listagem em `database/scripts/003_create_indexes_views.sql:35-54`.
- Consultas de detail usam filtros por chave e parametros.

## Riscos potenciais

1. **Listagens sem paginacao:** toda ficha correspondente pode ser devolvida. Confirmado no SELECT sem TOP/OFFSET/FETCH em `server/src/fichas-mssql.ts:495-501`.

2. **N+1 multiplicado em recuperacao:** `obterFichaSql` faz uma consulta principal e varias consultas separadas por ficha em `server/src/fichas-mssql.ts:334-467`. O custo cresce com anexos, opcoes e evolucoes, mas nao foi medido por plano de consulta.

3. **Insercao filho-a-filho:** a atualizacao remove e reinserta detalhes em varios loops em `server/src/fichas-mssql.ts:115-220`. Pode ser ineficiente para payloads grandes, mas preserva idempotencia.

4. **Anexos binarios na base:** `VARBINARY(MAX)` pode aumentar o banco e backup. Evidencia em `database/scripts/002_create_tables.sql:206-217`.

5. **`SELECT *`:** aparece em varias consultas de detalhes e view DDL. Pode transferir colunas desnecessarias e tornar mudancas de schema mais impactantes.

6. **Campos medidas como `FLOAT`:** adequado para muitas medidas, mas pode exigir comparacoes/precisao cuidadosa. A representacao nao foi avaliada por workload real.

7. **Ausencia de plano de consulta:** nao existem capture de plano, estatisticas dedicadas ou benchmarks. Hipoteses precisam ser validadas em SQL Server.

## Oportunidades

- paginar com chave de busca ou data/ID;
- incluir `cpf` em indice para filtros encontrados em busca;
- considerar indice em `fichas(status)` somente se houver volume e filtro frequente;
- substituir reinsercao integral por diff por entidade quando houver muitas opcoes/anexos;
- separar binarios em armazenamento externo caso limites de tamanho sejam elevados;
- definir explicitamente clustered/nonclustered onde o SQL Server beneficiar;
- carregar campos binarios apenas em rota dedicada.

## Recomendacao de medicao

Sem executar o banco nao e possivel provar problemas de performance. Devem ser medidos: atualizacao por ficha, recuperacao com anexos, listagem sem pagina, quantidade de rows por tabela e plano de execucao em ambiente homologado.
