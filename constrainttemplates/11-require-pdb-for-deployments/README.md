# 11 - K8sRequirePDBForDeployments

Every `Deployment` and `StatefulSet` with `spec.replicas > 1` must have a
matching `PodDisruptionBudget` in the same namespace.

## Parameters

None.

## Soak

Medium-risk — 7 days.

## data.inventory dependency

This template reads PodDisruptionBudgets via `data.inventory`. The Gatekeeper
`Config` resource must declare it caches PDBs:

```yaml
apiVersion: config.gatekeeper.sh/v1alpha1
kind: Config
metadata:
  name: config
  namespace: gatekeeper-system
spec:
  sync:
    syncOnly:
      - group: policy
        version: v1
        kind: PodDisruptionBudget
      - group: ""
        version: v1
        kind: Namespace
      - group: ""
        version: v1
        kind: ServiceAccount
```

The platform-addons ApplicationSet from project 9.3 deploys this Config.

## Match-selector semantics

The Rego matches PDBs by `spec.selector.matchLabels` only. PDBs that use
`matchExpressions` are not matched — we don't recommend them for workloads
under this policy. The platform's tenant chart only ever emits
`matchLabels`-style PDBs.
