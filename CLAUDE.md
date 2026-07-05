@shared/CLAUDE.md

# Arcads-specific session rules

- **API:** Arcads external API (`https://external-api.arcads.ai`).
- **Auth:** HTTP Basic via `ARCADS_BASIC_AUTH` or `ARCADS_API_KEY`. Setup check: `./scripts/check-arcads-env.sh`.
- **Skill:** `.claude/skills/arcads-external-api/SKILL.md` for API calls, prompts, and polling.
- **YouTube thumbnails:** `.claude/skills/generate-youtube-thumbnail/SKILL.md` (uses the Nano Banana 2 image endpoint via Arcads).
- **Image-ad ecosystem (Meta image creatives):** read `shared/skills/image-ad-prompting/OVERVIEW.md` FIRST. Three skills (`chatgpt-image-ad`, `nano-banana-image-ad`, `image-ad-clone`) + a shared 37-template prompt library. The `image-ad-clone` skill asks which backend to validate against at Phase 1, so generic "clone this ad" prompts route correctly. Output is image files; Meta upload is the separate `meta-ad-builder` skill.
- **Animated ad pipelines (video):** `shared/skills/pixar-style-ad/prompting/guide.md` (8-beat anthropomorphized-mascot ad: ChatGPT Image 2 storyboard stills → Seedance 2.0 image-to-video per beat → ffmpeg stitch) and `shared/skills/claymation-ad/prompting/guide.md` (same backbone, narrator-driven clay-texture variant with optional stop-motion judder; VO generated externally via ElevenLabs). Both are cross-API recipes, not per-repo skills.
- **Captioning:** `shared/skills/caption-video/prompting/guide.md` — out-of-band post-step (no Arcads API call) that burns captions onto any finished MP4 (Pixar, claymation, UGC, B-roll) via HyperFrames + Whisper `medium.en` + ffmpeg chroma-key overlay.
- **Video reverse-engineering:** `skills/arcads-external-api/prompting/analyze-video/` extracts a reference video into a reusable, parameterizable Seedance 2.0 template; `skills/arcads-external-api/prompting/clone-ad/` chains analyze → adapt to a new product → generate.
- **Publishing to Meta:** `shared/skills/meta-ad-builder/SKILL.md` uploads a finished creative (image or video) as a **paused** Meta ad via the Meta Marketing API (auth via `META_*` keys in `.env`); also has a research path for pulling top-spending/competitor ads. It never generates creative itself — that's the job of the skills above.
- **Cost disclosure:** Always present credit totals as **estimates** — Arcads has no billing endpoint. Tell the user to confirm exact pricing in the Arcads platform.
- **Logging:** Log every generation call to `logs/arcads-api.jsonl`.
- **First-time setup:** If `.env` is missing, run `./scripts/setup.sh`. If `MASTER_CONTEXT.md` is missing, copy `MASTER_CONTEXT.template.md` to `MASTER_CONTEXT.md`.
