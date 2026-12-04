---
slug: define-model-guide
title: "Component v-model and defineModel"
topic: emits-and-vmodel
kind: task
summary: "Create two-way bindings on custom components using Vue 3.4+ defineModel(), named v-model arguments, and custom modifiers."
goal: "Implement single and multiple v-model bindings on custom components cleanly using defineModel()."
requires: [component-emits]
aliases: [component-v-model, define-model, multiple-v-models]
api: ["defineModel()", "v-model:name"]
tags: [v-model, defineModel, components, vue-3.4]
related: [form-v-model, component-emits]
---
## Why you need it

> **Key idea:** **`defineModel()`** (stable in **Vue 3.4+**) gives a child component a reactive ref that syncs two-way with a parent's `v-model` in one line.

Before Vue 3.4, supporting `v-model` on a custom `<QuantityStepper v-model="qty" />` component meant manually declaring a `modelValue` prop, declaring an `update:modelValue` emit, and forwarding updates by hand. Corner Café has several custom inputs—cup quantity steppers, milk-note fields, and price-range sliders. `defineModel()` replaces that repetitive prop-plus-emit boilerplate with a single compile-time macro.

## Using `defineModel()` in `<script setup>`

> **Key idea:** Call **`const model = defineModel<T>()`** to receive a reactive ref synced with the parent's **`v-model`**.

```html
<!-- src/components/QuantityStepper.vue -->
<script setup lang="ts">
const count = defineModel<number>({ default: 1 })
</script>

<template>
  <div class="stepper">
    <button type="button" :disabled="count <= 1" @click="count--">-</button>
    <span>{{ count }}</span>
    <button type="button" @click="count++">+</button>
  </div>
</template>
```

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import QuantityStepper from './components/QuantityStepper.vue'

const latteQty = ref(2)
</script>

<template>
  <QuantityStepper v-model="latteQty" />
  <p>Total cups: {{ latteQty }}</p>
</template>
```

Under the hood, Vue compiles `defineModel()` into the `modelValue` prop and `update:modelValue` event automatically. Mutating `count.value++` emits `update:modelValue` to `App.vue`, keeping one-way data flow intact!

## Multiple `v-model` bindings and modifiers

> **Key idea:** Pass a string name as the first argument—**`defineModel<string>('note')`**—to bind multiple models on one component (`v-model:note`).

```html
<!-- src/components/OrderNoteInput.vue -->
<script setup lang="ts">
const count = defineModel<number>({ default: 1 })
const note = defineModel<string>('note', { default: '' })
</script>

<template>
  <div>
    <button type="button" @click="count++">Qty: {{ count }}</button>
    <input v-model="note" placeholder="Extra hot, oat milk..." />
  </div>
</template>
```

In the parent, bind both values independently: `<OrderNoteInput v-model="qty" v-model:note="customerNote" />`.

You can even destructure modifiers alongside the model ref when supporting custom modifiers like `v-model.capitalize`:

```typescript
const [note, modifiers] = defineModel<string>('note', {
  set(value) {
    return modifiers.capitalize ? value.toUpperCase() : value
  },
})
```

> **You might think:** Using `defineModel({ default: 1 })` works identically even when the parent never passes `v-model`.
>
> **Actually:** If the parent omits `v-model` completely and the child mutates `count.value++`, the child updates its local copy while a parent expecting reactive sync has nothing bound. Set `{ required: true }` when the parent must always supply `v-model`.

## Try it

**Step 1.** Create `src/components/QuantityStepper.vue` and wire `<QuantityStepper v-model="latteQty" />` inside `src/App.vue`.

**Step 2.** Click `+` and `-` and verify `Total cups` in `App.vue` updates immediately alongside the stepper display.

## Common mistakes

- **Importing `defineModel` from `'vue'`.** Like `defineProps` and `defineEmits`, `defineModel` is a compile-time macro and needs no import.
- **Putting `v-model` directly on a prop declared with `defineProps`.** Mutating a read-only prop directly triggers a warning; use `defineModel()` whenever a child needs to update a bound parent value.
- **Passing a `default` only in the child when the parent supplies `undefined`.** If the parent starts with `ref<number | undefined>(undefined)` while the child uses `{ default: 1 }`, their values can temporarily desync until the first update. Initialize the parent ref cleanly.

## Recap

- `defineModel()` (Vue 3.4+) replaces manual `modelValue` + `update:modelValue` boilerplate.
- Mutating the returned ref emits the update event to the parent automatically.
- Named models (`defineModel('note')`) pair with `v-model:note` to support multiple two-way bindings on one component.
- Destructure `[model, modifiers]` with a `set` hook to implement custom `v-model` modifiers.

**You now know how to build two-way component controls cleanly.** Next, chapter 9 opens up component composition using default, named, and scoped slots.
