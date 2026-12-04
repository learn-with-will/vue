---
slug: ref-state
title: "Reactive state with ref"
topic: reactivity-basics
kind: concept
summary: "Create reactive state with ref(), update .value in script, and rely on automatic unwrapping in templates."
goal: "Store reactive primitives and objects with ref(), read and mutate .value in script, and use top-level auto-unwrapping in templates."
requires: [class-and-style]
aliases: [ref-primitive, template-auto-unwrapping]
api: ["ref()"]
tags: [reactivity, ref, state, templates]
related: [reactive-state, computed-guide]
---
## Why you need it

> **Key idea:** Plain `let` variables do not trigger screen updates; **`ref()`** wraps a value so Vue tracks reads and re-renders when it changes.

At Corner Café, a barista taps a `+` button to increase a customer's Latte count. If `let count = 1` is a normal JavaScript variable, incrementing it changes the variable in memory, while the browser page stays frozen at `1`. Wrapping that number in `ref(1)` lets Vue notice the change and update the DOM.

> **Reactivity:** Vue's ability to detect state changes automatically and update every template expression that depends on them.

> **Ref:** a reactive wrapper object created by `ref()` that holds its inner value on a `.value` property.

## Reading and mutating `.value` in script

> **Key idea:** Inside `<script setup>`, always read and assign **`refName.value`**; in `<template>`, Vue **unwraps** top-level refs automatically.

```html
<!-- src/components/CupCounter.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const cups = ref(1)

function addCup() {
  cups.value++
}
</script>

<template>
  <button type="button" @click="addCup">
    Cups ordered: {{ cups }}
  </button>
</template>
```

Why does JavaScript need `.value`? JavaScript passes primitive values like numbers and strings by value, not by reference. Putting the number inside an object (`{ value: 1 }`) lets Vue intercept reads and writes via a getter and setter.

```flow
@steps
init: ref(1) | creates { value: 1 } @primary
tpl: Template reads cups | tracks dependency @blue
click: cups.value++ | mutates .value @green
dom: DOM updates | shows 2 @amber
init -> tpl: auto-unwrapped
= Vue unwraps top-level refs in templates, so {{ cups }} reads .value for you.
tpl -> click: user clicks
= Clicking calls addCup(), which increments cups.value.
click -> dom: triggers update
= Vue detects the setter call and re-renders only the text inside <button>.
```

## Auto-unwrapping rules in templates

> **Key idea:** Vue automatically unwraps **top-level refs** in `<template>`, not refs nested inside plain objects.

Top-level variables declared in `<script setup>` unwrap cleanly in templates: `{{ cups }}` and `@click="cups++"` both work without `.value`.

Watch out when a ref lives inside a plain JavaScript object:

```html
<!-- src/components/NestedRef.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const order = { count: ref(2) }
const { count } = order
</script>

<template>
  <p>Destructured (unwraps): {{ count + 1 }}</p>
  <p>Text interpolation (unwraps final expression): {{ order.count }}</p>
  <p>Broken math: {{ order.count + 1 }}</p>
</template>
```

Because `order` is a plain object, `order.count` in `order.count + 1` evaluates to `[object Object]1`. Destructuring `const { count } = order` makes `count` a top-level binding again so it unwraps cleanly.

> **You might think:** `ref()` only works for numbers, strings, and booleans.
>
> **Actually:** `ref()` works for **any** value type, including objects and arrays. When you pass an object to `ref()`, Vue makes its nested properties deeply reactive automatically.

## Common mistakes

- **Forgetting `.value` inside `<script setup>`.** Writing `cups++` instead of `cups.value++` throws a TypeScript error because `cups` is a `Ref<number>` object, not a number.
- **Adding `.value` to a top-level ref in `<template>`.** Writing `{{ cups.value }}` reads `.value` on the already unwrapped number (`undefined`). Leave `.value` out in templates.
- **Reassigning the `const` variable instead of `.value`.** Use `const cups = ref(1)` and mutate `cups.value = 3`.

## Recap

- `ref()` wraps any value in a reactive container exposed via `.value`.
- In `<script setup>`, always read and update `.value`.
- In `<template>`, Vue automatically unwraps top-level refs so you omit `.value`.
- Destructure refs stored inside plain objects before doing math in templates.

**You now know how `ref()` drives reactive updates.** Next, lesson 3.2 compares `ref()` with `reactive()` for objects and arrays.
