# 09. Segurança

> Esta seção é uma avaliação estática das superfícies visíveis, não certificação de segurança, revisão de vulnerabilidades de dependências ou comprovação de implantação. Valores de credenciais não são reproduzidos.

## Controles observados

- Payload de gravação é validado no servidor antes da persistência; há teto de corpo JSON configurável (padrão 30 MiB) e JSON inválido recebe 400 (`server/src/index.ts:61-77`, `server/src/validacao.ts:13-53`).
- Valores SQL são vinculados como parâmetros nas consultas. Tabelas/colunas escolhidas dinamicamente são mapeadas por tipos de ficha e constantes (`server/src/fichas.ts:61-120`, `server/src/fichas-mssql.ts:69-120`).
- Há integridade relacional, restrições `CHECK`, transações e rejeição de edição de versões concluídas (`database/schema.sql:56-72`, `server/src/fichas.ts:186-224`, `server/src/fichas-mssql.ts:285-349`).
- `.gitignore` ignora arquivos `.env*` e bancos SQLite locais; isso reduz a chance de rastreamento acidental, mas não remove segredos já embutidos em outros arquivos.

## Lacunas e riscos confirmados

1. **Sem autenticação/autorização:** nenhuma rota exige identidade, sessão, token ou permissão; operações permitem consultar/criar/alterar por ID. Dados de saúde e identificação tornam isso inadequado para exposição pública sem camada de acesso (`server/src/index.ts:88-134`).
2. **CORS aberto por padrão:** `CORS_ORIGINS` assume `*` (`server/src/config.ts:56-60`). CORS não é controle de acesso e, sozinho, não impede clientes não-browser.
3. **Credenciais embutidas:** o script `database/scripts/executar-migracoes.mjs:8-14` contém credencial de banco no fonte. `docker-compose.yml:8` possui valor fallback para senha de `sa`. Esta auditoria não repete os valores; devem ser rotacionados se reais e removidos/substituídos por mecanismo seguro.
4. **TLS SQL opcional e certificado confiado:** `DB_ENCRYPT` assume falso e `DB_TRUST_SERVER_CERTIFICATE` assume confiar no certificado (`server/src/config.ts:40-43`). Adequar para o ambiente e validar certificados em produção.
5. **Dados locais sem proteção de aplicação:** rascunhos offline, anexos e assinaturas ficam serializados em `localStorage`, acessível ao contexto da origem; não há criptografia de aplicação nem política de expiração observada (`src/services/armazenamentoLocal.ts:16-29`).
6. **Dados de exemplo embutidos no bundle:** cadastro inicial de paciente/aluno está em `shared/constants/common.ts`; confirmar que todos os valores são sintéticos antes de publicar (`shared/constants/common.ts:1-50`).
7. **Fontes de terceiros:** fontes são requisitadas de `static.figma.com` (`src/styles/fonts.css:1-47`); não há política CSP observada nos arquivos rastreados.

## Controles não encontrados / não comprovados

Não foram identificados hash de senha, sessão, OAuth/JWT aplicado à API, autorização por papel, proteção CSRF, rate limiting, auditoria imutável, criptografia explícita de arquivos/dados em repouso, política de retenção/expurgo ou configuração de headers de segurança. A ausência na árvore consultada não prova ausência em proxy/infraestrutura externa. Password hashing não é aplicável ao fluxo atual porque não existe autenticação de usuário.

Uploads verificam tipo aceito no atributo HTML e tamanho por arquivo no cliente; a API recebe data URL e não repete esses limites de tamanho/tipo para cada anexo. O limite total do request não substitui validação de arquivo no servidor (`src/components/secoes/Anexos.tsx:19-37`, `server/src/index.ts:61-77`, `server/src/fichas.ts:32-39`).

## Recomendações prioritárias

- **RECOMENDAÇÃO — Bloqueador de publicação:** colocar autenticação/autorização na API e limitar rede/rotas antes de disponibilizar dados clínicos.
- **RECOMENDAÇÃO:** remover segredos hardcoded, rotacioná-los se houver valor real, usar segredo externo e usuário SQL de privilégio mínimo.
- **RECOMENDAÇÃO:** restringir CORS às origens legítimas; configurar TLS com validação correta do certificado.
- **RECOMENDAÇÃO:** definir política de armazenamento seguro, retenção e sincronização para `localStorage`, anexos e assinaturas; revisar o que é enviado ao Pages.
- **RECOMENDAÇÃO:** validar tamanho, MIME e conteúdo dos uploads no servidor; revisar limites agregados e proteção contra abuso.
- **RECOMENDAÇÃO:** configurar CSP e demais headers no serviço de hospedagem/API, e avaliar self-host de fontes.
