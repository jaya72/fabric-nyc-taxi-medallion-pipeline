# fabric-nyc-taxi-medallion-pipeline

An end-to-end data pipeline in Microsoft Fabric that takes messy New York City Yellow Taxi trip files every month, cleans them automatically, and turns them into a dashboard a business can actually use.

Raw vegetables → washed and cut → cooked meal ready to serve. That is the idea behind this project.

## Objective

Build a repeatable pipeline that:

1. Ingests public monthly NYC Yellow Taxi Parquet files
2. Stores them exactly as received
3. Cleans and validates them, moving bad rows aside with a reason instead of deleting them silently
4. Models the clean data into a simple star schema for reporting
5. Serves it to a Power BI dashboard

At the end, the repo shows working code, a clear architecture, real row counts from the data loaded, and a dashboard screenshot — not just notes from a tutorial.

## Business questions this answers

The source files contain millions of trips, but you cannot answer basic questions from the raw files alone. This pipeline makes these questions answerable:

- When are taxis busiest — by hour, day of week, and weekend vs. weekday?
- Which pickup zones earn the most revenue?
- What is the average fare, and what is the typical tip percentage?
- How long do trips usually take, and how far do they go?

## Architecture

```text
NYC TLC monthly Parquet files (public source)
        |
        v
Data Factory pipeline
  - Copy activity, monthly schedule
  - Watermark check: load only the new month
        |
        v
Lakehouse — Bronze
  Raw tables, exactly as received + audit columns
        |
        v
PySpark Notebook 1 — Bronze to Silver
  Clean types, deduplicate, add trip_duration_minutes
  Valid rows -> Silver | Bad rows -> quarantine table
        |
        v
PySpark Notebook 2 / SQL — Silver to Gold
  Star schema in Warehouse / Lakehouse SQL endpoint
        |
        v
SQL views + Power BI (Direct Lake)
  Dashboard on busiest times, revenue by zone,
  average fare and tip, and trip duration
```

**Tools used:** Microsoft Fabric, Data Factory, Lakehouse (OneLake, Delta tables), PySpark Notebooks, Warehouse and SQL, Power BI with Direct Lake.

## Medallion layers

| Layer | What it holds | What happens here |
|---|---|---|
| Bronze | Raw data | Monthly file copied exactly as it is. No cleaning. Adds `ingested_at` and `source_file` so every row can be traced back. |
| Silver | Cleaned data | Types fixed, duplicates removed, `trip_duration_minutes` calculated. Rows that fail a quality rule go to quarantine. |
| Gold | Ready to use | Clean trips organised for reporting as a star schema. This is what Power BI reads. |

### What happens to one trip

A valid trip — for example, 5 January, 8am, pickup in Manhattan, drop-off in Brooklyn, 2 miles, fare $15, tip $3 — flows through Bronze, passes the Silver checks, and lands in Gold in `fact_trips`, linked to its date and zone. It then appears in the dashboard.

A bad trip — fare $0, negative distance, or a drop-off time before the pickup time — does not disappear. It goes to the quarantine table with the rule it failed, so the data quality rate can be reported honestly.

## Gold schema — star schema

Gold is modelled so reporting is fast and simple to explain in an interview.

| Table | Type | Contents |
|---|---|---|
| `fact_trips` | Fact | One row per valid trip: pickup and drop-off times, distance, fare, tip, total amount, passenger count, duration, and keys to the dimensions |
| `dim_date` | Dimension | Date, day, month, year, day of week, weekend flag |
| `dim_vendor` | Dimension | Vendor ID and vendor name |
| `dim_zone` | Dimension | Pickup and drop-off zone ID, zone name, borough, service zone |

## Data quality rules

Silver applies these checks. Any row that fails is written to `silver_trips_quarantine` with a `quarantine_reason`.

- Fare amount must be greater than 0
- Trip distance must be greater than 0
- Drop-off time must be after pickup time
- Passenger count must be at least 1
- Pickup and drop-off zone IDs must be present
- No exact duplicate trips

After your first real load, update the Results section below with the actual counts — how many rows came in, how many passed, and how many were quarantined by reason.

## Incremental loading

The pipeline is designed to run monthly without reprocessing old data.

- A watermark table stores the last month successfully loaded.
- On each run, Data Factory checks the watermark and copies only the next month's file.
- Silver and Gold writes are idempotent for that month — re-running the same month replaces that month's partition instead of duplicating rows.
- This keeps run time and cost down as the dataset grows, and it is safe to retry after a failure.

## Repository structure

```text
fabric-nyc-taxi-medallion-pipeline/
├── README.md
├── docs/
│   ├── architecture.png          # add your architecture diagram here
│   └── project-objective.md      # plain-language objective and design notes
├── data-factory/
│   └── pipeline-notes.md         # pipeline steps, schedule, and watermark logic
├── notebooks/
│   ├── 01_bronze_to_silver.ipynb # cleaning, DQ checks, quarantine
│   └── 02_silver_to_gold.ipynb   # star schema build
├── sql/
│   ├── create_gold_tables.sql
│   └── views.sql                 # reporting views over Gold
├── powerbi/
│   └── dashboard-screenshot.png  # add after you build the dashboard
└── results/
    └── data-quality-log.md       # real row counts per load — fill in as you go
```

Keep notebooks, SQL, and screenshots in the repo as you build them. A reviewer should be able to follow Bronze → Silver → Gold without opening Fabric.

## How to run it

You need a Microsoft Fabric workspace with a trial or paid capacity, and a work or school Microsoft Entra ID account. A personal Outlook or Gmail account alone cannot start a Fabric trial — if you only have a personal account, create a free Azure tenant first and use the `onmicrosoft.com` user from that tenant to start the trial.

1. Create a Fabric workspace and a Lakehouse.
2. Run the Data Factory pipeline once for your first month to load Bronze. Check the row count against the source file.
3. Run `01_bronze_to_silver.ipynb`. Check the Silver count and the quarantine count — they should add up to the Bronze count.
4. Run `02_silver_to_gold.ipynb`, then run the SQL in `sql/` to create the Gold tables and views.
5. Connect Power BI to the Gold model using Direct Lake and build the dashboard from the business questions above.
6. Set the Data Factory pipeline to a monthly schedule and load the next month to prove incremental loading works.

## Dashboard

> Add your screenshot at `powerbi/dashboard-screenshot.png` and link it here once the dashboard is built.

Planned views:

- Trips by hour and day of week
- Revenue by pickup zone and borough
- Average fare and tip percentage over time
- Trip duration and distance distribution
- Data quality summary — valid vs. quarantined rows

## Results — fill in with your real numbers

Do not estimate these. Fill them in from your actual runs, month by month. Real numbers are what make this credible in an interview.

| Month loaded | Bronze rows | Silver rows | Quarantined rows | Top quarantine reason |
|---|---|---:|---:|---|
| _Example: 2024-01_ | _to fill in_ | _to fill in_ | _to fill in_ | _to fill in_ |

Key findings — add 2–3 bullets once you have dashboard results:

- _Busiest period found: to fill in_
- _Highest-revenue zone found: to fill in_
- _Average fare / tip found: to fill in_

## Skills this project demonstrates

| Skill | Where it shows in this project |
|---|---|
| Ingestion | Data Factory copy activity, monthly schedule, file handling |
| Storage | Lakehouse, OneLake, Delta tables, Bronze / Silver / Gold separation |
| Transformation | PySpark notebooks — cleaning, deduplication, derived columns |
| Data quality | Rule-based checks and a quarantine table with reasons |
| Data modelling | Star schema — `fact_trips` with date, vendor, and zone dimensions |
| SQL | Gold table creation and reporting views |
| Incremental design | Watermarking, idempotent monthly loads |
| BI serving | Power BI with Direct Lake, no import copy needed |
| Engineering practice | Version control on GitHub, documented design, reproducible steps |

These map directly to common data engineering interview topics: medallion architecture, incremental loads, data quality, and dimensional modelling.

## Project status

- [x] Repository created
- [ ] Fabric workspace and Lakehouse created
- [ ] First month loaded to Bronze
- [ ] Bronze to Silver notebook working, with quarantine
- [ ] Silver to Gold star schema built
- [ ] SQL views created
- [ ] Power BI Direct Lake dashboard built
- [ ] Second month loaded incrementally
- [ ] Real row counts and dashboard screenshot added to this README

## What I learned

_Use this section as you go — one short note per week in your own words. Interviewers ask about problems you hit, and this is where your answers will come from._

- _Week 1:_
- _Week 2:_

## About

Built by Jaya as a hands-on Microsoft Fabric learning project while preparing for data engineering roles, including preparation towards the DP-700 Fabric Data Engineer Associate certification.

Data source: NYC Taxi and Limousine Commission (TLC) Trip Record Data — public monthly Yellow Taxi trip files in Parquet format.
