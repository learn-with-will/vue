---
slug: provide-inject-basics
title: "Provide and inject fundamentals"
topic: dependency-injection
kind: concept
summary: "Solve prop drilling across deep component trees with provide(), inject(), app.provide(), and fallback default values."
goal: "Explain prop drilling and share data across deeply nested components using provide(), inject(), and app.provide()."
requires: [scoped-slots-guide]
aliases: [prop-drilling-problem, provide-and-inject, app-provide]
api: ["provide()", "inject()", "app.provide()"]
tags: [provide, inject, dependency-injection, prop-drilling]
related: [typed-provide-inject, pinia-basics]
---
## Why you need it

> **Key idea:** **`provide()`** and **`inject()`** pass shared data straight from an ancestor to any deep descendant without threading props through intermediate components.

In Corner Café's app, `App.vue` knows the café's active currency (`'USD'`) and dark-theme setting. Passing those props down through `<Layout>` → `<MenuSection>` → `<DrinkGroup>` → `<DrinkPrice>` forces every middle component to accept and forward props it never uses itself. That boilerplate chain is called **prop drilling**.

> **Prop drilling:** passing props down through intermediate components that do not use the data themselves, only to reach a deeply nested descendant.

```flow
@steps
app: App.vue | calls provide('currency', 'USD') @primary
mid: Layout -> MenuSection | skips forwarding props @neutral
leaf: DrinkPrice.vue | calls inject('currency') @green
app -> mid: renders tree
= Intermediate components stay clean with zero currency props.
app -> leaf: injects directly
= DrinkPrice walks up the component ancestor chain and reads 'USD'.
```

## Using `provide()`, `inject()`, and `app.provide()`

> **Key idea:** Call **`provide(key, value)`** in an ancestor (or `app.provide` in `main.ts`) and **`inject(key, defaultValue)`** inside any descendant.

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { provide } from 'vue'
import MenuSection from './components/MenuSection.vue'

provide('cafeName', 'Corner Café')
</script>

<template>
  <MenuSection />
</template>
```

```html
<!-- src/components/DrinkFooter.vue -->
<script setup lang="ts">
import { inject } from 'vue'

const cafeName = inject('cafeName', 'Local Café')
</script>

<template>
  <small>Ordered from {{ cafeName }}</small>
</template>
```

To make a setting or service available to **every** component in the entire app, register it on the application instance in `src/main.ts`:

```typescript
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
app.provide('cafeVersion', '3.5')
app.mount('#app')
```

Always register `app.provide(...)` before `app.mount('#app')`. Supplying a second argument to `inject(key, defaultValue)` prevents `undefined` when a component renders outside a provider (such as in isolated unit tests).

> **You might think:** `inject()` can read values provided by a sibling or child component.
>
> **Actually:** Injection only walks **upward** through parent/ancestor components and `app.provide`. Siblings and parents cannot inject values provided by a child.

## Common mistakes

- **Calling `provide()` or `inject()` inside an event handler or after `await`.** Like lifecycle hooks, both must be called **synchronously** during `<script setup>` execution.
- **Omitting a default value in `inject()` when testing components standalone.** Without a fallback value, `inject('cafeName')` returns `undefined` and logs a Vue warning if no ancestor provided `'cafeName'`.
- **Using `provide`/`inject` for every piece of app state.** Use `provide`/`inject` for subtree configuration or services; reach for Pinia (chapter 14) when unrelated routes share complex global state with actions.

## Recap

- `provide()` and `inject()` eliminate prop drilling across deeply nested components.
- `app.provide(key, value)` registers app-wide values in `src/main.ts` before `.mount()`.
- Pass a fallback second argument to `inject(key, fallback)` for safer standalone usage.
- Both functions must be called synchronously inside `<script setup>`.

**You now know how `provide()` and `inject()` bypass intermediate components.** Next, lesson 10.2 adds reactive updates and TypeScript symbol keys with `InjectionKey<T>`.
