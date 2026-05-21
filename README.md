# Week 2: Deployment and CI/CD

AIPI-561 Operationalizing AI | Jaideep Aher

---

## Deliverables

| # | Deliverable | Location | Status |
|---|---|---|---|
| 1 | Live API endpoint | http://34.172.193.143 | Live |
| 2 | GitHub repo with CI/CD | This repo | Done |
| 3 | Architecture diagram | [docs/architecture_diagram.svg](docs/architecture_diagram.svg) | Done |
| 4 | Design report (2 pages) | [docs/design_report.docx](docs/design_report.docx) | Done |
| 5 | GKE cluster deletion screenshot | To be added after submission | Pending |

---

## Live API

**Base URL:** http://34.172.193.143

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Returns `{"status":"ok"}` when the service is ready |
| `/api/heatmap` | GET | Demand heatmap across all NYC taxi zones |
| `/api/forecast` | GET | Demand forecast for a specific zone |
| `/api/recommendations` | GET | Top zones to pick up riders |
| `/docs` | GET | Interactive Swagger UI |

**Quick test:**
```bash
# Health check
curl http://34.172.193.143/health

# Heatmap
curl "http://34.172.193.143/api/heatmap?date=2024-01-15&hour=14&dow=1"

# Forecast (zone 68, 2pm Monday)
curl "http://34.172.193.143/api/forecast?zone_id=68&hour=14&dow=1&steps=4&date=2024-01-15"

# Recommendations (top 3 zones near zone 68)
curl "http://34.172.193.143/api/recommendations?zone_id=68&hour=14&dow=4&date=2024-01-15&n=3"
```

---

## Repo Structure

```
week2_1/
├── .github/
│   └── workflows/
│       ├── ci.yml          # Runs pytest + Docker smoke test on push/PR
│       └── cd.yml          # Builds, pushes image, deploys to GKE on main
├── week2/
│   ├── backend/            # FastAPI app (main.py, data.py, requirements.txt)
│   ├── metadata/           # Taxi zone maps and lookup tables
│   └── starter/
│       ├── Dockerfile      # Multi-stage build, installs libgomp1 for LightGBM
│       ├── README.md       # Details on Dockerfile, k8s manifests, CI/CD
│       └── k8s/
│           ├── configmap.yaml    # GCS bucket name config
│           ├── deployment.yaml   # 2-replica deployment with init container
│           └── service.yaml      # LoadBalancer service (port 80)
└── docs/
    ├── architecture_diagram.svg  # GitHub to Artifact Registry to GKE flow
    ├── design_report.docx        # 2-page operational design decisions
    └── images/                   # NYC taxi zone maps (5 boroughs)
```

---

## Infrastructure

| Resource | Value |
|---|---|
| GCP Project | `ops-ai-jaideep` |
| Cluster | `operationalizing-ai` in `us-central1-a` |
| Image Registry | `us-central1-docker.pkg.dev/ops-ai-jaideep/docker-repo/demand-api` |
| GCS Bucket | `ops-ai-jaideep-data` |
| Replicas | 2 pods (rolling update, maxSurge=1, maxUnavailable=1) |

## Docs

- [Architecture Diagram](docs/architecture_diagram.svg)
- [Design Report](docs/design_report.docx)
- [Taxi Zone Maps](docs/images/)
