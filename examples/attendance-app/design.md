# Design System: ClassMark

Status: Draft example
Version: 0.1.0
Last changed: 2026-12-20
Source: UIRD screens, SRS quality needs NFR-002 and NFR-003
Linked papers: UIRD, SRS quality needs
Open questions: listed at the end of this paper

## What this paper is

**Full name:** Design System. File name used here: **design.md**.
**What it means:** One place that fixes the look: colours, fonts, text sizes, spacing, and ready made parts like buttons.
**Why it is used:** Without it, every screen looks a little different and design time is wasted on small choices again and again. With it, a developer picks the ready made button and moves on. It also protects needs like "tap buttons at least 48 pixels high, so teachers can tap fast on a phone".
**When it is made:** When screens are designed, before building many screens.
**Who reads it:** The designer and every developer who makes screens.
**What it holds here:** Six colours with their jobs, font sizes, shared parts like the count bar, and spacing rules.
**Question it answers:** How should every screen look, so they all match?

## 1. Colours

| Name | Value in this example | Used for |
|---|---|---|
| Primary | Dark blue `#1D4ED8` | Main buttons, headings |
| Present green | `#15803D` | Present button when tapped |
| Absent red | `#B91C1C` | Absent button when tapped |
| Late amber | `#B45309` | Late button when tapped |
| Background | `#F8FAFC` | Page background |
| Text | `#0F172A` | Main text |

Rule: colour is never the only signal. A tapped button also shows a tick mark or bold border, so a teacher who cannot tell colours apart can still use it.

## 2. Fonts and sizes

- Font: system font of the phone, so it loads fast.
- Heading: 20 pixels, bold.
- Body text: at least 16 pixels. See NFR-003 in SRS.
- Button text: 16 pixels, bold.

## 3. Shared parts

| Part | Rule |
|---|---|
| Main button | Full width on phone, at least 48 pixels high, primary colour |
| Present, Absent, Late buttons | Side by side in each student row, at least 48 pixels high |
| Top bar | Date and class name always visible on the marking screen |
| Count bar | Sticks to the bottom on the marking screen, shows marked count and Save |
| Error strip | Amber background, plain words, no codes |

## 4. Spacing

- Space between student rows: 12 pixels.
- Space around screen edges: 16 pixels.
- No sideways scrolling on a 5 inch phone screen. See NFR-002 in SRS.

## 5. Open questions

- OQ-12: Dark mode needed in version 1? Current answer: no.
- OQ-13: Does the school logo appear on reports? Owner to decide before export work starts.
