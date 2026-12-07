# Architecture note

**Project:** Manhattan POPS complaints

**App:** https://data-infra-project-7p3segjqqbtffv8op3v9aj.streamlit.app   **Repo:** https://github.com/jy3469-glitch/data-infra-project

**Who it's for and what it answers:** Planners and public space advocates who want to know when and where people report that Manhattan's privately owned public spaces (POPS) are not following their rules, and how the city responds.

## The system
```
[ Source: NYC 311 API (erm2-nwe9), Official POPS list: data/POPS.csv  ]
        │  scheduled daily at 11:17 UTC by GitHub Actions (pipeline.py + project.toml)
        │  kept only complaints that match the official POPS list 
        ▼
[ Checks: 6 rules ]──── any fail ──► run stops, red X, nothing published
        │  all pass
        ▼
[ MotherDuck: 7 tables ]  (clean: pops_311_clean; lookup: pops_sites;
        │                  analysis: monthly, locations, status, top_zips, coverage)
        ▼
[ Streamlit app ]◄────► [ Gemini (gemini-3.5-flash-lite) writes SQL from docs/data_dictionary.md ]
        │
        ▼
[ Someone asks: "How many POPS complaints have been reported each year?" ]
```

## Three decisions and their tradeoffs

| Decision | What I chose | What I didn't choose | The tradeoff: what I gained, what I gave up |
|---|---|---|---|
| 1. Which complaints count | Only complaints whose BBL is on the official POPS list: 778 of 1,203 (64.7%) on December 6, 2026 | Keeping all complaints, or matching the rest to the nearest POPS | Every row is tied to a known POPS lot. I gave up 425 complaints, and a few of them may be about real POPS. |
| 2. What "fresh" means | Newest complaint is under 14 days old | The first version, 3 days | POPS complaints average less than one a day, so a quiet stretch stopped the pipeline. 14 days avoids false alarms, but a real outage at the source can go unnoticed for up to two weeks. |
| 3. How much to download | Every matching complaint since 2020, replaced on each run | Only the last few days | Status changes to old complaints are picked up, and yearly trends work. Each run downloads everything again, which is fine for about 1,200 rows but not for all of 311. |

## What it handles well, and what it can't do

**Handles well:** Counts and trends, such as "Which five ZIP codes have the most POPS complaints?" Every answer shows its SQL and rows.

**Known limits:**

1. A complaint is a report, not a confirmed violation, and the data doesn't say what was wrong with the space.
2. Manhattan only. The POPS list is a saved file, so new POPS appear only when I update it.
3. Gemini can misread a question. It first read "calendar months" as single months such as August 2026, so I added an instruction to combine all years.

## What leaves my control

Each question, the table descriptions and up to 50 result rows go to Google's free Gemini tier. That is acceptable here because the data is already public, but anything sensitive a user types into a question is not protected. Before using non-public data, I would move to the paid version of Gemini so the data isn't used for training, and send only summary results.

## AI use

I used Claude to review the pipeline, test how complaints match the POPS list, write the SQL for the join, add the course's chart and map version of the app, and help to find which part of document to write and fix. The app itself uses Gemini to write SQL and explain results.
