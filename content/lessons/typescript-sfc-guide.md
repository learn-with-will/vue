---
slug: typescript-sfc-guide
title: "TypeScript in SFCs: props, emits and refs"
topic: typescript-vue
kind: task
summary: "Type <script setup lang=\"ts\"> components accurately with interface props, tuple emits, ref<T>(), and typed template refs."
goal: "Configure TypeScript in Vue SFCs to type props, emits, reactive refs, and ComponentExposed child refs."
requires: [render-optimizations]
aliases: [typescript-sfc-setup, typing-props-emits, typing-refs]
api: ["lang='ts'", "ComponentExposed", "useTemplateRef<T>()"]
tags: [typescript, sfc, props, emits, refs]
related: [generic-components-and-vue-tsc, component-refs-and-next-tick]
---
## Why you need it

> **Key idea:** **`<script setup lang="ts">`** unlocks full static type checking across TypeScript code **and** template expressions in `.vue` files.

As Corner Café grows, renaming a field on `DrinkItem` or changing an event payload breaks callers silently in plain JavaScript. Turning on `lang="ts"` in `<script setup>` lets your editor and build pipeline catch missing props, typos in `@add` payloads, and `null` template refs before anything runs in a browser.

## Typing props, emits, and reactive state

> **Key idea:** Use **type-based `defineProps<T>()`**, **tuple `defineEmits<T>()`**, and generic **`ref<T>()`** for clear, zero-runtime-overhead types.

```html
<!-- src/components/DrinkOrderRow.vue -->
<script setup lang="ts">
import { ref } from 'vue'

export interface DrinkOrderProps {
  name: string
  price: number
  size?: 'S' | 'M' | 'L'
}

const { name, price, size = 'M' } = defineProps<DrinkOrderProps>()

const emit = defineEmits<{
  updateQty: [qty: number]
}>()

const qty = ref<number>(1)
function increment() {
  qty.value++
  emit('updateQty', qty.value)
}
</script>
```

TypeScript infers `ref(1)` as `Ref<number>` automatically; add an explicit generic `ref<string | null>(null)` whenever a ref starts `null` or holds a union type.

## Typing DOM and component template refs

> **Key idea:** Pass the DOM element type to **`useTemplateRef<HTMLInputElement>('key')`**, or use **`ComponentExposed<typeof Child>`** from `vue-component-type-helpers`.

```html
<!-- src/components/TypedRefsDemo.vue -->
<script setup lang="ts">
import { onMounted, useTemplateRef } from 'vue'
import type { ComponentExposed } from 'vue-component-type-helpers'
import OrderDrawer from './OrderDrawer.vue'

const noteInput = useTemplateRef<HTMLInputElement>('note-input')
const drawerRef = useTemplateRef<ComponentExposed<typeof OrderDrawer>>('drawer')

onMounted(() => {
  noteInput.value?.focus()
})
</script>

<template>
  <input ref="note-input" placeholder="Barista note" />
  <OrderDrawer ref="drawer" />
  <button type="button" @click="drawerRef?.openAndFocus()">Open</button>
</template>
```

Notice `ComponentExposed<typeof OrderDrawer>`: unlike `InstanceType<typeof Child>`, `ComponentExposed` reads the exact methods listed inside `<script setup>`'s `defineExpose()`, including generic components!

> **You might think:** Leaving `lang="ts"` off `<script setup>` still type-checks your `.vue` template if `tsconfig.json` exists.
>
> **Actually:** Every `.vue` file that uses TypeScript syntax inside `<script setup>` or `<template>` needs `<script setup lang="ts">`.

## Try it

**Step 1.** Create `DrinkOrderRow.vue` with `<script setup lang="ts">` and deliberately pass `:price="'3.00'"` (a string) from `App.vue`.

**Step 2.** Run `npx vue-tsc --noEmit` in your terminal and observe TypeScript flagging the type mismatch on `:price` right inside the template.

## Common mistakes

- **Omitting `null` in `ref<string>(null)`.** Passing `null` without `ref<string | null>(null)` triggers a strict TypeScript error.
- **Using `Event` without narrowing `(e.target as HTMLInputElement).value`.** Standard DOM `Event.target` is `EventTarget | null`; cast or use `v-model` when reading `.value`.
- **Typing `defineEmits` with legacy Vue 3.2 call signatures when tuple syntax is cleaner.** Tuple syntax `updateQty: [qty: number]` (Vue 3.3+) is shorter and easier to read.

## Recap

- Add `lang="ts"` to `<script setup>` to enable TypeScript across scripts and templates.
- Use `defineProps<Props>()` with Vue 3.5 destructuring defaults and tuple `defineEmits<{ ... }>()`.
- Type nullable refs explicitly (`ref<Drink | null>(null)`).
- Use `useTemplateRef<HTMLInputElement>` for DOM nodes and `ComponentExposed<typeof Child>` for exposed child components.

**You now know how to type standard SFCs thoroughly.** Next, lesson 19.2 authors reusable generic components and automates type checks with `vue-tsc`.
