# Fleet Conventions (Noizu)

Fleet-specific constants and rules that pipeline work in this org must respect. General principles live in the sibling references; this file is the "when working in a Noizu product repo" overlay.

## Registry & images

- Registry: **`ops.noizu.com`**. Image tags are `sha-<short-sha>` (plus branch tags where used); never `latest` for deploys.
- Nothing lands in the registry pre-gate — the push job is downstream of test + smoke jobs.
- `@noizu/*` npm packages come from **`npm.noizu.com`** via `NPM_TOKEN` secret; fail fast with an explicit error if the secret is missing rather than failing obscurely mid-install.

## CI bot identities

- One bot per product repo (`meetme-ci`, `therobotdrafts-ci`, email `ci@noizu.com`), with its own credentials.
- Bot commit shape: `ci: deploy sha-XXX [skip ci]`.
- dc registry creds can be STALE on workstations — **keychain is truth** for local credential issues; CI secrets are separate.

## Deploy topology

- ArgoCD runs in the `infra` namespace; product apps auto-sync from the **product remote's main**.
- Monorepo (`trl-infra`) gitlink bumps = checkout hygiene only. They do not deploy.
- ArgoCD app manifests (`argocd/apps/*.yaml`) may need manual `kubectl apply` — verify app existence + auto-sync when onboarding a product.
- Historically `deploy_key_policy=disabled` broke org-moved repos (ArgoCD outage) — if Argo can't see a repo after an org move, check that setting.

## OTP/Elixir specifics

- `erlang:elixir-…-otp-28-slim` base; **`ERL_AFLAGS="+JMsingle true"`** — OTP 28 JIT is broken under QEMU/Rosetta with default `+J` flags.
- `+S 2:2` scheduler pinning in builds for QEMU safety.
- `MIX_TEST_PARTITION` to separate `ci` vs `nightly` environments sharing DB infrastructure.
- Liquibase: prefer the `liquibase/liquibase` docker image over installing the JVM CLI in CI; if installing, cache the tarball keyed on pinned version.

## Node/frontend specifics

- Multi-arch builds: pin deps/build stages to `$BUILDPLATFORM` — native swc/next binaries SIGBUS under QEMU emulation (and QEMU is 5–20× slower anyway). Production stage carries target arch.
- Next.js standalone output; disable Cypress binary install in build stages.
- Known variants: `Dockerfile.binplace` (cross-arch binplace build when QEMU segfaults V8); `src/config` copy workaround for standalone file-tracing.

## Secrets & config

- Secrets flow: dc/direnv-config → Infisical → InfisicalSecret CRDs → k8s Secrets → charts. CI should never need to know values, only secret **names**.
- `dc` commands require repo-root cwd; `dc get <subject> <path> --reveal --raw` for capture-to-var (never echo).
- Workstation deploy tooling (`helm-upgrade`, `deploy-service`, `docker-build --push`) is dev/debug only — never the release path.

## Repo hygiene in automation

- Background automation in this fleet re-pins submodules and can rewind main: bot pushes must `git pull --rebase` first; scripts should guard `HEAD` before mutating.
- `[skip ci]` on bot commits (loop prevention).
- Monorepo submodule work happens in the submodule's own git; monorepo gitlink bumps are separate follow-up commits.

## Named precedents (pointers, not copies)

| Repo | What to copy it for |
|---|---|
| `Portfolio/WebApps/Product/meetme.noizu.com` (`.github/workflows/ci.yml`, `nightly.yml`) | 6-job artifact-transfer pipeline, critical-subset gate, nightly cron |
| `Portfolio/WebApps/Developer/therobotdrafts.com` (`.github/workflows/ci.yml`) | cache-warm rebuild-at-push variant, timers everywhere, `:smoke`/`:acceptance` tags, `workflow_dispatch` full job |
| `Portfolio/Entertainment/Games/bladeofeternity.com` | the template both of the above derived from |
