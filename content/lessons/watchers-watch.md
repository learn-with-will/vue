---
slug: watchers-watch
title: "Watching reactive state with watch"
topic: lifecycle-and-watchers
kind: task
summary: "Trigger side effects when reactive values change using watch(), getter sources, immediate, deep, and once options."
goal: "Watch refs, getters, and reactive objects with watch() and configure immediate, deep, and once options properly."
requires: [component-lifecycle]
aliases: [watch-source, watch-options]
api: ["watch()", "immediate", "deep / once"]
tags: [watch, reactivity, side-effects, options]
related: [component-lifecycle, watchers-effect-and-timing]
---
## Why you need it

> **Key idea:** Use **`watch()`** when a change to reactive state must trigger a **side effect** such as saving to `localStorage` or calling an API.

`computed()` calculates values cleanly, yet it must stay pure and never make network requests or write to browser storage. When Corner Café's customer edits a search box or updates their cart, you need a way to react to that change and run an external task. `watch()` connects a reactive source to a side-effect callback.

> **Watcher:** a reactive observer created with `watch()` or `watchEffect()` that runs a callback when tracked reactive state changes.

## Watch sources: refs, getters, and arrays

> **Key idea:** Pass a **`ref`**, a **getter function `() => ...`**, a **`reactive` object**, or an **array** of sources as the first argument to `watch()`.

```html
<!-- src/components/OrderLookup.vue -->
<script setup lang="ts">
import { reactive, ref, watch } from 'vue'

const search = ref('')
const filter = reactive({ size: 'M', iced: false })
const status = ref('Type a drink name')

watch(search, (nextValue, prevValue) => {
  status.value = `Changed from "${prevValue}" to "${nextValue}"`
})

// Watch one property of a reactive object via a getter function:
watch(
  () => filter.size,
  (newSize) => {
    status.value = `Cup size set to ${newSize}`
  },
)
</script>
```

Notice the getter `() => filter.size`. Passing `filter.size` directly without `() =>` passes a plain string `'M'` instead of a reactive source, which causes Vue to warn and never re-run.

You can also watch multiple sources together by passing an array: `watch([search, () => filter.iced], ([nextSearch, nextIced]) => ...)`.

## Options: `immediate`, `deep`, and `once`

> **Key idea:** `watch()` is **lazy by default**; add `{ immediate: true }`, `{ deep: true }`, or `{ once: true }` (Vue 3.4+) when needed.

| Option | Default | What it changes |
|---|---|---|
| `immediate` | `false` | Runs the callback right away on setup with the initial value |
| `deep` | `false` (or `true` for a `reactive` root) | Fires on nested property changes inside an object or `ref` |
| `once` | `false` | Fires the callback only the first time the source changes (Vue 3.4+) |

> **You might think:** Watching a `ref` holding an object (`const cart = ref({ count: 1 })`) fires automatically when `cart.value.count++` runs.
>
> **Actually:** Watching a `ref` is shallow by default: it only fires when `cart.value` itself is replaced. Add `{ deep: true }` (or pass a numeric depth like `{ deep: 2 }` in Vue 3.5+) when mutating nested fields.

## Try it

**Step 1.** Test an immediate watcher in `src/App.vue`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref, watch } from 'vue'

const category = ref('Coffee')
const log = ref<string[]>([])

watch(
  category,
  (next) => {
    log.value.push(`Loaded ${next} menu`)
  },
  { immediate: true },
)
</script>

<template>
  <button type="button" @click="category = 'Tea'">Switch to Tea</button>
  <p>{{ log.join(' -> ') }}</p>
</template>
```

**Step 2.** Run `npm run dev`. Confirm `Loaded Coffee menu` appears immediately before clicking, and `Loaded Tea menu` appends when you click.

## Common mistakes

- **Passing a raw property instead of a getter.** Writing `watch(filter.size, cb)` passes `'M'`, not a reactive source. Wrap it in a getter: `watch(() => filter.size, cb)`.
- **Using `watch()` to compute derived strings or totals.** If the output is just data used in the template, `computed()` is simpler and avoids extra state variables.
- **Enabling `{ deep: true }` unnecessarily on huge arrays.** Deep traversal walks every nested property; prefer watching a specific getter or field whenever possible.

## Recap

- `watch()` runs a side-effect callback when an explicit reactive source changes.
- Pass a `ref`, a getter `() => obj.prop`, a `reactive` object, or an array of sources.
- `watch()` is lazy by default; pass `{ immediate: true }` to run on mount.
- Use `{ deep: true }` to observe nested changes inside a `ref`, and `{ once: true }` to run a watcher only once.

**You now know how to watch explicit sources with `watch()`.** Next, lesson 6.3 covers `watchEffect()`, DOM flush timing, and async cleanup with `onWatcherCleanup()`.
