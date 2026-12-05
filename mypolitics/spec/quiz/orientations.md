# Orientations

> Technical specification of the orientation pill, slot, picker and pool, the nine kinds, and the orientation form.

Docs: [Orientations](../../docs/modules/quiz/editor/orientations.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-294170)

![The orientation form](../../assets/editor-orientations.png)

## Kind
Front-end

## Scope
The parts every editor tab uses to show, place and pick orientations, and the form that creates and edits one. The avatar section of the form is specified in [avatar generator](./avatar-generator.md).

## Data
| Input | Data | Rules |
|---|---|---|
| Orientation | Entity of the draft | Name, kind, colour, avatar from its keys |
| Kind table | Nine kinds | See [JSON schema](./json-schema.md) |

## Behaviour

### Pill
| State | Behaviour |
|---|---|
| In the pool | Avatar, name, a grip and a raised bottom edge; draggable |
| In the side panel | Flat, with the grip only |
| In a target | Avatar, name and remove (32 px, 20 px glyph) |
| Dragged | Follows the pointer; a trace stays in the pool |
| Read-only | Avatar and name only |
| Long name | Truncated; the full name is the accessible name |

### Slot
| Case | Behaviour |
|---|---|
| Empty | A wide dashed pill "+ Orientacja" |
| With pills | The pills, then a compact dashed "+" circle |
| A pill is dragged over | 2 px dashed outline on a tinted fill |
| Single mode (regular axis end) | At most one pill; a drop replaces it |
| "+" clicked | The picker opens for this slot |

### Picker
| Case | Behaviour |
|---|---|
| Opened | The target's name, close, search, a filter by kind (kinds that have orientations only), rows of avatar, name and checkbox, "Gotowe (n)" |
| Multi mode | Rows toggle; "Gotowe" applies |
| Single mode | Radio rows; a click picks and closes; no "Gotowe" |
| Computer / phone | A popover / a bottom sheet |
| No orientations yet | An empty state with "+ Nowa orientacja" |

### Pool
| Case | Behaviour |
|---|---|
| Shown | "Orientacje" (a glossary term) with the count, "+ Nowa", search, then groups by kind with counts, collapsible |
| A kind with no orientations | Hidden in the pool and in filters |
| Search | Filters pills by name in every group |
| Reorder | Within a group, by drag; changes `position` |

### Form
| Field | Rules |
|---|---|
| Nazwa | Required |
| Typ | A select with the kind icon, all nine kinds (3 columns on a computer, 2 on a phone where shown as tiles) |
| Kolor | The palette only |
| Krótki opis | Optional |
| Długi opis | Optional |
| Strona internetowa | Optional, https only |
| Awatar | See [avatar generator](./avatar-generator.md) |

| Case | Behaviour |
|---|---|
| New | "Nowa orientacja", "Dodaj orientację" creates it at the end of its kind |
| Edit | The same form; changes apply on "Zapisz" |
| Keys the form does not show (`name.m`, `name.f`, `slogan`, `hidden`, `official`, `image*`) | Kept untouched by every edit except the one below |
| Nazwa is changed on an orientation with gendered forms (`name.m`, `name.f`, from an import) | Beside the field: "Ta orientacja ma formę męską i żeńską - nowa nazwa zastąpi obie". On "Zapisz" the new name is written to `name` and both forms are removed, so the taker sees the new name. Other edits keep the forms |
| Delete | The shared confirm modal lists where it is used (answers, axes, modules); confirmed, it is removed everywhere |
| Computer | Two columns: fields left, avatar right; fixed height, scrolling body, sticky header and footer |
| Phone | One column, full screen |

## Invalid and edge input
| Input | Behaviour |
|---|---|
| Two orientations with the same name | Allowed; the second gets a hint "Taka nazwa już jest" |
| An https address that does not resolve | Not checked |

## Non-functional
- One pill, slot and picker component everywhere: answers, axis ends, the result module settings and the axis drawer.
- Pickers and pills are keyboard and screen-reader operable.

## Dependencies
- Relies on: [JSON schema](./json-schema.md), [avatar generator](./avatar-generator.md), [universal orientation](./universal-orientation.md).
- Relied on by: [base configuration](./base-configuration.md), [questions and matching](./questions-and-matching.md), [result modules editor](./result-modules-editor.md).
