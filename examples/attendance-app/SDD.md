# SDD: ClassMark Software Design

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: FRD feature rules, RFC-001-hosting options
Linked papers: TSD, RFC-001-hosting, FRD
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Software Design Document. Short name: **SDD**.
**What it means:** The paper that shows the main parts of the system and how data moves between them.
**Why it is used:** It lets everyone agree on the shape of the system before code locks that shape in. Changing a drawing is cheap. Changing built code is not. It also records design choices, like "one attendance day per class per date is a hard rule", so nobody breaks them by accident.
**When it is made:** Before coding the main parts.
**Who reads it:** Developers, especially a new developer joining later.
**What it holds here:** Four main parts, six steps of data flow for marking, the data groups, and main design choices. It does not fix tools. Tools are in TSD.
**Question it answers:** What are the main parts, and how do they work together?

## 1. Main parts

| Part | Job |
|---|---|
| Web screens | Login, marking screen, admin pages. Runs in the phone or computer browser |
| API service | Checks login, saves attendance, makes reports and exports |
| Database | Stores schools, users, classes, students, and attendance days |
| File upload handler | Takes the student spreadsheet, checks rows, saves good rows, lists bad rows. See FR-020 |

## 2. How data moves

1. Teacher opens the marking screen. The web screen asks the API for today's class list.
2. The API checks the login and that the teacher owns the class. See FR-002.
3. The teacher taps Present, Absent, or Late. Taps stay on the phone until Save.
4. On Save, the web screen sends all marks to the API in one request.
5. The API checks that every student has one mark, then writes one attendance day in the database.
6. Admin report requests read saved days and build counts and the absent list.

## 3. Data groups

| Group | Holds |
|---|---|
| School | School name, plan, admin user |
| User | Teacher or admin login, role, school link |
| Class | Name, teacher link, school link |
| Student | Name, roll number, class link, active or removed |
| AttendanceDay | Class link, date, saved by user, saved at time |
| AttendanceMark | Student link, day link, status: Present, Absent, or Late |

## 4. Main design choices

- One attendance day per class per date is a hard rule in the database. This stops double saving. See FRD odd case about two teachers.
- Student rows are never hard deleted after attendance exists. FR-023 sets them as removed, so old reports stay correct.
- The export file is made by the API from saved data. No separate report store in version 1.

## 5. Open questions

- OQ-14: Should file uploads be checked on the phone first, or only on the server? Server only in this draft.
- OQ-15: Cache marking screen data for slow internet? Decide after NFR-001 testing.
