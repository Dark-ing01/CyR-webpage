# Astro Configuration — Design

**Date:** 2026-12-06
**Issue:** [#4 Add Astro framework configuration](https://github.com/Dark-ing01/CyR-webpage/issues/4)
**Spec:** `specs/technicalSpec.md`

## Intent & Why

The repo currently holds only `README.md` and `specs/`. This change establishes
the build/tooling foundation the product specs assume, so later issues can add
product data, routing, and UI on top of a working, type-checked, statically
built Astro project.

## Goals

- Astro project configured for static site generation (SSG), no server adapter.
- TypeScript with strict type checking enabled.
- Tailwind CSS v4 wired through the official Vite integration (`@tailwindcss/vite`).
- ESLint + typescript-eslint configured.
- pnpm as the exclusive package manager, with a committed `pnpm-lock.yaml`.
- Standard scripts: `dev`, `build`, `preview`, `check`, plus `lint`.
- Minimal `BaseLayout.astro` and `index.astro` so `build` and `check` pass.
- Brand design tokens (spec §9) defined centrally in `global.css`.

## Non-Goals

- Product data/types, catalog functions, and `/catalog`, `/products` routes.
- Client-side interactivity.
- Automated tests / Vitest — explicitly out of scope for this issue.
- Deployment configuration.

## Anti-Goals

- Introducing a UI framework, state library, or backend/API layer.
- Using npm/Yarn, legacy Tailwind v3, or an SSR adapter.
- Creating empty directories or placeholder files with no need.

## Constraints

- pnpm only; `packageManager` pinned and lockfile committed.
- Minimal dependencies; no React/Vue/Svelte, no component library.
- Follow the spec §4 layout, evolving it only where needed.

## Approaches Considered

- **A — Manual, tooling-only scaffold (chosen).** Add exactly the config files
  and a minimal layout/page. Focused diff that matches issue #4.
- **B — `pnpm create astro` template.** Faster, but ships opinionated boilerplate
  and files we would immediately rewrite; noisier diff.
- **C — Full foundation (data model + catalog functions + Vitest).** Covers more
  acceptance criteria but mixes several issues into one PR.

## Decisions

- Tailwind v4 via `@tailwindcss/vite` in `astro.config.mjs`; tokens defined with
  the CSS-first `@theme` block in `src/styles/global.css`.
- `tsconfig.json` extends `astro/tsconfigs/strict`.
- ESLint flat config: `@eslint/js`, `typescript-eslint`, `eslint-plugin-astro`.
- `output: 'static'` (Astro default) made explicit.
- The pending `specs/technicalSpec.md` edit (adds the ESLint section) is committed
  separately as a `docs` commit on this branch.

## Left to the Builder

- Exact latest dependency versions (resolved by pnpm).
- Token naming in the `@theme` block.
