# Vue.js Course: Revamp Plan

Approved, 2026-12-04. Goal: rebuild the Vue.js course in the same **guided** format as the Python revamp (`python`)—an ordered path of tracks and chapters, noun-based chapter and lesson titles, complete topic lessons written in plain English, one cohesive running example (**Corner Café**), evenly balanced quizzes, and every code snippet, build, and test verified locally in an isolated **Vue 3.5 + Vite 8 + TypeScript + Vue Router 5 + Pinia 4 + Vitest 5** lab.

## Summary of Decisions
- **Scope:** 3 tracks, 20 chapters, 57 lessons (absorbing all 119 existing Vue bites with zero alias/legacy collisions: 1 primary `what-is-vue` + 118 aliases, plus 5 progressive Corner Café projects and 1 `Fix it` troubleshooting lesson).
- **Running example:** **Corner Café** (drinks, prices, DrinkCard, MenuBoard, interactive Cart, routed Storefront with Pinia, and tested production release).
- **Target stack:** **Vue 3.5** (`3.5.47` stable baseline, including Reactive Props Destructure, `useTemplateRef()`, `onWatcherCleanup()`, `useId()`, `<Teleport defer>`, and Vue 3.4 `defineModel()`), **Vue Router 5** (`5.6.1`), **Pinia 4** (`4.1.0`), **Vite 8** (`8.4.1`), `vue-tsc` (`3.3.14`), and **Vitest 5** (`5.1.2`) + `@vue/test-utils` (`2.6.0`). Mention Vue 3.6 RC Vapor Mode / Alien Signals only as brief forthcoming notes.
- **Worktree:** Sibling worktree `vue-revamp` on branch `revamp/topics` from `main` (`8636942`), keeping live `vue/` untouched until publish.

## Execution Steps
- **Step 1:** Worktree `vue-revamp`, `revamp/PLAN.md`, `revamp/DIAGNOSIS.md`, `revamp/OUTLINE.md`, `prompts/vue-authoring-prompt.md`, `course.json`, `content/topics.json`, `content/legacy.json`.
- **Step 2:** Isolated `vue-lab` verification project (Vue 3.5, Vite 8, `vue-tsc`, Vue Router 5, Pinia 4, Vitest 5, `@vue/test-utils`).
- **Step 3:** Track 1 (Chapters 1–7, 22 lessons incl. 3 Corner Café projects), committed per chapter, checked for Track 1 readability and zero glossary forward references.
- **Step 4:** Track 2 (Chapters 8–14, 17 lessons incl. 1 Corner Café Storefront project), committed per chapter.
- **Step 5:** Track 3 (Chapters 15–20, 18 lessons incl. 1 `Fix it` troubleshooting lesson and 1 tested release project), committed per chapter.
- **Step 6:** Finalize balanced `quiz/questions.json`, `content/glossary.json`, `README.md`; pass `validate --strict` + full self-audit + `course-shell` production build + `vue-lab` cleanup.
