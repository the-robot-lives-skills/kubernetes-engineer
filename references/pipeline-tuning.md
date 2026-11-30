# Pipeline Tuning

Job-graph design, image transport, and instrumentation. The unit of optimization is the **critical path**: the longest chain of `needs:` from push to deploy.

## Canonical workflow skeleton

Six-job shape (GitHub Actions), proven across fleet product repos. Trim to five by merging the smoke job into build when the repo has a single image.

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test-backend:        # smoke tier only — see deploy-tiering-and-gates.md
  test-web:            # smoke / typecheck tier
  build:               # starts at t=0, needs: nothing
    # builds ALL images concurrently with tests; never touches the registry
    steps:
      # transport option A: save artifacts
      - run: docker save <img> | gzip -1 > img.tar.gz
      - uses: actions/upload-artifact@v4
        with: { name: img, path: img.tar.gz, retention-days: 3 }
  smoke:               # needs: build — boot the artifact image vs ephemeral pg/redis
    # contract: /health returns 200 within 60x1s polls; "boot < 2min"
  push:                # needs: [test-backend, test-web, smoke]  ← THE GATE
    # sha-tagged push to registry; PR runs never reach here (guard on github.ref)
  bump-chart:          # needs: push — see deploy-tiering-and-gates.md
    # CI bot seds sha tag into helm values, commits "[skip ci]", pushes
```

### Why build runs before tests finish

The gate is enforced at **push**, not at **build**. Building concurrently means by the time tests pass, the image already exists and push is seconds. Serializing build after tests adds the entire image build to the critical path for zero gate strength.

## Image transport: artifact transfer vs cache rebuild

| | A: build once, ship artifact | B: cache-warm build, rebuild at push |
|---|---|---|
| Mechanism | `docker save \| gzip -1` → `upload-artifact` (retention ~3d) → `docker load` in push job | build job runs `push: false` with `cache-to: type=gha,scope=X,mode=max`; push job rebuilds with `cache-from: type=gha,scope=X` only (read-only, **no cache-to**) |
| Guarantees | pushed image ≡ tested image, byte-identical | cache-hit-degraded; near-identical when cache is warm |
| Cold-cache behavior | unaffected | push job pays full build |
| Best for | default choice; multi-image repos | repos where artifact size/limits bite, or when build is already cache-hot |

Fleet precedent: meetme uses A (with `time` instrumentation around save/load/push); therobotdrafts uses B. Both are acceptable; **A is the safer default** because it preserves build-once integrity.

## Instrumentation

Wall-clock timers on every step >30s, before optimizing anything:

```yaml
- run: |
    BACKEND_BUILD_START=$(date +%s)
    docker buildx build ... 
    echo "backend build took $(($(date +%s)-BACKEND_BUILD_START))s" >> $GITHUB_STEP_SUMMARY
```

Fleet precedent: therobotdrafts embeds `BACKEND_BUILD_START` / `FRONTEND_BUILD_START` timers reporting into `$GITHUB_STEP_SUMMARY`. Every optimization claim in this skill was verified against such timers — keep the habit.

## Concurrency & loop prevention

- `concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: true }` — push bursts don't queue; only the latest commit of a ref runs.
- Nightly/full-regression workflows get their **own** group (`nightly-` prefix) so they never cancel each other or collide with CI.
- Bot deploy commits must carry `[skip ci]` or the bump triggers a new CI run → a new bump → an infinite loop.
- Bot push hygiene: `git pull --rebase` before pushing (concurrent automation re-pins and rewinds main in this fleet) and a `git diff --cached --quiet` no-op guard (don't commit when the tag didn't change).

## PR runs vs main runs

- PRs: tests + build + smoke. Never push, never bump. Guard push/bump with `if: github.ref == 'refs/heads/main'`.
- main: full graph including push + bump.
- No path filters by default — the fleet keeps pipelines simple over trigger-gaming; revisit only if a repo genuinely has disjoint backend/frontend change domains.

## Workflow dispatch escape hatch

Add a `workflow_dispatch`-triggered `test-full` job (non-blocking, own concurrency group) for on-demand full regression — pre-release verification, flake triage, nightly backfill. Fleet precedent: therobotdrafts.

## Sizing the critical path

A healthy fleet product pipeline looks like:

| Segment | Budget |
|---|---|
| test-backend (smoke) | < 90s |
| test-web (smoke/typecheck) | < 60s |
| build (warm cache) | < 3 min |
| smoke boot probe | < 2 min total (60×1s poll contract) |
| push | < 1 min |
| bump-chart | seconds |

Push-to-deploy-target: **~5 minutes**. If your pipeline is 2× that, run Workflow A (audit) from the agent playbook.
