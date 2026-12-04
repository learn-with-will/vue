---
slug: router-basics
title: "Router setup, links and views"
topic: routing
kind: task
summary: "Configure Vue Router 5 with createRouter, compare web and hash history modes, and render pages with RouterLink and RouterView."
goal: "Set up Vue Router 5 in a Vite app, choose between web and hash history modes, and navigate without full page reloads."
requires: [ref-utilities]
aliases: [router-setup, router-link-view, history-modes]
api: ["createRouter()", "<RouterLink>", "<RouterView>"]
tags: [vue-router, routing, history, spa]
related: [dynamic-and-nested-routes, guards-and-lazy-routes]
---
## Why you need it

> **Key idea:** **Vue Router 5** swaps page views inside your single-page app instantly without reloading the entire HTML document from the server.

Corner Café's site needs separate URLs for `/`, `/menu`, and `/cart` so customers can bookmark pages and click the browser Back button. Plain `<a href="/menu">` links force a full page reload that destroys in-memory cart state. Vue Router maps URL paths directly to Vue components inside one `<RouterView />` outlet.

> **Router:** a client-side navigation library (`vue-router`) that synchronizes browser URLs with rendered Vue view components.

## Installing and configuring Vue Router 5

> **Key idea:** Create a router with **`createRouter()`**, install it with **`app.use(router)`** before `.mount()`, and render pages with **`<RouterLink>`** and **`<RouterView>`**.

Install `vue-router` (`npm install vue-router`, v5.6+):

```typescript
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import MenuView from '../views/MenuView.vue'

export const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    { path: '/menu', name: 'menu', component: MenuView },
  ],
})
```

```typescript
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'
import { router } from './router'

createApp(App).use(router).mount('#app')
```

Note that Vue Router 5 also includes built-in typed file-based routing via `vue-router/vite` (merging the former `unplugin-vue-router` plugin), while keeping explicit `createRouter({ routes })` configuration 100% compatible.

```html
<!-- src/App.vue -->
<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink :to="{ name: 'menu' }">Menu</RouterLink>
  </nav>
  <main>
    <RouterView />
  </main>
</template>
```

`<RouterLink>` prevents browser reloads, updates the URL cleanly, and automatically adds `.router-link-active` CSS classes for styling active navigation tabs.

## Choosing a history mode

> **Key idea:** Use **`createWebHistory()`** for clean URLs like `/menu` (with server fallback), or **`createWebHashHistory()`** when you cannot configure the web server.

| History mode | Example URL | Server requirement |
|---|---|---|
| `createWebHistory()` | `https://cafe.com/menu` | Requires server fallback serving `index.html` for unknown paths |
| `createWebHashHistory()` | `https://cafe.com/#/menu` | Works on any static file host with zero server rules |
| `createMemoryHistory()` | *(no URL bar)* | Used in SSR and Vitest unit tests |

> **You might think:** Using `createWebHistory()` works on every static host even if a user refreshes `/menu` directly.
>
> **Actually:** When someone refreshes `/menu`, the browser asks the server for `/menu`. Unless the host redirects unknown paths back to `index.html`, the server returns HTTP 404.

## Try it

**Step 1.** Add `src/router/index.ts` and register `app.use(router)` in `src/main.ts`.

**Step 2.** Add `<RouterLink to="/">` and `<RouterLink to="/menu">` above `<RouterView />` in `src/App.vue`, then verify switching routes updates the URL and page content with zero browser reload.

## Common mistakes

- **Using `<a href="/menu">` for internal Vue routes.** Native `<a>` tags reload the browser and wipe reactive state; use `<RouterLink to="/menu">`.
- **Forgetting `app.use(router)` before `app.mount('#app')`.** `<RouterView>` and `<RouterLink>` stay undefined if the router plugin is registered too late or omitted.
- **Deploying `createWebHistory()` without a fallback rule.** Configure your static host (or use `createWebHashHistory()`) so deep links like `/menu` serve `index.html`.

## Recap

- `createRouter()` maps URL paths to Vue view components.
- Register the router in `src/main.ts` with `app.use(router)` before `.mount('#app')`.
- Navigate with `<RouterLink>` and render the matched route component inside `<RouterView />`.
- Pick `createWebHistory()` for clean URLs (with SPA fallback) or `createWebHashHistory()` for zero-config static hosts.

**You now know how to wire basic multi-page navigation.** Next, lesson 13.2 handles dynamic route parameters, nested layouts, and programmatic navigation.
