---
name: app-hydrator
description: >-
  Hydrate new portfolio apps from the components/ starter scaffolds (start-app
  Elixir+Next.js, hologram-start-app), pull scaffold updates into
  already-hydrated apps, audit fleet drift, and wire Authentik OIDC SSO
  end-to-end (Authentik provider, dc/Infisical secrets, Helm env, ingress,
  verification).
extended_description: >
  Use this skill when the user wants to create a new app from start-app or
  hologram-start-app, standardize an existing portfolio app against the current
  scaffold, run llm-merge-start-app, audit apps for known scaffold drift
  (castore, state/nonce, {:ok,_} fan-out, Entity.ref unwrap), or hook up /
  repair Authentik OIDC authentication for any app on the cluster — even if
  they say "add SSO", "set up login", "new project from the starter", or
  "bring this app up to date with the scaffold". Also trigger on:
  init-proj-scaffold, start-app-scaffold, .base-hydration.yaml,
  llm-merge-start-app, OIDC_CLIENT_ID, sso_domains, auth.derobot.is,
  authentik provider, /auth/oidc/callback, sso-callback ingress carve-out.
  NOT for: deploying Authentik itself (terraform/kubernetes/infra-services),
  general Helm/deploy work with no scaffold or auth angle (use deploy-service
  directly), or non-scaffold apps with bespoke auth.
ch-description: >-
  從 components/ 起始鷹架（start-app Elixir+Next.js、hologram-start-app）孵化新的
  作品集應用程式、將鷹架更新合併回既有應用、稽核整個艦隊的漂移，並端到端串接
  Authentik OIDC SSO（Authentik provider、dc/Infisical 秘密、Helm 環境變數、
  ingress、驗證）。
---

# App Hydrator

Hydrate, standardize, and update Noizu portfolio apps from the `components/`
starter scaffolds — with first-class support for wiring Authentik OIDC SSO.

## Overview

- **Hydrate** — create a new app under `projects/<domain>/app` from
  `components/start-app` (Elixir/Phoenix + Next.js) or
  `components/hologram-start-app` (Elixir/Phoenix + Hologram frontend) using
  `start-app-scaffold` / `init-proj-scaffold` token substitution.
- **Standardize / update** — pull current scaffold improvements into an
  already-hydrated app via `llm-merge-start-app`'s staged three-way merge,
  including apps with no `.base-hydration.yaml` provenance.
- **Audit drift** — check an app (or the fleet) against the known
  scaffold-defect list: missing `:castore`, missing OIDC state/nonce,
  `{:ok,_}` fan-out staleness, `Entity.ref/1` unwrap, repo `create/3`
  shadowing, `Ecto.UUID.cast` 16-char slug 404.
- **Wire Authentik OIDC** — full operational chain: Authentik provider +
  application, dc secrets, dual-path `.infisical-secrets.yaml` entries, Helm
  SSO env, ingress callback carve-outs, DNS/TLS, and the no-browser
  verification tests.

## Core Philosophy

1. **The scaffold is the fix vector.** Auth code is byte-identical across
   both scaffolds and already carries every known SSO fix. Prefer merging
   scaffold code over hand-patching a fork.
2. **OIDC wiring is configuration, not code.** For scaffold-current apps,
   "hook up Authentik" is ~8 operational steps (provider, secrets, Helm,
   ingress, verify) — code changes mean the app has drifted.
3. **Green pods prove nothing about SSO.** Health checks, 302s, and
   discovery-doc 200s all pass while SSO is broken. Verify with the
   killer tests (hash-compare client_id, token-endpoint probe), never
   by "it deployed".
4. **Never trust provenance to exist.** Most older apps predate
   `.base-hydration.yaml`; infer identity from `mix.exs` / module names and
   proceed.
5. **Secrets flow one way: dc → Infisical → k8s.** Never hand-set a k8s
   Secret; fix the dc source and re-populate. Drop `override:` lines for
   OIDC creds — stale exported env vars have caused repeat outages.

## When to Use This Skill

- **New app from starter** — "spin up example.com from start-app",
  "new hologram app"
- **Add SSO / login** — "hook up Authentik for foo.com", "SSO button
  missing", "OIDC 500s"
- **Scaffold update** — "bring app X up to date with start-app",
  "run llm-merge-start-app"
- **Drift audit** — "does app X have the state/nonce fix?", "check the
  fleet for castore"
- **SSO outage triage** — invalid_client, stale client_id, callback 404s,
  session lands on backend

> Canonical operational runbook: `docs/authentik-oidc-setup.md` (repo root).
> Security remediation record: `docs/oidc-remediation-2026-07-27.md`.
> Scaffold tooling docs:
> `Portfolio/Utilities/source/start-app-scaffold/docs/PROJ-HOWTO.md`.

## The Three Lanes

### Lane 1 — Hydrate a new app

```
intake (slug/module/domain/theme) → start-app-scaffold → verify tokens gone →
gen-env → provision (--execute or generated SQL/ACL) → .base-hydration.yaml
committed → (optional) Lane 3 for SSO
```

See [references/hydration-playbook.md](references/hydration-playbook.md).

### Lane 2 — Standardize / update an existing app

```
identify (provenance or inferred) → llm-merge-start-app (stages workspace +
diff artifacts + merge contract) → LLM merge honoring the 6 rules →
drift-audit checklist → tests → merge-report.md
```

See [references/scaffold-update-playbook.md](references/scaffold-update-playbook.md).

### Lane 3 — Wire Authentik OIDC

```
Authentik provider+app (API, PATCH only) → dc secrets → .infisical-secrets.yaml
(BOTH /platform/authentik and /apps/<app> + groups) → populate → Helm SSO env +
values → ingress carve-outs → DNS/TLS → deploy → killer-test verification
```

See [references/authentik-oidc-playbook.md](references/authentik-oidc-playbook.md).

## Visual Direction Mockups

Before committing to a visual style for a new app's brand art (logo, hero, OG imagery), run the shared mockup-direction workflow (`../../../shared/mockup-direction-workflow.md`): plan 3–5 style directions → prepare `.media.prompt` prompts (nano banana / `gemini-2.5-flash-image` preferred) → **hard gate: user approves plan + prompts** → generate → agent critique + user feedback loop → proceed only with the user-selected direction. Tool detection: `generate-media-prompt` CLI first, npl-mcp media tool when live, inline SVG/HTML fallback with disclosed downgrade.

- **Mockup artifacts:** logo/hero/OG direction set for the new app
- **Gate trigger:** app scaffolding with brand art
- **Lock-in output:** brand assets to hydrate with, per the chosen direction
- **Bypass:** only on explicit "skip mockups" from the user — note it in the project tracker

## Quick Start Guides

### "New app example.com with SSO"
1. Fill [assets/hydration-intake-worksheet.md](assets/hydration-intake-worksheet.md)
2. Run Lane 1 (hydration playbook) — scaffold already contains fixed SSO code
3. Run Lane 3 (OIDC playbook) end-to-end
4. Verify with [assets/authentik-wiring-checklist.md](assets/authentik-wiring-checklist.md)

### "SSO is broken on app X"
1. Jump to the OIDC playbook's triage section (§ Verification & Triage)
2. Run the no-browser killer tests to isolate: stale client_id vs secret vs
   env vs ingress vs code drift
3. If code drift → Lane 2 to pull scaffold fixes, then redeploy

### "Bring app X up to the current scaffold"
1. Run Lane 2 — `llm-merge-start-app projects/X/app`
2. Execute the merge under the merge contract (never blind-overwrite)
3. Run [assets/drift-audit-checklist.md](assets/drift-audit-checklist.md)
   before and after to show what closed

## Reference Guide

| Task | Read |
|------|------|
| Hydrate a new app | `references/hydration-playbook.md` |
| Update existing app / merge scaffold | `references/scaffold-update-playbook.md` |
| Wire or repair Authentik OIDC | `references/authentik-oidc-playbook.md` |
| Agent execution workflows | `references/agent-playbook.claude-code.md` |
| End-to-end demonstration | `references/worked-example-wire-oidc.md` |
| Visual direction mockups (brand art) | `../../../shared/mockup-direction-workflow.md` |

## Related Skills

- **kubernetes-engineer** — cluster-level work beyond app charts
- **noizu-frameworks** — the Elixir entity/repo layers the scaffold builds on
- **threat-modeler** — deeper auth security review than the drift checklist
- **terraform-engineer** — Authentik's own deployment (infra-services)
- **media-generator** — `.media.prompt` authoring and generation for the logo/hero/OG mockup set

## Bundled Resources

### References
- [hydration-playbook.md](references/hydration-playbook.md) — new-app hydration: tools, tokens, provenance, provisioning, hologram caveats
- [scaffold-update-playbook.md](references/scaffold-update-playbook.md) — llm-merge-start-app flow, merge contract, no-provenance apps, fleet drift catalog
- [authentik-oidc-playbook.md](references/authentik-oidc-playbook.md) — condensed operational OIDC chain + triage; defers to docs/authentik-oidc-setup.md as canon
- [agent-playbook.claude-code.md](references/agent-playbook.claude-code.md) — agent role + step-by-step workflows for all three lanes
- [worked-example-wire-oidc.md](references/worked-example-wire-oidc.md) — full walkthrough: wiring OIDC for a hydrated app

### Assets
- [hydration-intake-worksheet.md](assets/hydration-intake-worksheet.md) — parameters to collect before hydrating
- [authentik-wiring-checklist.md](assets/authentik-wiring-checklist.md) — pre-flight + verification gate for Lane 3
- [drift-audit-checklist.md](assets/drift-audit-checklist.md) — known scaffold-defect audit for any app
