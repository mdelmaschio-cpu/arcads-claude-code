@shared/CLAUDE.md

# Arcads Claude Code — repo guide

This repo is **not a traditional application codebase** — it's a Claude Code / Cursor **skill pack**: a collection of `SKILL.md` playbooks + reference docs that let an AI agent drive the Arcads external API (`https://external-api.arcads.ai`) to generate AI video and image ad creatives (Seedance 2.0, Sora 2, Veo 3.1, Kling, Grok Video, Nano Banana, ChatGPT Image 2) and optionally publish them to Meta Ads. There is no build, compile, or test step; "development" means editing Markdown skill files and a handful of small bash scripts.

## Directory structure

- **`skills/`** — canonical, repo-specific skills (edit here, never in `.claude/` or `.cursor/`):
  - `arcads-external-api/` — the core skill: API reference, auth, polling, and a decision-tree table routing user requests to the right model/prompting doc. `SKILL.md` is the entry point; `reference.md` has full endpoint/schema detail; `prompting/guide.md` + `prompting/prompt-library/*.md` hold per-model prompt formulas.
  - `chatgpt-image-ad/`, `nano-banana-image-ad/`, `image-ad-clone/`, `generate-youtube-thumbnail/` — narrower workflows layered on top of the same API.
- **`shared/`** — infrastructure and skills **propagated from an upstream `gen-ai-core` repo**; treat it as semi-generated. `shared/CLAUDE.md` (imported above), `shared/scripts/sync-skill.sh` (the real sync implementation), and `shared/skills/*` (cross-API skills like `meta-ad-builder`, `image-ad-prompting`, `pixar-style-ad`, `claymation-ad`, `caption-video`) live here.
- **`.claude/skills/`, `.cursor/skills/`** — **generated mirrors**, produced by `scripts/sync-skill.sh` from `skills/` + `shared/skills/`. Never hand-edit files here; changes will be overwritten on the next sync.
- **`references/`** — user-generated assets consumed by skills: `references/influencers/<name>/` (AI-influencer character sheets), `references/products/`, `references/aesthetics/`, `references/examples/`. Mostly gitignored content dirs with `.gitkeep`.
- **`scripts/`** — `setup.sh` (first-run: creates `.env`, `MASTER_CONTEXT.md`, syncs skills, validates API connectivity), `check-arcads-env.sh` (connectivity check), `sync-skill.sh` (thin wrapper delegating to `shared/scripts/sync-skill.sh`).
- **`logs/`** — `arcads-api.jsonl`, an append-only log of every generation call (see Conventions below).
- **`MASTER_CONTEXT.md`** (gitignored, created from `MASTER_CONTEXT.template.md`) — the durable per-user memory file: brand voice, credit costs, product defaults, and a dated Changelog. Read it every session; write learnings back to it.
- **`AGENTS.md`** — auto-generated (see header comment in the file) for non-Claude agents (Cursor, Copilot); its repo-specific section is sourced from `AGENTS.tail.md`. Do not hand-edit `AGENTS.md` directly — edit `AGENTS.tail.md` instead, if asked to change agent-facing instructions for other tools.

## Development workflow

1. **Edit skills at the source.** Canonical skill content lives in `skills/<name>/` (repo-specific) or `shared/skills/<name>/` (cross-repo, propagated from `gen-ai-core` — expect these to be overwritten by upstream syncs, so prefer editing repo-specific `skills/` unless explicitly updating shared content).
2. **Sync after every skill edit:** run `./scripts/sync-skill.sh` to copy `skills/` + `shared/skills/` into `.claude/skills/` and `.cursor/skills/`. Skipping this means the running agent keeps using stale content.
3. **First-time environment setup:** `./scripts/setup.sh` — idempotent, safe to re-run. It creates `.env` from `.env.example`, prompts for and validates Arcads credentials against `GET /v1/products`, creates `MASTER_CONTEXT.md` from the template, runs the skill sync, and does a final connectivity check.
4. **Verify connectivity any time** with `./scripts/check-arcads-env.sh` (reads `.env`, hits `/v1/products`, never prints secrets).
5. There are no automated tests or CI in this repo. "Correctness" is verified by exercising a skill end-to-end against the live Arcads API and checking the returned asset/log entry — do this before considering a skill change done.

## Key conventions

- **Auth:** HTTP Basic via `ARCADS_BASIC_AUTH` (preferred, pre-encoded header) or `ARCADS_API_KEY` (used as username with empty password). Both live only in `.env` (gitignored) — never print keys, commit `.env`, or paste keys into `MASTER_CONTEXT.md`. `.env` values with special characters must be single-quoted.
- **Skill discovery:** `skills/arcads-external-api/SKILL.md` is the primary router — its decision-tree table maps user intent → API endpoint → prompt-library doc. Check it before assuming a new skill is needed.
- **Image-ad ecosystem:** read `shared/skills/image-ad-prompting/OVERVIEW.md` FIRST before touching `chatgpt-image-ad`, `nano-banana-image-ad`, or `image-ad-clone` — it explains the gpt-image-2 vs Nano Banana decision tree and the shared 37-template prompt library (`shared/skills/image-ad-prompting/prompting/prompt-library.md`). These skills only produce image files; publishing to Meta is the separate `shared/skills/meta-ad-builder` skill.
- **Cost disclosure:** Arcads has no billing endpoint, so always present credit costs as **estimates** and tell the user to confirm exact pricing in the Arcads platform.
- **Logging:** log every generation call to `logs/arcads-api.jsonl`.
- **First-time setup gate:** if `.env` is missing, direct the user to `./scripts/setup.sh`; if `MASTER_CONTEXT.md` is missing, copy `MASTER_CONTEXT.template.md` to `MASTER_CONTEXT.md`.
- **Disposable scripts:** one-off thumbnail/variant iteration scripts (`scripts/generate-thumbnails*.sh`, `scripts/generate-ab-variants*.sh`, `scripts/regen-*.sh`) are gitignored (`.gitignore.tail`) — they're scratch work, not canonical skill scripts.
