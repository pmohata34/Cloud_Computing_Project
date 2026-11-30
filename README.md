# Cloud-Based Automated Website Availability Monitoring System

A Python-based system that monitors website availability, tracks response time, detects downtime, and displays results through a cloud-hosted dashboard.

## Technologies Used
- Python
- Ubuntu Linux
- VirtualBox
- Flask
- AWS EC2
- SQLite
- HTML, CSS, JavaScript

## Features
- Automated website monitoring
- Website UP/DOWN detection
- HTTP status code tracking
- Response time measurement
- Uptime and SLA statistics
- Downtime records
- CSV report export

## Architecture

```text
Ubuntu VM
    |
Python Monitoring Agent
    |
   HTTP API
    |
  AWS EC2
    |
  Flask Backend
    |
SQLite Database
    |
Web Dashboard
```

## Setup

```bash
git clone https://github.com/Swarnendu-Ghosh/CCL_Project.git
cd CCL_Project/monitor
python3 -m venv venv
source venv/bin/activate
pip install requests
```

Configure the website URLs in `sites.txt`, then run:

```bash
python3 monitor.py
```

## Dashboard

http://13.211.215.254:5000/