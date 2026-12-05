> **Spec not yet reviewed by the owner; the owner pre-authorized proceeding (2026-12-05 04:03).** The spec and doc links point at the open docs pull request on the fork until it is merged.

# Story

As an author, I want my draft to run in the real questionnaire and result screen, so that 'Wypróbuj' and the module previews show exactly what a taker will get.

# Component properties

**Name:** `DraftToAppSurvey`  
**Location:** `src/utils/quiz-draft/to-app/` (the layout of AGENTS.md §2)  
**Shared:** yes  
**Milestone:** M0 · **Size:** M

# What to build

- Map a draft in one language to the app's survey, orientation, axis and result-module types, as the spec's 'To the app' table says.
- Map the quiz keys `averageFinishTime`, `algorithm` and `official` to the survey fields (defaults for a new quiz).
- Fall back to the default language for missing copies; map custom answers to the answer model's custom kind.
- Carry an explicit `step` on mapped scale answers: extend the app's possible-answer type with an optional step and make the answer-kind reader prefer it over the label text (answer model spec, 'From text to kind').

# Behaviour

The [spec](https://github.com/gieniek-ai/product/blob/798ced3ab7d13e598b64305b0cdd800a17970f4c/mypolitics/spec/quiz/local-drafts.md) is the source of truth for every case; this task has no visual part.

- [ ] For an imported live quiz the mapped types equal what the API reading produces today.
- [ ] A fixed answer set scored on the mapped draft equals a known production result for that quiz.

# Out of scope

- The preview screen (EditorPreview)

# Unit test cases (BDD)

```ts
describe("DraftToAppSurvey", () => {
  it("For an imported live quiz the mapped types equal what the API reading produces today");
  it("A fixed answer set scored on the mapped draft equals a known production result for that quiz");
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
- Name the branch `feature/draft-to-app-survey-330`, following [Conventional Branch](https://conventional-branch.github.io/) - never keep a generated or default branch name

# Dependencies

- #314 QuizDraftSchema
- #328 ApiSurveyImport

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
