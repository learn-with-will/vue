---
slug: project-cafe-cart
title: "Project: Corner Café interactive cart"
topic: components-and-props
kind: build
summary: "Build a multi-component Corner Café menu and interactive cart using typed props, reactive defaults, and fallthrough click forwarding."
goal: "Combine multiple components, typed props with defaults, inheritAttrs forwarding, and computed cart totals in a Corner Café app."
requires: [data-flow-and-attrs]
aliases: []
api: ["defineProps()", "defineOptions()", "v-bind=\"$attrs\""]
tags: [project, components, props, cart]
related: [component-props, data-flow-and-attrs, component-emits]
---
## What you'll build

> **Key idea:** Connect a reusable **`DrinkTile.vue`** child component to **`App.vue`** to build Corner Café's interactive shopping cart.

You will finish Track 1 by building a two-panel Corner Café ordering app:
- `src/components/DrinkTile.vue`: displays each drink's `name`, `price`, and optional `badge` (default `'House Pick'` via Vue 3.5 destructuring), and forwards `@click` onto its **Add to cart** `<button>` via `defineOptions({ inheritAttrs: false })` and `v-bind="$attrs"`.
- `src/App.vue`: renders the drink grid with `v-for`, maintains the `cart` array ref, increments or decrements item quantities, and calculates the live grand total with `computed()`.

## Steps

**Step 1. Create `src/components/DrinkTile.vue`.** Add `defineOptions({ inheritAttrs: false })` and destructure `{ name, price, badge = 'House Pick' }` from `defineProps<{ name: string; price: number; badge?: string }>()`. Put `v-bind="$attrs"` on the `<button>` inside `<article>`.

**Step 2. Set up menu and cart state in `src/App.vue`.** Import `DrinkTile`, define `Drink` and `CartLine` interfaces, create a `menu` array with three drinks (omit `badge` on one to verify the default), and initialize `cart = ref<CartLine[]>([])`.

**Step 3. Add `addToCart`, `removeOne`, and `total` computed.** When `addToCart(drink)` runs, increment `existing.qty` if found or push `{ drink, qty: 1 }`. When `removeOne(id)` runs, decrement quantity and filter out zero-count lines. Compute `total` with `.reduce()` and `.toFixed(2)`.

**Step 4. Wire `<DrinkTile>` and the cart panel.** Render `<DrinkTile>` for each drink with `:key="d.id"`, `:name="d.name"`, `:price="d.price"`, `:badge="d.badge"`, and `@click="addToCart(d)"`. Render `<p v-if="cart.length === 0">` or the keyed cart `<ul>`.

## Check your work

1. Run `npm run dev` and confirm `Oat Latte` displays the default `House Pick` badge.
2. Click **Add to cart** on `Espresso` once and `Oat Latte` twice.
3. Confirm the cart lists `Espresso × 1` and `Oat Latte × 2` with `Cart ($12.00)`.
4. Click outside the button inside a card (on the drink title); confirm it does **not** add to the cart because `inheritAttrs: false` moved `@click` onto `<button>`.

## Solution

```html
<!-- src/components/DrinkTile.vue -->
<script setup lang="ts">
defineOptions({ inheritAttrs: false })

const { name, price, badge = 'House Pick' } = defineProps<{
  name: string
  price: number
  badge?: string
}>()
</script>

<template>
  <article class="drink-card">
    <header>
      <h3>{{ name }}</h3>
      <span class="badge">{{ badge }}</span>
    </header>
    <p>${{ price.toFixed(2) }}</p>
    <button type="button" v-bind="$attrs">Add to cart</button>
  </article>
</template>
```

```html
<!-- src/App.vue (state) -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import DrinkTile from './components/DrinkTile.vue'

interface Drink { id: number; name: string; price: number; badge?: string }
interface CartLine { drink: Drink; qty: number }

const menu: Drink[] = [
  { id: 1, name: 'Espresso', price: 3.0, badge: 'Bold' },
  { id: 2, name: 'Oat Latte', price: 4.5 },
  { id: 3, name: 'Matcha', price: 4.75, badge: 'Iced' },
]
const cart = ref<CartLine[]>([])
</script>
```

```html
<!-- src/App.vue (cart logic) -->
<script setup lang="ts">
function addToCart(drink: Drink) {
  const existing = cart.value.find((line) => line.drink.id === drink.id)
  if (existing) existing.qty++
  else cart.value.push({ drink, qty: 1 })
}
function removeOne(id: number) {
  cart.value = cart.value
    .map((line) => (line.drink.id === id ? { ...line, qty: line.qty - 1 } : line))
    .filter((line) => line.qty > 0)
}
const total = computed(() =>
  cart.value.reduce((sum, line) => sum + line.drink.price * line.qty, 0).toFixed(2),
)
</script>
```

```html
<!-- src/App.vue (template) -->
<template>
  <main class="layout">
    <section class="grid">
      <DrinkTile
        v-for="d in menu" :key="d.id"
        :name="d.name" :price="d.price" :badge="d.badge"
        @click="addToCart(d)"
      />
    </section>
    <aside class="cart">
      <h2>Cart (${{ total }})</h2>
      <p v-if="cart.length === 0">Cart is empty.</p>
      <ul v-else>
        <li v-for="line in cart" :key="line.drink.id">
          {{ line.drink.name }} × {{ line.qty }}
          <button type="button" @click="removeOne(line.drink.id)">-</button>
        </li>
      </ul>
    </aside>
  </main>
</template>
```

## Recap

- Splitting `DrinkTile.vue` out of `App.vue` keeps display markup reusable and clean.
- Vue 3.5 prop destructuring handles typed defaults like `badge = 'House Pick'` cleanly.
- `defineOptions({ inheritAttrs: false })` plus `v-bind="$attrs"` routes fallthrough click listeners directly to the inner `<button>`.

**You have finished Track 1 (Foundations)!** Next, Track 2 opens with chapter 8, teaching child-to-parent communication with typed custom events and `defineModel()`.
