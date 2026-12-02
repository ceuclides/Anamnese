# 10. Dependências e compatibilidade

## Requisitos e versões declaradas

`package.json` define Node.js `>=22.18`, módulos ES e pnpm `10.34.3`. CI escolhe Node `22` sem patch fixado. O código executa arquivos `.ts` diretamente via Node e importa `node:sqlite`; requer uma versão de Node que suporte esse fluxo e o módulo SQLite nativo. O projeto não declara runtime TypeScript como `tsx`/`ts-node`.

### Dependências diretas

Versões abaixo: faixa declarada em `package.json` e versão selecionada no lock npm. O sinal `^` permite atualização dentro da faixa sem mudança de major; a instalação congelada deve respeitar lockfile.

| Pacote | Declarado / resolvido | Finalidade e camada | Origem |
| --- | --- | --- | --- |
| `react` | `^19.3.1` / `19.3.1` | UI, front-end | `dependencies` |
| `react-dom` | `^19.3.1` / `19.3.1` | Renderização DOM, front-end | `dependencies` |
| `mssql` | `^12.8.1` / `12.8.1` | Driver de SQL Server, servidor | `dependencies` |
| `@types/mssql` | `^12.3.1` / `12.3.1` | Tipos de desenvolvimento/compilação para `mssql`; não é driver runtime | `dependencies` (declarado nesse grupo) |
| `typescript` | `^7.0.2` / `7.0.2` | Typecheck, compilação/toolchain | `devDependencies` |
| `vite` | `^8.3.8` / `8.3.8` | Servidor e bundler | `devDependencies` |
| `@vitejs/plugin-react` | `^6.3.0` / `6.3.0` | Integração React/Vite | `devDependencies` |
| `@types/node` | `^26.6.10` / `26.6.10` | Declarações Node para typecheck | `devDependencies` |
| `@types/react` | `^19.3.3` / `19.3.3` | Declarações React | `devDependencies` |
| `@types/react-dom` | `^19.3.0` / `19.3.0` | Declarações React DOM | `devDependencies` |

Fonte das faixas: `package.json:18-30`; resoluções npm: `package-lock.json` (lockfile v3). O backend importa módulos nativos do Node; não há dependência direta para SQLite, HTTP, fetch, UI de testes, lint ou formatação.

## Lockfiles e inconsistência

Há dois lockfiles versionados: `pnpm-lock.yaml` (formato 9) e `package-lock.json` (formato 3). `package.json` escolhe pnpm, o workflow instala com pnpm e `--frozen-lockfile`. Porém o importer raiz do pnpm lock lista React/React DOM e dependências de build, mas omite `mssql` e `@types/mssql`, apesar de estarem no manifest. A inconsistência é **CONFIRMADA** pela leitura estática (`package.json:18-20`, `pnpm-lock.yaml:8-35`); possível falha no CI é **PROVÁVEL**, não foi executada. O lock npm contém as duas dependências.

O lock npm contém 148 entradas `node_modules` (incluindo pacotes opcionais específicos de plataforma); dez são diretas e as demais aparecem como dependências transitivas. A lista a seguir é o inventário resolvido do `package-lock.json`; a inclusão ali não demonstra que o aplicativo importe ou use cada pacote em runtime.

### Dependências transitivas do lock npm

| Grupo e função provável | Pacotes e versões bloqueadas |
| --- | --- |
| SQL Server/Tedious, Azure SDK, autenticação auxiliar e utilitários de rede/bytes | `@azure-rest/core-client@2.9.0`, `@azure/abort-controller@2.2.0`, `@azure/core-auth@1.11.0`, `@azure/core-client@1.11.2`, `@azure/core-lro@2.7.2`, `@azure/core-paging@1.7.0`, `@azure/core-process@1.0.0`, `@azure/core-rest-pipeline@1.25.1`, `@azure/core-tracing@1.4.0`, `@azure/core-util@1.14.0`, `@azure/identity@4.14.1`, `@azure/keyvault-common@2.1.1`, `@azure/keyvault-keys@4.11.0`, `@azure/logger@1.4.0`, `@azure/msal-browser@5.30.0`, `@azure/msal-common@16.17.0`, `@azure/msal-node@7.2.3`, `@typespec/ts-http-runtime@0.3.11`, `@tediousjs/connection-string@1.1.3`, `tedious@20.4.3`, `tarn@3.1.2`, `native-duplexpair@1.0.0`, `readable-stream@4.8.0`, `@types/readable-stream@4.0.25`, `abort-controller@3.0.0`, `agent-base@7.1.4`, `http-proxy-agent@7.0.2`, `https-proxy-agent@7.0.6`, `base64-js@1.5.1`, `bl@6.1.6`, `buffer@6.0.3`, `buffer-equal-constant-time@1.0.1`, `event-target-shim@5.0.1`, `events@3.3.0`, `ieee754@1.2.1`, `inherits@2.0.4`, `process@0.11.10`, `safe-buffer@5.2.1`, `safer-buffer@2.1.2`, `string_decoder@1.3.0`, `iconv-lite@0.7.3`, `js-md4@0.3.2`, `jsonwebtoken@9.0.3`, `jwa@2.0.1`, `jws@4.0.1`, `ecdsa-sig-formatter@1.0.11`, `lodash.includes@4.3.0`, `lodash.isboolean@3.0.3`, `lodash.isinteger@4.0.4`, `lodash.isnumber@3.0.3`, `lodash.isplainobject@4.0.6`, `lodash.isstring@4.0.1`, `lodash.once@4.1.1`, `ms@2.1.3`, `debug@4.4.3`, `commander@11.1.0`, `semver@7.8.6`, `tslib@2.9.1` |
| Vite/Rolldown, CSS, globbing e utilitários de build | `@emnapi/core@2.0.0-beta.2`, `@emnapi/runtime@2.0.0-beta.2`, `@emnapi/wasi-threads@2.2.0`, `@napi-rs/wasm-runtime@1.2.6`, `@oxc-project/types@0.156.0`, `@rolldown/pluginutils@1.1.1`, `@tybys/wasm-util@0.10.5`, `rolldown@1.2.19`, `lightningcss@1.33.0`, `postcss@8.5.33`, `source-map-js@1.2.4`, `fdir@6.5.0`, `tinyglobby@0.2.17`, `picomatch@4.0.7`, `picocolors@1.1.1`, `nanoid@3.3.20`, `open@11.0.4`, `default-browser@5.5.1`, `default-browser-id@5.0.1`, `bundle-name@4.1.1`, `define-lazy-prop@3.0.0`, `is-docker@3.0.0`, `is-in-ssh@1.0.0`, `is-inside-container@1.0.0`, `is-wsl@3.1.1`, `run-applescript@7.1.0`, `powershell-utils@0.2.1`, `wsl-utils@1.0.1`, `fsevents@2.3.3` |
| Tipos, React/DOM e pacotes de plataforma TypeScript | `csstype@3.2.4`, `scheduler@0.28.0`, `undici-types@8.9.0`, `@typescript/typescript-aix-ppc64@7.0.2`, `@typescript/typescript-darwin-arm64@7.0.2`, `@typescript/typescript-darwin-x64@7.0.2`, `@typescript/typescript-freebsd-arm64@7.0.2`, `@typescript/typescript-freebsd-x64@7.0.2`, `@typescript/typescript-linux-arm@7.0.2`, `@typescript/typescript-linux-arm64@7.0.2`, `@typescript/typescript-linux-loong64@7.0.2`, `@typescript/typescript-linux-mips64el@7.0.2`, `@typescript/typescript-linux-ppc64@7.0.2`, `@typescript/typescript-linux-riscv64@7.0.2`, `@typescript/typescript-linux-s390x@7.0.2`, `@typescript/typescript-linux-x64@7.0.2`, `@typescript/typescript-netbsd-arm64@7.0.2`, `@typescript/typescript-netbsd-x64@7.0.2`, `@typescript/typescript-openbsd-arm64@7.0.2`, `@typescript/typescript-openbsd-x64@7.0.2`, `@typescript/typescript-sunos-x64@7.0.2`, `@typescript/typescript-win32-arm64@7.0.2`, `@typescript/typescript-win32-x64@7.0.2` |
| Binários opcionais por plataforma (Rolldown/Lightning CSS) | `@rolldown/binding-android-arm-eabi@1.2.19`, `@rolldown/binding-android-arm64@1.2.19`, `@rolldown/binding-darwin-arm64@1.2.19`, `@rolldown/binding-darwin-x64@1.2.19`, `@rolldown/binding-freebsd-x64@1.2.19`, `@rolldown/binding-linux-arm-gnueabihf@1.2.19`, `@rolldown/binding-linux-arm64-gnu@1.2.19`, `@rolldown/binding-linux-arm64-musl@1.2.19`, `@rolldown/binding-linux-ppc64-gnu@1.2.19`, `@rolldown/binding-linux-s390x-gnu@1.2.19`, `@rolldown/binding-linux-x64-gnu@1.2.19`, `@rolldown/binding-linux-x64-musl@1.2.19`, `@rolldown/binding-openharmony-arm64@1.2.19`, `@rolldown/binding-wasm32-wasi@1.2.19`, `@rolldown/binding-win32-arm64-msvc@1.2.19`, `@rolldown/binding-win32-x64-msvc@1.2.19`, `detect-libc@2.1.2`, `lightningcss-android-arm64@1.33.0`, `lightningcss-darwin-arm64@1.33.0`, `lightningcss-darwin-x64@1.33.0`, `lightningcss-freebsd-x64@1.33.0`, `lightningcss-linux-arm-gnueabihf@1.33.0`, `lightningcss-linux-arm64-gnu@1.33.0`, `lightningcss-linux-arm64-musl@1.33.0`, `lightningcss-linux-x64-gnu@1.33.0`, `lightningcss-linux-x64-musl@1.33.0`, `lightningcss-win32-arm64-msvc@1.33.0`, `lightningcss-win32-x64-msvc@1.33.0` |

Os nomes/versões dessa tabela vêm do lock npm. Algumas são opcionais, ferramentas de build ou dependências internas do driver; não são importadas diretamente pela aplicação. Nenhuma avaliação de vulnerabilidade ou comparação com versões publicadas atualmente foi realizada.

## Compatibilidade e redundâncias

- `package.json` exige Node `>=22.18`, mas CI seleciona somente major `22`; validar o patch/runtime exato em pipeline.
- O driver MSSQL está instalado; SQLite é embutido no Node, não pacote npm.
- Dois lockfiles são redundantes e atualmente inconsistentes com o manifest/importer; eleger um gerenciador e regenerar o lock correto é **RECOMENDAÇÃO**, fora do escopo desta documentação.
- Atualização/obsolescência não foi determinada contra registry, por restrição de auditoria estática.
