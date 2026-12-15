<div align="left">

# Arsen Toktogonov

**Senior Frontend Engineer · AI-Native Product Engineer**  
Bishkek, Kyrgyzstan (`UTC+6`) · Open to Worldwide Remote (`B2B`)

[![Blog](https://img.shields.io/badge/Blog-tokarsi.github.io-18181B?style=flat-square&logo=rss&logoColor=white)](https://tokarsi.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arsen-toktogonov-2a5691456)
[![Email](https://img.shields.io/badge/Email-ares.r.023%40gmail.com-18181B?style=flat-square&logo=gmail&logoColor=white)](mailto:ares.r.023@gmail.com)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-react--video--teleport-18181B?style=flat-square&logo=githubpages&logoColor=white)](https://tokarsi.github.io/react-video-teleport/)

</div>

---

I build **high-load multi-tenant web platforms**, **isolated Web Components**, **measured web performance optimizations**, and **deterministic AI-agent developer tooling**. Over 4+ years in production spanning international iGaming, enterprise Node.js/PostgreSQL integrations, white-label LMS builders, and high-load EdTech PaaS ecosystems.

### Selected Open Source & Benchmarks

| Project | Problem Solved | Key Tech |
| :--- | :--- | :--- |
| **[`pr-lens-mcp`](https://github.com/TokArsi/pr-lens-mcp)** | Read-only, token-budgeted **MCP server** for **GitHub & any self-hosted GitLab**. Filters lockfile/build noise from PR/MR diffs, isolates unresolved review threads, and extracts failing CI job error logs. | `TypeScript` · `MCP SDK` · `GraphQL` · `GitLab v4` · `Vitest` |
| **[`react-video-teleport`](https://github.com/TokArsi/react-video-teleport)**<br>[Interactive Demo →](https://tokarsi.github.io/react-video-teleport/) | Zero-dependency React 18/19 library that teleports a single persistent `<video>` node across slots (hero ↔ floating mini-player) via **`Element.moveBefore`**, GPU FLIP flight, and a **zero-rerender** `useSyncExternalStore` store. | `React 19` · `TypeScript` · `Web Animations` · `DOM` |
| **[`pdf-viewer-benchmark`](https://github.com/TokArsi/pdf-viewer-benchmark)** | Reproducible Playwright + Chrome benchmark comparing native `<iframe>` (PDFium) vs. `pdfjs-dist` across full OS process-tree RAM, HTTP `206 Partial Content` (2.2× speedup), forced-GC heap leaks (+164%), and iOS Safari's 16.7M canvas pixel cap. | `Playwright` · `CDP` · `pdfjs-dist` · `React 19` |
| **[`eslint-plugin-view-boundaries`](https://github.com/TokArsi/eslint-plugin-view-boundaries)** | ESLint 9 (Flat Config) AST guardrails for AI-native React teams: blocks data fetching, API/query layer imports, and untranslated UI text inside pure View components. | `ESLint 9` · `AST` · `TypeScript` · `RuleTester` |

---

### Engineering Focus

| Area | What I Build & Own |
| :--- | :--- |
| **Architecture & Scale** | `pnpm` + Turborepo monorepos, React 19, Next.js (App Router, Multi-Zone, SSR/ISR), React Router 8, isolated Web Components, white-label Vite build systems |
| **Measured Performance** | Kubernetes pod profiling (cut Next.js SSR CPU by **4–7×**, `148 → 914 RPS` without unnecessary Redis), OS-level browser memory profiling, Core Web Vitals |
| **Full-Stack & DevEx** | Node.js (ESM, OOP/Decorators), PostgreSQL, message brokers, IBM Maximo / Java 8 integrations, reusable GitLab CI/CD components, Vitest & Playwright |
| **AI-Native Engineering** | Custom Model Context Protocol (MCP) servers, AST lint guardrails, multi-agent coding workflows (`Claude Code`, `OMP`), strict type-level & i18n CI gates |

---

### Writing & Benchmarks

- **[We Benchmarked `<iframe>` PDFium vs. `pdf.js` Across the Entire Chrome Process Tree](https://tokarsi.github.io/posts/iframe-vs-pdfjs/)** — OS process-tree RAM, HTTP 206 + `disableStream`, +164% heap leak fix, and iOS 16.7M canvas pixel cap.
- **[One `cookies()` Call Choked Our Next.js Pods at 20 RPS. We Cut SSR CPU by 6× Without Redis](https://tokarsi.github.io/posts/nextjs-ssr-without-redis/)** — 400m Kubernetes pod profiling, 148 → 914 RPS prototype, and stateless ISR vs. Redis trade-offs.

---

### Core Stack

`TypeScript` · `React 19` · `Next.js` · `React Router 8` · `Web Components` · `Node.js` · `PostgreSQL` · `Vite` · `Turborepo` · `Vitest` · `Playwright` · `Docker` · `CI/CD` · `MCP`
