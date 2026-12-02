# Capitulo 2 - Modelagem de dados

## Visao geral

O modelo relacional representa alunos, pacientes e versoes de fichas clinicas. A tabela `fichas` concentra o cabecalho compartilhado; `ficha_facial` e `ficha_corporal` sao extensoes exclusivas 1:1. Opcoes, anexos, marcacoes, medidas, evolucoes e TCLE sao entidades relacionadas 1:N ou 1:1 com `fichas`.

Os 11 nomes confirmados no DDL SQL Server sao:

`alunos`, `pacientes`, `fichas`, `ficha_facial`, `ficha_corporal`, `ficha_opcoes`, `ficha_anexos`, `mapa_marcacoes`, `medidas_corporais`, `evolucoes` e `tcle_aceites`.

Essa lista esta definida em `database/scripts/002_create_tables.sql:9-278`.

## DER

```mermaid
erDiagram
    ALUNOS ||--o{ FICHAS : registra
    PACIENTES ||--o{ FICHAS : recebe
    FICHAS ||--o| FICHA_FACIAL : detalha
    FICHAS ||--o| FICHA_CORPORAL : detalha
    FICHAS ||--o{ FICHA_OPCOES : possui
    FICHAS ||--o{ FICHA_ANEXOS : possui
    FICHAS ||--o{ MAPA_MARCACOES : possui
    FICHAS ||--o{ MEDIDAS_CORPORAIS : possui
    FICHAS ||--o{ EVOLUCOES : possui
    FICHAS ||--o| TCLE_ACEITES : possui

    ALUNOS {
        int id PK
        nvarchar nome
        nvarchar email UK
        datetime2 criado_em
    }
    PACIENTES {
        int id PK
        nvarchar cpf UK
        nvarchar nome
    }
    FICHAS {
        int id PK
        int paciente_id FK
        int aluno_id FK
        nvarchar tipo
        int versao
        nvarchar status
    }
```

## Entidades principais

| Entidade | PK | FKs | Cardinalidade |
|---|---|---|---|
| `alunos` | `id IDENTITY` | - | 1:N com `fichas` |
| `pacientes` | `id IDENTITY` | - | 1:N com `fichas` |
| `fichas` | `id IDENTITY` | `paciente_id`, `aluno_id` | N:1 para paciente/aluno |
| `ficha_facial` | `ficha_id` | `fichas.id` | 1:1 |
| `ficha_corporal` | `ficha_id` | `fichas.id` | 1:1 |
| `ficha_opcoes` | `id IDENTITY` | `fichas.id` | N:1 |
| `ficha_anexos` | `id IDENTITY` | `fichas.id` | N:1 |
| `mapa_marcacoes` | `id IDENTITY` | `fichas.id` | N:1 |
| `medidas_corporais` | `id IDENTITY` | `fichas.id` | N:1 |
| `evolucoes` | `id IDENTITY` | `fichas.id` | N:1 |
| `tcle_aceites` | `ficha_id` | `fichas.id` | 1:1 |

As relacoes SQL Server usam `ON DELETE CASCADE` nas tabelas dependentes de `fichas`; o schema SQLite usa `ON DELETE CASCADE` para os filhos e `ON DELETE RESTRICT` no cabecalho em `database/schema.sql:23-53`.

## Tipos e restricoes SQL Server

O script usa `INT`, `IDENTITY`, `NVARCHAR`, `NVARCHAR(MAX)`, `TINYINT`, `DATETIME2`, `FLOAT` e `VARBINARY(MAX)`.

- `alunos.email` e `pacientes.cpf` sao unicos.
- `fichas` combina unicidade entre paciente, tipo e versao.
- Tipo aceita apenas `facial` ou `corporal`.
- Status aceita `rascunho` ou `concluida`.
- Valores booleanos sao representados por `TINYINT` com check 0/1.
- Campos clinicos numericos possuem checks de faixa.
- Filhos sao cascadedos na exclusao da ficha.
- Datas historicas sao mantidas como `NVARCHAR` em varios campos; apenas auditoria usa `DATETIME2`.

Exemplos de constraints em `database/scripts/002_create_tables.sql:15-63`, `database/scripts/002_create_tables.sql:68-90` e `database/scripts/002_create_tables.sql:182-278`.

## Normalizacao

O modelo esta majoritariamente normalizado:

- entidade e atributos pessoais separados em `pacientes`;
- responsavel separado em `alunos`;
- cabecalho compartilhado separado das extensoes por tipo;
- dados repetitivos mantidos em tabelas filhas;
- opcoes de escolha armazenadas como grupo/opcao em vez de muitas colunas booleanas.

Nao foram identificadas tabelas de associacao N:N; a relacao varias entidades depende diretamente de `fichas`. O modelo nao aparenta estar desnormalizado fisicamente, exceto pela view `vw_fichas_resumo`, que consolida dados para leitura.
