# Astro Configuration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the Astro tooling foundation (SSG + TypeScript strict + Tailwind v4 + ESLint + pnpm) so the project builds and type-checks cleanly.

**Architecture:** A static Astro project with no adapter. Tailwind v4 is registered as a Vite plugin; design tokens live centrally in `global.css` via `@theme`. ESLint uses flat config with typescript-eslint and eslint-plugin-astro.

**Tech Stack:** Astro, TypeScript (strict), Tailwind CSS v4 (`@tailwindcss/vite`), ESLint + typescript-eslint, pnpm.

**Spec:** `specs/technicalSpec.md` (design: `docs/superpowers/specs/2026-12-06-astro-configuration-design.md`)

## Global Constraints

- pnpm only; commit `pnpm-lock.yaml`. No npm/Yarn.
- Static output; no server adapter, no UI framework, no backend.
- TypeScript strict; avoid `any`.
- Tailwind v4 via official Vite integration; no legacy v3 integration.
- Keep dependencies minimal; no files/dirs without a concrete need.

## Review Focus

- Relative asset imports from `public/` vs `src/` — wrong base path 404s in build.
- Tailwind v4 token names must be usable as utilities (`bg-charcoal`, etc.).
- `astro check` must have the `@astrojs/check` + `typescript` deps installed.
- ESLint flat config must not choke on `.astro` files or ignore `dist/`.

---

### Task 1: Tooling and config files

**Files:**
- Create: `package.json`, `astro.config.mjs`, `tsconfig.json`, `src/styles/global.css`, `.gitignore`

- [ ] **Step 1: Install pnpm globally and scaffold `package.json`**

```bash
npm install -g pnpm
pnpm init
```
Then set `name`, `type: "module"`, `packageManager`, and scripts (`dev`, `build`, `preview`, `check`, `lint`).

- [ ] **Step 2: Add dependencies**

```bash
pnpm add astro tailwindcss @tailwindcss/vite
pnpm add -D typescript @astrojs/check @eslint/js typescript-eslint eslint eslint-plugin-astro
```

- [ ] **Step 3: Create `astro.config.mjs`** with `@tailwindcss/vite` and `output: 'static'`.

- [ ] **Step 4: Create `tsconfig.json`** extending `astro/tsconfigs/strict`.

- [ ] **Step 5: Create `src/styles/global.css`** importing Tailwind and defining the §9 color tokens in `@theme`.

- [ ] **Step 6: Create `.gitignore`** for `node_modules/`, `dist/`, `.astro/`, env files.

### Task 2: Layout, page, and ESLint

**Files:**
- Create: `src/layouts/BaseLayout.astro`, `src/pages/index.astro`, `eslint.config.js`

- [ ] **Step 1: Create `BaseLayout.astro`** importing `global.css`, with a slot and basic HTML head.
- [ ] **Step 2: Create `src/pages/index.astro`** using the layout.
- [ ] **Step 3: Create `eslint.config.js`** flat config: `@eslint/js`, `typescript-eslint`, `eslint-plugin-astro`, ignoring `dist/` and `.astro/`.

### Task 3: Verify, commit, push

- [ ] **Step 1:** `pnpm check` → no errors.
- [ ] **Step 2:** `pnpm build` → static output in `dist/`.
- [ ] **Step 3:** `pnpm lint` → clean.
- [ ] **Step 4:** Commit `docs` change to `specs/technicalSpec.md` separately.
- [ ] **Step 5:** Commit config scaffold; push branch; open PR against `main`.
