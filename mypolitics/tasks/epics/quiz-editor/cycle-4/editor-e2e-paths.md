<img alt="EditorE2EPaths" src="https://raw.githubusercontent.com/gieniek-ai/product/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/assets/editor-shell.png" />

> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As the team, we want the main paths of the editor tested end to end, so that a change never breaks creating a quiz.

# Component properties

**Name:** `EditorE2EPaths`  
**Location:** `e2e/editor/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M4 · **Size:** M

# What to build

- Playwright paths mirroring the V8 'Ścieżka' boards at 1440 and 390 on the local store: Tworzenie samodzielnie, Pytanie i dopasowanie, Osie i kompas, Wysyłanie i wycofanie; plus the export/import round trip. Run on a private port, never 4173.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md) is the source of truth for every case; the Figma frames below are the source of truth for sizes, spacing and type.

- [ ] All paths green locally and in CI.

# Unit test cases (BDD)

```ts
describe("EditorE2EPaths", () => {
  it("All paths green locally and in CI");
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
- Name the branch `feature/editor-e2e-paths-380`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #379 EditorRoutes
- #378 SubmitForReview

# Resources

- [Spec: editor shell](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/editor-shell.md)
- [Doc](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/docs/modules/quiz/editor/editor-shell.md)
- [JSON schema spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/json-schema.md)
- [Figma page: edytor quizów - V8](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)
- Frame: [Ścieżka / Tworzenie samodzielnie](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-264521)
- Frame: [Ścieżka / Pytanie i dopasowanie](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-264654)
- Frame: [Ścieżka / Osie i kompas](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-265080)
- Frame: [Ścieżka / Wysyłanie i wycofanie](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-265548)
- [Front-end standards](https://github.com/Generacja-Innowacja/gi-tech-standards/tree/main/docs/frontend)
- [Storybook docs](https://storybook.js.org/docs/writing-stories)
- [Vitest docs](https://vitest.dev/guide/)

# Definition of Done

- [ ] Code follows the folder structure, naming and component layout conventions
- [ ] Unit tests added, BDD style, coverage ≥95% on changed files
- [ ] Biome lint and TypeScript clean (no `any`, no `@ts-ignore` without comment)
- [ ] Playwright happy path added or updated
- [ ] Every behaviour above is ticked
- [ ] CI green: build, lint, test
