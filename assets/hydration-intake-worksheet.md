# Hydration Intake Worksheet

Collect before running `start-app-scaffold`. Derived values are computed by
the tool but confirm the operator agrees with them.

## Required

| Field | Flag | Example | Value |
|---|---|---|---|
| Project dir / domain | `--project-dir` | `example.com` | |
| Slug (lowercase) | `--slug` | `example` | |
| Elixir module (PascalCase) | `--module` | `Example` | |
| App display name | `--app-name` | `Example` | |
| Tagline | `--tagline` | `Operational dashboard` | |
| Site host | `--site` | `example.com` | |
| Theme | `--theme` | `starter` | |
| Scaffold | n/a | `start-app` \| `hologram-start-app` | |

## Derived (confirm)

| Field | Derivation | Value |
|---|---|---|
| Web module | `<Module>Web` | |
| otp_app | `:<slug>` | |
| DB name / test DB | from slug | |
| Target path | `projects/<project-dir>/app` | |

## Deployment decisions (needed before first deploy)

| Question | Answer |
|---|---|
| Namespace (`apps` for *.noizu.com) | |
| Tier in `.infra-config.yaml` | |
| TLS secret (`noizu-com-tls` in apps ns; per-domain cert otherwise) | |
| `NEXT_PUBLIC_API_URL` (baked at build!) | |
| Valkey: which Redis/index? (shared app-valkey 0–15 exhausted) | |
| Postgres: which shared instance / new DB name | |
| SSO wanted at launch? (→ Authentik OIDC playbook) | |
| SSO_DOMAINS policy (fail-closed — empty means nobody) | |
