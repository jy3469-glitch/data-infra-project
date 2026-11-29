# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://data-infra-project-7p3segjqqbtffv8op3v9aj.streamlit.app

**Tables the app uses:** (from project.toml)

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | What are the complaint statuses and processing times? | Complaints fall into three statuses: Closed (1,165 complaints, representing 97.08%), Open (21 complaints, 1.75%), and Assigned (14 complaints, 1.17%). For closed complaints, it took an average of 16.04 days and a median of 7.25 days to close. | Yes | Good | Answered everything correctly |
| 2 | From finding 2 | How many POPS complaints have been reported each year? | Between 2020 and 2026, POPS complaints ranged from a low of 106 in 2020 to a high of 256 in 2026. Specifically, there were 109 complaints in 2021, 118 in 2022, 180 in 2023, 255 in 2024, and 176 in 2025. | Yes | Good | Answered everything correctly |
| 3 | From finding 3 | Which calendar months have the most POPS complaints? | Based on the data, the calendar month with the most POPS complaints is August 2026 with 54.0 complaints, followed by September 2026 with 44.0 complaints and August 2024 with 36.0 complaints. | Yes | Good | Answered everything correctly |
| 4 | A harder one: needs two tables, a date range, or a comparison | What is the most frequent resolution in cb3 | In community board 3, the most frequent resolution occurred 12 times when the Department of Buildings tried to investigate but could not find the location. | Yes | Good | Answered everything correctly |
| 5 | One your data CAN'T answer: it should say so, not guess | How many complaints were reported in Bronx? | This data can't answer that. The dataset only contains Manhattan complaints and does not include data for the Bronx. | Right response | Good | Didn't make up the answer |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:**
Which calendar months have the most POPS complaints?
**What was wrong:**
Number of complaints were showing up to two dicimal places. 
**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [x] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`
Added "Counts are whole numbers: when you add up counts with SUM, cast the result to INTEGER, for example SUM(total_complaints)::INTEGER AS total_complaints" to extra_instructions.

**Before:** (what it said)
Based on the data, the calendar month with the most POPS complaints is August 2026 with 54.0 complaints, followed by September 2026 with 44.0 complaints and August 2024 with 36.0 complaints.

**After:** (what it says now)
The calendar month with the most POPS complaints is August 2026, which recorded 54 complaints. Other months with high complaint numbers include September 2026 with 44 complaints and August 2024 with 36 complaints.

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

Since this is public data, it is fine to be shared with the answer and also okay to be used in Google's model training. However, if users put thier sensitive information, it will not be protected. If this was using non-public data, I would restrict the answer to not show the SQL and the rows. Also, I'd used the paid version of Gemini to prevent the data being used for training.