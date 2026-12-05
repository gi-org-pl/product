> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want every change I make to keep the quiz consistent, so that removing an orientation never leaves a broken answer, axis or module behind.

# Component properties

**Name:** `QuizDraftOperations`  
**Location:** `src/utils/quiz-draft/operations/` (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** M

# What to build

- Pure operations for every entity: add, update a key or copy, remove, move (renumber positions), duplicate a question, move a question to a category.
- Axis: set a side (respecting the kind's limit), change kind (with the orientation to keep per side), set `groupLead` and category.
- Answer: add or remove an effect (a new effect starts with the answer's `weight`), set one weight on the answer's `weight` key and all its effects, set or clear `step`, add the four-step scale.
- Reference clean-up on removing an orientation, axis or category, exactly as the spec's Writing table says.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md) is the source of truth for every case; this task has no visual part.

- [ ] Every row of the spec's Writing table has a test.
- [ ] A property-based test applies random operation sequences and the document stays valid.
- [ ] Operations never mutate their input.

# Out of scope

- React state and autosave (EditorDraftProvider)

# Unit test cases (BDD)

```ts
describe("QuizDraftOperations", () => {
  it("Every row of the spec's Writing table has a test");
  it("A property-based test applies random operation sequences and the document stays valid");
  it("Operations never mutate their input");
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
- Name the branch `feature/quiz-draft-operations-318`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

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
