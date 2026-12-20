# Validation Feedback: ClassMark Simulated Run

Status: Draft example with sample numbers
Version: sample run of 2026-12-15
Last changed: 2026-12-20
Source: BRD, draft PRD, MRD, library indian-fakedata
Linked papers: MRD, BRD, PRD, FRD
Open questions: listed at the end of this paper
Date of run: 2026-12-15 (sample)
Library: indian-fakedata, https://github.com/Abhay557/indian-fakedata
Library version: 2.2.2 (sample)
Runtime: Node (sample)
Total agents: 20 pilot, then 200 full run
Target market: India, small schools

## What this paper is

**Full name:** Simulated Feedback Result. File name: **validation-feedback.md**.
**What it means:** Counts and main reasons from made up Indian expert agents who were asked about the idea as their assigned person.
**Why it is used:** To hear many viewpoints of the target market before building, and to find worries early, such as price or slow internet.
**When it is made:** Optional step while testing an idea for India, after a draft MRD. Pilot of 20 agents first, full run of 100 to 200 only after the user says yes.
**Who reads it:** The owner and the agent. Useful parts go into MRD under "Simulated feedback". The full counts stay here.
**Important limit:** These are made up agents, not real people. Nothing here proves a real school will buy.

## 1. Role mix for the full run

| Role type | Count | Why this role |
|---|---|---|
| School owner (pays) | 30 | Only the owner controls the budget |
| Class teacher (daily user) | 80 | Teachers feel the paper register pain daily |
| School admin (office staff) | 40 | Admin does setup and double typing today |
| Parent | 30 | Parents care about absent news, but are not in version 1 |
| Software seller to schools (field expert) | 20 | Knows what schools refuse to buy and why |

Place spread in this sample: Maharashtra, Uttar Pradesh, Tamil Nadu, Rajasthan, and West Bengal. City and village mix as per Round 2 answers. Identity language: English sample. For Hindi or Hinglish runs, the idea note and the questions are written in that language and agents are told to reply in it.

## 2. Fields given to each agent

Only these fields were given to each agent, from the plain profile and the role added on top:

- Agent number, age band, gender
- State and district, and whether it is a city or a village
- Mother tongue and second language
- Education level
- The role (school owner, teacher, admin, parent, or field expert) and the job
- Income band and household size
- Whether the person owns a smartphone

Caste, religion, social category, political view, looks, and ID numbers were not given to any agent.

## 3. Idea note sent to every agent

"ClassMark is a phone web app for small schools. A teacher marks attendance for a full class in under 2 minutes each morning. The school office then sees the day report and can export the month. The school pays a monthly fee. Teachers use it free."

## 4. Count tables (sample numbers)

Would you try it?

| Answer | Count of 200 |
|---|---|
| Yes | 118 |
| Only sometimes | 47 |
| No | 35 |

Useful score (1 to 5): average 3.9
Likely to pay score (1 to 5): average 3.1

Would pay, by role (sample):

| Role | Would pay yes | Main price worry |
|---|---|---|
| School owner | 21 of 30 | Fee must stay under daily office cost saved |
| Teacher | 12 of 80 | Teachers said school should pay, not them |
| Admin | 18 of 40 | Yearly bill approval from owner |
| Parent | 15 of 30 | Parents expected it free from school |
| Field expert | 9 of 20 | Small schools cancel when fees rise mid year |

## 5. Main reasons for yes

1. Saves double typing. Counted in 96 replies.
2. Absent list reaches office same morning. Counted in 71 replies.
3. Monthly report without register pages. Counted in 58 replies.

## 6. Main reasons for no or worry

1. Slow internet at school. Counted in 64 replies. Strongest in rural teacher replies.
2. Price too high for a small school. Counted in 52 replies. Strongest in owner replies.
3. Fear that data is not safe. Counted in 29 replies.
4. Owner will not approve a new tool mid year. Counted in 24 replies.

## 7. Short sample quotes

- "IN-112, teacher, 31, rural": "Paper register takes my first period. If tapping is faster than writing names, I will use it daily."
- "IN-008, school owner, 47, urban": "I will pay only if office typing stops fully. Half digital and half paper helps nobody."
- "IN-176, admin, 29, rural": "Internet drops at school after rain. Saving must not be lost when the net drops."

## 8. Run record (first rows only in this sample)

| Agent | Seed |
|---|---|
| IN-001 | 7001 |
| IN-008 | 7008 |
| IN-037 | 7037 |
| IN-112 | 7112 |
| IN-176 | 7176 |

Each seed in this table is that profile's own seed field from the library.
Sample seeds here are base seed 7000 plus the agent number (IN-001 is 7001, IN-112 is 7112).
In a real run this table has one row per agent, pilot and full run marked apart. Profiles can be rebuilt only with the same library version and the same runtime. Node and Python give different profiles for the same seed, and a new release can change what a seed gives. Fake ID numbers are never copied here.

## 9. Open questions after this run

- Real price test still pending. Simulated price answers are guesses.
- Offline saving for a full day with no internet was the top worry. FRD currently covers short drops only. See SRS OQ-8.
- Next step for the owner: talk to 5 real school owners before building.
