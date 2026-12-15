# Blueprint Skill

Blueprint is a skill file for AI coding agents. It tells the agent how to start a project in a proper way, instead of jumping straight into code and making things up.

The full rules are in [skill.md](skill.md). This README is only a short guide.

## The problem it fixes

When a new project starts, agents often:

- Start coding before understanding the idea
- Guess who the users are and what they need
- Mix up words like user, customer, and client
- Forget choices made in old sessions
- Build features that were never agreed on

Blueprint stops this by making the agent write things down first.

## How it works

1. The agent checks the folder first. It looks for code, existing papers such as PRD and BRD, and Git status.
2. It works out what stage the project is in: new idea, prototype, started but not written down, or already documented.
3. If papers are missing, it asks simple questions in small rounds. Questions cover the idea, users, market, business type such as B2B or B2C, place based limits, money, time, and risks.
4. It also asks about the user: age range if the user wants to say, studies, and technical knowledge. This is only so explanations match the user's level.
5. It writes papers in a `/docs` folder. These papers decide what is true for the project.
6. It checks Git and makes sure there is a private online repo, so work is not lost.
7. After each step, it gives a short summary in a table and asks for the user's OK before moving on.

## Papers it creates in `/docs`

| File | What it holds |
|---|---|
| `docs/decisions.md` | Every choice the user made, kept in order and never deleted |
| `docs/glossary.md` | What each word means in this project |
| `docs/BRD.md` (Business Requirements Document) | Why build it: problem, goals, limits, success |
| `docs/MRD.md` (Market Requirements Document) | Market, users, rivals, and prices |
| `docs/validation-feedback.md` | Optional India simulated feedback counts. Made up expert agents, not real interviews |
| `docs/PRD.md` (Product Requirements Document) | What to build: users, features, and what is in or out of the first version |
| `docs/FRD.md` (Functional Requirements Document) | How each feature must behave, with numbers like `FR-001` |
| `docs/SRS.md` (System Requirements Specification) | System behaviour and quality needs like speed and safety |
| `docs/UIRD.md` (User Interface Requirements Document) | Screens, flows, and what each button does |
| `docs/SDD.md` (Software Design Document) | Main parts of the system and how they talk to each other |
| `docs/TSD.md` (Technical Specification Document) | Tools, languages, database, hosting, and safety choices |
| `docs/RFC-001-name.md` (Request for Comments) | One big choice per file, agreed or rejected by the user |
| `docs/design.md` | Colours, fonts, sizes, and shared screen parts |
| `docs/TERMS_OF_SERVICE.md` | Draft terms for users. Needs a lawyer to check |
| `docs/PRIVACY_POLICY.md` | Draft privacy rules for personal data. Needs a lawyer to check |
| `docs/README.md` | List of all papers with status and last changed date |

For a small prototype, only a few papers are made: `decisions.md`, `glossary.md`, a short PRD, and a short `design.md` if there are screens. More papers are added as the project grows.

## Main rules for the agent

- Papers in `/docs` decide what is true. Old chat and memory do not beat the files.
- Never invent facts. If something is not known, write Unknown and ask.
- Use each word with one meaning only, everywhere.
- Every new session starts by reading `decisions.md` and checking Git status.
- Never save passwords or secret keys to Git. Keep repos private by default.
- End every step with a summary table written at the user's level.

## How to use it

Copy the skill into your agent's skills folder and turn it on for project work. If your agent expects the standard layout, put the file at `blueprint/SKILL.md` with the same content. The name inside the file is already set to `blueprint`.

Once it is on, just start a project the normal way, for example:

```text
I want to build an app for a school attendance system. Help me start it.
```

The agent should then check the folder first, show what it found, and ask its first round of questions before writing any code.

## Files in this repo

| File | What it is |
|---|---|
| `skill.md` | The blueprint skill itself. This is the file agents read |
| `README.md` | This guide |
| `examples/` | Filled example papers for a made up school attendance app, plus a guide that explains each paper. Start at [examples/README.md](examples/README.md) |
