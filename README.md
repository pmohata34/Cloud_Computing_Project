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

---

## Setup & Usage

This project is split between the **Cloud machine (AWS EC2)** running the Dashboard server and your **Host machine (VirtualBox VM / VS Code)** running the Monitor agent.

### 1. Run on AWS EC2 (Cloud Machine — Dashboard Server)

On your AWS EC2 instance:

1. In the AWS Console, update your EC2 instance's **Security Group** inbound rules to allow **Custom TCP** on port `5000` (source `0.0.0.0/0` or your host IP).
2. SSH into your EC2 instance, install Flask, and start the dashboard server:

   ```bash
   pip install flask
   cd dashboard
   # Optional: set a shared secret (defaults to "change-me-secret")
   export API_KEY="your-secret-key"
   python app.py
   ```

The dashboard listens on `http://0.0.0.0:5000` and is accessible at `http://<YOUR_EC2_PUBLIC_IP>:5000`.

### 2. Run in VirtualBox / VS Code (Host Machine — Monitor Agent)

On your VirtualBox VM or local host in VS Code:

1. Open the `CCL_Project` folder in VS Code and open the integrated terminal (`Ctrl+`` `).
2. Add the URLs you want to monitor in `monitor/sites.txt` (one URL per line).
3. Install `requests`, point `SERVER_URL` to your AWS EC2 public IP, and run the monitor:

   **Bash (VirtualBox VM / Linux / macOS):**
   ```bash
   pip install requests
   cd monitor
   export SERVER_URL="http://<YOUR_EC2_PUBLIC_IP>:5000/api/report"
   export API_KEY="your-secret-key"
   python monitor.py
   ```

   **PowerShell (Windows):**
   ```powershell
   pip install requests
   cd monitor
   $env:SERVER_URL = "http://<YOUR_EC2_PUBLIC_IP>:5000/api/report"
   $env:API_KEY = "your-secret-key"
   python monitor.py
   ```

4. Open `http://<YOUR_EC2_PUBLIC_IP>:5000` in your browser to view the live dashboard.

---

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Interactive availability dashboard |
| `POST` | `/api/report` | Ingest a check result (requires `X-API-Key` header) |
| `GET` | `/api/stats` | JSON summary of uptime, latency, and downtime records |
| `GET` | `/export.csv` | Export all recorded checks as a CSV file |
