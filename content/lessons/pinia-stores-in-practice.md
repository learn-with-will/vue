---
slug: pinia-stores-in-practice
title: "State, getters, actions and storeToRefs"
topic: pinia-state
kind: task
summary: "Read and mutate Pinia store state, write derived getters and async actions, and destructure safely with storeToRefs()."
goal: "Consume Pinia stores in components using storeToRefs() for reactive state/getters and direct destructuring for actions."
requires: [pinia-basics]
aliases: [store-state, store-getters, store-actions, store-to-refs]
api: ["storeToRefs()", "$patch()", "$reset()"]
tags: [pinia, storeToRefs, getters, actions]
related: [pinia-basics, project-cafe-storefront]
---
## Why you need it

> **Key idea:** A Pinia store is wrapped in `reactive()`, so destructuring state or getters directly breaks reactivity unless you wrap the store with **`storeToRefs()`**.

When building Corner Café's navigation bar and checkout screen, writing `cartStore.itemCount` and `cartStore.totalPrice` everywhere works, yet most developers prefer `const { itemCount, totalPrice } = ...` for concise templates. Doing `const { itemCount } = useCartStore()` silently turns `itemCount` into a frozen number that stops updating when drinks are added! `storeToRefs()` keeps every state property and getter reactive.

> **storeToRefs:** a Pinia helper that extracts reactive `ref`s for a store's state and getters while skipping its action functions.

## Destructuring safely with `storeToRefs()`

> **Key idea:** Destructure **state and getters** through **`storeToRefs(store)`**, and destructure **actions** directly from **`store`**.

```html
<!-- src/components/CartBadge.vue -->
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCartStore } from '../stores/cart'

const cartStore = useCartStore()
// State & getters stay reactive:
const { lines, itemCount } = storeToRefs(cartStore)
// Actions are plain functions — destructure straight from cartStore:
const { addDrink } = cartStore
</script>

<template>
  <button type="button" @click="addDrink({ id: 1, name: 'Espresso', price: 3 })">
    Cart: {{ itemCount }} ({{ lines.length }} kinds)
  </button>
</template>
```

Notice that Pinia 4 also safely skips nullish values inside `storeToRefs` and improves development diagnostics when stores are misused.

## Async actions, `$patch()`, and `$reset()`

> **Key idea:** Actions can be **`async`** and handle `fetch()`, while **`$patch()`** batches multiple state changes into a single update.

```typescript
// src/stores/menu.ts
import { ref } from 'vue'
import { defineStore } from 'pinia'
import type { DrinkItem } from './cart'

export const useMenuStore = defineStore('menu', () => {
  const drinks = ref<DrinkItem[]>([])
  const loading = ref(false)

  async function loadMenu() {
    loading.value = true
    try {
      const res = await fetch('/api/menu')
      drinks.value = (await res.json()) as DrinkItem[]
    } finally {
      loading.value = false
    }
  }

  function clearMenu() {
    drinks.value = []
  }

  return { drinks, loading, loadMenu, clearMenu }
})
```

In an **Option Store**, `store.$reset()` restores state to its initial values out of the box. In a **Setup Store**, define your own `clearCart()` or `$reset()` function in the store because Vue does not automatically clone setup factory closures.

| Operation | How to write it | Notes |
|---|---|---|
| Read/destructure state & getters | `const { itemCount } = storeToRefs(store)` | Keeps reactivity intact |
| Destructure actions | `const { addDrink } = store` | Functions do not need refs |
| Batch multiple state edits | `store.$patch({ note: 'Hot', tip: 2 })` | Groups DevTools timeline entries |
| Async network call | `async function loadMenu() { ... }` | Update state refs cleanly around `await` |

> **You might think:** Passing `storeToRefs(store)` also wraps action functions into refs.
>
> **Actually:** `storeToRefs()` ignores all functions and non-reactive values—it only creates refs for state properties and getters. Extract actions straight from `store`.

## Try it

**Step 1.** Create `src/components/CartBadge.vue` using `storeToRefs(cartStore)` for `itemCount`.

**Step 2.** Render `<CartBadge />` in two sibling views and click the button in one—confirm both displays stay synchronized automatically.

## Common mistakes

- **Destructuring state without `storeToRefs()`.** Writing `const { itemCount } = useCartStore()` freezes `itemCount` at its initial value (`0`) forever.
- **Trying to pull an action from `storeToRefs(store)`.** `const { addDrink } = storeToRefs(store)` makes `addDrink` `undefined`. Destructure actions directly from `store`.
- **Calling built-in `store.$reset()` on a Setup Store without implementing one.** Setup stores require an explicit reset action (or a Pinia plugin) because they do not declare a `state: () => ({ ... })` factory.

## Recap

- Always wrap a Pinia store in `storeToRefs(store)` when destructuring reactive state or getters.
- Destructure action functions directly from `const store = use*Store()`.
- Setup stores handle `async` actions naturally using standard `async`/`await` and `try`/`finally`.
- Provide an explicit reset function inside setup stores instead of relying on built-in `$reset()`.

**You now know how to use Pinia stores safely across components.** Next, lesson 14.3 finishes Track 2 by combining Vue Router 5 and Pinia 4 in the Corner Café Storefront project.
