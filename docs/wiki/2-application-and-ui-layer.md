# Application & UI Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/app/globals.css](../../src/app/globals.css)
- [src/app/layout.tsx](../../src/app/layout.tsx)
- [src/app/page.tsx](../../src/app/page.tsx)

</details>



The Application & UI Layer forms the frontend architecture of the portfolio website, utilizing the Next.js App Router paradigm under `src/app/` and static assets under `public/`. This layer manages the root layout structure, typography integration via Google Fonts, responsive page templates, and the Tailwind CSS v4 styling pipeline. 

For detailed breakdowns of routing, layout structures, styling configuration, and static assets, explore the child sections below:
- [App Router Pages & Layout](./2.1-app-router-pages-and-layout.md)
- [Styling & Static Assets](./2.2-styling-and-static-assets.md)

### UI Architecture Overview

The following diagram maps the high-level application and UI concepts to their underlying code entities within the repository.

```mermaid
graph TD
  RootLayout["RootLayout (src/app/layout.tsx)"] --> GeistFonts["Geist & Geist_Mono (src/app/layout.tsx)"]
  RootLayout --> GlobalStyles["Tailwind CSS (src/app/globals.css)"]
  RootLayout --> HomePage["Home Component (src/app/page.tsx)"]
  HomePage --> NextImage["Next Image (src/app/page.tsx)"]

  subgraph "Code Entity Space"
    RootLayout
    GeistFonts
    GlobalStyles
    HomePage
    NextImage
  end
```

Sources: `src/app/layout.tsx:1-33`, `src/app/globals.css:1-27`, `src/app/page.tsx:1-65`

---

## 2.1. App Router Pages & Layout

The App Router architecture utilizes React Server Components and file-system routing centered around `src/app/`. The root layout component (`RootLayout`) establishes the standard HTML skeleton, injects variable fonts, and wraps all child routes [`src/app/layout.tsx:20-33`](../../src/app/layout.tsx#L20-L33). Concurrently, the root page (`Home`) provides the initial template view utilizing optimized image components and responsive Tailwind utility classes [`src/app/page.tsx:3-65`](../../src/app/page.tsx#L3-L65).

For details, see [App Router Pages & Layout](./2.1-app-router-pages-and-layout.md).

Sources: `src/app/layout.tsx:1-33`, `src/app/page.tsx:1-65`

---

## 2.2. Styling & Static Assets

Styling is driven by Tailwind CSS v4 via a single CSS import directive (`@import "tailwindcss";`) combined with `@theme inline` blocks in `src/app/globals.css` [`src/app/globals.css:1-13`](../../src/app/globals.css#L1-L13). Theme configuration relies on CSS custom properties to seamlessly switch between light and dark color schemes based on user system preferences (`prefers-color-scheme`) [`src/app/globals.css:3-20`](../../src/app/globals.css#L3-L20). Static assets, including brand icons and logomarks, are hosted under the public directory.

For details, see [Styling & Static Assets](./2.2-styling-and-static-assets.md).

### Styling & Asset Flow

```mermaid
graph TD
  CSSInput["globals.css (src/app/globals.css)"] --> TailwindCompiler["Tailwind CSS v4 Engine"]
  TailwindCompiler --> ThemeVars["CSS Custom Properties (:root)"]
  ThemeVars --> DOMNodes["HTML Elements (src/app/layout.tsx)"]
  StaticAssets["Public Assets (/public)"] --> PageViews["Home View (src/app/page.tsx)"]

  subgraph "Code Entity Space"
    CSSInput
    ThemeVars
    DOMNodes
    StaticAssets
    PageViews
  end
```

Sources: `src/app/globals.css:1-27`, `src/app/layout.tsx:26-31`, `src/app/page.tsx:7-14`

---

[← 1.2 Agent & Developer Guidelines](./1.2-agent-and-developer-guidelines.md) | [Wiki Home](./README.md) | [2.1 App Router Pages & Layout →](./2.1-app-router-pages-and-layout.md)
