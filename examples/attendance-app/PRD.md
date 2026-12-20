# PRD: ClassMark Product Paper

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: BRD and MRD, owner answers 2026-12-15
Linked papers: BRD, FRD, UIRD, glossary
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Product Requirements Document. Short name: **PRD**.
**What it means:** The paper that says what the product will do for its users in the first version. It says what, not how.
**Why it is used:** It is the agreement on scope. The in list gets built. The out list stops extra work from creeping in later. If a feature is not here, it does not get built until this paper changes.
**When it is made:** After the BRD and MRD, once the problem and the market are clear.
**Who reads it:** The whole team, the owner, and the agent. The FRD is written from it.
**What it holds here:** Teacher and Admin users, the morning marking flow, five features numbered PR-001 to PR-005, the not in version 1 list, and success numbers.
**Question it answers:** What exactly will version 1 do, and what will it not do?

## 1. Product in one line

ClassMark lets a teacher mark a full class on a phone in under 2 minutes, and lets the school office see and export attendance without paper registers.

## 2. Users

| User | Job in the product |
|---|---|
| Teacher | Marks attendance each morning for own class |
| Admin | Adds school, classes, teachers, and students. Sees reports. Exports lists |
| Student | Never logs in. Only appears as a name to mark |

## 3. Main flow

1. Admin adds the school, classes, teachers, and students once. Students can be added from a spreadsheet file.
2. Each morning the teacher opens today for the class and taps Present, Absent, or Late for each student.
3. Teacher presses Save. The day record is locked for normal edits.
4. Admin opens today or any past date, sees counts and the absent list, and can export the month.

## 4. Features in version 1

| Number | Feature | Why |
|---|---|---|
| PR-001 | Mark one class in under 2 minutes | BR-001 |
| PR-002 | Save one attendance day per class per date | Core record |
| PR-003 | Admin views any past date and the absent list | BR-002 |
| PR-004 | Export one month attendance file for the office | BR-003 |
| PR-005 | Teacher can fix a mistake the same day, with admin OK after saving next day | Daily real life |

## 5. Not in version 1

- Parent app or parent login. See DEC-2026-12-15-002.
- Fees, receipts, or online payments from parents.
- Timetable, leave requests, or exam marks.
- Hindi screens. Kept open as OQ-2 in BRD.

## 6. Success numbers for version 1

- A teacher with 40 students finishes marking in under 2 minutes after first week practice. Owner target.
- Admin makes a monthly export in under 1 minute. Owner target.
- 10 paying schools in 6 months. From BR-004.

## 7. Open questions

- OQ-5: Should a late mark also ask for late minutes? Teachers in interviews may say yes.
- OQ-6: Who can edit after the day is saved, teacher or admin only? FRD assumes admin only.
