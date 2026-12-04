---
slug: vite-production-builds
title: "Production builds with Vite"
topic: testing-and-production
kind: task
summary: "Build optimized production bundles with Vite 8, manage VITE_ environment variables, configure base paths, and preview locally."
goal: "Run typecheck + vite build, use import.meta.env safely, configure base paths, and verify builds with vite preview."
requires: [debugging-vue-reactivity]
aliases: [vite-build-production]
api: ["vite build", "vite preview", "import.meta.env"]
tags: [vite, build, deployment, env]
related: [create-vue-app, project-cafe-release]
---
## Why you need it

> **Key idea:** **`vite build`** compiles `.vue` SFCs, minifies JavaScript and CSS, and splits lazy route chunks into a static `dist/` folder ready for any host.

During development, `npm run dev` serves unbundled ES modules straight to your browser for instant edits. Production visitors on mobile networks need minified, tree-shaken bundles with content-hashed filenames for safe long-term browser caching. Running `vue-tsc --noEmit` followed by `vite build` produces that production bundle in `dist/`.

## Building and previewing with Vite 8

> **Key idea:** Run **`vue-tsc --noEmit`** before **`vite build`**, then test the real compiled `dist/` bundle locally with **`npx vite preview`**.

```bash
npx vue-tsc --noEmit && npx vite build
npx vite preview
```

Look at what Vite 8 generates inside `dist/`:
- `dist/index.html` with injected `<script type="module">` and `<link rel="stylesheet">` tags.
- Content-hashed assets (`dist/assets/index-abc123.js`, plus separate chunks for lazy `() => import(...)` routes).

Always test with `vite preview` rather than opening `dist/index.html` via `file://`, because ES module scripts require an HTTP server.

## Environment variables and sub-path hosting

> **Key idea:** Only variables prefixed with **`VITE_`** are exposed to client code via **`import.meta.env`**, and **`base`** in `vite.config.ts` sets sub-folder hosting paths.

```text
# .env.production
VITE_API_BASE=https://api.cornercafe.example
```

```typescript
// src/config/api.ts
export const apiBase = import.meta.env.VITE_API_BASE ?? 'http://localhost:3000'
```

If you host Corner Café under a sub-path such as `https://example.com/cafe/` instead of the root `/`, set `base: '/cafe/'` inside `vite.config.ts` so Vite prefixes asset URLs and `import.meta.env.BASE_URL` matches Vue Router's `createWebHistory(import.meta.env.BASE_URL)`.

> **You might think:** Storing `API_SECRET_KEY=xyz` in `.env` hides it from users unless you reference it on the server.
>
> **Actually:** Any variable prefixed with `VITE_` is embedded directly as plain text inside the public browser JavaScript bundle. **Never put private API secrets or database passwords in `VITE_*` variables.**

## Try it

**Step 1.** Add `"build": "vue-tsc --noEmit && vite build"` to `package.json` and run `npm run build` in your terminal.

**Step 2.** Run `npx vite preview`, open the printed preview URL, and inspect the Network tab to confirm minified JS/CSS chunks load cleanly.

## Common mistakes

- **Expecting non-`VITE_` environment variables inside browser components.** Vite strips unprefixed `.env` keys from client code to prevent accidental secret leaks; only `VITE_*` keys appear on `import.meta.env`.
- **Deploying to a sub-path (`/cafe/`) without updating `base` in `vite.config.ts`.** Asset requests hit `/assets/...` at the domain root and 404 unless `base: '/cafe/'` is set.
- **Using `process.env.NODE_ENV` in Vite client code.** Use `import.meta.env.MODE`, `import.meta.env.DEV`, or `import.meta.env.PROD` instead.

## Recap

- Run `vue-tsc --noEmit && vite build` to type-check templates and output a minified `dist/` folder.
- Preview the compiled `dist/` bundle over HTTP using `vite preview`.
- Prefix client-visible environment variables with `VITE_` and read them via `import.meta.env` (never store secrets there).
- Configure `base` in `vite.config.ts` when hosting under a sub-path.

**You now know how to prepare and verify production Vite builds.** Next, lesson 20.5 completes the entire course with the Corner Café Tested Release capstone project.
