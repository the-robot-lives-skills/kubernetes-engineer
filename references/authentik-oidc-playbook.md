# Authentik OIDC Playbook — Wiring SSO for a Scaffold App

Condensed operational chain. **Canonical, always-current runbook:
`docs/authentik-oidc-setup.md`** (repo root) — read it for full curl payloads
and edge cases; this playbook is the map, that doc is the territory.
Security background: `docs/oidc-remediation-2026-07-27.md`.

Precondition: the app is scaffold-current (Lane 2 if not). For such apps this
is **configuration only** — no code changes. Reference implementations:
`projects/therobotknows.com/app/backend` (most-fixed fork) and
`components/start-app/backend` (cleanest copy).

## The login round-trip (know it before touching anything)

```
browser → /auth/oidc            (BACKEND)  → 302 to auth.derobot.is
authentik → /auth/oidc/callback (BACKEND)  → code exchange, state/nonce checks
backend  → 302 to /auth/sso-callback (FRONTEND) → session set, user lands
```

## Step 1 — Authentik provider + application

Authentik: `https://auth.derobot.is` (2025.6.0). API token:
`dc get services design.authentik_api_token --raw` (capture into a var, never
echo).

- Provider: `client_type: confidential`, `issuer_mode: per_provider`,
  `sub_mode: hashed_user_id`
- Redirect URI: `https://<DOMAIN>/auth/oidc/callback` — **not** `/auth/callback`
- **PATCH, never PUT** — PUT nulls shared `authorization_flow` /
  `signing_key` / `property_mappings` and breaks every other app on the
  instance
- Issuer the app will use: `https://auth.derobot.is/application/o/<slug>`

## Step 2 — Secrets: dc → Infisical → k8s

Naming convention:

| Layer | Name |
|---|---|
| k8s/Infisical key | `<APP>_OIDC_CLIENT_ID`, `<APP>_OIDC_CLIENT_SECRET` |
| dc path | `services apps.<app>_oidc_client_id` / `_secret` |
| Infisical paths | **BOTH** `/platform/authentik` **AND** `/apps/<app>` |

`.infisical-secrets.yaml` requirements:
- Entries in both sections, sourcing the **same dc paths**
- Groups at top of file: `<app>-auth: [platform-authentik, <app>]` and `<app>`
  added to `apps:` — missing either group makes populate **silently skip**
- **No `override:` lines for OIDC creds** — stale exported env vars have
  re-pushed old secrets and taken apps down repeatedly (see
  `ee1c843b96d`); keep `dc:` only
- `dc config set` headless needs `--yes` (else it answers N and exits 0);
  verify with `dc compare <subject> <path> --to "infisical:///apps/<app>/<KEY>"`
  — never with "value is non-empty" (populate can push the 🔒 ciphertext)

Then `infisical-populate-secrets` for the app's group. Operator resync is
120s; older charts lack the secret-reload annotation, so
`kubectl rollout restart` after secret changes.

## Step 3 — Backend env (via Helm)

`_helpers.tpl` must emit; values.yaml must set:

| Env var | Meaning |
|---|---|
| `OIDC_ISSUER` | `https://auth.derobot.is/application/o/<slug>` (app appends `/.well-known/openid-configuration`) |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | from `<app>-secrets` via secretKeyRef; **CLIENT_ID gates the whole OIDC config block** — absent = OIDC silently disabled |
| `OIDC_REDIRECT_URI` | defaults to `https://<host>/auth/oidc/callback` |
| `FRONTEND_URL` | post-callback redirect target; **unset = 500 on every callback** while pod stays green |
| `SSO_DOMAINS` | `domain=provider;domain=provider` — fail-closed; empty = no SSO for anyone |
| `SSO_AUTO_APPROVE_DOMAINS` | comma list landing users as `:active` |
| `SSO_REQUIRE_INVITE` | `"true"` rejects unknown emails |

(`TOKEN_STORE` is codefre.sh-specific, not a fleet OIDC requirement.)

## Step 4 — Ingress ordering

Carve-outs must sit physically above the `/auth` Prefix rule:

```yaml
- path: /auth/verify        # Exact  → frontend
- path: /auth/verify-email  # Exact  → frontend
- path: /auth/sso-callback  # Exact  → frontend   ← the critical one
- path: /api                # Prefix → backend
- path: /health             # Exact  → backend
- path: /auth               # Prefix → backend
- path: /sso                # Prefix → backend
- path: /                   # Prefix → frontend
```

If `/auth/sso-callback` falls through to the backend, the user completes the
Authentik flow and lands on a backend 404 holding a valid session they can't
see. Every host must appear in both `rules` **and** `tls.hosts` — a host
missing from tls gets the controller's default cert → Cloudflare 526.

## Step 5 — DB, deploy

- Schema via **Liquibase** (`liquibase-shell`); the chart's migrate hook is a
  no-op.
- Frontend rebuild if `NEXT_PUBLIC_API_URL` changed (baked at build time) —
  happens automatically on CI image rebuild.
- **Deploy = `git push origin main` on the product remote.** GHA builds `sha-*`
  images and commits helm tag bumps; ArgoCD (`targetRevision: main`) syncs.
  Do **not** hand-edit helm tags or run `deploy-service` / `helm-upgrade`.

## Step 6 — Verification & Triage (never skip)

Green pod / discovery-doc 200 / a 302 prove almost nothing. Gate on:

1. `GET /api/v1/auth/sso/providers` → 200 listing the provider
2. `GET /auth/oidc` → 302 whose Location is `auth.derobot.is/...` and whose
   query contains `state=` and `nonce=`
3. **Hash-compare client_id**: sha256 of the value in the Authentik provider
   vs sha256 of what the pod actually has — catches stale-secret outages
   without exposing values
4. Token-endpoint probe (runbook §9): a direct `/token` call distinguishes
   `invalid_client` (stale id/secret) from redirect_uri mismatch from code
   drift, no browser needed
5. Full browser round-trip lands on the frontend, session set

Triage shortcuts:
- `invalid_client` at token endpoint → stale client_id/secret in k8s (step 2)
- Callback 500, pod green → `FRONTEND_URL` unset, or castore missing (drift)
- Lands on backend 404 post-auth → ingress carve-out (step 4)
- SSO button absent in UI → frontend `NEXT_PUBLIC_API_URL` baked wrong, or
  `SSO_DOMAINS` empty
- 526 → host missing from ingress rules/tls, not DNS
- Transient `state_mismatch` during rolling deploy → self-clears; not a bug
