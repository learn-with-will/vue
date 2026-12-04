---
slug: project-menu-board
title: "Project: the café menu board"
topic: rendering-lists
kind: build
summary: "Build a filterable Corner Café menu board using v-for with keys, computed filtering, v-if empty states, and v-show badges."
goal: "Build a multi-category Corner Café menu board that filters drinks without mixing v-if and v-for."
requires: [list-rendering]
aliases: []
api: ["v-for", "v-if", "v-show"]
tags: [project, v-for, v-if, computed]
related: [conditional-rendering, list-rendering, event-handling]
---
## What you'll build

> **Key idea:** Combine **`computed()` filtering**, **`v-for` with `:key`**, **`v-if` empty states**, and **`v-show` stock badges** into a café menu board.

You will build `src/App.vue` for Corner Café with:
- Category filter buttons (`All`, `Coffee`, `Tea`) rendered via `v-for`.
- A **Hide sold out** toggle button.
- A computed `visibleMenu` array so `v-if` and `v-for` never sit on the same element.
- An empty-state message using `v-if` / `v-else`, plus a `(Sold out)` tag toggled with `v-show`.

## Steps

**Step 1. Define the typed menu data.** Inside `<script setup lang="ts">`, define a `MenuItem` interface (`id`, `name`, `category`, `price`, `available`) and create `menu = ref<MenuItem[]>([...])` with Coffee and Tea drinks, including at least one item with `available: false`.

**Step 2. Add filter state and `visibleMenu`.** Create `selectedCategory = ref<'All' | 'Coffee' | 'Tea'>('All')` and `hideSoldOut = ref(false)`. Write a `computed()` `visibleMenu` that filters `menu.value` by both category and availability.

**Step 3. Render filter buttons and the menu list.** Loop over `['All', 'Coffee', 'Tea']` with `v-for` and highlight the active button via `:class`. Render `<p v-if="visibleMenu.length === 0">` for empty results and `<ul v-else>` with `<li v-for="item in visibleMenu" :key="item.id">`.

**Step 4. Show sold-out badges with `v-show`.** Inside each `<li>`, render `<span v-show="!item.available" class="sold-out"> (Sold out)</span>`.

## Check your work

1. Start `npm run dev` and confirm all drinks render on load, with **Matcha Latte** showing `(Sold out)`.
2. Click **Tea** and verify only Tea drinks appear.
3. Click **Hide sold out** while **Tea** is active; verify the empty-state message `No drinks match this filter.` appears cleanly.
4. Click **All** and **Show sold out** to return to the full board.

## Solution

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'

interface MenuItem {
  id: number
  name: string
  category: 'Coffee' | 'Tea'
  price: number
  available: boolean
}

const menu = ref<MenuItem[]>([
  { id: 1, name: 'Espresso', category: 'Coffee', price: 3.0, available: true },
  { id: 2, name: 'Oat Latte', category: 'Coffee', price: 4.5, available: true },
  { id: 3, name: 'Matcha Latte', category: 'Tea', price: 4.75, available: false },
])

const selectedCategory = ref<'All' | 'Coffee' | 'Tea'>('All')
const hideSoldOut = ref(false)
const categories = ['All', 'Coffee', 'Tea'] as const
```

```html
<!-- src/App.vue (computed) -->
<script setup lang="ts">
const visibleMenu = computed(() =>
  menu.value.filter((item) => {
    const byCategory = selectedCategory.value === 'All' || item.category === selectedCategory.value
    const byStock = !hideSoldOut.value || item.available
    return byCategory && byStock
  }),
)
</script>
```

```html
<!-- src/App.vue (template) -->
<template>
  <section class="board">
    <div class="controls">
      <button v-for="cat in categories" :key="cat" type="button"
        :class="{ active: selectedCategory === cat }" @click="selectedCategory = cat">
        {{ cat }}
      </button>
      <button type="button" @click="hideSoldOut = !hideSoldOut">
        {{ hideSoldOut ? 'Show sold out' : 'Hide sold out' }}
      </button>
    </div>
    <p v-if="visibleMenu.length === 0">No drinks match this filter.</p>
    <ul v-else>
      <li v-for="item in visibleMenu" :key="item.id">
        {{ item.name }} — ${{ item.price.toFixed(2) }}
        <span v-show="!item.available" class="sold-out">(Sold out)</span>
      </li>
    </ul>
  </section>
</template>
```

```css
/* src/App.vue (style scoped) */
.controls { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
.active { background: #1f8a60; color: #ffffff; }
.sold-out { color: #b91c1c; font-weight: 600; }
```

## Recap

- Pre-filtering `menu.value` inside `computed()` avoids placing `v-if` and `v-for` on the same element.
- `v-if` / `v-else` swaps cleanly between the empty state and the `<ul>` list.
- Stable `:key="item.id"` values preserve identity as items filter in and out.

**You have finished chapter 4.** Next, chapter 5 covers DOM event modifiers and two-way form bindings with `v-model`.
