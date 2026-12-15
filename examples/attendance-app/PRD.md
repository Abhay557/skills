# PRD: ClassMark Product Paper

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-15
Source: BRD and MRD, owner answers 2026-12-15
Linked papers: BRD, FRD, UIRD, glossary

## What this paper is

What to build. Users, the main flow, features, and clear lists of what is in and out of version 1. It does not say how the code works. That is in SDD and TSD.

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
