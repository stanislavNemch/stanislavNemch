# Stanislav Nemchenko

**Fullstack, Cloud & AI Solutions Engineer** · Kharkiv, Ukraine  
B2B E-Commerce · Next.js 16 & PostgreSQL · Vertex AI / MCP · 1C ERP & Offline-First PWA

<p>
  <a href="https://fado-fiting.com.ua"><img src="https://img.shields.io/badge/Live-fado--fiting.com.ua-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="fado-fiting.com.ua" /></a>
  <a href="https://cim.in.ua"><img src="https://img.shields.io/badge/Live-cim.in.ua-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="cim.in.ua" /></a>
  <a href="https://www.linkedin.com/in/stanislav-nemchenko-34479623a"><img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:stas.buka@gmail.com"><img src="https://img.shields.io/badge/Email-stas.buka%40gmail.com-1E293B?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://t.me/stas_buka"><img src="https://img.shields.io/badge/Telegram-%40stas__buka-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>

---

### About

Software engineer (M.Sc. in Automated Systems Software, KNURE) with 14+ years of running a B2B/B2C distribution business and owning its IT infrastructure end-to-end. I design and ship production web portals, ERP integrations, offline-first mobile PWAs, and practical AI tooling — with a strong focus on security, cloud cost control (FinOps), and reliability under real operational load.

> **Note on repositories:** Source code for my commercial B2B/B2C production systems is kept private for security and NDA reasons. Live commercial deployments are listed below alongside public repositories that serve as open code samples.

---

### Production Systems *(Private Repositories)*

| System | Scope & Architecture | Key Measurable Outcomes |
| :--- | :--- | :--- |
| **[fado-fiting.com.ua](https://fado-fiting.com.ua)**<br/>*B2B/B2C E-Commerce & Client Portal* | Next.js 16, React 19, TypeScript, Firestore, Upstash Redis, Vertex AI Search, MCP SDK, 1C/BAF sync | Hybrid RAG assistant with server-side Anti-Hallucination SKU Guard; 34-tool operational MCP server (`fado-ops`); 6-slot Redis sync (~125k Firestore reads saved/day); mobile LCP cut from **5.1s to 1.8s** (Lighthouse A11y/BP/SEO 100); 43 Vitest + Playwright E2E tests. |
| **[cim.in.ua](https://cim.in.ua)**<br/>*Multi-Brand Catalog (~14,000 SKU)* | Next.js 16, React 19, TypeScript, PostgreSQL 17, Prisma 7, Vercel Workflows, GCS proxy | Native PostgreSQL search & typo-correction engine (single-CTE `tsvector` + `pg_trgm` + `MATERIALIZED VIEW`, zero Algolia/Elasticsearch costs); 14-feed supplier sync cut from **15.5 min to ~3s** (`UNNEST` + advisory locks); zero-loss SEO migration of 176 legacy URLs; 42 Vitest + Playwright E2E tests. |
| **B2B Sales Force Automation (SFA)**<br/>*Private / NDA · Field Sales Platform* | React 19 PWA + Android TWA (`minSdk 21`), IndexedDB (Dexie), PHP 8, MySQL 8, 1C 8.2 ERP | Offline-first replacement for a paid SFA suite; browser-native ECDSA P-256 cryptographic device binding; asynchronous three-tier 1C 8.2 sync without exposing ERP to the internet; 260+ automated backend AppSec tests. |

**Infrastructure, Edge Security & FinOps highlights across production:**  
Hardened Vercel WAF perimeters (verified `UA + ASN` bot allowlists, edge rate-limiting, 11–14k/day scrapers blocked before Serverless execution), image cache misses reduced ~15x, strict CSP without `unsafe-eval`, Firebase App Check Enforced, 717 GB deployment storage cleanup, and Playwright E2E preview release gates.

---

### Public Repositories *(Open Code Samples)*

* **[ToolRent](https://tool-next-mauve.vercel.app)** — Team fullstack tool-rental platform (`Next.js`, `TypeScript`, `Node.js`, `Express`, `MongoDB`, `Zustand`, `TanStack Query`, JWT refresh auth, Swagger, Cloudinary) → [Frontend](https://github.com/KillerWBI/ToolRent) · [Backend](https://github.com/stanislavNemch/next-node-backend)
* **[NoteHub](https://github.com/stanislavNemch/09-auth)** — Fullstack note management app with Next.js App Router, React 19, TypeScript, middleware-protected routes, HTTP-only cookie auth, Zustand, TanStack Query, and CSS Modules.
* **[FullStack Notes App](https://github.com/stanislavNemch/nodejs-hw)** — Complete Node.js REST API + Next.js client with database persistence, authentication, file handling, and SMTP email delivery.
* **[Questify](https://github.com/stanislavNemch/questify-pet-project-test)** — Gamified task & challenge SPA built with React, TypeScript, Vite, TanStack Query, Formik/Yup, and CSS Modules.
* **[QA Pro Test Platform](https://github.com/stanislavNemch/tests-for-qa)** — Responsive testing SPA for QA engineers with auth, private routing, LocalStorage state persistence, and Recharts analytics (`React`, `TypeScript`, `Vite`).

<details>
<summary>Earlier frontend & team learning projects (HTML/CSS/JS, Vite)</summary>

* **[Mebleria](https://github.com/stanislavNemch/project-nobug-nocry)** — Team furniture store landing page (Team Lead): catalog filtering, Swiper.js sliders, order modals (`JS`, `Vite`, `Axios`).
* **[Weather App](https://github.com/stanislavNemch/weather-app)** — Interactive forecast dashboard with OpenWeatherMap & Pixabay APIs, Chart.js graphs, and favorites (`ES6+`, `Vite`).
* **[WatchCharm](https://github.com/stanislavNemch/work-project-html-css)** — Mobile-first team e-commerce layout (`HTML5`, `CSS3`, `PostCSS`, `JS`, `Vite`).

</details>

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Frontend & PWA** | TypeScript (`strict`), React 19, Next.js 16 (App Router, Cache Components, `proxy.ts`), Vite 8, CSS Modules, PWA / Service Workers, Android TWA, IndexedDB (Dexie), TanStack Query & Virtual, Zustand, Zod 4 |
| **Backend, Data & ERP** | Node.js, Express, PostgreSQL 17 (Prisma 7, `pg_trgm`, `tsvector`, CTE, advisory locks), Cloud Firestore, Upstash Redis, PHP 8, MySQL 8, MongoDB, 1C/BAS 8.2 async integrations |
| **AI & Automation** | Google Vertex AI Search (RAG + SKU Grounding), Model Context Protocol (`@modelcontextprotocol/sdk`), Gemini API, GEO (`llms.txt`) |
| **Cloud, Security & QA** | Vercel Pro (WAF, Workflows, Schedules, FinOps), Google Cloud Storage, Firebase Auth & App Check, Strict CSP, Web Crypto API (ECDSA P-256), HMAC-SHA256, Vitest, Playwright E2E |

---

### Consulting & Project Focus

* **B2B/B2C E-Commerce Portals** — Next.js 16 + PostgreSQL/Firebase catalogs, multi-supplier feed pipelines, zero-loss SEO migrations.
* **Production AI & MCP Tooling** — Grounded RAG assistants with hallucination guards and custom MCP servers for catalog and ops workflows.
* **1C/BAS ERP Integrations & Offline-First PWA** — Safe asynchronous exchange with legacy ERP systems and field-sales mobile web apps.
* **Next.js Performance, WAF & FinOps Audits** — Core Web Vitals optimization, Vercel Firewall hardening, and cloud bill reduction.
