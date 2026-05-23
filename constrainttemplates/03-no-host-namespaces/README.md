# 03 - K8sHostNamespaces

Pods must not set `hostNetwork`, `hostPID` or `hostIPC` to `true`. Sharing the
host's namespaces gives the container near-full access to the node.

## Parameters

None.

## Soak

High-risk — promote to `deny` after a 3-day soak in dev/staging confirms zero
violations.

## Exempt namespaces

- `kube-system` — CoreDNS local cache and node-local DNS need hostNetwork.
- `calico-system` — `calico-node` uses hostNetwork.
- `monitoring` — node-exporter needs hostPID for process metrics.

## What this catches

```yaml
spec:
  hostNetwork: true   # rejected
  hostPID: true       # rejected
  hostIPC: true       # rejected
```
