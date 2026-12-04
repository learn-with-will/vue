---
slug: conditional-rendering
title: "Conditional rendering with v-if and v-show"
topic: rendering-lists
kind: task
summary: "Render or remove blocks with v-if, v-else-if, and v-else, or toggle CSS visibility cheaply with v-show."
goal: "Choose between v-if and v-show and group conditional blocks cleanly with <template v-if>."
requires: [project-drink-card]
aliases: [v-if-conditional, v-show-toggling, v-if-vs-v-show]
api: ["v-if", "v-else", "v-show"]
tags: [v-if, v-show, conditional, templates]
related: [project-drink-card, list-rendering]
---
## Why you need it

> **Key idea:** Use **`v-if`** to add or remove DOM nodes when conditions change rarely, and **`v-show`** to toggle CSS `display` when users switch states often.

Corner Café's app displays an **Open** badge during business hours, a **Closed** message after 6 PM, and a collapsible allergy guide on demand. Writing CSS hacks for everything leaves hidden forms active in the DOM, while tearing down a heavy panel on every click wastes work. Vue gives you two directives built for these two cases.

## Conditional blocks with `v-if`, `v-else-if`, and `v-else`

> **Key idea:** **`v-if`** truly mounts and destroys elements, and chains directly into **`v-else-if`** and **`v-else`**.

```html
<!-- src/components/StoreStatus.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const hour = ref(14)
</script>

<template>
  <p v-if="hour < 11">Serving morning pastries and espresso.</p>
  <p v-else-if="hour < 18">Full café menu available.</p>
  <p v-else>Closed for the evening. Opens at 7 AM.</p>
</template>
```

A `v-else` or `v-else-if` element must appear **immediately after** a `v-if` or `v-else-if` sibling with no unrelated element in between.

To toggle multiple sibling elements together without adding an extra wrapper `<div>` to the DOM, put `v-if` on a `<template>` tag:

```html
<!-- src/components/PromoNotice.vue -->
<template v-if="hasPromo">
  <h3>Afternoon Pastry Deal</h3>
  <p>Save $1.50 when ordering any Latte with a croissant.</p>
</template>
```

## Toggling visibility with `v-show`

> **Key idea:** **`v-show`** keeps the element in the DOM and switches its CSS `display` property between visible and `none`.

```html
<!-- src/components/AllergyPanel.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const showNotes = ref(false)
</script>

<template>
  <button type="button" @click="showNotes = !showNotes">Allergy notes</button>
  <p v-show="showNotes">Oat, almond, and soy milk are steamed on shared wands.</p>
</template>
```

Compare the trade-offs before choosing:

| Feature | `v-if` | `v-show` |
|---|---|---|
| When initially false | Does not render or mount child components | Renders into DOM with `display: none` |
| Toggle cost | Higher (destroys and recreates DOM and state) | Lower (flips one CSS property) |
| Works on `<template>` | Yes | No |
| Supports `v-else` | Yes | No |

> **You might think:** `v-if` and `v-show` behave identically, so either one works everywhere.
>
> **Actually:** `v-if` is **lazy**: if the condition starts `false`, Vue does not render that block until it turns `true`. `v-show` always renders on mount, so it shines for tabs or drawers toggled many times.

## Try it

**Step 1.** Put this snippet into `src/App.vue` and open browser DevTools:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const showBanner = ref(false)
</script>

<template>
  <button type="button" @click="showBanner = !showBanner">Toggle</button>
  <p v-if="showBanner">Mounted with v-if</p>
  <p v-show="showBanner">Styled with v-show</p>
</template>
```

**Step 2.** Inspect the Elements panel before clicking **Toggle**. Confirm the `v-if` paragraph is absent from the DOM while the `v-show` paragraph is present with `style="display: none;"`.

## Common mistakes

- **Putting `v-show` on `<template>`.** `<template>` produces no real DOM element, so CSS `display` has nowhere to attach. Wrap the elements or use `v-if`.
- **Inserting an element between `v-if` and `v-else`.** Placing a `<span>` between `v-if` and `v-else` breaks the chain and raises a template compiler error.
- **Using `v-if` for rapidly toggled panels.** Re-mounting complex forms on every click discards local input state and costs extra render work.

## Recap

- `v-if`, `v-else-if`, and `v-else` add and remove elements from the DOM lazily.
- Wrap multiple conditional elements in `<template v-if="...">` to avoid extra wrapper tags.
- `v-show` keeps elements mounted and toggles CSS `display: none`.
- Prefer `v-if` for rare runtime switches and `v-show` for frequent UI toggles.

**You now know how to show and hide elements cleanly.** Next, lesson 4.2 renders dynamic arrays with `v-for` and explains why keys matter.
