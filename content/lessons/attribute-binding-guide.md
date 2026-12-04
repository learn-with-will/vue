---
slug: attribute-binding-guide
title: "Attribute bindings"
topic: templates-and-bindings
kind: task
summary: "Bind dynamic values, same-name shorthands, boolean attributes, and multi-attribute objects with v-bind."
goal: "Bind HTML attributes dynamically using v-bind (:), Vue 3.4+ same-name shorthand, boolean rules, and object spreading."
requires: [template-syntax]
aliases: [attribute-bindings]
api: ["v-bind", ":attr", "v-bind=\"obj\""]
tags: [v-bind, attributes, shorthand, templates]
related: [template-syntax, class-and-style]
---
## Why you need it

> **Key idea:** Text interpolation only works between tags; use **`v-bind`** (or **`:`**) to pass dynamic data into HTML attributes.

Corner Café's menu items need dynamic image URLs, `alt` descriptions, and disabled buttons when a pastry sells out. Because `{{ }}` inside an attribute is treated as literal text, Vue uses the `v-bind` directive to wire expressions to attributes.

> **Attribute binding:** connecting a JavaScript expression to an HTML element's attribute with `v-bind:` or its `:` shorthand.

## The `:` shorthand and same-name binding

> **Key idea:** Write **`:attr="expr"`** for dynamic attributes, or just **`:attr`** in Vue 3.4+ when the variable shares the attribute name.

```html
<!-- src/components/DrinkPhoto.vue -->
<script setup lang="ts">
const id = 'espresso-card'
const src = '/images/espresso.jpg'
const drinkName = 'Double Espresso'
</script>

<template>
  <figure :id>
    <img :src :alt="drinkName" />
  </figure>
</template>
```

Notice `:id` and `:src` above. Because the script variables `id` and `src` match the attribute names, `:id` expands to `:id="id"` automatically (available since Vue 3.4).

## Boolean attributes and multi-attribute objects

> **Key idea:** Boolean attributes stay present for truthy values (including `""`) and disappear on **`false`**, **`null`**, or **`undefined`**.

For attributes like `disabled`, Vue omits the attribute completely when the bound value is `false`, `null`, or `undefined`. Any other truthy value—even an empty string `""`—keeps the attribute rendered.

```html
<!-- src/components/OrderButton.vue -->
<script setup lang="ts">
const isSoldOut = true
const buttonAttrs = {
  type: 'button' as const,
  'aria-label': 'Add Matcha Latte to order',
}
</script>

<template>
  <button v-bind="buttonAttrs" :disabled="isSoldOut">
    Order Matcha
  </button>
</template>
```

Passing an object directly to `v-bind="buttonAttrs"` (with no `:attr` argument) applies every key in that object as an attribute on `<button>`.

| Bound value | Resulting DOM attribute |
|---|---|
| `:disabled="true"` | `<button disabled="">` |
| `:disabled="false"` | `<button>` (omitted) |
| `:title="null"` | Attribute omitted |
| `:title="'Hot drink'"` | `<button title="Hot drink">` |

## Try it

**Step 1.** Render a Corner Café order button in `src/App.vue` using dynamic `disabled` and same-name `:id` shorthand:

```html
<!-- src/App.vue -->
<script setup lang="ts">
const id = 'order-latte'
const soldOut = false
const label = 'Order Oat Latte'
</script>

<template>
  <button :id :disabled="soldOut" :aria-label="label">
    {{ label }}
  </button>
</template>
```

**Step 2.** Change `soldOut` to `true` and inspect the `<button>` in browser DevTools to confirm the `disabled` attribute appears and disappears cleanly.

## Common mistakes

- **Using `{{ }}` inside attributes.** Writing `<a :href="{{ url }}">` or `<a href="{{ url }}">` fails. Always write `:href="url"` without braces.
- **Forgetting the colon on boolean bindings.** Writing `<button disabled="isSoldOut">` passes the non-empty string `"isSoldOut"`, which disables the button even when `isSoldOut` is `false`. Always write `:disabled="isSoldOut"`.
- **Trying to bind a single attribute with `v-bind="val"`.** Multi-attribute binding expects an object; single attributes require `:name="val"`.

## Recap

- Use `:attr="expr"` (shorthand for `v-bind:attr`) to set dynamic HTML attributes.
- In Vue 3.4+, `:id` is shorthand for `:id="id"` when variable and attribute share a name.
- Vue removes attributes whose bound value is `false`, `null`, or `undefined`.
- Use `v-bind="object"` without an argument to spread multiple attributes onto one element.

**You now know how to bind any HTML attribute dynamically.** Next, lesson 2.3 handles dynamic CSS classes and inline styles.
