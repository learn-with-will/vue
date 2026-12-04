---
slug: composables-basics
title: "Writing your first composable"
topic: composables-guide
kind: concept
summary: "Extract reusable stateful logic into Composition API composables, follow use* naming conventions, and clean up listeners safely."
goal: "Explain what a composable is, write a stateful use* function with lifecycle cleanup, and call it safely in script setup."
requires: [component-refs-and-next-tick]
aliases: [what-is-a-composable, mouse-tracker-composable, composable-conventions]
api: ["use*()", "onMounted()", "onUnmounted()"]
tags: [composables, composition-api, reuse, conventions]
related: [async-composables, ref-utilities]
---
## Why you need it

> **Key idea:** A **composable** extracts stateful reactive logic—such as timers, window listeners, or counters—into a plain TypeScript function you can reuse across any component.

Corner Café wants both the kitchen display and the customer cart header to track whether the customer is online (`navigator.onLine`), or track pointer coordinates for a custom menu tooltip. Copy-pasting `ref()`, `onMounted()`, and `onUnmounted()` into every component duplicates cleanup code and invites drift. Putting that stateful setup into a `useOnlineStatus()` function keeps the logic in one tested file while giving each component its own isolated state.

> **Composable:** a function using Vue's Composition API (by convention named `useSomething`) that encapsulates and returns reactive state and lifecycle behavior.

## Anatomy and conventions of a composable

> **Key idea:** Name composables **`use...`**, keep state created **inside** the function so callers do not share state by mistake, and return a plain object of refs.

```typescript
// src/composables/useWindowScroll.ts
import { onMounted, onUnmounted, ref } from 'vue'

export function useWindowScroll() {
  const y = ref(0)

  function update() {
    y.value = window.scrollY
  }

  onMounted(() => window.addEventListener('scroll', update))
  onUnmounted(() => window.removeEventListener('scroll', update))

  return { y }
}
```

```html
<!-- src/components/StickyHeader.vue -->
<script setup lang="ts">
import { useWindowScroll } from '../composables/useWindowScroll'

const { y } = useWindowScroll()
</script>

<template>
  <header :class="{ compact: y > 40 }">Corner Café</header>
</template>
```

Returning a plain object `{ y }` (instead of `reactive({ y })`) lets callers destructure `const { y } = useWindowScroll()` without losing reactivity, because `y` itself is a `Ref<number>`.

## Usage rules and SSR safety

> **Key idea:** Call composables **synchronously** at the top level of `<script setup>` (or inside another composable), never inside event handlers or after `await`.

| Convention | Why it matters |
|---|---|
| Start name with `use` | Signals to teammates and linters that lifecycle hooks or refs live inside |
| Create `ref()` inside the function | Ensures each component call gets independent state |
| Attach DOM listeners inside `onMounted` | Avoids `window is undefined` crashes during Server-Side Rendering (SSR) |
| Return `{ refA, fnB }` | Allows clean destructuring while keeping reactivity intact |

> **You might think:** Importing a composable shares one global `y` value across every component that calls it.
>
> **Actually:** Because `const y = ref(0)` runs inside `useWindowScroll()`, **every call creates fresh reactive state** for that component instance. (For shared global state, see Pinia in chapter 14.)

## Common mistakes

- **Calling a composable inside `@click` or after `await`.** Lifecycle hooks (`onMounted`, `onUnmounted`) inside the composable will fail to bind to the component instance. Always call composables synchronously in `<script setup>`.
- **Returning a `reactive()` wrapper from a composable.** Returning `reactive({ y })` breaks reactivity if the caller writes `const { y } = useWindowScroll()`. Always return a plain object containing `ref`s.
- **Forgetting `onUnmounted()` cleanup inside a composable.** Every `window.addEventListener` or `setInterval` started in `onMounted` must be cleaned up when the host component unmounts.

## Recap

- Composables are `use*` functions that encapsulate reusable reactive state and lifecycle hooks.
- Each call to a composable creates fresh, isolated state unless state is intentionally hoisted outside.
- Return a plain object of `ref`s so components can destructure cleanly (`const { y } = useWindowScroll()`).
- Call composables synchronously inside `<script setup>` and guard DOM/window access in `onMounted()`.

**You now know how to extract stateful logic into composables.** Next, lesson 12.2 teaches how composables accept reactive arguments using `MaybeRefOrGetter` and `toValue()`.
