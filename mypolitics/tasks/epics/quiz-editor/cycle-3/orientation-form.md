<img alt="OrientationForm" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-orientations.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want one form to create or edit an orientation with its avatar in view, so that I shape it without switching screens.

# Component properties

**Name:** `OrientationForm`  
**Location:** `src/components/editor/OrientationForm/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M3 · **Size:** L

# What to build

- New and edit in one form: Nazwa, Typ, Kolor (palette), Krótki opis, Długi opis, Strona internetowa, the avatar section (style, preview, parts, symbol).
- Two columns on a computer, one on a phone; fixed height with sticky header and footer.
- Keys the form does not show are kept; renaming an orientation with gendered forms shows the notice and replaces both forms with the new name; delete through the confirm modal.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/orientations.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Name required; website https only.
- [ ] Every case of the spec's Form table.

# Athena components to use

Modal, Input, TextArea, Select

# Unit test cases (BDD)

```ts
describe("OrientationForm", () => {
  it("Name required; website https only");
  it("Every case of the spec's Form table");
});
```

# Storybook stories

- New (style 05)
- Colour picker
- Edit (style 01)
- Silhouette (04)
- Phone

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/orientation-form-356`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #337 OrientationTypeSelect
- #350 AvatarStyleSelect
- #351 AvatarPreview
- #352 AvatarParts
- #353 SymbolPicker
- #343 ConfirmDeleteModal

# Resources

- [Spec: orientations](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/orientations.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/orientations.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Orientacja - nowa](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-284169)
- Frame: [Desktop / Orientacja - wybór koloru](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-285557)
- Frame: [Desktop / Orientacja - edycja (postać 01)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-276747)
- Frame: [Desktop / Orientacja - sylwetka (04)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-278403)
- Frame: [Phone / Orientacja - nowa](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-291445)
- Frame: [Phone / Orientacja - wybór koloru](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-292154)
- Frame: [Desktop / Usuwanie orientacji](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-234228)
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
