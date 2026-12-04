# Vue Learn

The content of the Vue course at <https://learn-with-will.github.io/vue/>: **57 guided lessons**
across **3 tracks** and **20 chapters**, plus a balanced bank of quiz questions and a glossary.
Every code snippet, type check, and test is verified on **Vue 3.5**, **Vue Router 5**, **Pinia 4**,
**Vite 8**, `vue-tsc`, and **Vitest 5**.

## Course path

- **Track 1 — Foundations** (Chapters 1–7, 22 lessons): Vite setup & SFCs, templates & bindings, `ref`/`reactive`/`computed`, `v-if`/`v-show`/`v-for`, events & `v-model`, lifecycle hooks & `watch`/`watchEffect`/`onWatcherCleanup`, typed props with Vue 3.5 destructuring & `$attrs`, plus 3 Corner Café projects.
- **Track 2 — Building real apps** (Chapters 8–14, 17 lessons): Typed emits & `defineModel`, named & scoped slots, `provide`/`inject` with `InjectionKey`, `useTemplateRef`/`useId`/`defineExpose`/`nextTick`, composables & `toValue`/`toRefs`, Vue Router 5 guards & lazy routes, and Pinia 4 stores & `storeToRefs`, plus the Corner Café Storefront capstone.
- **Track 3 — Professional Vue** (Chapters 15–20, 18 lessons): Proxy reactivity internals, `shallowRef`/`toRaw`/`markRaw`/`customRef`, `<Teleport defer>`/`<KeepAlive>`/`<Suspense>`, `<Transition>` & `<TransitionGroup>`, custom directives/plugins/`v-once`/`v-memo`, TypeScript SFCs & generic components with `vue-tsc`, Vitest 5 component/store/router testing, reactivity troubleshooting, Vite 8 production builds, and the Corner Café Tested Release capstone.

This repository holds **content only**. The site itself (lesson reader, quizzes, progress,
optional sign-in) is the shared [course shell](https://github.com/learn-with-will/course-shell).

```text
course.json              name, brand colours, tracks, kinds, home copy, code languages
content/topics.json      the 20 chapters in learning order
content/lessons/*.md     one guided lesson per file (57 lessons)
content/glossary.json    plain-English definitions mapped to first-use lessons
content/legacy.json      old URL redirects → guided lessons
quiz/questions.json      balanced question bank (all 5 question types)
revamp/                  diagnosis, outline, and revamp plan
prompts/                 guided authoring contract & Vue 3.5+ checklist
```

## Working on the course

Clone `course-shell` next to this folder, then run its commands (Node 22.18+ required):

```bash
git clone --depth 1 https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../vue                    # live preview at http://localhost:4200
npm run validate -- ../vue --strict      # the release gate run by CI
```

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which calls `course-shell`'s reusable
workflow to validate in strict mode, build, and deploy to GitHub Pages.
