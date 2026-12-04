---
slug: keep-alive-and-async
title: "KeepAlive and async components"
topic: builtin-components
kind: task
summary: "Preserve switched component state with <KeepAlive>, use onActivated/onDeactivated, and lazy-load heavy components with defineAsyncComponent()."
goal: "Cache dynamic tab components with <KeepAlive> and split heavy components into async chunks with defineAsyncComponent()."
requires: [teleport-guide]
aliases: [keep-alive-component, define-async-component]
api: ["<KeepAlive>", "onActivated()", "defineAsyncComponent()"]
tags: [keep-alive, async-components, performance, built-ins]
related: [teleport-guide, guards-and-lazy-routes]
---
## Why you need it

> **Key idea:** **`<KeepAlive>`** preserves inactive component state when switching tabs, while **`defineAsyncComponent()`** downloads heavy components only when they are first needed.

In Corner Café's staff tablet view, switching from the **Custom Order** tab to the **Menu Notes** tab and back resets every typed input if `component :is` destroys the inactive component each time. Meanwhile, loading a heavy chart or receipt PDF previewer inside the initial bundle slows down startup for baristas who never open it.

## Preserving state with `<KeepAlive>`

> **Key idea:** Wrap `<component :is="activeTab" />` inside **`<KeepAlive>`** to cache inactive instances instead of unmounting them, using **`include`**, **`exclude`**, and **`max`** to bound memory.

```html
<!-- src/components/StaffTabs.vue -->
<script setup lang="ts">
import { shallowRef } from 'vue'
import OrderTab from './OrderTab.vue'
import NotesTab from './NotesTab.vue'

const activeTab = shallowRef(OrderTab)
</script>

<template>
  <button type="button" @click="activeTab = OrderTab">Order</button>
  <button type="button" @click="activeTab = NotesTab">Notes</button>

  <KeepAlive :max="5" :include="['OrderTab', 'NotesTab']">
    <component :is="activeTab" />
  </KeepAlive>
</template>
```

Notice two details:
- **`shallowRef(OrderTab)`** avoids deeply proxying component definition objects.
- Inside a cached component, `onMounted()` runs only once; use **`onActivated()`** and **`onDeactivated()`** whenever you need code to run each time the cached tab enters or leaves the screen.

## Lazy-loading with `defineAsyncComponent()`

> **Key idea:** **`defineAsyncComponent(() => import('./Heavy.vue'))`** splits a component into a separate chunk loaded on demand, with optional loading and error states.

```typescript
// Inside <script setup lang="ts">
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'

const SalesChart = defineAsyncComponent({
  loader: () => import('./SalesChart.vue'),
  loadingComponent: LoadingSpinner,
  delay: 200,
  timeout: 5000,
})
```

Setting `delay: 200` prevents a spinner flash when the chunk loads quickly over a fast connection. Remember: use `defineAsyncComponent()` for components inside templates (modals, heavy widgets); for Vue Router pages, pass `() => import(...)` directly in your route config (chapter 13).

> **You might think:** `<KeepAlive :include="['OrderTab']">` matches the filename `OrderTab.vue` even if you never name the component.
>
> **Actually:** Vue 3.2.34+ automatically infers a component's `name` from its `.vue` filename (`OrderTab`), or you can set an explicit name with `defineOptions({ name: 'OrderTab' })`.

## Try it

**Step 1.** Wrap two tab components containing an `<input v-model="note">` inside `<KeepAlive>` in `src/App.vue`.

**Step 2.** Type a note in Tab A, switch to Tab B, and switch back—confirm your typed text stays intact without resetting.

## Common mistakes

- **Passing `ref(OrderTab)` instead of `shallowRef(OrderTab)` to `<component :is>`.** Wrapping a component definition object inside deep `ref()` logs a Vue performance warning. Always use `shallowRef`.
- **Caching unbounded dynamic components without `:max`.** Without `:max`, every unique cached view stays in memory for the session. Set `:max="5"` or `:include` on `<KeepAlive>`.
- **Expecting `onMounted()` to run every time a kept-alive tab becomes visible.** Use `onActivated()` for code that must refresh on every revisit.

## Recap

- `<KeepAlive>` caches switched components in memory so form input and scroll state survive tab changes.
- Use `include`, `exclude`, and `max` to control which components stay cached.
- Hook into `onActivated()` and `onDeactivated()` for lifecycle work on cached instances.
- Use `defineAsyncComponent()` to lazy-load heavy in-page components with optional loading and timeout configuration.

**You now know how to cache active views and lazy-load heavy components.** Next, lesson 16.3 examines Vue's experimental `<Suspense>` component for coordinating async setup trees.
