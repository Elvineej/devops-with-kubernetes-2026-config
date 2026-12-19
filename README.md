# DevOps with Kubernetes 2026 — configuration

This repository holds the Kubernetes configuration for the [course application source](https://github.com/Elvineej/devops-with-kubernetes-2026). Argo CD watches this repository.

- `gke/project/overlays/project`: original main environment.
- `gke/project/overlays/staging`: follows each main-branch application build. The broadcaster logs events and no database backup runs.
- `gke/project/overlays/production`: updates only when a release tag is pushed. It forwards broadcaster events and runs the daily database backup.

PostgreSQL and production broadcaster Secrets are created directly in their respective namespaces and are not committed here.
