# Lab 4: Monitoring & Production Deployment

## Overview

Implement comprehensive monitoring and observability for the movie rating prediction system using Prometheus for metrics collection and Grafana for visualization.

## Project Structure

```
ddm501-lab4-starter/
├── app/
│   ├── __init__.py
│   ├── main.py             # FastAPI application with metrics
│   ├── model.py            # ML model with instrumentation
│   ├── schemas.py          # Pydantic schemas
│   ├── config.py           # Configuration
│   ├── metrics.py          # Prometheus metrics (TODO)
│   └── middleware.py       # Metrics middleware (TODO)
├── prometheus/
│   ├── prometheus.yml      # Prometheus config (TODO)
│   └── alerts/
│       ├── api_alerts.yml  # API alerting rules (TODO)
│       └── ml_alerts.yml   # ML alerting rules (TODO)
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── prometheus.yml  # Data source config
│   │   └── dashboards/
│   │       └── dashboards.yml  # Dashboard provisioning
│   └── dashboards/
│       ├── system_dashboard.json   # System metrics (TODO)
│       └── ml_dashboard.json       # ML metrics (TODO)
├── scripts/
│   ├── train_model.py      # Model training
│   └── load_test.py        # Load testing script (TODO)
├── tests/
│   └── test_metrics.py     # Metrics tests
├── models/                 # Saved models
├── docker-compose.yml      # Full stack deployment (TODO)
├── Dockerfile
├── requirements.txt
└── README.md
```

## Quick Start

### 1. Clone and Setup

```bash
unzip ddm501-lab4-starter.zip
cd ddm501-lab4-starter

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt
```

### 2. Train Model (if not exists)

```bash
python scripts/train_model.py
```

### 3. Run API Locally

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 4. Start Full Monitoring Stack

```bash
docker-compose up -d
```

### 5. Access Services

| Service | URL | Credentials |
|---------|-----|-------------|
| API | http://localhost:8000 | - |
| API Docs | http://localhost:8000/docs | - |
| Metrics | http://localhost:8000/metrics | - |
| Prometheus | http://localhost:9090 | - |
| Grafana | http://localhost:3000 | admin/admin |

## Implementation Status — ✅ Complete

### Metrics Implementation
- [x] `app/metrics.py` - Define Prometheus metrics (10 metrics incl. bonus batch-size histogram)
- [x] `app/middleware.py` - Implement metrics middleware (request count + latency)
- [x] `app/model.py` - ML metrics instrumentation (count/latency/value/errors, model gauges)

### Prometheus Configuration
- [x] `prometheus/prometheus.yml` - Scrape targets (`movie-rating-api`, `prometheus`, `node`)
- [x] `prometheus/alerts/api_alerts.yml` - 5 API alerting rules
- [x] `prometheus/alerts/ml_alerts.yml` - 7 ML-specific alerts

### Grafana Dashboards
- [x] `grafana/dashboards/system_dashboard.json` - 5 panels (rate, p95 latency, error %, status pie, endpoints table)
- [x] `grafana/dashboards/ml_dashboard.json` - 8 panels (model status, avg prediction, rate, error %, latency, value distribution, errors)

### Infrastructure
- [x] `docker-compose.yml` - api + Prometheus + Grafana + node-exporter, provisioned datasource & dashboards
- [x] `scripts/load_test.py` - steady, variable-ramp, and spike load patterns

> **Setup note:** copy a trained model into `models/svd_model.pkl` before starting
> (`cp ../../../Lab1/ddm501-lab1-starter/models/svd_model.pkl models/`), or run
> `python scripts/train_model.py`.

## Metrics to Implement

### Application Metrics
| Metric | Type | Description |
|--------|------|-------------|
| `http_requests_total` | Counter | Total HTTP requests |
| `http_request_duration_seconds` | Histogram | Request latency |

### ML Metrics
| Metric | Type | Description |
|--------|------|-------------|
| `ml_predictions_total` | Counter | Total predictions |
| `ml_prediction_duration_seconds` | Histogram | Prediction latency |
| `ml_prediction_value` | Histogram | Prediction distribution |
| `ml_model_loaded` | Gauge | Model status |
| `ml_prediction_errors_total` | Counter | Prediction errors |

## Alert Rules (12 configured)

**API alerts** (`prometheus/alerts/api_alerts.yml`)

| Alert | Condition | Severity |
|-------|-----------|----------|
| HighErrorRate | 5xx rate / total > 10% for 2m | Critical |
| HighLatency | P95 request latency > 1s for 5m | Warning |
| ServiceDown | `up{job="movie-rating-api"} == 0` for 1m | Critical |
| HighRequestRate | > 1000 req/s for 5m | Warning |
| LowRequestRate | < 0.1 req/s for 10m | Warning |

**ML alerts** (`prometheus/alerts/ml_alerts.yml`)

| Alert | Condition | Severity |
|-------|-----------|----------|
| ModelNotLoaded | `ml_model_loaded == 0` for 1m | Critical |
| PredictionLatencyHigh | P95 prediction latency > 100ms for 5m | Warning |
| LowPredictionVolume | prediction rate < 0.1/s for 15m | Warning |
| PredictionDistributionAnomaly | median prediction shifts > 0.5 vs 24h ago | Warning |
| HighPredictionErrorRate | error rate / total > 5% for 5m | Critical |
| ModelStale | model not reloaded in > 7 days | Info |
| ExtremePredictionsHigh | > 30% of predictions at 1 or 5 stars | Warning |

## Dashboards Guide

Two dashboards are auto-provisioned into Grafana (`http://localhost:3000`, `admin/admin`):

- **System Metrics Dashboard** (`uid: system-metrics`) — request rate by method/endpoint, P95/P50 latency, error-rate stat (green→red thresholds), status-code pie chart, per-endpoint table.
- **ML Metrics Dashboard** (`uid: ml-metrics`) — model-status stat (Loaded/Not Loaded), median-prediction gauge (1–5), prediction rate, error-rate %, P95/P50 prediction latency, prediction-value distribution (stacked bars over histogram buckets), errors by type.

Both refresh every 10s and default to the last 15 minutes. After starting the stack and running the load test, panels populate within ~30s. Save screenshots to `docs/screenshots/` for submission.

## Useful PromQL Queries

```promql
# Request rate
rate(http_requests_total[5m])

# Error rate percentage
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100

# P95 latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Prediction rate
rate(ml_predictions_total[5m])

# Average prediction value
histogram_quantile(0.5, rate(ml_prediction_value_bucket[5m]))
```

## Grading Rubric

| Criteria | Weight |
|----------|--------|
| Application Metrics | 25% |
| Monitoring Stack | 25% |
| Dashboards & Alerts | 30% |
| Documentation | 20% |

## Verification Results (actual run)

Full stack brought up with `docker compose up -d --build` (api + Prometheus + Grafana + node-exporter):

- **API** `/health` → healthy, model loaded; `/metrics` exposes all counters/histograms/gauges.
- **Prometheus targets** all `up`: `movie-rating-api`, `node`, `prometheus`.
- **Alert rules**: 12 loaded (5 API + 7 ML); none firing on the healthy system.
- **Load test** (`--duration 45 --workers 12`): **4140 requests, 100% success, 92 req/s, p95 27ms, p99 51ms** — see `docs/load_test_report.txt`.
- **Dashboards populated** under load (`docs/screenshots/`):
  - `grafana_system-metrics.png` — request rate, p95/p50 latency, error rate 0%, status pie, endpoint table.
  - `grafana_ml-metrics.png` — model Loaded, median prediction 3.36, ~31 preds/s, latency p95 ~900µs, value distribution, 0% errors.
  - `prometheus_targets.png` — all targets healthy.

## Submission

1. ~~Complete all TODO items~~ ✅ done
2. Screenshots of Grafana dashboards with data → `docs/screenshots/`
3. Load test metrics → `docs/load_test_report.txt`
4. Push to GitHub
5. Submit repository link
