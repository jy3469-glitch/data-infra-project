# Data dictionary

## Part 1 · About the project

**Project:** 311 complaints that a privately owned public space (POPS) in Manhattan isn't following its public-access rules ("Privately Owned Public Space/Non-Compliance"), from January 2020 to today.

**Source:** NYC Open Data, 311 Service Requests (dataset erm2-nwe9), https://data.cityofnewyork.us/d/erm2-nwe9. Only rows with borough 'MANHATTAN' and descriptor 'Privately Owned Public Space/Non-Compliance' are downloaded. The official POPS list is a saved copy of the city's POPS dataset (data/POPS.csv); it does not refresh daily.

**Refreshed:** Daily at 11:17 UTC (about 6 AM New York time) by GitHub Actions. Each run downloads every matching complaint (the earliest is from January 2020) and replaces all seven tables. If any check fails, nothing is published and the tables keep the last successful run.

**Removed on purpose:** Complaints whose tax lot (BBL) is missing or is not on the official Manhattan POPS list are left out of every complaint table. On December 6, 2026, 778 of 1,203 downloaded complaints matched (64.7%) and 425 were left out. Current numbers are in pops_311_coverage. pops_311_locations leaves out complaints with no address. pops_311_top_zips leaves out complaints with no ZIP code and keeps only the top 20.

---

## Part 2 · The tables

`pops_311_clean` has every complaint that matched an official POPS. `pops_311_monthly`, `pops_311_locations`, `pops_311_status` and `pops_311_top_zips` are summaries built from it. `pops_sites` is the list of POPS. `pops_311_coverage` says how many downloaded complaints matched. If a summary can't answer a question, use `pops_311_clean`.
Shared columns: `incident_zip` (clean, locations, top_zips), `status` (clean, status), `created_month` (clean, monthly), `bbl` (clean, sites).
To count complaints per POPS, group pops_311_clean by pops_number and show building_name and pops_address. To include POPS with 0 complaints, start from pops_sites and LEFT JOIN pops_311_clean on bbl.
Every complaint row is already a Manhattan POPS complaint handled by DOB, so never filter on borough, agency, complaint_type or descriptor.

### Table 1: `course.main.pops_311_clean`

**What it is:** The clean table

**One row is:** one complaint

**Built from:** raw joined to pops_sites on bbl; only matching complaints are kept

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| unique_key | integer | The city's ID for the complaint | unique; never repeated | 51015195 |
| created_date | timestamp | When the complaint was made | New York time; January 2020 onward | 2021-06-24 23:41:43 |
| created_day | date | Day the complaint was made | date only | 2021-06-24 |
| created_month | date | Month the complaint was made | first day of the month | 2021-06-01 |
| created_year | integer | Year the complaint was made | 2020 or later | 2021 |
| closed_date | timestamp | When the complaint was closed | New York time; empty if not closed | 2021-07-20 00:00:00 |
| days_to_close | number | Days from complaint to closing | days with decimals; only when status is 'Closed', otherwise empty | 25.01 |
| status | text | Where the complaint stands today | values seen so far: 'Closed', 'Open', 'Assigned' | Closed |
| agency | text | Agency that handles it | always 'DOB' | DOB |
| complaint_type | text | 311 category | always 'Special Projects Inspection Team (SPIT)' | Special Projects Inspection Team (SPIT) |
| descriptor | text | 311 subtype | always 'Privately Owned Public Space/Non-Compliance' | Privately Owned Public Space/Non-Compliance |
| descriptor_2 | (empty) | Second subtype | always empty; don't use | |
| resolution_description | text | DOB's standard note on what it did: the outcome, not what the complaint was about | one of about 18 standard sentences, or empty. Find outcomes with ILIKE: '%no further action%', '%summons%' (OATH summons issued), '%referred it to%' (sent to another agency), '%another service request%' (duplicate), '%locate%' (premises not found) | The Department of Buildings reviewed this complaint and determined that no further action was necessary. |
| resolution_action_updated_date | timestamp | When that note was last updated | New York time; can be empty | 2021-07-20 00:00:00 |
| borough | text | Borough | always 'MANHATTAN' | MANHATTAN |
| community_board | text | Community district | '01 MANHATTAN' to '12 MANHATTAN', or 'Unspecified MANHATTAN'; "Community District 5" is '05 MANHATTAN' | 07 MANHATTAN |
| incident_address | text | Address given for the complaint | upper case; may contain repeated spaces; some are only a street name (e.g. 'BROADWAY'); can be empty. To match an address, compare regexp_replace(UPPER(TRIM(incident_address)), '\s+', ' ', 'g') with single spaces | 142 WEST   65 STREET |
| incident_zip | text | ZIP code | 5 digits, stored as text; can be empty | 10023 |
| bbl | text | Tax lot ID (borough, block, lot) | 10 digits, stored as text; never empty; always on the POPS list | 1012927502 |
| latitude | number | Latitude of the location | decimal degrees; can be empty | 40.773557 |
| longitude | number | Longitude of the location | decimal degrees (negative in NYC); can be empty | -73.983475 |
| pops_number | text | The city's ID for the POPS at this tax lot | one per POPS | M050112 |
| building_name | text | Name of the POPS building | can be empty; then use pops_address | 432 Park Avenue |
| pops_address | text | Official address of the POPS | upper-case street, then city, state and ZIP | 432 PARK AVENUE, New York, NY 10022 |
| year_completed | integer | Year the building was completed (not the complaint year) | 1963 to 2019; empty if unknown | 2017 |
| public_space_type | text | Kinds of public space at the POPS | one or more types separated by '; '. Search with ILIKE, e.g. '%Plaza%' | Public Plaza; Urban Plaza |

### Table 2: `course.main.pops_311_monthly`

**What it is:** A trend

**One row is:** one month

**Built from:** pops_311_clean

**Watch out:** A month with no complaints has no row (it is missing, not 0). `closed_complaints` counts complaints made that month that are closed today, not complaints closed during that month. For complaints closed in a given month, use closed_date in pops_311_clean.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| created_month | date | Month the complaints were made | first day of the month | 2021-06-01 |
| total_complaints | integer | Complaints made that month | count | |
| closed_complaints | integer | Of those, how many are 'Closed' today | count; never more than total_complaints | |

### Table 3: `course.main.pops_311_locations`

**What it is:** A ranking of repeat locations

**One row is:** one address and ZIP code

**Built from:** pops_311_clean (complaints with no address are left out)

**Watch out:** Counting rows counts addresses, not complaints; add up total_complaints instead. To join with pops_311_clean, use address = UPPER(TRIM(incident_address)) and the same incident_zip. A row whose address is only a street name (e.g. 'BROADWAY') can combine different places on that street.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| address | text | Complaint address in upper case, leading/trailing spaces removed | repeated spaces inside are kept; some rows are only a street name; to match an address, compare regexp_replace(address, '\s+', ' ', 'g') with single spaces | 142 WEST   65 STREET |
| incident_zip | text | ZIP code | 5 digits, stored as text; can be empty | 10023 |
| total_complaints | integer | All complaints at this address | count | |
| first_complaint | date | Day of the first complaint here | date | |
| latest_complaint | date | Day of the most recent complaint here | date | |
| years_with_complaints | integer | How many different years had a complaint here | 1 or more | |

### Table 4: `course.main.pops_311_status`

**What it is:** Key metrics by status

**One row is:** one status

**Built from:** pops_311_clean

**Watch out:** Average and median days to close exist only on the 'Closed' row; they are empty for other statuses.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| status | text | Complaint status | values seen so far: 'Closed', 'Open', 'Assigned' | Closed |
| total_complaints | integer | Complaints with this status | count | 751 |
| pct_of_complaints | number | Share of all complaints | percent 0–100, 2 decimals; the rows add to 100 | 96.53 |
| avg_days_to_close | number | Average days from complaint to closing | days, 2 decimals; 'Closed' row only | 19.16 |
| median_days_to_close | number | Median days from complaint to closing | days, 2 decimals; 'Closed' row only | 10.59 |

### Table 5: `course.main.pops_311_top_zips`

**What it is:** A ranking

**One row is:** one ZIP code (top 20 only)

**Built from:** pops_311_clean (complaints with no ZIP are left out)

**Watch out:** Only the 20 ZIP codes with the most complaints. For any other ZIP, the ZIPs with the fewest complaints, or how many ZIPs have complaints, use pops_311_clean.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| incident_zip | text | ZIP code | 5 digits, stored as text | 10022 |
| total_complaints | integer | All complaints in that ZIP | count | 110 |

### Table 6: `course.main.pops_sites`

**What it is:** The official POPS list, Manhattan only

**One row is:** one POPS

**Built from:** data/POPS.csv (2 Manhattan POPS with no tax lot are left out)

**Watch out:** This table has no complaints in it. A POPS with no matching complaint is still listed here.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| pops_number | text | The city's ID for the POPS | unique | M050112 |
| bbl | text | Tax lot ID; joins to pops_311_clean.bbl | 10 digits, stored as text; unique | 1012927502 |
| building_name | text | Name of the building | can be empty; then use pops_address | 432 Park Avenue |
| pops_address | text | Official address | upper-case street, then city, state and ZIP | 432 PARK AVENUE, New York, NY 10022 |
| year_completed | integer | Year the building was completed | 1963 to 2019; empty if unknown | 2017 |
| public_space_type | text | Kinds of public space | one or more types separated by '; ' | Public Plaza; Urban Plaza |

### Table 7: `course.main.pops_311_coverage`

**What it is:** How many downloaded complaints matched an official POPS

**One row is:** the whole download (there is only one row)

**Built from:** raw and pops_sites

**Watch out:** Use this table only for questions about how complete the data is. For the number of POPS complaints, use pops_311_clean.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| all_complaints | integer | Complaints downloaded from 311 | count | 1203 |
| matched_complaints | integer | Complaints at an official POPS tax lot; the ones in the other tables | count | 778 |
| unmatched_complaints | integer | Complaints left out | count | 425 |
| matched_pct | number | Share that matched | percent 0–100, 1 decimal | 64.7 |

---

## Part 3 · What this data can't tell you

1. Manhattan only. Other boroughs were never downloaded, so a question about Brooklyn has no answer here; it does not mean Brooklyn had zero complaints.
2. It can't say what was wrong with a space. Every complaint has the same category, and resolution_description only records what DOB did (for example, no action needed, a summons, or a referral), not what the person reported.
3. A complaint is a report, not a confirmed violation. About half were closed with no further action, and some are duplicates handled under another service request number.
4. status shows where each complaint stands today, not when it was made. Recent complaints are more likely to still be 'Open' or 'Assigned'.
5. About a third of the downloaded complaints are left out because their tax lot is missing or is not on the official POPS list. A few of them may be about real POPS, so a POPS with no complaints here may still have been reported.
6. Complaints are matched by tax lot, not by the exact spot, and complaint addresses are messy (repeated spaces, different addresses for the same building).

## Part 4 · Example questions it can answer

1. What are the complaint statuses and processing times? (pops_311_status)
2. How many POPS complaints have been reported each year? (pops_311_clean or pops_311_monthly)
3. Which calendar months have the most POPS complaints? (pops_311_monthly)
4. Which five ZIP codes have the most POPS complaints? (pops_311_top_zips)
5. Which addresses have the most repeat complaints? (pops_311_locations)
6. How many complaints led to an OATH summons? (pops_311_clean, resolution_description)
7. What share of complaints came from Community District 5? (pops_311_clean, community_board = '05 MANHATTAN')
8. Which POPS have the most complaints? (pops_311_clean, pops_number)
9. How many of the downloaded complaints match an official POPS? (pops_311_coverage)
