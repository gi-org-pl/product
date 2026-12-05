> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As a member of the team, I want to pull a live myPolitics quiz into a local draft, so that I can edit and try real quizzes and prove the editor's model on real data.

# Component properties

**Name:** `ApiSurveyImport`  
**Location:** `src/services/draft-store/utils/api-import/` (the layout of AGENTS.md §2)  
**Shared:** no  
**Milestone:** M0 · **Size:** M

# What to build

- Read a public quiz once per supported language with the existing API client and merge into one draft keeping the API's ids (`source: api`).
- Unpack packed texts with the universal orientation reading into keys (`name.m`, `name.f`, `slogan`, `website`, `hidden`, `official`, `image*`, `fullDescription`); unpack the axis category and lead flag.
- Map types and answer steps as the spec's 'Importing a public quiz' table says; keep answer weights and category weights exactly as the API sends them (the identity quiz uses 6 and 1.25) - nothing is rounded or clamped.
- Result modules from the API's result sections, else from the app's own lists of the two live quizzes.
- Quiz metadata kept as quiz keys: `averageFinishTime`, `algorithm`, `official`.
- Available in development builds only.

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] Both live quizzes import, validate and round-trip through export and import unchanged.
- [ ] Every row of the spec's import table has a test on fixtures.

# Out of scope

- Writing anything to the API

# Unit test cases (BDD)

```ts
describe("ApiSurveyImport", () => {
  it("Both live quizzes import, validate and round-trip through export and import unchanged");
  it("Every row of the spec's import table has a test on fixtures");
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
- Name the branch `feature/api-survey-import-328`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #318 QuizDraftOperations
- #321 QuizDraftStore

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
