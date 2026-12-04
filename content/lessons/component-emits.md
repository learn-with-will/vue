---
slug: component-emits
title: "Declaring and emitting custom events"
topic: emits-and-vmodel
kind: task
summary: "Declare typed component events with defineEmits(), emit payloads from templates or script setup, and validate event shapes."
goal: "Declare typed custom events with defineEmits() and handle child-to-parent notifications safely."
requires: [project-cafe-cart]
aliases: [define-emits, emitting-events]
api: ["defineEmits()", "$emit"]
tags: [events, emits, defineEmits, components]
related: [data-flow-and-attrs, define-model-guide]
---
## Why you need it

> **Key idea:** Props send data down to a child, and **`defineEmits()`** lets the child send structured events back up to its parent.

In chapter 7, `DrinkTile` relied on fallthrough `@click` listeners. That trick breaks down once a card has two separate buttons—one to **Add to cart** and one to **Save favorite**—or when an event needs to carry typed arguments like `(drinkId, quantity)`. Declaring explicit events with `defineEmits()` documents your component's API and prevents events from accidentally bubbling as native DOM clicks.

> **Custom event:** a named notification declared by a child component with `defineEmits()` and listened to by its parent via `@event-name`.

## Declaring and emitting typed events

> **Key idea:** **`defineEmits<{ ... }>()`** is a compile-time macro that checks event names and payload types across both `<script setup>` and parent templates.

```html
<!-- src/components/DrinkTile.vue -->
<script setup lang="ts">
const { id, name, price } = defineProps<{
  id: number
  name: string
  price: number
}>()

const emit = defineEmits<{
  add: [id: number, qty: number]
  favorite: [id: number]
}>()

function addDefault() {
  emit('add', id, 1)
}
</script>

<template>
  <article>
    <h3>{{ name }} — ${{ price.toFixed(2) }}</h3>
    <button type="button" @click="addDefault">Add to cart</button>
    <button type="button" @click="$emit('favorite', id)">Favorite</button>
  </article>
</template>
```

Notice two ways to emit:
- Inside `<script setup>`, call the `emit` constant returned by `defineEmits()`.
- Directly inside `<template>`, you can call the built-in `$emit('favorite', id)` helper without touching `<script setup>`.

```sequence
@steps
actor parent: App.vue | owns cart state @primary
actor child: DrinkTile.vue | declares emit @blue
parent -> child: Passes :id, :name, :price
= Props flow downward to render the card.
child -> parent: emit('add', id, 1)
= Clicking Add fires the custom event with typed arguments.
note parent: Updates cart array | recalculates total @green
= App.vue receives the payload via @add="handleAdd" and updates its own state.
```

## Listening in the parent and kebab-case matching

> **Key idea:** Parents listen with **`@event-name`**, and Vue automatically maps camelCase names (`addDrink`) to kebab-case (`@add-drink`).

```html
<!-- src/App.vue -->
<template>
  <DrinkTile
    :id="2"
    name="Oat Latte"
    :price="4.5"
    @add="(id, qty) => addToCart(id, qty)"
    @favorite="toggleFavorite"
  />
</template>
```

Unlike native DOM events, component events declared in `defineEmits()` do **not** bubble up through outer parent wrappers. Only the direct parent rendering `<DrinkTile>` receives `@add` and `@favorite`.

> **You might think:** Leaving an event out of `defineEmits()` still stops native DOM events from leaking through fallthrough attributes.
>
> **Actually:** Declaring `click` or custom events in `defineEmits()` removes them from `$attrs`, preventing double-firing when an inner button also handles clicks.

## Try it

**Step 1.** Create `src/components/SizeSelector.vue` with a typed `select` event:

```html
<!-- src/components/SizeSelector.vue -->
<script setup lang="ts">
const emit = defineEmits<{ select: [size: 'S' | 'M' | 'L'] }>()
</script>

<template>
  <div>
    <button type="button" @click="emit('select', 'S')">Small</button>
    <button type="button" @click="emit('select', 'M')">Medium</button>
    <button type="button" @click="emit('select', 'L')">Large</button>
  </div>
</template>
```

**Step 2.** Render `<SizeSelector @select="chosenSize = $event" />` in `src/App.vue` and confirm clicking each button updates `chosenSize`.

## Common mistakes

- **Calling `$emit` inside `<script setup>`.** `$emit` only exists in `<template>`; inside `<script setup>`, use `const emit = defineEmits<...>()` and call `emit(...)`.
- **Expecting component events to bubble like DOM `click`.** Custom component events only notify the direct parent component.
- **Using `.native` modifier from Vue 2.** Vue 3 removed `.native`; undeclared listeners automatically fall through unless declared in `defineEmits`.

## Recap

- `defineEmits<{ event: [arg: Type] }>()` declares typed custom events in `<script setup>`.
- Emit via `emit(...)` in script or `$emit(...)` in templates.
- Declared component events do not bubble and are excluded from fallthrough `$attrs`.
- Parents can listen with either `@camelCase` or `@kebab-case`.

**You now know how to send typed notifications up to a parent.** Next, lesson 8.2 streamlines two-way parent-child bindings using `defineModel()`.
