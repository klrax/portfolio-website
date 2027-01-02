# portfolio-website — Documentation

Personal developer portfolio built with **Next.js 16** (App Router), **React 19**, **TypeScript 5**, and **Tailwind CSS v4**, configured for Vercel deployment.

## Architecture

```mermaid
graph LR
    Layout["src/app/layout.tsx<br/>Geist fonts & metadata"] --> Page["src/app/page.tsx<br/>Landing page"]
    CSS["src/app/globals.css<br/>Tailwind v4 & theme vars"] --> Layout
    PostCSS["postcss.config.mjs<br/>@tailwindcss/postcss"] --> CSS
    Assets["public/*.svg"] --> Page
```

## Quick Start

```bash
npm install
npm run dev      # Start dev server (http://localhost:3000)
npm run build    # Production build (next build)
npm run start    # Serve production build
npm run lint     # ESLint 9 flat config check
```

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| [`src/app/layout.tsx`](../../src/app/layout.tsx) | Root layout, metadata, and Geist Sans/Mono font loading |
| [`src/app/page.tsx`](../../src/app/page.tsx) | Home page route (`/`) |
| [`src/app/globals.css`](../../src/app/globals.css) | Tailwind v4 `@import "tailwindcss"`, `@theme inline` tokens, and `prefers-color-scheme: dark` overrides |
| [`postcss.config.mjs`](../../postcss.config.mjs) | Registers `@tailwindcss/postcss` |
| [`next.config.ts`](../../next.config.ts) | Next.js configuration |
| [`eslint.config.mjs`](../../eslint.config.mjs) | ESLint 9 flat config using `eslint-config-next` |
| [`tsconfig.json`](../../tsconfig.json) | TypeScript strict config with `@/*` path alias to `./src/*` |
| [`public/`](../../public) | Static SVG assets (`next.svg`, `vercel.svg`, `globe.svg`, `file.svg`, `window.svg`) |
| [`AGENTS.md`](../../AGENTS.md) / [`CLAUDE.md`](../../CLAUDE.md) | Next.js 16 agent rules (check `node_modules/next/dist/docs/` before writing code) |

## Deployment

Zero-configuration deployment on Vercel: pushes trigger `npm run build` (`next build`), ignoring `.next/`, `out/`, `node_modules/`, and `.env*` per [`.gitignore`](../../.gitignore).
