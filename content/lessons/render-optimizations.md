---
slug: render-optimizations
title: "Render optimizations: v-once and v-memo"
topic: extensibility-and-performance
kind: task
summary: "Skip redundant updates on static subtrees with v-once and memoize expensive v-for rows using v-memo."
goal: "Apply v-once and v-memo intentionally for large lists or static blocks after measuring real bottlenecks."
requires: [vue-plugins-guide]
aliases: [v-once-directive, v-memo-directive]
api: ["v-once", "v-memo=\"[deps]\""]
tags: [performance, v-once, v-memo, rendering]
related: [list-rendering, shallow-and-raw-reactivity]
---
## Why you need it

> **Key idea:** Vue's reactivity and Virtual DOM are already fast; **`v-once`** and **`v-memo`** are targeted escape hatches for giant static blocks or 1,000+ item lists.

Corner Café's regular 20-drink menu updates in less than a millisecond without optimization directives. Suppose, however, you build a staff inventory table with 2,000 rows where clicking one row changes `selectedId`, forcing Vue to diff all 2,000 rows unless unchanged rows skip patching. `v-memo` lets Vue skip diffing every row whose dependencies stayed identical.

## Freezing static subtrees with `v-once`

> **Key idea:** **`v-once`** renders an element and its children **exactly one time**, skipping all future updates even if reactive values inside change.

```html
<!-- src/components/CafeTerms.vue -->
<script setup lang="ts">
const openingYear = 2018
</script>

<template>
  <footer v-once>
    <p>Corner Café Roasters — Serving Seattle since {{ openingYear }}</p>
    <p>100% single-origin espresso, brewed daily.</p>
  </footer>
</template>
```

Because `v-once` skips every subsequent update, never put it on a block whose dynamic text or classes should change when state updates!

## Skipping list patches with `v-memo`

> **Key idea:** **`v-memo="[a, b]"`** caches a template subtree and only re-renders it when **at least one value inside the dependency array changes**.

```html
<!-- src/components/InventoryTable.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const rows = ref(Array.from({ length: 1000 }, (_, i) => ({ id: i, name: `Item ${i}`, stock: 12 })))
const selectedId = ref<number | null>(null)
</script>

<template>
  <ul>
    <li
      v-for="row in rows"
      :key="row.id"
      v-memo="[row.id === selectedId, row.stock]"
      :class="{ selected: row.id === selectedId }"
      @click="selectedId = row.id"
    >
      {{ row.name }} — Stock: {{ row.stock }}
    </li>
  </ul>
</template>
```

Without `v-memo`, changing `selectedId` from `4` to `5` diffs all 1,000 `<li>` nodes. With `v-memo="[row.id === selectedId, row.stock]"`, **only two rows** (`id 4` and `id 5`) see `row.id === selectedId` flip between `true` and `false`—the other 998 rows skip Virtual DOM creation and diffing completely!

Note that `v-memo="[]"` (an empty dependency array) behaves identically to `v-once`.

> **You might think:** Adding `v-memo` to every `v-for` loop in your app is a free performance boost.
>
> **Actually:** For typical 10–100 item lists, maintaining dependency arrays adds mental clutter and risks stale UI if you forget a dependency (such as `row.name`). Profile first, and reserve `v-memo` for genuinely large lists (`1,000+` rows) or heavy row subtrees.

## Try it

**Step 1.** Render `InventoryTable.vue` with `v-memo="[row.id === selectedId]"` in `src/App.vue`.

**Step 2.** Click row `3`, then click row `7`, and confirm both `.selected` highlights swap immediately. Then try omitting `row.stock` from `v-memo` while incrementing `row.stock++` to observe how a missing dependency freezes that row's display.

## Common mistakes

- **Forgetting a dependency inside `v-memo="[...]"`.** If a `<li>` displays `{{ row.price }}` and `row.price` changes while absent from `v-memo`, the row will render stale data.
- **Placing `v-once` around interactive buttons or forms.** Everything inside `v-once` stops reacting after its initial render.
- **Optimizing prematurely before measuring.** Keep templates simple with normal `v-for` unless Vue DevTools Profiler confirms a rendering bottleneck.

## Recap

- `v-once` renders a static element and its descendants once and skips all future updates.
- `v-memo="[dep1, dep2]"` skips re-rendering a subtree unless one of its dependency expressions changes.
- On large `v-for` lists, `v-memo="[item.id === selectedId]"` limits updates strictly to the newly selected and deselected rows.
- Measure performance before adding `v-memo`, and keep its dependency list complete.

**You have finished chapter 18 on extensibility and render tuning.** Next, chapter 19 covers advanced TypeScript patterns for SFCs, generic components, and `vue-tsc`.
