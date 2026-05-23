# policy-config

OPA Gatekeeper ConstraintTemplates, Constraints, and tenant-isolation
primitives for the MTKP platform. Deployed to every managed cluster by Argo
CD via `argocd-applicationset.yaml` (lives in `platform-config`).

Project 9.4 of the platform build.

## What's in here

| Path                           | What                                                                                    |
|--------------------------------|------------------------------------------------------------------------------------------|
| `constrainttemplates/`         | 12 Gatekeeper ConstraintTemplates, one folder each, with Rego v1 syntax.                |
| `constraints/dryrun/`          | Constraint instances currently in `enforcementAction: dryrun`.                          |
| `constraints/deny/`            | Constraint instances that have completed the audit soak and now enforce.                |
| `constraints/kustomization.yaml` | Wires both sub-kustomizations together for Argo CD.                                  |
| `test-corpus/`                 | Per-template gator suites with `good/` and `bad/` example manifests.                   |
| `tenant-isolation/`            | Default-deny NetworkPolicies, Istio AuthorizationPolicy, ResourceQuota, LimitRange.    |
| `argocd-applicationset.yaml`   | Matrix ApplicationSet that fans this repo out to every managed cluster.                |
| `.github/workflows/`           | `validate.yml`, `gator-test.yml`, `promote-policy.yml`.                                |
| `docs/promotion-pipeline.md`   | The full audit-to-enforce flow.                                                         |

## The 12 ConstraintTemplates

| # | Folder                              | Kind                              | Day-one mode | Soak     |
|---|-------------------------------------|-----------------------------------|--------------|----------|
| 01 | `01-required-labels`               | `K8sRequiredLabels`               | dryrun       | 7 days   |
| 02 | `02-no-privileged-containers`      | `K8sPrivilegedContainers`         | **deny**     | n/a      |
| 03 | `03-no-host-namespaces`            | `K8sHostNamespaces`               | **deny**     | n/a      |
| 04 | `04-no-latest-image-tag`           | `K8sNoLatestImageTag`             | dryrun       | 7 days   |
| 05 | `05-require-resource-requests`     | `K8sRequireResourceRequests`      | dryrun       | 7 days   |
| 06 | `06-allowed-registries`            | `K8sAllowedRegistries`            | dryrun       | 7 days   |
| 07 | `07-block-default-namespace`       | `K8sBlockDefaultNamespace`        | **deny**     | n/a      |
| 08 | `08-block-imds-access`             | `K8sBlockImdsAccess`              | dryrun       | 7 days   |
| 09 | `09-require-pod-security-context`  | `K8sRequirePodSecurityContext`    | dryrun       | 7 days   |
| 10 | `10-require-probes`                | `K8sRequireProbes`                | dryrun       | 7 days   |
| 11 | `11-require-pdb-for-deployments`   | `K8sRequirePDBForDeployments`     | dryrun       | 7 days   |
| 12 | `12-no-naked-pods`                 | `K8sNoNakedPods`                  | dryrun       | 3 days   |

Each template's `README.md` documents its parameters, soak duration, and
exemption namespaces. Three templates (02, 03, 07) ship in `deny` from day
one — they protect against catastrophic operations where even a short
dryrun window is unacceptable.

## How to add a new ConstraintTemplate

1. Create a new directory under `constrainttemplates/<NN>-<slug>/` containing
   `template.yaml` and `README.md`. Number it sequentially.
2. Add the path to `constrainttemplates/kustomization.yaml`.
3. Write the matching Constraint instance under `constraints/dryrun/<NN>-<slug>.yaml`
   with `enforcementAction: dryrun` and the standard
   `match.excludedNamespaces` list:
   ```yaml
   - kube-system
   - gatekeeper-system
   - argocd
   - external-secrets
   - cert-manager
   - kube-public
   - kube-node-lease
   ```
4. Add the file to `constraints/dryrun/kustomization.yaml`.
5. Build a test corpus under `test-corpus/<NN>-<slug>/` with a `suite.yaml`,
   `good/` (manifests that should pass), and `bad/` (manifests that should
   fail). Aim for 2-3 manifests per category and cover every Rego branch.
6. Open the PR. The `validate` workflow runs `gator test` against your
   suite; the `gator-test` workflow stands up a Kind cluster and confirms
   the policy registers correctly.
7. Once merged, watch the Grafana `gatekeeper_violations_total` panel.
   When it reads zero for the soak period, dispatch `promote-policy.yml`
   with your template directory name.

## How the promotion pipeline works (short version)

Constraints start in `constraints/dryrun/`. Gatekeeper evaluates them but
does not reject. Violations are emitted as
`gatekeeper_violations_total{constraint_kind=...,enforcement_action=dryrun}`.

When the metric is zero across every environment for the soak window:

1. A human dispatches `.github/workflows/promote-policy.yml` with the
   template name.
2. The workflow queries Prometheus to confirm the soak is clean.
3. If clean, the workflow moves the constraint from `dryrun/` to `deny/`,
   flips `enforcementAction` to `deny`, regenerates both kustomizations,
   and opens a PR.
4. A platform engineer reviews the linked Grafana panel and merges. Argo
   CD rolls the change to every cluster.

Demotion (deny -> dryrun) is always a manual, human-only PR. See
[`docs/promotion-pipeline.md`](docs/promotion-pipeline.md) for the full
flow, the rollback procedure, and the design decisions behind each gate.

## Tenant isolation primitives

`tenant-isolation/` ships the four namespace-scoped primitives that every
tenant namespace gets at onboarding:

- **`networkpolicy-defaults.yaml`** — default-deny ingress+egress, allow DNS,
  allow Istio control-plane, plus a Calico `GlobalNetworkPolicy` denying
  IMDS egress for any namespace carrying `networking.mtkp/block-imds=true`.
- **`istio-authorizationpolicy-default-deny.yaml`** — default-deny
  AuthorizationPolicy, allow intra-namespace, allow Istio control-plane, and
  a `PeerAuthentication` that requires `STRICT` mTLS.
- **`resourcequota.yaml`** — the default tenant CPU/memory/PVC quota.
- **`limitrange.yaml`** — per-container CPU/memory defaults, mins, maxes,
  plus per-PVC storage bounds.

The tenant chart in `platform-config/tenant-charts/` consumes these via
Kustomize at tenant-onboarding time. Updating the defaults here updates them
for every new tenant on the next reconcile.

## Local development

```bash
# Install gator from the Gatekeeper release page.
curl -sSLo gator.tar.gz https://github.com/open-policy-agent/gatekeeper/releases/download/v3.16.3/gator-v3.16.3-linux-amd64.tar.gz
tar -xzf gator.tar.gz gator
chmod +x gator && sudo mv gator /usr/local/bin/

# Test one template
gator test --filename test-corpus/04-no-latest-image-tag/

# Test all templates
for s in test-corpus/*/suite.yaml; do gator test --filename "$(dirname "$s")"; done
```

## Related repos

- [`platform-config`](https://github.com/my-org/platform-config) (Project 9.3)
  — consumes this repo's `argocd-applicationset.yaml`.
- [`tenant-controller`](https://github.com/my-org/tenant-controller) (Project
  9.5) — generates per-tenant IRSA constraints that extend template 08.
