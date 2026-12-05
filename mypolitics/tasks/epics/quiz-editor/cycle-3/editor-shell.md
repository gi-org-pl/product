<img alt="EditorShell" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-shell.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want one frame around my work that shows its title, whether it is saved, what is left to do and how to try and send it, so that I always know where I stand.

# Component properties

**Name:** `EditorShell`  
**Location:** `src/components/editor/EditorShell/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M3 · **Size:** L

# What to build

- Header: title in place, save status, Słowniczek, Wypróbuj, 'Do uzupełnienia' dropdown whose items jump to the place, 'Wyślij do sprawdzenia' with the disabled reason.
- Tabs with neutral counts, tab in the address; phone: compact row, status line, bottom bar.
- The 'drafts live in this browser' notice.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Every row of the spec's 'Header and tabs' and 'Do uzupełnienia' tables.
- [ ] Works at 390 px without horizontal scroll.

# Athena components to use

Tabs, Button, Badge

# Unit test cases (BDD)

```ts
describe("EditorShell", () => {
  it("Every row of the spec's 'Header and tabs' and 'Do uzupełnienia' tables");
  it("Works at 390 px without horizontal scroll");
});
```

# Storybook stories

- Empty quiz
- With items
- Ready
- Saving
- Save failed
- Phone

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/editor-shell-355`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #319 QuizDraftValidation
- #332 EditorDraftProvider
- #336 GlossaryDrawer

# Resources

- [Spec: editor shell](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/editor-shell.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Szkielet](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-194613)
- Frame: [Phone / Szkielet](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-194641)
- Frame: [Desktop / Do uzupełnienia - lista otwarta](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-260487)
- Frame: [Phone / Do uzupełnienia](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-263034)
- Frame: [Komponenty / Nagłówek i nawigacja](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-293641)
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
