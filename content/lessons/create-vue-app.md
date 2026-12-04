---
slug: create-vue-app
title: "Creating a Vue app with Vite"
topic: getting-started
kind: task
summary: "Scaffold a Vue 3 TypeScript project with Vite, inspect the entry files, and mount an application instance."
goal: "Create a Vue 3 project with Vite and explain how createApp mounts the root component into index.html."
requires: [what-is-vue]
aliases: [create-app-and-mount]
api: ["createApp()", "app.mount()"]
tags: [vite, create-vue, setup, mount]
related: [what-is-vue, single-file-components]
---
## Why you need it

> **Key idea:** Official Vue projects use **Vite** to compile `.vue` files and give you instant hot updates while you edit.

A CDN `<script>` tag works well for one small widget. Once you build a multi-file app for Corner Café, you want fast TypeScript checking, isolated component styles, and separate files per component. **Vite** handles that compilation in milliseconds.

> **Vite:** a fast frontend build tool and development server created by Evan You that serves native ES modules in development.

## Scaffolding a new project

> **Key idea:** Run **`npm create vue@latest`** to generate a clean Vue 3 project with TypeScript and optional tools.

Open a terminal and run the official Vue project generator:

```bash
npm create vue@latest corner-cafe
cd corner-cafe
npm install
npm run dev
```

The interactive prompt lets you opt in to TypeScript, Vue Router, Pinia, and Vitest. Running `npm run dev` starts a local server (usually at `http://localhost:5173`) that updates your browser the moment you save a file.

| Generated file | Role in your project |
|---|---|
| `index.html` | Single HTML shell containing `<div id="app"></div>` |
| `src/main.ts` | Entry script that creates and mounts the Vue app |
| `src/App.vue` | Root component rendered inside `#app` |
| `vite.config.ts` | Vite configuration with `@vitejs/plugin-vue` |

## Mounting the application

> **Key idea:** **`createApp(App)`** builds an application instance, and **`.mount('#app')`** attaches it to the page.

Every Vue app starts by passing a root component to `createApp` and mounting it onto an HTML container element.

```html
<!-- index.html -->
<!doctype html>
<html lang="en">
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

```typescript
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
app.mount('#app')
```

> **Application instance:** the root object returned by `createApp()` where you register app-wide plugins and mount the root component.

> **Root component:** the top-level component (`App.vue`) that serves as the parent for the rest of your UI tree.

Always configure plugins or global settings on `app` **before** calling `.mount('#app')`. Once `.mount()` runs, Vue compiles `App.vue` and replaces the contents of `<div id="app"></div>`.

## Try it

**Step 1.** Create the project in your terminal:

```bash
npm create vue@latest corner-cafe
```

Choose **TypeScript** when prompted, then run `npm install` and `npm run dev`.

**Step 2.** Replace `src/App.vue` with a Corner Café welcome banner and save:

```html
<!-- src/App.vue -->
<script setup lang="ts">
const cafeName = 'Corner Café'
</script>

<template>
  <h1>Welcome to {{ cafeName }}</h1>
</template>
```

**Step 3.** Open the local URL shown in your terminal and confirm the heading appears right away without refreshing the tab.

## Common mistakes

- **Mounting to a missing selector.** Calling `app.mount('#root')` when `index.html` has `<div id="app"></div>` logs a Vue warning and renders nothing. Check that both strings match.
- **Calling `app.use(...)` after `app.mount()`.** Plugins registered after `.mount()` are ignored during the first render. Always call `.mount()` last in `src/main.ts`.
- **Running `npm run dev` outside the project folder.** Check your working directory with `cd corner-cafe` before running npm scripts.

## Recap

- `npm create vue@latest` scaffolds a Vue 3 project powered by Vite.
- `index.html` provides `<div id="app"></div>` and loads `/src/main.ts`.
- `createApp(App).mount('#app')` creates the application instance and renders `App.vue` into the DOM.
- Register app-wide configuration before calling `.mount()`.

**You now have a running Vue 3 + Vite app.** Next, lesson 1.3 breaks down the three blocks inside a `.vue` component file.
