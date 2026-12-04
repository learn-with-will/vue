---
slug: reactive-state
title: "Reactive objects and ref vs reactive"
topic: reactivity-basics
kind: concept
summary: "Create reactive objects with reactive(), understand Proxy limitations, and decide when to prefer ref()."
goal: "Use reactive() safely on objects and explain why ref() is the recommended default in Vue 3."
requires: [ref-state]
aliases: [reactive-objects, ref-vs-reactive]
api: ["reactive()"]
tags: [reactivity, reactive, proxy, ref]
related: [ref-state, computed-guide]
---
## Why you need it

> **Key idea:** **`reactive()`** wraps an object directly in a JavaScript **Proxy**, while **`ref()`** remains the safer default for almost all state.

Corner Café tracks an active order with multiple fields: customer name, drink list, and table number. Vue offers `reactive()` as an alternative to `ref()` that lets you read and mutate object properties without `.value`. Knowing how both behave saves you from subtle bugs when destructuring or replacing objects.

> **Proxy:** a built-in JavaScript wrapper that intercepts property reads and writes on an object so Vue can track dependencies.

## How `reactive()` works

> **Key idea:** `reactive()` converts an object or array into a deep reactive **Proxy** accessed without `.value`.

```html
<!-- src/components/OrderSummary.vue -->
<script setup lang="ts">
import { reactive } from 'vue'

const order = reactive({
  customer: 'Maya',
  cups: 2,
  notes: { oatMilk: true },
})

function addCup() {
  order.cups++
}
</script>

<template>
  <p>{{ order.customer }} ordered {{ order.cups }} cups</p>
  <button type="button" @click="addCup">Add cup</button>
</template>
```

Because `reactive()` works deeply by default, mutating `order.notes.oatMilk = false` also triggers a template update. Note that `reactive(raw)` returns a **new Proxy** that is not strictly equal (`===`) to the original `raw` object.

## Limitations of `reactive()` vs `ref()`

> **Key idea:** The Vue docs recommend **`ref()` as your default** because `reactive()` breaks if you reassign the object or destructure its properties.

Compare the two APIs side by side:

| Feature | `ref()` | `reactive()` |
|---|---|---|
| Accepted types | Primitives, objects, arrays, Map, Set | Objects, arrays, Map, Set only |
| Script access | Uses `.value` | Direct property access |
| Replacing whole object | Safe (`order.value = next`) | Breaks reactivity tracking |
| Destructuring property | Keeps reactivity (`ref` itself) | Loses reactivity (`let { cups } = order`) |

> **You might think:** `reactive()` is cleaner than `ref()` because you never type `.value`.
>
> **Actually:** Reassigning `order = reactive(...)` or running `let { cups } = order` breaks Vue's connection to the Proxy. With `const order = ref(...)`, replacing `order.value = freshOrder` stays reactive, and `.value` clearly marks reactive state inside large files.

```typescript
// Reactivity lost with reactive():
let order = reactive({ cups: 1 })
let { cups } = order   // cups is a plain number 1, NOT reactive!
order = reactive({ cups: 5 }) // template still points to the first Proxy

// Reactivity preserved with ref():
const safeOrder = ref({ cups: 1 })
safeOrder.value = { cups: 5 } // template updates cleanly
```

## Common mistakes

- **Passing a primitive to `reactive()`.** Writing `reactive(0)` or `reactive('Latte')` fails TypeScript checks and logs a runtime warning. Use `ref(0)` for primitives.
- **Destructuring properties off a `reactive()` object.** Writing `const { customer } = order` extracts a plain string that stops updating when `order.customer` changes. Keep `order.customer` or use `ref()` / `toRefs()`.
- **Replacing a `reactive()` variable.** Reassigning `let state = reactive(...)` disconnects the template from the new object. Mutate properties or store the object inside `ref()`.

## Recap

- `reactive()` wraps objects, arrays, Maps, and Sets in a deep reactive Proxy.
- `reactive()` cannot hold primitives and loses reactivity when reassigned or destructured.
- `ref()` handles every type safely and is the official Vue default for declaring state.

**You now know how `ref()` and `reactive()` differ.** Next, lesson 3.3 teaches `computed()` to derive cached values from reactive state.
