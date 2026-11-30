# CCL_Project

A lightweight website availability monitoring system consisting of a polling monitor agent and a Flask-based web dashboard backed by SQLite.

## Project Structure

```text
CCL_Project/
├── dashboard/
│   ├── app.py          # Flask web server, REST API, SQLite storage, and live UI
│   └── monitor.db      # SQLite database storing check history
└── monitor/
    ├── monitor.py      # Polling script that checks target URLs and reports results
    ├── sites.txt       # List of URLs to monitor (one per line, # for comments)
    └── monitor.log     # Local log of check results
```

## Features

- **Periodic Health Checks**: Polls configured URLs every 60 seconds (`INTERVAL`) with a 10-second timeout (`TIMEOUT`).
- **Live Dashboard**: Auto-refreshing web UI (`GET /`) with light/dark theme support.
- **Uptime & SLA Tracking**: Computes uptime percentage against a 99.9% SLA target, response time metrics (last, average, min, max), and recent outage records.
- **CSV Export**: Download all recorded check history via `GET /export.csv`.
- **Authenticated Reporting**: Protects `POST /api/report` with an `X-API-Key` header.

## Setup & Usage

### 1. Start the Dashboard

Install Flask and run the dashboard server:

```bash
pip install flask
cd dashboard
# Optional: set a shared secret (defaults to "change-me-secret")
export API_KEY="your-secret-key"
python app.py
```

The dashboard listens on `http://0.0.0.0:5000`.

### 2. Configure & Run the Monitor

Add the URLs you want to monitor to `monitor/sites.txt` (one URL per line). Then install `requests` and start the monitor:

```bash
pip install requests
cd monitor
export SERVER_URL="http://localhost:5000/api/report"
export API_KEY="your-secret-key"
python monitor.py
```

On Windows PowerShell, set environment variables with `$env:SERVER_URL="..."` and `$env:API_KEY="..."`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Interactive availability dashboard |
| `POST` | `/api/report` | Ingest a check result (requires `X-API-Key` header) |
| `GET` | `/api/stats` | JSON summary of uptime, latency, and downtime records |
| `GET` | `/export.csv` | Export all recorded checks as a CSV file |
