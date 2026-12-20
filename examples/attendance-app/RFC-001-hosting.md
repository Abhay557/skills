# RFC-001: Where to Host ClassMark

Status: Draft example, decision filled in for learning
Last changed: 2026-12-20
Date opened: 2026-12-15
Decided by: owner, in this example
Source: TSD hosting need, SRS needs NFR-001 and NFR-006
Linked papers: TSD section 1, SRS NFR-001 and NFR-006, decisions.md
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Request for Comments. Short name: **RFC**.
**What it means:** One big or unsure choice written as a proposal, before it is locked in. Each RFC gets its own file, named `RFC-001-short-name.md`, then `RFC-002-...`, and so on.
**Why it is used:** Big choices are costly to undo. Writing the options with good and bad points first lets the owner and team argue about the choice on paper, not after money is spent. The word Comments means people are expected to read it and push back before it becomes Accepted.
**When it is made:** Whenever a big choice comes up, like hosting, a database, or dropping a platform.
**Who reads it:** The owner and developers. Its status moves from Draft to Accepted or Rejected.
**What it holds here:** The hosting question, three options compared, and the sample decision: one small cloud server for version 1.
**Question it answers:** What are the options for this big choice, and which one did we pick and why?

## 1. The question

Where should the web screens, API, and database run in version 1, so speed and daily backup needs are met on a small budget?

## 2. Options

| Option | Good points | Bad points |
|---|---|---|
| A. One small cloud server for screens, API, and database | Simple, one monthly bill, easy backup setup | If the server is down, everything is down |
| B. Separate paid services for screens, API, and database | Each part can grow alone | Three bills, more settings to learn, higher cost for version 1 |
| C. School computer in the office | No monthly hosting bill | Internet and power problems at school, hard to back up, teacher outside school cannot use it easily |

## 3. My suggestion in this example

Option A for version 1. Smallest cost, simplest setup, one place to back up.

## 4. Decision

Status: Accepted in this example
Decision: Option A, one small cloud server.
Date: 2026-12-15

Why: budget is small, schools are few at the start, and backup can be set once.

What this changes:

- TSD section 1 records this choice.
- A new RFC will be opened if schools grow past the SRS limit of 100 schools.
- Option C is rejected because teachers must work from phones on school WiFi or mobile data, and the office computer may be off.

## 5. Open questions

- Exact company and plan size and monthly price. Add price and source date here before buying.
- Who gets alerts when the server is down? See TSD OQ-17.
