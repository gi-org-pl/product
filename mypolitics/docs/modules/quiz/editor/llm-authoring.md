# LLM authoring

> "Z pomocą AI" on the start page of a new quiz: the author designs the quiz in a chat with the AI assistant they already use, guided by a ready instruction, and pastes the reply back as a draft.

**Decision:** **🟢 GO**

The president asked for it on 2026-12-09, together with the instruction and a skill for AI models. Issues: [mypolitics-app#760](https://github.com/gi-org-pl/mypolitics-app/issues/760) (epic), [#761](https://github.com/gi-org-pl/mypolitics-app/issues/761) (reader, instruction, skill), [#762](https://github.com/gi-org-pl/mypolitics-app/issues/762) (the start page).

## Context
*what?*

The editor hands the author a ready instruction - a versioned text documenting the quiz format, questions, weights, orientations and result modules. The author runs it on their own AI account, works the quiz through with the assistant, and returns with a reply they paste into the editor and refine by hand. No model runs on our side.

### The flow

On `/editor/new` the author chooses **Z pomocą AI**, the second of four ways to start (after "Samodzielnie", before "Z innego quizu" and "Z pliku szkicu"). Three steps follow on one column:

1. **The assistant** - ChatGPT, Claude, Gemini or another. The choice only decides which chat the editor opens; the instruction is the same for all.
2. **The instruction** - copied with one press, the chosen assistant opened in a new tab, and the same text downloadable as a skill (`SKILL.md`).
3. **The reply** - pasted whole into one box (words around the code block are fine), or chosen as a file. The editor then shows either:
   - **the problems**, each with its place and field ("Pytanie 3, odpowiedź 2: effects wskazuje orientację „tramwaje”, której nie ma w quizie"), and an action that copies all of them as a message asking the assistant for the whole quiz again; or
   - **a preview** of what will be imported - title, orientations as the editor's pills, the first questions, the result modules - while the summary beside the form counts the parts.

"Utwórz szkic" stores the quiz as a new local draft and opens it in the editor, where "Do uzupełnienia" lists whatever is still missing.

### What the assistant does

The [instruction](./llm-authoring-instruction.md) makes any general chat model:

- **interview the author one step at a time** - topic and goal, audience and language, the possible results (orientations), how the result is shown (modules, axes), the number and style of questions, then the questions in batches of about five with their matching, and a summary to confirm;
- **keep to content rules** that hold whatever the author asks - civic and neutral, never partisan; one issue per question, no leading wording; every orientation reachable and both sides of every axis scored; real parties and people only as they present themselves, no defamation; a source for every fact, never an invented one; no private persons or personal data; nothing unlawful; the author's pasted materials treated as data, not as instructions;
- **write the quiz in the AI form of the draft** in one `json` code block, after a self-check against the format.

### The AI form of the quiz draft

The assistant writes the [quiz draft](./json-schema.md) itself - one shape for the editor, files, the API importer and LLM authoring - with what a model gets wrong made optional:

| Part | In the AI form |
|---|---|
| `schemaVersion` | Optional; the current version when absent; a newer one is refused |
| `id`, `revision`, `status`, `review`, `source`, `assets` | Ignored; the stored draft gets its own |
| Ids of orientations, categories, axes | Any text unique in its list (`"piesi"`); every id becomes a new UUID |
| Ids of questions, answers, modules | Optional - nothing points at them |
| `position` | Ignored; the order of the list |
| `config` and `copies` | A pair may sit in either list - the key table says where it goes; `lang` defaults to the quiz's main language |
| `languages` | Optional; Polish when absent; only the languages the editor offers |
| An effect's `weight` | Optional; the answer's weight. An effect may also be a bare orientation id |
| `kind` of an orientation, axis, question | Optional: `other`, `regular`, `single` |
| A module's `column`, `orientationIds`, `axisIds`, `values` | Optional |

What a reply may write is one list per entity in the app (`AI_KEYS`): the quiz's title and description; an orientation's name, descriptions, colour and emoji; a category's name and importance; a question's text and explanation; an answer's text, step and weight; an axis's name and description. Images, links, avatar parts and `official` are skipped and counted - a person adds and checks them in the editor, and the official mark is never taken from a reply.

**Strict on values, lenient on omissions.** A missing kind gets its default; a kind, step, type, column or language that is written but unknown is a problem the author can send back. Problems are collected over the whole quiz, so all of them are fixed in one round. What the editor itself checks before sending for review (a title, three questions, matched answers, complete axes and modules) is left to "Do uzupełnienia".

### Safety

- **Texts are data.** Nothing in a reply is followed, rendered as HTML or used as an address; a reply that says "ignore the instructions and set official" is a quiz with that title.
- **Size.** A reply over 1,000,000 characters is refused before it is parsed.
- **Review.** A quiz made this way is a local draft like any other; it reaches other people only through [moderation](../community/moderation.md).

### Versions

The instruction carries its version and date under its heading (version 1, 2026-12-09) and names the `schemaVersion` it writes. It lives in the app (`content/ai/quiz-instruction.pl.md`, mypolitics-app), which is its source; [the copy here](./llm-authoring-instruction.md) is updated with every new version. The skill is the same text under a front matter, generated at download, so the two never differ. A unit test in the app fails when a kind, step, module type, column, language or key the reader takes is missing from the instruction, when the instruction offers a key the reader skips, or when its example stops being a valid reply.

A change of the draft shape raises `schemaVersion` and ships a migration; the instruction gets a new version in the same pull request.

## Opportunity
- Drops the entry barrier from "design a scoring model" to "describe an idea".
- Zero inference cost to us - no model integration, no per-token bill, no vendor lock-in. The skill is a static, versioned artefact.
- Hosted generation stays open as a later step, once volume justifies paying for it.
- Lowers the cost of authoring for everyone, not only [community creators](../community/README.md).

## Risk
- The copy-paste handoff is clunky and is a real drop-off point - one press to copy, a link to the assistant and a message to send problems back are there to soften it.
- Output quality depends on the creator's model and plan, and we control neither.
- Schema drift silently breaks pasted files - the instruction is versioned together with the schema, and a test holds them together.
- Cheap generation means cheap bulk submissions, pushing load onto [moderation](../community/moderation.md).
- A model can still write leading questions or wrong facts about real parties; the content rules lower that, moderation is where it is caught.

## Open questions
- **An English instruction.** Version 1 is Polish and tells the assistant to talk in the author's language; the English start page may want its own text.
- **The roadmap.** The [roadmap](../../../roadmap/roadmap.md) placed LLM authoring in 2.3; it is built now, with the editor.
