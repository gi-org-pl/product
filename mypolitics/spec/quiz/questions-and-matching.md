# Questions and matching

> Technical specification of the Pytania tab: question cards, answers and the scale, weights, matching answers to orientations, and categories.

Docs: [Questions and matching](../../docs/modules/quiz/editor/questions-and-matching.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-248081)

![Pytania with an open question](../../assets/editor-questions-and-matching.png)

## Kind
Front-end

## Scope
The Pytania tab on a computer and a phone, and the Kategorie panel. Not covered: what a taker sees ([answer model](./answer-model.md)), the pool and picker ([orientations](./orientations.md)).

## Data
| Input | Data | Rules |
|---|---|---|
| Questions | Question entities with answers | Ordered by position |
| Answer `step` | One of four steps, or absent | Absent = custom answer |
| Answer `weight` and effects | The answer's weight, and `{ orientationId, weight }` per orientation | One weight per answer in this version; it survives with no orientation matched |
| Categories | Category entities | `importance`, `hidden` |

## Behaviour

### List
| Case | Behaviour |
|---|---|
| Search | Filters by question text |
| Category chips | "Wszystkie n" and one chip per category with its count; filter the list |
| Reorder | Drag by the grip (6 dots) or keyboard; changes position |
| Outline question | Always last: "Pytanie n", a dashed "Kategoria", "Wpisz treść nowego pytania". Typing creates the question in the filtered category, if any |
| Empty quiz | Only the outline question |

### Question card
| Case | Behaviour |
|---|---|
| Collapsed | "Pytanie n", the category pill, ⋯, the text |
| Expanded (one at a time) | Sub-tabs Odpowiedzi, Dopasowanie, Opis; active tab bold with a 2 px underline |
| ⋯ menu | Duplikuj, Przenieś do kategorii, Usuń (shared confirm modal) |
| Card has items in "Do uzupełnienia" | The error bar sits directly under the top row; the card has a red outline only for its own error |
| Opis | The explanation shown to the taker, plain text |

### Answers (Odpowiedzi)
| Case | Behaviour |
|---|---|
| Row | Grip, step icon, text, "Waga ×n" pill |
| Step icon clicked | A row of five choices: the four steps and "~" (custom answer). Picking "~" removes the step |
| "Dodaj skalę zgadzam się / nie zgadzam" | Adds the four steps with their default texts and weights (2, 1, 1, 2), skipping steps the question already has |
| "Dodaj odpowiedź" | A new custom answer at the bottom |
| Waga | A menu floating over the list, ×1 ×2 ×3 ×4, aligned under the pill; no layout shift. Sets the answer's `weight`, also on an unmatched answer |
| An imported weight outside the presets (e.g. ×6) | The pill shows it as it is; picking a preset replaces it |
| Two answers with the same step | Allowed; flagged as a warning on the second |
| Question type | Not chosen: a question whose answers all have a step is a scale question, otherwise a question with custom answers. There is no multiple-choice switch |

### Matching (Dopasowanie)
| Case | Behaviour |
|---|---|
| Each answer | Its text, its weight, and a slot of orientations |
| A pill dropped on an answer with orientations | The whole answer block highlights; the pill is added |
| Answer without orientations | "Nie wpływa na wynik" under it; valid |
| No answer of the question matched | The card's error bar "Żadna odpowiedź nie wpływa na wynik" |
| Phone | "+" opens the picker sheet for that answer |
| An answer whose effects carry different weights (imported) | The pill shows the weight; changing the answer's weight sets all of them |

### Kategorie
| Case | Behaviour |
|---|---|
| Opened ("Kategorie" button) | A side panel on a computer, a full-screen sheet on a phone |
| Row | Name (input), "? n" question count, eye (visible / hidden), delete, "Znaczenie kategorii" ¼× ⅔× 1× 2× |
| Hidden | Not offered to the taker in category select and not shown on its questions; still counts in the result |
| Delete | Confirm modal; questions and axes of the category become uncategorised |
| "Dodaj kategorię" | A new category at the end |
| One category | Allowed; behaves as no category for the taker |

## Invalid and edge input
| Input | Behaviour |
|---|---|
| More than 12 answers | Soft limit warning |
| An empty answer text | Flagged on the row |
| A very long question | Wraps; no limit beyond the soft limits |

## Non-functional
- 500 questions stay smooth: only the expanded card renders its sub-tabs.
- Every drag has a tap or keyboard path.

## Dependencies
- Relies on: [orientations](./orientations.md), [JSON schema](./json-schema.md), [answer model](./answer-model.md), [editor shell](./editor-shell.md).
