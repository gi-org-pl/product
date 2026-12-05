> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a tester who saved a draft weeks ago, I want it to open after the editor's data shape changed, so that my work is never lost to an update.

# Component properties

**Name:** `QuizDraftMigrations`  
**Location:** `src/utils/quiz-draft/migrations/` (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** S

# What to build

- `schemaVersion` handling and a chain of pure migration steps `vN -> vN+1`, run on load and on import.
- A draft newer than the app is returned as read-only with a reason; a missing or invalid version is refused.
- A fixture-test pattern every future step must follow (old document in, new document out).

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md) is the source of truth for every case; this task has no visual part.

- [ ] v1 -> v1 is the identity.
- [ ] A synthetic v0 fixture migrates to a valid v1 document.
- [ ] Every case of the spec's Versions table has a test.

# Out of scope

- Any actual shape change beyond version 1

# Unit test cases (BDD)

```ts
describe("QuizDraftMigrations", () => {
  it("v1 -> v1 is the identity");
  it("A synthetic v0 fixture migrates to a valid v1 document");
  it("Every case of the spec's Versions table has a test");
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
- Name the branch `feature/quiz-draft-migrations-316`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #314 QuizDraftSchema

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
