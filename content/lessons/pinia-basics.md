---
slug: pinia-basics
title: "Pinia setup and defining stores"
topic: pinia-state
kind: concept
summary: "Install Pinia 4, define setup and option stores with defineStore(), and understand why Pinia replaced Vuex."
goal: "Configure Pinia 4 in a Vue 3 app and write reactive setup stores with defineStore()."
requires: [guards-and-lazy-routes]
aliases: [pinia-setup, define-store, pinia-vs-vuex]
api: ["createPinia()", "defineStore()", "app.use(pinia)"]
tags: [pinia, state-management, defineStore, vuex]
related: [pinia-stores-in-practice, provide-inject-basics]
---
## Why you need it

> **Key idea:** **Pinia** gives unrelated pages and components one shared, typed, DevTools-friendly source of truth across your app.

Once Corner Café spans `/`, `/menu`, and `/checkout` routes, `App.vue` no longer owns everything inside one parent component. Sharing the shopping cart through `provide()` and `inject()` quickly gets awkward across independent routes and header badges. Pinia solves global state cleanly without prop drilling or boilerplate mutations.

> **Store:** a centralized reactive container created with Pinia's `defineStore()` that holds shared state, derived getters, and business actions across components and routes.

## Installing Pinia 4 and choosing setup stores

> **Key idea:** Register **`createPinia()`** in `src/main.ts` before `.mount()`, and define stores with **`defineStore('id', () => ...)`**.

Install Pinia (`npm install pinia`, v4.1+):

```typescript
// src/main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import { router } from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

Pinia supports two styles—**Option Stores** (`state`, `getters`, `actions`) and **Setup Stores** (a function mirroring `<script setup>`). Setup stores are flexible, work naturally with TypeScript and composables, and pair `ref()`, `computed()`, and `function`:

```typescript
// src/stores/cart.ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export interface DrinkItem { id: number; name: string; price: number }

export const useCartStore = defineStore('cart', () => {
  const lines = ref<Array<{ drink: DrinkItem; qty: number }>>([])
  const itemCount = computed(() => lines.value.reduce((s, l) => s + l.qty, 0))

  function addDrink(drink: DrinkItem) {
    const found = lines.value.find((l) => l.drink.id === drink.id)
    if (found) found.qty++
    else lines.value.push({ drink, qty: 1 })
  }

  return { lines, itemCount, addDrink }
})
```

Every property you `return` from a setup store becomes part of the store's public API. Remember to return every state `ref` you want Pinia DevTools and hydration to track.

## Pinia vs Vuex

> **Key idea:** **Pinia** is the official Vue state management library; **Vuex** is in maintenance mode for older apps.

| Feature | Pinia (v4) | Vuex (v4, maintenance) |
|---|---|---|
| Mutations | None—actions update state directly | Separate synchronous `mutations` required |
| TypeScript support | Full automatic inference out of the box | Complex manual type wrappers |
| Store structure | Flat modular `use*Store()` hooks | Nested string-namespaced modules |
| Setup syntax | `ref()`, `computed()`, `function` | Object options only |

> **You might think:** Every piece of component state should move into a Pinia store.
>
> **Actually:** Keep local UI state (such as whether one dropdown or modal is open) inside the component's own `ref()`. Only promote state to Pinia when multiple routes or distant components share it.

## Common mistakes

- **Calling `useCartStore()` at module top level before `app.use(createPinia())` runs.** Call `useCartStore()` inside component `<script setup>` or inside a router guard callback *after* Pinia is installed.
- **Reusing the same store ID string `'cart'` for two stores.** Every `defineStore('uniqueId', ...)` call must have a unique first string ID.
- **Forgetting to `return` a state `ref` from a setup store.** Unreturned refs remain private helpers and cannot be inspected or reset by Pinia DevTools.

## Recap

- Pinia 4 (`createPinia()`) is Vue's official, ESM-only global state library.
- Setup stores map cleanly from Composition API: `ref()` = state, `computed()` = getters, `function` = actions.
- Pinia removes Vuex's mutation boilerplate and gives full TypeScript inference.
- Call `use*Store()` inside `<script setup>` or functions after `app.use(createPinia())` executes.

**You now know how to set up Pinia 4 and define stores.** Next, lesson 14.2 uses state, getters, async actions, and `storeToRefs()` inside components.
