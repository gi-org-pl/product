# Editor shell

> The frame around the tabs: starting a quiz, the glossary, what is left to do, trying a quiz and sending it.

**Decision:** **🟢 GO**

Design: [Szkielet](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-194613), [Do uzupełnienia](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-260487), [Start](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-194689)

## Context
![The shell with the list of what is left to do](../../../../assets/editor-shell.png)

The shell is the same on every tab:

- **Header** - the title, edited in place; the save status ("Szkic · zapisano"); **Słowniczek**; **Wypróbuj**; **Do uzupełnienia** with its count; **Wyślij do sprawdzenia**, disabled with the reason next to it until nothing is left to do.
- **Tabs** - Podstawy, Pytania, Wyniki, each with a neutral to-do count. Red is kept for a real error on a field.
- **On a phone** - one compact row with the title and Wypróbuj, a status line, and the send button in a bottom bar.

Around it:

- **Start** - three ways in: **Samodzielnie** (an empty quiz with empty states everywhere), **Z innego quizu** (a local draft, the sample quiz, or an imported public quiz, choosing the parts to copy), **Z pliku** (a draft file). "Z pomocą AI" waits for [LLM authoring](./llm-authoring.md).
- **Do uzupełnienia** - every gap is an item that jumps to its place: a question with no text, a question none of whose answers is matched, an axis with an empty end, no result module. The list is computed from the draft, never stored.
- **Słowniczek** - the one help pattern. A term looks the same everywhere (dotted underline and a book icon), opens the glossary on its entry, and the glossary has search.
- **Wypróbuj** - the quiz runs as a taker sees it, and the result screen is computed in the app with the existing result code. It is marked "Nieopublikowany" and nothing is sent.
- **Sending and withdrawing** - "Wyślij do sprawdzenia" lists what is checked, then the editor turns read-only under the banner "Quiz czeka na sprawdzenie", with "Wycofaj, aby edytować".
- **Moje quizy** - the list of one's drafts with their status: open, duplicate, export, import, delete. Its design is still to be drawn.

## Opportunity
- One place to see what is missing turns a large editor into a checklist a first-time creator can finish.
- Trying the quiz with the real result screen is the fastest way to see whether weights and matching say what the author meant.
- One glossary instead of a hundred "i" buttons keeps the language consistent and the screens calm.

## Risk
- A list of gaps can feel like errors from the first minute of an empty quiz; it must read as a to-do list.
- The result in "Wypróbuj" is computed in the app, while production results come from the calculator; the two must agree.
- Without the API, "sending" reaches nobody yet, and the interface must not suggest otherwise.

## Decision
GO, as approved by the owner on 2026-12-05. The rules for "ready to send" are:

- a title
- at least one orientation
- at least three questions
- each question has at least two answers, and at least one of them is matched
- every regular axis has one orientation on each side
- at least one result module
- a result header that names its orientations, and every other module points at what its type needs (its orientations or axes)

Soft limits: 500 questions, 12 answers per question, 100 orientations, 20 axes, 30 categories, 50 modules, a title of 120 characters. Deleting is a plain button in a confirm modal.
