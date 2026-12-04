---
slug: custom-ref-guide
title: "Custom refs"
topic: reactivity-internals
kind: task
summary: "Build custom reactive refs with full control over dependency tracking and update triggers using Vue's customRef()."
goal: "Implement custom reactive behaviors like debounced search inputs using customRef(track, trigger)."
requires: [shallow-and-raw-reactivity]
aliases: [custom-ref]
api: ["customRef()"]
tags: [reactivity, customRef, debounce, composables]
related: [shallow-and-raw-reactivity, composables-basics]
---
## Why you need it

> **Key idea:** **`customRef()`** lets you intercept reads and writes inside a `ref`-compatible object so you decide **when** Vue tracks dependencies and triggers updates.

Suppose Corner Café's menu search box uses `v-model="query"` to trigger an expensive filter or API search. Updating `query.value` on every keystroke sends five requests while a user types `"latte"`. With `customRef()`, you can bake a clean 300 ms debounce straight into a reusable `useDebouncedRef()` composable that still plugs right into `v-model="query"` like any normal ref.

## Building `useDebouncedRef` with `customRef()`

> **Key idea:** Pass a factory `(track, trigger) => ({ get, set })` to **`customRef()`**, calling **`track()`** inside `get()` and **`trigger()`** inside `set()` when updates should propagate.

```typescript
// src/composables/useDebouncedRef.ts
import { customRef } from 'vue'

export function useDebouncedRef<T>(initialValue: T, delay = 300) {
  let value = initialValue
  let timeout: ReturnType<typeof setTimeout> | undefined

  return customRef((track, trigger) => ({
    get() {
      track()
      return value
    },
    set(newValue: T) {
      clearTimeout(timeout)
      timeout = setTimeout(() => {
        value = newValue
        trigger()
      }, delay)
    },
  }))
}
```

```html
<!-- src/components/DebouncedSearch.vue -->
<script setup lang="ts">
import { useDebouncedRef } from '../composables/useDebouncedRef'

const query = useDebouncedRef('', 300)
</script>

<template>
  <input v-model="query" placeholder="Search drinks..." />
  <p>Debounced query: {{ query }}</p>
</template>
```

Because `useDebouncedRef` returns a real `Ref<T>`, any template using `v-model`, `watch()`, or `computed()` interacts with it identically to a standard `ref()`, without knowing about `setTimeout` inside.

> **You might think:** Omitting `track()` inside `get()` still lets `trigger()` re-render templates cleanly.
>
> **Actually:** Without `track()` inside `get()`, Vue never records which templates or `computed()` getters read the custom ref—so calling `trigger()` has no subscribers to notify!

## Try it

**Step 1.** Create `src/composables/useDebouncedRef.ts` and render `DebouncedSearch.vue` inside `src/App.vue`.

**Step 2.** Type `"matcha"` rapidly into the input and confirm `Debounced query:` stays unchanged while typing, then updates cleanly 300 ms after you pause.

## Common mistakes

- **Forgetting to call `track()` inside `get()`.** If `track()` is missing, `trigger()` never updates templates or watchers.
- **Forgetting to clear the previous timer in `set()`.** Without `clearTimeout(timeout)`, every keystroke still fires after `delay` ms instead of only the last keystroke.
- **Calling `customRef()` for simple validation.** For formatting or clamping values, a writable `computed({ get, set })` is usually simpler; save `customRef()` for async timing, rate-limiting, or custom storage hooks.

## Recap

- `customRef((track, trigger) => ({ get, set }))` builds a custom `Ref<T>` with full read/write interception.
- Always invoke `track()` inside `get()` and `trigger()` inside `set()` when subscribers should re-evaluate.
- Wrapping `customRef()` inside a `use*` composable lets components bind it directly with `v-model` or `watch()`.

**You have finished chapter 15 on reactivity internals.** Next, chapter 16 explores Vue's built-in components: `<Teleport>`, `<KeepAlive>`, async components, and `<Suspense>`.
