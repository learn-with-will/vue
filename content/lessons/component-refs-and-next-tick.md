---
slug: component-refs-and-next-tick
title: "Component refs, defineExpose and nextTick"
topic: template-refs
kind: task
summary: "Call methods on child components via template refs, opt in with defineExpose(), and wait for DOM updates with nextTick()."
goal: "Expose child component methods intentionally with defineExpose() and inspect updated DOM safely using nextTick()."
requires: [dom-template-refs]
aliases: [component-refs, next-tick]
api: ["defineExpose()", "nextTick()", "ComponentExposed"]
tags: [defineExpose, nextTick, component-refs, dom]
related: [dom-template-refs, typescript-sfc-guide]
---
## Why you need it

> **Key idea:** Components using `<script setup>` are **closed by default**; use **`defineExpose()`** to share specific methods with a parent ref, and **`nextTick()`** to wait until DOM updates finish.

Sometimes Corner Café's checkout page needs to tell a child `<PaymentPanel />` to focus its card field or scroll the newly added cart item into view right after state changes. In `<script setup>`, parent template refs cannot see any of a child's internal variables unless the child explicitly opts in via `defineExpose()`. Meanwhile, mutating state updates the DOM asynchronously—reading `.scrollHeight` right after `cart.value.push(...)` still measures the *old* DOM unless you `await nextTick()`.

## Private by default and `defineExpose()`

> **Key idea:** Call **`defineExpose({ ... })`** inside a `<script setup>` child to expose only the methods or readonly values a parent should call.

```html
<!-- src/components/OrderDrawer.vue -->
<script setup lang="ts">
import { ref, useTemplateRef } from 'vue'

const isOpen = ref(false)
const headingEl = useTemplateRef<HTMLHeadingElement>('heading')

function openAndFocus() {
  isOpen.value = true
}

defineExpose({ openAndFocus, headingEl })
</script>

<template>
  <aside v-if="isOpen">
    <h2 ref="heading" tabindex="-1">Your Order</h2>
  </aside>
</template>
```

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { useTemplateRef } from 'vue'
import OrderDrawer from './components/OrderDrawer.vue'

const drawer = useTemplateRef('drawer')
</script>

<template>
  <button type="button" @click="drawer?.openAndFocus()">Open Drawer</button>
  <OrderDrawer ref="drawer" />
</template>
```

Keeping components closed by default stops parents from reaching into private internal refs and breaking encapsulation. Only properties listed in `defineExpose()` appear on `drawer.value`.

## Waiting for DOM updates with `nextTick()`

> **Key idea:** Vue batches reactive updates and patches the DOM asynchronously; **`await nextTick()`** pauses until those pending DOM updates are complete.

```sequence
@steps
actor script: Component script | mutates reactive ref @primary
actor vue: Vue queue | batches DOM patch @blue
actor dom: Browser DOM | updated elements @green
script -> vue: cart.value.push(item)
= State changes immediately, while DOM still reflects the previous list.
script -> vue: await nextTick()
= Script pauses until Vue flushes the queued render job.
vue -> dom: Applies DOM patches
= New <li> element is now mounted in the page.
dom --> script: Resumes after await
= Measuring scrollHeight or focusing the new node now works reliably.
```

```typescript
// Inside an async handler in <script setup>
import { nextTick, ref, useTemplateRef } from 'vue'

const items = ref(['Espresso', 'Latte'])
const listEl = useTemplateRef<HTMLUListElement>('list')

async function addItem(name: string) {
  items.value.push(name)
  // listEl.value?.children.length is still 2 here!
  await nextTick()
  // Now listEl.value?.children.length is 3
  listEl.value?.lastElementChild?.scrollIntoView({ behavior: 'smooth' })
}
```

> **You might think:** Updating `items.value.push(...)` synchronously adds the `<li>` element to the DOM on the very next line.
>
> **Actually:** Vue buffers all synchronous state changes within the same tick and updates the DOM once in a single batch. Without `await nextTick()`, DOM queries still see the previous state.

## Try it

**Step 1.** Create an `items` list in `src/App.vue` with a `listEl = useTemplateRef('list')` and an async `addDrink` button that logs `listEl.value?.children.length` *before* and *after* `await nextTick()`.

**Step 2.** Click the button once and observe the console output (`2` before `nextTick()`, `3` after `nextTick()`).

## Common mistakes

- **Expecting `<script setup>` variables to be accessible on a component ref without `defineExpose()`.** Without `defineExpose()`, `childRef.value?.myMethod` is `undefined`.
- **Importing `defineExpose` from `'vue'`.** Leave `defineExpose` unimported—it is a compile-time macro.
- **Calling `nextTick()` when a `computed()` value is all you need.** Reactive `computed()` values update synchronously on read; `nextTick()` is only needed when inspecting the patched DOM.

## Recap

- `<script setup>` components keep their internal bindings private unless exposed with `defineExpose()`.
- Parent components access exposed child methods through a `useTemplateRef()` pointing to `<Child ref="child" />`.
- Vue batches DOM updates asynchronously; use `await nextTick()` before measuring or focusing newly rendered DOM elements.

**You now know how to work with DOM and component refs cleanly.** Next, chapter 12 extracts reusable reactive logic into Composition API composables.
