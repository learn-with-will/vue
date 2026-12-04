---
slug: computed-guide
title: "Computed properties"
topic: reactivity-basics
kind: task
summary: "Derive cached values from reactive state with computed(), avoid side effects, and write writable computed refs."
goal: "Compute derived state cleanly with cached computed() getters and optional getter/setter objects."
requires: [reactive-state]
aliases: [computed-basics, computed-caching, writable-computed]
api: ["computed()"]
tags: [computed, reactivity, caching, derived-state]
related: [ref-state, reactive-state, project-drink-card]
---
## Why you need it

> **Key idea:** Store only the minimal source state and use **`computed()`** for any value you can calculate from it.

Corner Café stores a drink's unit price (`4.50`) and quantity (`3`). Storing a separate `total` ref forces you to update `total` in every function that touches price or quantity. Using `computed()` keeps `total` automatically accurate whenever its inputs change.

> **Computed property:** a read-only reactive ref derived from other reactive state whose result is cached until its dependencies change.

## Caching vs plain functions

> **Key idea:** **`computed()` caches its result** based on reactive dependencies, whereas a plain helper function recalculates on every render.

```html
<!-- src/components/OrderLine.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'

const price = ref(4.5)
const qty = ref(2)

const subtotal = computed(() => (price.value * qty.value).toFixed(2))
</script>

<template>
  <p>Subtotal: ${{ subtotal }}</p>
  <p>Subtotal again: ${{ subtotal }}</p>
  <button type="button" @click="qty++">Add one</button>
</template>
```

Even though `subtotal` appears twice in the template, the callback runs **once** until `price` or `qty` changes. Calling a regular function `{{ formatSubtotal() }}` would re-run on every unrelated re-render of the component.

```flow
@steps
deps: price or qty changes | reactive sources @primary
cache: Computed cache | dirty flag set @blue
read: Template reads subtotal | recomputes once @green
reuse: Second template read | returns cached value @amber
deps -> cache: invalidates
= Updating qty.value marks the cached subtotal as stale.
cache -> read: evaluates getter
= The first read runs the getter and stores the new result.
read -> reuse: serves cache
= Further reads return the cached string without re-running the math.
```

> **You might think:** Computed getters are a good place to save data to `localStorage` or mutate another ref.
>
> **Actually:** Computed getters must be **pure and side-effect-free**. Vue may skip or re-run them when dependencies change. Use watchers (Chapter 6) for side effects.

## Writable computed properties

> **Key idea:** Pass **`{ get, set }`** to `computed()` in rare cases where a derived value also needs two-way assignment.

By default, assigning `subtotal.value = '10.00'` logs a runtime warning because computed refs are read-only. When you need a two-way derived value—such as splitting a full drink label into size and name—provide both `get` and `set`:

```typescript
// src/composables/drinkLabel.ts
import { computed, ref } from 'vue'

const size = ref('Medium')
const drink = ref('Latte')

export const fullLabel = computed({
  get: () => `${size.value} ${drink.value}`,
  set: (newValue: string) => {
    const [nextSize, ...rest] = newValue.split(' ')
    size.value = nextSize || 'Medium'
    drink.value = rest.join(' ') || 'Latte'
  },
})
```

## Try it

**Step 1.** Put this tax calculator into `src/App.vue` and start `npm run dev`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'

const qty = ref(2)
const unitPrice = ref(4.5)
const taxRate = 0.08

const subtotal = computed(() => qty.value * unitPrice.value)
const total = computed(() => (subtotal.value * (1 + taxRate)).toFixed(2))
</script>

<template>
  <p>Drinks: {{ qty }} — Total (incl. tax): ${{ total }}</p>
  <button type="button" @click="qty++">Add drink</button>
</template>
```

**Step 2.** Click **Add drink** and confirm `total` jumps cleanly from `$9.72` to `$14.58`.

## Common mistakes

- **Mutating state inside a `computed()` getter.** Never write `otherRef.value = ...` inside `computed(() => ...)`; keep getters pure calculations.
- **Returning nothing from a getter.** Every `computed()` callback must `return` a value, or the computed ref stays `undefined`.
- **Assigning to a read-only computed.** Writing `total.value = '0'` logs `Write operation failed: computed value is readonly`.

## Recap

- `computed()` derives reactive values from existing refs or reactive objects.
- Computed values are cached and only recompute when a tracked dependency changes.
- Keep computed getters pure without DOM writes, API calls, or state mutations.
- Pass `{ get, set }` to `computed()` when you explicitly need a writable derived ref.

**You now know how to build cached derived state.** Next, lesson 3.4 puts `ref`, `computed`, and class bindings together to build the Corner Café Drink Card.
