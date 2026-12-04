---
slug: list-rendering
title: "List rendering and keys with v-for"
topic: rendering-lists
kind: task
summary: "Render arrays and objects with v-for, supply stable :key values, and avoid placing v-if on the same element as v-for."
goal: "Render lists safely using v-for with unique primitive keys and filter lists in computed() instead of mixing v-if and v-for."
requires: [conditional-rendering]
aliases: [v-for-lists, v-for-key, avoid-v-if-with-v-for]
api: ["v-for", ":key"]
tags: [v-for, lists, key, templates]
related: [conditional-rendering, project-menu-board]
---
## Why you need it

> **Key idea:** **`v-for`** repeats an element for every item in an array or object, while **`:key`** lets Vue track each item's identity across updates.

Corner Café's menu holds dozens of drinks, not just one card. Copying `<DrinkRow />` ten times by hand breaks the moment the café adds a seasonal drink or sorts prices. With `v-for`, one template block renders every item in your reactive array automatically.

## Iterating arrays and objects with `v-for`

> **Key idea:** Write **`v-for="item in items"`** (or `(item, index) in items`) and always attach a unique **`:key`**.

```html
<!-- src/components/DrinkList.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const drinks = ref([
  { id: 101, name: 'Espresso', price: 3.0 },
  { id: 102, name: 'Oat Latte', price: 4.5 },
  { id: 103, name: 'Matcha Latte', price: 4.75 },
])
</script>

<template>
  <ul>
    <li v-for="drink in drinks" :key="drink.id">
      {{ drink.name }} — ${{ drink.price.toFixed(2) }}
    </li>
  </ul>
</template>
```

You can also iterate over an object's properties (`(value, key, index) in obj`) or a numeric range (`n in 5`, which counts `1` through `5`).

## Why `:key` matters

> **Key idea:** Always bind **`:key`** to a unique **string or number ID** so Vue moves existing DOM nodes rather than mixing up item state.

When an item is inserted, removed, or reordered, Vue uses `:key` to match old DOM nodes to new items. Without `:key`, Vue patches elements in place by index. That can leave a checkbox or text note attached to the wrong drink after sorting.

> **You might think:** Using the array `index` as `:key="index"` is always fine.
>
> **Actually:** When items are reordered, filtered, or prepended, `index` changes for shifted items. Only use `index` if the list is completely static and never reordered or filtered.

## Never mix `v-if` and `v-for` on one element

> **Key idea:** In Vue 3, **`v-if` has higher priority than `v-for`**, so putting both on the same tag causes an error.

```html
<!-- Broken: v-if runs first, so drink is undefined! -->
<li v-for="drink in drinks" v-if="drink.available" :key="drink.id">
  {{ drink.name }}
</li>
```

Because `v-if` runs before `v-for`, `drink` does not exist yet when `v-if` evaluates. Choose one of two clean fixes:
1. **Filter with `computed()`** in script (best when hiding items in a list).
2. **Wrap in `<template v-for>`** and put `v-if` on the inner element (best when `v-if` checks an outer flag like `showList`).

```html
<!-- src/components/AvailableDrinks.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'

const drinks = ref([
  { id: 1, name: 'Espresso', available: true },
  { id: 2, name: 'Matcha', available: false },
])
const availableDrinks = computed(() => drinks.value.filter((d) => d.available))
</script>

<template>
  <ul>
    <li v-for="drink in availableDrinks" :key="drink.id">{{ drink.name }}</li>
  </ul>
</template>
```

## Try it

**Step 1.** Render an ordered list of Corner Café drinks in `src/App.vue` and add a button that prepends a new drink with `.unshift()`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const nextId = ref(3)
const drinks = ref([
  { id: 1, name: 'Espresso' },
  { id: 2, name: 'Latte' },
])
function prependColdBrew() {
  drinks.value.unshift({ id: nextId.value++, name: 'Cold Brew' })
}
</script>

<template>
  <button type="button" @click="prependColdBrew">Prepend Cold Brew</button>
  <ul>
    <li v-for="drink in drinks" :key="drink.id">#{{ drink.id }} {{ drink.name }}</li>
  </ul>
</template>
```

**Step 2.** Click the button twice and verify each item keeps its unique `#id` at the top of the list.

## Common mistakes

- **Passing an object as `:key`.** Write `:key="drink.id"`, never `:key="drink"`. Keys must be primitive strings, numbers, or symbols.
- **Putting `v-if` and `v-for` on the same element.** Pre-filter with `computed()` or move `v-for` to a `<template>` wrapper.
- **Forgetting `:key` altogether.** Omitting `:key` triggers warnings in TypeScript/linters and corrupts child state when items reorder.

## Recap

- `v-for="item in items"` renders repeated DOM elements from arrays, objects, or ranges.
- Always supply a unique primitive `:key` (such as `item.id`), avoiding array `index` on dynamic lists.
- Never place `v-if` and `v-for` on the same element in Vue 3; pre-filter with `computed()` instead.

**You now know how to render dynamic lists safely.** Next, lesson 4.3 builds the Corner Café Menu Board using `v-if`, `v-show`, `v-for`, and `computed()`.
