# SRS: ClassMark System Rules

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-15
Linked papers: FRD, TSD

## What this paper is

How the whole system must behave, and quality needs like speed, safety, and privacy. Feature steps live in FRD. This paper covers needs that apply to the whole product.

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
