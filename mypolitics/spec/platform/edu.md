# myPolitics Edu

> Technical specification of the `/edu` section: three pages, the header lockup, the educational quiz list, the downloads and the funding marks.

Docs: [myPolitics Edu](../../docs/platform/edu.md). | Design: Figma, file "mypolitics-app", page "myPolitics Edu (v1)" (frames of the landing, the guide page and the survey page in both states)

## Kind
Front-end

## Scope
Three prerendered pages of mypolitics-app and what they need from the rest of the app:

- **`/edu`** - the educational quizzes (the programme's and the partners'), the uses, the guide teaser, the survey teaser, contact, funding marks.
- **`/edu/poradnik`** - the guide: who it is for, a lesson step by step with two phone screens, the materials as pages, the scenarios, the chapters, what a student takes from a lesson, the downloads, the pilot invitation, funding marks.
- **`/edu/demokracja-mlodych-2027`** - the survey: what it studies, the two ways to take part with a working question, the timeline, the previous report, contact, funding marks; a live state with a start once the questionnaire exists.
- **The header lockup** "myPolitics | Edu" on these pages, and a footer link to `/edu` on every page.

Not covered here:

- **The educational quizzes themselves** - each is a normal quiz with its own landing, questionnaire and results (the quiz landing page epic).
- **The survey's questionnaire and the add-on after other quizzes** - [post-survey module](../../docs/modules/quiz/data-harvesting/post-survey-module.md).
- **The report** - published on data.mypolitics.pl in 2027.
- **The guide's PDF and the printed materials** - made by an external designer; the site links to them.
- **Uploading the files** - the asset bucket is managed in `mypolitics-assets-iac`; the files are put there by a maintainer.

## Data
All content is static and ships with the app; nothing comes from the API except what the quiz cards already read.

| Input | Data | Meaning | Rules |
|---|---|---|---|
| Educational quizzes | Two ordered lists of quiz slugs: `programme` and `partners` | The quizzes `/edu` lists, in two groups | A slug must be a quiz the app knows (it has a landing page). The quizzes are **not** in the main catalogue: `/` and `/quizzes` never list them |
| Quiz card data | The same shape as a catalogue entry (name, description, colours, orientations, facts) | What a quiz card draws | Generated from each quiz the same way as the catalogue's data, kept in a separate file |
| Downloads | Per file: id, name, format, size in bytes, address | The files of the guide page | An address is on `https://assets.mypolitics.pl/mypolitics/edu/`. A file without an address is not listed |
| Scenarios | Per scenario: id, title, curriculum topic, audience, length, quiz slug, scenario file id, worksheet file id | The scenario cards of the guide page | The quiz slug is one of the educational quizzes or absent; file ids point at Downloads |
| Survey state | `info` or `live`, and the start address when live | Whether the survey page offers a start | One constant; `live` requires the start address |
| Funding marks | The official full set (colour) and its three signs cut from it | The strip of every `/edu` page | Files from NIW-CRSO's "Pełne zestawienia znaków" archive (2025-06), not redrawn |

## Interface
| Direction | Name | Shape | Notes |
|---|---|---|---|
| Out | Routes | `/edu`, `/edu/poradnik`, `/edu/demokracja-mlodych-2027` | In `PATHS` |
| Out | Footer link | "Edukacja" -> `/edu` | First link of the footer row, on every page |
| In | Quiz card, quiz grid, quiz background, orientation row, fact chip, survey question and answers, universal axis, press card, contact block, start button | The app's components | Reused as they are; the contact block gets an optional heading |
| In | Page head | Title and description per page | In `page-heads.ts` |
| In | Prerender and sitemap | The three paths | In `PRERENDER_PATHS` and `INDEXABLE_PATHS` |

## Behaviour

### Header
| Case | Behaviour |
|---|---|
| A path under `/edu` | The header shows the myPolitics logo, a 1 px dash with 12 px at its sides, and the "Edu" wordmark at the logo's height; the lockup links to `/edu` and is named "myPolitics Edu - strona główna" |
| Any other path | The header is unchanged |
| Navigation pills | Unchanged - there is no "Edukacja" pill |

### `/edu`
| Case | Behaviour |
|---|---|
| Band | Title "Quizy Edukacyjne", one line, facts: number of educational quizzes, number of scenarios, free; the orientations of the educational quizzes peek from the bottom edge |
| Educational quizzes | A grid of quiz cards; a card opens the quiz's landing |
| Partners' quizzes | A second grid under its own heading |
| Uses | Six short cards (lesson, student council, youth council, organisation, own quiz, for yourself) |
| Guide teaser | Heading, one line, a link to `/edu/poradnik`, the first three scenarios, the download of the guide |
| Survey teaser | Heading, one line, the head of the previous report, a link to the survey page |
| Contact and funding marks | The contact block with its own heading, then the funding strip |

### `/edu/poradnik`
| Case | Behaviour |
|---|---|
| Band | The guide's title, one line, facts (chapters, scenarios, lesson length), the download of the guide with its format and size |
| Lesson step by step | Four numbered steps beside two phones: a question with its explanation and the four answers, and a result with the quiz's axes - real components with fixed example content |
| Materials | The first page of a scenario and of a worksheet as sheets marked "Szkic treści" until the designer's pages replace them; the poster as a marked placeholder |
| Scenarios | A card per scenario: title, topic, audience, 45 min, the quiz's card, the two file links |
| Downloads | One row per file with an address: name, format and size, a download icon |

### `/edu/demokracja-mlodych-2027`
| Case | Behaviour |
|---|---|
| State `info` | The band has no action; no closing band |
| State `live` | The band has "Weź udział" leading to the start address |
| Ways to take part | Two cards (full quiz, add-on after another quiz) beside a phone with a working question and four answers |
| Timeline | Three cards: December 2026, until 2027, 2027 |
| Results | One line and a press card linking the previous report on data.mypolitics.pl |

### Funding marks
| Case | Behaviour |
|---|---|
| Tablet and up | The official full-set image with the funding sentence as its alternative text, on white, at most 640 px wide |
| Phone | The three signs cut from the same file, each 70 px high, wrapping; the funding sentence as text under them |
| Always | The clause on the authors' responsibility and the link "O projekcie" to `https://gi.org.pl/dotacje` (new tab) |

## States and lifecycle
| State | Condition | What is possible in it |
|---|---|---|
| No educational quiz yet | Both lists empty | The quiz sections are not rendered and the band omits the quiz count |
| Partners' list empty | Only `programme` has slugs | The partners' section is not rendered |
| A file without address | Not uploaded yet | Its row, and any link to it, is not rendered; the guide download in the band is not rendered until the guide has an address |
| Survey `info` / `live` | The constant | As in Behaviour |

## Rules and constraints
- Copy says "obywatelski", never "polityczny"; numbers use "+" (20 000+).
- No illustration is AI-generated. Phones show the app's own components; sheets show the real content draft; what does not exist yet is a labelled placeholder.
- Icons are SVG from the app's set; no Unicode arrows or symbols.
- The funding marks are the official files, all signs the same height, never below 70 px on screen; never on a background above 20% saturation.
- The educational quizzes are never added to the main catalogue.

## Invalid and edge input
| Input | Behaviour |
|---|---|
| A slug in the lists the app does not know | A unit test fails |
| A scenario pointing at a missing file id | A unit test fails |
| `live` without a start address | A unit test fails |

## Failure modes
| Failure | Behaviour |
|---|---|
| The asset host is down | The download links fail as links; the pages are unaffected |
| A quiz card image fails | As on every quiz card |

## Non-functional
- **Prerendered** - all three pages are written to HTML at build time, are in the sitemap and have their own title, description and canonical address.
- **Script budget** - the pages are added to the budget check of the first load.
- **Accessibility** - one `h1` per page; decorative illustrations are hidden from assistive technology when a caption or the heading names them; the download links say the format and size; contrast as in the rest of the app.
- **Widths** - checked at 320, 360, 768 and 1440 px, no horizontal scroll.

## Dependencies
- [myPolitics Edu](../../docs/platform/edu.md) - the doc this implements.
- The quiz landing page - every educational quiz opens there.
- [Post-survey module](../../docs/modules/quiz/data-harvesting/post-survey-module.md) - the survey's add-on, which the live state links to.
