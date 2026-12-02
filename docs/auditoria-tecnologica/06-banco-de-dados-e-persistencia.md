# 06. Banco de dados e persistência

## SGBDs implementados

Há dois adaptadores, não um único banco universal:

- **Microsoft SQL Server**: seleção padrão (`DB_TYPE=mssql` implícito), driver `mssql`, pool com máximo de 10 conexões; scripts T-SQL criam banco, tabelas, índices, view e aluno inicial.
- **SQLite**: banco em `database/clinica.db`, via módulo nativo `node:sqlite`; `database/schema.sql` define schema idempotente, índices, triggers, view e ativação de chaves estrangeiras. É opção direta (`DB_TYPE=sqlite`) e contingência se a inicialização do SQL Server falhar.

Evidências: `server/src/config.ts:27-54`, `server/src/index.ts:25-41`, `server/src/db.ts:1-55`, `server/src/db-mssql.ts:1-61`, `database/schema.sql:1-337`, `database/scripts/001_create_database.sql`, `002_create_tables.sql`, `003_create_indexes_views.sql`, `004_initial_data.sql`.

## Modelo relacional

| Tabela | Responsabilidade e relação |
| --- | --- |
| `alunos` | Identidade do aluno registrador; e-mail único |
| `pacientes` | Dados demográficos; CPF único |
| `fichas` | Cabeçalho comum, tipo, status, versão; única por paciente/tipo/versão |
| `ficha_facial`, `ficha_corporal` | Detalhes escalares 1:1 |
| `ficha_opcoes` | Opções múltiplas por grupo, relação 1:N |
| `ficha_anexos` | Metadados e conteúdo binário de anexos |
| `mapa_marcacoes` | Vista anatômica, coordenadas e descrição |
| `medidas_corporais` | Perimetria/plicometria por região e etapa |
| `evolucoes` | Registros cronológicos |
| `tcle_aceites` | Aceite e imagem da assinatura, relação 1:1 |

Schema SQLite: `database/schema.sql:23-299`; equivalentes SQL Server: `database/scripts/002_create_tables.sql:8-281`; visão de resumo em `database/schema.sql:318-337` e `database/scripts/003_create_indexes_views.sql:32-49`. `database/schema.dbml` contém o modelo DBML. `database/schema.dbdiagram` é um arquivo JSON de configuração de visualização sem tabelas ou posições definidas, não schema executado pelo aplicativo.

## Persistência e consistência

- Chaves estrangeiras, restrições `CHECK`, unicidade e índices são definidos nos schemas.
- SQLite inicia transação `BEGIN IMMEDIATE`; SQL Server usa `sql.Transaction`.
- Campos simples usam tabela específica, opções e listas usam tabelas relacionadas; anexos e assinatura são BLOB/VARBINARY e trafegam em JSON como data URL.
- Versão é calculada como próxima versão para paciente e tipo. Rascunho pode ser atualizado; versão concluída é imutável pela API.
- Banco SQLite usa WAL e triggers para atualizar timestamps; scripts SQL Server atualizam timestamps na camada de aplicação e não definem os mesmos triggers.
- Inicialização SQL Server executa scripts numerados ao iniciar; não existe ferramenta formal de migração/versionamento de schema.

## ORM, seeds e divergências

**CONFIRMADO** — Não há ORM; SQL é escrito diretamente. Valores de filtro e payload são vinculados a parâmetros, e nomes dinâmicos de tabelas/colunas derivam das constantes por tipo de ficha.

`004_initial_data.sql` cria um aluno de apoio de forma idempotente. Os scripts `executar-migracoes.mjs` e `db:init` têm responsabilidades sobrepostas, mas o script chamado pelo pacote (`db:init`) é `server/src/init-db.ts`, que inicializa o SQLite; a rotina MSSQL é invocada na inicialização da API.

**RECOMENDAÇÃO** — Adotar migrações versionadas comuns para os dois dialetos, com validação explícita de schema, e revisar o fluxo de inicialização para que atualização de estrutura não dependa de reiniciar o serviço.
