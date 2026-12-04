---
slug: template-syntax
title: "Text interpolation and directives"
topic: templates-and-bindings
kind: task
summary: "Render dynamic values with mustache interpolation, run single JavaScript expressions, and apply built-in directives."
goal: "Display dynamic text in Vue templates with {{ }} and recognize how built-in directives control DOM behavior."
requires: [single-file-components]
aliases: [text-interpolation, directives-overview]
api: ["{{ expr }}", "v-html", "v-text"]
tags: [templates, interpolation, directives, expressions]
related: [single-file-components, attribute-binding-guide]
---
## Why you need it

> **Key idea:** Vue templates compile HTML markup into JavaScript render functions using **interpolation** and **directives**.

Corner Café needs a live header showing the café name, today's open status, and a formatted price tag. Writing static HTML forces you to edit the template by hand every time a price changes. Template syntax lets you plug JavaScript values directly into your markup.

> **Interpolation:** inserting a dynamic JavaScript value as plain text inside an HTML tag using double curly braces (`{{ }}`).

## Mustache text interpolation

> **Key idea:** Put any **single JavaScript expression** inside **`{{ }}`** to render its value as escaped text.

```html
<!-- src/components/CafeHeader.vue -->
<script setup lang="ts">
const cafeName = 'Corner Café'
const basePrice = 4.5
const isOpen = true
</script>

<template>
  <h1>{{ cafeName }}</h1>
  <p>House Latte: ${{ basePrice.toFixed(2) }}</p>
  <p>Status: {{ isOpen ? 'Open now' : 'Closed' }}</p>
</template>
```

Anything inside `{{ }}` must be an expression that produces a value. Statements like `const x = 1` or `if (isOpen)` do not work inside mustaches.

Vue always HTML-escapes interpolated text. If `cafeName` holds `<b>Corner</b>`, the browser displays those literal angle brackets rather than bold text. That built-in escaping protects your users from cross-site scripting (XSS).

## Directives

> **Key idea:** A **directive** is a special HTML attribute starting with **`v-`** that tells Vue how to update an element.

> **Directive:** a special `v-` prefixed attribute that applies reactive behavior to the rendered DOM element.

Unlike plain text interpolation, directives attach behavior to tags. Here are the core directives you will use across the course:

| Directive | Purpose | Shorthand |
|---|---|---|
| `v-bind` | Bind an HTML attribute or prop to an expression | `:` |
| `v-on` | Listen to DOM events like clicks | `@` |
| `v-if` | Render or remove an element conditionally | — |
| `v-for` | Repeat an element for each item in a list | — |
| `v-model` | Create a two-way binding on form inputs | — |

Some directives take an **argument** after a colon (`v-bind:id`), and some accept **modifiers** after a dot (`@submit.prevent`).

> **You might think:** Using `v-html` is the normal way to display formatted drink descriptions from users.
>
> **Actually:** `v-html` inserts raw HTML without escaping. Never pass user-submitted or untrusted strings to `v-html`, because attackers can inject executable `<script>` or event handlers.

## Try it

**Step 1.** Replace `src/App.vue` with this component and run `npm run dev`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
const drink = 'Cappuccino'
const price = 4.25
const taxRate = 0.08
</script>

<template>
  <section>
    <h2>{{ drink.toUpperCase() }}</h2>
    <p>Total with tax: ${{ (price * (1 + taxRate)).toFixed(2) }}</p>
  </section>
</template>
```

**Step 2.** Confirm the heading shows `CAPPUCCINO` and the price reads `Total with tax: $4.59`.

## Common mistakes

- **Writing statements inside `{{ }}`.** Writing `{{ if (ok) return 'Yes' }}` causes a template compile error. Use a ternary expression (`ok ? 'Yes' : 'No'`) instead.
- **Putting `{{ }}` inside HTML attributes.** Writing `<img alt="{{ drink }}">` does not evaluate the expression in Vue 3. Bind attributes dynamically with `:alt="drink"`, covered in the next lesson.
- **Using `v-html` on user input.** Always use `{{ }}` for plain text so Vue escapes unsafe HTML tags automatically.

## Recap

- Double curly braces (`{{ }}`) render single JavaScript expressions as escaped text.
- Vue escapes interpolated strings by default to prevent XSS vulnerabilities.
- Directives start with `v-` and attach reactive DOM behavior to elements.
- Reserve `v-html` strictly for trusted HTML you control.

**You now know how to render expressions and read Vue directives.** Next, lesson 2.2 binds dynamic values directly to HTML attributes.
