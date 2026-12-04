---
slug: generic-components-and-vue-tsc
title: "Generic components and vue-tsc"
topic: typescript-vue
kind: task
summary: "Build reusable typed components using <script setup lang=\"ts\" generic=\"T\"> and run full project type checks with vue-tsc."
goal: "Author constrained generic components with generic=\"T\" and verify all .vue templates with vue-tsc --noEmit."
requires: [typescript-sfc-guide]
aliases: [generic-components, type-checking-vue-tsc]
api: ["generic='T'", "vue-tsc --noEmit"]
tags: [typescript, generics, vue-tsc, sfc]
related: [typescript-sfc-guide, scoped-slots-guide]
---
## Why you need it

> **Key idea:** **`generic="T"`** on `<script setup>` lets one reusable list or dropdown component preserve the caller's exact item type across props, emits, and scoped slots.

Corner Café uses a single selector component for both `DrinkItem[]` (which has `price` and `calories`) and `PastryItem[]` (which has `allergens`). Typing `items: any[]` throws away autocomplete inside `#option="{ item }"` slots, while hardcoding `DrinkItem[]` prevents reusing the component for pastries. Generic components preserve exact types for every caller.

> **Generic component:** a Vue SFC declaring type parameters with `<script setup lang="ts" generic="T">` so TypeScript infers `T` from the parent's props.

## Authoring generic SFCs with `generic="T"`

> **Key idea:** Add **`generic="T extends ..."`** directly on the `<script setup lang="ts">` tag; TypeScript infers `T` automatically from the passed `:items` prop.

```html
<!-- src/components/GenericSelect.vue -->
<script setup lang="ts" generic="T extends { id: string; label: string }">
const { items, selectedId } = defineProps<{
  items: T[]
  selectedId?: string
}>()

const emit = defineEmits<{
  select: [item: T]
}>()

defineSlots<{
  option?: (props: { item: T }) => unknown
}>()
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <button type="button" :aria-pressed="item.id === selectedId" @click="emit('select', item)">
        <slot name="option" :item="item">{{ item.label }}</slot>
      </button>
    </li>
  </ul>
</template>
```

When `App.vue` passes `drinks: DrinkOption[]` (which has `id`, `label`, and `price`), both `@select="(chosen) => ..."` and `<template #option="{ item }">` know `chosen` and `item` have `.price`—with zero manual casts! You can even declare multiple type parameters (`generic="T extends object, K extends keyof T"`).

## Running full template checks with `vue-tsc`

> **Key idea:** Vite strips TypeScript during `vite build` without checking types; run **`npx vue-tsc --noEmit`** in your scripts and CI to type-check both `.ts` and `.vue` templates.

```json
// package.json (scripts excerpt)
{
  "scripts": {
    "typecheck": "vue-tsc --noEmit",
    "build": "vue-tsc --noEmit && vite build"
  }
}
```

Plain `tsc` only reads `.ts` files and ignores `.vue` templates completely. `vue-tsc` (powered by Volar's language core) parses every `.vue` `<template>` and `<script setup>`, verifying prop types, event payloads, generic slots, and template refs across your whole project.

> **You might think:** Running `vite build` fails automatically if a `.vue` file has a TypeScript error.
>
> **Actually:** Vite uses esbuild/rolldown to strip types without running TypeScript's type checker. Always run `vue-tsc --noEmit` in `npm run typecheck` or before `vite build`.

## Try it

**Step 1.** Add `src/components/GenericSelect.vue` from above and pass an array of `{ id: 'oat', label: 'Oat Latte', price: 4.5 }` from `src/App.vue` using `<template #option="{ item }">{{ item.label }} (${{ item.price }})</template>`.

**Step 2.** Run `npx vue-tsc --noEmit` and confirm zero type errors, then test passing a misspelled field like `item.cost` to verify `vue-tsc` catches the template mistake immediately.

## Common mistakes

- **Running plain `tsc --noEmit` instead of `vue-tsc --noEmit`.** Plain `tsc` skips `.vue` files and misses template type bugs.
- **Omitting `extends { id: string }` constraints on `generic="T"` when accessing `item.id`.** Add an `extends` constraint whenever the generic component's own template reads shared fields like `id` or `label`.
- **Adding `"allowJs": false` issues or forgetting `"vue-tsc"` in `devDependencies`.** Ensure `vue-tsc` and `@vue/tsconfig` (or `"strict": true` in `tsconfig.json`) are configured in the project.

## Recap

- `<script setup lang="ts" generic="T">` (Vue 3.3+) enables generic SFCs whose type parameter `T` is inferred per usage.
- Generic `T` flows cleanly across `defineProps`, `defineEmits`, and `defineSlots`.
- `vite build` does not type-check; run `vue-tsc --noEmit` to validate `.ts` files and `.vue` templates before shipping.

**You have finished chapter 19 on TypeScript with Vue.** Next, chapter 20 wraps up the course with Vitest testing, debugging reactivity bugs, Vite production builds, and the Corner Café Tested Release capstone.
