# Deploy Tiering & Gates

Two independent gate systems: **test tiers** (what confidence blocks a merge) and **deploy gates** (what promotes an image to the cluster). Both are tiered; neither is optional.

## Test tiers

| Tier | What runs | Where | Contract | Blocking? |
|---|---|---|---|---|
| **smoke** | Hermetic fast subset (~20 files in a fleet repo) | merge CI | `<2min`, no network/SSO/bcrypt-heavy paths, fully deterministic | **Yes — the only merge gate** |
| **full regression** | Everything incl. `:acceptance` | nightly cron **or** `workflow_dispatch` | async, alert-and-triage | No |
| **deploy smoke** | Boot the built image vs ephemeral pg/redis, poll `/health` | CI between build and push | `/health` 200 within 60×1s; boot `<2min` | Yes — blocks push |
| **post-deploy cypress/e2e** | Deliberately NOT in CI (needs live Authentik) | manual / future work | — | — |

### Tag scheme (Elixir/ExUnit pattern)

```elixir
# test_helper.exs — full/nightly runs: exclude the acceptance tier (smoke
# tests are tagged :smoke, not "not-smoke", so no smoke entry belongs here)
ExUnit.configure(exclude: [:acceptance])
```

- `@tag :smoke` — fast, hermetic; the gate: `mix test --only smoke`
- `@tag :acceptance` — bcrypt-heavy / slow; full runs only, **never** in smoke
- Partition environments: `MIX_TEST_PARTITION=ci` vs `=nightly` so tiers never collide on shared DBs.

### Cron hygiene

Nightly off the `:00` mark (`33 6 * * *` precedent) — top-of-hour is when everyone's cron fires and runner queues spike. Own concurrency group; ungated by design ("alert + triage, never blocks deploys").

## Tiering a legacy suite

1. **Inventory**: classify every test by runtime + hermeticity (DB? network? live SSO? bcrypt cost? sleeps?).
2. **Select the gate subset**: pure-unit + fast-integration, target < 2 min wall. In fleet repos this was ~20 hermetic files (auth/token + entitlement critical paths for meetme; smoke tag scheme for drafts).
3. **Tag, don't delete**: move everything else behind `:acceptance`. Nothing is lost — it runs nightly.
4. **Wire**: CI runs `--only smoke`; nightly runs full with its own partition + concurrency group.
5. **Document the contract** in the workflow header so the next engineer doesn't "fix" the gate by widening it.

If the smoke gate itself is slow, fix the gate (cache-warm compile, parallel ExUnit) — never widen what it covers.

## Git-driven release flow

**Release path is git only.** Forbidden: hand-editing helm `values.yaml` image tags, workstation `helm-upgrade`, `deploy-service`, `docker-build --push` to ship.

```
merge to main (product repo)
  → CI gate passes (smoke tiers + image smoke)
  → push job: sha-tagged images → registry
  → bump-chart job: CI bot seds sha-<sha> into app/helm/*/values.yaml,
      commits "ci: deploy sha-XXX [skip ci]", git pull --rebase, pushes
  → ArgoCD auto-sync (reads product repo main)
  → cluster rolls
```

### bump-chart job requirements

- **Bot identity**: dedicated bot user per repo (`meetme-ci`, `therobotdrafts-ci`, `ci@noizu.com`), its own credentials — never a human's token.
- **Atomic no-op guard**: `git diff --cached --quiet || git commit …` — a redundant push of an unchanged tag is a pipeline bug.
- **Rebase before push**: concurrent automation (fleet memory: background jobs re-pin submodules/rewind main) makes stale-HEAD pushes fail.
- **`[skip ci]` on the commit** — without it: bump → CI → bump → loop.

### ArgoCD side

- Auto-sync enabled on the product app; it reads the **product remote's main**, not the monorepo gitlink.
- Monorepo gitlink bumps are checkout hygiene, not deploys — updating the gitlink does NOT deploy anything.
- ArgoCD app manifests may be manual `kubectl apply` in this fleet — verify the app exists and auto-sync is on when standing up a new product.
- Never work around sync failures with kubectl/helm; fix repo state and let Argo converge.

## What gates what — summary

| Event | Gate | Tier |
|---|---|---|
| PR opened/updated | smoke test tiers + build + image smoke | smoke |
| merge to main | same, then push + bump-chart | smoke |
| nightly | full regression, alert-and-triage | full |
| pre-release spot check | `workflow_dispatch` full job | full |
| cluster rollout | ArgoCD auto-sync from product main | — |
