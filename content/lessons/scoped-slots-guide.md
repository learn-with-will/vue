---
slug: scoped-slots-guide
title: "Scoped slots"
topic: slots-guide
kind: task
summary: "Pass child data back into parent slot templates, type slot contracts with defineSlots(), and build renderless logic components."
goal: "Expose child loop or state values via scoped slots and type them cleanly with defineSlots()."
requires: [slots-basics]
aliases: [scoped-slots]
api: ["<slot :item=\"item\">", "v-slot=\"{ item }\"", "defineSlots()"]
tags: [slots, scoped-slots, defineSlots, typescript]
related: [slots-basics, generic-components-and-vue-tsc]
---
## Why you need it

> **Key idea:** **Scoped slots** let a child component own data or iteration logic while letting the parent decide exactly **how each item looks**.

Suppose Corner Café needs a reusable `<MenuListSlot>` component that handles empty states, list markup, and sorting, while different pages want different row designs—a compact price line on the receipt screen, and an interactive card with an **Order** button on the storefront. Plain slots run only in parent scope, so the parent cannot see each looped `drink` variable unless the child exposes it as a slot prop.

> **Scoped slot:** a slot where the child passes attributes onto `<slot :prop="value">` so the parent can destructure them via `#slotName="{ prop }"`.

## Passing and reading slot props

> **Key idea:** Bind props onto **`<slot>`** inside the child, then destructure them inside **`<template #name="{ ... }">`** in the parent.

```html
<!-- src/components/MenuListSlot.vue -->
<script setup lang="ts">
interface Drink { id: number; name: string; price: number }
const { items } = defineProps<{ items: Drink[] }>()

defineSlots<{
  header?: () => unknown
  item(props: { drink: Drink; index: number }): unknown
}>()
</script>

<template>
  <section>
    <header><slot name="header">Corner Café Menu</slot></header>
    <ul>
      <li v-for="(drink, index) in items" :key="drink.id">
        <slot name="item" :drink="drink" :index="index">
          {{ drink.name }}
        </slot>
      </li>
    </ul>
  </section>
</template>
```

```html
<!-- src/App.vue -->
<template>
  <MenuListSlot :items="drinks">
    <template #item="{ drink, index }">
      <strong>#{{ index + 1 }} {{ drink.name }}</strong>
      <span> — ${{ drink.price.toFixed(2) }}</span>
    </template>
  </MenuListSlot>
</template>
```

Notice `defineSlots<T>()` (Vue 3.3+): like `defineProps`, it is an unimported macro that gives TypeScript full type inference for `drink` and `index` right inside the parent's `<template #item="{ drink, index }">`!

```flow
@steps
child: MenuListSlot | loops items with v-for @primary
slot: <slot name="item"> | exposes :drink and :index @blue
parent: App.vue #item | destructures { drink, index } @green
child -> slot: passes loop data
= Each iteration binds drink and index as slot props.
slot -> parent: renders template
= App.vue formats each row using its own markup and the child's drink data.
```

> **You might think:** `<slot name="item" :drink="drink">` passes `name` into the parent's slot props object too.
>
> **Actually:** `name` is reserved by Vue to identify the slot (`#item`). Every *other* bound attribute on `<slot>` becomes a property on the parent's slot props object.

## Default scoped slot shorthand

When a component has **only** a default scoped slot (no named slots), the parent can attach `v-slot="{ item }"` directly onto the component tag itself without a `<template>` wrapper:

```html
<DrinkFilter :items="drinks" v-slot="{ drink }">
  <span>{{ drink.name }}</span>
</DrinkFilter>
```

Do not mix component-level `v-slot` with other named `<template #header>` slots inside the same component tag—when using multiple slots, always use explicit `<template #default="...">` and `<template #header>` tags.

## Try it

**Step 1.** Add `src/components/MenuListSlot.vue` from above into your project.

**Step 2.** Render `<MenuListSlot :items="drinks">` inside `src/App.vue` with a custom `#item="{ drink, index }"` template displaying `#1 Espresso — $3.00`.

**Step 3.** Confirm the fallback header `Corner Café Menu` renders and each drink row reflects the parent's custom formatting.

## Common mistakes

- **Mixing component-level `v-slot` with named `<template #header>`.** Putting `v-slot="{ drink }"` on `<MenuListSlot>` while also placing `<template #header>` inside creates an ambiguous scope compiler error. Always use `<template #default="{ drink }">` when named slots are present.
- **Expecting slot props without binding them on `<slot>`.** Attributes passed on `<MenuListSlot>` go to props or `$attrs`, not into slot props—only attributes bound on `<slot :foo="bar">` arrive in `#name="{ foo }"`.
- **Importing `defineSlots` from `'vue'`.** Keep `defineSlots` unimported; it is a compile-time macro.

## Recap

- Scoped slots let children pass runtime values (`<slot :drink="drink">`) into parent templates.
- Parents receive slot props via `<template #item="{ drink }">` (or `v-slot="{ drink }"` for default-only components).
- `defineSlots<{ ... }>()` (Vue 3.3+) gives strict TypeScript autocomplete and checking for slot props.
- Reserved `<slot name="...">` selects the slot name and is excluded from the slot props object.

**You now know how to build flexible slotted components.** Next, chapter 10 avoids deep prop drilling using `provide()` and `inject()`.
