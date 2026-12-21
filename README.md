# Docker & Kubernetes Practical Labs

Minimal, production-style templates for learning containerization without fighting bloated configs.

## What is inside

- `Dockerfile` — Multi-stage Python image using a non-root user and slim runtime layer.
- `docker-compose.yml` — Local app + Redis setup with a healthcheck.
- `k8s-deployment.yaml` — Kubernetes `Deployment` and `ClusterIP` `Service` with resource limits and liveness/readiness probes.

## Quick try (local Docker)

```bash
docker build -t tutocore-demo:local .
docker compose up --build
```

## Companion Guides

- [Docker Containerization Mastery](https://www.tutocore.in/tutorials/docker-containerization-mastery?utm_source=github&utm_medium=referral&utm_campaign=learning_resources)
- [Kubernetes Cloud-Native Orchestration](https://www.tutocore.in/tutorials/kubernetes-cloud-native-orchestration?utm_source=github&utm_medium=referral&utm_campaign=learning_resources)
