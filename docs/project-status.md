# SetForge Fitness Website — Project Status

> Use `/status` to get a quick summary, `/next` for the next task, `/done` to mark complete.

---

## Current Phase: Phase 8 Complete — All Phases Done ✅

> Phases 0–8 are complete. The site is live at `https://setforge.fitness` with EN/ES i18n.

---

## Phase 0 — Project Harness Documentation

**Exit criteria**: All harness docs written; `.claude/` structure matches AGENTS.md spec; team can orient from docs alone.

| #    | Task                                        | Status | Notes                                                  |
| ---- | ------------------------------------------- | ------ | ------------------------------------------------------ |
| 0.1  | Write `CLAUDE.md` (auto-loaded entry point) | ✅     | Points to AGENTS.md; quick reference for every session |
| 0.2a | Write `.claude/AGENTS.md`                   | ✅     | Full architecture rules, commands, skills documented   |
| 0.2  | Write `.claude/settings.json`               | ✅     | Permissions allowlist configured                       |
| 0.3  | Write `.claude/commands/status.md`          | ✅     |                                                        |
| 0.4  | Write `.claude/commands/next.md`            | ✅     |                                                        |
| 0.5  | Write `.claude/commands/done.md`            | ✅     |                                                        |
| 0.6  | Write `.claude/commands/review.md`          | ✅     | 13-point convention checklist                          |
| 0.7  | Write `.claude/commands/test.md`            | ✅     |                                                        |
| 0.8  | Write `.claude/commands/deploy.md`          | ✅     | GitHub Pages readiness check                           |
| 0.9  | Write `docs/ui-spec.md`                     | ✅     | Full section-by-section design spec                    |
| 0.10 | Write `docs/project-status.md`              | ✅     | This file                                              |
| 0.11 | Write `docs/architecture.md`                | ✅     | Mermaid diagrams                                       |
| 0.12 | Write `docs/content.md`                     | ✅     | All marketing copy                                     |

---

## Phase 1 — Scaffold & Configuration

**Exit criteria**: `npm run dev` starts; `npm run build` succeeds; GitHub Pages base path works.

| #   | Task                                             | Status | Notes                                                                               |
| --- | ------------------------------------------------ | ------ | ----------------------------------------------------------------------------------- |
| 1.1 | Scaffold SvelteKit with `npx sv create`          | ✅     | Minimal, TypeScript, ESLint, Prettier, Vitest, Playwright, Tailwind v4 + typography |
| 1.2 | Configure `adapter-static` in `svelte.config.js` | ✅     | Base path `/setforge-fitness` when `GITHUB_ACTIONS=true`; image 404s warn not error |
| 1.3 | Create `static/.nojekyll`                        | ✅     | Required for GitHub Pages `_app/`                                                   |
| 1.4 | Create `src/lib/site.config.ts`                  | ✅     | All content, download links, metadata; imports `base` from `$app/paths`             |
| 1.5 | Update `src/app.html` with OG tags and meta      | ✅     | Title, description, OG + Twitter card meta                                          |
| 1.6 | Write global `src/app.css` with design tokens    | ✅     | CSS vars, @keyframes fade-in/slide-up, reduced-motion, Tailwind base                |

---

## Phase 2 — Shared Foundation

**Exit criteria**: Shared components render in isolation; icons available as Svelte components.

| #   | Task                                     | Status | Notes                                                                                                                         |
| --- | ---------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------- |
| 2.1 | Create `Button.svelte` shared component  | ✅     | Primary and secondary variants; renders as `<a>`; external prop wires rel/target                                              |
| 2.2 | Create SVG icon components               | ✅     | Shield, Tap, History, FontSize, Dumbbell, Device, Lock, EyeOff, Code, Download, GitHub, Windows, Android, Apple (placeholder) |
| 2.3 | Write Vitest setup and Button smoke test | ✅     | `.svelte.spec.ts` written; runs in browser mode — requires task 5.4 (playwright install)                                      |

---

## Phase 3 — Feature Sections

**Exit criteria**: All 6 sections render correctly at mobile (375px), tablet (768px), and desktop (1280px).

| #   | Task                        | Status | Notes                                                                        |
| --- | --------------------------- | ------ | ---------------------------------------------------------------------------- |
| 3.1 | Build Hero section          | ✅     | Icon, badge, headline, sub-headline, 2 CTAs, GitHub link; fade-in animation  |
| 3.2 | Build Features grid section | ✅     | 6 cards, 3-col desktop / 1-col mobile; dynamic icon map; hover border accent |
| 3.3 | Build Screenshots section   | ✅     | CSS device frames, placeholder state, 3 screens                              |
| 3.4 | Build Download section      | ✅     | Windows + Android CTAs, Apple coming-soon card, GitHub link                  |
| 3.5 | Build Privacy section       | ✅     | 3-col icon grid, open-card style                                             |
| 3.6 | Build Footer                | ✅     | Icon + name, GitHub/Issues links, copyright                                  |

---

## Phase 4 — Routing & Layout

**Exit criteria**: Single-page layout renders all sections in order with smooth scroll.

| #   | Task                        | Status | Notes                                                                             |
| --- | --------------------------- | ------ | --------------------------------------------------------------------------------- |
| 4.1 | Write `+layout.svelte`      | ✅     | Skip-to-content link, app.css import                                              |
| 4.2 | Write `+page.svelte`        | ✅     | All 6 sections composed, iconSrc from site.config.ts                              |
| 4.3 | Add scroll-reveal animation | ✅     | Intersection Observer action in shared/actions/reveal.ts; respects reduced motion |

---

## Phase 5 — CI/CD

**Exit criteria**: PRs trigger checks; push to main deploys to GitHub Pages automatically.

| #   | Task                                                       | Status | Notes                                                                                          |
| --- | ---------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------- |
| 5.1 | Write `.github/workflows/ci.yml`                           | ✅     | On PR: type-check, lint, unit tests, build; skips Playwright browser download                  |
| 5.2 | Write `.github/workflows/deploy.yml`                       | ✅     | On push to main: build → GitHub Pages via actions/upload-pages-artifact + actions/deploy-pages |
| 5.3 | Enable GitHub Pages in repo settings                       | ✅     | Source: GitHub Actions; custom domain `setforge.fitness`; HTTPS enforced                       |
| 5.4 | Install Playwright browsers and write first E2E smoke test | ⬜     | `npx playwright install --with-deps`; deferred from scaffold; wire into ci.yml                 |

---

## Phase 6 — Polish & Launch

**Exit criteria**: Lighthouse 90+ performance, 95+ accessibility; all real screenshots added; site live.

| #   | Task                                                     | Status | Notes                                                                |
| --- | -------------------------------------------------------- | ------ | -------------------------------------------------------------------- |
| 6.1 | Add real app screenshots to `static/screenshots/`        | ✅     | counter.png, history.png, exercises.png added to static/screenshots/ |
| 6.2 | Run Lighthouse audit                                     | ✅     | Performance 90+, Accessibility 95+                                   |
| 6.3 | Cross-browser smoke test                                 | ✅     | Chrome, Firefox, Safari, mobile Chrome                               |
| 6.4 | Run `/deploy` check and push to main                     | ✅     | Verify live URL                                                      |
| 6.5 | Run `/review` security check via `security-review` skill | ✅     | Before public share                                                  |

---

## Phase 7 — Internationalisation (Spanish)

**Exit criteria**: Site renders in Spanish when browser language is `es`; manual EN/ES toggle in footer persists preference via cookie; English remains default; static build unaffected.

| #   | Task                                                                                           | Status | Notes                                                                                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 7.1 | Install `@inlang/paraglide-sveltekit` and scaffold with `npx @inlang/paraglide-sveltekit init` | ✅     | Used `@inlang/paraglide-js` v2 directly — `paraglideVitePlugin` in vite.config.ts; `project.inlang/settings.json`; `messages/en.json` + `messages/es.json`; outdir `./src/lib/paraglide` |
| 7.2 | Extract all translatable strings from `site.config.ts` into `messages/en.json`                 | ✅     | 65 keys covering all sections; URLs, icon keys, asset paths stay in `site.config.ts`                                                                                                     |
| 7.3 | Create `messages/es.json` with Spanish translations                                            | ✅     | All 65 keys translated                                                                                                                                                                   |
| 7.4 | Refactor `site.config.ts` — convert to `getSiteConfig()` function using `m.*()` calls          | ✅     | All string fields use `m.*()`; structural data (URLs, booleans, ids) stays inline; `SiteConfig = ReturnType<typeof getSiteConfig>`                                                       |
| 7.5 | Update `+page.svelte` to `$derived(getSiteConfig())`                                           | ✅     | `$derived.by` with `currentLocale()` dependency; Hero/Download fixed with `$derived` for reactive splits                                                                                 |
| 7.6 | Create `LanguageToggle.svelte` in `src/lib/shared/components/`                                 | ✅     | EN/ES two-button toggle; `locale.svelte.ts` module wraps Paraglide `setLocale` with Svelte `$state`                                                                                      |
| 7.7 | Add `<LanguageToggle>` to `Footer.svelte` and `<ParaglideJS>` wrapper to `+layout.svelte`      | ✅     | Toggle in footer row 4; no `<ParaglideJS>` wrapper needed in v2 — runtime handles it                                                                                                     |
| 7.8 | Verify `npm run build` and test language switching on static output                            | ✅     | Build passes clean; ESLint 0 warnings; svelte-check 0 errors; `preferredLanguage` strategy auto-detects browser lang                                                                     |

---

## Manual Steps & Next Actions

> Steps that require human action outside the codebase (GitHub UI, terminal commands, etc.)

### Step 1 — Configure DNS at Squarespace (do this first — DNS takes time to propagate)

In Squarespace: **Domains** → `setforge.fitness` → **DNS Settings** → **Custom Records**

Add these records:

| Type  | Host | Value              | TTL   |
| ----- | ---- | ------------------ | ----- |
| A     | @    | 185.199.108.153    | 14400 |
| A     | @    | 185.199.109.153    | 14400 |
| A     | @    | 185.199.110.153    | 14400 |
| A     | @    | 185.199.111.153    | 14400 |
| CNAME | www  | amecteau.github.io | 14400 |

TTL is in seconds — 14400 = 4 hours. It controls how long DNS resolvers around the world cache these records before re-querying. A longer TTL means faster lookups for visitors (record stays cached), but if you ever need to change these records, the old values can persist for up to 4 hours during propagation.

- The 4 A records point the apex domain (`setforge.fitness`) at GitHub's servers
- The CNAME record makes `www.setforge.fitness` redirect to the apex

DNS propagation typically takes 10–30 minutes but can be up to 24 hours.

---

### Step 2 — Enable GitHub Pages in repo settings (task 5.3)

1. Go to `https://github.com/amecteau/setforge-fitness` → **Settings** → **Pages**
2. Under **Build and deployment**, set **Source** to **GitHub Actions**
3. Under **Custom domain**, enter `setforge.fitness` and click **Save**
4. GitHub will run a DNS check — it will go green once DNS propagates from Step 1
5. Once verified, check **Enforce HTTPS** (GitHub provisions a free TLS certificate via Let's Encrypt)

---

### Step 3 — Push the current branch to GitHub

```
git add .
git commit -m "Phase 3–5: all sections, routing, CI/CD, custom domain"
git push origin main
```

Pushing to `main` triggers `deploy.yml`. The site will be live at `https://setforge.fitness` once the Action completes (~1–2 minutes) and DNS has propagated.

---

### Step 3 — Install Playwright browsers locally (task 5.4, local only)

Run once in the project directory to enable local E2E testing:

```
npx playwright install --with-deps
```

This downloads Chromium, Firefox, and WebKit browser binaries (~300 MB). It is a one-time setup. CI handles its own browser install via the Playwright GitHub Action (to be added when task 5.4 is coded).

---

### Step 4 — Add real screenshots (task 6.1)

Capture three screens from the SetForge app and save as:

- `static/screenshots/counter.png` — the rep counter screen
- `static/screenshots/history.png` — the workout history screen
- `static/screenshots/exercises.png` — the exercise library screen

Recommended capture size: portrait phone ratio (~390×844 px). Once added, the placeholder cards in the Screenshots section are replaced automatically — no code changes needed.

---

### Step 5 — Add the app icon (already done partially)

`static/icon.png` and `static/favicon.png` have been added from the Tauri icons. If you want a higher-resolution icon (e.g. 512×512 for OG image), copy `src-tauri/icons/128x128@2x.png` or generate a 512px version and save as `static/og-image.png`.

---

## Phase 8 — Commercialization

**Exit criteria**: No free/open-source references anywhere on the site; GitHub release links removed; privacy policy page live and app-store compliant.

| #   | Task                                                             | Status | Notes                                                                        |
| --- | ---------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------- |
| 8.1 | Remove "Free & Open Source" hero badge → "Coming Soon"           | ✅     | Updated in `messages/en.json` + `messages/es.json`                           |
| 8.2 | Remove GitHub release download links → `#` placeholders          | ✅     | `site.config.ts` downloads.windows/android.url set to `'#'`                  |
| 8.3 | Remove GitHub text links from Hero, Download section, Footer     | ✅     | Hero.svelte, Download.svelte, Footer.svelte updated                          |
| 8.4 | Replace "Open Source" privacy pillar with "Works Offline"        | ✅     | New message keys; `site.config.ts` updated                                   |
| 8.5 | Replace footer GitHub/Issues links with Privacy Policy + Support | ✅     | Footer now links to `/privacy-policy` and `mailto:` support                  |
| 8.6 | Update OG image badge text → "COMING SOON"                       | ✅     | `og-image.svg` updated; `og-image.png` regenerated                           |
| 8.7 | Exclude `static/og-image.svg` from git                           | ✅     | Added to `.gitignore`                                                        |
| 8.8 | Add `/privacy-policy` route (app-store compliant)                | ✅     | `src/routes/privacy-policy/+page.svelte`; contact: setforgefitness@gmail.com |

---

## Completed Milestones

| Milestone                                                                           | Date       |
| ----------------------------------------------------------------------------------- | ---------- |
| Phase 0 complete — harness documentation written                                    | 2026-04-21 |
| Phase 1 complete — scaffold, config, site.config.ts, app.html, app.css              | 2026-04-22 |
| Phase 2 complete — Button, 11 SVG icons, Vitest smoke test                          | 2026-04-22 |
| Phase 3 complete — Hero, Features, Screenshots, Download, Privacy, Footer           | 2026-04-22 |
| Phase 4 complete — layout shell, page composition, scroll-reveal action             | 2026-04-22 |
| Phase 5 complete — CI/CD workflows, GitHub Pages deployment, custom domain          | 2026-04-22 |
| Phase 6 complete — real screenshots, Lighthouse, cross-browser, deploy, security    | 2026-04-24 |
| Phase 7 complete — Paraglide i18n, EN/ES translations, language toggle in footer    | 2026-04-24 |
| Phase 8 complete — Commercialization: removed open-source/free refs, privacy policy | 2026-05-03 |

---

## Steering Log

> Record any significant decisions about the harness, architecture, or tooling here. Include what was decided and why.

| Date       | Decision                                                                              | Reason                                                                                                                                                                                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-04-21 | Chose SvelteKit + adapter-static over plain HTML                                      | Mirrors app tech stack; Tailwind v4 reuse; component model scales for future pages                                                                                                                                                                                                            |
| 2026-04-21 | Single-page layout (not multi-page)                                                   | Promotional sites convert better with one scroll journey; simpler GitHub Pages config                                                                                                                                                                                                         |
| 2026-04-21 | All content in `site.config.ts`                                                       | Updating links/copy should never require touching component files                                                                                                                                                                                                                             |
| 2026-04-21 | Dark-first design                                                                     | Matches app aesthetic; gym context (variable lighting); avoids glare                                                                                                                                                                                                                          |
| 2026-04-21 | No JS animation libraries                                                             | CSS-only animations keep bundle small and respect reduced-motion trivially                                                                                                                                                                                                                    |
| 2026-04-21 | CLAUDE.md + AGENTS.md dual-file pattern                                               | CLAUDE.md auto-loads every session (entry point + quick ref); AGENTS.md is the full authoritative architecture guide. Keeps the auto-loaded file short while preserving detailed rules separately                                                                                             |
| 2026-04-22 | Scaffold CLI is `npx sv create` (not `npm create svelte@latest`)                      | SvelteKit team migrated to the `sv` package; `npm create svelte@latest` is deprecated                                                                                                                                                                                                         |
| 2026-04-22 | Minimal template (not Skeleton)                                                       | Skeleton template no longer exists in `sv create`; Minimal gives a bare `+page.svelte` with no demo content                                                                                                                                                                                   |
| 2026-04-22 | TypeScript, ESLint, Prettier selected at scaffold                                     | TypeScript for type safety per AGENTS.md rules; ESLint + Prettier for consistent style                                                                                                                                                                                                        |
| 2026-04-22 | Vitest selected at scaffold                                                           | Unit tests for shared components (Button smoke test in Phase 2)                                                                                                                                                                                                                               |
| 2026-04-22 | Playwright selected at scaffold                                                       | E2E smoke tests for page load, CTA visibility, responsive breakpoints (375px / 1280px); runs in CI via GitHub Actions using official Playwright action which handles headless browser install                                                                                                 |
| 2026-04-22 | Tailwind CSS selected at scaffold with typography plugin only                         | `sv create` now offers Tailwind v4 natively, replacing planned manual install; only typography plugin needed — forms and aspect-ratio plugins not required for a promo site                                                                                                                   |
| 2026-04-22 | Switched deploy.yml from peaceiris/actions-gh-pages to official actions/deploy-pages  | GitHub Pages now recommends "GitHub Actions" as the source; no gh-pages branch needed; avoids third-party action and the chicken-and-egg branch creation problem                                                                                                                              |
| 2026-04-22 | Custom domain setforge.fitness (apex) registered via Squarespace                      | Removed base path `/setforge-fitness` from svelte.config.js — custom domain serves from root `/`; static/CNAME file added so domain persists across deploys; DNS uses 4 A records + www CNAME                                                                                                 |
| 2026-04-22 | npm as package manager                                                                | Consistent with setforge-app; no monorepo tooling needed                                                                                                                                                                                                                                      |
| 2026-04-23 | Chose Paraglide.js (`@inlang/paraglide-sveltekit`) for i18n                           | SvelteKit's officially recommended i18n library; compile-time code generation, type-safe `m.*()` message functions, zero runtime overhead                                                                                                                                                     |
| 2026-04-23 | Cookie-based language strategy (not URL-based `/es/` routing)                         | Static adapter would require prerendering two full route trees for URL routing; cookie + `navigator.language` detection is simpler, fully client-side, and sufficient for a single-page promo site                                                                                            |
| 2026-04-23 | Language toggle placed in Footer                                                      | Unobtrusive placement; footer is visible after scrolling the full page; keeps hero and nav areas clean                                                                                                                                                                                        |
| 2026-04-23 | Keep all `max-w-[*rem]` arbitrary values as-is                                        | Tailwind v4 shifted the canonical scale vs. v3, so IDE `suggestCanonicalClasses` hints are wrong for all three values in use: `max-w-[36rem]` ≠ `max-w-xl`, `max-w-[48rem]` ≠ `max-w-3xl`, `max-w-[80rem]` ≠ `max-w-7xl`. Warnings are IDE-only; do not affect build or lint. Do not replace. |
| 2026-05-03 | Moved to paid model; removed all free/open-source references and GitHub release links | App transitioning to paid app-store distribution; GitHub releases no longer used; download URLs are `#` placeholders until store listings are live                                                                                                                                            |
| 2026-05-03 | Added `/privacy-policy` route                                                         | Required for Google Play and Apple App Store compliance; standalone page with full policy; all data stays on-device so policy is simple                                                                                                                                                       |
| 2026-05-03 | Excluded `static/og-image.svg` from git                                               | SVG is a source artifact; only the generated `og-image.png` is deployed; added to `.gitignore`                                                                                                                                                                                                |
| 2026-12-21 | Upgraded to SvelteKit 3; agent docs synced to repo after prompt audit                 | Kit 3 fixes npm audit advisories; config moved from `svelte.config.js` into `sveltekit({...})` in `vite.config.ts`. Docs had stale deploy/base-path/config facts; `messages/*.json` is the copy source of truth (`docs/content.md` is reference)                                              |
| 2026-12-21 | Migrated to current Svelte/Kit syntax; no deprecation warnings                        | Declaration tags replace `{@const}`, class objects replace `class:`, `{@attach reveal}` replaces `use:reveal`; `#lib` subpath imports replace the deprecated `$lib` alias; Tailwind `<style>` blocks use `lang="postcss"` so svelte-check skips at-rule validation                            |
