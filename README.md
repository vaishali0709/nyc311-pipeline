# NYC 311 service requests

**Do requests close faster on weekends?** Across 642,327 requests in the saved dashboard extract, the median time to close was 2.2 hours on weekends and 4.5 hours on weekdays. When I checked two complaint types separately, the direction reversed in both.

[NYC 311 Response Times on Tableau Public](https://public.tableau.com/app/profile/vaishali.singh6053/viz/NYC311ResponseTimeAnalysis/NYC311ResponseTimes) · [Download the four extracts](dashboards/) · [Check the daily runs](https://github.com/vaishali0709/nyc311-pipeline/actions/workflows/daily_pipeline.yml)

## What changed when I split the data

| Requests by day filed | Weekday median | Weekend median |
|---|---:|---:|
| All requests | 4.5 h | 2.2 h |
| Illegal parking | 1.4 h | 1.7 h |
| Unsanitary conditions | 213.7 h | 226.7 h |

The overall result gives a different impression from either example. Before recommending weekend staffing changes, I'd compare like-for-like requests across more complaint types and check how many were still open. These two examples alone can't explain the entire citywide gap.

The [weekend extract](dashboards/3_weekend.csv) counts requests by creation day. The medians use valid closure times. An open request contributes to volume while its time to close remains unknown.

### Where the median hides the wait

For elevator complaints the median was **17.9 hours**. The 90th percentile was **391.2 hours**, just over 16 days. I'd show both measures in an operations review. A typical wait of less than a day says little about the slowest cases.

The [dashboard files](dashboards/README.md) are a fixed snapshot. The scheduled job refreshes BigQuery. It doesn't republish Tableau or replace those CSVs.

## How the pipeline works

1. [Python ingestion](ingest/load_311.py) requests records from [NYC Open Data](https://data.cityofnewyork.us/resource/erm2-nwe9.json) in pages of 10,000. Each page loads into BigQuery as it arrives. A retry can pick up from the latest creation timestamp already stored.
2. [dbt staging](dbt/models/staging/stg_311_requests.sql) keeps the most recently loaded copy of each request ID. The loader includes the boundary timestamp again because multiple requests can arrive in the same second.
3. [The fact table](dbt/models/marts/fct_service_requests.sql) keeps one row per request. I calculate elapsed hours from creation to closure and leave the duration blank for open cases or impossible dates. [Reporting models](dbt/models/marts/) group requests by agency, complaint type and borough.
4. [GitHub Actions](.github/workflows/daily_pipeline.yml) runs the ingestion tests, loads the data, checks source freshness and builds the dbt models. The workflow is scheduled for 06:00 UTC and also supports manual runs and selected pushes to main.

## Two checks that changed the analysis

**Complaint names.** A mismatch between `ELECTRIC` and `Electric` used to send electrical complaints into the default time band. The allowed-values test passed because 96 hours was a valid band. The model now normalises case before matching. I'd add a test for the expected band of each named complaint type.

**Retention.** The [current loader](ingest/load_311.py) sets a 59-day initial lookback and a 59-day expiration on raw partitions, including existing partitions. This is a rolling dataset. Older setup notes about a 90-day backfill or removing expiration manually predate that change. A manual override alone won't persist across runs.

## Limits on interpretation

- The 12, 24, 72 and 96-hour bands are my working assumptions. NYC agency performance standards may differ. The model scores only closed requests with a valid duration.
- A case can close without the underlying issue being resolved. The loader also follows creation time, so it can miss later closures or corrections to older records. I'd reconcile open cases before using the backlog for staffing.
- If an entire page shares one timestamp, the current safeguard can skip records. A cursor that also uses the request ID would handle that boundary.
- The [analysis queries](analysis/findings_queries.sql) include an average of daily agency medians. The dashboard uses medians across individual requests. Those measures answer different questions.

## Run locally

Use Python 3.11 and a dedicated BigQuery project. [SETUP.md](SETUP.md) covers configuration. Keep the credentials file outside the repository. The commands below use the checked-in dbt profile and a shell with the two environment variables set.

```bash
python -m pip install -r requirements.txt
export GCP_PROJECT=your-project-id
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json
python -m unittest discover -s tests -v
python ingest/load_311.py
cd dbt
export DBT_PROFILES_DIR=.
dbt deps
dbt source freshness
dbt build
```

Replace the sample project ID in [findings_queries.sql](analysis/findings_queries.sql) before running those queries in your own BigQuery workspace.
