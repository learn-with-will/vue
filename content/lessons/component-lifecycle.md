---
slug: component-lifecycle
title: "Component lifecycle hooks"
topic: lifecycle-and-watchers
kind: concept
summary: "Understand the stages of a Vue component's life and run setup or cleanup code in onMounted and onUnmounted."
goal: "Explain the Vue component lifecycle and register mount and unmount callbacks cleanly in script setup."
requires: [form-v-model]
aliases: [lifecycle-hooks, on-mounted, on-unmounted]
api: ["onMounted()", "onUnmounted()", "onUpdated()"]
tags: [lifecycle, hooks, onMounted, onUnmounted]
related: [form-v-model, watchers-watch]
---
## Why you need it

> **Key idea:** **Lifecycle hooks** let you run code right after Vue renders a component to the DOM or right before Vue removes it.

Corner Café wants a live "Open for 42 minutes" counter on the header and wants to fetch today's specials once the page mounts. Inside `<script setup>`, top-level code runs **before** the HTML elements exist in the browser DOM. Waiting for `onMounted()` guarantees the DOM is ready, and cleaning up timers in `onUnmounted()` prevents memory leaks.

> **Lifecycle hook:** a function you register in `<script setup>` that Vue invokes automatically at a specific stage of a component's life.

## The lifecycle stages

> **Key idea:** Every component moves through **creation (`setup`)**, **mounting**, **reactive updates**, and **unmounting**.

```flow
@steps
setup: script setup runs | creates state @primary
mount: onMounted | DOM nodes ready @green
update: onUpdated | after state re-render @blue
unmount: onUnmounted | cleans up timers @red
setup -> mount: initial render
= Vue compiles the template, creates DOM elements, and calls onMounted.
mount -> update: state changes
= Reactive changes re-render the DOM and trigger onUpdated.
update -> unmount: v-if turns false
= Leaving the tree tears down watchers and runs onUnmounted.
```

Because `<script setup>` itself replaces the old `beforeCreate` and `created` Options API hooks, start initializing state right at the top level of `<script setup>`.

| Composition API hook | When Vue calls it | Common job |
|---|---|---|
| `onBeforeMount` | Right before initial DOM mount | Rare pre-mount inspection |
| `onMounted` | After component DOM is inserted | Start timers, fetch data, read DOM size |
| `onBeforeUpdate` | Before DOM patches on reactive change | Read old DOM scroll position |
| `onUpdated` | After DOM patches on reactive change | Run logic on updated DOM |
| `onBeforeUnmount` | Right before teardown starts | Last chance to read active refs |
| `onUnmounted` | After component and watchers tear down | Clear intervals, remove window listeners |

Note that Vue 3 renamed the older Vue 2 `beforeDestroy` and `destroyed` names to `onBeforeUnmount` and `onUnmounted`.

## `onMounted` and `onUnmounted` in practice

> **Key idea:** Register **synchronous** hooks at the top level of `<script setup>`, and pair every timer or window listener with **`onUnmounted()`**.

```html
<!-- src/components/ShiftClock.vue -->
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

const secondsOpen = ref(0)
let timerId: ReturnType<typeof setInterval> | undefined

onMounted(() => {
  timerId = setInterval(() => {
    secondsOpen.value++
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timerId)
})
</script>

<template>
  <p>Kitchen active: {{ secondsOpen }}s</p>
</template>
```

> **You might think:** You can register `onMounted()` inside an `await fetch(...)` callback or `setTimeout`.
>
> **Actually:** Lifecycle hooks must be called **synchronously** during `<script setup>` execution so Vue knows which component instance owns them. Register `onMounted(async () => ...)` instead of `await`ing before `onMounted()`.

## Common mistakes

- **Calling `onMounted()` after an `await` statement.** Placing `await loadConfig()` before `onMounted()` breaks the active component binding and triggers a Vue warning. Always register hooks before any `await`.
- **Starting `setInterval` or `window.addEventListener` without `onUnmounted()`.** When a `v-if` hides the component, orphan timers keep firing in the background and leak memory.
- **Mutating reactive state unconditionally inside `onUpdated()`.** Changing state on every update creates an infinite render loop. Use a `computed()` or watcher instead.

## Recap

- `<script setup>` runs during component creation before any DOM nodes exist.
- `onMounted()` runs after Vue inserts the component's DOM into the page.
- `onUnmounted()` cleans up intervals, sockets, and global event listeners.
- Always register lifecycle hooks synchronously at the top level of `<script setup>`.

**You now know when component hooks run and how to clean them up.** Next, lesson 6.2 uses `watch()` to react whenever specific reactive values change.
