# Hydration Playbook — New App from a Starter Scaffold

Creates `projects/<domain>/app` from `components/start-app` (Elixir/Phoenix +
Next.js) or `components/hologram-start-app` (Elixir/Phoenix + Hologram).

## Scaffolds

| Scaffold | Frontend | Notes |
|---|---|---|
| `components/start-app` | Next.js (`frontend/`) | Primary target. Ships `start-app.tar.gz` consumed by the tooling. |
| `components/hologram-start-app` | Hologram (`assets/`, + `backend/themes/`) | **No tarball, no dedicated scaffold tool** — hydration is manual copy + the same token substitution. Backend/auth code is byte-identical to start-app. |

Everything else under `components/` (styleguide, static-site, uuid-micro,
dropbox-mcp) is not an app scaffold.

## Tooling (`Portfolio/Utilities/source/start-app-scaffold/`)

- `start-app-scaffold` — preferred. Extracts tarball, substitutes tokens,
  writes provenance, generates `.start-app-provision/` (helm-values,
  provision-postgres.sql, provision-valkey.acl, summary.txt); `--execute`
  runs DB/Valkey provisioning directly.
- `init-proj-scaffold` — legacy; extraction + substitution + provenance only.
- `build-start-app-tarball` — rebuild `start-app.tar.gz` after scaffold edits.
  **Run this after any change to `components/start-app/`** or new hydrations
  silently miss the change.
- Docs:
  `Portfolio/Utilities/source/start-app-scaffold/docs/PROJ-HOWTO.md`,
  `PROJ-FAQ.md`, `howto/fix-linux-sed-hydration.md` (same docs dir).

## Invocation

```bash
start-app-scaffold \
  --project-dir example.com --slug example --module Example \
  --app-name "Example" --tagline "Operational dashboard" \
  --site example.com --theme starter
# default target: projects/<project-dir>/app
```

## Token substitution

15 `__TOKEN__` placeholders substituted via perl:

```
__SLUG__  __ELIXIR_MODULE__  __WEB_MODULE__  __OTP_APP__  __OTP_APP_WEB__
__PROJECT_DIR__  __TARGET__  __HELM_MODE__  __HYDRATED_AT__
__DB_NAME__  __DB_NAME_TEST__  __FRONTEND_NAME__  __HOST_PORT__
__SOURCE_TEMPLATE__  __TARBALL_PATH__  __TARBALL_MD5__
```

Scaffold identity `Starter` / `StarterWeb` / `:starter` is renamed to the
project module. **Post-hydration gate:** grep the target for `__` tokens and
for `Starter` remnants — zero hits or the hydration is incomplete.

## Provenance — `.base-hydration.yaml`

Written to the target at hydration (schema
`noizu.start_app.base_hydration.v1`): source template path, tarball path +
**md5 fingerprint**, tool, timestamp, args, derived names, and a
`start_app_scaffold.applied` flag flipped when provisioning runs. Commit it —
it is what makes Lane 2 updates cheap later.

Only newer apps have it (therobotlearns, timely backend, therobotdrafts
vnext). Absence is normal for older apps — see the update playbook for
identity inference.

## Env & provisioning

- `scripts/gen-env.sh` generates `.env` values (frontend/backend/nginx/SSO/
  app-domain/cookie-domain).
- `NEXT_PUBLIC_API_URL` is **baked at Docker build time** in the Next.js
  frontend. A wrong value fails every client call silently (swallowed by
  `.catch(()=>{})`) and presents as "the SSO button is missing". Set it before
  the first image build, and rebuild the frontend image whenever it changes.
- DB/Valkey: use the generated `provision-postgres.sql` / `provision-valkey.acl`
  or `--execute`. Valkey caution: shared `app-valkey` Redis indices 0–15 are
  all claimed (as of 2026-07); a new consumer needs an explicit plan, not an
  assumed free index.
- Migrations are **Liquibase** (`backend/db/changelog/`), never
  `mix ecto.migrate`. Run via `liquibase-shell` per `.infra-config.yaml`
  `liquibase_targets`.

## Hologram-specific caveats

- Hydrate by copying `components/hologram-start-app` and applying the same
  token substitution by hand (or a temp tarball); verify with the same
  `__TOKEN__`/`Starter` greps.
- The hologram-start-app **Helm chart has known install-blocking defects**
  (fixed downstream in timely, not upstream) — diff against
  `projects/timely.noizu.com` chart usage before first deploy.
- Watch for compile-time `Path.expand(__DIR__)` asset discovery: it resolves
  to the build tree, returns `[]` in a release, and `/health` still 200s.
  Verify asset-dependent pages render in the deployed pod, not just health.

## Deploy wiring

Register the app in `.infra-config.yaml` (`project.projects[].services[]`,
`helm:` stanza, tier, namespace) so `docker-build` / `deploy-service` /
`helm-upgrade` see it. Namespace for `*.noizu.com` apps is `apps` (not
`apps-ns`), and TLS there is `noizu-com-tls` (cloudflare-tls-synced does not
exist in that namespace).

## Post-hydration gate

1. No `__TOKEN__` or stray `Starter`/`starter` identifiers in target
2. `.base-hydration.yaml` present and committed
3. Backend compiles; `mix test` green (note skip counts, not just pass count)
4. Frontend builds with the real `NEXT_PUBLIC_API_URL`
5. Liquibase changelog applies against the provisioned DB
6. `.infra-config.yaml` entry + Helm values exist
7. If SSO is wanted → proceed to the Authentik OIDC playbook (the code is
   already correct; only wiring remains)
