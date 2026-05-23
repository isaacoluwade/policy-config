# 08 - K8sBlockImdsAccess

Pods must not be able to reach the EC2 instance metadata service (IMDS,
169.254.169.254). The defence is layered:

1. **Pod identity.** The pod's ServiceAccount must carry the
   `eks.amazonaws.com/role-arn` annotation — proving the pod gets AWS
   credentials via IRSA rather than by hopping to IMDS on the node.
2. **Network reachability.** The pod (or its namespace) must carry the
   `networking.mtkp/block-imds=true` label. A cluster-wide Calico
   `GlobalNetworkPolicy` denies egress to `169.254.169.254/32` for every pod
   that carries the label, and the tenant namespace template carries the
   label by default.

This template enforces both invariants at admission. The actual egress block
is enforced by Calico — see `tenant-isolation/networkpolicy-defaults.yaml`.

## Parameters

```yaml
parameters:
  allowedServiceAccounts:
    - cluster-autoscaler        # legitimately needs IMDS-derived region info
    - aws-node                  # CNI DaemonSet
```

Empty list by default. The constraint instance for `kube-system` carries the
allow-list; tenant constraint instances ship empty.

## Soak

High-risk — 7-day soak per environment. Some legacy workloads still depend on
the node role; the soak surfaces them so platform-engineering can migrate
them onto IRSA before the policy denies.

## data.inventory dependency

This template reads `data.inventory.namespace[ns]["v1"].ServiceAccount[name]`
and `data.inventory.cluster["v1"].Namespace[ns]`. The Gatekeeper Config
resource (under `argocd-applicationset.yaml`'s sync target) must declare both
to be synced.
