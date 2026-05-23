# 10 - K8sRequireProbes

Every (non-init) container must declare both `readinessProbe` and
`livenessProbe`.

## Parameters

None.

## Soak

Medium-risk — 7 days.

## Why

Without `readinessProbe`, a Pod is "ready" the instant it starts; the Service
routes traffic to it before it has warmed up.

Without `livenessProbe`, a deadlocked container stays running indefinitely
because the process is "up" — the kubelet has no signal to restart it.

## What this doesn't catch

The probes can be wrong (always return 200, no real check). Existence is the
policy's only assertion; quality is the tenant's responsibility.
