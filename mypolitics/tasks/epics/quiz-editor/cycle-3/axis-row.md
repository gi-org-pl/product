<img alt="AxisRow" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-base-configuration.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want each axis drawn as a real axis whose ends hold its orientations, so that I see what my axis measures.

# Component properties

**Name:** `AxisRow`  
**Location:** `src/components/editor/AxisRow/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M3 · **Size:** L

# What to build

- Head row: grip, title in place, category pill, type select, delete.
- Track with orientation slots as ends; regular: one per end with the single picker; compass: stacks with '+' and end labels; phone compact ends.
- Switching from compass to regular asks which orientation to keep.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/base-configuration.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Every row of the spec's 'Axis row' table.
- [ ] The five AxisRow states of the components board.

# Unit test cases (BDD)

```ts
describe("AxisRow", () => {
  it("Every row of the spec's 'Axis row' table");
  it("The five AxisRow states of the components board");
});
```

# Storybook stories

- Regular
- Compass horizontal
- Compass vertical
- Empty ends
- Phone

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/axis-row-357`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #339 OrientationSlot
- #340 OrientationPicker
- #342 EditorDragAndDrop

# Resources

- [Spec: base configuration](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/base-configuration.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/base-configuration.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-196439)
- Frame: [Phone / Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-199189)
- Frame: [Komponenty / Orientacje, osie, kategorie](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-294170)
- [Front-end standards](https://github.com/Generacja-Innowacja/gi-tech-standards/tree/main/docs/frontend)
- [Storybook docs](https://storybook.js.org/docs/writing-stories)
- [Vitest docs](https://vitest.dev/guide/)

# Definition of Done

- [ ] Code follows the folder structure, naming and component layout conventions
- [ ] Unit tests added, BDD style, coverage ≥95% on changed files
- [ ] Biome lint and TypeScript clean (no `any`, no `@ts-ignore` without comment)
- [ ] Storybook story per state listed above
- [ ] All user-visible strings wrapped in Lingui macros; `yarn i18n:extract` run and `.po` files committed
- [ ] Checked at 1440 and 390 px against the frames
- [ ] Every behaviour above is ticked
- [ ] CI green: build, lint, test
