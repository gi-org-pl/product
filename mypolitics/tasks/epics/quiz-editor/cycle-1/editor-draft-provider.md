> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want my changes saved automatically and to be told when saving fails, so that I never lose work and never wonder whether it is saved.

# Component properties

**Name:** `EditorDraftProvider`  
**Location:** `src/components/editor/EditorDraftProvider/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M0 · **Size:** M

# What to build

- A reducer + context holding the open draft and applying QuizDraftOperations.
- Debounced autosave (1 s after the last change and on leaving) to the injected store; status saving / saved / failed / conflict, with retry.
- Conflict handling: offer to reload or to export this tab's in-memory version first (`exportDraft` with the current draft); never merge silently.
- A leave guard while a change is unsaved.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] Works with the memory adapter in tests and stories.
- [ ] Every row of the spec's Saving table has a test.
- [ ] The store is injected, never imported by screens.

# Out of scope

- The status line UI (EditorShell)

# Unit test cases (BDD)

```ts
describe("EditorDraftProvider", () => {
  it("Works with the memory adapter in tests and stories");
  it("Every row of the spec's Saving table has a test");
  it("The store is injected, never imported by screens");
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
- Name the branch `feature/editor-draft-provider-332`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #318 QuizDraftOperations
- #321 QuizDraftStore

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
