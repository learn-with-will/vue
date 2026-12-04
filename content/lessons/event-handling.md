---
slug: event-handling
title: "Event handling and modifiers"
topic: events-and-forms
kind: task
summary: "Listen to DOM events with v-on (@), pass arguments alongside $event, and apply event and key modifiers."
goal: "Attach DOM event handlers with @event and control default behavior, propagation, and keyboard shortcuts using Vue modifiers."
requires: [project-menu-board]
aliases: [v-on-listening, event-modifiers, key-modifiers]
api: ["v-on", "@click", ".prevent / .stop"]
tags: [events, v-on, modifiers, keyboard]
related: [project-menu-board, form-v-model]
---
## Why you need it

> **Key idea:** Use **`v-on`** (shorthand **`@`**) to run expressions or functions on user actions, and use **modifiers** to skip repetitive `event.preventDefault()` boilerplate.

Corner Café's order bar needs clickable drink rows, a quick-search input that submits on `Enter`, and a form that never reloads the browser page. Writing `addEventListener` inside every screen creates cleanup chores. Vue binds listeners directly in the template and tears them down automatically when the element leaves.

## Listening with `@` and passing `$event`

> **Key idea:** Use **`@click="handler"`** for method references, or **`@click="select(item, $event)"`** when you need both custom data and the native DOM event.

```html
<!-- src/components/QuickAdd.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const lastNote = ref('None')

function addDrink(name: string, event: MouseEvent) {
  const label = event.shiftKey ? `${name} (Iced)` : name
  lastNote.value = label
}
</script>

<template>
  <button type="button" @click="addDrink('Latte', $event)">
    Add Latte (Shift for Iced)
  </button>
  <p>Last selected: {{ lastNote }}</p>
</template>
```

Vue checks whether your expression is a plain function name (`@click="save"`) or an inline call (`@click="addDrink('Latte', $event)"`). When passing a function name directly, Vue supplies the native `Event` as its first argument.

## Event and key modifiers

> **Key idea:** Chain **event modifiers** (`.prevent`, `.stop`, `.once`) and **key modifiers** (`.enter`, `.esc`, `.exact`) right onto `@event`.

> **Event modifier:** a dot-suffixed directive keyword like `.prevent` or `.stop` that changes how Vue handles the DOM event before calling your handler.

```html
<!-- src/components/SearchBar.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const query = ref('')
function runSearch() {
  console.log('Searching menu for:', query.value)
}
</script>

<template>
  <form @submit.prevent="runSearch">
    <input :value="query" @input="query = ($event.target as HTMLInputElement).value"
      @keydown.enter.exact="runSearch" @keydown.esc="query = ''" />
    <button type="submit" @click.stop>Search</button>
  </form>
</template>
```

Common modifiers you will reach for often:

| Modifier | Native equivalent | Common use |
|---|---|---|
| `.prevent` | `event.preventDefault()` | Stop `<form>` submit from reloading the page |
| `.stop` | `event.stopPropagation()` | Keep a nested button click from bubbling to its card |
| `.once` | `{ once: true }` | Run a welcome action at most one time |
| `.self` | `event.target === event.currentTarget` | Close a modal only when clicking its backdrop |
| `.enter` / `.esc` | `event.key === 'Enter'` / `'Escape'` | Submit or cancel inside text inputs |

## Try it

**Step 1.** Put this click-guard test in `src/App.vue` and start `npm run dev`:

```html
<!-- src/App.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const message = ref('Ready')
</script>

<template>
  <div @click="message = 'Card clicked'">
    <button type="button" @click.stop="message = 'Button only'">
      Tap button
    </button>
  </div>
  <p>{{ message }}</p>
</template>
```

**Step 2.** Click the button and confirm `message` stays `Button only` without bubbling to the outer `<div>`.

## Common mistakes

- **Forgetting `.prevent` on `<form @submit>`.** Without `.prevent`, submitting a form reloads the entire browser page and wipes your Vue state.
- **Confusing modifier order.** Modifiers apply left to right: `@click.prevent.self` only prevents default when clicking the element itself, while `@click.self.prevent` prevents all clicks on children too. Put `.self` before `.prevent` when needed.
- **Writing `@click="addDrink()"` when referencing a method with no args needed.** That still works, while `@click="addDrink"` automatically forwards the DOM event object.

## Recap

- Use `@event` (shorthand for `v-on:event`) to handle user interactions cleanly.
- Pass `$event` explicitly in inline calls alongside custom arguments.
- Chain `.prevent`, `.stop`, `.self`, `.once`, and key modifiers like `.enter` directly in templates.

**You now know how to handle DOM events and modifiers.** Next, lesson 5.2 simplifies form inputs using `v-model`.
