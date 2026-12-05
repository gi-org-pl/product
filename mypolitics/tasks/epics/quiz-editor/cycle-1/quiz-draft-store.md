> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a developer of the editor screens, I want one store interface with an in-memory implementation, so that screens, stories and tests never depend on where drafts are kept.

# Component properties

**Name:** `QuizDraftStore`  
**Location:** `src/types/draft-store.ts`, `src/services/draft-store/client/` (memory store), `src/utils/vitest/draft-store/` (contract tests) (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** S

# What to build

- The `QuizDraftStore` interface of the spec's Interface table, with `DraftSummary`, `SaveResult` and `Conflict`.
- An in-memory adapter for tests and Storybook.
- A shared contract test suite that every adapter must pass (list, load, create, save with revision, conflict, remove, review status, assets).

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] The memory adapter passes the contract suite.
- [ ] The interface has no browser or API types in it.

# Out of scope

- The IndexedDB adapter (LocalDraftStore)
- The API adapter (integration)

# Unit test cases (BDD)

```ts
describe("QuizDraftStore", () => {
  it("The memory adapter passes the contract suite");
  it("The interface has no browser or API types in it");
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
- Name the branch `feature/quiz-draft-store-321`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #314 QuizDraftSchema

# Resources

- [Spec: local drafts](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/local-drafts.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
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
