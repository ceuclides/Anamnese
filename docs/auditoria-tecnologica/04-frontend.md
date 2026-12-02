# 04. Front-end

## Aplicação e navegação

**CONFIRMADO** — `src/main.tsx` monta a árvore com `createRoot` e `StrictMode`. `src/App.tsx` escolhe entre `FichaFacial` e `FichaCorporal` pelo hash (`#/facial`, `#/corporal`), sem router externo (`src/main.tsx:1-14`, `src/App.tsx:1-30`). `index.html` define idioma `pt-BR`, viewport e ponto de montagem.

As páginas compartilham `PaginaFicha` e componentes comuns; definições declarativas em `shared/constants/facial.ts`, `shared/constants/corporal.ts` e `shared/forms.ts` conduzem renderização dos campos. `COLUNAS_POR_TIPO` também traduz esses campos para colunas de persistência (`shared/forms.ts:1-132`, `shared/constants/schema.ts:1-18`).

## Estado e comunicação

`useFicha` mantém valores, pendências, referência da ficha, origem, carregamento, salvamento e sinalização de alterações; `FichaContext` distribui as ações pelos componentes. O serviço de fichas tenta primeiro a API e usa armazenamento local apenas quando a API não responde. A sincronização de registros pendentes é tentada antes de carregar a última ficha (`src/hooks/useFicha.ts:160-291`, `src/hooks/FichaContext.tsx:1-10`, `src/services/fichas.ts:25-72`).

Não há Redux, Zustand ou outra biblioteca de estado declarada. A navegação é hash-based e a persistência offline usa `localStorage`, não um banco local estruturado.

## Interface, responsividade e acessibilidade

- CSS próprio: `tokens.css`, `base.css`, `layout.css`, `components.css`, `fonts.css`; não há framework CSS identificado.
- Regras de responsividade em larguras de 1199, 1023 e 767 px no layout, e até 479 px nos componentes (`src/styles/layout.css:599-775`, `src/styles/components.css:1143-1179`).
- Há estilos para impressão em `src/styles/layout.css` e preferência por movimento reduzido em `src/styles/base.css:80-90`.
- Existem `<main>`, `<nav>`, `<section>`, rótulos associados, `fieldset`/`legend`, estado `aria-*`, região viva para avisos e foco visível (`src/pages/PaginaFicha.tsx:93-130`, `src/components/form/Campo.tsx:13-31`, `src/components/Avisos.tsx:35-45`, `src/styles/base.css:41-89`).
- **Oportunidade** — a assinatura é desenhada no `canvas`; embora tenha `role="img"` e rótulo, a interação de desenho não oferece alternativa equivalente de teclado observável em `Assinatura.tsx`.
- **Oportunidade** — realizar avaliação automatizada e manual de WCAG/teclado/leitor de tela; evidências de alguns atributos ARIA não demonstram conformidade total.

## Recursos visuais e arquivos

Os mapas anatômicos e demais imagens estão em `public/assets/` e são referenciados pelo bundle. Rubik, Noto Sans e Material Symbols são carregados por URLs de `static.figma.com` (`src/styles/fonts.css:1-47`), portanto o uso das fontes depende de rede externa. Não foram encontrados imports de biblioteca de ícones; `Icone.tsx` renderiza nomes como texto usando a fonte Material Symbols.

Anexos aceitos pela interface são PDF e imagens, lidos com `FileReader` como data URL, com limite declarado de 5 MiB por arquivo (`shared/constants/common.ts:121-122`, `src/components/secoes/Anexos.tsx:8-37`). O conteúdo acompanha o JSON e é armazenado no banco como binário.

## Tecnologias e versão

React e React DOM `^19.3.1`; TypeScript `^7.0.2`; Vite `^8.3.8`; plugin React `^6.3.0`. Versões exatas declaradas e resolvidas estão em `package.json:18-30` e `package-lock.json`; ressalva do lock pnpm em [dependências](10-dependencias-e-compatibilidade.md).
