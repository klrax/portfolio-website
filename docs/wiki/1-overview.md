# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](../../README.md)
- [package.json](../../package.json)

</details>



The `portfolio-website` is a high-performance web application built with modern frontend primitives [package.json:1-26]. Designed around the Next.js App Router paradigm, it leverages Next.js 16 [package.json:12-12], React 19 [package.json:13-13], TypeScript 5 [package.json:24-24], and Tailwind CSS v4 [package.json:23-23] to deliver a rapid, accessible user interface optimized for deployment on Vercel [README.md:32-37].

```mermaid
graph TD
    sub:App["portfolio-website"] --> NextJS["next: 16.2.12"]
    sub:App --> React["react: 19.2.4"]
    sub:App --> Tailwind["tailwindcss: ^4"]
    sub:App --> TS["typescript: ^5"]
    
    NextJS --> ScriptDev["npm run dev"]
    NextJS --> ScriptBuild["npm run build"]
    NextJS --> ScriptLint["npm run lint"]
    
    style sub:App fill:none,stroke:#000,stroke-width:2px
    style NextJS fill:none,stroke:#000,stroke-width:1px
    style React fill:none,stroke:#000,stroke-width:1px
    style Tailwind fill:none,stroke:#000,stroke-width:1px
    style TS fill:none,stroke:#000,stroke-width:1px
```
*Sources: [`package.json:1-26`](../../package.json#L1-L26)*

---

## 1.1. Getting Started & Workflow

The development workflow is orchestrated through standard npm scripts defined in `package.json` [package.json:5-10]. Local setup requires installing dependencies and initiating the development server via `next dev` [package.json:6-6], making the application accessible locally [README.md:5-17]. Version control exclusions and Vercel deployment targets dictate the continuous integration boundary.

For details, see [Getting Started & Workflow](./1.1-getting-started-and-workflow.md).

*Sources: [`README.md:1-36`](../../README.md#L1-L36), [package.json:5-10]*

---

## 1.2. Agent & Developer Guidelines

Repository maintenance and AI-assisted development are governed by specific instruction files (`CLAUDE.md`, `AGENTS.md`) placed at the workspace root. These guidelines mandate strict compliance with framework specifications, including consulting local Next.js documentation files stored inside `node_modules/next/dist/docs/` during feature implementation.

For details, see [Agent & Developer Guidelines](./1.2-agent-and-developer-guidelines.md).

*Sources: [`README.md:23-30`](../../README.md#L23-L30), [package.json:11-15]*

---

[Wiki Home](./README.md) | [1.1 Getting Started & Workflow →](./1.1-getting-started-and-workflow.md)
