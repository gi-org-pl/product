# Local drafts

> Technical specification of the draft store, its browser adapter, file export and import, the importer of public quizzes, and the mapping of a draft to the app's survey types.

Docs: [Local drafts](../../docs/modules/quiz/editor/local-drafts.md).

## Kind
Front-end

## Scope
How the editor keeps, moves and runs drafts before it talks to the API. Five parts:

- one store interface
- a browser adapter behind it
- file export and import
- an importer from the public API
- the mapping that lets the existing questionnaire and result code run a draft

Not covered: the shape of a draft ([JSON schema](./json-schema.md)), the screens ([editor shell](./editor-shell.md)), and the API adapter, which is written at integration against the back-end requirements of the JSON schema spec.

## Data
| Store | Holds | Rules |
|---|---|---|
| Drafts | One record per draft: the document, `updatedAt` | Keyed by draft id |
| Assets | One blob per asset id, owned by exactly one draft | Deleted with the draft that owns it. A draft created from another (import as a new draft, duplicate, copy) gets new asset ids and its own copies of the blobs, with `image.*` keys remapped, so no blob is ever shared |
| Draft summary | `id`, title in the default language, `status`, `updatedAt`, counts of questions and orientations | Derived for the list |

## Interface
| Direction | Name | Shape | Notes |
|---|---|---|---|
| Out | `list()` | Draft summaries, newest first | |
| Out | `load(id)` | A migrated draft | Not found is its own result |
| Out | `create(draft)` | The saved revision | |
| Out | `save(draft, expectedRevision)` | The new revision, or a conflict with the stored revision | |
| Out | `remove(id)` | - | Removes its assets |
| Out | `requestReview(id, expectedRevision)`, `withdraw(id, expectedRevision)` | The new revision, or a conflict | Guarded by the revision like `save`. Locally a status change only |
| Out | `putAsset(file)`, `getAssetUrl(ref)` | An asset reference; a URL to draw | Local: blob and object URL |
| Out | `exportDraft(draft)`, `importFile(text, options?)` | A `.json` file of the draft it is given; a new draft | The caller passes the document to export - the version in memory, so a recovery export after a failed save or a conflict keeps the unsaved edits. Assets are read from the store and embedded as data URIs |
| Out | `importFromApi(surveyId)` | A new draft | Development builds only |
| Out | `toAppSurvey(draft, language)` | The app's survey, orientations, axes and result modules | For "Wypróbuj" and the module previews |

The screens use only this interface. A memory adapter implements it for tests and stories; every adapter passes one shared contract test suite.

## Behaviour

### Saving
| Case | Behaviour |
|---|---|
| Save with the current revision | Stored, revision +1 |
| Save with an older revision (another tab saved first) | Conflict; nothing is written; the screen offers to reload |
| Another tab saves the open draft | This tab is told at once and shows the conflict on its next save |
| Storage refuses the write (quota, private mode) | The save fails with that reason; the draft stays in memory and the shell shows "błąd zapisu" with retry and export |
| The draft is `in_review` | Saves other than `withdraw` are refused |
| Sending for review | The editor first awaits a save of the in-memory draft (a pending autosave is flushed, not dropped), then calls `requestReview` with the revision that save returned. A failed save, a conflict on the save, or a conflict on `requestReview` (another tab saved in between) leaves the draft `draft` and editable, with the same conflict handling as a save. So the document that goes to review is exactly the one the author validated |

### Files
| Case | Behaviour |
|---|---|
| Export | One `.json` file of the document passed in, named after its title, with `schemaVersion` and every asset embedded |
| Export after a failed save or a revision conflict | The editor passes its in-memory draft, so the file holds the unsaved edits, not the stored or the other tab's revision. The contract tests cover both cases |
| Import of a valid file (no options) | Migrated, validated, stored as a new draft with a new id and `source: file` |
| Import with `{ replace: { id, expectedRevision } }` | The file's content replaces draft `id`: the id of the target is kept, its revision continues (+1), and a stale `expectedRevision` is a conflict. The contract tests import the same file in both modes |
| A file from a newer app | Imported read-only, with the message from the JSON schema spec |
| Not JSON, or not a draft | Refused with the reason; nothing stored |
| Export -> import in a clean browser | An equal document, apart from `id`, `source` and asset ids |
| The same file imported twice as new drafts, then one deleted | The other draft keeps its banner and logo (contract test) |

### Importing a public quiz
| Case | Behaviour |
|---|---|
| A quiz is read | Once per supported language, merged into one draft keeping the API's ids, `source: api` |
| Quiz metadata | `averageFinishTime`, `algorithm` and whether the quiz is official are kept as quiz keys (`averageFinishTime`, `algorithm`, `official`) exactly as sent |
| An orientation name, image or description packed as JSON (old quizzes) | Unpacked with the universal orientation reading into keys: `name`, `name.m`, `name.f`, `slogan`, `website`, `hidden`, `official`, `image.m`, `image.f`, `fullDescription` |
| An axis name packed with a category and a lead flag | Category resolved by name to `categoryId`; the flag to `groupLead` |
| API orientation type | `PARTY` -> `organisation` (a candidate stays `organisation` on import; the author may change it), `IDEOLOGY` -> `idea`, `IDENTITY` -> `identity`, `COMPASS` -> `pole`, anything else -> `other` |
| Answer type `AGREE_OR_DISAGREE` | Each answer's step read from its text as the answer model does; an unknown text becomes a custom answer |
| Answer type `ONE_OF_MANY` | Every answer custom |
| Answer weight and orientations | The answer's `weight` key and one effect per orientation, all with the API weight **exactly** (the live identity quiz uses 6). Nothing is rounded or clamped, so the production-result parity check holds |
| Category weight | `importance` with the API value exactly (the identity quiz uses 1.25); shown as it is until the author picks a preset |
| Result modules | From the API's result sections when it sends them, otherwise from the app's own lists of the two live quizzes |
| The API is unreachable | Import fails with the reason; nothing stored |

### To the app
| Case | Behaviour |
|---|---|
| A draft is mapped for one language | The app's survey types exactly as the API reading produces them for an imported live quiz, including `averageFinishTime`, `algorithm` and `isOfficial` from the quiz keys (defaults for a new quiz: no average time, `default`, not official) |
| A copy is missing in that language | The default language's text |
| A custom answer | A custom answer of the answer model |
| A scale answer | The mapped possible answer carries its `step` explicitly. The answer model uses an explicit step when present and reads the text only when there is none, so edited, translated or new labels ("Zdecydowanie się zgadzam") are still scale answers |
| Effects with different weights within one answer | Mapped per orientation (the scoring reads weight per answer today; the mapping uses the first effect's weight and validation flags the difference) |

## Rules and constraints
- The editor is reachable only when the editor flag is on (development site); production keeps it hidden.
- The shell always tells the user that drafts live in this browser.
- Import from the API exists only in development builds.

## Failure modes
| Failure | Behaviour |
|---|---|
| IndexedDB unavailable | The editor opens with a memory store, says that nothing will be kept, and offers export |
| An asset blob is missing | The image field shows its empty state; the draft still opens |

## Non-functional
- Saving a 500-question draft takes under 100 ms on a mid-range phone; saves are debounced (1 s after the last change, and on leaving).
- The importer and the mapping are tested on both live quizzes: imported, mapped and scored with a fixed set of answers, the result equals a known production result.

## Dependencies
- Relies on: [JSON schema](./json-schema.md), [universal orientation](./universal-orientation.md), [answer model](./answer-model.md), [session and data](./session-and-data.md).
- Relied on by: [editor shell](./editor-shell.md) and every editor screen.
