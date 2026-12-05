# Base configuration

> Technical specification of Podstawy: the description, the axes, the images and the languages of a quiz.

Docs: [Base configuration](../../docs/modules/quiz/editor/base-configuration.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-196439)

![Podstawy on a computer](../../assets/editor-base-configuration.png)

## Kind
Front-end

## Scope
The Podstawy tab on a computer and a phone: Opis, Osie (axis rows, the outline axis, dragging orientations onto axes, deleting an axis), Obrazy and Języki. The orientation pool in its side panel is specified in [orientations](./orientations.md).

## Data
| Input | Data | Rules |
|---|---|---|
| Quiz `description` | Markdown | Bold, italic, links (https only), bullet lists |
| Axes | Axis entities of the draft | Ordered by position |
| `image.banner`, `image.logo` | Asset references | Optional |
| `languages` | Default and supported | See Languages |

## Behaviour

### Opis
| Case | Behaviour |
|---|---|
| Typing and formatting | A visual editor: bold, italic, link, list. No Markdown is shown and there is no mode switch |
| Pasted rich text | Reduced to the four formats; anything else becomes plain text |
| A link that is not https | Refused at the link dialog |

### Axis row
| Case | Behaviour |
|---|---|
| Title | Edited in place (pencil; on focus a live input) |
| Category pill | A menu of the quiz's categories, "Bez kategorii", and the switch "Ta oś nazywa grupę" (`groupLead`) |
| Type | Three icons with tooltips: regular, horizontal in the compass, vertical in the compass |
| Delete | 40 px trash; the shared confirm modal lists the modules that use the axis |
| Track | Rounded track with a centre marker; its two ends are orientation slots |
| Regular axis end | One orientation. Empty: the wide "+ Orientacja" slot (desktop) or a round dashed "+" (phone). Filled: the pill with remove (desktop) or the round avatar (phone). The picker is single-select: a click picks and closes |
| Compass axis end | A stack of orientations under the end label (Lewa / Prawa strona; Dół / Góra on the vertical type); a "+" under the stack once the end has its first orientation |
| A pill is dropped on an end | Added there (a regular end replaces its orientation) |
| Phone end is tapped | The picker sheet opens; there the orientation is changed or removed |
| Type changed from compass to regular with more than one orientation at an end | A modal asks which orientation to keep at each end |
| Same orientation on both ends | Refused: the slot shows it cannot be dropped there |
| Reorder | Drag by the grip, or keyboard on the grip |

### Outline axis
| Case | Behaviour |
|---|---|
| Always the last item | Dashed title "Nowa oś", dimmed type icons, dashed track with two empty ends |
| A title is typed, a type picked or a pill dropped on an end | A new regular axis is created with that input, and a new outline appears below |

### Obrazy
| Case | Behaviour |
|---|---|
| Banner chosen or dropped | JPG or PNG, up to 2 MB, 1200 × 630; stored through the draft store |
| Logo | PNG, 512 × 512 |
| Wrong type, too large, wrong size | The field shows the error in place ("Podstawy - błąd obrazu"); nothing is stored |
| Remove | The asset is dropped from the draft |
| Phone | Fields stack at full width |

### Języki
| Case | Behaviour |
|---|---|
| List | Each language of the quiz, the default one marked "główny" |
| "Dodaj język" | Adds a language to `supported`; texts in it are empty and fall back to the default language in "Wypróbuj" |
| Removing a language | Confirm modal; its copies are dropped. The default language cannot be removed |
| Editing texts in another language | Not in v1: the editor edits the default language |

## States and lifecycle
| State | Condition |
|---|---|
| Empty quiz | No axes: the outline axis alone; empty description and image fields |
| Dragging | The target end shows the drop state (2 px dashed outline on a tint) |

## Invalid and edge input
| Input | Behaviour |
|---|---|
| A long axis title or orientation name | Wraps on the phone; truncated in the pill with the full name available |
| 20 axes or more | Soft limit warning in "Do uzupełnienia" |

## Non-functional
- Every drag has a tap or keyboard path.
- The side pool stays in view while scrolling the axes on a computer.

## Dependencies
- Relies on: [orientations](./orientations.md) (pill, slot, picker, pool), [JSON schema](./json-schema.md), [editor shell](./editor-shell.md).
- Relied on by: [result modules editor](./result-modules-editor.md) (the axis drawer reuses the axis row).
