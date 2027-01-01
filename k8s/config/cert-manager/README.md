# cert-manager

Issues a wildcard TLS certificate and distributes it to ingress namespaces via [reflector](../reflector/README.md).

## What is deployed

- **Helm chart**: `cert-manager` v1.22.0 from `charts.jetstack.io`
- **CRDs**: managed by the Helm chart (`crds.enabled: true`, `crds.keep: true` in `values.yaml`) and synced via ArgoCD `ServerSideApply=true`
- **Certificate**: `rafaelbroseghini` — `*.rafaelbroseghini.com`, secret `rafaelbroseghini-cert`
- Reflector annotations on the Certificate auto-mirror the secret to `argocd`, `pihole`, `homepage`, and `monitoring`

## First-time setup

### Issuer and cloud credentials

The ACME `ClusterIssuer`/`Issuer` and Azure DNS solver credentials live in **`ignore/issuer.yaml`** (gitignored). You also need the `azuredns-config` secret in the `cert-manager` namespace with the DNS provider client secret.

Do not commit issuer credentials — keep them in `ignore/` or a secrets manager.

## Upgrading

1. Bump `version` in `kustomization.yaml` (Renovate opens PRs for this; kept manual merge)
2. Merge and let ArgoCD sync both CRDs and controller via `ServerSideApply=true`
3. Verify the Certificate is Ready: `kubectl describe certificate -n cert-manager rafaelbroseghini`
4. Confirm reflector copied `rafaelbroseghini-cert` into `argocd`, `pihole`, `homepage`, and `monitoring`

## Local build

```bash
kustomize build --enable-helm k8s/config/cert-manager
```
