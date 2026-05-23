# 05 - K8sRequireResourceRequests

Every container (regular and init) must declare:

- `resources.requests.cpu`
- `resources.requests.memory`
- `resources.limits.memory`

`resources.limits.cpu` is deliberately not required. CPU throttling can cause
subtle latency issues; requests alone are enough for scheduling.

## Parameters

None.

## Soak

Medium-risk — 7 days.

## Interaction with LimitRange

The tenant namespace ships with a LimitRange that defaults the requests and
limits when omitted. This policy still rejects manifests that omit them, so
intent is declared in the manifest rather than filled in silently by the
admission chain.

## Why three rules, not "all four"

CPU requests drive scheduling. Memory requests drive scheduling **and**
OOMKill behaviour. Memory limit prevents runaway leaks taking down the node.
CPU limit hurts latency-sensitive workloads under contention; we leave it
optional.
