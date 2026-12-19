# bible3 Input B — NNT apparatus (christocentric-wisdom-framework lane)

Machine-readable apparatus from the Muse Wonder NNT regeneration (Dec 18, 2026),
for the bible2 lane's bible3 combination. Consume verbatim; do not fork.

## Files
- `hierarchy.json` — hierarchy of authority in full: tiers 1–4 with rule types
  (Definite Rule / Possible Definite Rules / General Instruction / Guideline),
  the dual-lens rule, standing notations, and the sin severity tiers I–V from
  the Muse Wonder run. One extra entry, "Tier VI (Ambiguous Zone)" for
  ritual/purity/ceremonial laws, is flagged in-file: it comes from the sibling
  Gemini 3.5 Flash run on robertpelloni.com/NNT, NOT from Muse Wonder.
- `commandments.json` — the 30 synthesized commandments from the Muse Wonder
  run: number, title, full principle, basis/correlates, tablet condensation.
- `sins.json` — the 18 severity-ranked sins from the Muse Wonder run:
  severity_rank 1–18 (most → least), tier I–V, title, description, basis.
- `stage3-template.md` — the Stage 3 verse-by-verse analysis template,
  transcribed verbatim from Robert's ChatGPT session "Jesus-centric framework
  analysis" (2025-09-24). Framework original, not a model regeneration.
- `stage4-procedure.md` — the Stage 4 New Commandments generation procedure
  (single-pass algorithm + per-command template + batch instructions),
  transcribed verbatim from the same ChatGPT session.

## Full run (human-readable, the pinned source of the JSON above)
- `../muse-wonder-nnt-section-2026-12-18.md` / `.html` in this repo, nnt/ folder.

## Status / in-flux flags
- The Muse Wonder run is NEW (Dec 18, 2026) and has not yet had Robert's
  read-every-word pass. Treat wording as DRAFT until he rules; structure,
  hierarchy, and ordering are as-generated and stable for mapping.
- The /NNT page prepend (Muse Wonder section above Gemini 3.6 Flash) is in
  progress in this lane, verification pending as of this export.
- Additional model runs (Gemini, MiMo, Kimi, Zai/GLM, GPT/Codex, Claude, and
  "Neon" if identified) were tasked Dec 18 23:26 EST and are being probed;
  when they land they will be added under nnt/runs/ with per-model provenance
  and this manifest updated. Only runs actually produced by a named model
  will carry its name.
