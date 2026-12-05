<img alt="AvatarRenderer" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-avatar-generator.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As anyone looking at an orientation, I want its avatar drawn sharp at every size, so that it is recognisable in the editor, the questionnaire and the result.

# Component properties

**Name:** `AvatarRenderer`  
**Location:** `src/components/shared/AvatarRenderer/` (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M2 · **Size:** L

# What to build

- Draw the keys as SVG: styles 01, 04, 05; parts, colours, symbol; disc in the orientation colour; badge at 45°.
- Sizes 96/48/32/28 from one drawing; the library split per style and lazy-loaded; memoised by keys.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/avatar-generator.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Matches the V8 previews of the sample orientations.
- [ ] No external SVG; unknown ids fall back per part.

# Unit test cases (BDD)

```ts
describe("AvatarRenderer", () => {
  it("Matches the V8 previews of the sample orientations");
  it("No external SVG; unknown ids fall back per part");
});
```

# Storybook stories

- Style 01
- Style 04
- Style 05
- Every size
- Fallback

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/avatar-renderer-349`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #348 AvatarConfig

# Resources

- [Spec: avatar generator](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/avatar-generator.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/avatar-generator.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Orientacja - edycja (postać 01)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-276747)
- Frame: [Desktop / Orientacja - sylwetka (04)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-278403)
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
