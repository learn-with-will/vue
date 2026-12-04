---
slug: reactivity-proxy-internals
title: "How Vue's Proxy reactivity works"
topic: reactivity-internals
kind: concept
summary: "Understand how Vue 3 uses JavaScript Proxies, dependency tracking, and trigger queues—plus Vue 3.5 speedups and upcoming Vue 3.6 internals."
goal: "Explain how Vue 3 intercepts property access with Proxies, tracks active effects, and triggers DOM updates."
requires: [project-cafe-storefront]
aliases: [how-reactivity-works]
api: ["Proxy", "track()", "trigger()"]
tags: [reactivity, internals, proxy, performance]
related: [shallow-and-raw-reactivity, custom-ref-guide]
---
## Why you need it

> **Key idea:** Understanding Vue's **Proxy** tracking explains why destructuring breaks `reactive()`, why `.value` exists on `ref()`, and how Vue updates only affected components.

So far you have followed practical rules like "prefer `ref()`" and "use `storeToRefs()`". Knowing *how* Vue tracks reads and triggers re-renders turns those rules from memorized trivia into clear mental models that help you diagnose tricky state bugs fast.

## Track and trigger with JavaScript Proxies

> **Key idea:** When a component renders or a `computed()` evaluates, Vue marks that effect as active, records every property read inside **`track()`**, and re-runs affected subscribers when **`trigger()`** fires on write.

```flow
@steps
effect: Active effect runs | render or computed @primary
get: Proxy get trap | calls track() @blue
set: Proxy set trap | calls trigger() @green
queue: Scheduler queue | batches next DOM patch @amber
effect -> get: reads state.cups
= Reading a reactive property records this component as a subscriber.
get -> set: user updates cups
= Assigning state.cups = 3 invokes the Proxy set handler.
set -> queue: notifies subscribers
= trigger() schedules only the subscribers that read cups.
```

In simplified form, Vue's reactive wrapper intercepts reads and writes like this:

```javascript
// Conceptual model of reactive()
function createReactive(target) {
  return new Proxy(target, {
    get(obj, key, receiver) {
      track(obj, key)
      return Reflect.get(obj, key, receiver)
    },
    set(obj, key, value, receiver) {
      const result = Reflect.set(obj, key, value, receiver)
      trigger(obj, key)
      return result
    },
  })
}
```

Why did `const { cups } = order` break reactivity earlier? Reading `order.cups` returns the plain primitive number `2` directly, so later writes to `order.cups` never touch the local `cups` variable. With `ref()`, reading or writing `.value` always passes through the wrapper object's getter and setter.

## Vue 3.5 gains and Vue 3.6 roadmap

> **Key idea:** **Vue 3.5** refactored reactivity internals to cut memory use and speed up large array tracking, while **Vue 3.6 (RC)** explores **Alien Signals** and **Vapor Mode**.

- **Vue 3.5 (stable baseline):** redesigned dependency linking reduces memory usage by up to 56% and speeds up operations on large deeply reactive arrays.
- **Vue 3.6 (release candidate):** integrates a leaner signal propagation core (Alien Signals) and introduces opt-in **Vapor Mode** (`<script setup vapor>`), which compiles templates to direct DOM instructions without a Virtual DOM. Vapor Mode is forthcoming and not required for standard apps today.

> **You might think:** Vue compares the entire page's HTML string on every `ref` change.
>
> **Actually:** Fine-grained Proxy tracking knows *which specific components* read a changed property, so unrelated sibling components never re-render when `cart.itemCount` updates.

## Common mistakes

- **Comparing `reactive(raw) === raw` and expecting `true`.** `reactive()` returns a `Proxy` wrapper around `raw`. Always work with the Proxy reference returned by `reactive()`, never the original `raw` object.
- **Mutating the raw object directly.** Writing `raw.cups = 5` bypasses the Proxy `set` trap and updates memory silently without triggering UI re-renders.
- **Ignoring Proxy overhead on huge read-only datasets.** Wrapping 50,000 static map markers deeply wastes memory; use `shallowRef` or `markRaw` (lesson 15.2).

## Recap

- Vue 3 wraps reactive objects in ES6 `Proxy` traps (`get` calls `track`, `set` calls `trigger`) and wraps refs in `.value` getters/setters.
- Subscribers are tracked dynamically during render, `computed`, and `watchEffect` execution.
- `reactive(raw) !== raw`; always mutate the reactive Proxy, not the underlying raw object.
- Vue 3.5 brings major memory and array speedups; Vue 3.6 RC previews Alien Signals and opt-in Vapor Mode.

**You now understand Vue's Proxy reactivity engine.** Next, lesson 15.2 avoids unnecessary deep tracking with `shallowRef`, `shallowReactive`, `toRaw`, and `markRaw`.
