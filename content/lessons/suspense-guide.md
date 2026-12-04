---
slug: suspense-guide
title: "Suspense and async boundaries"
topic: builtin-components
kind: concept
summary: "Coordinate loading fallbacks across nested async components with Vue's experimental <Suspense> component and understand its status."
goal: "Explain how Vue's experimental <Suspense> coordinates async dependencies and when to prefer standard loading refs instead."
requires: [keep-alive-and-async]
aliases: [suspense-component, suspense-status]
api: ["<Suspense>", "default / fallback"]
tags: [suspense, async, experimental, built-ins]
related: [keep-alive-and-async, async-composables]
---
## Why you need it

> **Key idea:** **`<Suspense>`** (currently **experimental** in Vue 3.5) lets an ancestor display one unified `#fallback` spinner until every nested async component finishes loading.

When Corner Café's dashboard renders three separate async components (`SalesSummary`, `TopDrinks`, `BaristaNotes`), giving each component its own spinner makes the page flicker with three independent loading indicators. `<Suspense>` catches async dependencies across a whole subtree and swaps from `#fallback` to `#default` in one coordinated step.

## How `<Suspense>` works (Experimental)

> **Key idea:** `<Suspense>` renders its **`#fallback`** slot while resolving either an **`async setup()`** (top-level `await` in `<script setup>`) or an **async component** inside **`#default`**.

```html
<!-- src/components/AsyncDashboard.vue -->
<script setup lang="ts">
// Top-level await in <script setup> turns this component into an async dependency
const res = await fetch('/api/daily-stats')
const stats = await res.json()
</script>

<template>
  <p>Cups sold today: {{ stats.count }}</p>
</template>
```

```html
<!-- src/App.vue -->
<template>
  <Suspense>
    <template #default>
      <AsyncDashboard />
    </template>
    <template #fallback>
      <p>Loading café dashboard...</p>
    </template>
  </Suspense>
</template>
```

```flow
@steps
mount: Parent renders <Suspense> | starts async setup @primary
wait: Shows #fallback slot | awaits Promises @amber
ready: All async children resolve | swaps to #default @green
mount -> wait: detects async dep
= Vue spots top-level await or defineAsyncComponent inside #default.
wait -> ready: resolves cleanly
= Once every nested async dependency settles, #default replaces #fallback at once.
```

Because `<Suspense>` does **not** catch errors itself, pair it with `onErrorCaptured()` in the parent component (or an error ref inside your composable) to display a friendly retry message if `fetch` rejects.

## Experimental status and production trade-offs

> **Key idea:** **`<Suspense>` is still marked experimental** in official Vue 3.5 documentation, so its API may still evolve before stabilizing.

| Approach | Status | Best fit |
|---|---|---|
| Composable `{ data, loading, error }` (`useCafeFetch`) | **Stable** | Almost all client-side API fetching in production apps |
| `defineAsyncComponent({ loadingComponent })` | **Stable** | Lazy-loading heavy UI widgets |
| `<Suspense>` with top-level `await` | **Experimental** | Prototyping or Nuxt/SSR workflows aware of experimental status |

> **You might think:** `<Suspense>` is the standard replacement for `loading` refs in every Vue 3 data-fetching component.
>
> **Actually:** Because `<Suspense>` remains experimental in Vue 3.5 (and logs an experimental notice in console), production apps routinely rely on stable `{ data, loading, error }` composables (`useCafeFetch`) unless they explicitly opt into experimental `<Suspense>` boundaries.

## Common mistakes

- **Using top-level `await` inside `<script setup>` without a parent `<Suspense>`.** Without an ancestor `<Suspense>`, a component with top-level `await` fails to render and warns in the console.
- **Putting multiple root elements inside `#default` or `#fallback`.** Each slot of `<Suspense>` expects a single root node (or single component).
- **Expecting `<Suspense>` to catch network errors automatically.** Pair `<Suspense>` with `onErrorCaptured()` so failed promises show an error fallback rather than staying stuck.

## Recap

- `<Suspense>` coordinates async dependencies (`async setup()` / top-level `await` and `defineAsyncComponent`) under one `#fallback`.
- `<Suspense>` accepts `#default` and `#fallback` slots (single root node each).
- Handle async rejections via `onErrorCaptured()` on the parent component.
- `<Suspense>` is officially **experimental** in Vue 3.5; prefer `{ data, loading, error }` composables for standard production fetching.

**You have finished chapter 16 on built-in components.** Next, chapter 17 animates entering, leaving, and reordering elements with `<Transition>` and `<TransitionGroup>`.
