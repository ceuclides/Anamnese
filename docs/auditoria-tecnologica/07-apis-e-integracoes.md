# 07. APIs e integrações

## API própria

A aplicação expõe API HTTP REST com JSON. Os endpoints e contratos estão em [Back-end](05-backend.md); o cliente usa `fetch`, timeout de seis segundos e distingue erro HTTP de API indisponível (`src/services/api.ts:1-74`, `src/services/config.ts:1-16`).

As operações observadas pelo cliente são:

1. `GET /fichas/ultima?cpf=...&tipo=...` para recuperar a ficha mais recente.
2. `POST /fichas` para criar versão.
3. `PUT /fichas/:id` para atualizar rascunho.
4. `GET /health` para checar disponibilidade durante sincronização.

O backend também oferece `GET /fichas` e `GET /fichas/:id`, embora o fluxo principal do cliente não os invoque. O formato trocado é JSON; binários de anexos e assinaturas são data URLs Base64 no payload, convertidos para BLOB/VARBINARY na persistência.

## Integrações externas e infraestrutura conectada

| Serviço | Evidência | Uso confirmado |
| --- | --- | --- |
| GitHub Pages | `.github/workflows/deploy-pages.yml:1-46` | Hospedagem de artefato estático, configurada no pipeline |
| GitHub Actions | Mesmo workflow | Checkout, setup de pnpm/Node, typecheck, build e deploy |
| Microsoft SQL Server | `mssql` e scripts `database/scripts/` | Banco configurado; conectividade real não testada |
| Figma static assets | `src/styles/fonts.css:1-47` | Download remoto de fontes/iconografia |
| Figma Make/Code Layers | `.figma/make/*`, `.figma/README.md` | Scripts auxiliares de dev/deploy/preview |

Não foram encontrados clientes de APIs de terceiros, GraphQL, webhooks, OAuth, armazenamento cloud de arquivos, telemetria ou chamadas de negócio para Figma. A configuração de `VITE_API_URL` pode apontar para qualquer API acessível, mas o endereço concreto não está versionado (`src/services/config.ts:1-16`, `.github/workflows/deploy-pages.yml:30-33`).

## CORS e implantação do front-end

CORS é implementado manualmente e permite `*` por padrão, configurável por `CORS_ORIGINS` (`server/src/config.ts:56-60`, `server/src/index.ts:43-54`). Isso controla política de navegador; não autentica usuários nem serviços.

Em desenvolvimento, o proxy Vite encaminha `/api` para a API local. No build, `VITE_API_URL` é incorporada ao front-end; sem ela, o cliente define API como não configurada e passa a usar armazenamento do navegador (`vite.config.ts:54-58`, `src/services/config.ts:7-13`, `src/services/fichas.ts:25-55`).

**NÃO VERIFICADO** — Não há configuração versionada indicando uma API hospedada para o bundle público. Uma URL interna/local não seria, por si só, alcançável por visitantes do Pages.
