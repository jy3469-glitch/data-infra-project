# Data dictionary

This file describes the tables your pipeline publishes. Copy the Columns section once per table. In Session 5, an AI model will read it to write SQL
against your data, so a clear description here means better answers there. Write it for a
smart reader who has never seen your data.

## The table

**Table name on MotherDuck:** `course.main.course.main.pops_311_clean`

**One row is:** (the grain, e.g. "one country in one year")
 One POPS-related 311 service request in Manhattan.
**Source:** (API name and link to its documentation)
https://dev.socrata.com/foundry/data.cityofnewyork.us/erm2-nwe9
**Refreshed:** (e.g. "daily at 6 AM New York time by GitHub Actions; a full snapshot of the last 14 days")
Daily by GitHub Actions. A full snapshot of matching records from January 2020 to the present, replacing the previous table.
**Removed on purpose:** (rows the pipeline drops, and why, e.g. "regions like 'World', so averages count countries only")
Complaints outside Manhattan and complaints whose descriptor is not "Privately Owned Public Space/Non-Compliance" are excluded during extraction.
## Columns

| Column | Type | What it means | Units or allowed values | Example |
table_name	column_name	data_type	is_nullable
pops_311_clean	unique_key	BIGINT	YES
pops_311_clean	created_date	TIMESTAMP	YES
pops_311_clean	closed_date	TIMESTAMP	YES
pops_311_clean	agency	VARCHAR	YES
pops_311_clean	complaint_type	VARCHAR	YES
pops_311_clean	descriptor	VARCHAR	YES
pops_311_clean	resolution_description	VARCHAR	YES
pops_311_clean	resolution_action_updated_date	TIMESTAMP	YES
pops_311_clean	status	VARCHAR	YES
pops_311_clean	borough	VARCHAR	YES
pops_311_clean	incident_address	VARCHAR	YES
pops_311_clean	incident_zip	VARCHAR	YES
pops_311_clean	bbl	VARCHAR	YES
pops_311_clean	community_board	VARCHAR	YES
pops_311_clean	latitude	DOUBLE	YES
pops_311_clean	longitude	DOUBLE	YES
pops_311_clean	descriptor_2	INTEGER	YES
pops_311_clean	created_day	TIMESTAMP	YES
pops_311_clean	created_month	TIMESTAMP	YES
pops_311_clean	created_year	INTEGER	YES
pops_311_clean	days_to_close	DOUBLE	YES
pops_311_locations	address	VARCHAR	YES
pops_311_locations	incident_zip	VARCHAR	YES
pops_311_locations	total_complaints	BIGINT	YES
pops_311_locations	first_complaint	TIMESTAMP	YES
pops_311_locations	latest_complaint	TIMESTAMP	YES
pops_311_locations	years_with_complaints	BIGINT	YES
pops_311_monthly	created_month	TIMESTAMP	YES
pops_311_monthly	total_complaints	BIGINT	YES
pops_311_monthly	closed_complaints	BIGINT	YES
pops_311_status	status	VARCHAR	YES
pops_311_status	total_complaints	BIGINT	YES
pops_311_status	pct_of_complaints	DOUBLE	YES
pops_311_status	avg_days_to_close	DOUBLE	YES
pops_311_status	median_days_to_close	DOUBLE	YES
pops_311_top_zips	incident_zip	VARCHAR	YES
pops_311_top_zips	total_complaints	BIGINT	YES


## What this data can't tell you

(2–3 limits: years not covered, places missing, how values are estimated, anything a user might wrongly assume)

## Example questions it can answer

1.How many POPS-related complaints have been reported since 2020?
2.What administrative responses are most frequently recorded?
3.Which complaints are currently open?