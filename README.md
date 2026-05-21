# Week 2 — Deployment & CI/CD

AIPI-561 Operationalizing AI — Jaideep Aher

## Live API

**Base URL:** http://34.172.193.143

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Health check |
| `/api/heatmap` | GET | Demand heatmap across all zones |
| `/api/forecast` | GET | Demand forecast for a specific zone |
| `/api/recommendations` | GET | Zone-level pickup recommendations |
| `/docs` | GET | Interactive Swagger UI |

**Example:**
```bash
curl http://34.172.193.143/health
# {"status":"ok"}

curl "http://34.172.193.143/api/heatmap?date=2024-01-15&hour=14&dow=1"
# Returns demand predictions across all NYC taxi zones
```

## Structure
- `week2/starter/` — Dockerfile, Kubernetes manifests, CI/CD workflows
- `.github/workflows/` — GitHub Actions CI and CD pipelines
- `docs/design_report.docx` — Operational design decisions (2-page report)
- `docs/architecture_diagram.svg` — System architecture diagram
- `docs/images/` — NYC taxi zone maps

## GCP Project
- **Project ID:** `ops-ai-jaideep`
- **Cluster:** `operationalizing-ai` (us-central1-a)
- **Image Registry:** `us-central1-docker.pkg.dev/ops-ai-jaideep/docker-repo/demand-api`
- **Replicas:** 2 pods (rolling update strategy)
