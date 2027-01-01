# monitoring

Prometheus + Grafana via [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack).

## Access

- Grafana: `https://grafana.rafaelbroseghini.com`
- Chart: `kube-prometheus-stack` (pinned in [`../../apps/monitoring.yaml`](../../apps/monitoring.yaml) via ArgoCD multi-source Helm)

## Notable settings

- **Alertmanager disabled** (`alertmanager.enabled: false` in `values.yaml`)
- **Grafana admin secret via ESO** — `ClusterExternalSecret/grafana-admin-credentials` (in [`../external-secrets/cluster-external-secrets.yaml`](../external-secrets/cluster-external-secrets.yaml)) syncs `grafana-admin-credentials` (`admin-user`, `admin-password`) every `360h` (15d) from `ClusterSecretStore/homelab-secrets` into both `monitoring` and `homepage`, and `values.yaml` sets `grafana.admin.existingSecret` so the Helm chart stops regenerating random passwords on every render.

## ArgoCD + CRDs

`monitoring.yaml` uses ArgoCD multi-source (native Helm chart + Git `values.yaml` + local Kustomize `monitors/` and `ingress.yaml`) with `ServerSideApply=true`, avoiding `kustomize --enable-helm` untar collisions and CRD annotation size limits.

## ServiceMonitors

`monitors/argocd.yaml` scrapes ArgoCD component metrics from the `argocd` namespace. All monitors carry `release: monitoring` so the Prometheus operator picks them up.

To monitor a new workload, add a ServiceMonitor under `monitors/` and include it in `monitors/kustomization.yaml`.

## Upgrading

1. Bump `targetRevision` in [`../../apps/monitoring.yaml`](../../apps/monitoring.yaml) (Renovate opens PRs for this; kept manual merge)
2. Review [chart changelog](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) — CRD and values changes are frequent
3. Merge and let ArgoCD sync via `ServerSideApply=true`

## Local build

```bash
kustomize build k8s/config/monitoring
```
