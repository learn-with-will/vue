# Vue.js Guided Course — Authoring Contract

Target stack: **Vue 3.5** (`3.5.47` baseline, `<script setup lang="ts">`), **Vue Router 5** (`5.6.1`), **Pinia 4** (`4.1.0`), **Vite 8** (`8.4.1`), `vue-tsc` (`3.3.14`), and **Vitest 5** (`5.1.2`) + `@vue/test-utils` (`2.6.0`).
Running example: **Corner Café** (drinks, prices, `DrinkCard`, `MenuBoard`, interactive `Cart`, routed storefront with Pinia, and tested production release).
Primary sources: `vuejs.org/guide/`, `vuejs.org/api/`, `router.vuejs.org`, `pinia.vuejs.org`, `vitest.dev`, `test-utils.vuejs.org`, and `vite.dev`.

## 1. Non-negotiable verification rules
1. **Verify every code snippet** in the isolated `vue-lab` workspace (`vue-tsc --noEmit`, `vite build`, `vitest run`) before writing it into a lesson. Never guess compiler diagnostics, runtime warnings, or test output.
2. **Verify every Common Mistake / Fix-it snippet** against real Vue 3.5 / TypeScript / Vitest behavior.
3. **Never pad prose.** Target ~450–850 prose words per lesson (validator max: 3,000 words / 16 code blocks of ≤ 25 lines; `build`: 3,500 / 20). Zero filler paragraphs.
4. **Track 1 readability:** average sentence ≤ 18 words, zero sentences > 30 words (`course-shell/scripts/writing-notes.mjs`). Define every new term on first use with `> **Term:** ...` and register it in `content/glossary.json`.
5. **No forward references:** never assume a concept taught in a later lesson or use a glossary term before its `definedIn` lesson.

## 2. Guided lesson structure
Front-matter fields: `slug`, `title` (concise noun, ≤ 60 chars, no backticks or unescaped inner quotes), `topic`, `kind` (`concept` | `task` | `build` | `troubleshoot`), `summary` (≤ 160 chars, ends with `.!?`), `goal` (≤ 160 chars, capital letter, ends with `.`), `requires` (0–4 earlier slugs), `aliases` (absorbed old bite slugs), `api` (optional, 0–3 items ≤ 40 chars), `tags` (1–6), `related` (0–4 current primary slugs).

Section frames:
- `concept`: `## Why you need it` → noun sections → `## Common mistakes` (1–5 bullets) → `## Recap` (3–6 bullets) → bold closing bridge.
- `task`: `## Why you need it` → noun sections → `## Try it` → `## Common mistakes` (1–5 bullets) → `## Recap` (3–6 bullets) → bold closing bridge.
- `build`: `## What you'll build` → `## Steps` (≥ 2 numbered steps) → `## Check your work` → `## Solution` → `## Recap` (3–6 bullets) → bold closing bridge.
- `troubleshoot`: `## What you see` → `## Why it happens` → `## How to fix it` → `## Recap` (3–6 bullets) → bold closing bridge.

Shell visual features:
- `> **Key idea:** ... **bold** ...` at the top of major sections.
- `> **You might think:** ...` + `> **Actually:** ...` misconception cards.
- File tabs: start code blocks with `<!-- src/components/DrinkCard.vue -->`, `// src/stores/cart.ts`, or `/* src/assets/main.css */` (use ```` ```html ```` for `.vue` SFCs — never ```` ```vue ````). Adjacent file-named blocks merge into clickable tabs. Every code block must be **≤ 25 lines**.
- Diagrams: `flow`, `sequence` (with `@steps` + `= caption` where helpful), and `tree` — only when the structure genuinely benefits.

## 3. High-risk Vue 3.5+ facts checklist
- **Progressive framework:** Vue works via CDN `<script>` with zero build tools or as a full Vite SPA / Nuxt SSR app. SFCs require a build step.
- **Options API vs Composition API:** Both are first-class and supported; `<script setup lang="ts">` (Composition API) is the modern default for new projects.
- **`ref()` vs `reactive()`:** `ref()` works for any value and uses `.value` in script (auto-unwrapped at top level in `<template>`). `reactive()` only works on objects/collections, returns a `Proxy`, and loses reactivity if destructured or reassigned. Prefer `ref()` as the default.
- **Computed properties:** `computed()` caches by reactive dependencies and must stay pure/side-effect-free. Writable computeds accept `{ get, set }`.
- **Directives:** `v-if` mounts/unmounts lazily; `v-show` toggles CSS `display`. Never put `v-if` and `v-for` on the same element in Vue 3 (`v-if` evaluates first without access to the `v-for` variable). Always pass a stable primitive `:key` to `v-for`.
- **Watchers:** `watch(source, cb)` is lazy by default and tracks explicit sources; `watchEffect(cb)` runs immediately and tracks dependencies automatically. Default flush timing is `'pre'` (before component update); `'post'` runs after DOM updates. Use `onWatcherCleanup()` (**Vue 3.5+**) or `onCleanup` to cancel async work.
- **Props & Fallthrough Attributes:** Props are one-way and read-only. **Vue 3.5+** enables Reactive Props Destructure by default (`const { name, price = 0 } = defineProps<...>()`). Non-prop attributes fall through to the root element via `$attrs` / `useAttrs()`, controlled with `defineOptions({ inheritAttrs: false })`.
- **Macros (`<script setup>`):** `defineProps`, `defineEmits`, `defineModel` (**stable in 3.4+**), `defineExpose`, `defineOptions` (**3.3+**), and `defineSlots` (**3.3+**) are compiler macros — never import them.
- **Template refs & IDs:** `useTemplateRef('el')` (**Vue 3.5+**) binds to `ref="el"` without naming collisions; `useId()` (**Vue 3.5+**) generates SSR-safe unique IDs.
- **Vue Router 5 (`5.6.1`):** `createRouter({ history: createWebHistory(), routes })`, `<RouterLink>`, `<RouterView>`, `useRoute()`, `useRouter()`. Vue Router 5 folds file-based typed routing (`vue-router/vite`) into the core package while keeping standard route config 100% compatible.
- **Pinia 4 (`4.1.0`):** ESM-only Vue 3 store library. `defineStore('id', () => { ... })` setup stores or options stores. Use `storeToRefs(store)` when destructuring reactive state or getters (never for actions).
- **Built-ins & Forthcoming:** `<Teleport defer>` is **Vue 3.5+**. `<Suspense>` remains **experimental**. **Vapor Mode** (and Alien Signals reactivity internals) are introduced in **Vue 3.6 RC** — mention only as forthcoming, never as current default.

## 4. Quiz hygiene
- ≥ 8 questions per chapter (target 9–10), covering every lesson in the chapter.
- Use current primary lesson slugs (never aliases).
- Zero raw Markdown backticks in `prompt`, `options`, `items`, `pairs`, or `explanation`.
- Balance `single-choice` answers evenly across `a`, `b`, `c`, `d` (~25% each) and vary `multiple-choice` answer sets.
