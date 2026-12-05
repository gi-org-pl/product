> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a tester, I want to export a draft to a file and import it elsewhere, so that I can share a quiz or move it to another device.

# Component properties

**Name:** `DraftFileExchange`  
**Location:** `src/services/draft-store/utils/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M0 · **Size:** S

# What to build

- `exportDraft(draft)`: export the document it is given (the in-memory version, so a recovery export keeps unsaved edits) as `.json` named after its title, with `schemaVersion` and assets embedded as data URIs.
- `importFile(text, options?)`: parse, migrate, validate; without options store as a new draft (`source: file`) with new asset ids and its own copies of the blobs; with `{ replace: { id, expectedRevision } }` replace that draft keeping its id, revision +1, conflict on a stale revision.
- Clear refusal reasons for non-JSON, non-draft and newer-version files.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] Export then import in a clean store gives an equal document apart from `id` and `source`.
- [ ] After a failed save and after a revision conflict, the exported file holds the unsaved in-memory edits.
- [ ] The same file imported in both modes: a new draft, and a replacement of the target with its id kept.
- [ ] Every row of the spec's Files table has a test.

# Out of scope

- The buttons in the UI (MyQuizzes, EditorStart)

# Unit test cases (BDD)

```ts
describe("DraftFileExchange", () => {
  it("Export then import in a clean store gives an equal document apart from `id` and `source`");
  it("After a failed save and after a revision conflict, the exported file holds the unsaved in-memory edits");
  it("The same file imported in both modes: a new draft, and a replacement of the target with its id kept");
  it("Every row of the spec's Files table has a test");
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
- Name the branch `feature/draft-file-exchange-325`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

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
