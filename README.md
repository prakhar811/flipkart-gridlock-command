# GridLock Command — Parking Enforcement Intelligence Engine

> **Flipkart Gridlock Hackathon 2.0 — Round 2 — Theme 1: Parking-Induced Congestion**

A data-driven patrol-deployment prioritisation system for Bengaluru Traffic Police (BTP). The system connects FTVR parking-violation records with OpenStreetMap road geometry to rank enforcement locations by congestion impact per officer-hour, generates daily master plans, and closes the loop through officer feedback and infrastructure escalation.

---

## Table of Contents

- [Overview](#overview)
- [Key Capabilities](#key-capabilities)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [API Overview](#api-overview)
- [Running Tests and Validation](#running-tests-and-validation)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Technology Stack](#technology-stack)
- [Acknowledgements](#acknowledgements)

---

## Overview

Bengaluru Traffic Police operates two largely independent data streams:

- **ASTraM** — zone-level congestion monitoring every 15 minutes.
- **FTVR** — ~295,000 parking-violation records with GPS coordinates, vehicle types, timestamps, and police-station tags.

Neither system links a violation cluster to the road capacity it blocks. GridLock Command builds that link by:

1. Geospatially clustering violation records.
2. Snapping clusters to OSM road segments and estimating lane-capacity loss (LCLE).
3. Ranking clusters by **Enforcement ROI** — congestion relief per officer-hour.
4. Predicting peak enforcement windows per cluster.
5. Classifying hotspots as **Responsive** (tow/warn) or **Structural** (bollards/signage/escalation).
6. Generating daily master plans, dispatching them to officers and tow trucks, and feeding field feedback back into the next day's scoring.

---

## Key Capabilities

| Capability | Description |
|---|---|
| **Enforcement ROI Ranking** | Ranks hotspots by `(LCLE × road-traffic weight × persistence × BCI) / officer-hours`, not raw violation count. |
| **Lane Capacity Loss Estimator (LCLE)** | Estimates the percentage of road capacity blocked by parked vehicles using vehicle footprint, road width, and junction-proximity factors. |
| **Peak Window Prediction** | Identifies the optimal 2-hour patrol window per cluster by day of week. |
| **Structural vs. Responsive Classification** | Flags chronic recurrence as `STRUCTURAL` (infrastructure escalation) and short-term drops as `RESPONSIVE` (tow/warning). |
| **Betweenness-Centrality Impact (BCI)** | Weighs hotspots by how critical their snapped road segment is to the city network. |
| **Daily Master Plan Generation** | Builds station-scoped assignments for officers and tow trucks with time windows and plain-English explanations. |
| **Feedback Loop** | Officer and citizen feedback persist in SQLite and influence the next pipeline run. |
| **VRP Route Optimisation** | Generates ordered patrol routes per station using OR-Tools. |
| **React Frontend** | Priority board, hotspot detail, patrol calendar, city map, and infrastructure escalation views. |

---

## System Architecture

```
┌─────────────────┐     ┌─────────────────┐
│  FTVR Dataset   │     │  OpenStreetMap  │
│  (CSV/Parquet)  │     │  (one-time)     │
└────────┬────────┘     └────────┬────────┘
         │                       │
         ▼                       ▼
┌─────────────────────────────────────────┐
│           Data Pipeline                 │
│  clean → cluster → jurisdiction → OSM   │
│  enrich → LCLE → BCI → ROI ranker       │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│      Agent Layer (Daily 4 AM loop)      │
│  master plan → approval → dispatch →    │
│  feedback → next-day scoring            │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│       FastAPI Backend + React UI        │
└─────────────────────────────────────────┘
```

---

## Project Structure

```
flipkart_hackathon/
├── agents/                 # Agent orchestration layer
│   ├── approval_queue.py
│   ├── demo_flow.py
│   ├── dispatcher.py
│   ├── feedback_ingestor.py
│   ├── kannada_translator.py
│   ├── llm_explainer.py
│   ├── mailer.py
│   ├── pipeline_runner.py
│   ├── plan_generator.py
│   └── scheduler.py
├── app/
│   ├── api/                # FastAPI backend
│   │   ├── main.py
│   │   ├── readers.py
│   │   ├── actions.py
│   │   └── schemas.py
│   └── officer/            # Feedback backend
├── cache/                  # Cached OSM graph and API responses
├── data/
│   ├── raw/                # Original violation dataset
│   ├── processed/          # Pipeline intermediates
│   └── outputs/            # Final scored hotspots, plans, reports
├── demo/                   # Synthetic two-week demo generators
├── docs/                   # Architecture, workflow, and UI specs
├── frontend/               # React + Vite + TypeScript UI
├── pipeline/               # ETL and scoring modules
│   ├── 01_clean.py
│   ├── 02_cluster.py
│   ├── 03_jurisdiction.py
│   ├── 03a_peak_windows.py
│   ├── 03b_classify_hotspots.py
│   ├── 03c_merge_prakhar_features.py
│   ├── 04_enrich_osm.py
│   ├── 04b_build_road_graph.py
│   ├── 05_score.py
│   ├── m1_roi_ranker.py
│   └── m7_bci.py
├── references/             # OSM graph and schema references
├── reports/                # Generated validation and demo reports
├── scripts/                # Setup and endpoint verification scripts
└── tests/                  # Smoke, agent, backend, and validation tests
```

---

## Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| Python | 3.10+ |
| Node.js | 18+ |
| npm | 9+ |

### 1. Clone the repository

```bash
git clone <repo-url>
cd flipkart_hackathon
```

### 2. Set up the Python environment

**macOS / Linux**

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

> `pyarrow` is required for Parquet support. If it is missing, install it with `pip install pyarrow`. The backend falls back to CSV copies automatically when Parquet is unavailable.

### 3. Verify local data setup

```bash
python scripts/check_local_setup.py
```

Expected output ends with: `PASS — All checks passed`.

If outputs are missing or `total_hotspots = 0`, regenerate them:

```bash
python agents/demo_flow.py --auto-approve --auto-dispatch --dry-run
```

### 4. Start the API server

```bash
python -m uvicorn app.api.main:app --reload --port 8000
```

The API is ready when you see `Application startup complete`.

### 5. Start the frontend

In a new terminal:

```bash
cd frontend
npm install
cp .env.example .env.local   # first-time only
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Usage

### Run the full data pipeline

```bash
python agents/pipeline_runner.py
```

This produces `data/outputs/scored_hotspots.parquet`, the primary input for the API and frontend.

### Generate and dispatch a daily master plan

```bash
python agents/plan_generator.py
python agents/approval_queue.py --approve
python agents/dispatcher.py --dry-run
```

Dry-run dispatch writes `.eml` files to `data/outputs/eml/` instead of sending real email.

### Run the two-week synthetic demo

```bash
python demo/run_two_week_demo.py
```

This simulates the full feedback loop across two weeks and writes a comparison report to `reports/WEEK_1_VS_WEEK_2_DEMO_REPORT.md`.

### Verify API endpoints

```bash
python scripts/check_api_endpoints.py
```

To target a different host:

```bash
API_BASE_URL=http://localhost:8000 python scripts/check_api_endpoints.py
```

---

## API Overview

The FastAPI backend exposes the following endpoints under `http://localhost:8000`:

| Endpoint | Method | Description |
|---|---|---|
| `/api/health` | GET | Service health and key file presence |
| `/api/summary` | GET | Aggregate dashboard summary |
| `/api/hotspots` | GET | Ranked hotspot list; supports `station`, `classification`, `sort_by`, `limit` |
| `/api/hotspots/summary` | GET | Aggregate hotspot statistics |
| `/api/hotspots/{cluster_id}` | GET | Single hotspot detail |
| `/api/routes` | GET | All station patrol routes |
| `/api/routes/station/{station}` | GET | Route for a single station |
| `/api/master-plan/daily` | GET | Generated daily plan |
| `/api/master-plan/pending` | GET | Plan awaiting approval |
| `/api/master-plan/approved` | GET | Approved plan |
| `/api/master-plan/approve` | POST | Approve the pending plan |
| `/api/dispatch/approved-plan` | POST | Dispatch approved plan (dry-run) |
| `/api/notifications` | GET | Recent system notifications |
| `/api/agent/state` | GET | Agent scheduler state |
| `/api/feedback/{cluster_id}` | GET | Feedback events for a cluster |
| `/api/feedback/officer` | POST | Submit officer feedback |
| `/api/feedback/citizen` | POST | Submit citizen feedback |
| `/api/infra/escalation-candidates` | GET | Structural hotspot candidates |
| `/api/infra/pdfs` | GET | Generated escalation PDFs |
| `/api/infra/pdfs/{pdf_name}` | GET | Download a specific escalation PDF |

Interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

---

## Running Tests and Validation

| Script / Test | Purpose |
|---|---|
| `python scripts/check_local_setup.py` | Verify data files and pipeline outputs |
| `python scripts/check_api_endpoints.py` | Verify running API endpoints |
| `python tests/test_pipeline_smoke.py` | Smoke test the pipeline |
| `python tests/test_agents.py` | Test agent orchestration components |
| `python tests/test_feedback_backend.py` | Test feedback ingestion and summary |
| `python tests/test_infra_intel_backend.py` | Test infrastructure escalation backend |
| `python tests/validate_bci.py` | Validate betweenness-centrality scoring |
| `python tests/validate_feedback_loop.py` | Validate feedback-driven reclassification |
| `python tests/validate_lcle.py` | Validate lane-capacity-loss estimates |

Run all tests from the project root:

```bash
python -m pytest tests/
```

---

## Configuration

### Backend environment variables

| Variable | Purpose |
|---|---|
| `FRONTEND_ORIGIN` | Additional CORS origin for deployed frontend |
| `GROQ_API_KEY` | Enables LLM-generated explanations and Kannada translations; falls back to templates if unset |

### Email (disabled by default)

Real SMTP sending is disabled by default (`dry_run=True`). To enable it, set:

```bash
export SMTP_HOST="smtp.gmail.com"
export SMTP_PORT="587"
export SMTP_USER="your-email@gmail.com"
export SMTP_PASS="your-app-password"
export FROM_EMAIL="btp-parking-agent@example.com"
export HEAD_OFFICER_EMAIL="head.officer@btp.gov.in"
```

### Frontend environment variables

Copy `frontend/.env.example` to `frontend/.env.local`:

```bash
cp frontend/.env.example frontend/.env.local
```

| Variable | Default | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Backend API base URL |
| `VITE_USE_MOCK_DATA` | `false` | Use mock data instead of live API |
| `VITE_DEMO_VIDEO_URL` | YouTube link | Demo video shown in UI |

---

## Documentation

Additional documentation is available in `docs/`:

- `END_TO_END_WORKFLOW.md` — Complete backend agent flow from 4 AM trigger through feedback loop.
- `PRODUCT_VISION_AND_AGENTIC_LAYER_PLAN.md` — Product vision and agentic-layer design.
- `BACKEND_HANDOVER_AND_UI_SPEC.md` — Backend handover and UI specification.
- `DEMO_SYNTHETIC_AGENT_WORKFLOW.md` — Synthetic demo workflow details.
- `UI_DEMO_REQUIREMENTS.md` — UI demo requirements.

Validation and demo reports are in `reports/`.

---

## Technology Stack

| Layer | Tools |
|---|---|
| Language | Python 3.10+, TypeScript |
| Backend | FastAPI, Uvicorn |
| Data processing | pandas, NumPy, PyArrow |
| Geospatial | osmnx, geopandas, shapely, h3 |
| Clustering / ML | scikit-learn, scipy |
| Optimisation | OR-Tools |
| Visualisation | folium, plotly, matplotlib, seaborn |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS, Recharts, MapLibre GL |
| Scheduling | APScheduler |
| LLM | Groq (LLaMA) |
| PDF / Reports | reportlab |
| Storage | Parquet, SQLite, JSON |

---

## Acknowledgements

Built for **Flipkart Gridlock Hackathon 2.0 — Round 2 — Theme 1: Poor Visibility on Parking-Induced Congestion**.

Data courtesy of Bengaluru Traffic Police (BTP) anonymised FTVR dataset and OpenStreetMap contributors.
