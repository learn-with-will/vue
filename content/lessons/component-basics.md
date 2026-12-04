---
slug: component-basics
title: "Defining and importing components"
topic: components-and-props
kind: task
summary: "Split large Vue pages into reusable child components, import them inside script setup, and follow PascalCase naming conventions."
goal: "Create child .vue components, import them cleanly in script setup, and apply Vue component naming rules."
requires: [watchers-effect-and-timing]
aliases: [defining-components, importing-components, component-naming]
api: ["<ComponentName />", "import Child from '...'"]
tags: [components, imports, naming, composition]
related: [single-file-components, component-props]
---
## Why you need it

> **Key idea:** Components let you break a growing page into **small, independent `.vue` building blocks** that each manage their own markup and state.

Putting Corner Café's header, menu filters, drink cards, and cart inside one 400-line `App.vue` makes every edit risky. Splitting each piece into its own `.vue` file keeps files short, reusable, and easy to test.

> **Component:** a reusable, self-contained UI unit defined in its own `.vue` file with independent state and markup.

## Importing and registering components

> **Key idea:** In `<script setup>`, importing a `.vue` file automatically makes it available in `<template>` with **no extra registration step**.

```html
<!-- src/components/CafeBanner.vue -->
<template>
  <header class="banner">
    <h1>Corner Café</h1>
    <p>Roasted fresh every morning</p>
  </header>
</template>
```

```html
<!-- src/App.vue -->
<script setup lang="ts">
import CafeBanner from './components/CafeBanner.vue'
</script>

<template>
  <CafeBanner />
</template>
```

Each `<CafeBanner />` instance creates its own isolated state. If you render three `<DrinkCounter />` tags on one page, clicking `+` inside the first card never changes the other two.

## Component naming conventions

> **Key idea:** Name component files and template tags in **multi-word PascalCase** such as `CafeBanner.vue` and `<CafeBanner />`.

| Convention | Example | Why Vue recommends it |
|---|---|---|
| Multi-word names | `DrinkCard.vue`, not `Card.vue` | Prevents clashing with existing or future HTML elements |
| `PascalCase` in SFCs | `<DrinkCard />` | Visually distinguishes Vue components from native HTML tags |
| Prefix base components | `BaseButton.vue`, `BaseBadge.vue` | Groups shared presentational UI cleanly in `src/components/` |

Remember to keep self-closing tags like `<DrinkCard />` strictly inside `.vue` SFC templates. Native browser HTML parsers only treat standard void tags (`<br>`, `<img>`) as self-closing.

## Try it

**Step 1.** Create `src/components/CafeHours.vue`:

```html
<!-- src/components/CafeHours.vue -->
<script setup lang="ts">
const hours = '7 AM – 6 PM daily'
</script>

<template>
  <p>Open {{ hours }}</p>
</template>
```

**Step 2.** Import and render `<CafeHours />` inside `src/App.vue`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import CafeHours from './components/CafeHours.vue'
</script>

<template>
  <main>
    <h1>Corner Café</h1>
    <CafeHours />
  </main>
</template>
```

**Step 3.** Run `npm run dev` and verify both the heading and the opening hours render on screen.

## Common mistakes

- **Using single-word names like `Menu.vue` or `Header.vue`.** Native HTML already has `<menu>` and `<header>` tags. Use `CafeMenu.vue` or `AppHeader.vue`.
- **Forgetting to import the child component in `<script setup>`.** Unlike globally registered components, local SFC imports must appear at the top of `<script setup>`.
- **Sharing a plain top-level `let` variable across instances.** Keep per-card reactive state inside `<script setup>` so each rendered component instance gets a fresh copy.

## Recap

- Every `.vue` file is a reusable component with its own isolated state.
- Importing a `.vue` component in `<script setup>` registers it for `<template>` automatically.
- Use multi-word `PascalCase` filenames and template tags (`<DrinkCard />`) to avoid HTML tag collisions.

**You now know how to split UIs into separate component files.** Next, lesson 7.2 passes dynamic data into child components using typed props.
