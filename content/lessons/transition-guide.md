---
slug: transition-guide
title: "Transition basics and CSS classes"
topic: transitions
kind: task
summary: "Animate single elements entering and leaving the DOM with Vue's <Transition> component, six CSS classes, and custom transition names."
goal: "Animate single-element enter and leave states using <Transition>, CSS class hooks, and named transitions."
requires: [suspense-guide]
aliases: [transition-basics, transition-classes, named-transitions]
api: ["<Transition>", "v-enter-active", "name=\"fade\""]
tags: [transitions, animations, css, built-ins]
related: [transition-modes-and-groups, teleport-guide]
---
## Why you need it

> **Key idea:** **`<Transition>`** automatically applies CSS enter and leave classes when a child element mounts or unmounts via `v-if`, `v-show`, or `<component :is>`.

When Corner Café toggles an order-confirmation banner or modal card with `v-if`, plain conditional rendering snaps the element in and out instantly. `<Transition>` pauses DOM removal until your CSS transition or animation finishes so elements fade or slide cleanly.

## How `<Transition>` applies its six CSS classes

> **Key idea:** Vue coordinates six CSS classes across **enter** (`-enter-from`, `-enter-active`, `-enter-to`) and **leave** (`-leave-from`, `-leave-active`, `-leave-to`).

```html
<!-- src/components/OrderToast.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const showToast = ref(false)
</script>

<template>
  <button type="button" @click="showToast = !showToast">Toggle toast</button>
  <Transition name="fade">
    <p v-if="showToast" class="toast">Order sent to the barista!</p>
  </Transition>
</template>
```

```css
/* src/components/OrderToast.vue (style scoped) */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}
```

When `name="fade"` is set, Vue replaces the default `v-` prefix (`v-enter-active`) with `fade-` (`fade-enter-active`). Leaving out `name` uses `v-*`.

| Phase | Starting frame | Active duration | Ending frame |
|---|---|---|---|
| **Enter** | `.fade-enter-from` | `.fade-enter-active` | `.fade-enter-to` |
| **Leave** | `.fade-leave-from` | `.fade-leave-active` | `.fade-leave-to` |

```flow
@steps
start: v-if turns true | adds -enter-from & -enter-active @primary
mid: Next animation frame | removes -enter-from, adds -enter-to @blue
end: CSS transition finishes | cleans up all classes @green
start -> mid: starts transition
= Browser transitions smoothly from opacity 0 to default opacity 1.
mid -> end: transitionend event
= Vue removes -enter-active and -enter-to when the duration completes.
```

> **You might think:** `<Transition>` animates any array of elements inside it automatically.
>
> **Actually:** `<Transition>` only supports **a single active element or component** at a time. To animate items added or removed inside a `v-for` list, use `<TransitionGroup>` (lesson 17.2).

## Try it

**Step 1.** Add `OrderToast.vue` with the `fade` CSS rules into `src/App.vue`.

**Step 2.** Click **Toggle toast** twice and confirm the banner smoothly slides in and fades out before Vue removes the `<p>` from the DOM.

## Common mistakes

- **Omitting `v-if`, `v-show`, or `<component :is>` inside `<Transition>`.** Static elements that never toggle never trigger enter or leave classes.
- **Putting multiple sibling elements inside `<Transition>` without `v-if`/`v-else`.** Only one element can render at a time inside `<Transition>`; use `<TransitionGroup>` for lists.
- **Forgetting `appear` when an element should animate on initial page load.** Add `<Transition name="fade" appear>` if initial mount should also animate.

## Recap

- `<Transition>` wraps one conditional element (`v-if`, `v-show`, `<component :is>`, or `<RouterView>`).
- Six lifecycle CSS classes control enter and leave transitions (`-from`, `-active`, `-to`).
- Adding `name="fade"` replaces `v-` with `fade-` so multiple transitions stay independent.
- Add `appear` when an element should animate on its very first mount.

**You now know how to animate single elements entering and leaving.** Next, lesson 17.2 coordinates swapping elements with `mode="out-in"` and animates `v-for` lists with `<TransitionGroup>`.
