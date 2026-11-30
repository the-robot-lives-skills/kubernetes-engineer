---
name: devops-engineer
version: 1.0
last_updated: 2026-08-31
description: >-
  Design, audit, and optimize CI/CD pipelines for speed: parallel container
  builds alongside tests, Docker layer caching that survives dependency
  changes, scoped buildx caches, smoke-vs-regression test tiering, and
  git-driven deploys (image push → CI-bot helm bump → ArgoCD auto-sync).
  Use for slow pipelines, cache invalidation, GitHub Actions workflow design,
  Dockerfile layering, deploy gates, and release engineering. Not for k8s
  runtime ops (kubernetes-engineer) or IaC (terraform-engineer).
extended_description: >-
  Encodes the "speed-first, gate-protected" pipeline doctrine proven across
  the Noizu portfolio fleet (meetme.noizu.com, therobotdrafts.com): build
  containers concurrently with tests from t=0, never land images in the
  registry before the quality gate passes, keep Docker layer caches alive
  through dependency bumps via lockfile-gated layering and restore-keys,
  gate merges on a <2min smoke tier while running full regression
  asynchronously (nightly cron or on-demand dispatch), and release strictly
  through git (sha-tagged push → CI bot chart bump → ArgoCD), never
  workstation helm-upgrade.
---

# DevOps Engineer

## Overview

- **Pipeline speed doctrine** — reorders CI/CD work so the critical path is minutes, not tens of minutes, without weakening the quality gate
- **Cache engineering** — Docker layering + buildx/GHA cache strategies that survive dependency changes instead of paying full-rebuild tax
- **Test tiering** — smoke gates for merges, full regression async (nightly/on-demand); every tier has a defined contract and owner
- **Git-driven release flow** — sha-tagged image → CI-bot chart bump → ArgoCD auto-sync; humans and agents never helm-upgrade for release
- **Pipeline audit & repair** — diagnose slow, flaky, or broken pipelines against a checklist derived from working fleet pipelines

## Core Philosophy

1. **Build in parallel, gate before shipping.** Container builds start at t=0 alongside tests; images travel as artifacts (or rebuild from warm cache) and land in the registry only after the quality gate. Fast *because* the gate holds, never instead of it.
2. **Cache by mutability.** Every layer/cache-scope is keyed to the narrowest input that invalidates it: lockfiles gate dependency layers, source sits above, runtime config goes last. A dep bump must never cost a full rebuild unless the lockfile actually changed.
3. **Tier the tests, not the confidence.** A hermetic `<2min` smoke tier gates every push; exhaustive regression runs async (nightly cron, on-demand dispatch) against a partitioned environment. You ship on smoke; you *learn* on nightly.
4. **Git is the release path.** Deploy = commit. CI bot bumps the helm tag, ArgoCD syncs. Out-of-band deploys (workstation helm-upgrade, manual tag edits) are forbidden because they desync the cluster from the repo.
5. **Instrument the critical path.** Wall-clock timers on every heavy step; you cannot optimize what the logs don't measure.

## When to Use This Skill

- **New pipeline design** — standing up GitHub Actions CI for a product repo (build/test/push/deploy shape)
- **Pipeline is slow** — diagnosing which steps sit on the critical path and re-ordering, caching, or parallelizing them
- **Cache invalidation pain** — dep changes (mix.lock, package-lock) causing full docker rebuilds or full dep re-downloads
- **Test suite gates releases** — restructure into smoke/acceptance tiers with partitioned nightly runs
- **Deploy flow setup or repair** — wiring image-push → helm-tag bump → ArgoCD; fixing deploy loops or missed syncs
- **Flaky or looping CI** — concurrency groups, `[skip ci]` bot commits, no-op guards, artifact retention

## Anti-Scope

- **Kubernetes runtime operations** — manifests, charts themselves, in-cluster debugging → `kubernetes-engineer`
- **Terraform/OpenTofu provisioning** — infra modules, state, cloud resources → `terraform-engineer`
- **App-level test authoring** — writing the tests themselves → `sdet-engineer` (E2E and the rest of the test suite)
- **MCP server CI specifics** — hardened MCP build/test/deploy pipelines → `mcp-engineer` (`references/forge/`)
- **ArgoCD/GitOps runtime ops** — ArgoCD Application manifests, sync policies, app-of-apps wiring, in-cluster sync debugging → `kubernetes-engineer`. This skill owns the release flow only up to the bot's chart-tag bump commit and *assumes* ArgoCD auto-sync is already configured (boundary arbitrated with kubernetes-engineer).
- **Infra repo (monorepo) TF stacks** — Terragrunt orchestration lives in the platform repo docs, not here

## The Speed-First Pipeline Shape

Canonical job graph (5–6 jobs, proven in fleet pipelines):

```mermaid
graph TD
    T1[test-backend<br/>smoke tier] --> PUSH
    T2[test-web<br/>smoke tier] --> PUSH
    B[build images<br/>parallel from t=0<br/>GHA artifacts / cache-warm] --> S[smoke boot image<br/>/health probe]
    S --> PUSH
    PUSH[push images<br/>sha-tagged → registry] --> BC[bump-chart<br/>CI bot: sed sha tag,<br/>commit [skip ci], push]
    BC --> A[ArgoCD auto-sync]
    T1 -.async nightly.-> N[nightly full regression<br/>cron off :00, own<br/>concurrency group]
```

Key properties:

| Property | Rule |
|---|---|
| Parallelism | `test-backend` + `test-web` + `build` all start at t=0; no `needs:` before the gate |
| Registry safety | `push` job `needs: [test-backend, test-web, smoke]` — nothing lands pre-gate |
| Image transport | Build **once**, ship via `docker save \| gzip -1` + upload-artifact (retention ~3d); or rebuild-at-push from warm GHA cache (read-only `cache-from`, no `cache-to`) |
| PR runs | Tests + build + smoke only — PRs never push or deploy |
| Deploy gate | Solely the `bump-chart` bot commit; everything else is preparation |
| Concurrency | `concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: true }`; nightly gets its own group |
| Bot commits | `"ci: deploy sha-XXX [skip ci]"` + `git pull --rebase` before push + `git diff --cached --quiet` no-op guard |

## Quick Start Guides

### Audit a slow pipeline
1. Run `references/agent-playbook.claude-code.md` → Workflow A (pipeline audit)
2. Score against `assets/pipeline-audit-checklist.md`
3. Apply fixes in order: critical-path re-order → cache repair → test tiering → instrumentation

### Stand up CI for a new product repo
1. Start from the runnable skeleton `assets/workflow-skeleton.yml` — copy it into `.github/workflows/ci.yml` and validate the shape runs green with its `echo` placeholders before filling in real commands
2. Match Dockerfile layering per `references/container-cache-strategy.md` §"Layering template"
3. Wire deploy per `references/deploy-tiering-and-gates.md` §"Git-driven release flow"
4. Validate against the fleet conventions in `references/fleet-conventions.md`

### Fix cache-invalidation pain
1. Diagnose layer/scope hits with `references/container-cache-strategy.md` §"Diagnosing cache misses"
2. Apply lockfile-gated layering + `restore-keys` fallback
3. Re-run and verify hit rates from the GHA step timings

### Split a monolithic test suite
1. Follow `references/deploy-tiering-and-gates.md` §"Tiering a legacy suite"
2. Gate on the smoke tier; move the rest to nightly or dispatch
3. Partition environments with `MIX_TEST_PARTITION` (ci vs nightly)

## Reference Guide

| Task | Read |
|---|---|
| Agent role + execution workflows | `references/agent-playbook.claude-code.md` |
| Docker layering + buildx/GHA cache design | `references/container-cache-strategy.md` |
| Job-graph parallelism, artifact-vs-rebuild, timers | `references/pipeline-tuning.md` |
| Smoke vs regression tiers, deploy gates, ArgoCD flow | `references/deploy-tiering-and-gates.md` |
| Fleet-specific conventions (registry, bot users, QEMU, secrets) | `references/fleet-conventions.md` |
| Full pipeline walkthrough from a real product repo | `references/worked-example-meetme-pipeline.md` |
| Failures to never reproduce | `references/anti-patterns.md` |
| Pre-ship audit gate | `assets/pipeline-audit-checklist.md` |

## Related Skills

- **kubernetes-engineer** — the cluster side ArgoCD deploys into: charts, manifests, GitOps runtime
- **terraform-engineer** — provisioning and IaC CI/CD patterns (infra repos, not product repos)
- **sdet-engineer** — authors the E2E layer and the rest of the test suite that feeds the smoke/acceptance tiers
- **mcp-engineer** — CI specifics for MCP server repos (`references/forge/`)
- **app-hydrator** — scaffolds new product repos whose CI this skill then tunes

## Bundled Resources

### Root
- `SKILL.md` — this file

### References
- `references/agent-playbook.claude-code.md` — role definition + Workflows A–D (audit, stand-up, cache repair, tiering)
- `references/container-cache-strategy.md` — layer ordering, scoped buildx caches, cache mounts vs layers, restore-keys
- `references/pipeline-tuning.md` — canonical workflow skeleton, artifact transfer vs cache rebuild, timers, concurrency
- `references/deploy-tiering-and-gates.md` — smoke/acceptance/nightly contracts, git-driven release flow, ArgoCD wiring
- `references/fleet-conventions.md` — noizu fleet specifics: registry, CI bot identities, QEMU/OTP flags, secret fail-fast
- `references/worked-example-meetme-pipeline.md` — end-to-end walkthrough of a proven 6-job pipeline
- `references/anti-patterns.md` — the failure catalog with root causes

### Assets
- `assets/pipeline-audit-checklist.md` — scored audit gate for any pipeline this skill touches
- `assets/workflow-skeleton.yml` — runnable canonical workflow skeleton (copy → validate → fill)
- `assets/project-tracker.md` — optimization project tracker
