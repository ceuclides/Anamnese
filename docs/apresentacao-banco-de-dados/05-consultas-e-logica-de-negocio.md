# Capitulo 5 - Consultas e logica de negocio

## Operacoes REST

| Operacao | SQL Server | Responsabilidade |
|---|---|---|
| GET `/health` | Nenhuma consulta | Reporta engine ativa |
| GET `/fichas` | View resumida com filtros | Listagem |
| POST `/fichas` | MERGE + INSERT + detalhes | Criacao/versionamento |
| GET `/fichas/ultima` | TOP 1 por versao | Recuperar ultima ficha |
| GET `/fichas/:id` | Diversas consultas relacionadas | Montar payload completo |
| PUT `/fichas/:id` | UPDATE de cabecalho + reinsercao filhos | Atualizar rascunho |

Rotas em `server/src/index.ts:85-128`.

## Regras no banco

- unicidade de paciente por CPF, aluno por email e versao por paciente/tipo;
- checks de status, tipo, sexo/limites etc;
- integridade via foreign keys e cascade;
- proxima versao calculada como `MAX(versao)+1` em `server/src/fichas-mssql.ts:234-243`;
- listas/detalhes opcionais ignorados ou reinseridos;
- conclusao impede atualizar uma versao concluida em `server/src/fichas-mssql.ts:276-289`.

## Regras na aplicacao

- validacao do payload em `server/src/validacao.ts`;
- conversao de booleans, numeros e textos;
- calculo de IMC e RCQ em `src/lib/calculos.ts:8-38`;
- montagem das estruturas do payload em `server/src/fichas-mssql.ts:334-467`;
- fallback para localStorage em `src/services/fichas.ts:14-47`;

O projeto nao calcula IMC/RCQ no SQL Server no script encontrado. Os campos existem na tabela corporal em `database/scripts/002_create_tables.sql:164-182`, mas recebem os valores produzidos pela aplicacao.

## Consultas importantes

### Ultima versao

```sql
SELECT TOP 1 f.id
FROM dbo.fichas f
JOIN dbo.pacientes p ON p.id = f.paciente_id
WHERE p.cpf = @cpf AND f.tipo = @tipo
ORDER BY f.versao DESC;
```

Evidencia: `server/src/fichas-mssql.ts:470-477`.

### Listagem

A view centraliza os dados de resumo. Filtros CPF/tipo sao montados no backend como parametros em `server/src/fichas-mssql.ts:486-501`.

### Recuperacao completa

`obterFichaSql` executa consultas separadas para:

- cabecalho/pessoa/aluno;
- tabela especifica facial/corporal;
- opcoes;
- anexos;
- marcacoes;
- medidas;
- evolucoes;
- TCLE.

Evidencia: `server/src/fichas-mssql.ts:334-467`.

## Paginação

Nao existe paginacao por `OFFSET/FETCH`, `LIMIT` ou parametro de pagina em nenhuma implementacao SQL encontrada. Listagens podem retornar todas as fichas correspondentes.
