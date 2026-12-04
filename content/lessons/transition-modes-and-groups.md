---
slug: transition-modes-and-groups
title: "Transition modes and list transitions"
topic: transitions
kind: task
summary: "Prevent overlapping swaps with Transition mode=\"out-in\" and animate v-for lists smoothly with TransitionGroup."
goal: "Use mode=\"out-in\" on <Transition> for clean view swaps and animate v-for list additions, removals, and reorders with <TransitionGroup>."
requires: [transition-guide]
aliases: [transition-modes, transition-group]
api: ["mode='out-in'", "<TransitionGroup>", "-move"]
tags: [transitions, transition-group, animations, built-ins]
related: [transition-guide, list-rendering]
---
## Why you need it

> **Key idea:** **`mode="out-in"`** stops entering and leaving elements from jumping over each other, while **`<TransitionGroup>`** animates items added, removed, or reordered inside `v-for`.

When Corner Café swaps between **Coffee** and **Checkout** views inside `<Transition>`, both the departing view and incoming view animate simultaneously by default, causing an awkward vertical jump while both sit in the layout together. Meanwhile, adding or removing drinks in a `v-for` order queue needs `<TransitionGroup>` plus `.list-move` classes so neighboring rows glide smoothly into place.

## Transition modes (`out-in` and `in-out`)

> **Key idea:** Set **`mode="out-in"`** on `<Transition>` so the current element finishes leaving **before** the new element enters.

```html
<!-- src/components/StepCard.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const step = ref<'order' | 'done'>('order')
</script>

<template>
  <button type="button" @click="step = step === 'order' ? 'done' : 'order'">
    Switch step
  </button>
  <Transition name="fade" mode="out-in">
    <p v-if="step === 'order'" key="order">Step 1: Pick your drinks</p>
    <p v-else key="done">Step 2: Order ready at counter</p>
  </Transition>
</template>
```

Notice the distinct `key` attributes (and different tags or `v-if`/`v-else`)—without different keys or elements, Vue patches the same `<p>` text in place instead of triggering a transition! `mode="out-in"` is used in almost every tab, stepper, and `<RouterView>` transition.

## Animating `v-for` lists with `<TransitionGroup>`

> **Key idea:** **`<TransitionGroup tag="ul" name="list">`** animates every keyed item in a `v-for` list and adds **`-move`** classes when items shift position.

```html
<!-- src/components/OrderQueue.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const queue = ref([
  { id: 1, drink: 'Espresso' },
  { id: 2, drink: 'Oat Latte' },
])
</script>

<template>
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in queue" :key="item.id">
      {{ item.drink }}
      <button type="button" @click="queue = queue.filter((q) => q.id !== item.id)">Done</button>
    </li>
  </TransitionGroup>
</template>
```

```css
/* src/components/OrderQueue.vue (style scoped) */
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.25s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(16px);
}
.list-leave-active {
  position: absolute;
}
```

Adding `position: absolute` on `.list-leave-active` takes the departing `<li>` out of document flow so remaining items animate smoothly into its space via `.list-move`.

> **You might think:** `<TransitionGroup>` automatically wraps items in an extra `<span>` or `<div>` even when `tag="ul"` is missing.
>
> **Actually:** By default `<TransitionGroup>` renders **no wrapper element** (unlike Vue 2). Supply `tag="ul"` whenever you want a container element around the `<li>` children.

## Try it

**Step 1.** Add `OrderQueue.vue` with `.list-move` and `.list-leave-active { position: absolute; }` into `src/App.vue`.

**Step 2.** Remove the first item (`Espresso`) and verify `Oat Latte` slides smoothly upward instead of snapping abruptly.

## Common mistakes

- **Using `index` as `:key` inside `<TransitionGroup>`.** Every child inside `<TransitionGroup>` **must** have a unique primitive `item.id` key; using array index animates the wrong rows on deletion.
- **Forgetting `position: absolute` on `.list-leave-active`.** Without `position: absolute`, the leaving item holds its vertical space until its animation finishes, blocking `.list-move` from sliding neighbors up smoothly.
- **Swapping two `<p>` elements inside `<Transition>` without unique `key`s or distinct content.** Vue reuses identical element tags unless `key` differs.

## Recap

- `<Transition mode="out-in">` completes the leave transition before starting the next enter transition.
- `<TransitionGroup>` animates items inside `v-for` lists and renders no wrapper unless `tag="ul"` is provided.
- Always supply unique ID `:key` attributes on `<TransitionGroup>` children.
- Pair `.name-move` with `.name-leave-active { position: absolute; }` for smooth list reordering and deletions.

**You have finished chapter 17 on transitions.** Next, chapter 18 extends Vue with custom directives, reusable plugins, and render optimization directives.
