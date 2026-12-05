# Local drafts

> Where a draft lives before the editor talks to the API, and how it moves between people and devices.

**Decision:** **🟢 GO**

## Context
The editor reads and writes drafts through one interface, the **draft store**. It can load, save with a revision, list, delete, send for review and withdraw, and keep images. The screens never know which store is behind it.

The first store is the browser's own (IndexedDB):

- **Drafts stay on the device.** A draft and its images live in this browser only, and the editor says so plainly.
- **Export and import.** A draft leaves as a `.json` file, with its images inside, and comes back the same way. That is how testers share quizzes and how a draft moves to another device.
- **Import from the public API.** Any public myPolitics quiz is pulled in every language into a local draft, so real quizzes can be edited and tried. This is in development builds only.
- **Review is local.** Sending for review and withdrawing change the draft's status locally. Nothing reaches a reviewer yet.
- **Behind a flag.** The editor is on the development site for the team and testers, and hidden in production.

The **API store** comes last. It implements the same interface over the API, so integration swaps one line, not the screens. What the API has to hold for that is listed in the [JSON schema spec](../../../../spec/quiz/json-schema.md).

## Opportunity
- The editor is finished and tested end to end without waiting for the back-end.
- A file anyone can open and pass on is the cheapest way for testers and creators to share drafts, and it is the same file LLM authoring will produce.
- Importing the live quizzes proves the model on real data before a single API change.

## Risk
- Browser storage can be cleared, is per device and may be refused in private mode: drafts can be lost. Export, and a clear message, are the only protection until integration.
- Two tabs on the same draft can overwrite each other without a revision check.
- Drafts made locally must later move to an account; until that step exists, they stay where they are.

## Decision
GO, as approved by the owner on 2026-12-05: IndexedDB with export and import, import from the public API in development builds, the editor behind a flag, integration with the API as the last milestone.
