# SRS: ClassMark System Rules

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: FRD feature rules, owner answers on 2026-12-15
Linked papers: FRD, TSD
Open questions: listed at the end of this paper

## What this paper is

**Full name:** System Requirements Specification. Also called SRD. Short name used here: **SRS**.
**What it means:** Rules for the whole system, plus quality needs. Quality needs are things like speed, safety, privacy, and ease of use. They are numbered NFR-001, NFR-002, and so on.
**Why it is used:** Features can all work and the product can still be bad: too slow on a cheap phone, unsafe, or hard to read. This paper catches those needs early, with targets that can be tested, like "marking screen loads in under 3 seconds".
**When it is made:** With the FRD, for any real product that will be used by real people.
**Who reads it:** Developers and testers. The TSD must show how each target will be met.
**What it holds here:** Whole system rules SRS-001 to SRS-003, seven quality needs NFR-001 to NFR-007, and size limits for version 1.
**Question it answers:** How well must the system work, not just what must it do?

## 1. System behaviour

| Number | Rule |
|---|---|
| SRS-001 | The app works in a phone web browser. No app store download is needed in version 1. |
| SRS-002 | All screens take data from the server. Two teachers never mark the same saved day at the same time without a warning. See FRD odd cases. |
| SRS-003 | Every save writes the date, time, and user who saved. Admin can view this history. |

## 2. Quality needs

| Number | Need | Target in this example |
|---|---|---|
| NFR-001 | Speed on slow internet | Marking screen loads in under 3 seconds on a cheap Android phone with slow 4G |
| NFR-002 | Works on small screens | All buttons usable on a 5 inch phone screen without sideways scrolling |
| NFR-003 | Easy to read | Main text at least 16 pixels. Button text at least 16 pixels. See design.md |
| NFR-004 | Safety of accounts | Passwords stored hashed, never plain text. Wrong login attempts are slowed down |
| NFR-005 | Student data privacy | Student names are personal data. Only staff of that student's own school can see them. See PRIVACY_POLICY.md |
| NFR-006 | Daily backup | Database backup every day, kept for at least 30 days |
| NFR-007 | Help for errors | Every error screen says what happened and what to do next, in simple words |

## 3. Limits of version 1

- Up to 100 schools and 50,000 students total. Owner target, to be tested.
- One admin per school. Multiple admins may come later.
- English screens only.

## 4. Open questions

- OQ-8: Does any school need offline marking for a full day with no internet? FR-014 covers short drops only.
- OQ-9: Is a printed report needed, or is the exported file enough? Ask in interviews.
