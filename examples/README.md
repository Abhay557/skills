# Example Documents: What Each Paper Is

This folder shows filled examples. Delete them when you start your own project and write your own papers in `/docs`.

These examples match Blueprint skill version **1.2.0** (changed 2026-12-20).

All example files are for one made-up project called **ClassMark**. It is a simple attendance app for small schools.

- Teachers mark attendance each morning.
- The school admin pays for it. So the business type is B2B: the school pays, teachers use it.
- Parents are not in the first version. That is written clearly in the PRD.

Using one same example project matters. You can see how a line in the BRD becomes a need in the PRD, then a numbered rule in the FRD, then a screen in the UIRD.

## Full names: what each short name stands for

| Short name | Full name | Why it is used, in one line |
|---|---|---|
| BRD | Business Requirements Document | Says why the project exists, before any building |
| MRD | Market Requirements Document | Checks if people will pay, and who the rivals are |
| PRD | Product Requirements Document | Says what version 1 will do, and what it will not do |
| FRD (also FRS) | Functional Requirements Document | Exact rules for each feature, numbered |
| SRS (also SRD) | System Requirements Specification | Whole system rules plus quality needs like speed and safety |
| UIRD | User Interface Requirements Document | Every screen, button, and error message |
| SDD | Software Design Document | Main parts of the system and how data moves |
| TSD | Technical Specification Document (Tech Spec) | Tools, database, APIs, hosting, and safety settings |
| RFC | Request for Comments | One big choice as a proposal to discuss before locking it in |
| design.md | Design System | Colours, fonts, sizes, and shared parts so screens match |
| decisions.md | Decisions Log | Every owner choice with date and reason, never deleted |
| glossary.md | Glossary (word list) | One fixed meaning for each word in the project |
| Terms | Terms of Service | Legal rules between the company and paying schools |
| Privacy | Privacy Policy | What personal data is taken, why, and who sees it |

## Which papers at which size

Not every project needs every paper. Match the papers to the size of the work, from SKILL.md section 6.3:

| Size | Papers |
|---|---|
| Tiny (weekend or hackathon project) | `decisions.md` and a one page PRD with problem, user, main flow, and in and out lists. Nothing else unless the user asks |
| Prototype | `decisions.md`, `glossary.md`, a short PRD with problem, user, main flow, and in and out lists. Add a short `design.md` if there are screens |
| First version | The prototype papers, plus `BRD.md`, a short `MRD.md`, `FRD.md`, `UIRD.md`, and `design.md` |
| Live product | Add `SRS.md`, `SDD.md`, `TSD.md`, RFC files for big choices, and Terms and Privacy drafts |

ClassMark shows live product size, so it has almost every paper. A small project needs far fewer papers. The optional simulated feedback paper is only made when a run happens.

## Read the examples in this order

| Order | File | What it is | Who reads it | When it is made |
|---|---|---|---|---|
| 1 | `attendance-app/decisions.md` | Every choice the user made, kept in date order. Old notes are never deleted. They are replaced by new notes. | Every new session, before any work | First, and then every time a choice changes |
| 2 | `attendance-app/glossary.md` | What each word means in this project. Stops the same word meaning two things. | Everyone, plus the agent | Prototype size and up, and whenever a new word appears |
| 3 | `attendance-app/BRD.md` | Why build it. Problem, goals, limits, money, and what success means. | Owner, team, agent | After first questions about the business |
| 4 | `attendance-app/MRD.md` | Market facts: who pays, rivals, prices. Facts and guesses are kept apart. | Owner and agent | Before building, to test if the idea can work |
| 4A | `attendance-app/validation-feedback.md` | Optional simulated feedback: counts and main reasons from 200 made up Indian expert agents. Guesses, not real interviews. Pilot of 20 first. | Owner and agent | Optional step after a draft MRD, India market only, user OK and paid plan needed |
| 5 | `attendance-app/PRD.md` | What to build: users, main flow, features, and clear in and out lists for version 1. | Whole team and agent | After BRD and MRD |
| 6 | `attendance-app/FRD.md` | Exact rules for each feature, numbered `FR-001`, `FR-002`, and so on. | Developers and testers | After PRD is agreed |
| 7 | `attendance-app/SRS.md` | System rules and quality needs: speed, safety, privacy, working on cheap phones. Numbered `NFR-001` and so on. | Developers and testers | With FRD, for a real product |
| 8 | `attendance-app/UIRD.md` | Every screen, what each button does, and empty or error screens. Numbered `UI-001` and so on. | Developer, designer, tester | With FRD, when screens exist |
| 9 | `attendance-app/design.md` | Colours, fonts, sizes, spacing, and shared parts like buttons. Keeps all screens looking the same. | Designer and developer | When screens are designed |
| 10 | `attendance-app/SDD.md` | Main parts of the system and how they talk to each other. | Developers | Before coding the main parts |
| 11 | `attendance-app/TSD.md` | Tools, language, database, APIs, hosting, safety, and speed limits. | Developers | Before coding, with SDD |
| 12 | `attendance-app/RFC-001-hosting.md` | One big choice written as a proposal: options, good and bad points, final decision. | Owner and developers | Whenever a big or unsure choice comes up |
| 13 | `attendance-app/TERMS_OF_SERVICE.md` | Draft rules between the company and its users. Sample only, not full law text. | Owner, lawyer, users later | When users sign up or pay |
| 14 | `attendance-app/PRIVACY_POLICY.md` | Draft rules for personal data: what is taken, why, who sees it, how long it is kept. | Owner, lawyer, users later | When personal data is taken |
| 15 | `attendance-app/README.md` | List of the example papers with status and last changed date. | Everyone | When there are three or more papers, and kept up to date after that |

## How the papers link together

Take one need and follow it:

1. `BRD.md` says teachers waste about 20 minutes daily on paper registers. That is `BR-001`.
2. `PRD.md` says version 1 lets a teacher mark a full class in under 2 minutes. That is `PR-001`.
3. `FRD.md` writes the exact rules: `FR-011` mark present, absent, or late. `FR-012` save only after all students are marked.
4. `SRS.md` adds quality needs: the page must load in under 3 seconds on a cheap phone, `NFR-001`.
5. `UIRD.md` describes the marking screen, `UI-002`.
6. `FRD.md` style rules repeat in `design.md`: big tap buttons, at least 48 pixels high.
7. `decisions.md` records the owners choice, for example "schools pay, teachers use" as `DEC-2026-...-001`.
8. `RFC-001-hosting.md` records why one hosting choice was picked over another.

If a feature has no number, it does not go into code yet. First it gets a number in the FRD.

## Important notes

- Every example file is marked **Draft**. Draft means not yet agreed by the owner. A real project changes this to Approved only after the owner says yes.
- `TERMS_OF_SERVICE.md` and `PRIVACY_POLICY.md` here are short samples so you can see the shape. They are not legal papers. A real project needs a lawyer.
- Sample prices and market numbers in `MRD.md` are marked as guesses. In a real project, write the source and date, or write Unknown.
- Change the project name, words, and numbers. Copy the header lines and the section headings into your own papers, but leave out the "What this paper is" block and every sample number.
