# Build & Tooling Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [eslint.config.mjs](../../eslint.config.mjs)
- [next.config.ts](../../next.config.ts)
- [tsconfig.json](../../tsconfig.json)

</details>



This section provides a high-level overview of the build, compilation, static analysis, and dependency management configuration files that govern the portfolio application. The tooling setup integrates Next.js 16, TypeScript 5, and ESLint v9 to ensure type safety, adherence to code quality standards, and optimized production builds.

Sources: `next.config.ts:1-7`, `tsconfig.json:1-34`, `eslint.config.mjs:1-18`

```mermaid
graph TD
    NC["next.config.ts"] --> NX["Next.js Compiler"]
    TC["tsconfig.json"] --> TSC["TypeScript Compiler"]
    EC["eslint.config.mjs"] --> ES["ESLint Flat Config"]
    NX --> OUT["Build Artifacts"]
    TSC --> OUT
    ES --> OUT
```
Sources: `next.config.ts:1-7`, `tsconfig.json:1-34`, `eslint.config.mjs:1-18`

---

## 3.1 Next.js & TypeScript Configuration

The compilation and framework behavior are primarily defined by the typed Next.js configuration entrypoint `next.config.ts` [`next.config.ts:1-7`](../../next.config.ts#L1-L7) and the strict TypeScript compiler options in `tsconfig.json` [`tsconfig.json:1-34`](../../tsconfig.json#L1-L34). These files establish strict type-checking, module resolution strategies, path aliases (`@/*`), and incremental build caching.

For details, see [Next.js & TypeScript Configuration](./3.1-next-js-and-typescript-configuration.md).

Sources: `next.config.ts:1-7`, `tsconfig.json:1-34`

---

## 3.2 Linting & Dependency Management

Static analysis and code style rules are controlled by the ESLint v9 flat configuration (`eslint.config.mjs`) [`eslint.config.mjs:1-18`](../../eslint.config.mjs#L1-L18), which incorporates core web vitals and TypeScript presets while managing global ignore paths. Dependency resolution and optimized bundling tools (such as SWC, Lightning CSS, and Tailwind Oxide) are managed via package manifests.

For details, see [Linting & Dependency Management](./3.2-linting-and-dependency-management.md).

Sources: `eslint.config.mjs:1-18`

```mermaid
graph LR
    subgraph "Configuration Entities"
        nc["nextConfig"]
        tc["compilerOptions"]
        ec["eslintConfig"]
    end
    subgraph "Codebase Targets"
        app["src/app/"]
        lib["src/lib/"]
    end
    nc --> app
    tc --> app
    tc --> lib
    ec --> app
    ec --> lib
```
Sources: `next.config.ts:3-5`, `tsconfig.json:2-24`, `eslint.config.mjs:5-16`

---

[← 2.2 Styling & Static Assets](./2.2-styling-and-static-assets.md) | [Wiki Home](./README.md) | [3.1 Next.js & TypeScript Configuration →](./3.1-next-js-and-typescript-configuration.md)
