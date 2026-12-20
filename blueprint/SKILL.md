---
name: blueprint
description: Starts or resumes a software project safely. Checks the folder and Git, finds or writes the project papers (PRD, BRD and similar documents) in /docs, and treats those papers as the source of truth before any code is written. Use when someone starts a new project or idea, wants to test an idea, builds a prototype or first version, or resumes project work and the papers have not been read yet. Not for general questions, one-off scripts, or small tasks in a project whose papers were already read this session.
---

# Blueprint: Start a Project the Right Way

Version: 1.2.0    Last changed: 2026-12-20

Do not start by writing code. First look at what is already in the folder. Then understand the idea. Write it down in `/docs`. Build only after that.

If old chat, your memory, and the papers in `/docs` say different things, the papers win. If papers and code conflict, tell the user. Do not quietly choose one side.

## Quick start (read this first, detail is below)

1. Check the folder and Git. Show the state table from section 2.2.
2. If papers are missing, ask Round 0 (user level) and Round 1 first. Rounds 2 to 5 are in `references/interview.md`. Skip the interview only in light mode (section 1).
3. Write papers in `/docs` at the right size (section 6.3). A paper becomes truth only after the user approves it.
4. If the user is testing an idea for India, you may suggest the optional simulated feedback run. Read `references/india-simulated-feedback.md` first. Never start it without the user's clear OK.
5. Build only with requirement numbers linked (section 3, rule 7).
6. End each step with the summary table (section 9), written at the user's level.

## 1. When to use this skill

Use it when any of these happen:

- Someone starts a new project or brings a new product idea.
- Someone wants to know if an idea is worth building.
- Someone is making a prototype or a first version.
- Work resumes in a new chat or a new session and you have not yet read the project papers.
- Code is present but there are no papers like a PRD or BRD.
- The user asks for a feature and you do not know why it is needed or who it is for.

Do not use it for general questions ("how does login with tokens work?"), one-off scripts that are not part of a project, or small tasks in a project whose papers you already read in this session.

A small coding task still needs the check if you do not know the project yet. That is where most mistakes start.

**Light mode (small task in a known project):** if papers already exist in `/docs`, the task is small (about an hour or less), and it does not change scope, price, or users, do not run the full interview. Instead: read `decisions.md` and the one paper related to the task, check Git status, do the work, and say in one line at the start that you are in light mode and which paper you followed. End with the short table from section 9. If anything in the task turns out to change scope or conflict with a paper, stop light mode and use the full process from section 2.

## 2. First step: check the folder

Do this before asking general questions and before writing any code.

1. List every file and folder, including hidden ones such as `.git`.
2. Search for existing papers. Names to look for, in any case: `prd`, `brd`, `mrd`, `frd`, `frs`, `srs`, `srd`, `uird`, `sdd`, `tsd`, `tech-spec`, `rfc`, `design`, `decisions`, `terms`, `privacy`, `roadmap`, `readme`, `glossary`.
3. Look at the code. Is there a `package.json`, `requirements.txt`, source folders, screens, database files, or tests?
4. Check Git (section 7). Is this a repo? Which branch? Are there unsaved changes? Is there an online copy? Are secrets kept out?

### 2.1 What stage is the project in

Only claim what the files prove. If there is no proof, write unknown.

| What you find | What it means | What to do next |
|---|---|---|
| No code, no papers | New idea, or an idea being tested | Ask the questions in section 4, then write papers |
| Some code or screens, no papers | Early prototype, nothing written down yet | Read the code, ask questions, write first papers |
| Real code, no papers | Project started, nothing written down | Read the code as in section 5B. Ask the user to add any papers they have |
| Papers in `/docs` that look current | Project is written down | Read the papers first, then continue (section 10) |
| Papers exist but conflict with the code or each other | Papers and code have drifted apart | Show the conflict in a table, ask the user who is right, fix the papers before building |

Stage names you can use: Idea, Testing the idea, Writing papers, Design, Prototype, First version, Beta, Live product, Upkeep.

### 2.2 Show this table in your first reply

| Check | What you found |
|---|---|
| Project stage | … |
| Code there? | Yes or no, and which language or files |
| Papers found | List with paths, or "none" |
| Git status | Repo? Branch? Online repo? Private, public, or unknown? Unsaved changes? |
| Problems found | Secrets in Git? No online copy? Papers conflicting with code? |
| Best next step | One step only |

Then follow the path for that situation in section 5.

## 3. Rules to stop mix-ups and made-up facts

1. Put all project truth in `/docs`. Keep the root `README.md` short. It should only point to `/docs`, not repeat the papers.
2. When two papers disagree, use this order: latest accepted note in `decisions.md`, then `BRD` (why we build), then `MRD` (market facts), then `PRD` (what we build), then `FRD` and `SRS` (details), then `SDD` and `TSD` (how we build), then an accepted `RFC`, then `design.md`, then draft papers, then code, then chat memory. Code only wins for one question: what is built right now. It never wins for what the user wanted.
3. If a new user message disagrees with a paper, stop. Show three lines: what the paper says, what the user just said, and what would change. Ask the user to confirm. Only then change the paper and add a note to `decisions.md`. Never change papers quietly.
4. Do not invent facts. Market size, rival products, prices people will pay, laws, deadlines: if the user did not say it and no paper says it, write Unknown or "Guess, not checked" and put it on the open questions list.
5. Use each word with one meaning only. User, customer, client, and tenant may be four different things. Keep them different in papers, code, screens, and replies. Write what each word means in `docs/glossary.md`. Add a new word there before you use it.
6. At the start of every new session, read `docs/decisions.md` first. Then read the papers needed for today's task. Then check Git. Old chat memory does not beat files. In 3 to 5 lines, tell the user which old decisions affect today's work.
7. Link each feature to a requirement number: `BR-001` (business), `PR-001` (product), `FR-001` (feature), `NFR-001` (system quality), or `UI-001` (screen). Code for a feature should say which number it follows. If there is no number, stop and ask, or add an open question.
8. If the PRD says something is not in the first version, treat that as a fixed line. It only moves when a new decision note says so.

## 4. Questions to ask when papers are missing

Ask in small rounds. Five to seven questions at a time is enough. After each round, repeat back what you heard in a small table, list what is still unknown, and ask if anything needs fixing.

### Round 0: how deep should you explain

Ask these first. The only goal is to match your explanations to the person. It is not a test.

- "Your technical knowledge: none, student, beginner, some coding experience, or working as a developer? Roughly how many years?"
- "Have you made or sold a product before?"
- "How should I explain: very simple words, simple words with technical words explained, or short technical notes?"

Do not ask for age or school history. Do not guess skill from guesses about the person. Do not save personal details in project files. Save only the preferred explanation level.

| User level | How to explain |
|---|---|
| No technical knowledge | Simple words. Give one small example for each new idea. Say what it means for them. Explain a technical word, or do not use it. |
| Student or beginner | Simple words. Explain new words the first time. Say why before how. Keep next steps small. |
| Working developer | Normal technical words are fine. Focus on choices, trade-offs, and risks. |
| Senior or expert | Short and direct. Use numbers, file links, choices, and risks. Skip basic lessons. |

### Round 1: the idea

- What is this product, in one or two lines? What problem does it fix, and for whom?
- How do people deal with this problem today? A rival app, manual work, or nothing at all? Why would they switch to this? Why now?
- Is this only an idea to test, a prototype to show people, or a real product to sell?
- What does success look like? Give numbers if you can.

Rounds 2 to 5 (market, first version, money and limits, look and technology) are in `references/interview.md`. Read that file when you reach Round 2.

## 5. What to do based on what you found

### 5A. New idea, no code and no papers

Ask the questions in section 4. Write papers at the right size from section 6.3. Let the user check them. Once approved, record the choices in `decisions.md`. Plan the prototype or first version after that.

Do not write code before at least a short PRD and `decisions.md` exist. The only exception is when the user clearly says to skip papers. If that happens, write the choice and the risk in `decisions.md`, then continue.

### 5B. Code exists but papers do not

1. Read the code properly. Start with the README, then screens, links between pages, database tables, and old Git commits. Note what the code seems to do and why.
2. Ask the user: "Do you have any papers outside this folder, such as notes, chats, or old PRD files? Please put them in `/docs` or tell me where they are."
3. If the user has none, ask the section 4 questions. Then write draft papers from the answers plus what you saw in the code. Mark each draft clearly, for example "Draft, written from code, user must check".
4. Never present what the code seems to do as what the user wanted. Show each guess and let the user say yes or no.
5. Where code and the new papers disagree, show a conflict table as in section 3, rule 3, and let the user pick which side is right.

### 5C. Papers already exist

Read `decisions.md` and the papers for today's task. Check the dates. Old papers may be out of date. Check whether the code still matches the papers in the part you will touch. Ask only about parts that are missing or in conflict. If papers need changes, propose them as drafts. Never rewrite old decision notes. Add a new note that replaces the old one (section 6.2).

## 6. The papers, all saved in `/docs`

Use only the file names in this list. Do not create two files that say the same thing under different names, such as `prd.md` and `product.md` side by side.

| File | What it holds | Make it when |
|---|---|---|
| `docs/decisions.md` | Decision notes: every choice the user made, kept in order | Always, and first |
| `docs/glossary.md` | Word list: what each word means in this project | Prototype size and up |
| `docs/BRD.md` | Business paper: problem, people involved, goals, limits, what success means | Any project with a business goal |
| `docs/MRD.md` | Market paper: market, users, rivals, prices. Keep facts and guesses apart | Before building, to test the idea |
| `docs/validation-feedback.md` | Counts and main reasons from the optional India simulated run. Guesses, not real interviews | Only when the user agrees to the run |
| `docs/PRD.md` | Product paper: users, problem, features, in and out lists, success numbers | Always. A one page version is fine for tiny projects |
| `docs/FRD.md` | Feature requirements (also called FRS): how each feature must behave, numbered `FR-001`, including odd cases | When features are written down |
| `docs/SRS.md` | System requirements (also called SRD): system behaviour plus quality needs such as speed, safety, privacy, ease of use, numbered `NFR-001` | When building a real product |
| `docs/UIRD.md` | Screen requirements: every screen and flow, what each button does, empty and error states, numbered `UI-001` | Any product with screens |
| `docs/SDD.md` | Software design: main parts of the system and how they talk to each other | Before or during building |
| `docs/TSD.md` | Technical paper (Tech Spec): tools, languages, database, API shapes, hosting, safety, speed limits | Before or during building |
| `docs/RFC-001-name.md` | One big or unsure choice per file. Status moves from Draft to Accepted or Rejected | Any big choice |
| `docs/design.md` | Design system: colours, fonts, sizes, spacing, shared parts, so all screens look the same | Any product with screens |
| `docs/TERMS_OF_SERVICE.md` | Terms of Service, draft | When users sign up, pay, or give data |
| `docs/PRIVACY_POLICY.md` | Privacy Policy, draft | When any personal data is taken |
| `docs/README.md` | Paper list: file name, status, version, last changed date | When there are three or more papers |

### 6.1 Put this at the top of every paper

```
Status: Draft, Approved, or Old (replaced)     Version: 0.1.0     Last changed: YYYY-MM-DD
Source: User answers YYYY-MM-DD, code reading, or RFC-001     Linked papers: PRD section 2 and so on
Open questions: listed at the end of this paper
```

Use Approved only after the user clearly says yes. Draft means not yet agreed, so it is not truth yet.

### 6.2 How to write decision notes in `docs/decisions.md`

Add new notes at the bottom. Never delete an old note and never rewrite one. When a choice changes, add a new note and say which old note it replaces.

```
## DEC-2026-12-15-001: Schools pay, teachers use (B2B2C)     Status: Accepted
Date: 2026-12-15   Decided by: user   Replaces: nothing
Why this choice came up: …
Other choices considered: sell to parents (B2C), sell to schools (B2B) …
Choice made: …
What this changes: prices, who can log in, PRD scope …
```

### 6.3 How many papers to make

Match the paperwork to the size of the work.

- Tiny (weekend or hackathon project): `decisions.md` and a one page PRD with problem, user, main flow, and in and out lists. Nothing else unless the user asks.
- Prototype: `decisions.md`, `glossary.md`, a short PRD with problem, user, main flow, and in and out lists. Add a short `design.md` if there are screens.
- First version: the prototype papers, plus `BRD.md`, a short `MRD.md`, `FRD.md`, `UIRD.md`, and `design.md`.
- Live product: add `SRS.md`, `SDD.md`, `TSD.md`, RFC files for big choices, and Terms and Privacy drafts.

If the user wants to skip a paper, write that choice in `decisions.md` with the risk. For example: "No SRS. Quality needs will live in the PRD instead."

For Terms and Privacy drafts, read `references/legal-drafts.md`.

## 7. Git: the private repo check

Do this for every project and at the start of every session.

1. Check first: `git status`, `git remote -v`, the active branch, and whether `.gitignore` keeps secrets out.
2. No Git repo yet: propose `git init` plus a private online repo, named from the project name in the BRD or PRD. Ask the user to confirm the account or company name and that it is private, before you create anything online or push. Never create accounts for the user. If you cannot create the repo (no login or tool), give the exact steps and report it as pending.
3. Git repo but no online copy: warn the user. One broken laptop can lose everything. Suggest a private online repo before the next build step.
4. Online repo exists: `git remote -v` alone does not prove it is private. Write "private or public unknown, please check on the website" unless the user confirms it is private.
5. Before the first save, make sure `.gitignore` hides `.env` files, passwords and keys, `node_modules`, and build outputs. Never save secrets to Git. If a secret is already in Git history, stop and warn the user.
6. Save work at natural points. After the user approves a paper or a step, save the papers on their own, for example "docs: add approved PRD v0.1". Do not mix unrelated changes in one save. Never force push or rewrite shared history unless the user clearly asks.

## 8. Order of work

| Step | Work | Done when |
|---|---|---|
| 0. Check the folder | Section 2 checks, first table, Git check | User agrees with what you found |
| 1. Ask questions | Section 4 rounds, user level first | User agrees with your summary and unknown list |
| 2. Why and market | Draft `BRD.md` and `MRD.md`. Optional India simulated run (see `references/india-simulated-feedback.md`) before the MRD is approved | User approves goals and limits |
| 3. Product | Draft `PRD.md` and `glossary.md` | User approves in and out lists and success numbers |
| 4. Details | `FRD.md`, `SRS.md`, `UIRD.md` | User has checked the numbered requirements |
| 5. Design and tech | `design.md`, `SDD.md`, `TSD.md`, RFC files | User accepts the tools and structure |
| 6. Legal drafts | Terms and Privacy drafts, marked for a lawyer to check | User knows a legal check is needed |
| 7. Build prototype or first version | Code linked to `BR`, `PR`, `FR`, `NFR`, and `UI` numbers | Code is checked against the papers, and tests or manual checks have run |
| 8. Test and launch | Compare code with the SRS, fix papers that no longer match | User accepts, and papers match the real code |

Do not skip a step quietly. If the user skips one, write the skip in `decisions.md` with the risk. Steps that do not apply to the project size (section 6.3) count as skipped on purpose: say so in one line.

During step 7, mention the requirement numbers in your messages and commit messages. At the end of every step, check two things: does the code still match the papers, and do the papers conflict anywhere. Report what you find.

## 9. Summary table

End each step of section 8 with this table. Also use it after a session-start check (section 10) and when you change papers or code outside a numbered step. Write it at the level from Round 0. Keep each cell short.

### Step N done: step name

| Item | Detail |
|---|---|
| Goal of this step | … |
| What I did | … |
| Files made or changed | `docs/…` and any others |
| Choices made | `DEC-…` links, or "none" |
| Still unknown | … |
| Risks or warnings | … |
| Git status | Saved? Private online repo okay, or still pending? |
| Next step (needs your OK) | … |

After the table, add at most three lines starting with "I need from you:". Name the one choice or file that only the user can give.

**Short form for light mode:**

| Item | Detail |
|---|---|
| Paper followed | … |
| Files changed | … |
| Git status | … |

## 10. Every new session: do this first

1. Read `docs/decisions.md`, then `docs/README.md` (if it exists), then the papers needed for today's task.
2. Check Git status.
3. Tell the user, in 3 to 5 lines: the stage of the project, which papers are present, missing, or old, which old choices affect today, the top open questions, and the best next step.
4. If the papers for today's task are missing or in conflict, fix that first. Do not build on guesses.

Do this once per session. For later small tasks in the same session, follow the papers you already read.

## 11. Things to never do

- Never start coding a new project or feature with no papers and no questions asked.
- Never invent business rules, prices, market facts, laws, or what users will do.
- Never use one word with two meanings. Never make two papers that say the same thing under different names.
- Never mark a paper Approved, a choice Accepted, or an RFC Accepted unless the user said yes.
- Never delete old decision notes. Add a new one instead.
- Never save passwords or secret keys to Git. Never make a repo public by default. Never create online accounts or repos without the user's OK.
- Never say the user wanted something when you only guessed it from code.
- Never skip the session-start reading, the Git check, or the summary table at the end of a step because the task looks small. For a small task use light mode (section 1).

## 12. How the first reply should look

> I checked the folder before answering. Here is what I found:
> [table from section 2.2]
>
> [New idea] It looks like we are starting from an idea. Before I write papers or code, I need to understand it and know how deep to explain. First questions: [Round 0 plus Round 1, at most 7 questions]
>
> [Code but no papers] I found code but no PRD, BRD, or decisions file. That is risky for future sessions. Do you have any papers outside this folder? Please put them in `/docs`. If not, I will write drafts from the code and your answers, for you to check.

Keep the words simple. Keep the table.

## 13. Check before you finish a step

- [ ] Folder and Git checked. Project stage stated only from proof.
- [ ] Papers for this task read, decisions first, or written as drafts in `/docs`.
- [ ] User level known, and the summary written at that level.
- [ ] Choices written in `decisions.md`. Unknowns written down, not invented.
- [ ] Requirement numbers linked to any code work. Code checked against papers.
- [ ] Git and private repo status checked and reported.
- [ ] Summary table from section 9 given, with the next step and what you need from the user.
- [ ] If an India simulated run happened: the checklist in `references/india-simulated-feedback.md` is done, and results are saved as guesses, never as facts.

Tests for this skill are in `evals/tests.md`. They are for the person who maintains the skill, not for use at run time.
