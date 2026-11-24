# Findings report

Three things your data shows, each backed by one of your published tables.
Next week you'll ask your AI app these questions and check whether it gets the same answers.

## Finding 1

**What I found** (one or two sentences, with a number):
Of the 1,188 POPS-related service requests, 1,159 (97.56%) were classified as closed. Closed requests with valid closure dates had a mean closure time of 15.89 days and a median of 7.22 days.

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
POPS report is increasing annually before 2025. However, already 244 complaints have been recorded, even though this year is not yet completed.
**From table:** `course.main.pops_monthly`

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
The most complaints were reported on August it seems the number of complaints follows the number of users, as user volume depends on how good the weather is.
**From table:** `course.main.311_monthly`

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

One limit a reader should know before trusting these findings (missing places, short time span, how values are collected):
