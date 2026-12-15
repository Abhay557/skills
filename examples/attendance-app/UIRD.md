# UIRD: ClassMark Screen Rules

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-15
Linked papers: FRD, design.md

## What this paper is

Every screen, what each button does, and what empty or error screens say. Numbers here link to feature rules in FRD.

## 1. Screen list

| Number | Screen | Who uses it | Linked rule |
|---|---|---|---|
| UI-001 | Login | Teacher and admin | FR-001 |
| UI-002 | Today marking | Teacher | FR-010 to FR-015 |
| UI-003 | Class list and my reports | Teacher | FR-002 |
| UI-004 | Admin home: today summary | Admin | FR-021 |
| UI-005 | Admin setup: classes, teachers, students | Admin | FR-020 |
| UI-006 | Admin date report and export | Admin | FR-021, FR-022 |
| UI-007 | Error and empty screens | All | NFR-007 in SRS |

## 2. UI-002 marking screen, in detail

- Top shows date and class name, for example "Today, Class 5B".
- Each student row shows roll number and name, with three big buttons: Present, Absent, Late.
- The tapped button changes colour at once, so the teacher knows it worked.
- Bottom bar shows counts, for example "Marked 32 of 40".
- Save button stays disabled until the count is full. See FR-012.
- If the internet drops, a top strip says "No internet. Your taps are safe on this phone." See FR-014.

## 3. Empty and error screens

| Case | Screen text idea | Next action for the user |
|---|---|---|
| Class has no students | "No students added yet." | Teacher asks the admin to add students |
| Wrong password | "Mobile number or password is wrong. Try again." | Try again, or ask admin to reset |
| Day already saved by another teacher | "This day was saved by [name] at [time]." | Open read only view, or ask admin |
| Internet down on save | "Not saved yet. We will retry when internet returns." | Wait, or press Retry |

## 4. Words on screens

- Use simple English. Short sentences.
- Never show codes like FR-010 or error numbers to the user.
- Use the glossary words: Teacher, Admin, Student, Class. No other word for the same person.

## 5. Open questions

- OQ-10: Should Late need a reason note? FRD OQ-7 covers this choice.
- OQ-11: Big button size on very small phones. Check with design.md sizes.
