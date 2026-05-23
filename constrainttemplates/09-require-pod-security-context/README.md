# 09 - K8sRequirePodSecurityContext

Every container must satisfy the three pillars of the restricted Pod
Security Standard:

1. `runAsNonRoot: true` (or `runAsUser` > 0), set either at the pod level or
   per-container.
2. `readOnlyRootFilesystem: true` per container.
3. `securityContext.capabilities.drop` must contain `ALL`.

## Parameters

None.

## Soak

Medium/High-risk — 7-day soak. Many upstream images expect to write to the
root filesystem or run as root; the soak surfaces them so they can be
remediated (emptyDir mounts for `/tmp`, image rebuild with a non-root user).

## Why three rules, one template

The three checks are intrinsically related — the restricted PSS profile
demands all three. Splitting them into separate templates would force tenants
to fix one violation, redeploy, fix the next, redeploy. One template surfaces
all three at once.
