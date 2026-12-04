---
slug: data-flow-and-attrs
title: "One-way data flow and fallthrough attributes"
topic: components-and-props
kind: concept
summary: "Understand read-only one-way prop flow from parent to child and control fallthrough attributes with inheritAttrs and $attrs."
goal: "Explain why props stay read-only in children and route fallthrough attributes cleanly using defineOptions and $attrs."
requires: [component-props]
aliases: [one-way-data-flow]
api: ["$attrs", "useAttrs()", "defineOptions({ inheritAttrs: false })"]
tags: [props, data-flow, attrs, fallthrough]
related: [component-props, component-emits]
---
## Why you need it

> **Key idea:** Props enforce **one-way data flow** from parent to child, while undeclared attributes automatically become **fallthrough attributes**.

When a child component tries to overwrite a parent's prop directly (`price = 0`), debugging becomes a nightmare because any child could silently corrupt shared state. At the same time, parents often pass extra attributes like `class="featured"` or `@click="addToCart"` onto a custom `<DrinkTile>` without forcing the child to declare every HTML attribute as a prop.

> **One-way data flow:** a rule where parent prop updates flow down to children, while children never mutate props directly.

> **Fallthrough attribute:** an attribute or event listener (such as `class`, `style`, `id`, or `@click`) passed to a component without being declared in `defineProps` or `defineEmits`.

## One-way data flow

> **Key idea:** Treat props as **read-only inputs**; derive local copies or `computed()` values when a child needs to transform or edit them.

```flow
@steps
parent: Parent state | price = 4.50 @primary
prop: Downward prop | :price="price" @blue
child: Child component | displays price @green
parent -> prop: passes value
= Changing price in the parent flows downward and updates the child.
prop -> child: read-only input
= Mutating a prop inside the child is blocked; ask the parent to change it instead.
```

If a child only needs an initial value or derived label, store a local ref initialized from the prop (`const localQty = ref(initialQty)`) or use `computed()`. Never mutate an object or array prop's nested properties inside a child either, because that mutates the parent's object behind its back.

## Controlling fallthrough attributes with `$attrs`

> **Key idea:** By default, a single-root child inherits fallthrough attributes on its **outermost element**; disable that with **`defineOptions({ inheritAttrs: false })`** and bind **`v-bind="$attrs"`** where you want them.

Suppose `<DrinkTile>` wraps an `<article>` containing a `<button>`. If the parent writes `<DrinkTile @click="add(d)" />`, Vue puts `@click` on the outer `<article>` by default. To attach `@click` (and `class` or `disabled`) directly to the inner `<button>` instead:

```html
<!-- src/components/DrinkTile.vue -->
<script setup lang="ts">
defineOptions({ inheritAttrs: false })

const { name, price } = defineProps<{ name: string; price: number }>()
</script>

<template>
  <article class="tile">
    <h3>{{ name }} — ${{ price.toFixed(2) }}</h3>
    <button type="button" v-bind="$attrs">Add to cart</button>
  </article>
</template>
```

If you need to inspect fallthrough attributes in `<script setup>`, call `const attrs = useAttrs()` imported from `'vue'`. Note that unlike props, `attrs` is **not reactive**; use a prop or `onUpdated()` if you need to react to changes.

> **You might think:** A multi-root component (two sibling tags inside `<template>`) picks the first root element for fallthrough attributes automatically.
>
> **Actually:** Multi-root components have **no automatic fallthrough**. Vue logs a runtime warning unless you explicitly place `v-bind="$attrs"` on one of the root elements.

## Common mistakes

- **Mutating a prop or an object inside a prop from a child.** Changing `props.item.qty++` mutates the parent's state directly and causes hard-to-trace bugs. Keep updates in the parent (or emit an event, covered next chapter).
- **Forgetting `defineOptions({ inheritAttrs: false })` when moving `$attrs`.** Without `inheritAttrs: false`, both the outer `<article>` *and* the inner `<button>` receive `v-bind="$attrs"` (`@click` fires twice!).
- **Adding `v-bind="$attrs"` on nobody in a multi-root template.** Always bind `v-bind="$attrs"` on the intended root tag when a template has sibling root elements.

## Recap

- Data flows one way from parent to child; treat props as read-only.
- Undeclared attributes (`class`, `style`, `id`, `@click`) fall through to a single root element by default.
- Use `defineOptions({ inheritAttrs: false })` with `v-bind="$attrs"` to forward attributes to a specific inner element.
- Multi-root templates require an explicit `v-bind="$attrs"` target.

**You now know how props and fallthrough attributes work.** Next, lesson 7.4 finishes Track 1 by building the Corner Café Interactive Cart project.
