# Scaffold Drift Audit — <app>

Run per app (pre/post merge). For each row check **all three sites**:
backend on disk, frontend on disk, and the deployed image tag — a fork can
be fixed on disk yet stale in the registry.

## Auth surface (blocking for SSO work)

| Check | Where | Pass criteria | Result |
|---|---|---|---|
| Explicit castore dep | `backend/mix.exs` | `{:castore, "~> 1.0"}` present (mix.lock `optional: true` alone = FAIL) | |
| OIDC state/nonce | `sso_controller.ex` | `put_session(:sso_state/:sso_nonce)`, `secure_compare`, session cleared on both paths | |
| openid_connect arity | `sso_controller.ex` vs mix.lock | 1.0.x API used with 1.0.x resolved; if fixing arity, state/nonce lands in SAME change | |
| `:sso_session` pipeline | `router.ex` | present, `max_age: 900` | |
| SSODomains gate | `auth/sso_domains.ex` | present, fail-closed | |
| Entity.ref unwrap | `auth/sso.ex` | `provider_ref/1` defensive unwrap | |
| Provider row seeding | `auth/sso.ex` | `ensure_provider_row/1` upsert | |

## General scaffold defects

| Check | Where | Pass criteria | Result |
|---|---|---|---|
| `{:ok,_}` fan-out staleness | repo/entity layers | matches current scaffold pattern | |
| Versioned repo `create/3` shadowing | repo modules | matches scaffold | |
| `Ecto.UUID.cast` slug guard | lookup helpers | `byte_size == 36` guard before cast | |
| Compile-time `Path.expand(__DIR__)` | asset discovery | none in module attrs (breaks in releases) | |
| Provenance | app root | `.base-hydration.yaml` present (write one if merging) | |

## Frontend

| Check | Where | Pass criteria | Result |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | build config / image | resolves to a live host (baked at build) | |
| sso-callback page | `src/app/auth/sso-callback/` | present, calls `ssoExchange` | |
| Unlayered styleguide reset | global CSS imports | @noizu/styleguide import not zeroing Tailwind spacing | |

## Deployment

| Check | Pass criteria | Result |
|---|---|---|
| Deployed image tag == latest built | registry vs values.yaml | |
| Ingress carve-out ordering | `/auth/sso-callback` above `/auth` | |
| Hosts in rules AND tls.hosts | all of them | |
