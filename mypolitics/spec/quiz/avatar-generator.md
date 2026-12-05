# Avatar generator

> Technical specification of the orientation avatar: its keys, its drawing, and the avatar section of the orientation form.

Docs: [Avatar generator](../../docs/modules/quiz/editor/avatar-generator.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-276747)

![Editing an avatar in style 01](../../assets/editor-avatar-generator.png)

## Kind
Front-end

## Scope
How an avatar is stored as keys of an orientation, how the app draws it everywhere an orientation is shown, and the form section that builds it: style, parts, colours, presets, symbol and preview.

## Data
| Key | Value | Rules |
|---|---|---|
| `avatar.style` | `01` Postać, `04` Sylwetka, `05` Emblemat | Default `05` |
| `avatar.symbol` | One of the 60 symbol ids | Default: the best match for the name, else the first of the category |
| `avatar.preset` | `m` or `f` | Starting point for parts |
| `avatar.part.{face, skin, hair, facialHair, glasses, earrings, top, neck}` | Part ids of the part table | Only parts of the chosen style are read |
| `avatar.color.{skin, hair, clothing}` | Ids of the swatch table | |
| `color` | The orientation colour | The disc of the avatar |

The part table, swatches and the 60 symbols with their Polish names and four categories (Polityka i państwo, Wartości, Społeczeństwo i praca, Natura, klimat, transport) are one module of the app, built from the avatar system's library.

## Behaviour

### Drawing
| Case | Behaviour |
|---|---|
| Style 05 | The symbol on a disc in the orientation colour |
| Styles 01 and 04 | The character in the disc colour, with the symbol as a badge at 45°, tangent to the disc inside the round crop |
| Sizes | 96, 48, 32 and 28 px from the same drawing |
| No avatar keys but an `image` (imported official quiz) | The linked image |
| Neither | The fallback avatar |
| An unknown symbol or part id | That element falls back to its default; the rest draws |
| External SVG | Never drawn |

### Form section
| Case | Behaviour |
|---|---|
| Style select | Three tiles showing this orientation's avatar in each style |
| Preview | 96 / 48 / 32 and in real spots: result header ring, ranking row, compass marker |
| "Wygląd postaci" (01) | Tabs Twarz, Skóra, Włosy, Zarost, Okulary, Kolczyki, Ubranie, Szyja |
| "Wygląd postaci" (04) | Tabs Twarz, Włosy, and Zarost with the M preset |
| Style 05 | No parts |
| Thumbnails | Each is the real avatar with that one part changed |
| Colours | Swatches always as the last section of a tab |
| M / K | Applies the preset's parts |
| "Losuj" | Random parts and colours within the style; the symbol and colour stay |
| Symbol picker | Search (empty at first), "Wszystkie" + 4 categories, the row "Pasujące do nazwy „{name}”" on top, the 60-symbol grid; symbols used by another orientation are marked |
| Name changes | Suggestions update; the chosen symbol does not change |

## Rules and constraints
- The face carries no trait: every preset has the same neutral proportions and expression.
- No real party logos in the library.
- The approved 60-symbol library is allowed as it stands, including the cross ("krzyż", category "Wartości"). The symbol is chosen by the quiz author, and the library is not filtered by religion.
- **Decision, 2026-12-05:** the earlier rule "no religious symbols in the library" is dropped; the approved library stays and the specification is changed to match ([mypolitics-app#491](https://github.com/gi-org-pl/mypolitics-app/issues/491)).

## Non-functional
- The part library is split per style and loaded when first needed; a drawn avatar is memoised by its keys.
- One avatar component draws everywhere: the editor, "Wypróbuj", the result screen and checkpoints.

## Dependencies
- Relies on: [JSON schema](./json-schema.md), [universal orientation](./universal-orientation.md) (the image an orientation is drawn with).
- Relied on by: [orientations](./orientations.md).
