# Quiz editor

> Building a quiz in the browser: the data it is made of, the screens it is built on, and where a draft lives.

## Contents
| File | Description |
|---|---|
| [Avatar generator](./avatar-generator.md) | The orientation's avatar: three styles, parts, colours and 60 symbols |
| [Base configuration](./base-configuration.md) | Podstawy: the description, axes, images and languages of a quiz |
| [Editor shell](./editor-shell.md) | The frame around the tabs: start, glossary, what is left to do, trying and sending a quiz |
| [JSON schema](./json-schema.md) | The quiz draft: one versioned, extensible document every part of the editor reads and writes |
| [LLM authoring](./llm-authoring.md) | An 'edit with ChatGPT/Claude' button that produces a config file to paste back |
| [Local drafts](./local-drafts.md) | Where a draft lives before the editor talks to the API, and how it moves |
| [Orientations](./orientations.md) | The orientation pool, the nine kinds and the orientation form |
| [Questions and matching](./questions-and-matching.md) | Questions, answers, the scale, weights, matching and categories |
| [Result modules editor](./result-modules-editor.md) | Wyniki: composing the result screen from modules |

## Context
The editor is the one place a quiz is made, by the myPolitics team and by any creator alike - see [authoring flow](../community/authoring-flow.md). It is designed in Figma as "edytor quizów - V8" ([page](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6614-2647)): three tabs - **Podstawy**, **Pytania**, **Wyniki** - inside one shell, on a computer and on a 390 px phone.

It is built front-end first. The editor has its own model of a quiz ([JSON schema](./json-schema.md)) and keeps drafts in the browser ([local drafts](./local-drafts.md)), so the whole editor works and can be tested before it talks to the API. Connecting it to the API is the last step, and what the API has to hold is derived from the model, not the other way round.
