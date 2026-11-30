# Scaffold Update Playbook — Standardizing an Existing App

Pull current `components/start-app` improvements into an already-hydrated app
without destroying product-specific work.

## The tool: `llm-merge-start-app`

```bash
llm-merge-start-app projects/example.com/app          # stage only
llm-merge-start-app projects/example.com/app --apply  # stage + invoke LLM agent
```

What it stages (in `<target>/.start-app-merge/`):

1. Infers project identity from the target (or `.base-hydration.yaml` if
   present).
2. Hydrates a **fresh** scaffold into the merge workspace.
3. Generates `diff.patch` (target→fresh), `diff-stat.txt`,
   `file-sets/*.txt` (added/removed/common), `git-history.txt`,
   `metadata.env`.
4. Writes `agent-prompt.md` — the merge contract.

## The merge contract (honor all six)

1. **Preserve product-specific work** — branding, features, migrations,
   secrets.
2. **Import generic scaffold improvements** — bug fixes, auth fixes, dep
   updates, Docker/Helm fixes.
3. **Use git history to disambiguate** product-extension vs
   old-scaffold-artifact.
4. **Never copy placeholder credentials or inspect `.env` values.**
5. **Never commit; leave unrelated changes alone.**
6. **When uncertain, keep target behavior** and log the decision to
   `merge-report.md`.

## Apps without provenance

~9 of ~12 portfolio apps predate `.base-hydration.yaml`. Infer identity from
`mix.exs` (otp_app), the top-level module namespace, and directory layout,
then run the tool with explicit identity flags. Consider writing a
`.base-hydration.yaml` by hand (schema `noizu.start_app.base_hydration.v1`,
tool: manual) as part of the merge so the next update is cheap.

Also check **all three sites per app**: backend, frontend, and the deployed
image — a fork can be fixed on disk but stale in the registry.

## Fleet drift catalog (what updates typically close)

These are real, recurring defects; the scaffold copy is fixed, forks are the
risk. Full checklist form: `assets/drift-audit-checklist.md`.

| Defect | Symptom | Fix shape |
|---|---|---|
| Missing explicit `:castore` in mix.exs | OIDC discovery 500s with a green pod; mix.lock `optional: true` is a decoy | Add `{:castore, "~> 1.0"}` |
| Missing OIDC state/nonce | Login-CSRF; or — worse — dead v0.2.x-arity endpoint | See security note below |
| `{:ok,_}` fan-out staleness | Auth 500s on deployed apps | Match scaffold pattern |
| `Entity.ref/1` returns `{:ok, {:ref,...}}` unwrapped | Provider lookups crash | `provider_ref/1` defensive unwrap |
| Versioned repo `create/3` shadowing | Silent wrong-arity dispatch | Match scaffold repo layer |
| `Ecto.UUID.cast/1` accepts 16-byte binaries | Any 16-char slug 404s | Guard `byte_size == 36` |
| Provider row never seeded | First SSO login crashes | `ensure_provider_row/1` upsert |
| Missing `SSODomains` gate | Any authenticated email auto-provisions | `sso_domains.ex` fail-closed map |

### Security note — the arity trap

14 of 23 audited backends called the openid_connect **v0.2.x** API while
resolving 1.0.1: OIDC had *never worked* there. Repairing the arity by itself
converts a dead, unexploitable endpoint into a **live, unprotected** one.
The arity fix and the state/nonce guard must land in the same change. The
canonical fixed shape (state verified before discovery fetch,
`Plug.Crypto.secure_compare/2`, nonce tolerant-of-absence/strict-on-mismatch,
session cleared on success and failure, `:sso_session` max_age 900) is in
`docs/oidc-remediation-2026-07-27.md` and in the scaffold's
`sso_controller.ex`.

## After the merge

1. Run the drift-audit checklist; record before/after.
2. `mix test` — read skip/excluded counts, not just the pass line (a green
   suite has hidden a 34-test never-run battery before).
3. Frontend build via `./node_modules/.bin/*` directly (host npx silently
   no-ops on this machine; Docker builds are fine).
4. Review `merge-report.md`; surface every "uncertain, kept target" entry to
   the operator.
5. Do not commit from inside the merge flow — present the diff.
