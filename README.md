# Kubernetes Helm Chart (`mini-app`)

Production-ready **Helm Chart** for a fullstack microservices application (Frontend + Backend) with multi-environment configurations and GitOps (**ArgoCD**) support.

## Features

- **Multi-Environment Values**: `values.yaml` (dev), `values-stage.yaml` (stage), `values-prod.yaml` (prod).
- **Autoscaling & Availability**: `HorizontalPodAutoscaler` (`templates/hpa.yaml`) and `PodDisruptionBudget` (`templates/pdb.yaml`).
- **Security**: `NetworkPolicy` (`templates/networkpolicy.yaml`) isolating backend traffic and `ExternalSecret` (`templates/external-secret.yaml`) for AWS Secrets Manager integration.
- **Observability**: `ServiceMonitor` (`templates/servicemonitor.yaml`) for Prometheus Operator scraping.
- **Testing & GitOps**: Built-in Helm connection test (`templates/tests/test-connection.yaml`), `NOTES.txt`, and ArgoCD `Application` manifest (`argocd-app.yaml`).

## Quick Start

### Lint Chart
```bash
helm lint ./mini-app
helm lint ./mini-app -f ./mini-app/values-prod.yaml
```

### Install / Upgrade
```bash
helm upgrade --install mini-app-dev ./mini-app -f ./mini-app/values.yaml -n default
```

### Run Helm Tests
```bash
helm test mini-app-dev -n default
```
