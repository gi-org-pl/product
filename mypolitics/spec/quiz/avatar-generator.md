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

When both are present, the `avatar` is drawn and `imageUrl` is not.

### `avatar` (PROPOSAL - awaiting owner decision)
**Owner, 2026-12-05 17:58 UTC:** "avatar powinien mieć za to ustandaryzowany wzór zapisu jego konfiguracji w postaci stringa do 256 znaków - tak jak analizowaliśmy, są tu trzy opcje: emoji, osoba lub symbol - trzeba pokryć te wszystkie przypadki tutaj i zapewnić elastyczność naszego wzorca by łatwo można było w przyszłości dodawać nowe wzorce, elementy, zmieniać je itd. - wyjdź z pomysłem i przykładami zanim podejmiemy decyzję".

**What each option costs when the avatar system grows** (the requirement that decides between them):

| | New part or colour of a kind | New kind | Renamed value | Removed or reordered field |
|---|---|---|---|---|
| A. Keyed text | One row in the kind's key table; old strings stay valid | One kind word and its key table | One alias row; old strings stay valid | Nothing: keys are named |
| B. Positional text | One position at the end; old strings stay valid | One kind letter and its position list | One alias row | A new version and a migration of every stored string |
| C. Base64url JSON | One key | One kind value | One alias row | Nothing |

Lengths below count characters the way the browser counts a string (UTF-16 code units); the database column is 256 of them.

#### A. Keyed text (recommended)
`<version>:<kind>(;<key>=<value>)*`

- `version`: a whole number, `1` now. It changes only for a change old readers cannot ignore.
- `kind`: `emoji`, `person` or `symbol`; a new kind is a new word.
- Each kind has a table of short keys. Keys are written in alphabetical order. A value equal to the default (the preset's part or colour) is left out, so one avatar has exactly one string.
- Keys of `person`: `l` look (`fig` the figure - style 01, `sil` the silhouette - style 04), `x` preset (`m`, `f`), `y` symbol, `f` face, `m` mouth, `h` hair (M), `hf`/`hb` hair at the front and back (K), `fh` facial hair, `g` glasses, `e` earrings, `t` top, `n` neck; colours `cs` skin, `ch` hair, `cfh` facial hair, `ct` top, `cti` top inside, `ctc` collar, `ctt` trim, `cn` neck, `ce` earrings. Keys of `symbol` (style 05): `y`. Keys of `emoji`: `e`.
- Values are the ids of the part, swatch and symbol tables; `none` leaves out an optional part.

| Example | String | Length |
|---|---|---|
| Emoji | `1:emoji;e=🇵🇱` | 14 |
| Emoji of several code points | `1:emoji;e=👩🏽‍🌾` | 17 |
| Symbol (style 05) | `1:symbol;y=rose` | 15 |
| Person, a typical one (left out: what equals the M preset) | `1:person;ch=brown;cn=black;cs=skin3;ct=beige;f=square;fh=beard;h=sidePart;l=fig;m=neutral;n=tie;t=suit;y=rose` | 109 |
| Person, every slot set (K) | `1:person;ce=turquoise;cfh=grey;ch=platinum;cn=athRed;cs=skin1;ct=olive;ctc=oliveDark;cti=white;ctt=gold;e=drop;g=round;hb=bun;hf=cap;l=fig;m=lips;n=bowtie;t=uniform;x=f;y=eagle` | 176 |
| A future kind (a monogram) | `1:monogram;t=NK;w=bold` | 22 |
| Over the limit (a key with a 120-character value added) | `1:person;...;z=xxxx...` | about 300: refused when written; read as the fallback |

Pros: readable in the database and the logs; a reader ignores what it does not know; adding is a table row. Cons: longer than B; the key tables must be kept short.

#### B. Positional text
`<version>|<kind letter>|<field 1>|<field 2>|...`, each kind with a fixed order of fields; an empty field is the default.

| Example | String | Length |
|---|---|---|
| Emoji | `1\|e\|🇵🇱` | 8 |
| Symbol | `1\|s\|rose` | 8 |
| Person, typical | `1\|p\|fig\|rose\|m\|square\|neutral\|sidePart\|\|\|beard\|\|\|suit\|tie\|skin3\|brown\|\|beige\|\|\|\|\|black\|` | 87 |
| A future kind | `1\|n\|NK\|bold` | 11 |
| Over the limit | cannot happen with today's tables (at most about 120) | |

Pros: the shortest. Cons: unreadable without the order at hand; a field can never be removed or moved without a new version and a migration of every stored avatar - the opposite of "easy to change".

#### C. Base64url of a JSON object
`base64url({"v":1,"kind":"person","face":"square",...})`

| Example | Length |
|---|---|
| Emoji | 55 |
| Symbol | 52 |
| Person, typical (long keys) | 319 - over the limit |
| Person, typical (short keys of A) | 230 |
| Person, every slot (short keys of A) | 356 - over the limit |

Pros: any structure, standard tools. Cons: a third longer than A for the same content, so even with the short keys of A a person with every slot set (356) is over the limit; opaque in the database and the logs.

#### Reading and writing (all options)
| Case | Behaviour |
|---|---|
| Empty, unparsable, longer than 256, or an unknown version | The avatar is ignored: `imageUrl`, else the fallback |
| An unknown kind | The same: `imageUrl`, else the fallback |
| An unknown key | Ignored; the rest is read |
| An unknown value | That element takes its default (the preset's part or colour, the default symbol); the rest draws |
| A key written twice | The first one counts |
| Writing | The current version, keys in alphabetical order, defaults left out; a string over 256 is never written (the editor never builds one: the longest possible person is about 176) |

The editor keeps its avatar keys (`avatar.style`, `avatar.part.*`, ...) in the draft; the string is the form the avatar has in the API and in files, built from the keys and read back into them.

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
