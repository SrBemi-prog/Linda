# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal portfolio of Kristal Fincheira ("mi-portafolio") built as a single-page Vue 3 + Vite site. Content and copy are in Spanish.

## Commands

- `npm install` — install deps (requires Node `^20.19.0 || >=22.12.0`)
- `npm run dev` — Vite dev server with `vite-plugin-vue-devtools` enabled
- `npm run build` — runs `type-check` and `build-only` in parallel via `npm-run-all2` (`run-p`). Both must pass.
- `npm run build-only` — skip type-check (useful for quick smoke builds; do not use for shipping)
- `npm run type-check` — `vue-tsc --build` (incremental; writes `.tsbuildinfo` under `node_modules/.tmp/`)
- `npm run preview` — serve the built `dist/`

No test runner, linter, or formatter is configured. Do not invent `npm test` / `npm run lint` commands.

## Architecture

Single-page site: `src/main.ts` mounts `App.vue`, which is a fixed linear stack of section components in this order: `NavBar → HeroSection → AboutSection → SkillsSection → ProjectsSection → ExperienceSection → ChatIA → ContactSection → FooterBar`. There is no router, no store, and no shared state — each section is self-contained with local `ref`s and scoped `<style>`.

- Styling: global tokens in `src/assets/styles/main.css` (CSS variables `--bg`, `--neon`, `--pink`, `--blue`, fonts `--font-display` Fraunces / `--font-body` Inter / `--font-mono` JetBrains Mono). Tailwind v4 is wired via `@tailwindcss/vite` and `@import "tailwindcss"` in `main.css`, but most components use the CSS-variable design tokens with scoped styles rather than utility classes — follow that pattern when editing.
- Path alias: `@/` → `src/` (configured in both `vite.config.ts` and `tsconfig.app.json`).
- TS strictness: `tsconfig.app.json` enables `noUncheckedIndexedAccess`. Array/object index access returns `T | undefined` — narrow before use (see `ChatIA.vue`'s reverse-loop + `?.loading` check for the pattern).
- Three.js (`three` + `@types/three`) is a runtime dep; `HeroSection.vue` owns a `<canvas ref>` for WebGL background. Keep WebGL work contained there.
- External services: `ContactSection.vue` POSTs to a hardcoded Formspree endpoint (`formspree.io/f/mlgoqgjd`). `ChatIA.vue` is **not** a real Claude/LLM integration despite the "powered by Claude" label — replies come from a local keyword matcher `getSmartReply()` with a simulated delay. If adding a real backend, replace that function; do not remove the label without discussing.

## Gotchas

- The repo contains empty top-level directories `Linda/` and `krystal/` — leave them alone unless the user asks.
- `README.md` is truncated mid-code-block (ends at `npm install` with no closing fence).
- Design system lives in `src/assets/styles/main.css` as CSS custom properties on `:root` — colors (`--neon`, `--blue`, `--pink`, soft/dim variants), two webfonts (Fraunces for display, Inter for body) and system monospace (`--font-mono`) used only inside the hero code-card. Keep to these tokens; don't add new fonts.
