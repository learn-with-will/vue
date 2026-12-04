---
slug: class-and-style
title: "Class and style bindings"
topic: templates-and-bindings
kind: task
summary: "Toggle CSS classes with objects or arrays and apply dynamic inline styles with automatic camelCase and vendor handling."
goal: "Bind dynamic CSS classes and inline style objects or arrays cleanly in Vue templates."
requires: [attribute-binding-guide]
aliases: [class-binding-object, class-binding-array, style-binding-object, style-binding-array]
api: [":class", ":style"]
tags: [class, style, bindings, css]
related: [attribute-binding-guide, ref-state]
---
## Why you need it

> **Key idea:** Vue enhances **`:class`** and **`:style`** so you can toggle classes and CSS properties cleanly with objects and arrays instead of concatenating strings.

Corner Café menu cards need visual states: an `"active"` highlight when selected, a `"sold-out"` fade when empty, and dynamic accent colors for seasonal drinks. Building class strings with `'card ' + (active ? 'active' : '')` gets messy fast and invites missing-space bugs. Vue lets you pass plain objects and arrays to `:class` and `:style`.

## Class bindings with objects and arrays

> **Key idea:** Pass an **object** to toggle classes by boolean truthiness, or an **array** to combine multiple class expressions.

```html
<!-- src/components/DrinkRow.vue -->
<script setup lang="ts">
const isSelected = true
const isSoldOut = false
const sizeClass = 'size-large'
</script>

<template>
  <div class="drink-row" :class="{ selected: isSelected, 'sold-out': isSoldOut }">
    Oat Latte
  </div>
  <div :class="[sizeClass, { 'sold-out': isSoldOut }]">
    Seasonal Special
  </div>
</template>
```

Notice two helpful rules:
- A static `class="drink-row"` merges cleanly with a dynamic `:class="{ ... }"`.
- Class names with hyphens (like `'sold-out'`) need quotes as object keys.

When an element accumulates many conditional classes, move the object into a script variable or computed value to keep the template uncluttered.

## Inline style bindings

> **Key idea:** Pass an object with **camelCase** (or quoted kebab-case) keys to **`:style`**, or an array of style objects to merge them.

```html
<!-- src/components/PromoBanner.vue -->
<script setup lang="ts">
const baseStyle = {
  padding: '0.75rem 1rem',
  borderRadius: '8px',
}
const promoStyle = {
  backgroundColor: '#1f8a60',
  color: '#ffffff',
}
</script>

<template>
  <p :style="[baseStyle, promoStyle]">2-for-1 Cold Brew until 3 PM</p>
</template>
```

Vue handles vendor prefixes (such as `transform` or `userSelect` when needed) automatically. You can also pass an array of fallback values for a property (`{ display: ['-webkit-box', '-ms-flexbox', 'flex'] }`), and Vue renders the last one the browser supports.

> **You might think:** Using `:style` everywhere is better than CSS classes.
>
> **Actually:** Prefer `:class` for states like active, disabled, or error so your CSS stays reusable in `<style scoped>`. Reserve `:style` for truly dynamic values like coordinates, progress widths, or server-sent hex colors.

## Try it

**Step 1.** Put this Corner Café status tag inside `src/App.vue`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
const isOpen = true
const accent = '#1f8a60'
</script>

<template>
  <span class="pill" :class="{ open: isOpen }" :style="{ borderColor: accent }">
    {{ isOpen ? 'Open' : 'Closed' }}
  </span>
</template>

<style scoped>
.pill { padding: 0.25rem 0.75rem; border: 2px solid #999; border-radius: 999px; }
.open { font-weight: 700; }
</style>
```

**Step 2.** Toggle `isOpen` to `false` and verify `.open` disappears while `.pill` stays applied.

## Common mistakes

- **Omitting quotes on hyphenated class keys.** Writing `:class="{ sold-out: true }"` is a JavaScript syntax error because of the minus sign. Always quote keys with hyphens: `{ 'sold-out': true }`.
- **Forgetting CSS units in `:style`.** Writing `{ padding: 12 }` renders invalid CSS because `12` has no unit. Write `{ padding: '12px' }`.
- **Replacing static classes mentally.** A dynamic `:class` adds to static `class="..."`; it does not overwrite it.

## Recap

- `:class="{ active: isReady }"` toggles classes based on truthy values and merges with static `class`.
- `:class="[baseClass, { active: isReady }]"` combines fixed and conditional classes.
- `:style="{ backgroundColor: hex }"` accepts camelCase keys and arrays of style objects.
- Prefer `:class` for predefined visual states and `:style` for computed runtime numbers or colors.

**You now know all core template bindings.** Next, chapter 3 introduces reactive state with `ref`, `reactive`, and `computed`, ending with your first Corner Café project.
