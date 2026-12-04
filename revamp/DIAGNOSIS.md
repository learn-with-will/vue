# Diagnosis: Vue Course (Pre-Revamp Audit)

Audited on 2026-12-04 against `vue/` (`main` at commit `8636942`).

## Quantitative Snapshot
- **Format:** `bites` on `course-shell` (12 flat topics, A–Z ordering inside each topic, 0 tracks, 0 projects, 0 glossary).
- **Lessons:** 119 bites, 39,213 total words, avg 330 words (min 210, max 474), avg 3.0 min.
- **Kinds:** 54 `technique`, 31 `api`, 17 `concept`, 8 `pattern`, 7 `tool`, 2 `pitfall`.
- **Visuals:** 59 diagrams, 17 tables (17 table-only lessons).
- **Quiz bank:** 152 questions across 12 topics (108 `single-choice`, 24 `fill-blank`, 12 `multiple-choice`, 5 `match-pair`, 3 `ordering`). 117 of 119 bites have a quiz question attached (2 uncovered).
- **Legacy map:** 24 entries (`lesson-01`..`lesson-24`) covering all 119 bite slugs.

## Key Problems Found
1. **Verbatim copy-pasted boilerplate in 77.3% of lessons:** `92 / 119` bites contain the identical pasted paragraph (`"In enterprise codebases, clear separation of concerns accelerates team velocity and simplifies automated testing..."`), and `26 / 119` files contain intra-file duplicate paragraphs to pad length.
2. **Broken front-matter titles:** Two files (`generic-components.md` with `"Generic Components with generic="T""` and `typescript-sfc-setup.md` with `"Enabling TypeScript in SFCs with lang="ts""`) have unescaped inner double quotes inside YAML double-quoted strings.
3. **Severe quiz answer-position bias + raw backticks:** `87 / 108` (`80.6%`) `single-choice` answers are `"b"`, `20` are `"a"`, `1` is `"c"`, and `0` are `"d"`. `course-shell` renders options in JSON order without shuffling. `6 / 152` questions also contain raw Markdown backticks rendered literally, and 2 lessons have no quiz coverage.
4. **A–Z topic ordering and standalone pitfalls:** Inside Topic 1 (*Foundations & Templates*), *What is Vue?* appears last alphabetically (`what-is-vue`) after *Text Interpolation* and *Directives Overview*. Standalone `pitfall` bites separate mistakes from the lessons that teach the correct pattern.
5. **Major curriculum and Vue 3.5+ / ecosystem gaps:**
   - Zero hands-on projects (`build`) and zero troubleshooting (`troubleshoot`) lessons.
   - Missing Vue 3.5 stable features: Reactive Props Destructure, `useTemplateRef()`, `onWatcherCleanup()`, `useId()`, and `<Teleport defer>`.
   - Missing core component/app mechanics: fallthrough attributes (`$attrs`, `useAttrs()`, `inheritAttrs: false`), `defineOptions`, `defineSlots`, `defineExpose` depth, and error handling (`onErrorCaptured`, `app.config.errorHandler`).
   - Router and state lessons predate Vue Router 5 (`5.6.1`) and Pinia 4 (`4.1.0`), and examples lack a single progressive running application.
6. **Stale metadata:** `course.json` still uses `"five-minute bites"`, `prompts/vue-study-pathway.md` describes an old bite-sized study pathway, and there is no `content/glossary.json`.
