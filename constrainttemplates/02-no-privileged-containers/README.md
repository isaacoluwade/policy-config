# 02 - K8sPrivilegedContainers

Pods cannot run containers with `securityContext.privileged: true`. Applies to
containers, initContainers and ephemeralContainers.

## Parameters

None.

## Soak

**High-risk policy — deployed in `deny` mode from day one.** The cost of one
privileged container in production outweighs the benefit of an audit-only
soak.

## Exempt namespaces

- `kube-system` — kube-proxy and the AWS VPC CNI need host privileges.
- `calico-system` — `calico-node` runs privileged.
- `karpenter` — Karpenter's installer DaemonSet.

All exemptions come via `match.excludedNamespaces` on the Constraint, not via
annotations on the Pod.

## What this catches

```yaml
spec:
  containers:
    - name: app
      securityContext:
        privileged: true   # rejected
```

## What this does not catch

Pod escape via `securityContext.capabilities.add: [SYS_ADMIN]` or
`hostNetwork: true`. Those are covered by templates 03 and 09 respectively.
