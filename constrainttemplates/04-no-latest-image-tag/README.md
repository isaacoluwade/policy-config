# 04 - K8sNoLatestImageTag

Container images must use an explicit tag or a `@sha256:` digest. `:latest`
and tag-less references are rejected.

## Parameters

None.

## Soak

Medium-risk — 7 days.

## Why

`:latest` is a moving target. The image that ran yesterday is not the one
that will run after the next restart. Cache layers stop matching, rollback
loses meaning, and incidents become unreproducible.

## Allowed forms

- `123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.7`
- `nginx:1.25.3-alpine`
- `quay.io/jetstack/cert-manager-controller@sha256:abc...`

## Rejected forms

- `nginx:latest`
- `nginx`            (no tag, implicit `:latest`)
- `registry/image:latest`
