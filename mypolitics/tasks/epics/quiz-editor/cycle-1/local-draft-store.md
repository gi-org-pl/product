> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a tester, I want my drafts and their images kept in this browser between visits, so that I can build a quiz over several sessions before the editor has accounts.

# Component properties

**Name:** `LocalDraftStore`  
**Location:** `src/services/draft-store/client/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M0 · **Size:** M

# What to build

- IndexedDB adapter of `QuizDraftStore` (using `idb`, approved in the owner's decision 16): drafts and asset blobs, revision check, migrations on load.
- Cross-tab change notice with BroadcastChannel; a save after another tab's save is a conflict.
- `requestReview(id, expectedRevision)` / `withdraw(id, expectedRevision)` as local status changes guarded by the revision.
- Storage errors (quota, private mode) returned as a failed save with the reason; a memory fallback when IndexedDB is unavailable.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] Passes the contract suite of QuizDraftStore.
- [ ] A draft survives a reload.
- [ ] Two tabs: the second save gets a conflict.
- [ ] Removing a draft removes its assets.
- [ ] The same file imported twice as new drafts, then one deleted: the other keeps its banner and logo.

# Out of scope

- File export and import (DraftFileExchange)

# Unit test cases (BDD)

```ts
describe("LocalDraftStore", () => {
  it("Passes the contract suite of QuizDraftStore");
  it("A draft survives a reload");
  it("Two tabs: the second save gets a conflict");
  it("Removing a draft removes its assets");
  it("The same file imported twice as new drafts, then one deleted: the other keeps its banner and logo");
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
- Name the branch `feature/local-draft-store-323`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #321 QuizDraftStore
- #316 QuizDraftMigrations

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
