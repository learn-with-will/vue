---
slug: component-props
title: "Props and reactive destructuring"
topic: components-and-props
kind: task
summary: "Declare typed component props with defineProps, pass static and dynamic values, and set defaults with Vue 3.5 destructuring."
goal: "Accept typed props in child components using defineProps and Vue 3.5 reactive destructuring defaults."
requires: [component-basics]
aliases: [define-props, passing-props, prop-validation, typing-props]
api: ["defineProps()", "kebab-case / camelCase"]
tags: [props, defineProps, typescript, vue-3.5]
related: [component-basics, data-flow-and-attrs]
---
## Why you need it

> **Key idea:** **Props** let a parent component pass custom data down into reusable child components.

A hardcoded `<DrinkCard />` that always displays `"Oat Latte"` cannot render Espresso, Matcha, or Cold Brew. By declaring props on `DrinkCard.vue`, the parent `App.vue` can render any drink with one reusable component.

> **Prop:** a custom attribute registered on a component with `defineProps()` to receive data from its parent.

## Typed props and Vue 3.5 reactive destructuring

> **Key idea:** **`defineProps<T>()`** is a compile-time macro (no import needed); in **Vue 3.5+**, destructuring its return value **keeps reactivity** and gives clean JavaScript defaults.

```html
<!-- src/components/DrinkTile.vue -->
<script setup lang="ts">
const { name, price, badge = 'House Pick' } = defineProps<{
  name: string
  price: number
  badge?: string
}>()
</script>

<template>
  <article>
    <h3>{{ name }} — <span>{{ badge }}</span></h3>
    <p>${{ price.toFixed(2) }}</p>
  </article>
</template>
```

Before Vue 3.5, destructuring `defineProps` broke reactivity and required a separate `withDefaults()` wrapper. In Vue 3.5+, reactive props destructuring is enabled by default, so `badge = 'House Pick'` stays reactive whenever the parent updates `:badge`.

## Passing static vs dynamic props

> **Key idea:** Use plain attributes for **string literals**, and **`:prop`** for numbers, booleans, arrays, objects, or reactive variables.

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import DrinkTile from './components/DrinkTile.vue'

const seasonalPrice = ref(4.75)
</script>

<template>
  <DrinkTile name="Espresso" :price="3" badge="Bold" />
  <DrinkTile name="Matcha Latte" :price="seasonalPrice" />
</template>
```

Notice `:price="3"` uses a colon even for a literal number. Without `:`, `price="3"` passes the **string** `"3"` instead of the number `3`, which fails TypeScript checks and `.toFixed(2)`.

When you declare a camelCase prop such as `isAvailable`, Vue allows both `is-available` (recommended in templates) and `isAvailable` from parents. For non-TypeScript JavaScript files, pass a runtime schema object to `defineProps({ price: { type: Number, required: true } })`.

> **You might think:** You must import `defineProps` from `'vue'` like `ref` and `computed`.
>
> **Actually:** `defineProps` is a **compiler macro** inside `<script setup>`. Importing it is unnecessary and triggers a build warning.

## Try it

**Step 1.** Create `src/components/DrinkTile.vue` using the typed destructured `defineProps` code above.

**Step 2.** Render two `<DrinkTile>` instances in `src/App.vue`—one omitting `badge` so `'House Pick'` displays as the default, and one passing a reactive `:price`.

**Step 3.** Confirm `badge` defaults to `'House Pick'` and `:price` formats to two decimal places.

## Common mistakes

- **Omitting `:` on numeric or boolean props.** `<DrinkTile :price="3" />` passes a number; `<DrinkTile price="3" />` passes a string.
- **Passing a reactive prop to `watch(price, ...)` directly.** With Vue 3.5 destructuring, `price` compiles to `props.price`, so wrap it in a getter: `watch(() => price, ...)`.
- **Importing `defineProps` from `'vue'`.** Leave `defineProps` unimported; Vue's SFC compiler resolves it automatically.

## Recap

- Declare typed inputs with `defineProps<{ ... }>()` inside `<script setup>`.
- Destructure props directly in Vue 3.5+ (`const { badge = 'House Pick' } = defineProps<...>()`) to set reactive defaults cleanly.
- Bind non-string values (`number`, `boolean`, `object`, variables) with `:` (`v-bind`).
- Wrap destructured props in a getter `() => propName` when watching them.

**You now know how to pass typed props into child components.** Next, lesson 7.3 explains one-way data flow and what happens to extra attributes that are not declared as props.
