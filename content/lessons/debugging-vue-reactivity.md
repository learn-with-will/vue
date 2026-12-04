---
slug: debugging-vue-reactivity
title: "Fixing lost reactivity and template bugs"
topic: testing-and-production
kind: troubleshoot
summary: "Diagnose lost reactivity from destructuring, Vue runtime warnings, DevTools inspection, and global error handling."
goal: "Identify and fix common Vue reactivity drops, template warnings, and unhandled component errors systematically."
requires: [testing-stores-and-router]
aliases: []
api: ["onErrorCaptured()", "app.config.errorHandler", "Vue DevTools"]
tags: [debugging, reactivity, troubleshooting, error-handling]
related: [reactive-state, pinia-stores-in-practice, list-rendering]
---
## What you see

> **Key idea:** When Vue UI stops updating or logs a runtime warning, check **where reactivity was unwrapped early** or capture errors cleanly with **`onErrorCaptured()`**.

A Corner Café feature stops updating on screen or logs one of these symptoms in the browser console:
- Adding a drink updates Pinia DevTools, yet the navbar badge stays stuck at `Cart (0)`.
- Sorting drinks moves text labels while leaving checkmarks on the wrong rows.
- A parent passes a prop, the child mutates it, and Vue logs: `[Vue warn]: Attempting to mutate prop "price". Props are readonly.`
- An unhandled error inside a child component crashes part of the view silently without an error banner.

## Why it happens

1. **Unwrapping a `reactive()` object or Pinia store early.** Writing `const { itemCount } = useCartStore()` or `let { cups } = reactive({ cups: 1 })` reads the current primitive (`0` or `1`) once, breaking the Proxy connection.
2. **Missing or unstable `v-for` keys.** Using `:key="index"` ties DOM state to array position rather than item identity (`drink.id`).
3. **Mixing `v-if` and `v-for` on one element.** `v-if` evaluates before `v-for` in Vue 3, logging `Property "drink" was accessed during render but is not defined on instance`.
4. **Uncaught component errors.** Errors inside child render functions or lifecycle hooks propagate up the component tree until a boundary catches them.

| Symptom | Root cause | Lesson reference |
|---|---|---|
| Store badge stuck at `0` | Destructured `useCartStore()` without `storeToRefs()` | Lesson 14.2 |
| Local `reactive` property frozen | Destructured `reactive()` without `toRefs()` | Lessons 3.2, 12.3 |
| Wrong row keeps checkbox state | `:key="index"` on a filtered or sorted `v-for` list | Lesson 4.2 |
| `Property "drink" not defined` warning | `v-if="drink.available"` placed on the same tag as `v-for` | Lesson 4.2 |
| `Attempting to mutate prop` warning | Child mutated a `defineProps()` value directly | Lesson 7.3 |

## How to fix it

**Step 1. Inspect live reactive state in Vue DevTools.** Open the **Components** tab in Vue DevTools to verify whether the component's `ref` or Pinia store actually changed. If the state changed in DevTools while the template stayed stale, you unwrapped a `reactive()` property or `shallowRef` without triggering updates.

**Step 2. Restore reactive links where destructuring occurred:**

```typescript
// Broken: itemCount is a plain frozen number
const { itemCount } = useCartStore()

// Fixed: itemCount stays a reactive ComputedRef
const { itemCount } = storeToRefs(useCartStore())
```

**Step 3. Catch unexpected child errors with `onErrorCaptured()` and `app.config.errorHandler`:**

```html
<!-- src/components/ErrorBoundary.vue -->
<script setup lang="ts">
import { onErrorCaptured, ref } from 'vue'

const errorMessage = ref<string | null>(null)

onErrorCaptured((err) => {
  errorMessage.value = err.message
  return false // stops propagation upward
})
</script>

<template>
  <p v-if="errorMessage" role="alert">Something went wrong: {{ errorMessage }}</p>
  <slot v-else />
</template>
```

For app-wide logging (such as reporting errors to monitoring), register `app.config.errorHandler = (err, instance, info) => { ... }` in `src/main.ts` before `.mount('#app')`.

## Recap

- Check Vue DevTools first to see whether state failed to change or the template failed to track it.
- Wrap `reactive()` destructures with `toRefs()` and Pinia store destructures with `storeToRefs()`.
- Use unique primitive `:key="item.id"` values on dynamic lists and keep `v-if` off `v-for` elements.
- Catch descendant runtime errors locally with `onErrorCaptured()` (returning `false`) and globally with `app.config.errorHandler`.

**You now have a complete Vue debugging playbook.** Next, lesson 20.4 optimizes and builds your app for production with Vite 8.
