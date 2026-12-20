# Optional: simulated feedback run for an idea (India market only)

Read this file only when the user is testing an idea for the India market and you want to suggest this run. It is optional. Never start it without asking the user first.

## What it is

You start about 100 to 200 agents. Each agent gets one made up Indian identity from the library https://github.com/Abhay557/indian-fakedata (npm: `@abhay557/indian-fakedata`, PyPI: `indian-fakedata`). Each agent answers questions about the idea as that person. You collect all replies and count them.

Why the library fits: it makes fake Indian profiles where the parts fit together, such as state, language, education, job, and income. Keep the `synthetic: true` mark on every profile.

## Use it only when all four checks pass

1. The user is validating an idea, and the problem is clear enough to explain in 3 or 4 lines: what the product is, who it is for, and a rough price guess if any.
2. The target market is India. This library makes Indian profiles only. If the market is another country, do not use it. Say so in one line and move on.
3. The user has a paid plan or an agent subscription that can run many agents. Ask this directly: "Do you have a paid plan that lets me run 100 to 200 agents? It will use part of your limit and take some time." Do not assume. If the answer is no, or you do not know, do not run it. You may offer a small fallback instead: act out 10 to 20 roles one by one in this same chat, and label it clearly as a small sample.
4. Your tools can actually start that many agents. If they cannot, say so honestly. Do not write 200 replies yourself in one voice and call it a run.

## Step A: make expert identities that fit the field

This is the most important part. A random identity gives random feedback. The identity must fit the field the idea is being tested in.

1. From the BRD and draft PRD, write 3 to 6 role types. Roles must come from the idea's own field (its industry). Mix buyers, daily users, and field experts. For example, a school attendance app: school owner who pays, school admin, class teacher, parent, and a person who sells software to schools. A loan app for shops: kirana shop owner, bank loan officer, a salaried person who took a loan, and a shop accountant. Fix the share of each role before generating, for example 30 owners, 80 teachers, 40 admins, 30 parents, 20 experts, for a run of 200.
2. Generate profiles with the library using filters from Round 2. The CLI has `--state`, `--areaType` (urban or rural), `--minAge`, `--maxAge`, `--gender`, `--education`, and `--occupation`. The `--occupation` option takes broad sectors such as `cultivator` or `other_worker`, not job titles. So a role like teacher or school owner is added by you in the next step.
3. Add the expert role on top of the library profile, and check the two fit together. A 24 year old profile with low income cannot be a school owner of 15 years. An expert role must match the profile's age, education, and income. If they clash, generate a new profile with a new seed. Never force a role onto a profile that cannot hold it.
4. Spread the run wide: different states, city and village, men and women, younger and older people, as the target market in Round 2 says. Write the mix in a table before running, so the result is not 200 copies of one type of person.
5. Give each agent a plain number only, such as IN-037. Do not put fake ID numbers (Aadhaar, PAN, phone) into the saved papers or the agent's task.

### Write each agent's task yourself. Do not paste the library's persona prompt

The prompt made by `--persona` or `generatePersona` (the `systemPrompt` and `fullPrompt` fields) puts caste, social category, religion, political view, and looks into the agent's identity. This test is about the product, not about groups of people, so those must stay out of the agent's task and out of its reply.

Generate plain profiles. Then write each agent's task from these fields only:

- agent number, age band, gender
- state and district, and whether it is a city or a village
- mother tongue and second language
- education level
- the role (step 3) and the job
- income band and household size
- whether the person owns a smartphone

If a later library release adds a way to leave the other fields out of its persona prompt, you may use that prompt. Read the library's current README first. Do not assume.

## Pilot first: run 20 agents before the full run

Never spend a paid limit on 200 agents with untested roles. First make 20 identities with the full role mix from Step A and run only those 20. Show the user three things before scaling up: the role mix table, the questions as agents will see them, and 3 sample replies. Ask: "Roles and questions look right? I will now run the full 100 to 200." If the user changes a role or a question, fix the mix and run a fresh pilot. Only after a clear yes do you generate the full count.

## Step B: ask every agent the same questions

Send the same short idea note and the same questions to every agent. Each agent answers only as its own identity. Use simple words in the idea note, the same level a real customer would hear. If the target users mainly speak Hindi or Hinglish, write the idea note and the questions in that language and tell agents to reply in it. (The library's `--persona-lang` option only changes its own persona prompt, which you are not using.) Count the replies after the run and write the count tables in English.

1. Does this problem happen to you? How often, and what do you do today instead? What does that cost you in time or money?
2. Would you try this product? Yes, no, or only sometimes? Say why in your own words as this person.
3. Would you pay for it? If yes, how much per month feels right, and who would pay, you or someone else? If no, say no clearly.
4. What is your biggest worry? Price, trust, internet, language, privacy, approval from your boss or family, or something else?
5. What one change would make you say yes?
6. Give two numbers from 1 to 5: how useful is this to you, and how likely are you to pay.

Rules for these agents:

- Stay in the identity. Use only what such a person would know. A village teacher with slow internet should mention slow internet, not cloud words.
- Give reasons from job, daily work, age, city or village, education, income, family duty, or approval from others.
- Do not be polite for the sake of it. A fake yes is useless. If the answer is no, the agent must say no and give the real reason.
- No agent contacts a real person, posts anything online, or pretends to be a real customer outside this run. This is practice feedback inside the project only. That is also the rule in the library's own use terms: research and simulation only, never fake accounts talking to real people.

## Step C: count the replies and write them down

1. Count answers per question: yes, no, unsure counts; average of the two 1 to 5 scores; price ranges grouped by role type. Group worries into 4 or 5 main reasons, with counts.
2. Show where groups differ. For example "owners said yes but price is high, teachers said yes but internet is the worry". A difference between groups is often more useful than the total count.
3. Save the result in `docs/validation-feedback.md`. At the top write: date, library name, library version, runtime (Node or Python), total agents (pilot count and full count), the role mix table, and the place filters used. Then the count tables, the main reasons for yes and for no, and 5 to 10 short quotes with only role, age band, and city type shown, like "IN-112, teacher, 31, rural".
4. At the end of the same file add the run record: one row per agent with the agent number and the profile's own `seed` field, like `IN-037 = seed 1042`. Write one line under it: profiles can be rebuilt only with the same library version and the same runtime, because Node and Python give different profiles for the same seed, and a new release can change what a seed gives. Keep fake ID numbers out of this table.
5. Copy the useful parts into `docs/MRD.md` under a clear heading: "Simulated feedback (made up agents, not real interviews)". Simulated replies are guesses about the market. They never become facts in the MRD. In particular, a price that agents accepted is still a guess until a real customer confirms it.
6. End by telling the user the honest limit in one line: "This shows how the idea sounds to 200 made up Indian experts. It is not proof that real people will pay. Next step is to talk to 5 real people from the strongest group." Suggest that real talk as the next step in the summary table.

## Run day checklist

- [ ] Idea fits in 3 or 4 lines, target market is India, user said yes clearly and has a paid plan for the count.
- [ ] Role counts add up to the total, and place filters (state, city or village, age band, education, job) are written from Round 2.
- [ ] Reply language chosen (English, Hindi, or Hinglish) to match target users.
- [ ] Each agent's task uses only the allowed fields above. No caste, religion, social category, political view, looks, or ID numbers.
- [ ] Pilot of 20 shown to the user and approved. Pilot agents are removed from the full count, so nobody is counted twice.
- [ ] Total count and paid limit cost confirmed with the user one last time before the full run.
- [ ] Raw replies saved while working, in a run file beside the project papers. Never edit a reply to make it look better.
- [ ] Library version, runtime, and per-agent seeds recorded.
- [ ] Counts, reason groups, run record, and MRD copy done as in Step C. Honest limit line given in the summary table.

If the library cannot be installed, stop and say so. Do not invent identities by hand and call them library profiles. Only make identities by hand if the user agrees, and label them manual roles, not library profiles.
