---
slug: custom-directives-guide
title: "Custom directives"
topic: extensibility-and-performance
kind: task
summary: "Build reusable low-level DOM directives like v-focus and v-highlight, use directive lifecycle hooks, and read binding values."
goal: "Author typed custom directives in <script setup> or app.directive() and read values, arguments, and modifiers."
requires: [transition-modes-and-groups]
aliases: [custom-directives-basics, directive-hooks, directive-binding-values]
api: ["vFocus", "Directive", "app.directive()"]
tags: [directives, dom, extensibility, typescript]
related: [vue-plugins-guide, dom-template-refs]
---
## Why you need it

> **Key idea:** **Custom directives** package low-level DOM tweaks—like auto-focusing an input on mount or attaching tooltips—when components or composables are heavier than needed.

Corner Café wants every modal's first input to receive focus automatically when rendered, or wants a quick `v-highlight="'emerald'"` attribute to tint special badges without creating wrapper components. In `<script setup>`, any camelCase variable starting with `v` (like `vFocus`) registers automatically as a template directive (`v-focus`).

> **Custom directive:** a reusable `v-` template attribute defined by lifecycle hooks (`mounted`, `updated`, `unmounted`) for low-level DOM manipulation.

## Defining a custom directive in `<script setup>`

> **Key idea:** Declare `const vName: Directive = { ... }` in `<script setup>` for local use, or register globally with **`app.directive('name', ...)`**.

```html
<!-- src/components/QuickOrderInput.vue -->
<script setup lang="ts">
import type { Directive } from 'vue'

const vFocus: Directive<HTMLInputElement> = {
  mounted: (el) => el.focus(),
}
</script>

<template>
  <input v-focus placeholder="Customer name..." />
</template>
```

For directives that only need `mounted` and `updated` with identical logic, pass a single function directly (`app.directive('highlight', (el, binding) => ...)`).

## Directive hooks and `binding` values

> **Key idea:** Directive hooks receive **`(el, binding, vnode, prevVnode)`**, where `binding` carries `.value`, `.oldValue`, `.arg`, and `.modifiers`.

```typescript
// src/directives/highlight.ts
import type { Directive } from 'vue'

export const vHighlight: Directive<HTMLElement, string> = {
  mounted(el, binding) {
    el.style.backgroundColor = binding.value || '#edfaf3'
    if (binding.modifiers.bold) el.style.fontWeight = '700'
  },
  updated(el, binding) {
    if (binding.value !== binding.oldValue) {
      el.style.backgroundColor = binding.value
    }
  },
}
```

When a template writes `<span v-highlight.bold="'#d1f4e2'">Daily Special</span>`:
- `binding.value` is `'#d1f4e2'`.
- `binding.modifiers.bold` is `true`.

| Directive hook | Matches component hook | Typical use |
|---|---|---|
| `created` | Before element attributes apply | Rare pre-mount setup |
| `mounted` | `onMounted` | Focus elements, attach third-party DOM libs |
| `updated` | `onUpdated` | Sync DOM when `binding.value` changes |
| `unmounted` | `onUnmounted` | Clean up observers or event listeners |

> **You might think:** Custom directives are a great way to render complex HTML cards and handle business state.
>
> **Actually:** Prefer **components** and **composables** for UI layout and reactive state. Reserve custom directives strictly for direct DOM manipulation on single HTML elements.

## Try it

**Step 1.** Create `vFocus` in `src/App.vue` and attach `v-focus` to an `<input>` toggled by a `v-if="showInput"` button.

**Step 2.** Toggle `showInput` to `true` and confirm the input receives focus automatically every time it mounts.

## Common mistakes

- **Applying custom directives to multi-root components.** Directives follow fallthrough `$attrs` rules; on multi-root components, Vue warns and skips attaching the directive.
- **Using a variable name that does not start with `v`.** Inside `<script setup>`, only `vMyDir` registers as `v-my-dir`; `focusDirective` does not.
- **Forgetting `unmounted` cleanup on directives that add `window` listeners.** Remove observers or global listeners inside `unmounted(el)` just as you would in `onUnmounted`.

## Recap

- Any `vSomething` variable in `<script setup>` registers automatically as `v-something`.
- Register app-wide directives in `main.ts` with `app.directive('name', directive)`.
- Use `binding.value`, `binding.arg`, and `binding.modifiers` inside `mounted` and `updated` hooks.
- Prefer components and composables unless you strictly need direct DOM access.

**You now know how to build custom directives.** Next, lesson 18.2 packages directives, components, and global providers into reusable Vue plugins.
