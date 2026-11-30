# Project Tracker — Pipeline Optimization

Repo: `<product repo>` · Baseline audit score: __/44 · Baseline push-to-deploy: __min

## Objectives

- [ ] Critical path ≤ fleet budget (smoke <90s · build <3min warm · push+bump <2min)
- [ ] Audit score ≥ 36
- [ ] Cache hit verified on consecutive runs (per-scope, from logs)

## Work queue (savings ÷ effort order)

| # | Finding | Sev | Est. saving | Effort | Status | Verified (run ×2, timings) |
|---|---|---|---|---|---|---|
| 1 | | | | | pending | |
| 2 | | | | | pending | |
| 3 | | | | | pending | |

## Gate ledger (never regress)

| Gate | Contract | Owner step | Status |
|---|---|---|---|
| smoke tier | <2min, hermetic | test-* jobs | |
| image smoke | /health 200, <2min | smoke job | |
| registry gate | push needs all gates | push job | |
| release path | bot bump only | bump-chart | |

## Verification log

| Date | Run | Change under test | Critical path | Cache hits (per scope) | Score |
|---|---|---|---|---|---|
| | 1 | baseline | | | |
