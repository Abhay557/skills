# Privacy Policy: ClassMark (Sample Draft)

Status: SAMPLE DRAFT ONLY. Not a real legal paper. A lawyer must write and check the real one.
Mark: NEEDS A LAWYER TO CHECK
Version: 0.0.1 sample
Last changed: 2026-12-20
Source: SRS NFR-005, FRD report rules, sample lines only
Linked papers: SRS NFR-005, TERMS_OF_SERVICE.md
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Privacy Policy. Short name: **Privacy**.
**What it means:** The paper that says what personal data is taken, why it is taken, who can see it, and how long it is kept. Personal data means anything that can identify a person, like a name or a mobile number.
**Why it is used:** Users have a right to know what happens to their data, and in many places the law requires this paper. In ClassMark it matters a lot, because student names are personal data of children, even in version 1.
**When it is made:** As soon as the product takes any personal data. Draft early, lawyer check before launch.
**Who reads it:** The owner, a lawyer, school staff, and parents later.
**What it holds here:** A table of the four data types taken, who sees each one, sample rules, and a list lawyers must fix. This sample is not a real legal paper.
**Question it answers:** What data do you take from us, and what do you do with it?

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
- OQ-22: Ask a lawyer how India's Digital Personal Data Protection Act, 2023 applies to the school and student data ClassMark takes, and what the current rules say. Do not guess the rules in this paper.
