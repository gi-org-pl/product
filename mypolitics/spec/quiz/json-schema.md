# JSON schema

> Technical specification of the quiz draft - the document the editor, the draft store, files and the importer share - and of what the API must hold to store it.

Docs: [JSON schema](../../docs/modules/quiz/editor/json-schema.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)

## Kind
Mixed

## Scope
The shape of a quiz draft, its kind and key tables, how it is versioned and migrated, what every write must keep true, and - as the back-end half - what the API has to hold so a draft round-trips. Everything in the editor reads and writes this document and nothing else.

Not covered here:

- **Where a draft is kept** - [local drafts](./local-drafts.md).
- **The screens** - [editor shell](./editor-shell.md), [base configuration](./base-configuration.md), [orientations](./orientations.md), [avatar generator](./avatar-generator.md), [questions and matching](./questions-and-matching.md), [result modules editor](./result-modules-editor.md).
- **Scoring** - unchanged. A draft is turned into the app's own survey types and scored by the existing code ([local drafts](./local-drafts.md), "To the app").
- **The result module record and its keys** - the results configuration, reused here as it is.

## Data

### The document
| Entity | Field | Meaning | Rules |
|---|---|---|---|
| Quiz draft | `schemaVersion` | Version of this shape | Integer, starts at 1. Required |
| | `id` | Identifier | Lower-case UUID v4 |
| | `revision` | Count of saves | Integer, +1 on every save. A save with an older revision is a conflict |
| | `status` | `draft`, `in_review`, `approved` | Locally only `draft` and `in_review` |
| | `review` | `{ note?, submittedAt? }` | Note written by a reviewer; read-only in the editor |
| | `source` | `{ kind: api / file / copy, ref, importedAt }` | Where the draft came from. Optional |
| | `languages` | `{ default, supported[] }` | Default is one of supported; at least one |
| | `config[]`, `copies[]` | Quiz keys | See key tables |
| | `assets[]` | `{ id, mime, width, height, uri }` | `uri` is `local:{id}` in the browser store, a URL after upload |
| Orientation | `id`, `kind`, `position` | | `kind` from the orientation kind table |
| | `linkedOrientationIds[]` | Orientations tied to this one | Ids of the same draft |
| Category | `id`, `position` | | |
| Question | `id`, `kind`, `position`, `categoryId` | | `kind` from the question kind table; `categoryId` null or a category of the draft |
| Answer | `id`, `position`, `effects[]` | `{ orientationId, weight }` per orientation the answer feeds | Weight a positive number; one effect per orientation at most. The editor offers 1-4; imported weights are kept exactly |
| Axis | `id`, `kind`, `position`, `categoryId` | | `kind` from the axis kind table |
| | `sides.start[]`, `sides.end[]` | Orientations at each end | Counts follow the kind (below) |
| Result module | `id`, `type`, `position`, `column`, `orientationIds[]`, `axisIds[]` | As the results configuration record | |
| Every entity above but the module | `config[]` | `{ key, value }`, value string, number or boolean | Key from the entity's key table |
| | `copies[]` | `{ key, lang, value }` | Key from the key table, `lang` one of `languages.supported` |

Positions are integers from 0, unique within their list (answers within their question). Order on screen is by position, never by array order.

### Kind tables
| Table | Rows | Per row |
|---|---|---|
| Orientation kind | `organisation`, `idea`, `identity`, `value`, `style`, `character`, `place`, `pole`, `other` | Label, plural, icon, glossary entry |
| Axis kind | `regular` (exactly 1 orientation per side), `compass_x`, `compass_y` (1 or more per side) | Side labels (Lewa / Prawa strona; Dół / Góra for `compass_y`), side limit, icon |
| Question kind | `single` (one answer taken) | Answer keys that apply |
| Answer step | `agree_strongly`, `agree`, `disagree`, `disagree_strongly` | Icon, default text, default weight (2, 1, 1, 2) |
| Result module type | The eight result module types | As the results configuration |

### Key tables
| Entity | Key | List | Value | Default |
|---|---|---|---|---|
| Quiz | `title` | copies | Text, up to 120 characters | - |
| | `description` | copies | Markdown: bold, italic, links (https), lists | Empty |
| | `image.banner`, `image.logo` | config | Asset id of an asset of this draft | None |
| | `averageFinishTime` | config | Whole minutes, as the API sends it (imported; not edited in v1; the questionnaire's time estimate falls back to it) | None |
| | `algorithm` | config | Text (imported; not edited in v1) | `default` |
| | `official` | config | Boolean (imported; set by moderators only, never by the editor) | false |
| Orientation | `name` | copies | Text | - |
| | `name.m`, `name.f` | copies | Gendered forms (imported, kept, not edited in v1) | None |
| | `description`, `fullDescription`, `slogan`, `explanation` | copies | Text (`slogan` kept, not edited in v1) | Empty |
| | `color` | config | A palette id (written by the editor) or `#RRGGBB` (imported), see [the `color` field](./avatar-generator.md#the-color-field) | Palette colour by position |
| | `website` | config | https URL | None |
| | `avatar.style` | config | `01`, `04`, `05` | `05` |
| | `avatar.symbol` | config | One of the 60 symbol ids | Suggested from the name |
| | `avatar.part.{part}`, `avatar.color.{skin,hair,clothing}`, `avatar.preset` | config | Ids from the avatar part table | Preset defaults |
| | `avatar.emoji` | config | An emoji as text, at most 64 characters | None |
| | `image`, `image.m`, `image.f` | config | https URL (imported official quizzes only) | None |
| | `hidden`, `official` | config | Boolean (kept, not edited in v1) | false |
| Category | `name` | copies | Text | - |
| | `importance` | config | A positive number. The editor offers 0.25, 2/3, 1 and 2; any other value (from an import) is kept exactly and shown as it is | `1` |
| | `hidden` | config | Boolean | false |
| Question | `text`, `explanation` | copies | Text | - / empty |
| Answer | `text` | copies | Text | Step default |
| | `weight` | config | A positive number: the answer's weight, kept also when it has no effect yet; a new effect starts with it | The step's default weight, 1 for a custom answer |
| | `step` | config | An answer step; **absent means a custom answer** | Absent |
| Axis | `name`, `description` | copies | Text | - / empty |
| | `groupLead` | config | Boolean: "Ta oś nazywa grupę" | false |

**Derived, never stored:** validation items and counts; the question's answer type (scale when every answer has a `step`, custom otherwise); which orientation kinds are empty.

## Interface
| Direction | Name | Shape | Notes |
|---|---|---|---|
| In/Out | Quiz draft | The document above, as JSON | The one format of the store, files, the importer and later the API |
| Out | Draft operations | Pure functions draft -> draft | Every screen edits through them |
| Out | Validation | Draft -> list of `{ code, tab, entityId, key, message }` | See [editor shell](./editor-shell.md) |
| In | Migrations | One function per step `vN -> vN+1` | Run on load and import |

## Behaviour

### Writing
| Case | Behaviour |
|---|---|
| A key is written that its table does not know | Refused in the operation; development builds log it |
| A known key is written with a value its table refuses | Refused; the field shows its error |
| A document is loaded with an unknown key | Kept as it is and written back unchanged (forward compatible); development builds list it |
| An orientation is removed | Removed from every answer's effects, every axis side, every module's `orientationIds` and every `linkedOrientationIds`, in the same operation |
| An axis is removed | Removed from every module's `axisIds` |
| A category is removed | Its questions and axes get `categoryId` null; the questions stay |
| A question is duplicated | New ids for it and its answers; effects copied |
| An axis kind changes from compass to regular with more than one orientation on a side | The operation needs the orientation to keep per side; the screen asks |
| One weight is set on an answer | Its `weight` key and every effect of that answer take it |
| An effect is added to an answer | It starts with the answer's `weight` |
| An answer with effects is matched again to an orientation it already feeds | No duplicate effect |
| Positions after a move or delete | Renumbered from 0 without gaps |

### Versions
| Case | Behaviour |
|---|---|
| `schemaVersion` equals the app's | Loaded as is |
| Older | Every migration step runs in order; the result is validated; the next save writes the new version |
| Newer than the app knows | Opened read-only with a message; never saved over |
| Missing or not an integer | Refused as not a quiz draft |

## States and lifecycle
| State | Condition | What is possible in it |
|---|---|---|
| draft | New, imported, copied, withdrawn | Every edit |
| in_review | Sent for review | Read and withdraw only |
| approved | Set by the API after review (integration) | Read only in v1 |

## Rules and constraints
- Ids are lower-case UUID v4, generated by the client, and never reused within a draft. Asset ids are never shared between drafts: a draft created from another gets new asset ids.
- An imported draft keeps the API's ids, so it can be matched back on integration.
- No text is ever stored packed inside another text. Packed texts of old quizzes are unpacked into keys on import.
- Not supported: several answers per question, a neutral scale step, nested structures inside `config`.

## Invalid and edge input
| Input | Behaviour |
|---|---|
| A reference to an id the draft does not have | Dropped on load, listed in development builds |
| Two entities with the same id | The document is refused as invalid |
| A copy in a language outside `supported` | Kept, not shown; dropped when the language is removed |
| A regular axis with two orientations on a side (from a file) | Loaded; flagged by validation until fixed |
| A weight of zero or below, or not a number | Refused on load, flagged; a positive weight outside the editor's presets is kept exactly |
| Duplicated positions | Renumbered by array order on load |

## Failure modes
| Failure | Behaviour |
|---|---|
| A migration throws | The draft opens read-only with the error; the stored copy is untouched |
| A file is not JSON or not a draft | Import refused with the reason; nothing is stored |

## Non-functional
- 500 questions, 12 answers each, 100 orientations: every operation and validation run under 16 ms on a mid-range phone.
- A draft of that size serialises to under 2 MB without images.

## Back-end requirements (integration)
What the API must hold so a draft round-trips. None of these block the editor before integration; each becomes an API task when integration is planned.

| # | Requirement | Today |
|---|---|---|
| BR-01 | Creators create quizzes, which start as community drafts they own | Planned in the API repo (creators create surveys) |
| BR-02 | Read and write a whole draft in every language with a revision, atomically, for quizzes that have no answers yet | Per-entity writes, one language per read; no orientation or category writes after creation |
| BR-03 | Open `config` and `copies` lists on orientation, category, question, answer and axis, as result sections already have | Fixed columns; extra properties only as packed text |
| BR-04 | Orientation kind as an open string or the nine values | Four values |
| BR-05 | `position` on every ordered entity | None outside result sections |
| BR-06 | Axis `categoryId` and sides with the limit of the axis kind; translatable name and description | Category and group lead packed in the name; no update |
| BR-07 | Answer effects with a weight per orientation | One weight and a list of orientation ids |
| BR-08 | Assets: upload, resize, strip metadata, return a URL | URLs only |
| BR-09 | The submit check with the same rule codes as the client validation | None |
| BR-10 | An owner deletes a draft | None |
| BR-11 | A review queue, and who may approve | Status on the admin list; admin only |
| BR-12 | Copy a quiz into a new draft | None |
| BR-13 | Limits on questions, answers, orientations, axes, categories | Result sections only (50) |
| BR-14 | A new version of an approved quiz, while the approved one keeps serving | Not built |

## Dependencies
- Relies on: [universal orientation](./universal-orientation.md) (the app's orientation), [answer model](./answer-model.md) (scale and custom answers), the results configuration record.
- Relied on by: every editor spec and [local drafts](./local-drafts.md).
