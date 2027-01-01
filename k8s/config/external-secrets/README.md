# external-secrets

[External Secrets Operator](https://external-secrets.io/) (ESO) — syncs secrets from Azure Key Vault into Kubernetes Secrets across namespaces.

## Chart

- `external-secrets` v3.0.0 from `charts.external-secrets.io`
- CRDs installed by the chart (`installCRDs: true`) and synced via ArgoCD `ServerSideApply=true`

## Bootstrap: Azure Key Vault Service Principal Secret

Create the bootstrap secret in the `external-secrets` namespace once (not committed to git):

```bash
kubectl create secret generic azure-secret-sp \
  -n external-secrets \
  --from-literal=ClientID='<sp-app-id>' \
  --from-literal=ClientSecret='<sp-client-secret>'
```

Then apply a `ClusterSecretStore` pointing at your Key Vault (for example in `ignore/cluster-secret-store.yaml`):

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: homelab-secrets
spec:
  provider:
    azurekv:
      authType: ServicePrincipal
      vaultUrl: "https://<your-vault-name>.vault.azure.net"
      tenantId: "<your-azure-tenant-id>"
      authSecretRef:
        clientId:
          name: azure-secret-sp
          key: ClientID
          namespace: external-secrets
        clientSecret:
          name: azure-secret-sp
          key: ClientSecret
          namespace: external-secrets
```

## Local build

```bash
kustomize build --enable-helm k8s/config/external-secrets
```
