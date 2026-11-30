# Authentik OIDC Wiring Checklist — <app>

Fill during Lane 3. Every unchecked box is a known outage mode.

## Pre-flight
- [ ] App is scaffold-current on auth surface (drift-audit auth rows pass)
- [ ] Domain + issuer slug decided: `https://auth.derobot.is/application/o/<slug>`

## Authentik
- [ ] Provider: `client_type=confidential`, `issuer_mode=per_provider`, `sub_mode=hashed_user_id`
- [ ] Redirect URI is exactly `https://<domain>/auth/oidc/callback`
- [ ] Application bound to provider, slug matches issuer
- [ ] All API mutations used PATCH (never PUT)

## Secrets
- [ ] dc paths set: `services apps.<app>_oidc_client_id` / `_secret` (with `--yes`)
- [ ] `.infisical-secrets.yaml`: entries in `/platform/authentik` section
- [ ] `.infisical-secrets.yaml`: entries in `/apps/<app>` section (same dc paths)
- [ ] Groups: `<app>-auth: [platform-authentik, <app>]` present
- [ ] `<app>` listed in `apps:` group
- [ ] NO `override:` lines on OIDC entries
- [ ] `infisical-populate-secrets` run
- [ ] `dc compare` → MATCH for both keys (not "non-empty"; watch for 🔒 ciphertext)

## Helm / env
- [ ] values: sso.oidc.issuer, sso.domains, autoApproveDomains, requireInvite
- [ ] `_helpers.tpl` emits: OIDC_ISSUER, OIDC_CLIENT_ID, OIDC_CLIENT_SECRET, OIDC_REDIRECT_URI
- [ ] `_helpers.tpl` emits: FRONTEND_URL (unset = callback 500s on green pod)
- [ ] `_helpers.tpl` emits: SSO_DOMAINS, SSO_AUTO_APPROVE_DOMAINS, SSO_REQUIRE_INVITE
- [ ] client id/secret via secretKeyRef → `<app>-secrets`

## Ingress / TLS
- [ ] `/auth/sso-callback` Exact → frontend, above `/auth` Prefix → backend
- [ ] `/auth/verify`, `/auth/verify-email` carve-outs if app uses them
- [ ] Every host in `rules` AND `tls.hosts` (missing tls host = 526)
- [ ] Correct TLS secret for namespace (`noizu-com-tls` in `apps` ns)

## DB / deploy
- [ ] Liquibase changelogs applied (chart migrate hook is a no-op)
- [ ] Frontend rebuilt if `NEXT_PUBLIC_API_URL` changed
- [ ] Rollout restarted after secret-only changes (old charts don't auto-reload)

## Verification gate (all five)
- [ ] `/api/v1/auth/sso/providers` → 200 listing provider
- [ ] `/auth/oidc` → 302 to auth.derobot.is with `state=` AND `nonce=`
- [ ] client_id sha256 hash-compare: Authentik provider == pod env
- [ ] Token-endpoint probe: no `invalid_client`
- [ ] Browser round-trip lands on frontend with session
