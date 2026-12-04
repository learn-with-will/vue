---
slug: guards-and-lazy-routes
title: "Navigation guards and route code splitting"
topic: routing
kind: task
summary: "Control route access with router.beforeEach guards and route meta fields, and lazy-load views with dynamic import()."
goal: "Protect routes with navigation guards and shrink initial JavaScript bundles using route-level dynamic import()."
requires: [dynamic-and-nested-routes]
aliases: [navigation-guards, route-level-code-splitting]
api: ["router.beforeEach()", "route.meta", "() => import(...)"]
tags: [vue-router, guards, lazy-loading, code-splitting]
related: [dynamic-and-nested-routes, keep-alive-and-async]
---
## Why you need it

> **Key idea:** **Navigation guards** stop unauthenticated users from opening protected views, while **lazy routes** avoid downloading admin or checkout code on the home page.

Corner Café's kitchen dashboard (`/kitchen`) and checkout page (`/checkout`) should redirect guests to `/login` when not signed in. At the same time, first-time visitors browsing the home menu should not download heavy kitchen analytics JavaScript up front. Combining `router.beforeEach` with `() => import(...)` handles both security UX and bundle size cleanly.

> **Navigation guard:** a hook registered on Vue Router (`beforeEach`, `beforeEnter`, `onBeforeRouteLeave`) that intercepts a navigation to allow, cancel, or redirect it.

## Protecting routes with `beforeEach` and `meta`

> **Key idea:** Mark protected routes with **`meta: { requiresAuth: true }`** and return a redirect location object from **`router.beforeEach()`**.

```typescript
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: () => import('../views/HomeView.vue') },
    { path: '/login', name: 'login', component: () => import('../views/LoginView.vue') },
    {
      path: '/checkout',
      name: 'checkout',
      meta: { requiresAuth: true },
      component: () => import('../views/CheckoutView.vue'),
    },
  ],
})
```

```typescript
// src/router/guards.ts (or below router definition)
let isSignedIn = false

router.beforeEach((to) => {
  if (to.meta.requiresAuth && !isSignedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

In modern Vue Router (v4 and v5), return `false` to cancel navigation, return a route location (`{ name: 'login' }`) to redirect, or return nothing (`undefined` / `true`) to allow navigation—no `next()` callback needed!

Inside a component itself, call `onBeforeRouteLeave()` to ask before discarding unsaved form edits:

```typescript
import { onBeforeRouteLeave } from 'vue-router'

onBeforeRouteLeave(() => {
  return window.confirm('Leave with an unsubmitted order?')
})
```

## Route-level code splitting with dynamic `import()`

> **Key idea:** Replacing a static `import` with **`component: () => import('../views/CheckoutView.vue')`** tells Vite to split that view into its own lazy JavaScript chunk.

```flow
@steps
visit: Visitor opens / | loads small main chunk @primary
nav: Clicks Checkout | triggers dynamic import() @blue
chunk: Vite loads CheckoutView.js | mounts page @green
visit -> nav: clicks link
= CheckoutView JavaScript is never downloaded until someone visits /checkout.
nav -> chunk: fetches chunk
= Vue Router waits for the lazy chunk and renders CheckoutView seamlessly.
```

> **You might think:** Using `defineAsyncComponent()` around a route component is required for Vue Router lazy loading.
>
> **Actually:** Vue Router supports `() => import('./MyView.vue')` **natively** on the `component` option—do not wrap route components in `defineAsyncComponent`.

## Try it

**Step 1.** Convert your `/menu` or `/checkout` route in `src/router/index.ts` to `() => import(...)` and attach `meta: { requiresAuth: true }` to `/checkout`.

**Step 2.** Add a `router.beforeEach` guard that redirects to `{ name: 'login' }` when `isSignedIn` is `false`, and confirm visiting `/checkout` redirects cleanly.

## Common mistakes

- **Creating an infinite redirect loop in `beforeEach`.** If you forget `&& to.name !== 'login'` when redirecting all routes to `/login`, the guard redirects `/login` to `/login` forever. Using `to.meta.requiresAuth` avoids that trap cleanly.
- **Wrapping route components in `defineAsyncComponent()`.** Use a plain arrow function `() => import(...)` directly in `routes`.
- **Using synchronous `beforeEach` for client-side security only.** Route guards improve UI flow; always enforce real authentication and authorization on your backend API too.

## Recap

- Attach custom flags like `meta: { requiresAuth: true }` to routes and check them in `router.beforeEach`.
- Return a route location object to redirect or `false` to cancel—no `next()` callback needed.
- Use `onBeforeRouteLeave()` inside components to warn before leaving unsaved forms.
- Use `component: () => import(...)` natively in route definitions for automatic Vite code splitting.

**You now know how to protect and code-split routes in Vue Router 5.** Next, chapter 14 shares global application state cleanly across pages using Pinia 4.
