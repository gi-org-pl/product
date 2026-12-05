> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a developer of any part of the editor, I want one typed, validated definition of a quiz draft with its kind and key tables, so that every screen, store and importer reads and writes the same document.

# Component properties

**Name:** `QuizDraftSchema`  
**Location:** `src/services/draft-store/schemas/quizDraft.ts`, `src/types/quiz-draft.ts`, `src/constants/quiz-draft.ts`, `src/utils/quiz-draft/` (`keys/`, `answers/`, `read/`) (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** L

# What to build

- Zod schema and TypeScript types of the document in the spec's Data section (quiz, orientation, category, question, answer, axis, result module, assets, `config` and `copies` lists).
- Kind tables: orientation kinds (9), axis kinds (3 with side limits and labels), question kinds (`single`), answer steps (4, no neutral step).
- Key tables per entity (key, list, value kind, default, validation, kinds that read it, form control); reuse the existing result-module key table for modules.
- Lower-case UUID v4 id generator.
- `readKey` / `readCopy` helpers that apply defaults and the default-language fallback.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md) is the source of truth for every case; this task has no visual part.

- [ ] A document of the sample quiz validates; every row of the spec's Invalid and edge input table has a test.
- [ ] Adding a new orientation kind in a test needs one table row and no other change.
- [ ] Unknown keys are kept on parse and reported in development builds.
- [ ] An answer without `step` is a custom answer; there is no neutral step value.
- [ ] Weights (answer `weight`, effect weights, category `importance`) are any positive number; imported values are kept exactly.

# Out of scope

- Operations on the document (QuizDraftOperations)
- Migrations (QuizDraftMigrations)
- Validation items (QuizDraftValidation)

# Unit test cases (BDD)

```ts
describe("QuizDraftSchema", () => {
  it("A document of the sample quiz validates; every row of the spec's Invalid and edge input table has a test");
  it("Adding a new orientation kind in a test needs one table row and no other change");
  it("Unknown keys are kept on parse and reported in development builds");
  it("An answer without `step` is a custom answer; there is no neutral step value");
  it("Weights (answer `weight`, effect weights, category `importance`) are any positive number; imported values are kept exactly");
});
```

# Storybook stories

None: not a visual component.

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/quiz-draft-schema-314`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

None

# Resources

- [Spec: json schema](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- [Front-end standards](https://github.com/Generacja-Innowacja/gi-tech-standards/tree/main/docs/frontend)
- [Storybook docs](https://storybook.js.org/docs/writing-stories)
- [Vitest docs](https://vitest.dev/guide/)

# Definition of Done

- [ ] Code follows the folder structure, naming and component layout conventions
- [ ] Unit tests added, BDD style, coverage ≥95% on changed files
- [ ] Biome lint and TypeScript clean (no `any`, no `@ts-ignore` without comment)
- [ ] Every behaviour above is ticked
- [ ] CI green: build, lint, test
