# Base configuration

> Podstawy: the description, axes, images and languages of a quiz.

**Decision:** **🟢 GO**

Design: [Podstawy](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-196439), [New axis from the outline](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-200082), [Dropping on an axis](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-197786)

## Context
![Podstawy on a computer](../../../../assets/editor-base-configuration.png)

Podstawy is the first tab:

- **Opis** - a visual text editor (bold, italic, link, list). Markdown is only how it is stored; the author never sees it.
- **Osie** - every axis is drawn as a real axis. The two ends of its track are the places where orientations go.
  - A **regular axis** has exactly one orientation at each end.
  - A **compass axis** (horizontal or vertical in the compass) can stack several at each end, under the labels Lewa / Prawa strona or Dół / Góra.
  - The head of an axis holds its title (edited in place), its category (whose menu holds "Ta oś nazywa grupę"), its type as three icons, and delete.
  - The last item is an **outline axis**: typing a title, picking a type or dropping an orientation on one of its ends creates a new axis.
  - Axes are reordered by dragging.
- **Obrazy** - an optional banner (JPG or PNG, 1200 × 630, up to 2 MB) and logo (512 × 512). The requirements sit inside the drop field.
- **Języki** - the languages of the quiz and the main one.
- **Orientations** - the [orientation pool](./orientations.md) sits in the side panel. On a phone, a tap on an axis end opens the picker instead of dragging.

## Opportunity
- An axis that looks like the bar the taker will see makes it obvious what goes where.
- Creating by doing (the outline axis) removes the "Nowa" buttons and the separate axis editor of the earlier designs.
- Group leads and categories as proper settings of an axis replace the texts packed into an axis name today.

## Risk
- Switching an axis from a compass type to a regular one has to drop all but one orientation per side, and that loss must be asked about, not silent.
- Icon-only axis types can be cryptic for new authors. The fallback is an icon with a label.
- The first version edits one language. A second language added in the list has no translation screen yet.

## Decision
GO, as approved by the owner on 2026-12-05:

- The three typed axes stay: regular, horizontal in the compass, vertical in the compass.
- "Ta oś nazywa grupę" is a setting of the axis, and the group is the axis's category.
- The model is multi-language, while the first version edits the main language only.
