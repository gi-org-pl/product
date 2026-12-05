# Editor shell

> Technical specification of the frame around the editor's tabs: header, tabs, save status, the list of what is left to do, the glossary, start, "Wypróbuj", sending and withdrawing, and the list of drafts.

Docs: [Editor shell](../../docs/modules/quiz/editor/editor-shell.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-194613)

![The shell with the list of what is left to do](../../assets/editor-shell.png)

## Kind
Front-end

## Scope
Everything around the three tabs, on a computer and on a 390 px phone. The tabs themselves are in [base configuration](./base-configuration.md), [questions and matching](./questions-and-matching.md) and [result modules editor](./result-modules-editor.md); the data in [JSON schema](./json-schema.md) and [local drafts](./local-drafts.md).

Not covered:

- "Z pomocą AI" - [LLM authoring](../../docs/modules/quiz/editor/llm-authoring.md).
- Sign-in, the review queue and a real review - integration.

## Data
| Input | Data | Meaning | Rules |
|---|---|---|---|
| Draft | A quiz draft | The quiz being edited | From the store |
| Save status | saving, saved, failed, conflict | The last save | From the draft provider |
| Validation | List of items | What is left to do | Derived from the draft |

## Behaviour

### Header and tabs
| Case | Behaviour |
|---|---|
| Title is clicked (pencil) | Becomes an input in place; Enter or blur saves, Escape restores |
| Title empty | "Bez tytułu" shown; the item "Wpisz tytuł" is listed |
| Save status | "Szkic · zapisano", "Zapisywanie…", "Nie zapisano - Ponów" with retry and export |
| Tabs | Podstawy, Pytania, Wyniki with a neutral count of their items; the active tab joins the sheet; the tab is in the address (`?tab=`) |
| Phone | One compact row (title, Wypróbuj), a status line with "Do uzupełnienia n", the send button in a bottom bar; the language is chosen in Podstawy only |
| Draft only in this browser | A short notice under the header, closable for the session |

### Do uzupełnienia
Items are computed from the draft on every change. Each item has a code, a tab, the entity and a message; clicking it opens that tab, scrolls to the entity and focuses the field.

| Code | When | Message |
|---|---|---|
| `quiz.title` | No title in the default language | Wpisz tytuł quizu |
| `orientations.none` | No orientation | Dodaj orientację |
| `questions.few` | Fewer than 3 questions | Dodaj pytania (min. 3) |
| `question.text` | A question with no text | Wpisz treść pytania |
| `question.answers` | A question with fewer than 2 answers | Dodaj odpowiedzi |
| `answer.text` | An answer whose text in the default language is empty after trimming (the questionnaire drops blank answers) | Wpisz treść odpowiedzi |
| `question.unmatched` | No answer of a question has an effect | Żadna odpowiedź nie wpływa na wynik |
| `axis.side` | A regular axis without exactly one orientation per side, or a compass axis with an empty side | Uzupełnij oś |
| `modules.none` | No result module | Dodaj moduł wyników |
| `header.orientations` | The header module points at no orientation | Wskaż orientacje w nagłówku |
| `module.references` | A module lacks what its type needs: ranking, archetype or traits without orientations; single axis without its orientation; double axis without its axis; axis set without an axis; compass without both its X and Y axis. Also after the axis or orientation it used was deleted | Uzupełnij moduł „{type}” |
| `limit.*` | Over a soft limit: 500 questions, 12 answers, 100 orientations, 20 axes, 30 categories, 50 modules, 120 characters of title | Warning only, does not block sending |

| Case | Behaviour |
|---|---|
| An empty quiz | Counts are neutral, never red; red is only a field's own error |
| No blocking items | "Gotowe do wysłania"; the send button is enabled |
| Blocking items | The send button is disabled with "Uzupełnij n rzeczy" beside it |

### Glossary
| Case | Behaviour |
|---|---|
| A term (dotted underline and book icon) is clicked | The glossary opens on its entry |
| "Słowniczek" in the header | The glossary opens on the full list |
| Search | Filters entries by term and text |
| Closed | Focus returns to what opened it |
| Phone | The glossary is a full page |

Entries: Orientacje, Typ orientacji, Osie, Bieguny, Symbol, Awatar, Języki quizu, Znaczenie kategorii, Waga odpowiedzi, Dopasowanie, moduł, and the result module types.

### Start
| Case | Behaviour |
|---|---|
| "Samodzielnie" | An empty draft with every tab in its empty state, opened on Podstawy |
| "Z innego quizu" | The source is one of the local drafts, the sample quiz, or (development builds) a public quiz. The author ticks the parts to copy: Pytania (with a separate line to pick questions), Kategorie, Orientacje, Osie, Moduły wyników |
| "Z pliku" | A `.json` file or pasted text, through import |
| Summary | One order in every mode: Pytania, Kategorie, Orientacje, Osie, Moduły wyników, Język |
| "Utwórz szkic" | Creates the draft and opens it |
| Copying questions without their orientations | Their effects are dropped; validation lists the unmatched questions |

### Wypróbuj
| Case | Behaviour |
|---|---|
| Opened | The questionnaire runs on the draft mapped to the app's types, in the default language, with the "Nieopublikowany" badge |
| Finished | The result screen computed in the app from the answers; nothing is sent or stored |
| Closed | Back to the tab it was opened from |
| The draft has blocking items | Opens anyway; questions without text are skipped |

### Sending and withdrawing
| Case | Behaviour |
|---|---|
| "Wyślij do sprawdzenia" | A confirm modal listing what is checked (content rules, answerable questions, a result that finishes) and saying the quiz can be withdrawn |
| Confirmed | The pending autosave is flushed and awaited, then the review is requested with that revision ([local drafts](./local-drafts.md), "Sending for review"); a failed save or a conflict keeps the draft editable. On success: status `in_review`; the editor is read-only under the banner "Quiz czeka na sprawdzenie" with "Wycofaj, aby edytować" |
| "Wycofaj" | A confirm modal; then status `draft` |
| A review note exists | Shown above the tabs until the next send |
| Before integration | The status changes locally only; the modal says that sending to reviewers comes with accounts |

### Moje quizy
| Case | Behaviour |
|---|---|
| Opened | Local drafts, newest first: title, status, last change, counts |
| Actions | Open, duplicate, export, delete (confirm modal); "Nowy quiz" leads to start; import a file |
| No drafts | An empty state leading to start |

The layout of this list waits for its design.

### Deleting anything
Every delete uses one confirm modal: what will be removed and where it is used, then "Anuluj" and "Usuń". There is no slide-to-delete.

## States and lifecycle
| State | Condition | What is possible in it |
|---|---|---|
| Loading | The store is reading | Skeleton of the shell |
| Editing | Status `draft` | Everything |
| Waiting for review | Status `in_review` | Read, Wypróbuj, export, withdraw |
| Read-only | A newer schema, or a failed migration | Read and export |
| Not found | No draft with that id | A message and a link to Moje quizy |

## Rules and constraints
- Routes: `/editor` (the list of the author's quizzes), `/editor/new`, `/editor/{draftId}`, `/editor/{draftId}/try`. All behind the editor flag, all `noindex`. English paths, decided by the owner on 2026-12-05.
- Leaving with an unsaved change asks first.

## Failure modes
| Failure | Behaviour |
|---|---|
| Save fails | Status "Nie zapisano" with retry and export of the version in memory; editing continues in memory |
| Save conflict | A modal: reload the stored draft, or first export this tab's version from memory |

## Non-functional
- Keyboard: every action reachable, tabs as a tab list, modals trap focus.
- Close buttons are 40 px with a 24 px glyph; remove inside a pill 32 px with a 20 px glyph.
- Works from 390 px wide without horizontal scroll.

## Dependencies
- Relies on: [JSON schema](./json-schema.md), [local drafts](./local-drafts.md), the questionnaire and the result screen.
- Relied on by: every editor tab.
