# Starter: Dockerfile, Kubernetes, and CI/CD

This directory contains the deployment configuration for the NYC taxi demand forecasting API.

---

## Contents

```
starter/
├── Dockerfile          # Builds the API container image
└── k8s/
    ├── configmap.yaml  # Environment config (GCS bucket name)
    ├── deployment.yaml # Kubernetes deployment (2 replicas, rolling update)
    └── service.yaml    # LoadBalancer service (external IP on port 80)
```

The GitHub Actions workflows that drive CI/CD live at:

```
.github/workflows/
├── ci.yml   # Runs on every push and PR: pytest + Docker build smoke test
└── cd.yml   # Runs on push to main: build, push to Artifact Registry, deploy to GKE
```

---

## Dockerfile

Multi-stage build based on `python:3.11-slim`. Key details:

- Installs `libgomp1` (required by LightGBM on Linux)
- Copies `week2/backend/` as the application source
- Exposes port 8000, runs `uvicorn main:app`

Build and test locally:

```bash
# From repo root
docker build -f week2/starter/Dockerfile -t demand-api:local .
docker run --rm -p 8000:8000 demand-api:local
curl http://localhost:8000/health
```

---

## Kubernetes Manifests

### configmap.yaml

Stores the GCS bucket name as an environment variable injected into pods:

```yaml
GCS_BUCKET: "ops-ai-jaideep-data"
```

### deployment.yaml

- 2 replicas with `RollingUpdate` strategy (maxSurge=1, maxUnavailable=1)
- Init container downloads model and data files from GCS at pod startup using the `gcs-sa-key` secret
- Main container mounts downloaded files and starts the FastAPI server
- Readiness and liveness probes on `/health`

Required secrets (must exist in cluster before applying):

```bash
# Docker registry secret for pulling images from Artifact Registry
kubectl create secret docker-registry artifact-registry-secret \
  --docker-server=us-central1-docker.pkg.dev \
  --docker-username=_json_key \
  --docker-password="$(cat key.json)"

# GCS service account key for init container
kubectl create secret generic gcs-sa-key --from-file=key.json=key.json
```

### service.yaml

Exposes the deployment as a `LoadBalancer` on port 80, forwarding to container port 8000.

Check the assigned external IP:

```bash
kubectl get svc demand-api
```

Current external IP: `34.172.193.143`

---

## CI/CD Workflows

### ci.yml (Continuous Integration)

Triggers on push or PR to `main` and `develop`. Steps:

1. Checkout code
2. Install Python dependencies
3. Run `pytest` (skips gracefully if no tests exist)
4. Docker build smoke test (build only, no push)

### cd.yml (Continuous Deployment)

Triggers on push to `main` only. Steps:

1. Authenticate to GCP using the `GCP_SA_KEY` GitHub Actions secret
2. Build and push Docker image to Artifact Registry with `latest` and commit SHA tags
3. Configure `kubectl` to talk to the GKE cluster
4. Run `kubectl set image` to update the deployment
5. Wait for rollout to complete

Required GitHub Actions secret:

- `GCP_SA_KEY`: Full JSON contents of the GCP service account key

---

## Apply Manifests Manually

```bash
kubectl apply -f week2/starter/k8s/configmap.yaml
kubectl apply -f week2/starter/k8s/deployment.yaml
kubectl apply -f week2/starter/k8s/service.yaml

# Check status
kubectl get pods
kubectl get svc demand-api
```
