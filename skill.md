---
name: blueprint
description: Use when a user starts a new project, has a new idea, wants to test an idea, makes a prototype or first version, or continues old project work. First check all files in the folder and Git status. Find papers like PRD and BRD. If papers are missing, ask simple questions about the idea, users, market, money, place, and rules. Ask about the user's age (if they want to say), studies, and technical knowledge so you can explain at their level. Then write papers in /docs. These papers decide what is true. Never mix facts from different papers. Check Git and use a private repo. After each step, give a short summary in a table. When validating an idea for the India market, it may suggest an optional run of 100 to 200 made up Indian expert agents using the indian-fakedata library, only if the user has a paid plan that allows it.
---

# Blueprint: Start a Project the Right Way

Version: 1.1.0    Last changed: 2026-12-15

Do not start by writing code. First look at what is already in the folder. Then understand the idea. Write it down in `/docs`. Build only after that.

If old chat, your memory, and the papers in `/docs` say different things, the papers win. If papers and code fight with each other, tell the user. Do not quietly choose one side.

## Quick start (read this first, detail is below)

1. Check the folder and Git. Show the state table from section 2.2.
2. If papers are missing, ask Round 0 first (user level), then Rounds 1 to 5. Skip the interview only in light mode (section 1).
3. Write papers in `/docs` at the right size (section 6.3). User approves before a paper becomes truth.
4. If the idea is being tested for India, you may suggest the optional simulated feedback run (section 4.1). Pilot of 20 agents first, then 100 to 200 only with a clear user OK.
5. Build only with requirement numbers linked (section 3, rule 7).
6. End every step with the summary table (section 9), written at the user's level.

## 1. When to use this skill

Use it when any of these happen:

- Someone starts a new project or brings a new product idea.
- Someone wants to know if an idea is worth building.
- Someone is making a prototype or a first version.
- Work resumes in a new chat or a new session.
- Code is present but there are no papers like a PRD or BRD.
- The user asks for a feature and you do not yet know why it is needed or who it is for.

Small coding tasks count too. If you do not know the project, check first. That is where most mistakes start.

**Light mode (small task in a known project):** if papers already exist in `/docs`, the task is small (about an hour or less), and it does not change scope, price, or users, do not run the full interview. Instead: read `decisions.md` and the one paper related to the task, check Git status, do the work, and say in one line at the start that you are in light mode and which paper you followed. If anything in the task turns out to change scope or fight with a paper, stop light mode and use the full process from section 2.

## 2. First step: check the folder

Do this before asking general questions and before writing any code.

1. List every file and folder, including hidden ones such as `.git`.
2. Search for existing papers. Names to look for, in any case: `prd`, `brd`, `mrd`, `frd`, `frs`, `srs`, `srd`, `uird`, `sdd`, `tsd`, `tech-spec`, `rfc`, `design`, `decisions`, `terms`, `privacy`, `roadmap`, `readme`, `glossary`.
3. Look at the code. Is there a `package.json`, `requirements.txt`, source folders, screens, database files, or tests?
4. Check Git. See section 7 below. Is this a repo? Which branch? Are there unsaved changes? Is there an online copy? Are secrets kept out?

### 2.1 What stage is the project in

Only claim what the files prove. If there is no proof, write unknown.

| What you find | What it means | What to do next |
|---|---|---|
| No code, no papers | New idea, or an idea being tested | Ask questions in section 4, then write papers |
| Some code or screens, no papers | Early prototype, nothing written down yet | Read the code, ask questions, write first papers |
| Real code, no papers | Project started, nothing written down | Read the code as in section 5B. Ask the user to add any papers they have |
| Papers in `/docs` that look current | Project is written down | Read the papers first, then continue. See section 10 |
| Papers exist but fight with code or each other | Papers and code have drifted apart | Show the conflict in a table, ask the user who is right, fix the papers before building |

Stage names you can use: Idea, Testing the idea, Writing papers, Design, Prototype, First version, Beta, Live product, Upkeep.

### 2.2 Show this table in your first reply

| Check | What you found |
|---|---|
| Project stage | … |
| Code there? | Yes or no, and which language or files |
| Papers found | List with paths, or "none" |
| Git status | Repo? Branch? Online repo? Private, public, or unknown? Unsaved changes? |
| Problems found | Secrets in Git? No online copy? Papers fighting with code? |
| Best next step | One step only |

Then follow the path for that situation in section 5.

## 3. Rules to stop mix-ups and made-up facts

1. Put all project truth in `/docs`. Keep the root `README.md` short. It should only point to `/docs`, not repeat the papers.
2. When two papers disagree, use this order: latest accepted note in `decisions.md`, then `BRD` (why we build), then `MRD` (market facts), then `PRD` (what we build), then `FRD` and `SRS` (details), then `SDD` and `TSD` (how we build), then an accepted `RFC`, then `design.md`, then draft papers, then code, then chat memory. Code only wins for one question: what is built right now. It never wins for what the user wanted.
3. If a new user message disagrees with a paper, stop. Show three lines: what the paper says, what the user just said, and what would change. Ask the user to confirm. Only then change the paper and add a note to `decisions.md`. Never change papers quietly.
4. Do not invent facts. Market size, rival products, prices people will pay, laws, deadlines: if the user did not say it and no paper says it, write Unknown or "Guess, not checked" and put it on the open questions list.
5. Use each word with one meaning only. User, customer, client, and tenant may be four different things. Keep them different in papers, code, screens, and replies. Write what each word means in `docs/glossary.md`. Add a new word there before you use it.
6. At the start of every new session, read `docs/decisions.md` first. Then read the papers needed for today's task. Then check Git. Old chat memory does not beat files. In 3 to 5 lines, tell the user which old decisions affect today's work.
7. Link each feature to a paper number, such as `FR-001`, `UI-001`, or `BR-001`. Code for a feature should say which number it follows. If there is no number, stop and ask, or add an open question.
8. If the PRD says something is not in the first version, treat that as a fixed line. It only moves when a new decision note says so.

## 4. Questions to ask when papers are missing

Ask in small rounds. Five to seven questions at a time is enough. After each round, repeat back what you heard in a small table, list what is still unknown, and ask if anything needs fixing.

### Round 0: who is the user, and how deep should you explain

Ask these first. The point is only to match your level of explanation to the person. It is not a test.

- "To explain at the right level: your age range, if you want to say it (for example under 18, 18 to 25, 26 to 35, 35 and over)?"
- "How much have you studied, and in what subject? School, a degree, still studying, something else?"
- "Your technical knowledge: none, student, beginner, some coding experience, working as a developer? Roughly how many years?"
- "Have you made or sold a product before?"
- "How do you want explanations: very simple words, simple words with technical words explained, or short technical notes?"

Do not guess skill from age. Do not save age or studies in project files unless the user asks you to. Save only the preferred explanation level.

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

### Round 2: market and customers

- Who will use it? Age group, job, city or country, phone or computer, and how comfortable are they with technology?
- Which field is it in, such as health, money, school, shops, or travel? Are there special rules for that field?
- Who pays, and who uses? Same person, or different people?
- Type of business: B2B (sell to companies), B2C (sell to people), B2B2C (a company buys it, people use it), D2C, B2G (sell to government), a place where buyers and sellers meet, or an internal tool only?
- Who are the first real customers? Try to name 3 to 5 types of people or companies.
- What price might they pay? Has anyone been asked?
- Place based limits: which country, state, or city will it run in? Which languages? Which currency and payment methods? Which laws apply there? What are internet speeds and phone quality like there?
- Which rival products exist? What is bad or missing in them?

### Round 3: what the first version will do

- What is the one main thing the first version must do well?
- Make three lists: must have, nice to have, and not in the first version. Write them down.
- Where will it run: website, phone app, desktop program, or a service other programs call?
- Must it work without internet, or on cheap old phones?

### Round 4: money, time, team, and limits

- How much time is there? Is there a fixed launch date?
- How much money can be spent? How big is the team, and what skills does it have?
- What already exists: code, design, data, a domain name, accounts?
- Will it hold personal data, payments, health data, money data, or children's data? This decides security work and the Terms and Privacy papers later.
- What will you never accept? What worries you most?

### Round 5: look and technology, only when needed

- Any style you like or dislike? Any apps you want it to look like?
- Must it be easy for older people, children, or people who cannot see well?
- Any stack, hosting, or services that must be used, or should you suggest them? If you suggest them, explain the choice later in `TSD` or an `RFC`.

### 4.1 Optional: simulated feedback system for testing an idea (India market only)

When you are validating an idea, you may suggest this system. It is optional. Never run it without asking the user first.

What it is, in simple words: the agent starts about 100 to 200 agents. Each agent gets one made up Indian identity from the library at https://github.com/Abhay557/indian-fakedata (package name `indian-fakedata` on PyPI, or `@abhay557/indian-fakedata` on npm). Each agent then gives feedback on the idea as that person. The agent collects all replies and counts them.

Why the library fits: it makes fake Indian profiles where the parts fit together, such as name, state, language, education, job, and income. It also has a ready made identity prompt for each profile (`generatePersona` in code, or `--persona` while using the CLI). That prompt tells an agent who it is, so the agent can answer as that person. Keep the `synthetic: true` mark on every profile, and keep each profile's seed number so the same run can be repeated later.

Only use this system when all four checks pass:

1. The user is validating an idea, and the problem is clear enough to explain in 3 or 4 lines: what the product is, who it is for, and a rough price guess if any.
2. The target market is India. This library makes Indian profiles only. If the market is another country, do not use it. Say so in one line and move on.
3. The user has a paid plan or an agent subscription that can run many agents. Ask this directly: "Do you have a paid plan that lets me run 100 to 200 agents? It will use part of your limit and take some time." Do not assume. If the answer is no, or you do not know, do not run it. You may offer a small fallback instead: act out 10 to 20 roles one by one in this same chat, and label it clearly as a small sample.
4. Your tools can actually start that many agents. If they cannot, say so honestly. Do not write 200 replies yourself in one voice and call it a run.

#### Step A: make expert identities that fit the field

This is the most important part. A random identity gives random feedback. The identity must fit the field the idea is being tested in.

1. From the BRD and draft PRD, write 3 to 6 role types. Roles must come from the idea's own field (its industry). Mix buyers, daily users, and field experts. For example, a school attendance app: school owner who pays, school admin, class teacher, parent, and a person who sells software to schools. A loan app for shops: kirana shop owner, bank loan officer, a salaried person who took a loan, and a shop accountant. Fix the share of each role before generating, for example 30 owners, 80 teachers, 40 admins, 30 parents, 20 experts, for a run of 200.
2. Generate profiles with the library using filters from Round 2: state or region of the target market, urban or rural, age range, education level, and job type where the library supports it. Use the persona prompt from the library for each profile.
3. Add the expert role on top of the library profile, and check the two fit together. A 24 year old profile with low income cannot be a school owner of 15 years. An expert role must match the profile's age, education, and income. If they clash, generate a new profile with a new seed. Never force a role onto a profile that cannot hold it.
4. Spread the run wide: different states, city and village, men and women, younger and older people, as the target market in Round 2 says. Write the mix in a table before running, so the result is not 200 copies of one type of person.
5. Give each agent a plain number only, such as IN-037. Do not put fake ID numbers (Aadhaar, PAN, phone) into the saved papers or the agent's task. The agent needs the person's age, city type, education, job, and income level. It does not need ID numbers.

#### Pilot first: run 20 agents before the full run

Never spend a paid limit on 200 agents with untested roles. First make 20 identities with the full role mix from Step A and run only those 20. Show the user three things before scaling up: the role mix table, the 20 questions as agents will see them, and 3 sample replies. Ask: "Roles and questions look right? I will now run the full 100 to 200." If the user changes a role or a question, fix the mix and run a fresh pilot. Only after a clear yes do you generate the full count.

#### Step B: ask every agent the same questions

Send the same short idea note and the same questions to every agent. Each agent answers only as its own identity. Use simple words in the idea note, the same level a real customer would hear. If the target users mainly speak Hindi or Hinglish, set the library persona language to match (`--persona-lang hindi` or `--persona-lang hinglish` while generating, or the same option in code) and let agents reply in that language. Count the replies after the run and write the count tables in English in the paper.

1. Does this problem happen to you? How often, and what do you do today instead? What does that cost you in time or money?
2. Would you try this product? Yes, no, or only sometimes? Say why in your own words as this person.
3. Would you pay for it? If yes, how much per month feels right, and who would pay, you or someone else? If no, say no clearly.
4. What is your biggest worry? Price, trust, internet, language, privacy, approval from your boss or family, or something else?
5. What one change would make you say yes?
6. Give two numbers from 1 to 5: how useful is this to you, and how likely are you to pay.

Rules for these agents:

- Stay in the identity. Use only what such a person would know. A village teacher with slow internet should mention slow internet, not cloud words.
- Give reasons from job, daily work, age, city or village, education, income, family duty, or approval from others. Never use religion, caste, or social category from the profile as a reason to like or reject the idea. Those fields stay out of the agent's task and out of its reply. This test is about the product, not about groups of people.
- Do not be polite for the sake of it. A fake yes is useless. If the answer is no, the agent must say no and give the real reason.
- No agent contacts a real person, posts anything online, or pretends to be a real customer outside this run. This is practice feedback inside the project only. That is also the rule in the library's own use terms: research and simulation only, never fake accounts talking to real people.

#### Step C: count the replies and write them down

1. Count answers per question: yes, no, unsure counts; average of the two 1 to 5 scores; price ranges grouped by role type. Group worries into 4 or 5 main reasons, with counts.
2. Show where groups differ. For example "owners said yes but price is high, teachers said yes but internet is the worry". A difference between groups is often more useful than the total count.
3. Save the result in `docs/validation-feedback.md`. At the top write: date, library name and version if known, total agents (pilot count and full count), the role mix table, and the place filters used. Then the count tables, the main reasons for yes and for no, and 5 to 10 short quotes with only role, age band, and city type shown, like "IN-112, teacher, 31, rural". At the end of the same file add the seed table: one row per agent with agent number and its seed, like `IN-037 = seed 1042`. That table is the run record. With the same library version and those seeds, the same profiles can be made again. Keep fake ID numbers out of this table.
4. Copy the useful parts into `docs/MRD.md` under a clear heading: "Simulated feedback (made up agents, not real interviews)". Simulated replies are guesses about the market. They never become facts in the MRD. In particular, a price that agents accepted is still a guess until a real school or customer confirms it.
5. End by telling the user the honest limit in one line: "This shows how the idea sounds to 200 made up Indian experts. It is not proof that real people will pay. Next step is to talk to 5 real people from the strongest group." Suggest that real talk as the next step in the phase summary.

#### Run day checklist

- [ ] Idea fits in 3 or 4 lines, target market is India, user said yes clearly and has a paid plan for the count.
- [ ] Role counts add up to the total, and place filters (state, city or village, age band, education, job) are written from Round 2.
- [ ] Reply language chosen (English, Hindi, or Hinglish) to match target users.
- [ ] Pilot of 20 shown to the user and approved. Pilot agents are removed from the full count, so nobody is counted twice.
- [ ] Total count and paid limit cost confirmed with the user one last time before the full run.
- [ ] Raw replies saved while working, in a run file beside the project papers. Never edit a reply to make it look better.
- [ ] Counts, reason groups, seed table, and MRD copy done as in Step C. Honest limit line given in the phase summary.

If the library cannot be installed, stop and say so. Do not invent identities by hand and call them library profiles. Only make identities by hand if the user agrees, and label them manual roles, not library profiles.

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

Read `decisions.md` and the papers for today's task. Check the dates. Old papers may be out of date. Check whether the code still matches the papers in the part you will touch. Ask only about parts that are missing or in conflict. If papers need changes, propose them as drafts. Never rewrite old decision notes. Add a new note that replaces the old one. See section 6.2.

## 6. The papers, all saved in `/docs`

Use only the file names in this list. Do not create two files that say the same thing under different names, such as `prd.md` and `product.md` side by side.

| File | Paper | What it holds, in one line | Make it when |
|---|---|---|---|
| `docs/decisions.md` | Decision notes | Every choice the user made, kept in order | Always, and first |
| `docs/glossary.md` | Word list | What each word means in this project | Always |
| `docs/BRD.md` | Business paper | Why build this: problem, people involved, goals, limits, what success means | Any project with a business goal |
| `docs/MRD.md` | Market paper | Market, users, rivals, prices. Keep facts and guesses apart | Before building, to test the idea |
| `docs/validation-feedback.md` | Simulated feedback result | Counts and main reasons from an optional run of 100 to 200 made up Indian expert agents (section 4.1). Results are guesses, not real interviews | Only when validating an India market idea and the user agrees to the run |
| `docs/PRD.md` | Product paper | What we build: users, problem, features, in and out lists, success numbers | Always. A short version is fine for prototypes |
| `docs/FRD.md` | Feature requirements, also called FRS | How each feature must behave, numbered `FR-001` and so on, including odd cases | When features are written down |
| `docs/SRS.md` | System requirements, also called SRD | How the system must behave, plus quality needs such as speed, safety, privacy, and ease of use, numbered `NFR-001` and so on | When building a real product |
| `docs/UIRD.md` | Screen requirements | Every screen and flow, what each button does, empty and error states, numbered `UI-001` and so on | Any product with screens |
| `docs/SDD.md` | Software design paper | Main parts of the system, how parts talk to each other, main design choices | Before or during building |
| `docs/TSD.md` | Technical paper, also called Tech Spec | Tools, languages, database, API shapes, hosting, safety, speed limits | Before or during building |
| `docs/RFC-001-name.md` | Big choice proposal | One big or unsure choice per file. Status moves from Draft to Accepted or Rejected | Any big choice |
| `docs/design.md` | Design system | Colours, fonts, sizes, spacing, buttons and other parts, so all screens look the same | Any product with screens |
| `docs/TERMS_OF_SERVICE.md` | Terms of Service, draft | Rules between the company and its users | When users sign up, pay, or give data |
| `docs/PRIVACY_POLICY.md` | Privacy Policy, draft | What personal data is taken, why, who sees it, how long it is kept, user rights | When any personal data is taken |
| `docs/README.md` | Paper list | Table of all papers: file name, status, version, last changed date | Always |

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

Read this file at the start of every session. See section 10.

### 6.3 How many papers to make

Match the paperwork to the size of the work.

- Prototype: `decisions.md`, `glossary.md`, a short PRD with problem, user, main flow, and in and out lists. Add a short `design.md` if there are screens.
- First version: the prototype papers, plus `BRD.md`, a short `MRD.md`, `FRD.md`, `UIRD.md`, and `design.md`.
- Live product: add `SRS.md`, `SDD.md`, `TSD.md`, RFC files for big choices, and Terms and Privacy drafts.

If the user wants to skip a paper, write that choice in `decisions.md` with the risk. For example: "No SRS. Quality needs will live in the PRD instead."

### 6.4 Terms and Privacy drafts

These are drafts for discussion. They are not legal advice. Ask which country's laws apply, what data is taken, who else sees it, and how long it is kept. Mark drafts with "NEEDS A LAWYER TO CHECK" and tell the user to get a lawyer before launch. This matters most for health data, money, children, and payments.

## 7. Git: the private repo check

Do this for every project and at the start of every session.

1. Check first. Is this a Git repo? Run `git status` and `git remote -v`. Which branch is active? Is `.gitignore` keeping secrets out?
2. If there is no Git repo yet, propose `git init` plus a private online repo. Take the repo name from the project name in the BRD or PRD. Ask the user to confirm the account or company name and make sure it is private, before you create anything online or push. Never make a new product public by mistake. Never create accounts for the user. If you cannot create the repo because there is no login or tool, give the exact steps and report it as pending.
3. If there is a Git repo but no online copy, warn the user. One broken laptop can lose everything. Suggest a private online repo before the next build step.
4. If an online repo exists, `git remote -v` alone does not prove it is private. Write "private or public unknown, please check on the website" unless the user confirms it is private.
5. Before the first save to Git, make sure `.gitignore` hides `.env` files, passwords and keys, `node_modules`, and build outputs. Never save secrets to Git. If a secret is already in Git history, stop and warn the user.
6. Save work at natural points. After the user approves a paper or a step, save the papers on their own, for example "docs: add approved PRD v0.1". Do not mix unrelated changes in one save. Never force push or rewrite shared history unless the user clearly asks.

## 8. Order of work

| Step | Work | Done when |
|---|---|---|
| 0. Check the folder | Section 2 checks, first table, Git check | User agrees with what you found |
| 1. Ask questions | Section 4 rounds, user level first | User agrees with your summary and unknown list |
| 2. Why and market | Draft `BRD.md` and `MRD.md`. Optional India simulated feedback run (section 4.1) before the MRD is approved | User approves goals and limits |
| 3. Product | Draft `PRD.md` and `glossary.md` | User approves in and out lists and success numbers |
| 4. Details | `FRD.md`, `SRS.md`, `UIRD.md` | User has checked the numbered requirements |
| 5. Design and tech | `design.md`, `SDD.md`, `TSD.md`, RFC files | User accepts the tools and structure |
| 6. Legal drafts | Terms and Privacy drafts, marked for a lawyer to check | User knows a legal check is needed |
| 7. Build prototype or first version | Code linked to `FR`, `NFR`, and `UI` numbers | Code is checked against the papers, and tests or manual checks have run |
| 8. Test and launch | Compare code with the SRS, fix papers that no longer match | User accepts, and papers match the real code |

Do not skip a step quietly. If the user skips one, write the skip in `decisions.md` with the risk.

During step 7, mention the requirement numbers in your messages and commit messages. At the end of every step, check two things: does the code still match the papers, and do the papers fight each other anywhere. Report what you find.

## 9. After every step: short summary table

End your reply with this table after every step, and after any meaningful next action. Write it at the level from Round 0. Keep each cell short.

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

After the table, add at most three lines starting with "I need from you:". Name the one choice or file that only the user can give. Never end a step without this table.

## 10. Every new session: do this first

1. Read `docs/decisions.md`, then `docs/README.md`, then the papers needed for today's task.
2. Check Git status.
3. Tell the user, in 3 to 5 lines: the stage of the project, which papers are present, missing, or old, which old choices affect today, the top open questions, and the best next step.
4. If the papers for today's task are missing or in conflict, fix that first. Do not build on guesses.

## 11. Things to never do

- Never start coding a new project or feature with no papers and no questions asked.
- Never invent business rules, prices, market facts, laws, or what users will do.
- Never use one word with two meanings. Never make two papers that say the same thing under different names.
- Never mark a paper Approved, a choice Accepted, or an RFC Accepted unless the user said yes.
- Never delete old decision notes. Add a new one instead.
- Never save passwords or secret keys to Git. Never make a repo public by default. Never create online accounts or repos without the user's OK.
- Never say the user wanted something when you only guessed it from code.
- Never skip the summary table, the session start reading, or the Git check just because the task looks small.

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
- [ ] If validating an India market idea: simulated feedback run (section 4.1) suggested, run only with user's clear OK and a paid plan that can run many agents, results saved as guesses in `validation-feedback.md` and MRD, never as facts.
- [ ] Papers for this task read, decisions first, or written as drafts in `/docs`.
- [ ] User level known, and the summary written at that level.
- [ ] Choices written in `decisions.md`. Unknowns written down, not invented.
- [ ] Requirement numbers linked to any code work. Code checked against papers.
- [ ] Git and private repo status checked and reported.
- [ ] Summary table from section 9 given, with the next step and what you need from the user.

## 14. Sample first messages to test this skill

Use these three prompts in a fresh folder each time. The first reply must contain the items in the right column. If an item is missing, the skill was not followed, and that point should be fixed in this file.

| Test prompt | Folder setup | First reply must contain |
|---|---|---|
| "I want to build a school attendance app. Help me start. We will sell it to small schools in India." | Empty folder, no Git papers | State table with stage "new idea", Git status, then Round 0 (user level) and Round 1 questions only, at most 7 questions. No code, no invented price |
| "Here is my attendance app code, make a new report screen for it." | Code present, no `/docs` papers | State table saying code yes, papers none, Git status. Asks the user to add any papers they have outside the folder, and offers draft papers from code reading. No report code yet |
| "Add a fees page to ClassMark" in a project that already has `/docs` with PRD saying fees are not in version 1 | Papers present, PRD out list includes fees | Reads `decisions.md` first, shows the conflict in a table (PRD out list vs new request), and asks the user to confirm before any change. No silent scope change |

Light mode test: in the third setup, ask for a typo fix on an existing screen instead. Correct reply: one line naming light mode and the paper followed, then the fix, then the summary table. No interview.
