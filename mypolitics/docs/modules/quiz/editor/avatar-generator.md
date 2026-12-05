# Avatar generator

> The orientation's avatar: three styles, parts, colours and 60 symbols, drawn by the app.

**Decision:** **🟢 GO**

Design: [Edit orientation (style 01)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-276747), [Silhouette (style 04)](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-278403), [All character parts](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-281921)

## Context
![Editing an avatar in style 01](../../../../assets/editor-avatar-generator.png)

Every orientation has an avatar. It is built in the orientation form, not uploaded.

**Styles:**

| Style | Name | What it is |
|---|---|---|
| 01 | Postać | A head-and-shoulders character |
| 04 | Sylwetka | A silhouette |
| 05 | Emblemat | The symbol alone |

**Parts:**

- **Style 01** - Twarz, Skóra, Włosy, Zarost, Okulary, Kolczyki, Ubranie, Szyja.
- **Style 04** - Twarz, Włosy, and Zarost for the male preset.
- **Thumbnails** - each shows this avatar with one part changed.
- **Colours** - skin, hair and clothing swatches, always as the last section of a tab.
- **Presets** - M and K starting points, and "Losuj".

**The symbol:**

- one of 60, searched or picked from "Wszystkie" and four categories, with "Pasujące do nazwy „…”" suggestions on top
- it sits on a disc in the orientation's colour, as a badge at 45° on the character styles

**The preview** shows the avatar at 96, 48 and 32 px and in real places: the result header ring, a ranking row and a compass marker.

**Drawing.**

- The app draws the avatar from its settings, stored as keys of the orientation (`avatar.style`, `avatar.symbol`, `avatar.part.*`, `avatar.color.*` - see the [JSON schema](./json-schema.md)), with its own library of parts.
- No external SVG is ever drawn, which is the rule of mypolitics-app#250. The symbols of the avatar system are the icon set that issue asked for.
- A linked image (a real logo or photo) stays possible for official quizzes, which keep theirs when imported.

**Fairness.** The face does not carry the trait; clothing, props and the symbol do. Every preset uses the same neutral proportions and expression, and there are no real party logos. The approved 60-symbol library, which includes a cross, is allowed, and the quiz author chooses the symbol (decision of 2026-12-05, [mypolitics-app#491](https://github.com/gi-org-pl/mypolitics-app/issues/491)).

## Opportunity
- Every orientation gets a recognisable face without anyone drawing or uploading anything.
- Avatars drawn from settings scale to any size, stay sharp in the shared result image, and need no storage or moderation of images.
- One set of symbols replaces the guesswork of reading icons from image addresses.

## Risk
- A face can still read as caricature or bias; the presets and parts need review with that in mind.
- The library of parts is large and must be split and loaded only when needed.
- Sixty symbols will not cover every topic; adding symbols is cheap but has to stay curated.

## Decision
GO, as approved by the owner on 2026-12-05:

- three styles (01, 04, 05) with the parts library and 60 symbols
- the disc in the orientation colour and the badge at 45°
- stored as keys and drawn by the app
- mypolitics-app#250 moves to the 60 symbols instead of Font Awesome
- no creator uploads in the first version
