# Findings report

Three things your data shows, each backed by one of your published tables.
Next week you'll ask your AI app these questions and check whether it gets the same answers.

## Finding 1

**What I found** (one or two sentences, with a number):
Of the 778 complaints that match an official POPS, 751 (96.53%) are closed. Closed complaints with valid closing dates took 19.16 days on average, with a median of 10.59 days.

**From table:** `course.main.pops_311_status`

**The query or row that shows it:**

```sql
SELECT
    status,
    total_complaints,
    pct_of_complaints,
    avg_days_to_close,
    median_days_to_close
FROM course.main.pops_311_status
WHERE status = 'Closed';
```

**A question a user could ask the app to discover this:**
 What are the complaint statuses and processing times?
## Finding 2

**What I found:**
POPS complaints rose every year from 2020 (64) to 2024 (175), then fell to 107 in 2025. 2026 already has 185, the most of any year, even though the year is not over.
**From table:** `course.main.pops_311_monthly`

**The query or row that shows it:**

```sql
SELECT
    EXTRACT(YEAR FROM created_month) AS year,
    SUM(total_complaints) AS annual_complaints
FROM course.main.pops_311_monthly
GROUP BY year
ORDER BY year;
```

**A question a user could ask the app to discover this:**
 How many POPS complaints have been reported each year?
## Finding 3

**What I found:** 
Across all years, August has the most complaints (102), followed by July (97) and September (84). One possible reason is that more people use these spaces in warm weather, but this data has no visitor counts to test that.
**From table:** `course.main.pops_311_monthly`

**The query or row that shows it:**

```sql
SELECT
    EXTRACT(MONTH FROM created_month)::INTEGER AS month_number,
    STRFTIME(created_month, '%B') AS month_name,
    SUM(total_complaints) AS total_complaints
FROM pops_311_monthly
GROUP BY 1, 2
ORDER BY total_complaints DESC
```

**A question a user could ask the app to discover this:**
Which calendar months have the most POPS complaints?
---

## What this data can't tell you

Only complaints whose tax lot matches the official Manhattan POPS list are counted: 778 of 1,203 (64.7%) on December 6, 2026. The other 425 had no tax lot or a lot that is not on the list, and a few of them may be about real POPS. A complaint is also a report, not a confirmed violation.
