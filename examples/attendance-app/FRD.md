# FRD: ClassMark Feature Rules

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: PRD (PR-001 to PR-005), owner answers on 2026-12-15
Linked papers: PRD numbers PR-001 to PR-005, UIRD screens
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Functional Requirements Document. Also called FRS. Short name used here: **FRD**.
**What it means:** The exact rules for how each feature must behave, written as numbered lines like FR-001, FR-010, FR-020.
**Why it is used:** The PRD says what features exist. This paper says precisely how each one behaves, including odd cases like no internet or a class with no students. A developer builds only what has a number here, and a tester checks the finished code against these numbers. That link is how you prove the code matches what was agreed.
**When it is made:** After the PRD is agreed, before coding those features.
**Who reads it:** Developers and testers, and the agent while building.
**What it holds here:** Login rules, marking rules, admin rules, and odd cases, each with its own number.
**Question it answers:** Exactly how must each feature behave?

## 1. Login rules

| Number | Rule |
|---|---|
| FR-001 | A teacher or admin logs in with mobile number and password from the school admin. A wrong password shows a simple error and does not reveal which part was wrong. |
| FR-002 | A teacher sees only own class. A teacher cannot open another class by changing the web address. |
| FR-003 | A student never logs in. There is no student login screen. |

## 2. Marking rules

| Number | Rule |
|---|---|
| FR-010 | Teacher opens one class for one date. Students are listed in roll number order. |
| FR-011 | For each student, the teacher taps Present, Absent, or Late. Only one choice per student per day. |
| FR-012 | Save is blocked until every student has a choice. The screen counts unmarked students. |
| FR-013 | After Save, the record is locked. The teacher can still fix a mistake on the same day. From the next day, only the admin can fix it. See PR-005. |
| FR-014 | If the internet drops while marking, the taps stay on the phone and Save retries when the internet returns. The teacher sees a clear message, not a blank screen. |
| FR-015 | If a student is added after the day is saved, the new student shows as Unmarked for that day until the admin fixes it. |

## 3. Admin rules

| Number | Rule |
|---|---|
| FR-020 | Admin adds class, teacher, and students one by one or by uploading a spreadsheet file. Wrong rows in the file are listed with row numbers, and good rows still save. |
| FR-021 | Admin opens any past date and sees total, present, absent, and late counts, plus the absent name list. |
| FR-022 | Admin exports one month file. The file has date, roll number, name, and status for each student. |
| FR-023 | Admin removes a student who left the school. Old attendance days stay unchanged. |

## 4. Odd cases that must be handled

- Class with zero students: screen says no students yet and tells the teacher to ask the admin.
- Two teachers open the same class on the same day: the later Save is blocked and shows who saved first and when.
- Date in the future: marking screen does not allow a future date in version 1.

## 5. Open questions

- OQ-6 from PRD: confirm admin only edits after the day is saved.
- OQ-7: Should Late ask for minutes late? Waiting for teacher interviews.
