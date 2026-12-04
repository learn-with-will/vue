---
slug: slots-basics
title: "Default, fallback and named slots"
topic: slots-guide
kind: task
summary: "Pass flexible template markup into child components with default slots, fallback content, and named #slot outlets."
goal: "Build layout wrapper components with default, fallback, and named slots using <slot> and <template #name>."
requires: [define-model-guide]
aliases: [default-slot, slot-fallback, named-slots]
api: ["<slot>", "v-slot", "$slots"]
tags: [slots, named-slots, fallback, composition]
related: [scoped-slots-guide, component-props]
---
## Why you need it

> **Key idea:** **Slots** let a parent pass rich HTML markup and components into a child wrapper's layout, not just string or number props.

Corner Café uses card wrappers across its menu, order summary, and seasonal announcements. Passing complex markup—headings, badges, and interactive buttons—through string props breaks down quickly. A `<slot>` outlet inside a wrapper component marks where the parent's template content should appear.

> **Slot:** a `<slot>` placeholder inside a child component template where parent-provided markup is injected.

## Default slots and fallback content

> **Key idea:** Place **`<slot>`** inside a child layout, and put **fallback content** inside `<slot>...</slot>` for parents that pass nothing.

```html
<!-- src/components/CafeCard.vue -->
<template>
  <section class="card">
    <slot>
      <p>No menu item selected yet.</p>
    </slot>
  </section>
</template>
```

```html
<!-- src/App.vue -->
<template>
  <CafeCard>
    <h3>Morning Croissant</h3>
    <p>Freshly baked at 7 AM — $3.50</p>
  </CafeCard>
  <CafeCard />
</template>
```

The first `<CafeCard>` replaces `<slot>` with the croissant heading and description. The empty `<CafeCard />` displays the fallback paragraph instead.

Remember **render scope**: expressions inside `<CafeCard>...</CafeCard>` in `App.vue` read `App.vue`'s variables, **not** `CafeCard.vue`'s internal variables.

## Named slots with `#`

> **Key idea:** Give multiple outlets distinct names (`<slot name="header">`) and target them from the parent using **`<template #name>`**.

```html
<!-- src/components/PanelLayout.vue -->
<template>
  <article class="panel">
    <header v-if="$slots.header" class="panel-head">
      <slot name="header" />
    </header>
    <div class="panel-body">
      <slot />
    </div>
    <footer class="panel-foot">
      <slot name="footer">Corner Café</slot>
    </footer>
  </article>
</template>
```

```html
<!-- src/App.vue -->
<template>
  <PanelLayout>
    <template #header>
      <h2>Today's Specials</h2>
    </template>
    <p>Iced Matcha Oat Latte — $4.75</p>
    <template #footer>
      <button type="button">Order now</button>
    </template>
  </PanelLayout>
</template>
```

Any content not wrapped in a `<template #name>` goes into the unnamed `default` slot. Notice `v-if="$slots.header"` in `PanelLayout.vue`—checking `$slots` lets you skip rendering an empty `<header>` border when the parent provides no header slot.

## Try it

**Step 1.** Create `src/components/PanelLayout.vue` using the named slot code above.

**Step 2.** Render `<PanelLayout>` twice inside `src/App.vue`—once passing `#header` and `#footer`, and once passing only body text so the `<header>` is omitted and the footer shows `Corner Café`.

## Common mistakes

- **Putting `#header` directly on a `<div>` instead of `<template>`.** Named slot shorthand (`v-slot:header` or `#header`) must sit on `<template #header>` (or directly on a single component tag for a default slot).
- **Trying to read child variables inside parent slot markup.** Parent slot content compiles in parent scope; pass child data back up with scoped slots (lesson 9.2).
- **Leaving empty wrapper padding when a slot is unused.** Guard optional slot wrappers with `v-if="$slots.header"`.

## Recap

- `<slot>` acts as an insertion point for parent-provided template content.
- Content placed inside `<slot>Fallback</slot>` renders only when the parent omits that slot.
- Use `<slot name="header">` paired with `<template #header>` (`v-slot:header`) for multi-region layouts.
- Guard optional slot wrappers with `$slots.slotName`.

**You now know how to distribute parent markup into child slots.** Next, lesson 9.2 shows how a child can pass its own data back into a parent's slot template with scoped slots.
