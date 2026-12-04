---
slug: what-is-vue
title: "What Vue is"
topic: getting-started
kind: concept
summary: "What Vue is for, why progressive adoption matters, and how Composition API compares with Options API."
goal: "Explain declarative rendering in Vue, distinguish progressive adoption modes, and choose the Composition API for new projects."
requires: []
aliases: [progressive-framework, options-vs-composition-api]
api: ["ref()", "<script setup>"]
tags: [vue, basics, declarative-rendering, composition-api]
related: [create-vue-app, single-file-components]
---
## Why you need it

> **Key idea:** Vue lets you build interactive screens by describing **what the page should show**, not how to update each element by hand.

Corner Café needs a web menu where customers filter drinks and adjust quantities. With plain JavaScript, every button click forces you to search the DOM, update text nodes, and sync totals manually. One missed selector leaves the screen out of sync with your data.

Vue replaces manual DOM updates with **declarative rendering**. You keep your data in JavaScript and write an HTML template that reads it. When the data changes, Vue updates only the parts of the page that depend on it.

> **Vue:** a progressive JavaScript framework for building web user interfaces with declarative templates and automatic state tracking.

> **Declarative rendering:** describing what the screen should look like for a given piece of data, letting the framework handle DOM updates.

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const drink = ref('Espresso')
</script>

<template>
  <h1>Now serving: {{ drink }}</h1>
  <button @click="drink = 'Oat Latte'">Switch drink</button>
</template>
```

Clicking the button updates `drink`, and Vue updates the heading on screen right away. You never call `document.querySelector` or touch `.textContent` yourself.

## The progressive framework

> **Key idea:** You can adopt Vue **one piece at a time**, from a single `<script>` tag to a full single-page app.

> **Progressive framework:** a framework designed to scale smoothly from enhancing one HTML widget to powering a complete web application.

Vue does not lock you into one project setup. You can drop a `<script>` tag into an existing HTML page with zero build tools. Or you can scaffold a full project with a build tool, routing, and TypeScript.

```tree
How you can adopt Vue
  Static HTML page
    [CDN] Drop in a script tag | zero build tools needed @blue
  Existing server app
    [Widget] Mount Vue on one section | keep backend templates @green
  Full web app
    [SPA] Vite + Vue Router + Pinia | modular pages and stores @primary
```

## Composition API and Options API

> **Key idea:** Vue supports two coding styles, and **Composition API with `<script setup>`** is the modern default.

> **Options API:** the classic Vue style that organizes a component into fixed object properties like `data`, `methods`, and `computed`.

> **Composition API:** the modern Vue style that imports functions like `ref` to group related logic together.

Both APIs run on the same Vue 3 engine and remain fully supported. Options API groups code by option type (`data` here, `methods` there). Composition API groups code by feature, works cleanly with TypeScript, and powers `<script setup>`.

```html
<!-- OptionsAPI.vue -->
<script>
export default {
  data() {
    return { count: 1 }
  },
  methods: {
    increment() { this.count++ }
  }
}
</script>
<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

```html
<!-- CompositionAPI.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(1)
function increment() {
  count.value++
}
</script>
<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

> **You might think:** Options API is deprecated in Vue 3 and about to be removed.
>
> **Actually:** Both APIs are first-class in Vue 3. This course teaches **Composition API with `<script setup>`** because the Vue docs recommend it for new apps.

## What you will build

This course takes you through three tracks centered on **Corner Café**:

- **Foundations:** set up your project, write templates, track state, handle forms, and build an interactive café cart.
- **Building real apps:** communicate across components, write reusable composables, add pages with Vue Router 5, and share state with Pinia 4.
- **Professional Vue:** understand how state tracking works under the hood, use built-in components and animations, type-check with `vue-tsc`, and test with Vitest 5.

## Common mistakes

- **Mixing Options API and Composition API rules.** Reading `this.count` inside `<script setup>` fails because `<script setup>` has no `this` component instance. Keep variables as plain `const` bindings.
- **Reaching for `document.querySelector` to change text.** Direct DOM edits clash with Vue's updates. Change the reactive variable and let the template reflect it.

## Recap

- Vue is a progressive framework for building user interfaces with declarative templates.
- You can use Vue from a plain HTML `<script>` tag or in a full bundled application.
- Both Options API and Composition API are supported; `<script setup>` is the recommended default for new projects.

**You now know what Vue is and why `<script setup>` is our default.** Next, lesson 1.2 creates your first Corner Café project and mounts it to the page.
