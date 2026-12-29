# bible3 — import pins

Every imported tree in this repo is pinned to an exact upstream commit.
Re-pinning is always deliberate and recorded here; nothing updates silently.

## Canon definition (Robert, Dec 21, 2026)

Robert's definition of what bible3 IS (main chat, Dec 21, 2026
~05:36 EST, verbatim): **"bible3 = bible2.5 x NNT"** — the
bible2.5 register (the fresh 1,000× generation of bible2:
extreme, intense, dramatic, awesome, inspiring, modern,
Bible-y, per his scope ruling of the same morning) crossed
with the NNT (the New New Testament apparatus/variants layer).
Recorded as his canon definition of the work's identity. It is
a definition, not a change order: bible3 is complete and
published, and nothing in this repo is regenerated, re-edited,
or re-annotated under it. (Stated against the production
record without contradiction: the chapters as built draw
their §2 closes from the bible2 corpus and their apparatus
from Input B1, the Muse Wonder NNT package — the definition
names what the work is in Robert's canon; the pins below name
what it was built from.)

**Ruling on the definition (Robert, Dec 29, 2026): REGENERATE
ON 2.5.** The definition above stands unamended — bible3 IS
bible2.5 × NNT — and bible3 is to be **regenerated on
bible2.5 once bible2.5 exists**. Until that regeneration
happens, the standing build (these chapters) and the
Modernized Retelling carry the Bible 3 name as the current
Bible 3; public copy may describe the regeneration as the
plan, now that it is ruled. Nothing is regenerated today:
bible2.5 is not yet generated (it is queued after bible5 in
the production order). This note records the ruling; the
regeneration slots behind bible2.5's completion when its
production turn comes.

## corpus/ — the bible2 corpus

- Source: **robertpelloni/bible2**, commit
  `968981801c66d6c34b5761a087fc70b71e1f441b` (the canonical head at import:
  the batch-152 API head plus the README title revision "THE HOLIER
  BIBLE").
- Imported: Dec 18, 2026, via `git archive <pin>` from the bible2
  repository — the full tree, byte-identical (356 files).
- **RE-PINNED (deliberate, Dec 19, 2026, under Robert's "bible3
  approve"):** corpus now at **robertpelloni/bible2 `da6f55b0`**
  (GitHub main, read-back verified by main) — 377 files, imported
  from the commit tarball. The re-pin sweeps in: Genesis Unit 1
  built in full (`books/genesis/01-creation.md`), the R1 Genesis
  trivia, the Dec 19 reconciliation, and the CANONICAL Colossians
  (the parallel line's 3-unit build). It also brings the parallel
  line's 1 Thessalonians, 2 Thessalonians, and 1 Timothy —
  canonical corpus now **54 of 66 books**. Chapter 08 (Colossians)
  was re-sourced from the canonical close in the same pass; the
  superseded duplicate close (this lane's 2-unit build) survives
  only in bible2's history at `463f095`, pending Robert's
  disposition ruling.
- Importer's note: bible2's own later commits (the bible3 plan and style
  directives in its docs) postdate this pin and are NOT in `corpus/`; the
  corpus is the books, the registry, the summaries, and the extracts as
  they stood at the pin. The plan document itself is carried separately
  at `docs/BIBLE3-PLAN.md` in its current form.
- Naming (Robert, Dec 18, 2026): this import is the **bible2** corpus.
  **bible2.5** is bible2's own intensified generation (the 1,000× line —
  Colossians onward plus the trivia retrofits), a separate line from the
  corpus pinned here. bible2.5 material enters bible3 only by its own
  deliberate pin, under its own name.

## nnt/ — the NNT apparatus (Input B)

- Source: **robertpelloni/christocentric-wisdom-framework**, commit
  `440c65421c5ac492865c6d0e747d8096c1ae5dcb` (the bible3-input package
  commit; the Muse Wonder NNT run itself is commit `e478a82`).
- Imported: Dec 18, 2026, from `nnt/bible3-input/` at that commit —
  `hierarchy.json`, `commandments.json` (30 synthesized commandments),
  `sins.json` (18 sins, severity_rank 1–18, tiers I–V),
  `stage3-template.md` and `stage4-procedure.md` (verbatim framework
  originals from Robert's 2025-09-24 ChatGPT session), and the package
  `README.md` manifest — placed under `nnt/bible3-input/` here, plus the
  full human-readable run at `nnt/muse-wonder-nnt-section-2026-12-18.md`.
- Provenance flags carried with the pin (from the source manifest):
  - The hierarchy's "Tier VI (Ambiguous Zone)" entry comes from the
    sibling Gemini 3.5 Flash run on robertpelloni.com/NNT, NOT from
    Muse Wonder. bible3's T1-override check treats it as
    separately-provenanced and never mixes sources.
  - The Muse Wonder run's wording is DRAFT (no read-every-word pass
    from Robert yet); its structure, hierarchy, and ordering are the
    stable mapping surface.
  - Further full NNT runs from other models will arrive upstream as
    separate variants under `nnt/runs/`; bible3 will import each on its
    own provenance, never substituted.
- Variants in-repo (saved Dec 19, 2026 on Robert's order;
  **IMPORTED as Input B variants Dec 20, 2026** on Robert's
  directive "import new nnt stuff into bible2-4 etc" — copies
  byte-identical to upstream, SHA-256 verified; see
  `nnt/runs/README.md`):
  - **MiMo v2.6 Pro** — `nnt/runs/mimo-v2.6-pro.md` (upstream
    christocentric-wisdom-framework @ `c50a65c`; 39 commandments, 33
    ranked sins, full disputes apparatus).
  - **Helium** (Gemini web) — `nnt/runs/helium.md` (upstream @
    `1802c283`; 30 commandments, sins in 4 severity categories; its tier
    scheme differs from Muse Wonder's — Tier 3 = corroborating world
    religions, Tier 4 = esoteric/syncretic — provenanced in its header;
    schemes are never merged silently).
  Import status (Dec 20, 2026): the variants are IMPORTED as
  additional Input B variants — **B2 = MiMo, B3 = Helium** —
  each under its own provenance label. The `nnt/` import above
  (Muse Wonder, `440c654`) remains the canonical Input B
  (B1) and every chapter built so far draws on it alone; using
  B2/B3 in a chapter is a recorded, per-chapter decision, and
  neither variant displaces B1 silently. There is no
  "Hydrogen" run: the name maps to the Helium run, which
  imports AS HELIUM, never relabeled.

## Trailing chapters' source (Dec 20, 2026)

Chapters 55 onward (2 Timothy → Revelation) draw their §2 closes
from the bible2 corpus **at its completion** — bible2 main
`1e56666e` (Dec 20, 2026), the full 66-book canon — imported
verbatim per chapter, containment-verified at build time.

**Formal re-pin EXECUTED Dec 20, 2026** (after the chapter run
closed at 66 of 66): the `corpus/` tree was replaced wholesale
with the completed bible2 tree at `1e56666e` — 416 files,
verified byte-identical to the source tree by full recursive
diff (excluding `.git`). The corpus now stands at the completed
canon, and every chapter's §2 import is backed by the pinned
tree in this repo.

## Front/back matter build (Dec 21, 2026)

Built on Robert's approval (Dec 21, 2026, ~00:00 EST). No pin
changed: the front matter renders Input B1 at the standing pin
`440c654` from `nnt/bible3-input/` JSON (programmatically, not
retyped); the back matter is compiled mechanically from the 66
chapters' §4/§5 apparatus sections (extraction + assembly
scripts and the extracted data are kept in
`.batchwork/frontback/`). Counts at build: 30 commandments and
18 ranked sins rendered in full; 261 book↔commandment feeds;
258 §4 ledger rows; 66 T1-override paragraphs, verbatim.

## Helium (B3) removal (Dec 21, 2026)

On Robert's ruling (main chat, Dec 21, 2026 ~03:37 EST):
"helium b3 run remove, only large flagship models plz" —
`nnt/runs/helium.md` is REMOVED from this repo. The import
record above stands as history (B3 was imported Dec 20, 2026;
it is now removed). The upstream source of record remains in
christocentric-wisdom-framework (`nnt/runs/helium.md` @
`1802c283`). B2 (MiMo) stands; B1 (Muse Wonder, `440c654`)
remains canonical and is untouched. Standing preference
recorded with the removal: **only large flagship models** in
the NNT roster/runs from here on. Scope note: the copies of
the variants imported into bible2 and bible4 (Dec 20, 2026)
are NOT touched by this ruling as scoped — whether they follow
is Robert's separate decision, flagged to main.

## Governing canon definition — the full text (Dec 21, 2026)

Robert's governing definition of bible3 (main chat, Dec 21,
2026 ~06:23 EST, verbatim): **"bible3 = bible2.5 * nnt
(modernized retelling of each story using same primitives
applied to modern characters, circumstances, and themes,
mixing in lessons and rules from NNT, maybe a little more
extreme and modern and intense and dramatic)."**

This fuller definition supersedes the shorthand equation
recorded above as the identity record; the shorthand stands
as its abbreviation. **Definitional-vs-production note,
labeled as before:** bible3 as built is the book-granularity
NNT treatment over the imported bible2 closes (chapters =
verbatim close + tier map, sin ledger, commandment feeds,
worked overlay, T4 correlations) — it is NOT literally a
modernized retelling with modern characters, circumstances,
and themes as this definition describes. The definition
governs the work's identity in Robert's canon; the production
record below governs what was built. Both stand on the record
under their own labels; nothing is regenerated or re-edited
under the definition without Robert's separate order.

## Multiplier ruling — application to bible3 (Dec 21, 2026)

**Multiplier ruling (Robert, Dec 21, 2026 ~06:32 EST, verbatim): "one trillion/10000x same thing in spirit, make it 1,000,000x MORE everywhere"**

Application, stated plainly: **bible3's governing definition
states no numeric multiplier of its own** (its intensity is
expressed through bible2.5's register, crossed with NNT), so
there is no figure in this work's definition to raise. What
rises is the register it inherits: bible2.5's 1000x now
stands at 1,000,000,000x under the same ruling (recorded in
bible2.5's CONCEPT.md), and bible3's definition — bible2.5 x
NNT, a little more extreme and modern and intense and
dramatic — reads on that raised register. The shorthand
equation carries no figure and is unchanged. This work's
substance and production record are untouched.

## Correction — multiplier figures (Dec 21, 2026)

**Correction (Robert, Dec 21, 2026 ~06:39 EST, verbatim): "no idont want them multiplied again, bible2.5 = 1000x bible3= 10x more (slightly more) bible4 = 1million x more (a LOT more)"**

This correction supersedes the multiplier application
recorded above. The corrected ladder: bible2.5 = 1000x;
**bible3 = 10x more than bible2.5 ("slightly more")** —
the relative step Robert stated, now recorded in this
work's definition record (bible3's definition previously
stated no figure of its own); bible4 = 1,000,000x more
than bible3 ("a LOT more"). The raised-register note above
stands as superseded history, not erased. Substance and
production record untouched.
