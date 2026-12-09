# myPolitics Edu

> The `/edu` section of myPolitics: the educational quizzes, the guide for teachers and youth leaders, and the Demokracja Młodych 2027 survey, under the funding marks of the grant that pays for them.

**Decision:** **🟢 GO**

## Context
myPolitics Edu is the education programme the foundation runs in 2026-2027 under a grant from the government programme Fundusz Młodzieżowy (task "myPolitics - program edukacji obywatelskiej dla młodzieży", agreement 39/FM23/2026 with NIW-CRSO, 182 000 PLN, 01.09.2026 - 31.12.2027). The grant pays for content - quizzes, research, materials, outreach - not for building the app: the platform is the foundation's own asset. `/edu` is the place where that content meets its audience, and the place the grant settlement points to as evidence.

The application promised it in so many words: "Strona edukacyjna na mypolitics.pl - dedykowana sekcja z materiałami dla edukatorów", and indicator 11 is verified by the "publikacja pakietu materiałów w dedykowanej sekcji edukacyjnej platformy myPolitics".

### Goal
One address a teacher, a youth leader or a young person can be sent to, which answers "what does myPolitics offer for civic education" without a word of explanation around it:

- **the educational quizzes** - civic, non-electoral quizzes made in the programme, listed only here and not in the main catalogue, with the quizzes of partner organisations as a group of their own;
- **the guide** - how to use the quizzes in a lesson or an organisation, as a PDF with the lesson scenarios and the printable materials to download;
- **the survey** - what Demokracja Młodych 2027 is, why it is worth taking part, and where its report will appear.

### Audience
| Who | Comes for | Leaves with |
|---|---|---|
| Young people 15-29 - the grant's target group | A quiz a teacher or a friend sent | A result, and a reason to take the survey |
| Civics (WOS) teachers | Something to run in a 45-minute lesson | The guide, a scenario, a worksheet, the quiz link for the class |
| Youth leaders - student councils, youth councils, youth organisations, NGOs | A tool for a debate, a consultation, their own quiz | The guide's chapter for organisations, an invitation to create a quiz |
| The funder and the press | Evidence that the programme exists and is funded publicly | The funding marks and the project description |

The first three are the users. The fourth reads the page but is not designed for; it is served by the marking and the project link.

### Scope
Three pages in the new myPolitics app, ordered by the owner on 2026-12-09:

1. **`/edu` - the landing page**: the educational quizzes as a section of their own, the guide's materials, the survey's information.
2. **`/edu/poradnik` (working address) - the guide page**: what the guide is for, what it contains, the downloads. The guide itself is the PDF; its text is not repeated as a page.
3. **`/edu/demokracja-mlodych-2027` (working address) - the survey page**: what the study asks, why, who runs it, how to take part, when and where the report comes out. It is published as information before the questionnaire is live, and gains the way to take part once it is.

Out of scope here: the quiz pages themselves (each educational quiz uses the standard landing page, questionnaire and results of the app), the survey's questionnaire and the module that appends it to other quizzes (see [post-survey module](../modules/quiz/data-harvesting/post-survey-module.md)), the report itself (published on data.mypolitics.pl in 2027 - see [full-scale reports](../modules/data/reports/full-scale-reports.md)), the open platform for organisations (see [authoring flow](../modules/quiz/community/authoring-flow.md) and [open-source release](./open-source-release.md)), and the webinars of 2027. The technical specification is a separate step.

### Content inventory
State on 2026-12-09, from the project outline and the working threads on Discord.

| Item | What it is | State | Due |
|---|---|---|---|
| Quiz "Historia" | Preference quiz, not a knowledge test: how a person judges historical dilemmas. Working title "Dylematy przeszłości"; ten topic areas (power and political system, reform and revolution, social conflict, war and diplomacy, slavery and human rights, colonialism, religion and state, nation and independence, resistance and collaboration, morality and effectiveness); axes such as compromise - ideals, principles - effectiveness, evolution - revolution, interests - ideas | Concept, orientations, questions and matching drafted; expert review pending | Before Christmas 2026 |
| Quiz "Samorząd" | Preference quiz on local government and young people's part in it | Concept in progress, first version promised for 8-9 December | Before Christmas 2026 |
| Quiz "Europa" | Preference quiz on the European Union and Poland in it | Early version and first review notes (9 December) | Before Christmas 2026 |
| Guide - "Poradnik myPolitics dla nauczyciela WOS i organizacji" | PDF in six chapters: introduction, how myPolitics works, what educational quizzes are, running a quiz in class, talking about views safely and neutrally, reading and discussing results; plus use in student councils, youth councils and NGOs | First drafts of all chapters written; editing meeting on 13.12; graphic design and print by an external contractor | First version published by 31.12.2026 |
| Lesson scenarios | Three 45-minute scenarios with worksheets, matched to the WOS curriculum: Poland and its neighbours; the EU in practice (citizens' rights, single market); young citizens and decisions in their municipality; plus a scenario for youth leaders (the "Samorząd" quiz before a consultation) | Drafts written | With the guide |
| Extra materials | One-page summary for educators, infographics, student worksheet, educational poster; print run 100 guides, 2 500 worksheets, 100 posters | Outlined | With the guide |
| Methodological documentation | How the quizzes are built and scored | To do | With the guide |
| External quizzes | Quizzes created by five teachers, educators, councils or NGOs, on any civic topic, with the foundation's help | One partner confirmed, several in talks | Indicator in 2027 |
| Survey "Demokracja Młodych 2027" | Diagnostic study of the civic attitudes of 15-29-year-olds (electoral participation, local engagement, understanding of civic rights, trust in public institutions, engaged and passive attitudes); a short quiz (working name "Moje poglądy obywatelskie") appended to the end of other quizzes, plus data of the identity quiz as the values module; each respondent gets a personal result | Methodology report v1 (8 December); questionnaire in progress | Collection starts in 2026, report in 2027 |

The educational quizzes are a growing set: the grant counts eight new ones by the end of 2027, and the external quizzes join them in a group of their own. The section must take a new quiz without a design change. They are listed only on `/edu`: the main catalogue gets no educational category or tab.

### Funding and marking
Binding sources: the agreement (§7), the application (section "Promocja zadania i oznakowanie materiałów"), and NIW-CRSO's "Wytyczne Promocji Zadań Publicznych Finansowanych lub Dofinansowanych z NIW-CRSO" of January 2026.

- **What must be on every material and publication of the task** (agreement §7.1-2, guidelines ch. 4 and 7): the full set of marks - the sign of Komitet do spraw Pożytku Publicznego, the vertical NIW-CRSO sign, and the Fundusz Młodzieżowy sign with the programme's full name - in full colour, together with the sentence "Sfinansowano ze środków Narodowego Instytutu Wolności – Centrum Rozwoju Społeczeństwa Obywatelskiego w ramach Rządowego Programu Fundusz Młodzieżowy na lata 2022–2033". The application adds a clause that the authors alone are responsible for the content.
- **Where on electronic material** (guidelines ch. 6): top or bottom of the material; on a publication, its cover or first page.
- **Look** (guidelines ch. 7-8): full colour on white is preferred; on a plain background up to 20% saturation full colour is allowed with enough contrast; on a darker background the achromatic inverse version; on a non-uniform background a white protective field. All signs the same size. The shortened set (without the programme's full name and the sentence) only where the full one cannot be read, at least 70 px high on screen.
- **Proportion** (agreement §7.2): no smaller than the other marks on the page - in practice, no smaller than the myPolitics and foundation logos it stands next to.
- **The project description page** (guidelines 9.1): already on [gi.org.pl/dotacje](https://gi.org.pl/dotacje), which lists this task with its amount, dates and description. `/edu` links to it rather than duplicating it.
- **On `/edu`**: one strip with the full set, the sentence and the clause at the bottom of every page, on white, linking to the project description. A new website made within the task (guidelines 9.1.7) would also carry the shortened set at the very top; `/edu` is a section of an existing site, so it does not.
- **Neutrality**: everything under the task is civic and non-partisan - no party or electoral content, no campaigning (guidelines 9.3; the outline's rule for the guide and quizzes). The copy says "obywatelski", never "polityczny".
- **Cost of a miss**: 1% of the grant per breach - 1 820 PLN each time (agreement §7.4).

The marks themselves are missing from the foundation's files: Drive and gi.org.pl hold only the PROO set. The official Fundusz Młodzieżowy set is downloaded from niw.gov.pl and kept with the app before anything is published. The sentence is the official one from the guidelines, also where earlier posts used a shorter version.

### Success measures
`/edu` serves the grant's result indicators; its own numbers are leading measures of them.

| Grant indicator | 2026 / 2027 target | What `/edu` contributes | Page measure |
|---|---|---|---|
| 3. New educational quizzes published | 2 / 8 | The public register of the quizzes - the link that proves publication | Quizzes listed; starts from `/edu` |
| 11. Packages of educational materials | 5 (guide 1, scenarios 3, short materials 1) / maintained and updated | The "dedicated educational section" itself - each download is the link the indicator asks for | Guide page views; downloads per file |
| 4. Survey respondents | 5 000 / 20 000 | Explains the survey and sends people to it | Survey page views; clicks to take part |
| 1. Initiatives supported (incl. 5 organisations' quizzes) and 13. Organisations with their own quizzes | 5 / 30 and 0 / 5 | Shows the external quizzes and invites new organisations | Contact clicks from the guide page |
| 7-9. Schools, educators, students in the programme | 0 / 20, 10 / 50, 0 / 2 000 | The entry point for the 2027 school pilot | Teachers reaching the guide; pilot sign-ups (2027) |
| 15. Participants reporting better understanding of their views | 0 / 70% | Where an evaluation form can live | Evaluation responses (2027) |
| 2. Platform users | 50 000 / 450 000 | A share of them | Users entering through `/edu` |

The hard deadline is the end of 2026: at least two educational quizzes and the first version of the materials package must be public by 31.12.2026.

## Opportunity
- **The settlement needs it** - two indicators are verified by links into this section, so the page is evidence as much as a product.
- **A stable address for schools** - teachers will not dig through a catalogue of electoral quizzes; one link in a guide, a poster and a webinar is what reaches them.
- **Off-season life for myPolitics** - the grant's premise is that the platform goes quiet between elections; a civic section gives it a reason to be used all year.
- **Neutral by construction** - separating the civic quizzes from the electoral ones keeps a lesson away from party matching.
- **A seed of the open platform** - the external quizzes shown here are the first public examples of organisations building on myPolitics.

## Risk
- **Content lands late** - the quizzes and the guide depend on volunteers and contractors working into the holidays; the design must work with one quiz, with placeholders for the guide, and grow without a redesign.
- **Missing marks** - without the official Fundusz Młodzieżowy files nothing can be published, and a wrong set costs money.
- **The marking can crowd the product** - a full set of three signs and a long sentence is heavy; placed carelessly it reads like a government site and buries the quizzes.
- **Sensitivity** - young people and schools: no tracking beyond the app's consent rules, no personal data in the survey beyond its metrics, and neutral wording everywhere.

## Decision
GO - ordered by the owner on 2026-12-09, with the work plan: requirements and this document, then the graphic design of the three pages for approval, then the technical specification with an epic and tasks, then the implementation.

Decided by the owner on 2026-12-09:

- **Where** - `/edu` is built in the new myPolitics app, which launches in time for the end-of-year deadline.
- **The funding sentence** - the official wording from the guidelines.
- **Where the educational quizzes are listed** - only on `/edu`; no category or tab in the main catalogue.
- **The guide** - a PDF to download, not a readable page.
- **The survey page** - published as information before the questionnaire is live.
- **Marking** - the full set at the bottom of every `/edu` page, linking to gi.org.pl/dotacje; the official files downloaded from niw.gov.pl.
- **External quizzes** - a separate group next to the programme's quizzes.

Decided with the approved design (2026-12-09):

- **Addresses** - `/edu`, `/edu/poradnik`, `/edu/demokracja-mlodych-2027`.
- **The survey team** - described by role, without names.
- **Way in** - a "myPolitics | Edu" lockup in the header of the `/edu` pages and an "Edukacja" link in the footer; no navigation pill.
- **The "Edu" wordmark** - set from the app's Poppins Bold until the designer delivers one.
- **Designer assets** - the guide's layout, the poster, the infographics and the short materials stay labelled placeholders until delivered.

The technical specification: [myPolitics Edu spec](../../spec/platform/edu.md).
