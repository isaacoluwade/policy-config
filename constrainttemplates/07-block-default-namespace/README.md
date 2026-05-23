# 07 - K8sBlockDefaultNamespace

No tenant workloads in the `default` namespace.

## Parameters

None.

## Soak

Low-risk — deployed in `deny` mode from day one. There is no legitimate use
case for tenant resources in `default`.

## What this catches

```yaml
metadata:
  name: my-deployment
  namespace: default      # rejected
```

## Why

Pods in `default` are outside the tenancy model:

- No tenant NetworkPolicy applied — they can reach anything the cluster
  allows by default.
- No ResourceQuota — they can monopolise the cluster.
- No RBAC bindings — ownership of the resource is unclear.
- The platform's cost-attribution tooling treats them as overhead.
