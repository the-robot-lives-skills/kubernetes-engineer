# Pipeline Audit Checklist

Score each section 0–2 (0 = absent/violated, 1 = partial, 2 = fully satisfied). **Maximum 44 (40 core + 4 hygiene bonus).** **Below 28 = do not ship changes until P0/P1 findings are fixed.** Attach evidence (step timings, log excerpts) per row.

## 1. Job graph & parallelism (8)

| # | Check | Score | Evidence |
|---|---|---|---|
| 1.1 | Container build(s) start at t=0, no `needs:` before the gate | | |
| 1.2 | Push job `needs:` all test tiers + image smoke (structural gate) | | |
| 1.3 | PR runs: build+test+smoke only, never push/bump | | |
| 1.4 | Multi-image builds are sibling jobs (parallel runners), not serial steps | | |

## 2. Image transport & registry safety (6)

| # | Check | Score | Evidence |
|---|---|---|---|
| 2.1 | Build-once integrity: artifact transfer, or cache-rebuild with read-only `cache-from` | | |
| 2.2 | Images sha-tagged; no `latest` in the deploy path | | |
| 2.3 | Artifact retention bounded (~3d) if transfer pattern used | | |

## 3. Docker layering & caching (10)

| # | Check | Score | Evidence |
|---|---|---|---|
| 3.1 | Manifests (lockfiles) copied before dep fetch/compile; source last-but-one | | |
| 3.2 | Runtime config copied last (no recompile on config change) | | |
| 3.3 | One buildx scope per image, `mode=max` on cache-to side | | |
| 3.4 | Dep caches: lockfile-hash key + `restore-keys` prefix fallback | | |
| 3.5 | Cache mounts only on re-downloadable data; `deps/`/`_build` in layers | | |

## 4. Test tiering (8)

| # | Check | Score | Evidence |
|---|---|---|---|
| 4.1 | Merge gate runs smoke tier only, documented `<2min` contract | | |
| 4.2 | Full regression async (nightly cron and/or workflow_dispatch), non-blocking | | |
| 4.3 | Nightly off the :00 mark, own concurrency group, distinct partition | | |
| 4.4 | Image smoke between build and push (boot + `/health` poll contract) | | |

## 5. Deploy flow (8)

| # | Check | Score | Evidence |
|---|---|---|---|
| 5.1 | Release path is git-only; bot bumps chart tag, ArgoCD auto-syncs | | |
| 5.2 | Dedicated bot identity per repo (not human credentials) | | |
| 5.3 | Bot commit: `[skip ci]` + `git diff --cached` no-op guard + `pull --rebase` before push | | |
| 5.4 | No workstation `helm-upgrade`/`deploy-service`/manual tag edits in the release path | | |

## 6. Hygiene & instrumentation (across sections, bonus up to +4)

Rows score 0–2 (section max 8). The bonus added to the core 40 = section-6 score ÷ 2, rounded up, capped at +4 (a fully satisfied section contributes exactly +4).

| # | Check | Score | Evidence |
|---|---|---|---|
| 6.1 | `concurrency` group + `cancel-in-progress` on CI (separate for nightly) | | |
| 6.2 | Wall-clock timers on steps >30s | | |
| 6.3 | Explicit cache-warm compile/build step before first consumer | | |
| 6.4 | Missing-secret fail-fast guards (`NPM_TOKEN` etc.) | | |
| 6.5 | No step echoes secret values to logs; secrets passed via env/captured vars, `::add-mask::` used for any value that could surface in output | | |

## Scoring

| Total | Verdict |
|---|---|
| 36–44 | Fleet-grade — protect it; changes must re-audit ≥ their predecessor |
| 28–35 | Solid — fix deductions in savings÷effort order |
| 20–27 | Slow/flaky by design — run agent-playbook Workflows A→C |
| < 20 | Gate-risk present — P0 findings first, no optimization work until clean |

**P0 definitions (any single one caps the verdict at <20):** push ungated by tests/smoke; release via manual tag edit or workstation helm-upgrade; secrets echoed to logs.
