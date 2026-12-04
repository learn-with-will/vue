---
slug: single-file-components
title: "Single-file components"
topic: getting-started
kind: concept
summary: "Understand the script, template, and style blocks of a .vue file and how scoped styles isolate component CSS."
goal: "Explain the three blocks of a Vue SFC and isolate component styles cleanly using <style scoped> and :deep()."
requires: [create-vue-app]
aliases: [anatomy-of-an-sfc, scoped-styles]
api: ["<script setup>", "<style scoped>", ":deep()"]
tags: [sfc, script-setup, scoped-css, components]
related: [create-vue-app, template-syntax]
---
## Why you need it

> **Key idea:** A **single-file component** keeps a UI piece's logic, markup, and styles together in one `.vue` file.

Corner Café's menu will soon have drink cards, category tabs, and a cart drawer. Splitting HTML, JavaScript, and CSS for one button into three far-apart folders forces constant jumping between files. A `.vue` file puts everything for one UI piece in one place while keeping each part cleanly separated.

> **Single-file component (SFC):** a `.vue` file that bundles `<script>`, `<template>`, and `<style>` blocks for one component.

## The three blocks of a `.vue` file

> **Key idea:** An SFC pairs **`<script setup>`** for logic, **`<template>`** for HTML markup, and **`<style>`** for CSS.

```html
<!-- src/components/CafeBadge.vue -->
<script setup lang="ts">
const status = 'Open until 6 PM'
</script>

<template>
  <span class="badge">{{ status }}</span>
</template>

<style scoped>
.badge {
  background: #1f8a60;
  color: #ffffff;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
}
</style>
```

Each block plays a clear role:

| Block | Required | Purpose |
|---|---|---|
| `<script setup lang="ts">` | Optional | Holds reactive state, functions, and imports in TypeScript |
| `<template>` | Optional (usually present) | Declares the HTML structure bound to script values |
| `<style scoped>` | Optional | Styles elements inside this component without leaking globally |

Top-level variables and imported components declared inside `<script setup>` are exposed directly to `<template>`. No `return { ... }` statement is needed.

> **You might think:** Browsers read `.vue` files directly without a build step.
>
> **Actually:** `@vitejs/plugin-vue` compiles each `.vue` file into standard JavaScript and CSS modules before sending it to the browser.

## Scoped styles and `:deep()`

> **Key idea:** Adding **`scoped`** rewrites CSS selectors with a unique data attribute so rules stay inside the component.

Without `scoped`, `.badge { color: red }` applies everywhere in your app. Adding `scoped` causes Vue's compiler to attach a unique attribute like `data-v-7a7a37b1` to every element in that component's template and CSS rule.

```flow
@steps
sfc: CafeBadge.vue | <style scoped> @primary
comp: Vue SFC compiler | adds data-v-7a7a37b1 @blue
dom: Rendered DOM | <span data-v-7a7a37b1 class="badge"> @green
css: Generated CSS | .badge[data-v-7a7a37b1] @amber
sfc -> comp: compiles
= Vite passes the .vue file to Vue's SFC compiler.
comp -> dom: tags elements
= Each HTML element in this template receives a unique attribute.
comp -> css: rewrites selectors
= Every CSS selector gets matching attribute scoping so styles do not leak.
```

> **Scoped CSS:** component styles transformed with a unique `data-v-*` attribute so they do not affect other components.

Sometimes a parent component needs to style HTML rendered inside a child component or rich-text block. Use **`:deep()`** to let one selector cross that boundary intentionally:

```css
/* Inside a scoped parent style block */
.menu-wrapper :deep(.highlight) {
  font-weight: 700;
}
```

## Common mistakes

- **Expecting global resets inside `<style scoped>`.** Writing `body { margin: 0 }` inside a scoped block adds `[data-v-...]` to `body`, so it never matches. Put global base styles in `src/assets/main.css` imported from `src/main.ts`.
- **Putting multiple `<script setup>` blocks in one file.** A `.vue` file allows at most one `<script setup>` block (and optionally one regular `<script>` block for rare module-level options).
- **Overusing deep selectors.** Reaching into child internals with `:deep()` couples parent CSS to child markup. Prefer props or CSS variables for theming.

## Recap

- Single-file components group `<script setup>`, `<template>`, and `<style>` in one `.vue` file.
- Top-level bindings inside `<script setup>` are automatically available inside `<template>`.
- `<style scoped>` isolates component CSS using compiler-generated `data-v-*` attributes.
- Use `:deep()` sparingly when a scoped rule must target nested child elements.

**You now understand how `.vue` files are structured and scoped.** Next, chapter 2 teaches template syntax, directives, and dynamic bindings.
