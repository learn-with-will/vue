---
slug: ref-utilities
title: "Ref utility helpers"
topic: composables-guide
kind: task
summary: "Preserve reactivity when destructuring reactive objects using toRefs() and toRef(), and inspect values with isRef() and unref()."
goal: "Convert reactive properties into linked refs with toRefs() and toRef(), and normalize values safely with isRef() and unref()."
requires: [async-composables]
aliases: [to-ref-and-to-refs, unref-and-is-ref]
api: ["toRefs()", "toRef()", "unref() / isRef()"]
tags: [reactivity, toRefs, toRef, unref, isRef]
related: [reactive-state, async-composables]
---
## Why you need it

> **Key idea:** **`toRefs()`** and **`toRef()`** keep reactive links intact when destructuring a `reactive()` object or returning properties from a composable, while **`isRef()`** and **`unref()`** help utilities handle refs safely.

Remember from chapter 3 that writing `const { cups } = reactive({ cups: 2 })` breaks reactivity because `cups` becomes a plain number. When a composable holds a `reactive()` state object or needs to pass one reactive property into another helper, you need utilities that turn object properties into linked refs without copying static snapshots.

## Destructuring safely with `toRefs()` and `toRef()`

> **Key idea:** **`toRefs(obj)`** turns every property on a `reactive` object into a linked `ref`, while **`toRef()`** creates a single ref from a property or getter.

```typescript
// src/composables/useOrderState.ts
import { reactive, toRef, toRefs } from 'vue'

export function useOrderState() {
  const order = reactive({
    customer: 'Maya',
    cups: 2,
  })

  // Safe destructuring: customer and cups stay linked to `order`!
  const { customer, cups } = toRefs(order)

  // Vue 3.3+ getter form: creates a read-only ref from any expression
  const cupLabel = toRef(() => (order.cups > 1 ? `${order.cups} cups` : '1 cup'))

  return { customer, cups, cupLabel }
}
```

Mutating `cups.value++` updates `order.cups` to `3`, and updating `order.cups = 5` updates `cups.value` to `5`. Unlike `toRef(order, 'cups')`, the getter form `toRef(() => ...)` creates a lightweight **read-only** ref that re-evaluates lazily on read (without caching like `computed()`).

| Helper | Input | Output | Writable? |
|---|---|---|---|
| `toRefs(obj)` | Reactive object | Object of linked `Ref`s for every key | Yes |
| `toRef(obj, 'key')` | Reactive object + key | One linked `Ref` (even if key is missing initially) | Yes |
| `toRef(() => expr)` | Getter function | Lightweight read-only `Ref` (Vue 3.3+) | No |

## Checking and unwrapping with `isRef()` and `unref()`

> **Key idea:** **`isRef(val)`** narrows TypeScript types to check if a value is a ref, and **`unref(val)`** returns `val.value` if it is a ref or `val` otherwise.

```typescript
// src/utils/formatPrice.ts
import { isRef, unref, type MaybeRef } from 'vue'

export function formatCurrency(amount: MaybeRef<number>): string {
  const numeric = unref(amount)
  return `$${numeric.toFixed(2)}`
}

export function logType(input: unknown) {
  console.log(isRef(input) ? `Ref wrapping ${input.value}` : `Plain value ${input}`)
}
```

Choose `unref()` when accepting `MaybeRef<T>` (value or `ref`), and choose `toValue()` (lesson 12.2) when accepting `MaybeRefOrGetter<T>` (value, `ref`, or getter function).

> **You might think:** `toRefs()` creates deep refs for nested objects inside `order` automatically.
>
> **Actually:** `toRefs()` only converts **top-level properties** of the reactive object into refs; nested objects inside those properties remain reactive Proxies.

## Try it

**Step 1.** Test `toRefs` and `unref` inside `src/App.vue`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { reactive, toRefs, unref } from 'vue'

const order = reactive({ customer: 'Maya', cups: 2 })
const { cups } = toRefs(order)
</script>

<template>
  <button type="button" @click="cups++">Cups: {{ order.cups }}</button>
  <p>Unref value: {{ unref(cups) }}</p>
</template>
```

**Step 2.** Click the button and confirm incrementing `cups` updates `order.cups` on screen immediately.

## Common mistakes

- **Calling `toRefs()` on a plain non-reactive object.** Passing a plain `{ a: 1 }` creates refs that are not reactive and logs a Vue development warning. Only pass a `reactive()` object (or `props` object).
- **Expecting `unref()` to invoke a getter function `() => val`.** `unref()` returns functions untouched; use `toValue()` when supporting getters.
- **Using `toRef(() => ...)` when an expensive calculation needs caching.** `toRef` getter does not cache; use `computed()` for expensive derived values.

## Recap

- `toRefs(reactiveObj)` converts top-level reactive properties into linked refs so destructuring stays reactive.
- `toRef(obj, 'key')` links one property; `toRef(() => expr)` creates a read-only ref from a getter.
- `isRef(val)` checks whether a value is a ref; `unref(val)` returns `val.value` or `val`.
- Prefer `toValue()` over `unref()` when your helper also accepts getter functions.

**You now know how to build composables and work with Vue's ref utilities.** Next, chapter 13 adds multi-page navigation with Vue Router 5.
