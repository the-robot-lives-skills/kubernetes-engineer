# Mockup Direction Workflow

Shared, cross-skill workflow for exploring visual style directions with generated
mockups **before** committing to a style or building UI. This file is the canonical
copy; consumer skills integrate it via a short "Visual Direction Mockups" section in
their SKILL.md (per-skill matrix below). Prompt-file mechanics live in the
**media-generator** skill and `shared/asset-prompt-payload-schema.md` — this doc
owns the *process*, not the schema.

**Consumers**: rapid-prototype, user-experience-engineer, theme-designer,
content-generator, print-on-demand, marketing, game-design, app-hydrator,
react-engineer, hologram-engineer, tui-engineer, conversion-engineer.

---

## Core Philosophy

1. **Direction before pixels.** Locking a style via a chosen mockup prevents palette/typography drift across every artifact that follows (themes, heroes, landing pages, merch, campaign art).
2. **Hard user gates.** Two mandatory checkpoints: (a) no media generation before the user approves the direction plan + prompts; (b) no downstream build work before the user picks a direction. Both bypassable only by an explicit "skip mockups" from the user — record the bypass in the project tracker.
3. **Feedback is two-way.** After generation the agent presents its own critique (what works, what is off, per the eval criteria) alongside the mockups — the user reacts to a point of view, not a bare gallery.
4. **Prompts are artifacts.** `.media.prompt` files and generated images are checked into the project (`design-direction/` by default) and reused as `role: reference` attachments so later generations stay on-direction.

---

## Tool Detection Ladder

Resolve media-generation capability **once**, at loop start, in this order:

| Priority | Tool | Detection | Notes |
|---|---|---|---|
| 1 | `generate-media-prompt` CLI | `command -v generate-media-prompt` | Primary engine (Rust CLI, `Portfolio/Utilities/source/media-tool`). Full provider matrix, variants (`-n`), `--refine`, eval loop, `lab` web UI. |
| 2 | npl-mcp media tool | ToolSearch "media" against the tobor MCP | **Spec-only today** — if no live media-generation tool is returned, treat as absent. Do not block the loop on it. When it ships, slot it here with `.media.prompt` payloads passed via the prompt-store. |
| 3 | Inline fallback | — | Hand-built SVG/HTML mockup artifacts (main-thread design tooling). Fewer styles, slower, no photorealism. **Disclose the downgrade to the user** before proceeding. |

If none are available and the user does not accept the fallback, stop at Phase 1 and
deliver the written direction plan only.

---

## The Loop (5 phases)

### Phase 1 — Direction Plan

Produce **3–5 candidate style directions** for the artifact at hand. Each direction
is a short card:

```
### <N>. <Direction Name>            e.g. "Ink & Vellum", "Neon Brutalism"
- Mood:        2-4 adjectives + one sentence of feel
- Palette:     4-6 swatch values (hex) + contrast note
- Typography:  display / body pairing or vibe ("grotesk + humanist serif")
- Texture:     paper grain, glass, flat, gradient mesh, ...
- Imagery:     what the mockup will depict (composition, subject, framing)
- Fits:        why this suits the project/audience (1 line)
```

Ground directions in what the consuming skill knows: audience, brand context,
existing tokens/treatise, platform constraints. Bias toward *distinct* directions —
three flavors of the same idea is a wasted gate.

**Gate A (combined to save round trips):** present the direction plan **and** the
Phase 2 prompts together for approval. Do not write or run anything yet.

### Phase 2 — Prompt Preparation

Write one `.media.prompt` file per approved direction (schema 0.4 — see
`shared/asset-prompt-payload-schema.md` and the media-generator skill for full
mechanics). Conventions for direction mockups:

- **Preferred service/model (nano banana):** `service: gemini`,
  `model: gemini-2.5-flash-image`. Fast, strong style adherence, and the only
  current path with reference-image support — use `attachments: [{role: reference,
  ...}]` when an existing brand/hero/logo must be kept on-style.
- Alternate image service when instructed: `service: qwen-image`
  (`qwen-image-3.0` / `-pro`). There is **no** Grok image provider (grok is
  video-only) — do not emit grok image prompts.
- `quality: high` for direction mockups (they set the bar for everything after);
  drop to `med` only for quick exploration rounds the user asks for.
- `output.dimensions`: match the artifact's real aspect (landing hero ≈ 16:9,
  poster/merch per spec, UI direction boards wide). Include
  `requirements{}` / `eval{criteria}` when the direction has hard constraints
  (WCAG-relevant palette, logo placement, text-free zones).
- File naming: `design-direction/NN-<direction-slug>.media.prompt` (zero-padded
  order matching the plan).

Gate A happens here: show plan + every prompt text to the user. Revise on feedback
until approved — cheap now, expensive after generation.

### Phase 3 — Generation

Run the approved files through the detected tool:

```bash
generate-media-prompt design-direction/*.media.prompt     # batch, eval on
# or: generate-media-prompt -n 2 design-direction/NN-slug.media.prompt
```

Multiple variants per direction only when the user asked for them or a direction
is contested. Present all outputs grouped by direction, labeled with the
direction name. **Never** generate files that were not part of the approved plan.

### Phase 4 — Feedback Exchange

For each direction give the agent's critique before asking for the user's:

- Palette fidelity (does the render match the proposed hexes?)
- Mood/typography read (does it feel like the card said?)
- Composition & artifact fit (would this survive as the real hero/theme/merch?)
- One concrete fix per direction (`--refine` candidate or prompt edit)

Then ask for the user's reaction. Iterate: `--refine` for close misses, back to
Phase 1 for structural misses. Repeat until the user picks **one** direction.

### Phase 5 — Proceed (Lock-In)

With the selected direction:

1. Record the choice in the project tracker (`design-direction/CHOSEN.md`: chosen
   card + mockup paths + rejected directions and why).
2. Translate the direction into the consuming skill's native artifacts — theme
   vars/treatise (theme-designer), design tokens + wireframe style
   (user-experience-engineer), spike UI styling (rapid-prototype), campaign key
   visual (marketing), etc.
3. Keep the chosen mockup path available as a `role: reference` attachment for all
   downstream media generation so later assets stay on-direction.
4. Only now does normal skill work resume (Gate B satisfied).

---

## Per-Skill Matrix

| Skill | Fires when | Mockup artifacts | Lock-in output |
|---|---|---|---|
| rapid-prototype | spike has a user-visible surface | UI direction boards for the demo | styled spike shell |
| user-experience-engineer | new page/site/brand surface | landing/product-page style boards, hero concepts | tokens + design-brief style section |
| theme-designer | new theme, or treatise lacks visual anchors | theme style boards (palette+type+mood scenes) | theme seed + treatise annotations |
| content-generator | article/social visual packages | article hero / social-card concepts | visual template per format |
| print-on-demand | new merch line/drop | art direction sheets per product class | approved line art direction |
| marketing | campaign/launch creative | key visuals, OG/social variants | campaign key-visual spec |
| game-design | art-direction milestones | environment/character/UI-skin boards | GDD art-direction section |
| app-hydrator | app scaffolding with brand art | logo/hero/OG direction set | brand assets to hydrate with |
| react-engineer | new public-facing surface (optional) | screen style boards | component styling reference |
| hologram-engineer | new public-facing surface (optional) | screen style boards | page styling reference |
| tui-engineer | docs/site/branding around the TUI (optional) | surrounding-surface boards; TUI itself stays text | doc/site style notes |
| conversion-engineer | per-stream brand reviews (advisory) | stream brand boards | per-stream direction notes |

Secondary fits (react-engineer, hologram-engineer, tui-engineer, conversion-engineer)
treat the hook as **advisory**: run it when the user asks for visual direction or
when starting a public-facing surface; never block core work on it.

---

## Integrating Into a Skill (SKILL.md hook template)

```markdown
## Visual Direction Mockups

Before committing to a visual style for <artifact>, run the shared
mockup-direction workflow (`../shared/mockup-direction-workflow.md`):
plan 3–5 style directions → prepare `.media.prompt` prompts (nano banana /
`gemini-2.5-flash-image` preferred) → **hard gate: user approves plan + prompts** →
generate → agent critique + user feedback loop → proceed only with the
user-selected direction. Tool detection: `generate-media-prompt` CLI first,
npl-mcp media tool when live, inline SVG/HTML fallback with disclosed downgrade.

This skill's mockups: <row from per-skill matrix>.
Gate trigger: <row>.
Bypass: only on explicit "skip mockups" — note it in the project tracker.
```

Plus: add `media-generator` to Related Skills, and the shared doc to the
Reference Guide / Bundled Resources mapping.

---

## Provider Quick Reference (image)

| Service | Model | Use | Reference images |
|---|---|---|---|
| `gemini` | `gemini-2.5-flash-image` (nano banana) | **Default for direction mockups** | yes (`role: reference`) |
| `gemini` | `imagen-4.0-*` (fast/generate/ultra) | high-fidelity stills when quality tier demands | no |
| `qwen-image` | `qwen-image-3.0` / `-pro` | alternate/instructed | no |

Source of truth for providers is the CLI source (`src/providers/mod.rs`), not any
skill doc — re-verify if the matrix above looks stale.
