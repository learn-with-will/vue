---
slug: testing-stores-and-router
title: "Testing Pinia stores and Vue Router"
topic: testing-and-production
kind: task
summary: "Unit-test Pinia stores in isolation with setActivePinia(createPinia()) and test routed views using createMemoryHistory()."
goal: "Test Pinia stores, router navigation, and connected Vue components cleanly inside Vitest."
requires: [vitest-component-testing]
aliases: [testing-pinia-router]
api: ["setActivePinia()", "createMemoryHistory()", "global.plugins"]
tags: [testing, vitest, pinia, vue-router]
related: [vitest-component-testing, project-cafe-release]
---
## Why you need it

> **Key idea:** Give each test its own fresh **`createPinia()`** instance and **`createMemoryHistory()`** router so test cases never leak state or URL history into each other.

Corner Café's storefront connects components to both `useCartStore()` and Vue Router routes (`/drinks/:id`, `/checkout`). If tests share one global store or mutate real browser `window.location`, Test B fails whenever Test A adds items to the cart. Isolating Pinia and Router per test keeps every test fast, deterministic, and order-independent.

## Testing Pinia stores and connected components

> **Key idea:** Call **`setActivePinia(createPinia())`** in `beforeEach()` for store unit tests, or pass **`plugins: [createPinia()]`** in `mount(..., { global })` for component tests.

```typescript
// tests/cartStore.spec.ts
import { beforeEach, describe, expect, it } from 'vitest'
import { createPinia, setActivePinia, storeToRefs } from 'pinia'
import { useCartStore } from '../src/stores/cart'

describe('useCartStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('adds drinks and updates computed totals', () => {
    const store = useCartStore()
    const { itemCount, totalPrice } = storeToRefs(store)
    store.addDrink({ id: 1, name: 'Espresso', price: 3.0 })
    store.addDrink({ id: 1, name: 'Espresso', price: 3.0 })
    expect(itemCount.value).toBe(2)
    expect(totalPrice.value).toBe('6.00')
  })
})
```

For testing a component that calls `useCartStore()` internally, mount it with a fresh Pinia plugin: `mount(CartBadge, { global: { plugins: [createPinia()] } })`. (If you need mocked actions or pre-seeded state, `@pinia/testing` also provides `createTestingPinia`.)

## Testing routed views with `createMemoryHistory()`

> **Key idea:** Build a test router with **`createMemoryHistory()`**, await **`router.push(...)`** and **`router.isReady()`**, then pass `[router]` into `global.plugins`.

```typescript
// tests/routerView.spec.ts
import { describe, expect, it } from 'vitest'
import { createMemoryHistory, createRouter } from 'vue-router'
import { mount } from '@vue/test-utils'
import AppShell from '../src/AppShell.vue'

it('renders dynamic drink route and enforces auth guard', async () => {
  const router = createRouter({
    history: createMemoryHistory(),
    routes: [
      { path: '/drinks/:id', component: { template: '<h1>Drink {{ $route.params.id }}</h1>' } },
      { path: '/login', name: 'login', component: { template: '<h1>Login</h1>' } },
      { path: '/checkout', meta: { requiresAuth: true }, component: { template: '<h1>Checkout</h1>' } },
    ],
  })
  router.beforeEach((to) => { if (to.meta.requiresAuth) return { name: 'login' } })
  await router.push('/drinks/42')
  await router.isReady()
  const wrapper = mount(AppShell, { global: { plugins: [router] } })
  expect(wrapper.text()).toContain('Drink 42')
  await router.push('/checkout')
  expect(router.currentRoute.value.name).toBe('login')
})
```

> **You might think:** Using `createWebHistory()` in Vitest tests behaves identically to `createMemoryHistory()`.
>
> **Actually:** `createWebHistory()` mutates the shared test environment's `window.location` across tests. Always use `createMemoryHistory()` inside Vitest so each test gets an isolated in-memory history stack.

## Try it

**Step 1.** Add `tests/cartStore.spec.ts` using `beforeEach(() => setActivePinia(createPinia()))` and run `npx vitest run`.

**Step 2.** Add a second test verifying `clearCart()` resets `itemCount` to `0` and confirm both tests pass in any execution order.

## Common mistakes

- **Skipping `setActivePinia(createPinia())` before calling `useCartStore()` in a unit test.** Calling a store outside a mounted app without `setActivePinia` throws `"getActivePinia()" was called but there was no active Pinia`.
- **Forgetting `await router.isReady()` before mounting.** Mounting before `router.push` and `router.isReady()` settle causes `<RouterView>` to render empty on the first assertion.
- **Reusing a single global `router` singleton across multiple test files.** Construct a fresh `createRouter({ history: createMemoryHistory(), routes })` inside each test or helper.

## Recap

- Isolate Pinia unit tests by calling `setActivePinia(createPinia())` inside `beforeEach()`.
- Pass `global: { plugins: [createPinia(), router] }` when mounting store- or route-aware components.
- Always use `createMemoryHistory()` (and await `router.push` + `router.isReady()`) in Vitest router tests.

**You now know how to test components, stores, and routes in isolation.** Next, lesson 20.3 walks through diagnosing common Vue reactivity, template, and runtime error patterns.
