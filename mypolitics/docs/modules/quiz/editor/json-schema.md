# JSON schema

> The quiz draft: one versioned, extensible document every part of the editor reads and writes.

**Decision:** **🟢 GO**

## Context
A quiz in the editor is one document, the **quiz draft**. The editor screens, the [local drafts](./local-drafts.md) store, file export and import, the importer of quizzes from the public API, "Wypróbuj", and later the API and [LLM authoring](./llm-authoring.md) all read and write this one shape.

**The rule.** A field exists only where something generic depends on it:

- identity
- order
- kind
- relations: which orientation an answer feeds, which orientations sit on an axis, which axes a module shows

Everything else is a key in one of two plain lists, checked on the client by one table per entity and kind:

| List | Shape | Holds |
|---|---|---|
| `config` | `{ key, value }` - a string, a number or a boolean | Settings and flags |
| `copies` | `{ key, lang, value }` - one text in one language | Every text |

This is the [result modules record](../results/modules/README.md) applied to every entity of a quiz.

```mermaid
classDiagram
    class QuizDraft {
      schemaVersion
      id
      revision
      status
      source
      languages
      config[]
      copies[]
      assets[]
    }
    class Orientation {
      id
      kind
      position
      linkedOrientationIds[]
      config[]
      copies[]
    }
    class Category {
      id
      position
      config[]
      copies[]
    }
    class Question {
      id
      kind
      position
      categoryId
      config[]
      copies[]
    }
    class Answer {
      id
      position
      effects[]
      config[]
      copies[]
    }
    class Axis {
      id
      kind
      position
      categoryId
      sides.start[]
      sides.end[]
      config[]
      copies[]
    }
    class ResultModule {
      id
      type
      position
      column
      orientationIds[]
      axisIds[]
      config[]
      copies[]
    }
    QuizDraft *-- Orientation
    QuizDraft *-- Category
    QuizDraft *-- Question
    Question *-- Answer
    QuizDraft *-- Axis
    QuizDraft *-- ResultModule
    Answer ..> Orientation : effects (orientation, weight)
    Axis ..> Orientation : sides
    Axis ..> Category
    Question ..> Category
    ResultModule ..> Orientation
    ResultModule ..> Axis
```

One orientation, as stored:

```json
{
  "id": "5f0c2a8e-1d7b-4c3e-9a51-0b6f4e2d9c11",
  "kind": "idea",
  "position": 3,
  "linkedOrientationIds": [],
  "config": [
    { "key": "color", "value": "#4E8EAC" },
    { "key": "avatar.style", "value": "05" },
    { "key": "avatar.symbol", "value": "coin" },
    { "key": "website", "value": "https://example.org" }
  ],
  "copies": [
    { "key": "name", "lang": "pl", "value": "Niskie podatki" },
    { "key": "description", "lang": "pl", "value": "Mniejsze podatki lokalne, nawet kosztem inwestycji." }
  ]
}
```

One answer on the agreement scale, feeding one orientation with weight 2:

```json
{
  "id": "a1d2c3b4-0e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "position": 0,
  "effects": [{ "orientationId": "5f0c2a8e-1d7b-4c3e-9a51-0b6f4e2d9c11", "weight": 2 }],
  "config": [{ "key": "step", "value": "agree_strongly" }, { "key": "weight", "value": 2 }],
  "copies": [{ "key": "text", "lang": "pl", "value": "Zdecydowanie się zgadzam" }]
}
```

**Kinds are rows in a table, never code paths in the schema:**

| Table | Rows today | What a row says |
|---|---|---|
| Orientation kinds | organisation, idea, identity, value, style, character, place, pole, other | Label, plural, icon, glossary entry, keys it reads |
| Axis kinds | regular (one orientation per side), compass horizontal, compass vertical (many per side) | Side labels, how many orientations a side takes, icon |
| Question kinds | single choice | Which answer keys apply |
| Answer steps | agree strongly, agree, disagree, disagree strongly | Icon, default text, default weight |
| Result module types | the eight of the [result modules](../results/modules/README.md) | Already a table in the app |

**The scale and custom answers.** An answer either has a `step` from the four of the agreement scale, or it has no step and is a **custom answer**, drawn with the "~" icon. There is no neutral step: "~" is not a middle of the scale, it says "not a scale answer". A question whose every answer has a step is a scale question; any other question is a question with custom answers - see [answer model](../questionnaire/answer-model.md).

**What a new kind costs:**

| Change | Cost |
|---|---|
| A new orientation, axis, question or module kind | One row in its table, with an icon, a label and a glossary entry. No schema change, no migration |
| A new setting or text of an existing kind (a slogan, a feminine name `name.f`, an avatar part, a hidden flag) | One row in the entity's key table. Drafts saved before read it as the default |
| New behaviour the engine must understand (scoring several answers, a new relation) | Code in the operations, the scoring and the mapping. A new relation adds a field and a migration step |
| A list of structured items inside one entity | Does not fit a key list. It is flattened into keys, as the compass names already are (`label.topLeftModerate`), or it becomes a field with a migration. This is where the approach stops |

**Versioning.** The document carries `schemaVersion`. Each change of the shape ships with a migration step that runs on every load and every import, so a draft saved months ago still opens. A draft newer than the app opens read-only.

## Opportunity
- One shape for the editor, the files people pass around, the API importer and later the API and LLM authoring - nothing is translated twice.
- New kinds of orientations, axes and modules are a row in a table, which is exactly what an editor that creators use for any topic needs.
- Validation, forms and glossary entries come from the same tables, so a new setting cannot appear in one place and be missing in another.
- Designed from what the editor needs, the model tells the API what it has to hold, instead of the editor inheriting today's columns and packed texts.

## Risk
- Open key lists hide typos; only the client tables stand between a misspelt key and silent data. The tables must validate every write.
- A model designed away from the API may not map back. The importer of live quizzes has to round-trip them from the start, so the gap is visible early.
- Every migration is a promise that old files still open; skipping one breaks every draft saved before it.
- Per-orientation weights exist in the model while the interface sets one weight per answer, so the API will be asked for more than the first version of the interface uses.

## Decision
GO, as approved by the owner on 2026-12-05: a field only for identity, order, kind and relations, everything else in `config` and `copies`; versioned from the first release; answer weights stored per orientation, set as one weight per answer in the first version of the interface; no neutral scale step - an answer without a step is a custom answer.
