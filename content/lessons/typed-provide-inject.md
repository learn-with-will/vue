---
slug: typed-provide-inject
title: "Reactive injection and typed keys"
topic: dependency-injection
kind: task
summary: "Share reactive state safely with readonly() and mutation callbacks, and avoid key collisions using typed InjectionKey symbols."
goal: "Provide reactive refs safely with readonly() and Symbol InjectionKey<T> tokens for full TypeScript type safety."
requires: [provide-inject-basics]
aliases: [reactive-provide, injection-keys]
api: ["InjectionKey<T>", "readonly()", "Symbol()"]
tags: [provide-inject, typescript, injection-key, reactivity]
related: [provide-inject-basics, composables-basics]
---
## Why you need it

> **Key idea:** Passing plain strings like `'currency'` invites naming typos and loses TypeScript types; **`InjectionKey<T>`** symbols and **`readonly()`** keep shared reactive state safe.

In a growing Corner Café app, an imported plugin might also provide `'theme'` or `'config'` under a plain string key, overwriting yours silently. Worse, if a provider hands out a writable `ref`, any deep descendant can mutate it directly, making it hard to trace where state changed. Pairing `Symbol()` with `InjectionKey<T>` and `readonly()` solves both problems.

> **Injection key:** a unique `Symbol` typed with Vue's `InjectionKey<T>` interface so `provide()` and `inject()` share exact TypeScript types without string collisions.

## Reactive provide with `readonly()` and updater functions

> **Key idea:** Wrap provided refs with **`readonly()`** and include an **updater function** so only the provider owner mutates the state.

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { provide, readonly, ref } from 'vue'
import { CurrencyKey } from './keys'

const currency = ref<'USD' | 'EUR'>('USD')
function setCurrency(next: 'USD' | 'EUR') {
  currency.value = next
}

provide(CurrencyKey, {
  currency: readonly(currency),
  setCurrency,
})
</script>
```

Because `readonly(currency)` blocks direct writes from child components, descendants read `currency.value` reactively and call `setCurrency('EUR')` when they want the provider to make a change. That preserves one-way ownership across deep trees.

## Typed keys with `Symbol` and `InjectionKey<T>`

> **Key idea:** Export **`Symbol()`** constants typed as **`InjectionKey<T>`** from a shared file so TypeScript infers injected values automatically.

```typescript
// src/keys.ts
import type { InjectionKey, Ref } from 'vue'

export interface CurrencyContext {
  currency: Readonly<Ref<'USD' | 'EUR'>>
  setCurrency: (next: 'USD' | 'EUR') => void
}

export const CurrencyKey: InjectionKey<CurrencyContext> = Symbol('currency')
```

```html
<!-- src/components/DrinkPrice.vue -->
<script setup lang="ts">
import { inject, ref } from 'vue'
import { CurrencyKey } from '../keys'

const context = inject(CurrencyKey, {
  currency: ref('USD'),
  setCurrency: () => {},
})
</script>

<template>
  <button type="button" @click="context.setCurrency('EUR')">
    Currency: {{ context.currency }}
  </button>
</template>
```

Notice two benefits here:
1. `Symbol('currency')` is guaranteed unique—even if another library calls `Symbol('currency')`, the two symbols never collide.
2. When `App.vue` calls `provide(CurrencyKey, ...)`, TypeScript flags any missing property or wrong type immediately at compile time.

> **You might think:** Calling `inject(CurrencyKey)` returns `CurrencyContext` directly with no fallback needed.
>
> **Actually:** Without a default value, `inject(CurrencyKey)` has type `CurrencyContext | undefined` because TypeScript cannot prove an ancestor rendered a matching `provide()`. Supply a fallback or handle `undefined`.

## Try it

**Step 1.** Create `src/keys.ts` with `CurrencyKey` as shown above.

**Step 2.** Provide `{ currency: readonly(currency), setCurrency }` in `src/App.vue` and inject `CurrencyKey` in a child `<DrinkPrice />` component.

**Step 3.** Click the button inside `<DrinkPrice />` and verify the currency switches between `'USD'` and `'EUR'` across the tree.

## Common mistakes

- **Passing a plain string instead of `InjectionKey<T>`.** Plain strings do not carry TypeScript payload types into `inject()` and can collide across plugins.
- **Providing an unwrapped `ref` and letting deep children mutate `.value` directly.** Wrap the ref in `readonly()` and expose a clear setter function alongside it.
- **Passing a reactive value unwrapped (`currency.value`) to `provide()`.** Passing `currency.value` passes a static string `'USD'` that never updates descendants; always pass the `ref` (or `readonly(ref)`) itself.

## Recap

- Pass a `ref` (not `.value`) to `provide()` so descendants stay reactive when state changes.
- Wrap shared refs in `readonly()` and supply an updater callback to keep state mutations in the provider.
- Use `Symbol()` typed with `InjectionKey<T>` to prevent key collisions and keep TypeScript inference intact.
- Provide a fallback to `inject(Key, defaultValue)` to avoid `T | undefined`.

**You now know how to share typed reactive state deeply with `provide` and `inject`.** Next, chapter 11 accesses DOM nodes and child APIs with template refs and `nextTick()`.
