# Data Quality Monitor

A local data engineering project that loads customer, order, and payment CSVs, checks data quality, records runs, and displays findings in a dashboard.

## Run the full app with Docker

From this folder, start PostgreSQL and the dashboard together:

```powershell
docker compose up --build -d
```

Open `http://localhost:8501` in your browser. Docker Compose waits until PostgreSQL is healthy before starting the dashboard.

To see service status:

```powershell
docker compose ps
```

To stop the app while keeping the database volume:

```powershell
docker compose down
```

To remove the database and its stored data too:

```powershell
docker compose down -v
```

## Upload CSV files

On the dashboard, upload all three CSV files before clicking **Run pipeline**. Required headers:

- `customers.csv`: `customer_id`, `full_name`, `email`, `signup_date`
- `orders.csv`: `order_id`, `customer_id`, `order_date`, `amount`, `status`
- `payments.csv`: `payment_id`, `order_id`, `payment_date`, `amount`, `status`

Leave all upload fields empty to use the included sample files. Each run replaces the current raw tables; the saved quality-run history remains available in the dashboard.

## Run the Python parts directly (development)

The included `.venv` can run the loader and checks on your computer while PostgreSQL runs in Docker. Set the local database URL in PowerShell, then use:

```powershell
$env:DATABASE_URL = "postgresql://quality_app:local_dev_only@localhost:5432/quality_monitor"
.\.venv\Scripts\python.exe pipeline\load_data.py
.\.venv\Scripts\python.exe checks\run_checks.py
.\.venv\Scripts\python.exe -m streamlit run app\dashboard.py
```

The password in `compose.yaml` is only for local development. Change it before deploying beyond your computer.

The dashboard includes an issue-count chart across the 20 most recent quality runs to help track whether data quality is improving.

Use **Download visible issues as CSV** to export the selected run and active check filter for follow-up in a spreadsheet.

## Analyze other CSV datasets

Choose **Any CSV files** in the dashboard to upload one or more CSVs without using the store-specific schema. Generic checks flag blank cells, duplicate rows, whitespace, email casing, and date values that cannot be normalized safely. The app applies safe formatting fixes only to downloadable copies, records the fix audit and unresolved findings in PostgreSQL, and leaves uploaded originals unchanged. Dates with ambiguous month/day order are left for review.

The generic upload mode accepts `.csv`, `.json`, `.jsonl`, and `.ndjson` files. JSON supports a single object, an array of objects, or one object per line for JSON Lines.

Sample generic JSON input: `data/sample_events.json`. Upload it in **Any CSV or JSON files** mode to see safe whitespace/email/date formatting fixes and findings that need human review.

## Branding assets

The dashboard header uses `assets/logo.svg`. Three editable vector alternatives are in `assets/logo_options/`: `shield-check.svg`, `pipeline-nodes.svg`, and `quality-grid.svg`.
