---
slug: dom-template-refs
title: "DOM and list template refs"
topic: template-refs
kind: task
summary: "Access real DOM elements using Vue 3.5 useTemplateRef(), bind list refs inside v-for, and generate SSR-safe IDs with useId()."
goal: "Read DOM elements cleanly with useTemplateRef(), handle v-for template ref arrays, and pair labels with useId()."
requires: [typed-provide-inject]
aliases: [template-refs-dom, v-for-template-refs]
api: ["useTemplateRef()", "useId()", "ref=\"name\""]
tags: [template-refs, useTemplateRef, useId, dom, vue-3.5]
related: [component-refs-and-next-tick, watchers-effect-and-timing]
---
## Why you need it

> **Key idea:** **`useTemplateRef()`** (Vue 3.5+) gives you direct access to a rendered DOM element for browser APIs like `.focus()`, `.scrollIntoView()`, or canvas drawing.

Vue's declarative templates cover almost every UI need. A few browser jobs—focusing Corner Café's drink search box on mount or scrolling to a newly added receipt item—require calling methods directly on the underlying HTML element. A template `ref` attribute hands you that live DOM reference once the component mounts.

> **Template ref:** a reference obtained via the special `ref="name"` template attribute pointing to a mounted DOM element or child component instance.

## Reading DOM elements with `useTemplateRef()`

> **Key idea:** Pass a string key to **`useTemplateRef<HTMLElement>('key')`** in `<script setup>` and match it with **`ref="key"`** in `<template>`.

```html
<!-- src/components/SearchBox.vue -->
<script setup lang="ts">
import { onMounted, useId, useTemplateRef } from 'vue'

const searchInput = useTemplateRef<HTMLInputElement>('search-input')
const inputId = useId()

onMounted(() => {
  searchInput.value?.focus()
})
</script>

<template>
  <label :for="inputId">Search café menu</label>
  <input :id="inputId" ref="search-input" type="search" />
</template>
```

Notice two Vue 3.5 features working together here:
- **`useTemplateRef('search-input')`** lets you pick any variable name (`searchInput`) without matching the template string name (`'search-input'`). Before Vue 3.5, you had to declare a `ref(null)` whose variable name matched `ref="..."` exactly.
- **`useId()`** generates a unique, SSR-safe ID (`for` + `id`) so multiple `<SearchBox />` instances never duplicate DOM IDs.

Because DOM elements only exist after mounting, `searchInput.value` is `null` during initial `<script setup>` execution and gets populated right before `onMounted()`. Always guard with optional chaining (`searchInput.value?.focus()`).

## Refs inside `v-for` and function refs

> **Key idea:** Binding `ref="items"` inside a **`v-for`** loop populates `useTemplateRef` with an **array** of elements; note that array order is not guaranteed to match source order.

```html
<!-- src/components/DrinkTabs.vue -->
<script setup lang="ts">
import { onMounted, useTemplateRef } from 'vue'

const tabs = ['Coffee', 'Tea', 'Pastries']
const tabRefs = useTemplateRef<HTMLButtonElement[]>('tab-buttons')

onMounted(() => {
  console.log('Rendered tab count:', tabRefs.value?.length)
})
</script>

<template>
  <button v-for="tab in tabs" :key="tab" ref="tab-buttons" type="button">
    {{ tab }}
  </button>
</template>
```

For full control over dynamic lists, pass a function ref `:ref="(el) => setItemRef(id, el)"` to store each element in a `Map` keyed by `id`. Note that Vue invokes a function ref with `null` when that element unmounts.

> **You might think:** Reading `searchInput.value` right at the top level of `<script setup>` returns the `<input>` element.
>
> **Actually:** Top-level `<script setup>` runs *before* the template renders. `searchInput.value` starts as `null` until the component mounts (or inside a `watchEffect` that checks `if (searchInput.value)`).

## Try it

**Step 1.** Put `SearchBox.vue` from above into `src/App.vue` and start `npm run dev`.

**Step 2.** Reload the page and confirm the cursor focuses the search `<input>` automatically, and inspect the generated `id`/`for` pair from `useId()` in DevTools.

## Common mistakes

- **Accessing `searchInput.value` before `onMounted()`.** Accessing `.focus()` at top level throws `Cannot read properties of null`. Always read template refs inside `onMounted()`, event handlers, or guarded watchers.
- **Assuming `v-for` template ref arrays always match filtered array order.** Vue populates list ref arrays during patching; use a `:ref="(el) => ..."` callback keyed by `item.id` when order matters.
- **Using `useTemplateRef` in `watch` without handling `null`.** When `v-if` hides the element, the template ref turns back into `null`, so check `if (el)` before calling DOM methods.

## Recap

- `useTemplateRef('name')` (Vue 3.5+) binds cleanly to `ref="name"` without variable-name coupling.
- Template refs start as `null` until mount; always access them in `onMounted()`, handlers, or null-checked watchers.
- `useId()` (Vue 3.5+) generates unique, accessibility-friendly IDs for `<label :for>` and `<input :id>`.
- `ref` inside `v-for` populates an array; use a function `:ref` when you need a `Map` keyed by item ID.

**You now know how to reach DOM elements cleanly.** Next, lesson 11.2 exposes child component methods with `defineExpose()` and coordinates DOM timing with `nextTick()`.
