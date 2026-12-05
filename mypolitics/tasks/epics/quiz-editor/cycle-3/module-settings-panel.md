<img alt="ModuleSettingsPanel" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-result-modules.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want each module's settings in a panel built from its options, so that I can tune the result without learning a config format.

# Component properties

**Name:** `ModuleSettingsPanel`  
**Location:** `src/components/editor/ModuleSettingsPanel/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M3 · **Size:** M

# What to build

- Settings forms built from the result-module key table for every type (the spec's Settings table); a panel with close on a computer, a sheet per module on a phone; 'Usuń moduł'.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/result-modules-editor.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] Values the key table refuses are shown as errors and not written.

# Athena components to use

Select, Switch, ButtonSelect, TextArea

# Unit test cases (BDD)

```ts
describe("ModuleSettingsPanel", () => {
  it("Values the key table refuses are shown as errors and not written");
});
```

# Storybook stories

- Header
- Ranking
- Single axis
- Double axis
- Axis set
- Archetype
- Traits
- Phone

# Remember about standards

- Use the standard colors palette, never add colors directly (check https://tailwindcss.com/docs/colors and our color palette in the `src/index.css` file and in [athena](https://github.com/gi-org-pl/athena/blob/main/src/index.css))
- Create unit tests with Vitest for 100% of the code created if feasible (check our [testing convention](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/TESTING_CONVENTION.md))
- Create a Storybook story for the component with all possible props variants of the component
- Comply with [the component structure](https://github.com/Generacja-Innowacja/gi-tech-standards/blob/main/docs/frontend/conventions/COMPONENT_STRUCTURE.md)
- No styling instructions are given on purpose: follow the Figma frames
- Name the branch `feature/module-settings-panel-370`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #369 ResultModuleCanvas
- #340 OrientationPicker

# Resources

- [Spec: result modules editor](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/result-modules-editor.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/result-modules-editor.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Desktop / Wyniki - ranking](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-256270)
- Frame: [Desktop / Wyniki - nagłówek](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-256562)
- Frame: [Phone / Wyniki - ustawienia każdego modułu](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-259267)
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
