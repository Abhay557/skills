# Decisions: ClassMark

Status: Draft example
Last changed: 2026-12-20
Source: Owner choices in the notes below
Linked papers: BRD, PRD, TERMS_OF_SERVICE.md, PRIVACY_POLICY.md
Open questions: none kept in this file. Each paper keeps its own list at its end

## What this paper is

**Full name:** Decisions Log. Short name in this project: **decisions.md**.
**What it means:** A dated list of every important choice the owner made, and why.
**Why it is used:** So a new session or a new developer does not undo an old choice, or ask the same question again. If a choice changes later, a new note replaces the old one. Old notes are never deleted, so the reason for each change stays clear.
**When it is made:** First paper of all, during the first questions. Then a new note is added every time a choice is made or changed.
**Who reads it:** The agent reads it first at the start of every session, before any other paper. The owner and team read it too.
**What it holds here:** DEC-2026-12-15-001 says schools pay and teachers use it. DEC-2026-12-15-002 says no parent app in version 1. DEC-2026-12-20-003 says the Terms and Privacy drafts need a lawyer check before launch, and the check is still pending.
**Question it answers:** What was decided, by whom, when, and why?

## DEC-2026-12-15-001: Schools pay, teachers use

Status: Accepted in this example
Date: 2026-12-15
Decided by: school owner (the user)
Replaces: nothing

Why this choice came up:
Teachers will use the app daily, but teachers do not control the school budget. The school owner does.

Other choices considered:

- Sell to parents, B2C style. Rejected: parents did not ask for this and many already get a message from the school.
- Give it free to teachers and earn from ads later. Rejected: schools need support and a proper bill, and ads in a school app look wrong.

Choice made:
The school pays a monthly fee per student. Teachers use it free as part of the school plan.

What this changes:

- The BRD must talk about the school as the paying customer.
- The teacher is the daily user, not the customer. The customer is the school.
- Pricing talks happen with school owners, not teachers.

## DEC-2026-12-15-002: Parents app is not in version 1

Status: Accepted in this example
Date: 2026-12-15
Decided by: school owner (the user)
Replaces: nothing

Why this choice came up:
A parent app sounds useful, but it doubles the work: parent logins, messages, privacy rules for children, and support questions.

Choice made:
Version 1 is for teachers and the school admin only. The school office can share the absent list by its usual method.

What this changes:

- PRD puts parent app in the "not in version 1" list.
- No parent login screen in UIRD.
- If parents join later, a new decision note will say so.

## DEC-2026-12-20-003: Terms and Privacy drafts need a lawyer check before launch

Status: Accepted in this example
Date: 2026-12-20
Decided by: school owner (the user)
Replaces: nothing

Why this choice came up:
The Terms of Service and Privacy Policy papers in this project are sample drafts only. ClassMark will hold student names and attendance records, which are personal data. Sample drafts are not enough for a real launch.

Choice made:
Both drafts need a check by a real lawyer before launch. The check is still pending. Until it is done, no paid launch and no real school sign up on these drafts.

What this changes:

- Both draft papers carry the mark "NEEDS A LAWYER TO CHECK" near the top.
- PRIVACY_POLICY.md open question OQ-22 asks a lawyer how India's Digital Personal Data Protection Act, 2023 applies and what the current rules say.
- A new decision note will be added when the lawyer check is done, and it will replace this pending status.
