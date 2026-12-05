# Orientations

> The orientation pool, the nine kinds and the orientation form.

**Decision:** **🟢 GO**

Design: [New orientation](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-284169), [Components: orientations, axes, glossary](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-294170)

## Context
![The orientation form](../../../../assets/editor-orientations.png)

An orientation is anything a quiz scores - see the [glossary](../../../concept/glossary.md). In the editor it appears in three places, always as the same pill (avatar and name):

- **The pool** - the side panel of Podstawy and Pytania. It has a search, "+ Nowa", and groups by kind with counts. Kinds with no orientation are hidden.
- **A slot** - an answer, an axis end, a result module. A slot holds pills plus an empty "+ Orientacja" place. It accepts a dropped pill or opens the **picker**.
- **The picker** - search, a filter by kind, rows with checkboxes, "Gotowe (n)". It is a popover on a computer and a bottom sheet on a phone. On a regular axis end it picks a single orientation and closes.

**The nine kinds** use civic wording. Each has its own icon:

| Kind | Plural | Icon |
|---|---|---|
| Organizacja | Organizacje | office building |
| Idea | Idee | bulb |
| Tożsamość | Tożsamości | person |
| Wartość | Wartości | heart |
| Styl | Style | sparkle |
| Postać | Postacie | star |
| Miejsce | Miejsca | map pin |
| Biegun | Bieguny | two dots on a line |
| Inne | Inne | three dots |

A candidate is a **Postać**. Parties and committees are **Organizacje**.

**The form** (desktop: fields left, avatar right; phone: one column):

- Nazwa
- Typ
- Kolor (palette only)
- Krótki opis
- Długi opis
- Strona internetowa
- the [avatar](./avatar-generator.md)

Gendered forms of the name and image, a slogan and "hidden" are kept in the model, so imported quizzes keep them, but the first version does not edit them. Deleting an orientation says what it is removed from.

## Opportunity
- One pill, one slot and one picker everywhere: one thing to learn and one thing to build.
- Kinds as a table make a non-political quiz (styles, places, characters) as natural as a political one.
- Hiding empty kinds keeps a small quiz's lists short.

## Risk
- Nine kinds are more than most quizzes need; a wrong kind changes nothing in scoring but changes how the result screen selects orientations.
- Moving candidates from Organizacja to Postać changes which orientations a ranking of "parties" selects; the result module rules have to follow.
- A palette-only colour can run out in large quizzes.

## Decision
GO, as approved by the owner on 2026-12-05:

- nine kinds, as a table
- candidate = Postać
- the form fields above
- no upload of an orientation's own logo or photo in the first version
- colour from the palette only
