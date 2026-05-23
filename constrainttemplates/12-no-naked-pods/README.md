# 12 - K8sNoNakedPods

Standalone Pod resources are rejected. Every Pod must be created by a
workload controller — `Deployment`, `StatefulSet`, `DaemonSet`, `Job`,
`CronJob`, or `ReplicaSet`.

## Parameters

None.

## Soak

Low-risk — 3 days. Naked pods are almost always an accident; the soak window
catches the few legitimate-but-unusual cases (one-off debugging pods).

## Why

A naked Pod is not rescheduled when its node fails. It cannot be rolled. It
has no version history. It exists only until something disturbs the node it
runs on, at which point it disappears with no replacement.

## Debug exemption

Engineers occasionally need a debug pod (`kubectl debug` or
`kubectl run --rm -it`). Those land in the `kube-debug` namespace, which is
in the constraint's `excludedNamespaces` list.
