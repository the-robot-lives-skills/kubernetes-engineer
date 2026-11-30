# Container Cache Strategy

How to structure Dockerfiles and build caches so a dependency bump or a source-only change never pays for work it didn't invalidate. Every rule here was earned from fleet pipelines (meetme.noizu.com, therobotdrafts.com).

## The mutability ladder

Order everything — Dockerfile layers, cache scopes, GHA caches — by **how often the input changes**. Slowest-changing, most-reusable work goes first:

```
base image  →  OS/toolchain apt  →  dependency manifests (mix.exs mix.lock / package-lock.json)
→  dependency fetch+compile  →  config (config.exs, prod.exs)  →  app source  →  runtime config LAST  →  release
```

Any line that copies a frequently-changing file above expensive work breaks everything below it. The classic crime: `COPY . .` before `mix deps.get`.

**Stack-agnostic layering rule.** Whatever the stack, the order is the same: copy the **dependency manifest(s)** (lockfiles) first and run the dep fetch/compile against them, then compile-time **config**, then **source**, with **build outputs** produced from the last source layer and **runtime-only config** injected last so it never invalidates compilation. The two templates below (Elixir, Next.js) are concrete instances of this rule, not alternatives to it — port the ordering, not the commands.

## Layering template (Elixir backend)

```dockerfile
FROM elixir:1.19.5-otp-28-slim AS build
# QEMU/Rosetta OTP-28 JIT safety (see fleet-conventions)
ENV ERL_AFLAGS="+JMsingle true +S 2:2"

WORKDIR /app
# 1. Manifests only — invalidates on version bumps, nothing else
COPY mix.exs mix.lock ./
RUN mix deps.get --only prod

# 2. Compile config before deps so config changes don't refetch
COPY config/config.exs config/prod.exs ./config/
RUN mix deps.compile

# 3. App source — cheapest thing to recompile sits last-but-one
COPY lib ./lib
COPY priv ./priv
RUN mix compile

# 4. Runtime config LAST: runtime.exs changes must NOT recompile
COPY config/runtime.exs ./config/runtime.exs
RUN mix release

# 5. Slim production stage, non-root, healthcheck
FROM elixir:1.19.5-otp-28-slim AS production
RUN useradd -m nobody 2>/dev/null || true
COPY --from=build /app/_build/prod/rel/app /app
USER nobody
HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1
```

## Layering template (Next.js frontend — 3 stages)

```dockerfile
# deps → build → production (standalone output)
# Pin deps/build to $BUILDPLATFORM: swc/native binaries SIGBUS under QEMU,
# and native-arch deps stages are dramatically faster. See fleet-conventions.
FROM --platform=$BUILDPLATFORM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM --platform=$BUILDPLATFORM node:22-slim AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:22-slim AS production
WORKDIR /app
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
```

Known footnotes: standalone file-tracing may need a `src/config` copy workaround; disable Cypress binary install in build stages (it is a test-only dep).

## Buildx / GHA cache scoping

- **One scope per image.** `cache-from: type=gha,scope=backend` / `cache-to: type=gha,scope=backend,mode=max`, separately for `frontend`. Shared scopes cause cross-contamination and worst-case misses.
- `mode=max` on the cache-to side so intermediate layers (deps stages) persist, not just the final image.
- **Rebuild-at-push pattern:** the push job may rebuild from warm cache instead of transferring artifacts — use read-only `cache-from` with **no** `cache-to` (a push-stage cache-to with different build args poisons scopes). Tradeoff vs artifact transfer: see `pipeline-tuning.md`.
- Registry-cache variant (`type=registry,ref=…,mode=max`) when artifact transfer and GHA cache are both unsuitable (self-hosted runners, cross-repo builds).

## Dependency caches (outside Docker)

| Cache | Key | Fallback |
|---|---|---|
| mix `deps` + `_build` | `${{ runner.os }}-mix-${{ hashFiles('mix.lock') }}` | `restore-keys: ${{ runner.os }}-mix-` |
| npm | `setup-node` builtin (`cache: npm`), keyed on `package-lock.json` | — |
| Liquibase CLI tarball | `liquibase-<version>` pinned, skip download on hit | — (or use the `liquibase/liquibase` docker image and skip the JVM entirely) |

**The `restore-keys` prefix fallback is the anti-full-break mechanism**: when `mix.lock` changes, the exact key misses, but the prefix restores the previous tree and `mix deps.get` only fetches the delta. Without it, every dep bump is a full re-download.

## Cache mounts vs layers — the load-bearing rule

BuildKit cache mounts (`--mount=type=cache`) are for **re-downloadable data only**: hex packages, rebar3 cache, `.npm`, `.next/cache`. **Dependency trees and build outputs that the image needs (`deps/`, `_build/`, compiled artifacts) must live in layers.**

Root cause (measured in a fleet repo): a cache-mounted `deps` dir gets **pruned** by BuildKit GC while the layer that `COPY`'d it stays cached — the release then fails with "dependency is not available" dead states that look like flaky builds.

Mount hygiene: scope per arch (`id=hex-${TARGETARCH}`) and `sharing=locked` to serialize concurrent builds sharing the mount.

## Pre-warming outputs into cache

Implicit compilation inside the *first* step that needs it lands nothing in cache and eats the full compile on every run. Measured cost: **3m45s** in a fleet repo. Fix: an explicit `MIX_ENV=test mix compile` step (cached) before `mix test`, so `_build/test` is restored, not rebuilt.

## Diagnosing cache misses

1. GHA run → expand the build step → buildx prints `cache not found` / restored size per scope. A `0B` restore is a miss; record the scope.
2. Compare layer RUN durations between two runs of the same commit — any layer re-executing with unchanged inputs is an ordering bug above it.
3. Check what changed between the cached and current commit: if only `lib/**` changed and the deps layers re-ran, a manifest or config copy moved above them.
4. After any fix: two consecutive runs, report per-scope hit/miss and step deltas. Cache fixes are only real when measured.
