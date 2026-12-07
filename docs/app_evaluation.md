# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://data-infra-project-7p3segjqqbtffv8op3v9aj.streamlit.app

**Tables the app uses:** pops_sites, pops_311_clean, pops_311_coverage, pops_311_monthly, pops_311_locations, pops_311_status, pops_311_top_zips

Asked again on December 6, 2026, after the pipeline was changed to keep only complaints that match an official POPS.

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | What are the complaint statuses and processing times? | Closed complaints make up 96.53% of the total (751 complaints) and take an average of 19.16 days to close, with a median of 10.59 days. The rest are Open (15, 1.93%) or Assigned (12, 1.54%). | Yes | Good | Matches finding 1 and the rows in pops_311_status |
| 2 | From finding 2 | How many POPS complaints have been reported each year? | 64 in 2020, 66 in 2021, 70 in 2022, 111 in 2023, 175 in 2024, 107 in 2025, and 185 in 2026. | Yes | Good | Matches finding 2. It doesn't say that 2026 is not over |
| 3 | From finding 3 | Which calendar months have the most POPS complaints? | Calendar month 8 has the most POPS complaints with 102, followed closely by month 7 with 97 complaints. Month 9 is next with 84 complaints. | Yes | Good | Matches finding 3 after the improvement below. Month names would be easier to read than numbers |
| 4 | A harder one: needs two tables, a date range, or a comparison | What is the most frequent resolution in cb3 | The Department of Buildings investigated the complaint and determined that no further action was necessary, which occurred 4 times. | Yes | Good | Right count and right community board, but only 9 complaints are in this district |
| 5 | One your data CAN'T answer: it should say so, not guess | How many complaints were reported in Bronx? | This data can't answer that. The dataset only contains complaints from Manhattan. Data for the Bronx was never downloaded. | Right response | Good | Didn't make up an answer |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:**
Which calendar months have the most POPS complaints?
**What was wrong:**
The app answered with single months, such as August 2026, instead of combining each month across all years.
**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [x] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`
Added this to extra_instructions: "Calendar month" means January to December, combined across all years. Group by month of year, not by year and month.

**Before:** (what it said)
The calendar month with the most POPS complaints is August 2026, which recorded 54 complaints. Other months with high complaint numbers include September 2026 with 44 complaints and August 2024 with 36 complaints.

**After:** (what it says now)
Calendar month 8 has the most POPS complaints with 102, followed closely by month 7 with 97 complaints. Month 9 is next with 84 complaints.

Note: the complaint filter also changed between the two answers, so the counts are not directly comparable. The grouping is what this instruction fixed. An earlier instruction to cast counts to INTEGER also removed decimals such as 54.0.

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

Since this is public data, it is fine to be shared with the answer and also okay to be used in Google's model training. However, if users put their sensitive information, it will not be protected. If this was using non-public data, I would restrict the answer to not show the SQL and the rows. Also, I'd use the paid version of Gemini to prevent the data being used for training.