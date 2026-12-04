---
slug: async-composables
title: "Reactive arguments and data-fetching composables"
topic: composables-guide
kind: task
summary: "Build async data-fetching composables that accept plain strings, refs, or getters with MaybeRefOrGetter and toValue()."
goal: "Write a reusable useCafeFetch composable that accepts reactive URLs via toValue() and cancels stale requests cleanly."
requires: [composables-basics]
aliases: [composable-arguments, fetch-composable]
api: ["toValue()", "MaybeRefOrGetter<T>", "watchEffect()"]
tags: [composables, fetch, toValue, async]
related: [composables-basics, ref-utilities]
---
## Why you need it

> **Key idea:** **`toValue()`** lets your composables accept a plain value, a `ref`, or a getter function `() => ...` through a single uniform API.

Corner Café's drink detail page needs to fetch drink ingredients whenever the selected drink ID changes. Sometimes a component passes a fixed string (`useCafeFetch('/api/menu')`), sometimes a `ref` (`url`), and sometimes a reactive getter (`() => '/api/drinks/' + id.value`). Writing three separate helpers or forcing every caller to wrap strings in `ref()` makes the composable clunky to use. `toValue()` (Vue 3.3+) handles all three input forms cleanly.

## Normalizing inputs with `MaybeRefOrGetter` and `toValue()`

> **Key idea:** Type flexible parameters with **`MaybeRefOrGetter<T>`** and read them inside `watchEffect()` using **`toValue(arg)`**.

```typescript
// src/composables/useCafeFetch.ts
import { ref, toValue, watchEffect, type MaybeRefOrGetter } from 'vue'

export function useCafeFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<string | null>(null)
  const loading = ref(false)
  watchEffect(async (onCleanup) => {
    const controller = new AbortController()
    onCleanup(() => controller.abort())
    loading.value = true
    error.value = null
    try {
      const res = await fetch(toValue(url), { signal: controller.signal })
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      data.value = (await res.json()) as T
    } catch (e) {
      if ((e as Error).name !== 'AbortError') error.value = (e as Error).message
    } finally {
      loading.value = false
    }
  })
  return { data, error, loading }
}
```

Look closely at what `toValue(url)` does inside `watchEffect`:
- If `url` is a plain string `'/api/menu'`, `toValue(url)` returns `'/api/menu'`.
- If `url` is a `Ref<string>`, `toValue(url)` reads `url.value` so `watchEffect` tracks it.
- If `url` is a getter `() => '/api/drinks/' + id.value`, `toValue(url)` invokes the getter so `watchEffect` tracks `id.value`.

And because `onCleanup(() => controller.abort())` runs before any re-fetch or unmount, rapid clicks never let an older response overwrite a newer drink!

## Calling the composable in a component

> **Key idea:** Pass either a static string or a reactive getter `() => ...` depending on whether the fetch should re-run on state changes.

```html
<!-- src/components/DrinkDetails.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import { useCafeFetch } from '../composables/useCafeFetch'

interface DrinkInfo { name: string; calories: number }
const selectedId = ref(1)
const { data, error, loading } = useCafeFetch<DrinkInfo>(
  () => `/api/drinks/${selectedId.value}`,
)
</script>

<template>
  <button type="button" @click="selectedId++">Next drink</button>
  <p v-if="loading">Loading drink...</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else-if="data">{{ data.name }} ({{ data.calories }} kcal)</p>
</template>
```

> **You might think:** Calling `toValue(url)` once outside `watchEffect()` is enough to make the composable reactive.
>
> **Actually:** Reading `toValue(url)` outside `watchEffect()` only reads the initial string once and stops tracking changes. Always call `toValue(url)` **inside** `watchEffect()` (or `computed()`).

## Try it

**Step 1.** Add `src/composables/useCafeFetch.ts` to your project and run `npx vue-tsc --noEmit` to verify the `MaybeRefOrGetter<string>` generic types.

**Step 2.** Wire `DrinkDetails.vue` with a mock endpoint or test handler and verify that changing `selectedId` aborts any pending request and resets `error` before fetching again.

## Common mistakes

- **Calling `toValue(url)` outside `watchEffect()` or `computed()`.** That captures only the initial value and never re-fetches when the reactive ref or getter changes.
- **Showing `AbortError` as a user-facing error.** When a user clicks fast, `controller.abort()` intentionally throws `AbortError`; ignore it in your `catch` block so the loading state stays clean.
- **Using `unref()` instead of `toValue()` on getter functions.** `unref()` does **not** invoke getter functions (`() => ...`); `toValue()` handles refs, values, and getters alike.

## Recap

- Type reactive composable parameters as `MaybeRefOrGetter<T>`.
- Call `toValue(arg)` inside `watchEffect()` or `computed()` so strings, refs, and getters all work reactively.
- Pair `AbortController` with `onCleanup()` (or `onWatcherCleanup()`) to prevent race conditions.
- Filter out `AbortError` so cancelled stale fetches do not flash error banners.

**You now know how to build reactive async composables.** Next, lesson 12.3 covers Vue's ref utility helpers (`toRef`, `toRefs`, `unref`, and `isRef`).
