---
slug: dynamic-and-nested-routes
title: "Dynamic, nested and programmatic routes"
topic: routing
kind: task
summary: "Read URL params with useRoute(), nest child routes with nested RouterView outlets, and navigate from script with useRouter()."
goal: "Configure dynamic :id routes, nested child layouts, and programmatic navigation using useRoute() and useRouter()."
requires: [router-basics]
aliases: [dynamic-routes, nested-routes, programmatic-navigation]
api: ["useRoute()", "useRouter()", "children"]
tags: [vue-router, params, nested-routes, navigation]
related: [router-basics, guards-and-lazy-routes]
---
## Why you need it

> **Key idea:** Dynamic segments like **`/drinks/:id`** let one component render hundreds of drinks, while **`useRouter()`** triggers navigation after form submissions or actions.

Corner Café cannot write separate route entries for `/drinks/1`, `/drinks/2`, and `/drinks/99`. Nor can a checkout button redirect to `/order-confirmed` with `<RouterLink>` when it must validate and submit the cart first. Dynamic parameters, nested route layouts, and programmatic navigation solve all three needs cleanly.

## Dynamic params and watching parameter changes

> **Key idea:** Declare dynamic parameters with **`:param`**, read them via **`useRoute()`**, and **watch** `route.params` because Vue reuses the same component instance across parameter changes.

```typescript
// src/router/index.ts (route snippet)
const routes = [
  { path: '/drinks/:id', name: 'drink-detail', component: DrinkDetailView },
]
```

```html
<!-- src/views/DrinkDetailView.vue -->
<script setup lang="ts">
import { watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

watch(
  () => route.params.id,
  (newId) => {
    console.log('Load drink details for ID:', newId)
  },
  { immediate: true },
)

function backToMenu() {
  router.push({ name: 'menu' })
}
</script>

<template>
  <h2>Drink #{{ route.params.id }}</h2>
  <button type="button" @click="backToMenu">Back to menu</button>
</template>
```

> **You might think:** Navigating from `/drinks/1` to `/drinks/2` unmounts and remounts `DrinkDetailView` so `onMounted()` runs again.
>
> **Actually:** Vue Router **reuses** the mounted `DrinkDetailView` instance for performance, so `onMounted()` does **not** re-run. Watch `() => route.params.id` (or use `onBeforeRouteUpdate`) to react to parameter changes.

## Nested routes and programmatic navigation

> **Key idea:** Add a **`children`** array on a parent route whose component renders a nested **`<RouterView />`**, and call **`router.push()`** or **`router.replace()`** from script.

```typescript
// src/router/index.ts (nested routes)
{
  path: '/account',
  component: AccountLayout,
  children: [
    { path: '', component: AccountOverview },      // matches /account
    { path: 'orders', component: OrderHistory },   // matches /account/orders
  ],
}
```

Notice there is **no leading slash** on `'orders'`. A child path without `/` appends to `/account` (`/account/orders`), whereas `'/orders'` would match at the root.

| Method | Effect on browser history |
|---|---|
| `router.push({ name: 'menu' })` | Adds a new entry (Back returns here) |
| `router.replace('/login')` | Replaces current entry (no Back to old page) |
| `router.go(-1)` | Steps backward one entry in history |

## Try it

**Step 1.** Add `/drinks/:id` to your router and create `DrinkDetailView.vue` with `<RouterLink to="/drinks/1">` and `<RouterLink to="/drinks/2">`.

**Step 2.** Switch directly between Drink 1 and Drink 2 and confirm the `watch(() => route.params.id, ...)` callback logs each new ID even though the component stayed mounted.

## Common mistakes

- **Confusing `useRoute()` with `useRouter()`.** `useRoute()` returns the **current route location** (`params`, `query`, `path`); `useRouter()` returns the **router instance** (`push`, `replace`, `back`).
- **Putting a leading `/` on nested `children` paths.** Writing `path: '/orders'` inside `children` breaks nesting and matches `/orders` at the root. Omit the leading slash (`path: 'orders'`).
- **Relying only on `onMounted()` inside `/drinks/:id`.** Navigating between two different drink IDs reuses the component without re-running `onMounted()`.

## Recap

- Declare dynamic route segments with `:id` and inspect them through `useRoute().params`.
- Watch `() => route.params.id` because Vue Router reuses the same component when only parameters change.
- Nest sub-pages inside a parent route's `children` array and render them via an inner `<RouterView />`.
- Navigate from JavaScript handlers with `useRouter().push(...)` or `.replace(...)`.

**You now know how to build dynamic and nested routes.** Next, lesson 13.3 protects routes with navigation guards and splits bundle code per route.
