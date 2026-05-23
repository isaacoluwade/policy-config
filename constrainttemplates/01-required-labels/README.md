# 01 - K8sRequiredLabels

Workload-producing resources must carry the recommended Kubernetes labels plus
a `cost-center` label that maps to a FinOps-approved cost centre.

## Required labels

| Label                              | Purpose                                |
|------------------------------------|----------------------------------------|
| `app.kubernetes.io/name`           | Application name.                      |
| `app.kubernetes.io/version`        | App version, used for change tracking. |
| `app.kubernetes.io/component`      | Component within the app.              |
| `app.kubernetes.io/part-of`        | Higher-level system the app belongs to.|
| `app.kubernetes.io/managed-by`     | Tooling that emits the manifest.       |
| `cost-center`                      | FinOps cost centre.                    |

## Parameters

```yaml
parameters:
  labels:
    - key: app.kubernetes.io/name
    - key: app.kubernetes.io/version
    - key: app.kubernetes.io/component
    - key: app.kubernetes.io/part-of
    - key: app.kubernetes.io/managed-by
    - key: cost-center
      allowedRegex: "^[a-z0-9-]+$"
```

`allowedRegex` is optional. When present, the label value is checked against
the regex. We use it on `cost-center` to enforce kebab-case.

## Soak

Medium-risk policy — soak for 7 days in each environment before promoting from
`dryrun` to `deny`.

## Why

Without ownership labels, on-call paging has no recipient and FinOps cannot
attribute spend. The platform's Grafana dashboards group by
`app.kubernetes.io/part-of`; missing labels create a black hole on the chart.
