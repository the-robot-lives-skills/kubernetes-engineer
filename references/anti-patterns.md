# Anti-Patterns

The failure catalog. Each entry: the pattern, why it fails, the correct form. All earned from real fleet incidents.

## Gate violations

### Push before the gate
`push` job without `needs: [test-*, smoke]` (or conditioned only on branch). Images land in the registry before tests conclude; a red test run has already shipped. **Fix**: gate is structural — `needs:` on push, not advisory.

### Hand-edited chart tags / workstation helm-upgrade for release
Desyncs cluster from repo; ArgoCD then fights the drift or silently reverts. **Fix**: the only writer of `values.yaml` image tags in the release path is the CI bot.

### Deploy commits without `[skip ci]`
The bot's bump commit re-triggers CI on the exact sha it just deployed. That run is pure redundancy — and worse, a configured no-op or retry step can turn it into a bump/re-run loop. **Fix**: bot commits always carry `[skip ci]`, so the deploy commit never re-enters the pipeline.

### No no-op guard on the bot commit
A redundant push of an unchanged tag fails or creates empty commits. **Fix**: `git diff --cached --quiet || git commit`.

### Human bot credentials
Deploy bumps authored from a personal token break attribution, audits, and rotate badly. **Fix**: per-repo bot identity (`<repo>-ci`).

## Cache anti-patterns

### `COPY . .` before dependency fetch
Any source edit invalidates the deps layers → full `deps.get` + `deps.compile` every build. **Fix**: mutability ladder — manifests first, source last-but-one.

### Full-cache break on lockfile change (missing `restore-keys`)
Exact-key-only caches mean a one-line `mix.lock` bump re-downloads the whole tree. **Fix**: `restore-keys: <prefix>-` fallback + delta fetch.

### Cache mounts for build outputs
`--mount=type=cache` on `deps/`, `_build/`, `mix compile` outputs: BuildKit GC **prunes the mount** while the consuming layer stays cached → "dependency is not available" dead states that mimic flakiness. **Fix**: cache mounts only for re-downloadable data (hex, rebar3, `.npm`, `.next/cache`); outputs live in layers.

### Shared buildx scope across images
Backend and frontend fighting over one scope = mutual eviction, worst-case misses. **Fix**: `scope=backend` / `scope=frontend`.

### cache-to on the rebuild-at-push stage
A push-stage build with different args writing the same scope **poisons** it for the build stage. **Fix**: push-stage rebuilds use read-only `cache-from`, no `cache-to`.

### Implicit compile inside the first consuming step
Test step pays the full `mix compile` (~3m45s measured) and caches nothing usable. **Fix**: explicit cached `MIX_ENV=test mix compile` warm step.

## Parallelism anti-patterns

### `build needs: test`
The most common slow-pipeline shape. Adds the entire image build to the critical path and weakens nothing (the gate is at push). **Fix**: build from t=0; gate push.

### Serial steps where sibling jobs would parallelize
Multi-image builds inside one job run serially on one runner. **Fix**: sibling jobs → parallel runners.

### Everything on the top of the hour
Nightly at `0 6 * * *` queues behind the planet's crons. **Fix**: `33 6 * * *`.

## Tiering anti-patterns

### Full regression as the merge gate
Every push pays the whole suite; urgency pressure then produces gate bypasses. **Fix**: smoke tier gates, full runs async.

### Widening the smoke tier to "just a few more tests"
Each addition is small; the gate's <2min contract erodes until it's a slow full suite again. **Fix**: additions go to nightly; fix gate speed, never widen coverage.

### Tiers sharing a DB/partition without partitioning
`ci` and `nightly` runs colliding on shared infrastructure → flaky cross-tier failures. **Fix**: `MIX_TEST_PARTITION` (or equivalent) per tier.

### Deleting slow tests instead of tiering them
Confidence silently lost. **Fix**: `:acceptance` tag + nightly; nothing deleted.

## Environment anti-patterns

### QEMU-built native binary stages
swc/next/OTP-JIT native code SIGBUS or miscompiles under emulation; also 5–20× slower. **Fix**: `$BUILDPLATFORM` pin for deps/build stages; `+JMsingle true` for OTP 28.

### Missing-secret failures discovered mid-install
`NPM_TOKEN` absent → cryptic 401 ten minutes in. **Fix**: explicit fail-fast guard at job start.

### No concurrency group
Push bursts queue N runs of N-1 obsolete commits. **Fix**: `ci-${{ github.ref }}` + `cancel-in-progress`; nightly gets its own group.

### Optimizing without timers
"Should be faster now" is not a result; cache and parallelism changes get judged by vibes and regress unnoticed. **Fix**: instrument first, verify with two consecutive runs.
