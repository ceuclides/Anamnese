# 13. Glossário tecnológico

| Termo | Explicação neste projeto |
| --- | --- |
| API | Interface HTTP usada pela SPA para ler e salvar fichas. |
| SPA | Aplicação de página única; React troca a tela da ficha sem carregar outro documento HTML. |
| Hash routing | Navegação feita pela parte `#` da URL, usada para escolher ficha facial ou corporal. |
| TypeScript | JavaScript com tipos estáticos; utilizado no cliente, servidor e contratos. |
| React Context / Hook | Mecanismos React usados para compartilhar e encapsular o estado da ficha. |
| Vite | Servidor de desenvolvimento e ferramenta de build do front-end. |
| Node.js | Runtime JavaScript que executa a API e scripts. |
| `node:http` | Módulo nativo do Node usado para receber requisições HTTP. |
| REST | Estilo da API que associa recursos a caminhos e métodos como GET, POST e PUT. |
| JSON | Formato de texto usado para transportar ficha e resposta da API. |
| CORS | Política de navegador que controla quais origens podem ler respostas; não é autenticação. |
| SQL | Linguagem de consulta e definição dos bancos relacionais. |
| T-SQL | Dialeto SQL usado pelos scripts Microsoft SQL Server. |
| SQLite | Banco relacional em arquivo, acessado pelo módulo nativo `node:sqlite`. |
| SQL Server | SGBD Microsoft configurado como persistência padrão da API. |
| Driver | Biblioteca que conecta a aplicação a um SGBD; `mssql` conecta ao SQL Server. |
| Pool de conexões | Conjunto reutilizável de conexões com o banco, configurado no adaptador MSSQL. |
| ORM | Camada que mapeia objetos para tabelas; não foi encontrado ORM no projeto. |
| Transação | Grupo de alterações que confirma em conjunto ou sofre rollback em erro. |
| Chave estrangeira | Restrição que vincula registros relacionados entre tabelas. |
| Índice | Estrutura que auxilia consultas; há índices para fichas e registros relacionados. |
| View | Consulta nomeada que resume dados; `vw_fichas_resumo` junta ficha, paciente e aluno. |
| BLOB / `VARBINARY` | Colunas de conteúdo binário usadas para anexos e assinatura. |
| `localStorage` | Armazenamento persistente do navegador, usado para rascunho offline. |
| Fallback | Caminho alternativo ativado quando uma dependência principal está indisponível. |
| Lockfile | Arquivo com versões exatas resolvidas das dependências; há pnpm e npm lockfiles. |
| CI/CD | Automação de integração/entrega; GitHub Actions faz typecheck, build e deploy do front-end. |
| GitHub Pages | Hospedagem estática configurada para os arquivos do build. |
| Docker Compose | Configuração que declara serviços e volumes; neste repo declara SQL Server. |
| Variável de ambiente | Configuração externa ao código, como porta, conexão DB e URL da API. |
| TCLE | Termo de Consentimento Livre e Esclarecido exibido no formulário e registrado com aceite/assinatura. |
| IMC | Índice calculado como peso dividido pela estatura ao quadrado. |
| RCQ | Relação cintura/quadril calculada a partir das medidas corporais. |
| Data URL | Representação de conteúdo, inclusive Base64, usada aqui para transportar imagem/arquivo em JSON. |
