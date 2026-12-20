# BRD: ClassMark Business Paper

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: Owner answers on 2026-12-15
Linked papers: MRD, PRD, decisions.md
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Business Requirements Document. Short name: **BRD**.
**What it means:** The paper that says why the project exists, in business words. Not in code words.
**Why it is used:** So everyone agrees on the problem, the goals, and the limits before any building starts. Without it, people build the wrong thing, or the right thing for the wrong reason.
**When it is made:** At the start, after asking the owner why they want this project.
**Who reads it:** The owner, the team, and the agent. It is the top paper. Other papers follow from it.
**What it holds here:** The problem of paper registers (BR-001), who is involved, four goals with numbers, budget and time limits, and what is out of scope.
**Question it answers:** Why are we building this at all?

## 1. The problem

- Small schools mark attendance on paper registers each morning.
- The office staff then type the same names again into a computer or a notebook.
- Names are copied wrong, absent lists reach the office late, and monthly reports take hours to make.
- Owner statement, BR-001: "Teachers waste about 20 minutes daily on paper work for attendance alone."

## 2. Who is involved

| Person | Role |
|---|---|
| School owner | Pays. Decides if the school keeps the app. |
| Admin (office staff) | Adds classes and students. Sees reports. |
| Teacher | Marks attendance daily. Never pays in version 1. |
| Student | Is marked present, absent, or late. Never logs in. |

## 3. Goals

| Number | Goal | How we will know |
|---|---|---|
| BR-001 | Cut daily attendance work | Teacher finishes one class in under 2 minutes |
| BR-002 | Remove double typing | No paper register needed after setup |
| BR-003 | Make monthly reports easy | Admin exports one month report in under 1 minute |
| BR-004 | Earn money from schools | At least 10 paying schools in 6 months (owner target, not yet proven) |

## 4. Limits

- Budget: small. One developer and the owner for the first 3 months.
- Time: first paid school needed within 4 months. Owner statement.
- Place: small schools in India first. English screens in version 1, simple words.
- Devices: most teachers use low cost Android phones with slow internet at school.

## 5. What is out of scope for the business

- Fees and payments from parents.
- Timetable and exam marks.
- A parent app in version 1. See DEC-2026-12-15-002.

## 6. Open questions

- OQ-1: What will schools pay per month? Guessed in MRD, not yet asked to real schools.
- OQ-2: Do schools need Hindi screens in year 1? Owner not sure yet.
