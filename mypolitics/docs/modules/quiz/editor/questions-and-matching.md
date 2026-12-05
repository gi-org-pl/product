# Questions and matching

> Questions, answers, the agreement scale, weights, matching answers to orientations, and categories.

**Decision:** **🟢 GO**

Design: [Pytania](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-248081), [Answers and weight](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-248644), [Kategorie](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-254662)

## Context
![Pytania with an open question](../../../../assets/editor-questions-and-matching.png)

**The Pytania tab:**

- a search
- category chips with counts
- the question list, reordered by dragging
- the orientation pool on the side
- the last item is an **outline question** ("Wpisz treść nowego pytania"), and an empty quiz starts from it

**A question card** has:

- its number and category
- a menu with Duplikuj, Przenieś do kategorii and Usuń
- an error bar directly under its top row
- three sub-tabs: Odpowiedzi, Dopasowanie and Opis (the explanation shown to the taker)

**Answers:**

- An answer is either a **scale answer** or a **custom answer**:
  - a scale answer is one of four steps: zdecydowanie się zgadzam, zgadzam się, nie zgadzam się, zdecydowanie się nie zgadzam
  - a custom answer has no step and shows the "~" icon
- There is no neutral step. "~" marks an answer outside the scale, not its middle.
- "Dodaj skalę zgadzam się / nie zgadzam" adds the four steps at once.
- A question is a scale question when every answer has a step.
- **Waga** sets how much an answer counts: ×1, ×2, ×3 or ×4, from a menu that floats over the list.
- A question takes one answer from the taker. Questions with several answers are not supported - see [answer model](../questionnaire/answer-model.md).

**Matching (Dopasowanie):**

- Each answer has a slot of orientations it supports, filled by dragging from the pool or with the picker.
- An answer with no orientation is valid and says "Nie wpływa na wynik". A question is flagged only when none of its answers is matched.
- One weight is set per answer and applies to every orientation the answer feeds. The model can hold a weight per orientation for later - see [JSON schema](./json-schema.md).

**Kategorie** - a side panel on a computer, a full-screen sheet on a phone. Each category has:

- a name and its question count
- a visibility eye: a hidden category is not offered in category select and not shown on its questions, but still counts in the result
- its importance: ¼×, ⅔×, 1× or 2×
- delete

A quiz may have one category; it then behaves as if it had none.

## Opportunity
- Named pills on answers replace the anonymous coloured dots that reviewers could not read.
- Two clearly different scales - answer weight and category importance - end the confusion of one icon meaning both.
- Custom answers make non-political quizzes and quizzes with many options possible in the same editor.

## Risk
- Weights and matching are the scoring model; a confident-looking interface can still produce a meaningless result, which is what "Wypróbuj" and review are for.
- Hidden categories change what a taker can choose without changing scoring, which needs explaining in the glossary.
- Per-orientation weights stored but not shown can surprise anyone reading a file by hand.

## Decision
GO, as approved by the owner on 2026-12-05:

- answer weight ×1 to ×4, one per answer
- category importance ¼×, ⅔×, 1×, 2×
- the four scale steps and custom answers marked "~", with no neutral step
- one answer per question
- hidden categories still count
- one category allowed
