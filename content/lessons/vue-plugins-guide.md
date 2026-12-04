---
slug: vue-plugins-guide
title: "Writing Vue plugins"
topic: extensibility-and-performance
kind: task
summary: "Package global components, custom directives, and typed provide/inject services into reusable plugins installed via app.use()."
goal: "Author a typed Vue plugin with install(app, options) and register it cleanly in src/main.ts."
requires: [custom-directives-guide]
aliases: [vue-plugins]
api: ["app.use()", "Plugin", "app.provide()"]
tags: [plugins, app-use, extensibility, typescript]
related: [custom-directives-guide, provide-inject-basics]
---
## Why you need it

> **Key idea:** A **Vue plugin** bundles reusable setup—global directives, components, or `app.provide()` services—behind a single **`app.use(plugin, options)`** call.

In Corner Café's apps, you might want a shared `cafeUi` plugin that registers `<CafeBadge />`, installs `v-highlight`, and provides a currency formatter (`$formatPrice` or typed `InjectionKey`) in one step. Vue Router and Pinia are themselves plugins installed with `app.use()`. Writing your own plugin keeps `src/main.ts` clean and lets you reuse setup across multiple projects.

> **Plugin:** an object with an `install(app, options)` method (or an install function itself) registered via `app.use()` to extend a Vue application instance.

## Authoring a typed plugin with `install(app, options)`

> **Key idea:** Implement **`Plugin`** with **`install(app: App, options)`** to register components, directives, and `app.provide()` values cleanly.

```typescript
// src/plugins/cafeKit.ts
import type { App, InjectionKey } from 'vue'
import { vHighlight } from '../directives/highlight'

export interface CafeKitOptions {
  currencySymbol: string
}

export const FormatPriceKey: InjectionKey<(price: number) => string> = Symbol('formatPrice')

export const cafeKit = {
  install(app: App, options: CafeKitOptions = { currencySymbol: '$' }) {
    app.directive('highlight', vHighlight)
    app.provide(FormatPriceKey, (price: number) => {
      return `${options.currencySymbol}${price.toFixed(2)}`
    })
  },
}
```

```typescript
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'
import { cafeKit } from './plugins/cafeKit'

createApp(App).use(cafeKit, { currencySymbol: '€' }).mount('#app')
```

Notice how `cafeKit` combines `app.directive` and `app.provide(FormatPriceKey, ...)` cleanly. Any component can inject `FormatPriceKey` with full TypeScript types—no fragile untyped `globalProperties` needed!

## Plugin safety rules

> **Key idea:** Prefer **`app.provide(InjectionKey, ...)`** over `app.config.globalProperties` so TypeScript infers injected helpers automatically in `<script setup>`.

| Plugin capability | How `install(app)` registers it | Best practice |
|---|---|---|
| Global directive | `app.directive('highlight', vHighlight)` | Document the directive name and accepted modifiers |
| Global component | `app.component('CafeBadge', CafeBadge)` | Use only for truly ubiquitous UI primitives |
| Shared helper/service | `app.provide(FormatPriceKey, fn)` | Export the typed `InjectionKey` alongside the plugin |

> **You might think:** Adding `app.config.globalProperties.$format = ...` makes `$format` available inside `<script setup>` automatically.
>
> **Actually:** `globalProperties` only appears inside `<template>` (not as a variable in `<script setup>`) and requires manual TypeScript module augmentation. Exporting a typed `InjectionKey` for `inject()` works smoothly in both `<script setup>` and `<template>`.

## Try it

**Step 1.** Create `src/plugins/cafeKit.ts` and register `.use(cafeKit, { currencySymbol: '$' })` before `.mount('#app')` in `src/main.ts`.

**Step 2.** Inject `FormatPriceKey` inside `App.vue` and apply `v-highlight` on a special badge to confirm both the directive and the provided formatter work app-wide.

## Common mistakes

- **Calling `app.use(plugin)` after `app.mount('#app')`.** Directives and provided keys registered after mounting are unavailable during initial render.
- **Calling `app.use(plugin)` twice expecting options to update.** Vue skips installing the exact same plugin twice on the same `app` instance.
- **Overusing `app.component()` for page-specific components.** Global registration prevents Vite from tree-shaking unused components out of lazy chunks.

## Recap

- Plugins expose an `install(app, options)` method (or function) passed to `app.use(plugin, options)`.
- Install plugins in `src/main.ts` **before** calling `.mount('#app')`.
- Prefer `app.provide()` with typed `InjectionKey` symbols over untyped `globalProperties`.
- Avoid registering every component globally so Vite can tree-shake unused views.

**You now know how to build and install custom Vue plugins.** Next, lesson 18.3 shows when and how to skip redundant template renders with `v-once` and `v-memo`.
