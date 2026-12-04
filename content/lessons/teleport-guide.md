---
slug: teleport-guide
title: "Teleport for modals and overlays"
topic: builtin-components
kind: task
summary: "Render modals and toasts outside parent overflow containers with <Teleport>, toggle with :disabled, and defer targets in Vue 3.5+."
goal: "Move modal DOM markup safely with <Teleport to>, disable teleporting conditionally, and use Vue 3.5 <Teleport defer>."
requires: [custom-ref-guide]
aliases: [teleport-basics, teleport-disabled]
api: ["<Teleport>", ":disabled", "defer"]
tags: [teleport, modal, built-ins, vue-3.5]
related: [keep-alive-and-async, transition-guide]
---
## Why you need it

> **Key idea:** **`<Teleport>`** moves a piece of template DOM into another location in the document (such as `body`) while keeping its Vue logic, props, and events inside the current component.

Corner Café's drink card sits inside a scrollable grid with `overflow: hidden` and a local `z-index`. If that card opens an ingredient-details modal directly inside its own DOM tree, the parent container clips the modal or traps its backdrop behind neighboring cards. `<Teleport to="body">` renders the modal's DOM at the end of `<body>` while still reading `drink` and emitting events from the card component.

## Moving DOM cleanly with `<Teleport>`

> **Key idea:** Wrap overlay markup in **`<Teleport to="body">`**; logical parent-child props, `provide`/`inject`, and events stay unchanged.

```html
<!-- src/components/DrinkModal.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const isOpen = ref(false)
</script>

<template>
  <button type="button" @click="isOpen = true">Nutrition info</button>
  <Teleport to="body">
    <div v-if="isOpen" class="modal-backdrop">
      <div class="modal-card">
        <h3>Oat Latte Ingredients</h3>
        <p>Espresso, steamed oat milk, 140 kcal.</p>
        <button type="button" @click="isOpen = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

Multiple `<Teleport to="body">` components simply append their DOM nodes in mount order inside `<body>`. Remember that CSS styling rules in `<style scoped>` still apply to the teleported DOM because Vue keeps the component's `data-v-*` attribute attached.

## Conditional `:disabled` and Vue 3.5 `defer`

> **Key idea:** Pass **`:disabled="isMobile"`** to keep content inline conditionally, and add **`defer`** (Vue 3.5+) when the target container renders later in the same mount cycle.

```html
<!-- Keep inline on narrow viewports; teleport to #modal-root on desktop -->
<Teleport to="#modal-root" defer :disabled="isInline">
  <OrderPreview />
</Teleport>
```

| Prop / Attribute | Purpose | Notes |
|---|---|---|
| `to="selector"` | CSS selector or DOM `HTMLElement` target | Target must exist before mount unless `defer` is set |
| `:disabled="bool"` | Renders children in place when `true` | Great for responsive inline-vs-drawer layouts |
| `defer` | Waits until the rest of the current render cycle finishes | **Vue 3.5+** — lets `<Teleport>` target a sibling rendered below it |

> **You might think:** `<Teleport>` breaks props, `inject()`, or `defineEmits()` because the DOM moved out to `<body>`.
>
> **Actually:** `<Teleport>` only moves the rendered **DOM nodes**. The logical Vue component tree remains unchanged, so props, emits, and `provide`/`inject` work normally.

## Try it

**Step 1.** Render `DrinkModal.vue` inside a `<div style="overflow: hidden; max-height: 80px;">` wrapper in `src/App.vue`.

**Step 2.** Click **Nutrition info** and inspect the DOM in browser DevTools to confirm the `.modal-backdrop` element appears directly inside `<body>` instead of inside the clipped `<div>`.

## Common mistakes

- **Targeting an element rendered further down in the template without `defer`.** Before Vue 3.5, `<Teleport to="#late-slot">` failed if `#late-slot` rendered after `<Teleport>` in the same tick. Add `defer` in Vue 3.5+ or place the target container in `index.html`.
- **Putting `<Teleport>` on a root node when expecting parent fallthrough attributes.** `$attrs` follow standard root rules; keep a clear wrapper or trigger inside the component.
- **Forgetting accessibility cleanup when opening a modal.** Pair teleported modals with `Escape` key handling and focus management.

## Recap

- `<Teleport to="body">` relocates DOM elements without altering Vue's logical component hierarchy.
- `:disabled="true"` keeps the content rendered inline in its original location.
- Vue 3.5's `defer` attribute lets `<Teleport>` resolve targets rendered later in the same update cycle.

**You now know how to render modals cleanly with `<Teleport>`.** Next, lesson 16.2 caches component state with `<KeepAlive>` and lazy-loads heavy UI with `defineAsyncComponent()`.
