# Vue.js Course Outline (Guided, Noun-Based Topics)

Approved outline, 2026-12-04. Target: **Vue 3.5** (`<script setup lang="ts">`), **Vue Router 5**, **Pinia 4**, **Vite 8**, **Vitest 5**. Running example: **Corner Café**.

**Totals:** 3 tracks, 20 chapters, 57 lessons (38 `task`, 13 `concept`, 5 `build`, 1 `troubleshoot`). Absorbs all 119 old bite slugs (1 kept primary: `what-is-vue`; 118 aliases) and remaps all 24 legacy entries.

## Track 1: Foundations (`foundations`, beginner)

### 1. Vue and your setup (`getting-started`)
_What Vue is, how Vite scaffolds a Vue 3 project, and how single-file components work._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 1.1 | What Vue is | `what-is-vue` | concept | `what-is-vue`, `progressive-framework`, `options-vs-composition-api` |
| 1.2 | Creating a Vue app with Vite | `create-vue-app` | task | `create-app-and-mount` |
| 1.3 | Single-file components | `single-file-components` | concept | `anatomy-of-an-sfc`, `scoped-styles` |

### 2. Template syntax and bindings (`templates-and-bindings`)
_Render data with text interpolation, directives, dynamic attributes, classes, and styles._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 2.1 | Text interpolation and directives | `template-syntax` | task | `text-interpolation`, `directives-overview` |
| 2.2 | Attribute bindings | `attribute-binding-guide` | task | `attribute-bindings` |
| 2.3 | Class and style bindings | `class-and-style` | task | `class-binding-object`, `class-binding-array`, `style-binding-object`, `style-binding-array` |

### 3. Reactivity and computed state (`reactivity-basics`)
_Store reactive state with ref and reactive, derive cached values with computed, and build a drink card._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 3.1 | Reactive state with ref | `ref-state` | concept | `ref-primitive`, `template-auto-unwrapping` |
| 3.2 | Reactive objects and ref vs reactive | `reactive-state` | concept | `reactive-objects`, `ref-vs-reactive` |
| 3.3 | Computed properties | `computed-guide` | task | `computed-basics`, `computed-caching`, `writable-computed` |
| 3.4 | Project: the café drink card | `project-drink-card` | build | *(new)* |

### 4. Conditional and list rendering (`rendering-lists`)
_Show or hide elements with v-if and v-show, render keyed lists with v-for, and build a menu board._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 4.1 | Conditional rendering with v-if and v-show | `conditional-rendering` | task | `v-if-conditional`, `v-show-toggling`, `v-if-vs-v-show` |
| 4.2 | List rendering and keys with v-for | `list-rendering` | task | `v-for-lists`, `v-for-key`, `avoid-v-if-with-v-for` |
| 4.3 | Project: the café menu board | `project-menu-board` | build | *(new)* |

### 5. Events and form inputs (`events-and-forms`)
_Handle DOM events with modifiers and bind form controls cleanly with v-model._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 5.1 | Event handling and modifiers | `event-handling` | task | `v-on-listening`, `event-modifiers`, `key-modifiers` |
| 5.2 | Form bindings with v-model | `form-v-model` | task | `v-model-basics`, `v-model-inputs`, `v-model-modifiers` |

### 6. Lifecycle hooks and watchers (`lifecycle-and-watchers`)
_Run setup and cleanup across component lifecycle phases and react to state changes with watchers._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 6.1 | Component lifecycle hooks | `component-lifecycle` | concept | `lifecycle-hooks`, `on-mounted`, `on-unmounted` |
| 6.2 | Watching reactive state with watch | `watchers-watch` | task | `watch-source`, `watch-options` |
| 6.3 | watchEffect, flush timing and cleanup | `watchers-effect-and-timing` | task | `watch-effect`, `watch-flush-timing` |

### 7. Components and props (`components-and-props`)
_Split UIs into components, pass typed reactive props, handle fallthrough attributes, and build an interactive cart._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 7.1 | Defining and importing components | `component-basics` | task | `defining-components`, `importing-components`, `component-naming` |
| 7.2 | Props and reactive destructuring | `component-props` | task | `define-props`, `passing-props`, `prop-validation`, `typing-props` |
| 7.3 | One-way data flow and fallthrough attributes | `data-flow-and-attrs` | concept | `one-way-data-flow` |
| 7.4 | Project: Corner Café interactive cart | `project-cafe-cart` | build | *(new)* |

## Track 2: Building real apps (`real-apps`, intermediate)

### 8. Component events and v-model (`emits-and-vmodel`)
_Send data back to parent components with typed emits and two-way defineModel bindings._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 8.1 | Declaring and emitting custom events | `component-emits` | task | `define-emits`, `emitting-events` |
| 8.2 | Component v-model and defineModel | `define-model-guide` | task | `component-v-model`, `define-model`, `multiple-v-models` |

### 9. Slots and content distribution (`slots-guide`)
_Build flexible wrapper components using default, fallback, named, and scoped slots._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 9.1 | Default, fallback and named slots | `slots-basics` | task | `default-slot`, `slot-fallback`, `named-slots` |
| 9.2 | Scoped slots | `scoped-slots-guide` | task | `scoped-slots` |

### 10. Provide and inject (`dependency-injection`)
_Share configuration and reactive state down deep component trees with typed injection keys._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 10.1 | Provide and inject fundamentals | `provide-inject-basics` | concept | `prop-drilling-problem`, `provide-and-inject`, `app-provide` |
| 10.2 | Reactive injection and typed keys | `typed-provide-inject` | task | `reactive-provide`, `injection-keys` |

### 11. Template refs and DOM timing (`template-refs`)
_Access DOM elements with useTemplateRef, expose child APIs with defineExpose, and wait for DOM updates with nextTick._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 11.1 | DOM and list template refs | `dom-template-refs` | task | `template-refs-dom`, `v-for-template-refs` |
| 11.2 | Component refs, defineExpose and nextTick | `component-refs-and-next-tick` | task | `component-refs`, `next-tick` |

### 12. Composables (`composables-guide`)
_Extract reusable stateful logic into clean Composition API functions and ref utility helpers._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 12.1 | Writing your first composable | `composables-basics` | concept | `what-is-a-composable`, `mouse-tracker-composable`, `composable-conventions` |
| 12.2 | Reactive arguments and data-fetching composables | `async-composables` | task | `composable-arguments`, `fetch-composable` |
| 12.3 | Ref utility helpers | `ref-utilities` | task | `to-ref-and-to-refs`, `unref-and-is-ref` |

### 13. Routing with Vue Router (`routing`)
_Navigate between views with Vue Router 5, dynamic params, nested routes, guards, and lazy loading._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 13.1 | Router setup, links and views | `router-basics` | task | `router-setup`, `router-link-view`, `history-modes` |
| 13.2 | Dynamic, nested and programmatic routes | `dynamic-and-nested-routes` | task | `dynamic-routes`, `nested-routes`, `programmatic-navigation` |
| 13.3 | Navigation guards and route code splitting | `guards-and-lazy-routes` | task | `navigation-guards`, `route-level-code-splitting` |

### 14. State management with Pinia (`pinia-state`)
_Manage shared application state with Pinia 4 stores, getters, actions, and storeToRefs._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 14.1 | Pinia setup and defining stores | `pinia-basics` | concept | `pinia-setup`, `define-store`, `pinia-vs-vuex` |
| 14.2 | State, getters, actions and storeToRefs | `pinia-stores-in-practice` | task | `store-state`, `store-getters`, `store-actions`, `store-to-refs` |
| 14.3 | Project: Corner Café storefront | `project-cafe-storefront` | build | *(new)* |

## Track 3: Professional Vue (`professional`, advanced)

### 15. Reactivity internals and performance (`reactivity-internals`)
_Understand Proxy tracking, shallow reactivity, raw objects, and custom refs._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 15.1 | How Vue's Proxy reactivity works | `reactivity-proxy-internals` | concept | `how-reactivity-works` |
| 15.2 | Shallow reactivity and raw objects | `shallow-and-raw-reactivity` | task | `shallow-ref`, `shallow-reactive`, `to-raw-and-mark-raw` |
| 15.3 | Custom refs | `custom-ref-guide` | task | `custom-ref` |

### 16. Built-in components (`builtin-components`)
_Render overlays with Teleport, cache components with KeepAlive, lazy-load async components, and use Suspense._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 16.1 | Teleport for modals and overlays | `teleport-guide` | task | `teleport-basics`, `teleport-disabled` |
| 16.2 | KeepAlive and async components | `keep-alive-and-async` | task | `keep-alive-component`, `define-async-component` |
| 16.3 | Suspense and async boundaries | `suspense-guide` | concept | `suspense-component`, `suspense-status` |

### 17. Transitions and animations (`transitions`)
_Animate elements and lists cleanly with Transition, TransitionGroup, and CSS transition classes._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 17.1 | Transition basics and CSS classes | `transition-guide` | task | `transition-basics`, `transition-classes`, `named-transitions` |
| 17.2 | Transition modes and list transitions | `transition-modes-and-groups` | task | `transition-modes`, `transition-group` |

### 18. Custom directives, plugins and render tuning (`extensibility-and-performance`)
_Extend templates with custom directives, package plugins, and optimize expensive subtrees._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 18.1 | Custom directives | `custom-directives-guide` | task | `custom-directives-basics`, `directive-hooks`, `directive-binding-values` |
| 18.2 | Writing Vue plugins | `vue-plugins-guide` | task | `vue-plugins` |
| 18.3 | Render optimizations: v-once and v-memo | `render-optimizations` | task | `v-once-directive`, `v-memo-directive` |

### 19. TypeScript with Vue (`typescript-vue`)
_Type SFC props, emits, and template refs, write generic components, and type-check with vue-tsc._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 19.1 | TypeScript in SFCs: props, emits and refs | `typescript-sfc-guide` | task | `typescript-sfc-setup`, `typing-props-emits`, `typing-refs` |
| 19.2 | Generic components and vue-tsc | `generic-components-and-vue-tsc` | task | `generic-components`, `type-checking-vue-tsc` |

### 20. Testing, debugging and production builds (`testing-and-production`)
_Test components, stores, and routes with Vitest, debug reactivity and template bugs, and ship Vite builds._
| # | Lesson | Slug | Kind | Absorbs |
|---|---|---|---|---|
| 20.1 | Component testing with Vitest and Vue Test Utils | `vitest-component-testing` | task | `vitest-setup`, `vue-test-utils-mount`, `testing-props-and-events` |
| 20.2 | Testing Pinia stores and Vue Router | `testing-stores-and-router` | task | `testing-pinia-router` |
| 20.3 | Fixing lost reactivity and template bugs | `debugging-vue-reactivity` | troubleshoot | *(new)* |
| 20.4 | Production builds with Vite | `vite-production-builds` | task | `vite-build-production` |
| 20.5 | Project: Corner Café tested release | `project-cafe-release` | build | *(new)* |
