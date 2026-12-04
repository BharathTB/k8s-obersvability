# Flask Task API

A lightweight Flask-based REST API for managing tasks.

---

## Navigation

- [Overview](#overview)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Setup](#setup)
- [Technologies](#technologies)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

This project provides a simple task management API built with Flask.
It allows creating, retrieving, updating, and deleting tasks using JSON-based HTTP requests.
Storage is in-memory for simplificity, making it ideal for prototyping.

---

## Project Structure

```
flask_task_api/
│
├── main.py           # Entry point, initializes Flask app (includes GUI + API)
├── routes.py         # API routes (endpoints)
├── models.py         # Task model (structure and validation)
├── storage.py        # In-memory storage logic
├── utils.py          # Helper functions (e.g., input validation)
├── tests.py          # Unit tests for API
│
├── templates/        # Jinja2 templates for GUI
│   ├── base.html     # Shared layout
│   ├── index.html    # Task list
│   ├── add.html      # Add task form
│   └── edit.html     # Edit task form
│
├── static/           # Static assets
│   └── style.css     # Basic styling
│
├── requirements.txt  # Dependencies (Flask, etc.)
├── README.md         # Project documentation
└── .gitignore        # Ignore venv, etc.
```

---

## API Endpoints

- `GET /ping` → Health check
- `GET /tasks` → Get all tasks
- `GET /tasks/<id>` → Get a task by ID
- `POST /tasks` → Create a task
- `PUT /tasks/<id>` → Update a task
- `DELETE /tasks/<id>` → Delete a task

---

## Setup
```bash
# Clone the repository
git clone https://github.com/sendersk/flask-task-api.git
cd flask-task-api

# Create virtual environment
python -m venv venv
source venv/bin/activate # Linux/Mac
venv\Scripts\activate # Windows

# Install dependencies
pip install -r requirements.txt

# Run the app
python main.py

```

## Technologies

- Python
- Flask
- REST API
- JSON

---

## Future Improvements

- Save tasks to JSON file or database
- Add authentication

---

## Author
Created by **Przemysław Senderski**

## Troubleshooting Log

### 1. Metric label collision (`endpoint` → `exported_endpoint`)

**Symptom:** Request-rate graph by endpoint showed a single line labeled
`endpoint="http"` instead of one line per route. Latency query for
`/slow` returned no data.

**Investigation:**
- The app only emits route paths (`/tasks`, `/slow`), never `"http"`.
- `http` is the Service/ServiceMonitor port name, and it also appeared on
  the `up{job="task-api"}` target labels.
- Queried `sum by (exported_endpoint) (http_requests_total)`; the original
  route values were there.

**Root cause:** Prometheus attaches target labels (`job`, `instance`,
`namespace`, `pod`, `service`, `container`, `endpoint`) to every scraped
series. The app's own `endpoint` label clashed with the ServiceMonitor's
`endpoint` target label, so Prometheus kept its value and renamed the
app's to `exported_endpoint`.

**Fix:** Renamed the app label from `endpoint` to `path` in `metrics.py`,
rebuilt the image as `v2`, and rolled it out.

**Lesson:** Never name application labels after Prometheus target labels.

---

### 2. No application traffic in metrics

**Symptom:** Only `/ping` requests appeared in Prometheus; `/tasks` and
`/slow` were missing.

**Investigation:**
- `up{job="task-api"} == 1` showed scraping was healthy.
- `/ping` traffic came from Kubernetes probes, so the app itself was fine.
- The load generator pod was no longer running.

**Root cause:** `loadgen` was a bare Pod with `restartPolicy: Never`.
After the cluster restarted, nothing recreated it.

**Fix:** Deleted and re-applied the pod.

**Lesson:** Bare Pods aren't self-healing; use a Deployment for anything
that must keep running. When data is missing, check in order: is
Prometheus scraping (`up`)? Is the app exposing the metric? Is anything
generating traffic?

---

### 3. Helm install failures on local kind cluster

**Symptom:** `helm install` hung, then failed with `http2: client
connection lost` / `EOF`. A retry failed with `cannot reuse a name that
is still in use`.

**Root cause:** Docker Desktop (WSL2) was capped at ~3.6 GB RAM, so the
API server became unresponsive under the full monitoring stack. The
interrupted install left a stuck Helm release.

**Fix:**
- Raised the WSL2 memory limit to 6 GB via `.wslconfig`.
- Removed the stuck release (`helm uninstall`) and namespace.
- Installed with a lighter `monitoring-values.yaml` (admission webhooks
  and node-exporter disabled, for the lab only).

**Lesson:** Size local clusters for the workload, keep chart overrides in
a version-controlled values file, and don't interrupt `helm install`.
Use `helm list -a` to find stuck releases.