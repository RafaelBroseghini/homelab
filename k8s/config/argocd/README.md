# argocd

ArgoCD deployment via Kustomize, pulling upstream `manifests/base` at a pinned git tag with local patches.

## Access

- URL: `https://argocd.rafaelbroseghini.com` (root path on dedicated host)
- `argocd-cm` `url` must match the public URL for redirects and links
- `server.insecure: "true"` — TLS terminates at Traefik, not the ArgoCD server pod
- Traefik priorities in `base/ingress/traefik.yaml` must stay above the dashboard `PathPrefix(/api)` rule: HTTP `100`, gRPC `110` (gRPC stays higher). Helm’s default Traefik dashboard IngressRoute often matches ``PathPrefix(`/dashboard`) || PathPrefix(`/api`)`` with no Host, so its effective priority is the rule length (~48). Lower priorities let that rule steal `/api/v1/...`: the shell loads and the UI hangs. The gRPC match is ``HeaderRegexp(`Content-Type`, `^application/grpc`)`` so grpc-web variants still hit the h2c service.
- The Traefik dashboard itself is still not GitOps’d. Proper fix later: scope that route with ``Host(`…`) && (PathPrefix(`/dashboard`) || PathPrefix(`/api`))`` instead of a bare path match.

## Notable customizations

| File | What it does |
|------|--------------|
| `base/kustomization.yaml` | Pulls `https://github.com/argoproj/argo-cd//manifests/base?ref=v3.6.7` (tracked by Renovate); deletes `dex` and `notifications` resources |
| `base/argocd-cm-patch.yaml` | Enables `--enable-helm` for Kustomize builds; sets `url`, `accounts.operator`, `accounts.homepage` |
| `base/argocd-cmd-params-cm-patch.yaml` | Insecure server mode (TLS at Traefik) and ApplicationSet/repo-server tuning |
| `base/argocd-rbac-cm-patch.yaml` | Grants read-only `applications, get` to `homepage` via `role:homepage` |
| `base/resources-patch.yaml` | Right-sized CPU/memory requests and memory limits (no CPU limits) |
| `base/ingress/traefik.yaml` | Host-based Traefik v3 routes (HTTP priority 100, gRPC/h2c priority 110) |

## Homepage integration

`argocd-cm` defines `accounts.homepage` with `apiKey` login. Create the corresponding API token in the ArgoCD UI and store it in the `argocd-user` secret in the `homepage` namespace (see homepage README). RBAC for that account is configured in `argocd-rbac-cm`.

## Upgrading

Renovate tracks `?ref=vX.Y.Z` in `base/kustomization.yaml` and opens manual-merge PRs (subject to `3d` patch / `7d` minor / `14d` major `minimumReleaseAge`). To upgrade manually, bump `?ref=vX.Y.Z` in `base/kustomization.yaml` and verify locally:

## Local build

```bash
kustomize build k8s/config/argocd/base
```
