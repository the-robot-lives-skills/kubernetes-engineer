# Worked Example — Wiring Authentik OIDC for `exampleapp.noizu.com`

Scenario: `projects/exampleapp.noizu.com/app` was hydrated from start-app last
month (has `.base-hydration.yaml`). Operator asks: "hook up Authentik login
for exampleapp".

## 1. Preflight (Workflow 3, step 1)

Delegated a tasker to run the auth rows of the drift-audit checklist:

- `mix.exs` has `{:castore, "~> 1.0"}` ✅ (scaffold-current)
- `sso_controller.ex` has state/nonce (`put_session(:sso_state, ...)`,
  `secure_compare`) ✅
- `sso_domains.ex` present ✅

Scaffold-current → pure configuration from here.

## 2. Authentik provider + application

```bash
TOKEN=$(dc get services design.authentik_api_token --raw 2>/dev/null)
# POST provider: client_type=confidential, issuer_mode=per_provider,
#   sub_mode=hashed_user_id,
#   redirect_uris=["https://exampleapp.noizu.com/auth/oidc/callback"]
# POST application bound to the provider, slug "exampleapp"
# Any later fix: PATCH the provider — never PUT
```

Issuer for the app: `https://auth.derobot.is/application/o/exampleapp`.

## 3. Secrets

```bash
dc config set services apps.exampleapp_oidc_client_id     --value "$CID" --yes
dc config set services apps.exampleapp_oidc_client_secret --value "$CSEC" --yes
```

`.infisical-secrets.yaml` edits (three places):

```yaml
groups:
  exampleapp-auth: [platform-authentik, exampleapp]
  apps: [..., exampleapp]

# under /platform/authentik section:
  EXAMPLEAPP_OIDC_CLIENT_ID:     { dc: "services apps.exampleapp_oidc_client_id" }
  EXAMPLEAPP_OIDC_CLIENT_SECRET: { dc: "services apps.exampleapp_oidc_client_secret" }

# under /apps/exampleapp section: same two entries, same dc paths
```

No `override:` lines. Then:

```bash
infisical-populate-secrets   # exampleapp-auth group
dc compare services apps.exampleapp_oidc_client_id \
  --to "infisical:///apps/exampleapp/EXAMPLEAPP_OIDC_CLIENT_ID"   # → MATCH
```

## 4. Helm values

```yaml
sso:
  oidc:
    issuer: https://auth.derobot.is/application/o/exampleapp
  domains: "noizu.com=oidc"
  autoApproveDomains: "noizu.com"
  requireInvite: "false"
frontendUrl: https://exampleapp.noizu.com
```

Confirmed `_helpers.tpl` emits `OIDC_ISSUER/CLIENT_ID/CLIENT_SECRET/
REDIRECT_URI`, `FRONTEND_URL`, `SSO_DOMAINS`, `SSO_AUTO_APPROVE_DOMAINS`,
`SSO_REQUIRE_INVITE` (client id/secret via secretKeyRef →
`exampleapp-secrets`).

## 5. Ingress

Added `/auth/sso-callback` (Exact → frontend) above `/auth` (Prefix →
backend); host present in both `rules` and `tls.hosts` with `noizu-com-tls`
(apps namespace — cloudflare-tls-synced does not exist there).

## 6. Deploy + verify

Deploy = git, per the release policy (authentik-oidc-playbook Step 5): the
values/secrets config changes were merged to the app repo's `main` and
pushed; GitHub Actions built/pushed the `sha-*` image, CI committed the helm
tag bump, and ArgoCD auto-synced the chart. No manual `helm-upgrade` /
`deploy-service` — watched the Actions run instead.

Verification gate (all five, delegated to a tasker, statuses only):

| Check | Result |
|---|---|
| `/api/v1/auth/sso/providers` 200 w/ oidc | ✅ |
| `/auth/oidc` 302 → auth.derobot.is with `state=` & `nonce=` | ✅ |
| client_id sha256: Authentik vs pod env | ✅ match |
| token-endpoint probe | ✅ no `invalid_client` |
| Browser round-trip lands on frontend, session set | ✅ |

## What went wrong on the first pass (deliberately kept)

First verification: check 2 returned a 302 **without** `state=` — the pod was
running an image from before the app's last merge. The deployed tag was three
versions old: the config push had landed but the Actions run had failed at
the image-build step, so the CI helm-tag bump never happened and Argo kept
serving the old chart (known half-run shape: repo says new, cluster says
old). Recovered by re-running the failed workflow — tag bump committed,
ArgoCD synced — then re-ran the gate, all green.

Lesson: the gate caught in one probe what "pod is green" would have hidden
for days.
