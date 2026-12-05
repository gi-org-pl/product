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
| No avatar but an `imageUrl` (imported official quiz) | The linked image, as "Orientation image and avatar" says |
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

## Orientation image and avatar
An orientation the API sends has two fields for its mark: `imageUrl` and `avatar`.

### `imageUrl` (decided)
**Decision, owner, 2026-12-05 17:58 UTC:** "imageUrl to zawsze url - gdy kończy się na .svg to jest ikoną - gdy kończy się na jpg/png itd. to jest obrazkiem i wtedy wypełnia cały okrąg w którym pokazujemy symbol orientacji (bez marginesu, ale z outlinem jak dotychczas, po prostu mam na myśli wewnątrz)".

| `imageUrl` | Drawn as |
|---|---|
| An address ending in `.svg` | An icon: whole, at its own size, in the middle of the circle |
| Any other image address (`.jpg`, `.png`, `.webp`, ...) | A picture that fills the whole circle - no inner margin; the outline of the circle stays as it is |
| Absent | Nothing: the `avatar`, else the fallback (the disc in the orientation colour) |

When both are present, the `avatar` is drawn and `imageUrl` is not. **Decided, owner 2026-12-05 18:18 UTC:** "e) avatar jest ważniejszy niż imageurl - tak".

### `avatar` (decided 2026-12-05: numeric ids, hex emoji, no colour key)
**Owner, 2026-12-05 17:58 UTC:** "avatar powinien mieć za to ustandaryzowany wzór zapisu jego konfiguracji w postaci stringa do 256 znaków - tak jak analizowaliśmy, są tu trzy opcje: emoji, osoba lub symbol - trzeba pokryć te wszystkie przypadki tutaj i zapewnić elastyczność naszego wzorca by łatwo można było w przyszłości dodawać nowe wzorce, elementy, zmieniać je itd."

**Owner, 18:18 UTC:** "f) szesnastkowo / g) w zasadzie to nie jest miejsce na to, orientacja ma już przecież pole color - tam trzeba pokryć wykrywanie hexa lub naszej palety / e) avatar jest ważniejszy niż imageurl - tak".

**Owner, 18:10 UTC:** "to nie musi być aż tak czytelne. Można zrobić to inaczej, identyfikatorami: wersja;rodzaj;klucz:wartosc;klucz:wartosc itd. tylko wtedy każdy element jest liczbą, każda wersja (1, 2, 3 - enum), rodzaj (1, 2, 3 - enum), klucz i wartosc też są liczbami enumami. to znacząco skróci długość i zoptymalizuje później mapowanie". **18:11 UTC:** "b) ok / c) emoji + kolor tła do wybrania / d) odpowiedziałem wyżej / w przypadku emoji można używać unicode number".

**Cost of growth, stated first:** a new kind, key or value is **one new row in the registry** with the next free number; strings written before stay valid and mean the same. Nothing is ever renumbered or reused - a retired id stays reserved. Only a change that old readers cannot ignore (a key whose meaning changes) needs a new version.

#### Format
`<version>;<kind>(;<key>:<value>)*` - every part a number.

- **Version**: `1` now.
- **Kind**: `1` emoji, `2` person (the figure 01 and the silhouette 04), `3` symbol (the emblem 05). A new kind takes the next number.
- **Keys** in ascending order, each once. A value equal to the default is left out, so one avatar has exactly one string.
- **Values** are ids from the registry; `0` is "none" for a part that may be left out. Two kinds of value are not an enum:
  - **an emoji** is its Unicode code points in hexadecimal, lower case, joined by `-` (the notation of Unicode charts and emoji image sets): 🇵🇱 is `1f1f5-1f1f1`. Skin tones, the zero-width joiner (`200d`) and variation selectors (`fe0f`) are code points like any other, so every emoji sequence is written the same way. Hexadecimal is shorter than decimal for emoji (`1f1f5` against `127477`).
  - Every avatar - an emoji too - sits on the orientation's own `color` (see "The `color` field" below); the avatar string carries no colour of the disc. (A background key proposed earlier for the emoji was dropped before anything was released, so its number is simply free again.)

#### Registry, version 1
One table in the app, `src/constants/avatar/avatarRegistry.ts` (the only source of truth; the editor's keys and the drawing read their ids from it), mirrored here. Ids are append-only.

| Kind | Key | Values |
|---|---|---|
| 1 emoji | 1 emoji | code points in hexadecimal, see above |
| 2 person | 1 look | 1 figure (01), 2 silhouette (04); default 1 |
| 2 person | 2 preset | 1 male, 2 female; default 1 |
| 2 person | 3 symbol | symbol id 1-60; default: the best match for the name |
| 2 person | 4 face | 1 oval, 2 square, 3 round, 4 long |
| 2 person | 5 mouth | 1 neutral, 2 smile, 3 lips |
| 2 person | 6 hair (male) | 1 crop, 2 side part, 3 quiff, 4 buzz, 5 slick, 6 receding, 7 wavy |
| 2 person | 7 hair at the front (female) | 1 swept, 2 fringe, 3 part, 4 cap, 5 pixie |
| 2 person | 8 hair at the back (female) | 1 bob, 2 long, 3 wavy, 4 ponytail, 5 bun, 6 pixie |
| 2 person | 9 facial hair | 0 none, 1 stubble, 2 beard, 3 short beard, 4 moustache, 5 handlebar |
| 2 person | 10 glasses | 0 none, 1 rectangular, 2 round |
| 2 person | 11 earrings | 0 none, 1 stud, 2 drop |
| 2 person | 12 top | 1 tee, 2 V-neck tee, 3 shirt, 4 open shirt, 5 polo, 6 sweater, 7 suit, 8 blazer, 9 scoop, 10 folk, 11 gingham, 12 uniform, 13 overshirt |
| 2 person | 13 neck | 0 none, 1 tie, 2 striped tie, 3 dark tie, 4 bow tie |
| 2 person | 14 skin colour | 1-5 (light to darker) |
| 2 person | 15 hair colour | 1 platinum, 2 blonde, 3 dark blonde, 4 light brown, 5 brown, 6 dark, 7 salt, 8 grey |
| 2 person | 16 facial hair colour | as 15 |
| 2 person | 17-22 colours of the top, its inside, collar, trim, the neckwear, the earrings | 1 white, 2 cream, 3 beige, 4 sand, 5 khaki, 6 dark khaki, 7 olive, 8 dark olive, 9 green, 10 light blue, 11 blue, 12 navy, 13 slate, 14 black, 15 light grey, 16 yellow, 17 gold, 18 turquoise, 19 red |
| 3 symbol | 1 symbol | symbol id 1-60 |

Symbol ids follow the library: 1 rose, 2 leaf, 3 rainbow, 4 bulb, 5 EU flag, 6 scales, 7 heart, 8 snake, 9 cross, 10 wheat, 11 bow tie, 12 PL flag, 13 striped tie, 14 kotylion, 15 eagle, 16 star, 17 dove, 18 olive branch, 19 fist, 20 torch, 21 book, 22 gear, 23 factory, 24 house, 25 tree, 26 globe, 27 shield, 28 crown, 29 anchor, 30 key, 31 flame, 32 sun, 33 mountains, 34 wave, 35 coin, 36 chart, 37 accessibility, 38 family, 39 people, 40 ballot box, 41 megaphone, 42 chain, 43 broken chain, 44 padlock, 45 eye, 46 hourglass, 47 constitution, 48 parliament, 49 flag, 50 compass, 51 pin, 52 wrench, 53 atom, 54 recycling, 55 wind turbine, 56 solar panel, 57 car, 58 bicycle, 59 bus, 60 train.

#### Examples
| Avatar | String | Length |
|---|---|---|
| Emoji 🇵🇱 (on the orientation colour, as every avatar) | `1;1;1:1f1f5-1f1f1` | 17 |
| Emoji of a ZWJ sequence with a skin tone (👩🏽‍🌾) | `1;1;1:1f469-1f3fd-200d-1f33e` | 28 |
| Symbol: rose | `1;3;1:1` | 7 |
| Person, the identity "Międzynarodowy socjalista" (M; what equals the preset left out) | `1;2;3:1;4:2;5:1;6:2;9:2;12:7;13:1;14:3;15:5;17:3;21:14` | 54 |
| The same as a silhouette (only the keys 04 draws) | `1;2;1:2;3:1;4:2;6:2;9:2` | 23 |
| Person with every slot set (K) | `1;2;2:2;3:15;5:3;7:4;8:5;10:2;11:2;12:12;13:4;14:1;15:1;17:7;18:1;19:8;20:17;21:19;22:18` | 88 |
| A future kind 4 (a monogram "NK", weight 2) | `1;4;1:4e-4b;2:2` | 15 |

The longest person possible with today's registry is under 100 characters; the 256 limit leaves room for about three times as many keys.

#### Reading and writing
| Case | Behaviour |
|---|---|
| Empty, not of the form above, longer than 256, or an unknown version | The avatar is ignored: `imageUrl`, else the fallback |
| An unknown kind | The same |
| An unknown key | Ignored; the rest is read |
| An unknown or retired value | That element takes its default; the rest draws |
| A key twice | The first counts |
| An emoji that is not a valid code point sequence | The emoji kind falls back as an unknown value: the fallback |
| Writing | Version 1, keys ascending, defaults left out; the editor cannot build a string over 256 |
| `avatar` and `imageUrl` both set | The avatar is drawn (decided 18:18) |

#### The `color` field
The disc of every avatar - and of an image or of nothing - is the orientation's `color`. It holds either a hex colour or a colour of our palette, told apart by their form:

| `color` | Read as |
|---|---|
| `#rgb` or `#rrggbb` (any case) | That colour |
| A whole number (`1`, `2`, ...) | The palette colour with that id - the palette of the editor's "Kolor" select, a registry of its own: ids append-only, never reused |
| Another CSS colour notation the app accepts today (`rgb()`, `hsl()`, `oklch()`, ...) | That colour, as today (data the API already sends) |
| Anything else, or an unknown palette id | The grey of a bar without a colour, as today |

The editor writes palette ids (so a quiz follows the palette if a colour is ever refined); colours that come with an import stay as they are.

#### Emoji font
**Decision, owner, 2026-12-05 20:13 UTC:** option b, Noto Color Emoji. The font is bundled with the app and loaded lazily, per unicode range, so a page that shows no emoji downloads none of it. Every platform then draws the same emoji, whatever its system font.

*Implementation note:* the `.woff2` files of `@fontsource/noto-color-emoji` 5.3.2 render blank in Chromium, so the app registers the `.woff` files through `FontFace` instead. Revisit when the package is updated.

#### Old quizzes
**Decision, owner, 2026-12-05 20:14 UTC:** "w starych tam gdzie to ma sens aktualizujemy, tam gdzie nie to korzystamy z dotychczasowych (np. brzydkie ikonki zastępujemy, a logo partii/kandydatów zostawiamy jak dotychczas)".

| Mark in an old quiz | Treatment |
|---|---|
| Logo of a party or a candidate, a real photo, a drawing of a real person | Stays as it is: `imageUrl` |
| A generic icon (an ideology icon, a flag, a stock picture) | Replaced by an avatar, best symbol by name, where that makes sense |
| Anything else | Decided per quiz |

Per-quiz decisions (owner, 20:24 UTC): (1) the myPolitics identity quiz keeps its current ideology icons; (2) myPolitics and Prezydencki 2025 keep their drawings of people; (3) 600+ pytań: the flags become symbols; (4) Filozoficzny: the jpg images become symbols. Details: [mypolitics-app#542](https://github.com/gi-org-pl/mypolitics-app/issues/542).

**Traps.** The string is not self-describing: reading one, in the app, the database or a log, needs the registry of its version - accepted by the owner. Ids must never be renumbered or reused, also when a value is removed from the editor (it stays in the registry as retired, read as its replacement or as the default). The registry order is the contract, not the order of the editor's lists.

The editor keeps its avatar keys (`avatar.style`, `avatar.part.*`, ...) in the draft; the string is the form the avatar has in the API and in files, built from the keys through the registry and read back into them.

<details>
<summary>Earlier options (before the owner's direction of 18:10)</summary>

Three text encodings were proposed first - keyed text (`1:person;f=square;...`, typical person 109 characters), positional text (`1|p|fig|rose|...`, 87) and base64url JSON (typical person 319, over the limit). The owner chose numeric ids instead.

</details>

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
