# pihole

Traefik HTTPS reverse proxy for Pi-hole running on **bare metal** (Raspberry Pi `192.168.1.143:8880`), not as a Kubernetes workload.

## Architecture

```
Browser (https://pihole.rafaelbroseghini.com) → Traefik (TLS) → Service + EndpointSlice → Pi-hole (192.168.1.143:8880)
```

- `web` (port 80) redirects permanently to `https://pihole.rafaelbroseghini.com` via `Middleware/redirect-https`.
- `websecure` (port 443) terminates `rafaelbroseghini-cert` and proxies straight to `192.168.1.143:8880` — no `:8880` or `:4443` needed in the browser URL.

## Setup checklist

1. Confirm reflector has copied `rafaelbroseghini-cert` into the `pihole` namespace
2. DNS: `pihole.rafaelbroseghini.com` should resolve to the k3s/Traefik host

## Local build

```bash
kustomize build k8s/config/pihole
```
