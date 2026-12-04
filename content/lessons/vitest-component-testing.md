---
slug: vitest-component-testing
title: "Component testing with Vitest and Vue Test Utils"
topic: testing-and-production
kind: task
summary: "Configure Vitest 5 with happy-dom or jsdom, mount SFCs with Vue Test Utils, pass props, trigger clicks, and assert emitted events."
goal: "Write fast component tests using Vitest and Vue Test Utils mount(), find(), trigger(), and emitted()."
requires: [generic-components-and-vue-tsc]
aliases: [vitest-setup, vue-test-utils-mount, testing-props-and-events]
api: ["mount()", "wrapper.trigger()", "wrapper.emitted()"]
tags: [testing, vitest, vue-test-utils, components]
related: [testing-stores-and-router, project-cafe-release]
---
## Why you need it

> **Key idea:** **Vitest** and **Vue Test Utils** mount your `.vue` components in milliseconds and verify rendered text, DOM clicks, and emitted events automatically.

Clicking through Corner Café's menu and cart in a browser after every refactor wastes time and still misses edge cases like disabled buttons at quantity `1`. Automated component tests run in under a second inside Node (via `happy-dom` or `jsdom`), catching regressions before code ever ships.

> **Test wrapper:** the `VueWrapper` object returned by Vue Test Utils `mount()` that lets tests query DOM nodes, trigger events, and inspect emitted payloads.

## Configuring Vitest 5 and mounting components

> **Key idea:** Configure **`environment: 'happy-dom'`** (or `'jsdom'`) in `vite.config.ts`, then call **`mount(Component, { props })`** in `.spec.ts` files.

```typescript
// vite.config.ts
import { defineConfig } from 'vitest/config'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    environment: 'happy-dom',
  },
})
```

```typescript
// tests/EmitsDrink.spec.ts
import { describe, expect, it } from 'vitest'
import { mount } from '@vue/test-utils'
import EmitsDrink from '../src/components/EmitsDrink.vue'

describe('EmitsDrink', () => {
  it('displays formatted price and emits add on click', async () => {
    const wrapper = mount(EmitsDrink, {
      props: { name: 'Oat Latte', price: 4.5 },
    })
    expect(wrapper.text()).toContain('Oat Latte ($4.50)')

    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('add')).toEqual([['Oat Latte', 1]])
  })
})
```

Notice the **`await`** before `wrapper.find('button').trigger('click')`. Because Vue updates the DOM asynchronously after an event, `await trigger('click')` waits for Vue's `nextTick` automatically so your assertions read the fresh DOM!

## `mount()` vs `shallowMount()` and form input testing

> **Key idea:** Prefer **`mount()`** for realistic tests; use `setValue()` on inputs and `wrapper.emitted()` to check emitted arguments.

| Helper | What it does | Example |
|---|---|---|
| `mount(Comp, opts)` | Mounts component and its real child components | `mount(DrinkCard, { props: { price: 3 } })` |
| `shallowMount(Comp)` | Stubs child components automatically | Useful when isolating one huge parent view |
| `input.setValue(val)` | Updates an input/select and fires DOM events | `await wrapper.find('input').setValue('Maya')` |
| `wrapper.emitted('add')` | Returns array of argument arrays per emit call | `expect(wrapper.emitted('add')).toEqual([['Latte', 1]])` |

> **You might think:** Leaving out `await` on `trigger('click')` or `setValue('Maya')` works fine in synchronous tests.
>
> **Actually:** Without `await`, your `expect(wrapper.text())` runs **before** Vue flushes DOM updates, causing flaky or failing assertions. Always `await` `trigger()` and `setValue()`.

## Try it

**Step 1.** Add `tests/DrinkCard.spec.ts` mounting a component with `{ props: { name: 'Espresso', price: 3 } }` and clicking its button.

**Step 2.** Run `npx vitest run` and confirm all assertions pass in under a second.

## Common mistakes

- **Forgetting `environment: 'happy-dom'` (or `'jsdom'`) in `vite.config.ts`.** Running `mount()` without a DOM environment fails immediately with `document is not defined`.
- **Forgetting `await` on `trigger()` or `setValue()`.** Vue's DOM update queue is asynchronous; always `await` user interaction helpers.
- **Stubbing everything with `shallowMount()` unnecessarily.** Real `mount()` tests catch prop/emit mismatches between parent and child components.

## Recap

- Configure `test: { environment: 'happy-dom' }` (or `'jsdom'`) in `vite.config.ts` with `@vitejs/plugin-vue`.
- Use `mount(Component, { props })` to render SFCs and query DOM output with `wrapper.find()` and `wrapper.text()`.
- Always `await` `trigger()` and `setValue()` so Vue flushes DOM updates before assertions run.
- Assert custom component events with `wrapper.emitted('eventName')`.

**You now know how to test individual SFCs with Vitest.** Next, lesson 20.2 tests components connected to Pinia stores and Vue Router 5.
