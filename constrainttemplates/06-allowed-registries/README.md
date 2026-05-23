# 06 - K8sAllowedRegistries

Container images must come from one of an approved set of registry prefixes.
Each prefix is matched as a `startswith`.

## Parameters

```yaml
parameters:
  allowedPrefixes:
    - "123456789012.dkr.ecr.us-east-1.amazonaws.com/"
    - "123456789012.dkr.ecr.us-west-2.amazonaws.com/"
    - "public.ecr.aws/"
    - "registry.k8s.io/"
    - "quay.io/jetstack/"
    - "quay.io/karpenter/"
```

The tenant ECR account, AWS public ECR, the official Kubernetes registry, and
two narrow upstream paths for cert-manager and Karpenter. Everything else is
rejected — including the rest of quay.io and all of Docker Hub.

## Soak

Medium-risk — 7 days. Many existing tenant manifests pull from Docker Hub by
mistake; the soak surfaces them so they can be migrated to the ECR
pull-through cache before promotion.

## Why no Docker Hub

We use the ECR pull-through cache for upstream Docker Hub images. The cache
pulls once into ECR; all subsequent pulls are intra-VPC. Direct Docker Hub
pulls re-introduce the rate-limit and supply-chain trust problem.
