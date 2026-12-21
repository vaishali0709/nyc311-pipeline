# NYC 311 dashboard extracts

[NYC 311 Response Times on Tableau Public](https://public.tableau.com/app/profile/vaishali.singh6053/viz/NYC311ResponseTimeAnalysis/NYC311ResponseTimes) · [Pipeline and interpretation](../README.md)

I exported four tables from BigQuery so each chart could use a percentile calculated at the level it displays. The files are snapshots. The daily ingestion job updates the warehouse separately.

| Extract | Rows | What to look for |
|---|---:|---|
| [Agency](1_agency.csv) | 10 | Compare workloads alongside closure times. Agencies handle different types of cases. |
| [Complaint type](2_complaint_type.csv) | 37 | Elevator requests had a median of 17.9 hours and a 90th percentile of 391.2 hours. |
| [Weekends](3_weekend.csv) | 6 | The weekend median is lower overall and higher in both complaint types shown separately. |
| [Borough](4_borough.csv) | 6 | The unspecified group has 795 requests, of which 41.5% were open at extraction. |

## Why I used separate files

I first tried a single export grouped by date, agency, complaint type, borough and channel. That let me sum the request counts, but the grouped medians couldn't recover the median of all the original durations. A median of daily medians gives the same weight to a quiet day and a busy one.

I calculated each percentile from the underlying durations before exporting it. That limits cross-filtering. For a new combination of borough and complaint type I'd query the request-level table again.

The [analysis SQL](../analysis/findings_queries.sql) includes the weekend comparison and related checks. The agency query there averages daily medians, so use the agency CSV for the values shown on the dashboard. Time bands are project assumptions. Open cases and invalid closure times have no measured duration.
