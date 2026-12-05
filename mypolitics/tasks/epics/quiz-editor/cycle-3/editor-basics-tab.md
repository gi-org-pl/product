<img alt="EditorBasicsTab" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-base-configuration.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want the basics of my quiz on one tab - description, axes, images, languages - with my orientations beside them, so that I set the frame of the quiz in one place.

# Component properties

**Name:** `EditorBasicsTab`  
**Location:** `src/components/editor/EditorBasicsTab/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M3 · **Size:** M

# What to build

- Compose Opis, Osie (reorder, outline axis), Obrazy, Języki and the side pool; the empty quiz state.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/base-configuration.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Matches the Podstawy frames on a computer and a phone.

# Athena components to use

Section

# Unit test cases (BDD)

```ts
describe("EditorBasicsTab", () => {
  it("Matches the Podstawy frames on a computer and a phone");
});
```

# Storybook stories

None: a page-level composition, checked against its frames and in the e2e paths.

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/editor-basics-tab-362`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #341 OrientationPool
- #346 RichTextField
- #347 ImageDrop
- #357 AxisRow
- #358 AxisTypeSelect
- #359 AxisCategory
- #360 GhostAxis
- #361 LanguagesSection

# Resources

- [Spec: base configuration](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/base-configuration.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/base-configuration.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-196439)
- Frame: [Desktop / Podstawy - błąd obrazu](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-197112)
- Frame: [Desktop / Usuwanie osi](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-217407)
- Frame: [Desktop / Pusty quiz - Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-195710)
- Frame: [Phone / Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-199189)
- Frame: [Phone / Pusty quiz - Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-196141)
- Frame: [Ścieżka / Osie i kompas](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-265080)
- [Front-end standards](https://github.com/Generacja-Innowacja/gi-tech-standards/tree/main/docs/frontend)
- [Storybook docs](https://storybook.js.org/docs/writing-stories)
- [Vitest docs](https://vitest.dev/guide/)

# Definition of Done

- [ ] Code follows the folder structure, naming and component layout conventions
- [ ] Unit tests added, BDD style, coverage ≥95% on changed files
- [ ] Biome lint and TypeScript clean (no `any`, no `@ts-ignore` without comment)
- [ ] Every behaviour above is ticked
- [ ] CI green: build, lint, test
