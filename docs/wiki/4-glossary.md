# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](../../AGENTS.md)
- [eslint.config.mjs](../../eslint.config.mjs)
- [package.json](../../package.json)
- [src/app/globals.css](../../src/app/globals.css)
- [src/app/layout.tsx](../../src/app/layout.tsx)

</details>



## Purpose and Scope
This section defines the core codebase-specific terms, configuration files, frameworks, and tooling concepts used across the `portfolio-website` Next.js 16 application. It links high-level concepts and natural language names directly to their underlying code entities, configuration parameters, and file locations.

Sources: ``package.json:1-26``

---

## 1. Core Framework & Architecture Terms

### App Router
The modern file-system based routing mechanism built into Next.js 16. It leverages React Server Components (RSC) and the `src/app/` directory structure to handle layouts (`layout.tsx`), pages (`page.tsx`), and routing metadata.
- **Code Reference**: `src/app/layout.tsx` [`src/app/layout.tsx:20-33`](../../src/app/layout.tsx#L20-L33)

### AGENTS.md
A specialized rule definition file positioned at the repository root that overrides standard LLM training data expectations. It explicitly warns that Next.js 16 introduces breaking changes and mandates consulting local framework documentation inside `node_modules/next/dist/docs/` before writing code.
- **Code Reference**: `AGENTS.md` [`AGENTS.md:1-5`](../../AGENTS.md#L1-L5)

Sources: ``AGENTS.md:1-5`` ``src/app/layout.tsx:20-33``

---

## 2. Typography & Styling Terms

### Geist Fonts (`Geist` & `Geist_Mono`)
Variable font families loaded via `next/font/google` in the root layout to provide optimized typography with zero layout shift. They are assigned custom CSS variable names (`--font-geist-sans` and `--font-geist-mono`) injected into the HTML root element.
- **Code Reference**: `src/app/layout.tsx` [`src/app/layout.tsx:2-13`](../../src/app/layout.tsx#L2-L13)

### Tailwind CSS v4 `@theme inline`
A Tailwind CSS v4 CSS-first configuration directive used within `globals.css`. The `@theme inline` block maps native CSS custom properties (such as `--background`, `--foreground`, `--font-geist-sans`, and `--font-geist-mono`) directly to Tailwind design token utilities without requiring a separate JavaScript configuration file.
- **Code Reference**: `src/app/globals.css` [`src/app/globals.css:8-13`](../../src/app/globals.css#L8-L13)

Sources: ``src/app/globals.css:1-27`` ``src/app/layout.tsx:1-19``

---

## 3. Tooling & Static Analysis Terms

### ESLint Flat Config (`eslint.config.mjs`)
The modern configuration format for ESLint v9, replacing legacy rc files. In this repository, it combines configuration presets from `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`, while defining global exclusions for build outputs and environment declarations.
- **Code Reference**: `eslint.config.mjs` [`eslint.config.mjs:1-18`](../../eslint.config.mjs#L1-L18)

### Build Toolchain (SWC, Lightning CSS, Tailwind Oxide)
Underlying high-performance Rust-based compilers powering the build pipeline:
- **SWC**: Handles fast TypeScript/JavaScript transformation and bundling via Next.js (`package.json`).
- **Lightning CSS / Tailwind Oxide**: High-speed CSS processing engine powering Tailwind CSS v4 (`@tailwindcss/postcss` and `tailwindcss`).
- **Code Reference**: `package.json` [`package.json:11-25`](../../package.json#L11-L25)

Sources: ``eslint.config.mjs:1-18`` ``package.json:11-25``

---

## 4. Architecture Mapping Diagrams

### Diagram: Styling and Typography Entity Mapping
This diagram bridges natural language concepts (such as Theme Variables and Font Injection) to their exact code implementations in `src/app/globals.css` and `src/app/layout.tsx`.

```mermaid
graph TD
    NL_Theme["Natural Language: Theme Tokens"] --> Code_Globals["src/app/globals.css"]
    Code_Globals --> ThemeInline["@theme inline block src/app/globals.css:8-13"]
    
    NL_Font["Natural Language: Geist Fonts"] --> Code_Layout["src/app/layout.tsx"]
    Code_Layout --> FontImport["Geist and Geist_Mono src/app/layout.tsx:2-13"]
    FontImport --> RootHtml["RootLayout HTML Class Injection src/app/layout.tsx:26-29"]
```

Sources: ``src/app/globals.css:8-13`` ``src/app/layout.tsx:2-13`` ``src/app/layout.tsx:26-29``

### Diagram: Tooling and Build Configuration Entity Mapping
This diagram maps abstract tooling concepts (Linting Configuration and AI Guardrails) to their concrete repository configuration files (`eslint.config.mjs` and `AGENTS.md`).

```mermaid
graph TD
    NL_Lint["Natural Language: ESLint Flat Config"] --> Code_LintFile["eslint.config.mjs"]
    Code_LintFile --> LintDef["defineConfig with nextVitals and nextTs eslint.config.mjs:1-16"]
    
    NL_AI["Natural Language: AI Agent Rules"] --> Code_AgentFile["AGENTS.md"]
    Code_AgentFile --> AgentRules["nextjs-agent-rules block AGENTS.md:1-5"]
```

Sources: ``eslint.config.mjs:1-16`` ``AGENTS.md:1-5``

---

[← 3.2 Linting & Dependency Management](./3.2-linting-and-dependency-management.md) | [Wiki Home](./README.md)
