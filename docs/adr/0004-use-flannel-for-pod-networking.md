---
status: accepted
date: 2026-12-24
---

# Use flannel for pod networking

Supersedes [ADR 0003](0003-use-tiny-cni-for-pod-networking.md).

## Context

tiny-cni has run the cluster's pod networking since 2026-09-26 without a known
failure, but it does not enforce NetworkPolicy, only supports a single node, and
has to be installed before anything else can start. k3s ships with flannel and a
network policy controller.

## Decision

Run k3s with its defaults: flannel and the embedded network policy controller.
Remove tiny-cni and its monitoring.

## Consequences

- Pod networking is installed and upgraded with k3s.
- NetworkPolicies are enforced, including those the Argo CD, PostgreSQL and
  MySQL charts already ship.
- tiny-cni is no longer exercised on real workloads.
