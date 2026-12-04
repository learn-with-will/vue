---
slug: project-drink-card
title: "Project: the café drink card"
topic: reactivity-basics
kind: build
summary: "Build an interactive Corner Café drink card using ref state, computed prices, disabled bounds, and dynamic classes."
goal: "Build a working Vue component with ref state, computed line totals, disabled buttons, and conditional styling."
requires: [computed-guide]
aliases: []
api: ["ref()", "computed()", ":class"]
tags: [project, ref, computed, bindings]
related: [ref-state, computed-guide, conditional-rendering]
---
## What you'll build

> **Key idea:** Combine **`ref()`**, **`computed()`**, and **template bindings** into one interactive Corner Café drink card.

You will build an interactive `Oat Latte` order card inside `src/App.vue` with:
- A `+` and `-` quantity stepper that prevents dropping below `1` cup (`:disabled`).
- An **Extra shot (+$0.75)** toggle button that highlights the card with `:class`.
- Live `computed()` values for the unit price and formatted order total.

## Steps

**Step 1. Declare source state with `ref()`.** Inside `<script setup lang="ts">`, define constants for `drinkName` (`'Oat Latte'`), `basePrice` (`4.5`), and `shotPrice` (`0.75`). Create two refs: `quantity = ref(1)` and `extraShot = ref(false)`.

**Step 2. Derive prices and button state with `computed()`.** Add three computed properties:
- `unitPrice`: adds `shotPrice` when `extraShot.value` is `true`.
- `totalPrice`: multiplies `unitPrice.value * quantity.value` and formats with `.toFixed(2)`.
- `canDecrement`: returns `quantity.value > 1`.

**Step 3. Wire the template bindings.** Render the card inside `<article class="card" :class="{ upgraded: extraShot }">`. Bind `:disabled="!canDecrement"` on the `-` button, toggle `extraShot = !extraShot` on the shot button, and display `{{ totalPrice }}`.

**Step 4. Add scoped styles.** Style `.card`, `.upgraded`, and `.row` inside `<style scoped>` so the extra-shot upgrade clearly highlights the card border.

## Check your work

1. Start `npm run dev` and open the app in your browser.
2. Confirm the initial unit price reads `$4.50`, quantity is `1`, and the `-` button is disabled.
3. Click `+` to set quantity to `2`; confirm `-` becomes enabled and total reads `$9.00`.
4. Click **Add extra shot**; confirm unit price becomes `$5.25`, total becomes `$10.50`, and the green border highlight appears.

## Solution

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'

const drinkName = 'Oat Latte'
const basePrice = 4.5
const shotPrice = 0.75

const quantity = ref(1)
const extraShot = ref(false)

const unitPrice = computed(() => basePrice + (extraShot.value ? shotPrice : 0))
const totalPrice = computed(() => (unitPrice.value * quantity.value).toFixed(2))
const canDecrement = computed(() => quantity.value > 1)
</script>
```

```html
<!-- src/App.vue (template) -->
<template>
  <article class="card" :class="{ upgraded: extraShot }">
    <h2>{{ drinkName }}</h2>
    <p>Unit price: ${{ unitPrice.toFixed(2) }}</p>
    <button type="button" @click="extraShot = !extraShot">
      {{ extraShot ? 'Remove extra shot' : 'Add extra shot (+$0.75)' }}
    </button>
    <div class="row">
      <button type="button" :disabled="!canDecrement" @click="quantity--">-</button>
      <span>{{ quantity }}</span>
      <button type="button" @click="quantity++">+</button>
    </div>
    <p class="total">Total: ${{ totalPrice }}</p>
  </article>
</template>
```

```css
/* src/App.vue (style scoped) */
.card {
  max-width: 280px;
  padding: 1rem;
  border: 2px solid #cbd5e1;
  border-radius: 12px;
}
.upgraded {
  border-color: #1f8a60;
  background: #edfaf3;
}
.row { display: flex; gap: 0.75rem; align-items: center; margin-top: 0.75rem; }
.total { font-weight: 700; }
```

## Recap

- Minimal source state (`quantity`, `extraShot`) drives every price and button state on screen.
- `computed()` keeps `unitPrice`, `totalPrice`, and `canDecrement` in sync automatically.
- Dynamic `:class` and `:disabled` bindings translate reactive booleans directly into UI feedback.

**You have finished chapter 3.** Next, chapter 4 renders conditional notices and multi-drink lists with `v-if`, `v-show`, and `v-for`.
