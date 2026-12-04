---
slug: project-cafe-release
title: "Project: Corner Café tested release"
topic: testing-and-production
kind: build
summary: "Combine typed generic components, Pinia 4 state, Vue Router 5, Vitest tests, vue-tsc type checking, and a clean Vite production build."
goal: "Verify a complete Corner Café release end to end with Vitest component/store/router tests, vue-tsc, and vite build."
requires: [vite-production-builds]
aliases: []
api: ["vue-tsc --noEmit", "vitest run", "vite build"]
tags: [project, capstone, testing, typescript, vite]
related: [vitest-component-testing, testing-stores-and-router, vite-production-builds]
---
## What you'll build

> **Key idea:** Ship a production-ready **Corner Café** application backed by passing **Vitest** tests, zero **`vue-tsc`** errors, and a clean **`vite build`**.

You will tie together all three tracks by verifying Corner Café's release checklist:
- **`src/components/GenericSelect.vue`:** a typed generic selector (`generic="T extends { id: string; label: string }"`) for picking drinks cleanly.
- **`src/stores/cart.ts`:** the Pinia 4 setup store tested via `setActivePinia(createPinia())`.
- **`tests/release.spec.ts`:** an automated Vitest suite verifying generic selection, Pinia store totals, and Vue Router navigation together.
- **Release pipeline:** `npx vue-tsc --noEmit`, `npx vitest run`, and `npx vite build` all passing with zero errors.

## Steps

**Step 1. Verify the generic selector (`src/components/GenericSelect.vue`).** Keep `GenericSelect.vue` from chapter 19 with constrained `generic="T extends { id: string; label: string }"`, typed `defineEmits<{ select: [item: T] }>()`, and `defineSlots`.

**Step 2. Write the integrated test suite (`tests/release.spec.ts`).** Mount `GenericSelect` with typed Corner Café drinks, click a drink button, pass the emitted `item` into `useCartStore().addDrink(...)`, and assert both `itemCount` and `totalPrice` update accurately.

**Step 3. Add a router navigation assertion.** Mount a test `createRouter({ history: createMemoryHistory(), ... })` shell and verify navigating to `/cart` displays the newly added drink from the shared Pinia store.

**Step 4. Run the full release check.** Execute `npx vue-tsc --noEmit && npx vitest run && npx vite build`, then inspect the generated `dist/` output with `npx vite preview`.

## Check your work

1. `npx vue-tsc --noEmit` exits with code `0` and zero TypeScript errors across `.ts` and `.vue` files.
2. `npx vitest run` reports all test files and tests passing.
3. `npx vite build` outputs `dist/index.html` and hashed chunks under `dist/assets/`.

## Solution

```typescript
// tests/release.spec.ts
import { beforeEach, describe, expect, it } from 'vitest'
import { createPinia, setActivePinia, storeToRefs } from 'pinia'
import { mount } from '@vue/test-utils'
import GenericSelect from '../src/components/GenericSelect.vue'
import { useCartStore } from '../src/stores/cart'

interface CafeOption { id: string; label: string; price: number }

describe('Corner Café release check', () => {
  beforeEach(() => setActivePinia(createPinia()))

  it('connects generic selector and Pinia cart', async () => {
    const store = useCartStore()
    const { itemCount, totalPrice } = storeToRefs(store)
    const drinks: CafeOption[] = [{ id: '1', label: 'Oat Latte', price: 4.5 }]
    const selector = mount(GenericSelect<CafeOption>, { props: { items: drinks } })
    await selector.find('button').trigger('click')
    const picked = selector.emitted('select')![0][0] as CafeOption
    store.addDrink({ id: Number(picked.id), name: picked.label, price: picked.price })
    expect(itemCount.value).toBe(1)
    expect(totalPrice.value).toBe(4.5)
  })
})
```

```typescript
// tests/release.spec.ts (router integration test)
it('shares cart count across memory-history routes', async () => {
  const pinia = createPinia()
  setActivePinia(pinia)
  useCartStore().addDrink({ id: 2, name: 'Espresso', price: 3.0 })
  const CartView = defineComponent({
    setup: () => ({ cart: useCartStore() }),
    template: '<p>Items: {{ cart.itemCount }}</p>',
  })
  const router = createRouter({
    history: createMemoryHistory(),
    routes: [{ path: '/cart', component: CartView }],
  })
  await router.push('/cart')
  await router.isReady()
  const app = mount({ template: '<RouterView />' }, { global: { plugins: [pinia, router] } })
  expect(app.text()).toContain('Items: 1')
})
```

```bash
# Release verification command
npx vue-tsc --noEmit && npx vitest run && npx vite build
```

## Recap

- Type-checking (`vue-tsc`), unit/component testing (`vitest`), and production bundling (`vite build`) form a fast, reliable release gate.
- Generic SFCs, Pinia 4 stores, and Vue Router 5 routes compose cleanly and remain straightforward to test with `createMemoryHistory()` and `createPinia()`.
- Running `vite preview` lets you inspect the real compiled `dist/` bundle before deploying.

**Congratulations — you have completed the entire Vue Learn path!** You can now build, type-check, test, debug, and ship modern Vue 3.5 applications with confidence.
