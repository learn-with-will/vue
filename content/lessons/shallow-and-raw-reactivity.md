---
slug: shallow-and-raw-reactivity
title: "Shallow reactivity and raw objects"
topic: reactivity-internals
kind: task
summary: "Opt out of deep Proxy wrapping for large datasets or third-party class instances using shallowRef, shallowReactive, toRaw, and markRaw."
goal: "Optimize large state trees and external library instances safely with shallowRef, triggerRef, shallowReactive, toRaw, and markRaw."
requires: [reactivity-proxy-internals]
aliases: [shallow-ref, shallow-reactive, to-raw-and-mark-raw]
api: ["shallowRef()", "triggerRef()", "toRaw() / markRaw()"]
tags: [reactivity, shallowRef, toRaw, markRaw, performance]
related: [reactivity-proxy-internals, custom-ref-guide]
---
## Why you need it

> **Key idea:** Deep reactivity is helpful for normal UI state, while **`shallowRef()`** and **`markRaw()`** prevent expensive Proxy wrapping on huge lists or third-party class instances.

Suppose Corner Café loads a 10,000-row historical sales export for a chart, or mounts a third-party `Chart.js` or Leaflet map instance inside a component. Deeply wrapping every nested object or private class field in a `Proxy` wastes CPU cycles and can break class methods that rely on private `#fields` or `WeakMap` identities. Vue provides shallow and raw escape hatches for exactly those cases.

> **Shallow ref:** a ref created with `shallowRef()` that only triggers updates when `.value` itself is reassigned, without wrapping nested properties in Proxies.

## Using `shallowRef()`, `triggerRef()`, and `shallowReactive()`

> **Key idea:** **`shallowRef()`** only tracks `.value = nextValue` reassignments; call **`triggerRef(r)`** manually if you mutate a nested property in place.

```typescript
// src/composables/useSalesExport.ts
import { shallowRef, triggerRef } from 'vue'

export interface SaleRow { id: number; drink: string; total: number }

export function useSalesExport() {
  const rows = shallowRef<SaleRow[]>([])

  function replaceRows(fresh: SaleRow[]) {
    // Triggers reactive update cleanly:
    rows.value = fresh
  }

  function appendInPlace(row: SaleRow) {
    // Nested mutation does NOT trigger by itself on shallowRef:
    rows.value.push(row)
    triggerRef(rows)
  }

  return { rows, replaceRows, appendInPlace }
}
```

Similarly, **`shallowReactive()`** makes only the **root-level properties** of an object reactive (`state.title = 'New'` triggers, while `state.nested.count++` does not). Use `shallowRef()` over `shallowReactive()` in most cases so state ownership stays explicit via `.value`.

## Inspecting and skipping Proxies with `toRaw()` and `markRaw()`

> **Key idea:** **`toRaw(proxy)`** unwraps a Vue Proxy back to the original plain object, and **`markRaw(obj)`** marks an object so Vue never wraps it in a Proxy.

```typescript
// src/composables/useChartInstance.ts
import { markRaw, reactive, toRaw } from 'vue'

export function createRawDemo() {
  const rawOrder = { drink: 'Latte', qty: 1 }
  const reactiveOrder = reactive(rawOrder)

  // True: toRaw returns the exact original object
  console.log(toRaw(reactiveOrder) === rawOrder)

  // markRaw prevents reactive() from proxying third-party instances
  const chartEngine = markRaw({
    id: 'sales-chart',
    draw: () => 'rendered',
  })
  const state = reactive({ chart: chartEngine })
  console.log(state.chart === chartEngine) // true
}
```

| Helper | Behavior | Best use case |
|---|---|---|
| `shallowRef(val)` | Tracks only `.value = ...` replacement | Large immutable/fetched arrays or big read-only payloads |
| `triggerRef(r)` | Forces subscribers of a `shallowRef` to re-run | After an intentional in-place mutation on `shallowRef` |
| `shallowReactive(obj)` | Tracks only top-level keys | Flat wrapper state holding non-reactive nested objects |
| `toRaw(proxy)` | Returns underlying raw target (non-reactive) | Passing state to non-Vue libraries or serializing without Proxy overhead |
| `markRaw(obj)` | Marks object permanently non-reactive | Third-party class instances (`Chart`, `MapGL`), large lookup tables |

> **You might think:** Holding a reference from `toRaw(proxy)` and mutating it updates the screen cleanly while avoiding Proxy cost.
>
> **Actually:** Mutating the raw object returned by `toRaw()` **skips Vue's reactivity system completely**, leaving your UI out of sync. Use `toRaw()` strictly for reading, comparing, or handing data to external code.

## Try it

**Step 1.** Create a `shallowRef(['Espresso'])` list in `src/App.vue` with two buttons: one that runs `list.value.push('Mocha')` alone, and one that runs `list.value = [...list.value, 'Latte']`.

**Step 2.** Observe that `.push()` alone does not re-render until `triggerRef(list)` runs or `.value` is replaced with a new array reference.

## Common mistakes

- **Mutating `shallowRef.value.items.push(...)` and wondering why the screen froze.** Reassign `.value = [...items, next]` or call `triggerRef()`.
- **Passing a `markRaw()` object inside another component expecting `watch()` to see nested edits.** `markRaw()` is opt-out by design—it never becomes reactive even when assigned into `reactive()`.
- **Writing to `toRaw(state)` instead of `state`.** Only mutate the reactive Proxy if you want templates and watchers to react.

## Recap

- `shallowRef()` skips deep Proxy conversion and triggers updates only when `.value` is reassigned (or via `triggerRef()`).
- `shallowReactive()` makes only top-level object properties reactive.
- `toRaw()` retrieves the underlying non-reactive object for reading or external interop.
- `markRaw()` prevents external class instances or massive static objects from ever being wrapped in Proxies.

**You now know how to opt out of deep reactivity when performance or external objects demand it.** Next, lesson 15.3 builds custom reactive wrappers with `customRef()`.
