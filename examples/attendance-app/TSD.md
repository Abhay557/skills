# TSD: ClassMark Technical Paper

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: SDD design, RFC-001-hosting decision, SRS quality needs
Linked papers: SDD, RFC-001-hosting, SRS
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Technical Specification Document. Also called Tech Spec. Short name used here: **TSD**.
**What it means:** The paper that fixes the tools and settings: programming language, database, API shapes, hosting, safety rules, and speed limits. An API is how the screens talk to the server.
**Why it is used:** The SDD shows the shape of the system. This paper names the actual tools, so coding can start without arguing about tools each day. It also shows how safety needs from the SRS will be met.
**When it is made:** Before coding, with the SDD. If a tool choice is big or unsure, it is first written as an RFC.
**Who reads it:** Developers.
**What it holds here:** React, Node.js with Express, and PostgreSQL with a reason for each, a short API list linked to FR numbers, safety rules, and size limits.
**Question it answers:** Which tools and settings will we build with?

## 1. Tools chosen in this example

| Part | Choice | Why, in simple words |
|---|---|---|
| Web screens | React in the browser | One codebase for phone and computer browsers |
| API service | Node.js with Express | Team already knows it |
| Database | PostgreSQL | Strong rules for one day record per class, see SDD |
| Hosting | Small cloud server, monthly plan | See RFC-001-hosting |
| Login | Mobile number and password, sessions on server | Matches FR-001 for version 1 |

## 2. API shapes, short list

| Request | Used by | Linked rule |
|---|---|---|
| `POST /login` | Login screen UI-001 | FR-001 |
| `GET /my-classes` | Teacher home | FR-002 |
| `GET /classes/:id/students` | Marking screen | FR-010 |
| `POST /attendance-days` | Save button | FR-012, FR-013 |
| `GET /reports/day/:date` | Admin date view | FR-021 |
| `GET /reports/month/:month/export` | Admin export | FR-022 |

## 3. Safety rules

- Passwords hashed with a strong method, never stored plain. See NFR-004.
- Every API request checks the login and the school link. A teacher can never read another school's students.
- Student data is personal data. See PRIVACY_POLICY.md draft.
- Secrets such as database passwords live in server settings only, never in Git.

## 4. Speed and size limits

- Marking screen data under 200 KB for one class of 60 students. Supports NFR-001.
- Spreadsheet upload limit: 5,000 rows per file in version 1.
- Daily database backup, kept 30 days. See NFR-006.

## 5. Open questions

- OQ-16: Which cloud company and plan size? RFC-001 must answer before buying.
- OQ-17: Monitoring and alerts when the server is down. Owner has no budget yet in version 1.
