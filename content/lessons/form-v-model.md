---
slug: form-v-model
title: "Form bindings with v-model"
topic: events-and-forms
kind: task
summary: "Bind text inputs, checkboxes, radio buttons, and selects with v-model and trim or convert values with modifiers."
goal: "Create two-way bindings on native HTML form controls using v-model and its .lazy, .number, and .trim modifiers."
requires: [event-handling]
aliases: [v-model-basics, v-model-inputs, v-model-modifiers]
api: ["v-model", ".trim", ".number / .lazy"]
tags: [v-model, forms, inputs, modifiers]
related: [event-handling, define-model-guide]
---
## Why you need it

> **Key idea:** **`v-model`** syncs a form element's displayed value and user edits with one reactive `ref()` automatically.

In lesson 5.1, reading an `<input>` manually required `:value="query"` plus `@input="query = ..."`. Corner Café's order form has a customer name, cup size radio group, milk dropdown, extra-shot count, and allergy checkbox. Writing `:value` and `@input` or `:checked` and `@change` on every control gets tedious fast. `v-model` handles that wiring for every standard HTML input.

> **Two-way binding:** keeping a UI control and a reactive variable synchronized in both directions automatically.

## Binding native inputs with `v-model`

> **Key idea:** `v-model` adapts to each HTML tag—syncing `value` on text inputs and selects, and `checked` on checkboxes and radios.

```html
<!-- src/components/OrderForm.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const customer = ref('')
const size = ref<'S' | 'M' | 'L'>('M')
const toppings = ref<string[]>([])
const dairyFree = ref(false)
</script>

<template>
  <input v-model.trim="customer" placeholder="Your name" />
  <select v-model="size">
    <option value="S">Small</option>
    <option value="M">Medium</option>
    <option value="L">Large</option>
  </select>
  <label><input v-model="dairyFree" type="checkbox" /> Oat milk</label>
  <label><input v-model="toppings" type="checkbox" value="Cinnamon" /> Cinnamon</label>
  <label><input v-model="toppings" type="checkbox" value="Cocoa" /> Cocoa</label>
</template>
```

Notice how checkboxes behave depending on the bound ref type:
- Binding `v-model` to a **boolean** (`dairyFree`) toggles `true` / `false`.
- Binding multiple checkboxes to an **array** (`toppings`) pushes and removes each checkbox's `value`.

> **You might think:** Putting `selected` on an `<option>` sets the starting choice when using `v-model`.
>
> **Actually:** `v-model` ignores initial `value`, `checked`, and `selected` HTML attributes. Your reactive `ref()` (`ref('M')`) is always the single source of truth.

## Modifiers: `.trim`, `.number`, and `.lazy`

> **Key idea:** Chain **`.trim`**, **`.number`**, or **`.lazy`** onto `v-model` to clean whitespace, parse numbers, or defer updates until blur.

| Modifier | Effect on bound ref | Best used for |
|---|---|---|
| `.trim` | Strips leading and trailing whitespace | Customer names, emails, search text |
| `.number` | Parses numeric strings with `parseFloat` | Quantities, tips, numeric inputs |
| `.lazy` | Syncs on `change` (blur/Enter) instead of `input` | Heavy validation or search queries |

## Try it

**Step 1.** Put this Corner Café order form into `src/App.vue` and start `npm run dev`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const customer = ref('')
const shots = ref(1)
const summary = ref('')

function submitOrder() {
  if (!customer.value) return
  summary.value = `${customer.value} ordered ${shots.value} shot(s).`
}
</script>

<template>
  <form @submit.prevent="submitOrder">
    <input v-model.trim="customer" placeholder="Customer name" />
    <input v-model.number="shots" type="number" min="1" />
    <button type="submit">Submit</button>
    <p v-if="summary">{{ summary }}</p>
  </form>
</template>
```

**Step 2.** Enter `"  Maya  "` and `2`, submit the form, and confirm `summary` reads `Maya ordered 2 shot(s).` without extra spaces and with `shots` stored as a real number.

## Common mistakes

- **Setting initial `<option selected>` instead of initializing the `ref()`.** When `size = ref('')` does not match any option value on iOS/mobile, the `<select>` renders unselected. Initialize `ref('M')` directly.
- **Expecting `.number` to reject invalid text.** If the input value cannot be parsed by `parseFloat`, `.number` returns the original string unchanged.
- **Using `v-model` on `<input type="file">`.** File inputs are read-only in browsers; listen to `@change` instead.

## Recap

- `v-model` keeps form inputs and reactive refs synchronized automatically.
- Booleans bind single checkboxes; arrays collect multiple checked `value` strings.
- Your `ref()` initial value always overrides HTML `value`, `checked`, or `selected` attributes.
- Use `.trim`, `.number`, and `.lazy` to clean strings, parse numbers, and delay syncing until `change`.

**You now know how to capture events and form inputs cleanly.** Next, chapter 6 covers component lifecycle hooks and reactive watchers.
