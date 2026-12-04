---
slug: watchers-effect-and-timing
title: "watchEffect, flush timing and cleanup"
topic: lifecycle-and-watchers
kind: task
summary: "Auto-track reactive dependencies with watchEffect(), control DOM flush timing, and cancel stale async work cleanly."
goal: "Use watchEffect() for multi-dependency side effects, pick pre/post/sync flush timing, and cancel stale work with onWatcherCleanup()."
requires: [watchers-watch]
aliases: [watch-effect, watch-flush-timing]
api: ["watchEffect()", "onWatcherCleanup()", "flush: 'post'"]
tags: [watchEffect, cleanup, flush-timing, reactivity]
related: [watchers-watch, dom-template-refs]
---
## Why you need it

> **Key idea:** **`watchEffect()`** runs immediately and tracks every reactive value read during its execution, removing duplicate source lists.

When Corner Café's live menu search depends on a search query, a selected category, and an availability toggle, listing all three sources twice in `watch([a, b, c], ...)` feels repetitive. Worse, if a fast customer types `"es"` and `"oat"` quickly, the slower `"es"` network reply could arrive second and overwrite `"oat"` unless you cancel stale requests.

## Automatic tracking with `watchEffect()`

> **Key idea:** **`watchEffect()`** runs right away on mount and re-runs whenever any reactive dependency read synchronously inside it changes.

```html
<!-- src/components/DrinkFetcher.vue -->
<script setup lang="ts">
import { onWatcherCleanup, ref, watchEffect } from 'vue'

const drinkId = ref(1)
const details = ref('Loading...')

watchEffect(async () => {
  const controller = new AbortController()
  onWatcherCleanup(() => controller.abort())

  const res = await fetch(`/api/drinks/${drinkId.value}`, {
    signal: controller.signal,
  })
  details.value = await res.text()
})
</script>
```

Notice two crucial rules about `watchEffect()`:
1. **Only synchronous reads before the first `await` are tracked.** Here `drinkId.value` is read on the `fetch(...)` call before `await` pauses the function. Any ref read *after* `await` is not tracked.
2. **`onWatcherCleanup()` (Vue 3.5+)** registers a cleanup callback that runs right before the watcher executes again or when the component unmounts, aborting outdated requests.

| Feature | `watch()` | `watchEffect()` |
|---|---|---|
| Initial run | Lazy by default (`immediate: false`) | Runs immediately on setup |
| Dependencies | Explicitly passed as first argument | Tracked automatically during sync execution |
| Previous value | Provides `(newVal, oldVal)` | Only sees current values |

## Flush timing: `'pre'`, `'post'`, and `'sync'`

> **Key idea:** Watchers default to **`flush: 'pre'`** (before Vue updates the DOM); pass **`flush: 'post'`** when your callback must inspect the updated DOM.

```typescript
// Run after Vue finishes patching the DOM
watch(
  drinkId,
  () => {
    console.log('DOM height:', document.body.scrollHeight)
  },
  { flush: 'post' },
)
```

- **`'pre'` (default):** batches multiple changes and runs *before* the component re-renders.
- **`'post'` (or `watchPostEffect()`):** runs *after* Vue updates the DOM so measurements reflect the new layout.
- **`'sync'`:** runs synchronously on every single mutation—rarely needed and skips batching.

> **You might think:** `watchEffect()` tracks every reactive variable anywhere inside an `async` callback.
>
> **Actually:** Vue stops collecting dependencies at the first `await`. Read every needed `.value` *before* `await`, or switch to `watch()` with explicit sources.

## Try it

**Step 1.** Put this debounced logger in `src/App.vue` and watch the browser console:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { onWatcherCleanup, ref, watchEffect } from 'vue'

const query = ref('espresso')
const status = ref('Idle')

watchEffect(() => {
  const term = query.value
  const timer = setTimeout(() => {
    status.value = `Searched: ${term}`
  }, 300)
  onWatcherCleanup(() => clearTimeout(timer))
})
</script>

<template>
  <input v-model="query" />
  <p>{{ status }}</p>
</template>
```

**Step 2.** Type quickly inside the input. Confirm `status` only updates once 300 ms after you stop typing because `onWatcherCleanup()` cancels earlier timers.

## Common mistakes

- **Reading a reactive value only after `await` in `watchEffect()`.** Vue will not re-run when that late value changes. Read dependencies before `await`.
- **Creating a watcher inside an `async` function or `setTimeout`.** Async-registered watchers are not automatically stopped on unmount; call the returned `stop()` handle yourself if created asynchronously.
- **Inspecting updated DOM dimensions in a default `'pre'` watcher.** Use `{ flush: 'post' }` or `watchPostEffect()`.

## Recap

- `watchEffect()` runs immediately and auto-tracks synchronous reactive reads.
- Read all dependencies before the first `await` inside an async `watchEffect()`.
- Register cleanup with `onWatcherCleanup()` (Vue 3.5+) to cancel stale fetches or timers.
- Use `{ flush: 'post' }` when a watcher needs to read the updated DOM.

**You now know how to use lifecycle hooks and both watcher APIs.** Next, chapter 7 splits Corner Café into reusable components with typed props and builds the interactive Cart project.
