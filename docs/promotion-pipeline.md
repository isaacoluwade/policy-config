# The audit-to-enforce promotion pipeline

How a ConstraintTemplate moves from "logged-only in dryrun" to "rejecting
admission requests in deny." Each step's rationale and the rollback path.

## Stages

```
new template lands         ->  constraints/dryrun/<n>.yaml,
                               enforcementAction: dryrun
soak period (1-7 days)     ->  Prometheus watches
                               gatekeeper_violations_total{...}
promotion PR opened by     ->  workflow_dispatch on promote-policy.yml,
the platform engineer          which checks the metric and opens a PR
PR reviewed and merged     ->  constraints/deny/<n>.yaml,
                               enforcementAction: deny
unexpected denial fires    ->  human-authored PR reverting the move
```

## 1. The dryrun stage

A new ConstraintTemplate's Constraint instance lands in `constraints/dryrun/`.
Gatekeeper evaluates it on every admission request and every audit pass, but
**violations do not reject the request** — the resource is admitted and the
violation is emitted as a metric and a log line:

```
gatekeeper_violations_total{
  constraint_kind="K8sNoLatestImageTag",
  constraint_name="no-latest-image-tags",
  enforcement_action="dryrun",
  kind="Pod",
  namespace="payments-prod"
} 1
```

The dryrun stage exists for three reasons:

- **Bug catching.** A Rego policy that rejects too aggressively (typo in
  the rule, off-by-one in a list comprehension) would deny every pod in
  `deny` mode. In `dryrun`, the metric just spikes — the policy author
  sees the rate is suspiciously high and fixes before promotion.
- **Drift discovery.** Existing workloads that violate the new rule won't
  fail admission (they were admitted before the policy existed), but the
  audit controller flags them. Owners can fix the workloads or request an
  exemption before the policy denies.
- **Risk-free rollout.** Even in production, the deploy of a new policy in
  dryrun is risk-free — the blast radius is "one new chart in Grafana."

## 2. The soak window

Per-policy. Documented in each template's `README.md`:

| Risk class    | Examples                                     | Soak window      |
|---------------|----------------------------------------------|------------------|
| Critical      | `02-no-privileged-containers`, `03-no-host-namespaces`, `07-block-default-namespace` | **0 — deploy in deny from day one** |
| Standard      | `04-no-latest-image-tag`, `05-require-resource-requests`, `06-allowed-registries`, `08-block-imds-access`, `09-require-pod-security-context`, `10-require-probes`, `11-require-pdb-for-deployments` | 7 days |
| Low           | `12-no-naked-pods`, occasional cleanup rules | 3 days           |

The soak runs **per environment**: dev, staging, prod, prod-DR. A policy is
ready to promote in a given environment when its violation rate has been
zero in that environment for the soak window. We promote one environment at
a time — dev first, prod last. Each environment has its own Constraint
instance in the same file (Constraints are cluster-scoped, but the
ApplicationSet generator fans the same YAML out with cluster-level
overrides).

## 3. The promotion gates

Four gates. All four must be true:

1. **Zero violations for the soak.** The `promote-policy.yml` workflow
   queries Prometheus:
   ```promql
   sum by (environment) (increase(gatekeeper_violations_total{
     constraint_kind="<Kind>"
   }[7d]))
   ```
   Every environment label must be at zero.
2. **Documentation is up to date.** The template's `README.md` documents
   parameters, soak duration, exemption namespaces.
3. **Test corpus is complete.** Gator suite covers at least 2 good and 2
   bad cases, and exercises every Rego branch.
4. **No open exemption requests.** Any tenant that has requested an
   exemption must have it resolved (either codified into the constraint's
   excluded list, or rejected with the tenant migrated).

The `validate.yml` workflow asserts (2) and (3) on every PR. (1) is the
job of `promote-policy.yml`. (4) is human judgement at PR review time.

## 4. The promotion workflow

```
gh workflow run promote-policy.yml \
  -f template=04-no-latest-image-tag \
  -f soak_days=7
```

The workflow:

1. Validates the template exists and lives in `constraints/dryrun/`.
2. Extracts the Constraint `kind:` from the YAML.
3. Queries Prometheus over the soak window. Fails if any environment is
   non-zero.
4. Moves `constraints/dryrun/<n>.yaml` -> `constraints/deny/<n>.yaml`.
5. `sed` flips `enforcementAction: dryrun` to `enforcementAction: deny`.
6. Rebuilds both `kustomization.yaml` files (sorted file lists).
7. Opens a PR. The PR body links to the Grafana panel for the constraint.

The PR sits for at least one business day to give other platform engineers
time to weigh in. **The PR is not auto-merged.** A human reads the
violations chart and merges manually.

## 5. The rollback path

If a freshly-promoted constraint denies legitimate work, demote it.

```
git checkout -b demote/04-no-latest-image-tag
git mv constraints/deny/04-no-latest-image-tag.yaml constraints/dryrun/
sed -i 's/enforcementAction: deny/enforcementAction: dryrun/' \
  constraints/dryrun/04-no-latest-image-tag.yaml
# update both kustomizations
git add constraints/
git commit -m "Demote 04-no-latest-image-tag to dryrun"
git push -u origin demote/04-no-latest-image-tag
gh pr create --title "[ROLLBACK] Demote 04-no-latest-image-tag" \
  --body "Workload X was being denied; the policy stays in dryrun until the workload is fixed."
```

Demotion is a manual, human PR. There is **no automated demotion** — the
choice to revert a policy is a deliberate trade-off between security and
availability. Automating that choice would let a single noisy workload
disable a critical control.

After demote: fix the policy (if it had a bug) or fix the workload (if the
policy was correct), wait for the soak to clear again, re-promote.

## 6. Why we shape it this way

- **Dryrun is the default.** New policies always start in dryrun.
- **Promotion is metric-gated, human-merged.** Avoids both rubber-stamp
  approvals and night-of-the-week deploys.
- **Demotion is human-only.** Automating it would tempt people to disable
  policies instead of fixing workloads.
- **Three templates ship in deny on day one.** Privileged containers, host
  namespaces, and default-namespace workloads are categorical mistakes —
  any soak is unacceptable.
- **One workflow, one template at a time.** The promotion PR is small and
  reviewable. Multi-template batches are reverted as a unit when one of
  them turns out to be wrong; smaller PRs limit the blast radius.

## 7. The Prometheus query in detail

```promql
sum by (environment) (
  increase(
    gatekeeper_violations_total{
      constraint_kind="K8sNoLatestImageTag"
    }[7d]
  )
)
```

`increase()` over 7d gives the total count of violations in the window per
environment. `sum by (environment)` collapses the labels we don't care
about (resource kind, namespace, name) into one number per environment.

The query relies on Gatekeeper's `gatekeeper_violations_total` counter
(introduced in Gatekeeper 3.15+). The counter labels include:

- `constraint_kind` — the ConstraintTemplate's CRD kind.
- `constraint_name` — the Constraint instance.
- `enforcement_action` — `dryrun`, `deny`, or `warn`.
- `kind`, `namespace`, `name` — the violating resource.
- `environment` — added by the platform's recording rule from the
  cluster's `environment` label.

The recording rule lives in the kube-prometheus-stack config (Project 9.3,
`platform-config/platform-addons/kube-prometheus-stack/`).

## 8. What we don't do

- **Auto-merge promotion PRs.** Even after the metric gate, a human must
  click merge.
- **Calendar-based promotion.** Never "promote every Tuesday." The metric
  is the only signal.
- **Per-tenant approval.** Tenants do not approve policies. The platform
  team owns the policy library; tenants own compliance with it.
- **Per-namespace deny.** A Constraint applies cluster-wide minus its
  excluded-namespaces list. We don't split the same Constraint into
  per-namespace variants; the exclusion list is the only granularity.
