# Privacy Policy: ClassMark (Sample Draft)

Status: SAMPLE DRAFT ONLY. Not a real legal paper. A lawyer must write and check the real one.
Version: 0.0.1 sample
Last changed: 2026-12-15
Linked papers: SRS NFR-005, TERMS_OF_SERVICE.md

## What this paper is

What personal data is taken, why, who sees it, and how long it is kept. Student names are personal data, so this paper matters even in version 1.

## 1. Data taken in this example

| Data | Why it is taken | Who can see it |
|---|---|---|
| Teacher and admin name, mobile number, password | Login and school work | Own school admin, and the ClassMark team for support |
| Student name, roll number, class | Attendance marking and reports | Teachers and admin of that student's own school only |
| Attendance status per day | The core record of the product | Same school staff only |
| Save time and user who saved | Fix mistakes and check history | Admin of that school |

## 2. Rules in this sample

- Student data of one school is never shown to another school. See NFR-005 in SRS.
- Student data is not sold. Sample line only, lawyer must confirm the real wording.
- Passwords are stored hashed, never plain text.
- Backups are kept for a set period, then deleted. Period to be fixed with a lawyer. SRS example says daily backup kept 30 days.
- A school can ask for its data to be removed after closing the account. Real process and time must be written by a lawyer.

## 3. Things a lawyer must fix before real use

- Company legal name and contact for privacy questions.
- Law that applies, including rules for childrens data in the country of launch.
- Exact retention periods for student and login data.
- Subprocessors, such as the hosting company and backup storage.
- Rights of parents and schools to see, fix, or delete data, and how to ask.

## 4. Open questions

- OQ-20: Can the admin export student data at any time? FRD assumes yes for reports, but bulk export rules need a decision.
- OQ-21: Who at ClassMark can open a school account for support, and how is that logged?
