# Worked Example — Auditing & Extending the MeetMe Pipeline

End-to-end demonstration of this skill applied to a real fleet pipeline (`Portfolio/WebApps/Product/meetme.noizu.com`). The pipeline as it stands is the fleet's reference implementation of the artifact-transfer variant; this walkthrough shows (a) how the audit reads it, (b) how a new frontend image would be added without slowing the gate.

## Starting state

`.github/workflows/ci.yml` — 6 jobs:

```
test-backend ──────────────┐
test-web ──────────────────┼─→ push ─→ bump-chart ─→ ArgoCD
build ─→ smoke ────────────┘
```

- `test-backend`: critical subset only — `mix test test/starter/auth test/starter/billing` (SSO/token + entitlement paths). ~hermetic, <90s.
- `test-web`: frontend smoke.
- `build`: builds BOTH images concurrently with tests from t=0. `push: false`. Ships `docker save | gzip -1` + `upload-artifact` (retention 3d), instrumented with `time` on save/load.
- `smoke` (needs build): boots artifact image vs ephemeral pg/redis, polls `/health` 60×1s. Contract: `<2min`.
- `push` (needs all three): sha-tags → `ops.noizu.com`. PR runs never reach here.
- `bump-chart` (needs push): `meetme-ci` bot seds sha tag into `app/helm/*/values.yaml`, `git diff --cached --quiet` guard, commit `ci: deploy sha-XXX [skip ci]`, `git pull --rebase`, push → ArgoCD auto-sync.
- `nightly.yml`: cron `33 6 * * *`, full suite, `MIX_TEST_PARTITION=nightly`, own concurrency group, ungated (alert + triage).
- Caching: buildx `scope=backend`/`scope=frontend` `mode=max`; mix cache `${{ runner.os }}-mix-${{ hashFiles('mix.lock') }}` + `restore-keys` prefix; npm via `setup-node`; Liquibase tarball cached at pinned version.
- `NPM_TOKEN` fail-fast guard at job start.

## Audit read

Scoring against `assets/pipeline-audit-checklist.md`, this pipeline earns near-full marks:

| Check | Verdict |
|---|---|
| Build parallel to tests from t=0 | ✅ no `needs:` before gate |
| Nothing pre-registry | ✅ push gated on all three |
| Build-once integrity | ✅ artifact transfer |
| Lockfile-gated Dockerfile layers | ✅ manifests → deps.get → config → deps.compile → source → runtime.exs last |
| Scoped buildx caches + restore-keys | ✅ |
| Smoke-tier merge gate, full async | ✅ subset gate + nightly |
| Concurrency + `[skip ci]` + no-op guard + rebase | ✅ all four |
| Timers on heavy steps | ✅ save/load/push instrumented |

Remaining deductions (typical for any real pipeline): no `workflow_dispatch` full-regression escape hatch (must wait for nightly or run locally), post-deploy e2e not automated. Both are P3 hygiene, not gate risks.

## Change request: "add a marketing image without slowing the gate"

Applying Workflow B (stand-up) onto the existing graph:

1. **Dockerfile**: new `Dockerfile.web-marketing` following the layering template (manifests → `npm ci` → source → build last). Node stages pinned `$BUILDPLATFORM`.
2. **build job**: add a parallel build step with its **own cache scope** (`scope=marketing`), same artifact-transfer pattern. Build jobs in one job run serially — if the marketing build is heavy, split into a sibling `build-marketing` job so both run as parallel runners, not serial steps.
3. **smoke job**: extend the `/health` probe to also boot the marketing image (same 60×1s contract). One smoke job may probe both images or split per-image — split keeps failure attribution clean.
4. **push job**: add the new image to `needs:` inputs and the sha-tag push list. Scope check: nothing about the gate weakened — the new image is inside the same gate.
5. **bump-chart**: extend the `sed` to the marketing chart's `values.yaml`; the existing no-op guard already covers the case where only one tag changed.
6. **Verify**: two consecutive runs — marketing scope cache-hits on run 2; critical path grew by 0s because the new build/smoke work ran inside existing parallel slots.

## What was deliberately NOT done

- No widening of the smoke test subset to "also run billing edge cases in CI" — that belongs in nightly; the gate stays <2min.
- No switch to rebuild-at-push for the artifact — build-once integrity is the safer default here.
- No hand-edit of `values.yaml` to preview the change — preview goes through a PR branch pipeline, release goes through the bot.
