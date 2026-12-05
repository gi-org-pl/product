<img alt="QuizDraftValidation" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-shell.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want to see exactly what is still missing before I can send my quiz, so that I can finish it without guessing.

# Component properties

**Name:** `QuizDraftValidation`  
**Location:** `src/utils/quiz-draft/validation/` (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** M

# What to build

- A pure function draft -> items `{ code, tab, entityId, key, message, blocking }` with the codes of the spec's 'Do uzupełnienia' table.
- Counts per tab, and `isReadyToSend`.
- Soft limits as non-blocking warnings.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] The sample quiz fixture yields the three items of the frame 'Do uzupełnienia - lista otwarta'.
- [ ] The ready fixture yields no blocking item.
- [ ] Each code has a test for when it appears and when it clears.
- [ ] `module.references`: every module type with a missing required orientation or axis is listed, including after the axis or orientation it used is deleted.
- [ ] `answer.text`: an answer with empty trimmed text in the default language is a blocking item.

# Out of scope

- The dropdown that lists the items (EditorShell)

# Unit test cases (BDD)

```ts
describe("QuizDraftValidation", () => {
  it("The sample quiz fixture yields the three items of the frame 'Do uzupełnienia - lista otwarta'");
  it("The ready fixture yields no blocking item");
  it("Each code has a test for when it appears and when it clears");
  it("`module.references`: every module type with a missing required orientation or axis is listed, including after the axis or orientation it used is deleted");
  it("`answer.text`: an answer with empty trimmed text in the default language is a blocking item");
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
- Name the branch `feature/quiz-draft-validation-319`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #314 QuizDraftSchema

# Resources

- [Spec: editor shell](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/editor-shell.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Do uzupełnienia - lista otwarta](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-260487)
- Frame: [Desktop / Gotowe do wysłania](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-261086)
- [Front-end standards](https://github.com/Generacja-Innowacja/gi-tech-standards/tree/main/docs/frontend)
- [Storybook docs](https://storybook.js.org/docs/writing-stories)
- [Vitest docs](https://vitest.dev/guide/)

# Definition of Done

- [ ] Code follows the folder structure, naming and component layout conventions
- [ ] Unit tests added, BDD style, coverage ≥95% on changed files
- [ ] Biome lint and TypeScript clean (no `any`, no `@ts-ignore` without comment)
- [ ] Every behaviour above is ticked
- [ ] CI green: build, lint, test
