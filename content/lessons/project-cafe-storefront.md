---
slug: project-cafe-storefront
title: "Project: Corner Café storefront"
topic: pinia-state
kind: build
summary: "Build a multi-page Corner Café storefront combining Vue Router 5 dynamic routes, Pinia 4 cart state, and reusable components."
goal: "Build a multi-route Corner Café web app connecting Vue Router 5 navigation with a shared Pinia 4 cart store."
requires: [pinia-stores-in-practice]
aliases: []
api: ["createRouter()", "defineStore()", "storeToRefs()"]
tags: [project, vue-router, pinia, storefront]
related: [router-basics, pinia-stores-in-practice, vitest-component-testing]
---
## What you'll build

> **Key idea:** Unify **Vue Router 5**, **Pinia 4**, and **component composition** into a multi-page Corner Café storefront.

You will wire together three parts of a real application:
- **`src/stores/cart.ts`:** a Pinia 4 setup store holding `lines`, `itemCount`, `totalPrice`, `addDrink()`, and `clearCart()`.
- **`src/router/index.ts`:** lazy-loaded routes for `/`, `/drinks/:id`, and `/cart`.
- **`src/App.vue` + views:** a persistent top bar with `<RouterLink>` and a live `storeToRefs()` cart counter badge, a menu grid linking to `/drinks/:id`, and a checkout view that clears the cart and navigates home programmatically.

## Steps

**Step 1. Create the Pinia cart store (`src/stores/cart.ts`).** Use `defineStore('cart', ...)` with `lines = ref(...)`, computed `itemCount` and `totalPrice`, plus `addDrink(drink)` and `clearCart()` actions.

**Step 2. Configure lazy routes (`src/router/index.ts`).** Register `/` (`MenuView.vue`), `/drinks/:id` (`DrinkDetailView.vue`), and `/cart` (`CartView.vue`) using dynamic `() => import(...)` imports.

**Step 3. Install Pinia and Router in `src/main.ts`.** Chain `createApp(App).use(createPinia()).use(router).mount('#app')`.

**Step 4. Build the shell (`App.vue`) and views (`MenuView.vue`, `CartView.vue`).** Use `storeToRefs(cartStore)` in `App.vue` to display `Cart ({{ itemCount }})` in the nav bar. On `CartView.vue`, add a **Place Order** button that calls `cartStore.clearCart()` and redirects with `router.push('/')`.

## Check your work

1. Start `npm run dev` and open `/`.
2. Add two drinks from `MenuView.vue` and confirm the header `<RouterLink to="/cart">` updates live to `Cart (2)`.
3. Click a drink name to open `/drinks/1` and verify the route parameter renders without a full page reload.
4. Open `/cart`, click **Place Order**, and verify the cart empties (`Cart (0)`) and the router redirects back to `/`.

## Solution

```typescript
// src/stores/cart.ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export interface DrinkItem { id: number; name: string; price: number }

export const useCartStore = defineStore('cart', () => {
  const lines = ref<Array<{ drink: DrinkItem; qty: number }>>([])
  const itemCount = computed(() => lines.value.reduce((s, l) => s + l.qty, 0))
  const totalPrice = computed(() =>
    lines.value.reduce((s, l) => s + l.drink.price * l.qty, 0).toFixed(2),
  )
  function addDrink(drink: DrinkItem) {
    const found = lines.value.find((l) => l.drink.id === drink.id)
    if (found) found.qty++
    else lines.value.push({ drink, qty: 1 })
  }
  function clearCart() { lines.value = [] }
  return { lines, itemCount, totalPrice, addDrink, clearCart }
})
```

```typescript
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'menu', component: () => import('../views/MenuView.vue') },
    { path: '/drinks/:id', name: 'drink', component: () => import('../views/DrinkDetailView.vue') },
    { path: '/cart', name: 'cart', component: () => import('../views/CartView.vue') },
  ],
})
```

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCartStore } from './stores/cart'

const { itemCount } = storeToRefs(useCartStore())
</script>

<template>
  <nav class="nav">
    <RouterLink to="/">Corner Café Menu</RouterLink>
    <RouterLink to="/cart">Cart ({{ itemCount }})</RouterLink>
  </nav>
  <RouterView />
</template>
```

```html
<!-- src/views/CartView.vue -->
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useRouter } from 'vue-router'
import { useCartStore } from '../stores/cart'

const router = useRouter()
const cartStore = useCartStore()
const { lines, totalPrice } = storeToRefs(cartStore)
function placeOrder() {
  cartStore.clearCart()
  router.push({ name: 'menu' })
}
</script>

<template>
  <section>
    <h2>Your Order (${{ totalPrice }})</h2>
    <p v-if="lines.length === 0">Your cart is empty.</p>
    <ul v-else>
      <li v-for="l in lines" :key="l.drink.id">{{ l.drink.name }} × {{ l.qty }}</li>
    </ul>
    <button v-if="lines.length" type="button" @click="placeOrder">Place Order</button>
  </section>
</template>
```

## Recap

- Pinia stores persist shared cart state cleanly while users navigate across routes.
- `storeToRefs()` keeps navbar badges and checkout totals reactive when destructuring.
- Dynamic `() => import(...)` routes code-split each page view automatically.
- `useRouter().push()` redirects seamlessly after store actions complete.

**You have finished Track 2 (Building real apps)!** Next, Track 3 opens with chapter 15, exploring how Vue's Proxy reactivity works under the hood and how to build shallow and custom refs.
