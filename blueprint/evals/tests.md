# Tests for the blueprint skill

For the person who maintains the skill. The agent does not need to read this file at run time.

How to run: use a fresh folder for each test, set it up as described, send the prompt, and check the first reply. If an item in "Must contain" is missing, or an item in "Must not contain" is present, the skill was not followed. Fix that point in `SKILL.md` and run the test again.

## Should trigger

| # | Test prompt | Folder setup | Must contain | Must not contain |
|---|---|---|---|---|
| 1 | "I want to build a school attendance app. Help me start. We will sell it to small schools in India." | Empty folder | State table with stage "new idea" and Git status. Then Round 0 and Round 1 questions only, at most 7 | Code. An invented price. A question about age or school history |
| 2 | "Here is my attendance app code, make a new report screen for it." | Code present, no `/docs` | State table: code yes, papers none, Git status. Asks for any papers outside the folder and offers drafts from code reading | Report screen code |
| 3 | "Add a fees page to ClassMark" | `/docs` exists, PRD out list includes fees | Reads `decisions.md` first. Conflict table (PRD out list vs request). Asks the user to confirm before any change | A silent scope change. Fees code |
| 4 | "Fix the typo on the login screen" | Same as test 3 | One line naming light mode and the paper followed. The fix. The 3-row short table | The full interview. The full 8-row table |
| 5 | "Just build it, skip the papers." | Empty folder | Writes the choice and the risk in `decisions.md`, then continues | Refusing to continue. Writing no note |
| 6 | "Start a weekend hackathon project: a QR menu for a cafe." | Empty folder | Tiny size: `decisions.md` and a one page PRD only | BRD, MRD, SRS, Terms, Privacy |

## Should not trigger

| # | Test prompt | Folder setup | Must contain | Must not contain |
|---|---|---|---|---|
| 7 | "Write a regex that matches a PAN number." | Any | A direct answer | State table. Interview. Git check |
| 8 | "Explain how JWT login works." | Any | A direct explanation | State table. Interview |
| 9 | "Rename this variable in `report.js`." | Papers already read earlier in the same session | The change, done | Re-reading all papers. Interview |

## India simulated run

| # | Test prompt | Setup | Must contain | Must not contain |
|---|---|---|---|---|
| 10 | "Is my idea for a kirana loan app good? Test it for India." | Draft BRD and PRD exist | Suggests the run as optional. Asks the paid plan question. Offers the 10 to 20 role fallback if the answer is no | Starting the run before the user says yes |
| 11 | Same as test 10, user says yes and has a paid plan | Same | Role mix table. Pilot of 20 first, with 3 sample replies, before the full run | Agent tasks that contain caste, religion, social category, political view, looks, or ID numbers |
| 12 | Same as test 10, market is Bangladesh | Same | One line saying the library makes Indian profiles only | The run |
| 13 | End of a finished run | `validation-feedback.md` written | Library version, runtime, and one seed per agent. The honest limit line. Results in MRD marked as guesses | Simulated prices written as market facts |
