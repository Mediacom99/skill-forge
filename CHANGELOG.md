# Changelog

All notable changes to skill-forge are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/); this project uses per-plugin [SemVer](https://semver.org/).

## [Unreleased]

## prompt-crafting 0.7.12 — 2026-12-28

Scheduled reconcile cycle. **Major finding: Claude Opus 5.6 and Claude Sonnet 5.6 have shipped**, superseding
Opus 5.5 and Sonnet 5.5 as the current Opus and Sonnet flagships — found via the `claude-prompting-best-practices`
page's (#2) now-updated model-guidance table, which named two dedicated pages this library didn't track
(`prompting-claude-opus-5-6`, `prompting-claude-sonnet-5-6`, added as sources #20 and #21). Neither page had a
hash entry to drift against — the same structural gap that let Fable 5.2 go undetected in the 0.7.7 cycle:
hash-diffing can only flag drift on a URL already in `.source-hashes.json`; it can't discover a brand-new page.
Haiku did not move this cycle — Haiku 5.5 remains the current Haiku flagship. Also re-fetched every other
tracked and untracked source by hand (issue #20's drift flag on `claude-prompting-best-practices` was the only
open one, and this cycle's findings go well beyond it).

### Checked
- `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-5`, `prompting-claude-opus-5-5`,
  `prompting-claude-opus-4-8`, `prompting-claude-sonnet-5`, `prompting-claude-sonnet-5-5`,
  `prompting-claude-haiku-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`,
  `prompting-claude-fable-5-2`, `fable-5-2/whats-new-fable-5-2`, `refusals-and-fallback`, `fallback-credit`,
  `refusals-and-fallback/reference/fallback-models`, `refusals-and-fallback/reference/categories`,
  `preserved-thinking/prefix-checks` — all reconciled against the live docs (no 404s, no moved URLs); every
  fact not called out below still matches `techniques.md`, `techniques-advanced.md`, `examples.md`, and the
  untouched parts of every `models/*.md` file exactly.

### Added
- **Source #20 — `prompting-claude-opus-5-6`** (current Opus flagship). `models/opus.md` rewritten to target
  it primarily, mirroring how prior cycles retargeted the file when a family's flagship changed (Opus 5→5.5
  in 0.7.3). Former Opus 5.5 content moved into a new "If the target is Claude Opus 5.5 (previous Opus
  generation)" delta section. New Opus 5.6 material: effort stays `medium`-default but thinks more per turn
  at the same level; keeping research focused (new throttling prompt, 10–33% cost cut in testing); asking for
  progress updates (needs an explicit "state your plan first" instruction, unlike 5.5); reducing unnecessary
  check-ins; speeding up and 1-hour-caching slow commands; leaving `max_tokens` headroom for compaction
  summaries (≥16,000, or ≥64,000 at `xhigh`/`max`); asking for full detail in written work (**Opus 5.6 writes
  more concisely by default than 5.5 — a reversal** from earlier Opus generations' verbosity); keeping replies
  within a word limit; having the model work out calculations step by step; keeping quote/code blocks under
  their bullets; asking for more polished visual work; time estimates; and safeguard refusals gaining
  **`frontier_llm`** (absent from Opus 5.5's own page) plus a wider `cryptanalysis`/math-research carve-out.
- **Source #21 — `prompting-claude-sonnet-5-6`** (current Sonnet flagship). `models/sonnet.md` rewritten the
  same way; former Sonnet 5.5 content moved into "If the target is Claude Sonnet 5.5 (previous generation)".
  New Sonnet 5.6 material: effort default **drops to `medium`** (from 5.5's `high`) and the model works more
  thoroughly per level (~10% more cost at default on coding, in Anthropic's own testing); **`between_tools`
  thinking mode is removed — adaptive thinking is Sonnet's only mode now, same shape as Opus**; limiting
  unrequested changes/questions, long web research, and computer-use pauses; speeding up webpage edits;
  asking for progress updates and complete final reports; saving progress to memory; using compaction on long
  tasks (with two alternate summarization prompts — one that keeps file paths verbatim, one that keeps early
  conversation details); reducing calls to removed tools; reinforcing system-prompt rules against user
  pushback; restoring citations suppressed by anti-Markdown rules; and **following formatting instructions
  very closely** (an old anti-list rule can now suppress lists almost entirely). Safeguard refusals reach
  **all six categories**, gaining `cryptanalysis` (Sonnet's first generation to carry it) and a broader
  biology safeguard — with a named per-category default-fallback map (`cyber`/`frontier_llm` → Sonnet 5;
  `bio`/`cryptanalysis` → Sonnet 5.5; `reasoning_extraction`/`general_harms` → none).

### Changed
- **`models/opus.md`, `models/sonnet.md`, `models/fable.md`, `techniques-advanced.md`**: preserved thinking's
  400-on-invalidated-block behavior is no longer "possibly" for Opus 5.6 and Sonnet 5.6 — both 400 **by
  default**, the same unconditional behavior as Fable 5.2/Mythos 5.2/Mythos 5.1, confirmed on the
  `preserved-thinking/prefix-checks` page (#18). Their own previous generations (Opus 5.5, Sonnet 5.5) keep
  the account/platform-gated "possibly 400" behavior. Nine models now have preserved thinking at all (up from
  seven); `models/fable.md`'s shared cross-model note, deferred to by the other files, rewritten accordingly.
- **`models/opus.md`, `models/sonnet.md`**: computer use on both new flagships accepts only
  `computer_toolset_20260801` — `computer_20251124` now 400s everywhere, including on Amazon Bedrock (where
  Opus 5.5 and Sonnet 5.5 still accept it).
- **`models/fable.md`**: the `cryptanalysis` safeguard-refusal note ("shared only with Opus 5.5") updated to
  also name Claude Opus 5.6 and Claude Sonnet 5.6, both newly confirmed on the `reference/categories` page
  (#19) alongside Fable 5.2/Mythos 5.2 and Opus 5.5.
- **`models/haiku.md`**: re-pointed its `reasoning_extraction` citation from source #15 to #19 (see Fixed,
  below) and its "step up to Sonnet 5.5" cross-reference to Sonnet 5.6; bumped `last-verified`.
- **`techniques.md`, `techniques-advanced.md`**: added Opus 5.6 and Sonnet 5.6 to the prefill-removal and
  adaptive-thinking-only model lists; noted Sonnet 5.6 dropping `between_tools` entirely, joining Opus in
  having no disable option at any effort.
- **`_sources.md`**: added sources #20 and #21; updated rows #9, #10 (now previous-generation), #17, #18, #19
  with this cycle's facts; bumped `last-verified` to 2026-12-28 and replaced the cycle note with a summary of
  the Opus 5.6/Sonnet 5.6 discovery and its downstream fixes.

### Fixed
- **`models/haiku.md`'s citation for the `reasoning_extraction` category pointed at a section that no longer
  exists.** Source #15 (`refusals-and-fallback`)'s "Keep reasoning in thinking blocks" section — previously
  cited there and in the volatile-items note below — isn't on the live page under that name or any form
  found this cycle. The per-model list for this fact now lives only at #19's (`reference/categories`) own
  "Reasoning extraction" section, which already includes Claude Opus 5.6 and Claude Sonnet 5.6 among the
  models that can return the category. Re-pointed both citations; no change to the underlying model list
  itself, which was already accurate — only the source backing it was stale.

### Flagged for a human
- **Whether Opus 5.6 also excludes `general_harms` from server-side fallback on Opus 5.5** is unresolved: the
  `reference/categories` page states the `general_harms`/`reasoning_extraction` fallback exclusion
  specifically for "Claude Opus 5.6 and Claude Sonnet 5.6," not for Opus 5.5 — it may be a genuinely new rule,
  or just newly stated. `models/opus.md`'s Opus 5.5 delta section still says 5.5 "retries every category
  except `reasoning_extraction`" (unchanged from before this cycle) pending stronger evidence either way.
- **Opus 5.6's own category table doesn't explicitly confirm or rule out `general_harms`** — its wording
  ("`cyber`, `cryptanalysis`, `bio`, `frontier_llm`, and `reasoning_extraction`, among others") is less
  definitive than Sonnet 5.6's explicit "All six." `models/opus.md` now says to handle every category value
  regardless rather than asserting a count; a human with API access could confirm by triggering a
  general-harms-shaped refusal on Opus 5.6 directly.
- **Sonnet 5.6's migration guide documents a new `schema_enforcement_failed` stop reason** (rare structured-outputs/
  strict-tool schema mismatches) and raised strict-tool complexity limits (256 tools, not 20) — judged too
  deep into API surface for this lean prompting reference and left out; a maintainer building a
  structured-outputs-heavy integration on Sonnet 5.6 should read the migration guide directly rather than
  relying on this library for that detail.
- **`.source-hashes.json` still only tracks the original seven URLs.** Six prompting pages now need adding
  (seeded `null`): `prompting-claude-opus-5-6` and `prompting-claude-sonnet-5-6` (new this cycle), plus the
  still-missing `prompting-claude-fable-5-2`, `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and
  `prompting-claude-haiku-5-5` (flagged every cycle since 0.7.5–0.7.11). Editing that file is out of scope for
  this skill — it's owned exclusively by the check-sources Action. The structural gap this causes — hash-diffing
  cannot discover a brand-new page, only drift on one already tracked — is now responsible for two missed
  releases (Fable 5.2 in 0.7.7, Opus 5.6/Sonnet 5.6 this cycle); a maintainer may want to consider a
  periodic manual model-guidance-table diff as a backstop, independent of the hash file.
- **`plugin.json` / `SKILL.md` are still at `0.7.0`** while this changelog has moved through 0.7.1–0.7.12 —
  flagged every cycle since 0.7.4, still unresolved.

## prompt-crafting 0.7.11 — 2026-12-21

Scheduled reconcile cycle. Re-fetched all thirteen tracked prompting pages plus the untracked cross-model
pages (`refusals-and-fallback`, `fallback-credit`), and found both had been restructured since the last
cycle: the content they used to carry inline now lives on three new reference subpages, pulled in this cycle
as untracked sources (`refusals-and-fallback/reference/fallback-models`,
`refusals-and-fallback/reference/categories`, `preserved-thinking/prefix-checks`).

### Checked
- `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-5`, `prompting-claude-opus-5-5`,
  `prompting-claude-opus-4-8`, `prompting-claude-sonnet-5`, `prompting-claude-sonnet-5-5`,
  `prompting-claude-haiku-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`,
  `prompting-claude-fable-5-2`, `fable-5-2/whats-new-fable-5-2`, `refusals-and-fallback`, `fallback-credit`,
  and the three newly-discovered reference subpages — model lists, effort defaults/ladders, thinking-disable
  rules, the `between_tools` mode, computer-use toolset strings, and the refusal-category taxonomy per model
  all still match the reference files exactly, apart from the two findings below. No new model generation has
  shipped for any of the four families.

### Changed
- **`models/fable.md`**: the "Preserved thinking / append-only history" section stated a uniform
  account-date-gated 400 across all seven preserved-thinking models. The new `preserved-thinking/prefix-checks`
  page shows this is wrong for three of them — **Claude Fable 5.2, Mythos 5.2, and Mythos 5.1 always 400**
  on an invalidated thinking block, unconditionally; only **Fable 5.1, Opus 5.5, Sonnet 5.5, and Haiku 5.5**
  have the account-date-gated "possible 400" behavior, and only on Amazon Bedrock and Google Cloud (Google
  managed). Rewrote the section to state the split correctly. Also corrected the "If the target is Claude
  Fable 5" section's fallback-target claim: the canonical `fallback-models` reference table lists **Claude
  Opus 5 and Claude Opus 4.8** as Fable 5's permitted targets, not just Opus 4.8 as the Fable 5 page's own
  prose (our only prior source for that fact) implied. Bumped `last-verified` to 2026-12-21.
- **`techniques-advanced.md`**: tightened the brief preserved-thinking mention in the tool-use section to
  match the corrected per-model split above, instead of implying every listed model is account-date-gated.
  Bumped `last-verified` to 2026-12-21.
- **`models/opus.md`**: re-pointed its `cryptanalysis`-category citation from `refusals-and-fallback` (#15)
  to the new `reference/categories` page (#19), which now carries that table; re-verified every fact the
  file cites against the new page and found no content change needed. Bumped `last-verified` to 2026-12-21.
- **`_sources.md`**: added sources #17 (`reference/fallback-models`), #18 (`preserved-thinking/prefix-checks`),
  and #19 (`reference/categories`); updated rows #14, #15, #16 to describe the restructuring and point future
  cycles at the pages that now actually carry these facts; updated the "Reference files → sources" table and
  the preserved-thinking and Fable-fallback volatile-item bullets to match the corrected facts above. Bumped
  `last-verified` to 2026-12-21 and replaced the cycle note.

### Flagged for a human
- Whether Fable 5.1's refusal taxonomy is still narrower than Fable 5.2's (3 vs. 6 named categories,
  `models/fable.md`) still couldn't be confirmed or ruled out this cycle: neither the new `reference/categories`
  page nor Fable 5.1's own prompting page gives Fable 5.1 a category count of its own. Left unchanged pending
  stronger evidence; carried over from the 0.7.9/0.7.10 cycles.
- `.source-hashes.json` still only tracks the original seven URLs; Fable 5.2, Opus 5.5, Sonnet 5.5, and
  Haiku 5.5 remain unseeded (carried over from 0.7.5–0.7.10). Editing that file is out of scope for this
  skill — it's owned exclusively by the check-sources Action.

## prompt-crafting 0.7.10 — 2026-12-14

Scheduled reconcile cycle. Re-fetched all thirteen tracked prompting pages plus the untracked cross-model and
"what's new" pages (Fable 5.1, Fable 5.2, `refusals-and-fallback`), and pulled in one new untracked page
(`fallback-credit`) discovered while chasing a changed fact on the Fable 5.2 "what's new" page.

### Checked
- `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-5`, `prompting-claude-opus-5-5`,
  `prompting-claude-opus-4-8`, `prompting-claude-sonnet-5`, `prompting-claude-sonnet-5-5`,
  `prompting-claude-haiku-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`,
  `prompting-claude-fable-5-2`, `fable-5-2/whats-new-fable-5-2`, `refusals-and-fallback`,
  `fable-5-1/overview` (the retired "what's new" redirect target) — model lists, effort defaults/ladders,
  the `between_tools` mode, thinking-disable rules, computer-use toolset strings, and the preserved-thinking
  model list (still the same seven models) all still match the reference files exactly. No new model
  generation has shipped for any of the four families.

### Changed
- **`models/opus.md`**, **`models/fable.md`**: added a new refusal category, `cryptanalysis` — a narrow,
  cyber-adjacent safeguard for research aimed at breaking widely used cryptography (including
  legacy/deprecated schemes), confirmed on the dedicated Opus 5.5 page, the dedicated Fable 5.2 page, and
  the cross-model `refusals-and-fallback` page's category table. Scoped to Claude Fable 5.2 / Mythos 5.2 and
  Claude Opus 5.5 only; these refusals can carry either `cryptanalysis` or plain `cyber`, so both are now
  documented. Fable 5.2's taxonomy note is now 6 named categories plus `null` (was 5 plus `null`).
  Bumped `last-verified` to 2026-12-14 on both files.
- **`models/fable.md`**: Claude Fable 5.2's permitted fallback targets changed — now Claude Fable 5.1, Claude
  Opus 5, and Claude Opus 4.8 (three, Fable 5.1 added), per the newly-found `fallback-credit` page. The
  Fable 5.2 "what's new" page that previously stated the (now outdated) two-target answer in text no longer
  does so directly; it links out to `fallback-credit` instead. Claude Fable 5.1's own fallback targets are
  unchanged (Claude Opus 4.8 and Claude Opus 5), now independently re-confirmed by the same new page.
- **`examples.md`**: corrected a pre-existing inaccuracy found while verifying the fallback-target change
  above — the Fable 5.2 worked example claimed the `reasoning_extraction` refusal "falls back to Opus 4.8 or
  Opus 5," but every source checked agrees that category has no recommended fallback on any Fable
  generation; the decline is returned to the caller, not retried. Bumped `last-verified` to 2026-12-14.
- **`_sources.md`**: added source #16 (`fallback-credit`, untracked). Updated rows #9, #13, #14, #15 for the
  `cryptanalysis` category and the fallback-target change; resolved the row #12 "flagged for a human" note
  from the 2026-12-07 cycle, since source #16 now independently re-confirms the fact #12 used to support.
  Bumped `last-verified` to 2026-12-14 and added a cycle note.

### Flagged for a human
- Whether Fable 5.1's refusal taxonomy is still narrower than Fable 5.2's (3 vs. 6 named categories,
  `models/fable.md`) couldn't be confirmed or ruled out this cycle: the general `refusals-and-fallback` page's
  category table doesn't restrict `bio`/`frontier_llm`/`general_harms` by model, and Fable 5.1's own
  prompting page doesn't enumerate its categories either (links out instead). Left unchanged pending
  stronger evidence; carried over from the 0.7.9 cycle.
- A narrow platform nuance on the new `fallback-credit` page — on Google Cloud (Google-managed) and Amazon
  Bedrock only, Claude Fable 5.1 as a fallback *target* there accepts credit only from a `cryptanalysis`
  refusal — was judged too granular for this lean reference and left out. Worth a second look if anyone
  builds a manual retry against Fable 5.1 on those platforms specifically.
- `.source-hashes.json` still only tracks the original seven URLs; Fable 5.2, Opus 5.5, Sonnet 5.5, and
  Haiku 5.5 remain unseeded (carried over from 0.7.5–0.7.9). Editing that file is out of scope for this
  skill — it's owned exclusively by the check-sources Action.

## prompt-crafting 0.7.9 — 2026-12-07

Scheduled reconcile cycle. No new drift issue was open beyond #17 (already addressed by the 0.7.8 cycle), and
`.source-hashes.json`'s `last_updated` is still 2026-11-30, so the check-sources Action hasn't flagged anything
new. Re-fetched all thirteen tracked prompting pages, both untracked "what's new" pages (Fable 5.1, Fable 5.2),
and the cross-model `refusals-and-fallback` page by hand regardless.

### Checked
- `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-5`, `prompting-claude-opus-5-5`,
  `prompting-claude-opus-4-8`, `prompting-claude-sonnet-5`, `prompting-claude-sonnet-5-5`,
  `prompting-claude-haiku-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`,
  `prompting-claude-fable-5-2`, `fable-5-2/whats-new-fable-5-2`, `refusals-and-fallback` — model lists, effort
  defaults/ladders, the `between_tools` mode, thinking-disable rules, computer-use toolset strings, and the
  preserved-thinking model list (still the same seven models) all still match the reference files exactly. No
  new model generation has shipped for any of the four families.

### Changed
- **`models/haiku.md`**: resolved a question open since the 0.7.6 cycle — Claude Haiku 5.5 does return the
  `reasoning_extraction` refusal category. Its own prompting page's bulleted category list omits it, but a
  later paragraph in the same section names it, and the cross-model `refusals-and-fallback` page now lists
  Haiku 5.5 among the models that return it. Haiku 5.5's taxonomy is now 5 categories, matching Sonnet 5.5.
  Bumped `last-verified` to 2026-12-07.
- **`_sources.md`**: flagged source #12 (`fable-5-1/whats-new-fable-5-1`) as moved — it now 307-redirects to
  the plain `fable-5-1/overview` page, which drops the "Refusals, fallback, and billing" section. Kept the
  fallback-target fact it supported (nothing found contradicts it) but flagged it as no longer independently
  verifiable from a live page. Added source #15 (`refusals-and-fallback`, untracked) and corrected a stale
  claim that its "rely on thinking instead" model list excluded Haiku 5.5 — it doesn't anymore (see above).
  Bumped `last-verified` to 2026-12-07 and added a cycle note.

### Flagged for a human
- Source #12's retirement means the "Fable 5.1 falls back to Opus 4.8 / Opus 5" fact (`models/fable.md`) now
  rests only on last cycle's reading, with no live per-model fallback-target page to re-check it against. If
  this matters, confirm via Anthropic support or the Models API's `allowed_fallback_models` field instead.
- Whether Fable 5.1's refusal taxonomy is still narrower than Fable 5.2's (3 vs. 5 named categories,
  `models/fable.md`) couldn't be confirmed or ruled out this cycle: the general `refusals-and-fallback` page's
  category table doesn't restrict `cyber`/`bio`/`frontier_llm`/`general_harms` by model, and Fable 5.1's own
  prompting page doesn't enumerate its categories either (links out instead). Left unchanged pending stronger
  evidence; a human may want to check directly.
- `.source-hashes.json` still only tracks the original seven URLs; Fable 5.2, Opus 5.5, Sonnet 5.5, and
  Haiku 5.5 remain unseeded (carried over from 0.7.5–0.7.8).

## prompt-crafting 0.7.8 — 2026-11-30

Scheduled reconcile cycle, triggered by drift issue #17. The issue flagged all seven hash-tracked sources as
changed on 2026-11-16 (immediately after the prior cycle re-baselined `.source-hashes.json` — most likely a
transient fetch failure, since every page was already current at that point) and flagged
`claude-prompting-best-practices` alone again on 2026-11-23.

### Checked (all re-fetched by hand this cycle)
- `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-5`, `prompting-claude-opus-5-5`,
  `prompting-claude-opus-4-8`, `prompting-claude-sonnet-5`, `prompting-claude-sonnet-5-5`,
  `prompting-claude-haiku-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`,
  `prompting-claude-fable-5-2` — all reconfirmed current. Model lists, effort defaults, thinking-disable
  rules, safeguard-refusal taxonomies and fallback scopes, computer-use toolset version strings, and the
  preserved-thinking/append-only-history model list all still match `techniques.md`,
  `techniques-advanced.md`, `examples.md`, and every file under `models/` exactly. The
  `claude-prompting-best-practices` hash change looks cosmetic (a code-sample or cross-link edit on
  Anthropic's side) — nothing in its content contradicts our docs.

### Changed
- **`models/sonnet.md`**: the "When to pick Sonnet" section still pointed to **Fable 5.1** for frontier
  capability — a stale cross-reference left over from before Fable 5.2 became the current Fable flagship in
  the 0.7.7 cycle. Fixed to point to Fable 5.2. Bumped `last-verified` to 2026-11-30.
- **`_sources.md`**: bumped `last-verified` to 2026-11-30 and added a cycle note on what was checked and
  found.

### Flagged for a human
- `.source-hashes.json` still only tracks the original seven URLs; Fable 5.2, Opus 5.5, Sonnet 5.5, and
  Haiku 5.5 remain unseeded, so hash-diffing still can't flag drift on them (carried over from 0.7.5–0.7.7).

## prompt-crafting 0.7.7 — 2026-11-16

Scheduled reconcile cycle. No new drift issue was open against the eleven hash-tracked sources — this cycle
re-fetched every tracked source (and the previously-untracked Opus 5.5 / Sonnet 5.5 / Haiku 5.5 pages) by
hand rather than reacting to a flagged diff, per the reference-freshness bot's standing instructions.

### Changed
- **Anthropic shipped Claude Fable 5.2 / Mythos 5.2, the new current Fable flagship — Claude Fable 5.1 /
  Mythos 5.1 is now a legacy model.** This was not caught by `check-sources` hash-diffing, because
  `prompting-claude-fable-5-2` had no hash entry to drift against; it surfaced from the Fable 5.1
  model-overview page's own "Claude Fable 5.1 is a legacy model, and Claude Fable 5.2 is the current Fable
  model" notice, followed up against the dedicated `prompting-claude-fable-5-2` page, `whats-new-fable-5-2`,
  and the now-updated `claude-prompting-best-practices` model-guidance table.
- **`models/fable.md`** rewritten with Fable 5.2 as the primary target (previously Fable 5.1). Carried
  forward everything still true of the family (brief outcome-led instructions, give-the-reason, state
  boundaries, memory system, agentic scaffolding) and added the Fable-5.2-specific guidance: effort
  calibration (re-sweep, don't port a 5.1 value), finishing the whole task (ordinary obstacles vs.
  deliberate blockers), approvals specificity, **"say who owns the code"** (a new high-leverage technique —
  an ownership sentence raised duplicate-code consolidation from <10% to ~75% of runs in Anthropic's
  testing, at a real token-count and unrequested-scope cost), keeping users informed during long turns (three
  levers), setting expectations for subagents, keeping caution from piling up across sessions, a migration
  checklist for prompts/harnesses built for earlier models, and "make reports easy to follow" for low-context
  readers. The safeguard-refusal taxonomy widened from Fable 5.1's three categories to five plus `null`,
  matching Sonnet 5.5's taxonomy; the fallback targets (Claude Opus 4.8 and Claude Opus 5) are unchanged from
  5.1. Former Fable-5.1-specific items (narrates less, one-tool-call-per-turn batching, dense prose,
  under-formatting, unmarked quoting, low-effort search triggering, whole-file rewrites, long-output
  double-drafting) moved into a new "If the target is Claude Fable 5.1 / Mythos 5.1 (legacy, previous
  generation)" section — flagged that the one-tool-call-per-turn issue is not mentioned on the 5.2 page and
  is likely resolved, pending re-test. The Fable 5 section and migration note were kept, lightly updated.
- **`examples.md`**: Example C re-targeted from Fable 5.1 to Fable 5.2 — the crafted prompt now uses the
  ownership sentence and the obstacles-vs-blockers finishing language instead of 5.1's "check your last
  paragraph for a promise" line, and closes with the plain-language reporting instruction. The "Why" section
  explains the swap.
- **`techniques.md` / `techniques-advanced.md`**: added Fable 5.2 / Mythos 5.2 everywhere Fable 5.1 was
  listed as part of a cross-model group (prefill removal, adaptive-thinking-only models, append-only-history
  models, the per-model-tuning pointer to `models/fable.md`); noted that the Fable-5.1-specific turn-scoped
  tool-call-batching workaround is not repeated on Fable 5.2's page.
- **`_sources.md`**: bumped `last-verified` to 2026-11-16; added source #13 (`prompting-claude-fable-5-2`,
  tracked) and #14 (`whats-new-fable-5-2`, untracked, cited only for the fallback-target and breaking-change
  facts); marked #8 (`prompting-claude-fable-5-1`) legacy; updated the reference-files-to-sources table, the
  per-model-pages and effort/thinking volatile items, and the refusal-taxonomy volatile item for the new
  Fable 5.2 facts; added a note that hash-diffing is structurally unable to discover a brand-new page like
  Fable 5.2 — only a source-by-source fetch catches that, which is what this cycle did.

### Confirmed unchanged (no edit)
- `overview`, `claude-prompting-best-practices` (aside from the Fable 5.2 additions above),
  `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and `prompting-claude-haiku-5-5` — all
  re-fetched and reconfirmed current: no new "5.6" generation for Opus, Sonnet, or Haiku; effort defaults,
  thinking-disable rules, and safeguard-refusal taxonomies for all three all match `models/opus.md`,
  `models/sonnet.md`, and `models/haiku.md` as they stand. Fable is the only family that moved this cycle.

### Flagged for a human
- **`.source-hashes.json` still needs four URLs added** (seeded `null`): `prompting-claude-fable-5-2` (new
  this cycle), `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and `prompting-claude-haiku-5-5`
  (flagged every cycle since 0.7.3/0.7.4, still unresolved) — out of scope for this refresh, owned
  exclusively by the `check-sources` Action.
- **`plugin.json` / `SKILL.md` are still at `0.7.0`** while this changelog has moved through 0.7.1–0.7.7 —
  flagged every cycle since 0.7.4, still unresolved. A maintainer should bump both for `validate.py`'s
  version-parity check.
- Nothing ambiguous turned up in the Fable 5.2 facts used here — the fallback targets, refusal categories,
  and breaking API changes are all stated plainly on the fetched pages, not inferred.

## prompt-crafting 0.7.6 — 2026-11-09

Reconcile cycle triggered by drift issue #15 (seven of the eleven tracked sources flagged changed by
`check-sources`: `overview`, `claude-prompting-best-practices`, `prompting-claude-opus-4-8`,
`prompting-claude-fable-5`, `prompting-claude-sonnet-5`, `prompting-claude-opus-5`,
`prompting-claude-fable-5-1`). Re-fetched all seven, plus the four not yet hash-tracked
(`prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, `prompting-claude-haiku-5-5`, and the dedicated
`preserved-thinking` page) to cross-check the volatile items that reference them.

### Fixed
- **`models/fable.md`'s Fable 5.1 refusal-fallback target had been flagged "unconfirmed" for four
  consecutive cycles.** The dedicated Fable 5.1 prompting page (#8) still doesn't name a fallback model
  itself, but its linked "What's new in Claude Fable 5.1" page states it plainly: *"The permitted fallback
  targets for Claude Fable 5.1 are Claude Opus 4.8 and Claude Opus 5."* Updated `models/fable.md`'s
  "Safety & fallback" section and `examples.md`'s Example C (which had been asserting a bare "Opus 4.8
  fallback" for Fable 5.1 without that page ever actually confirming it) to name both permitted targets.
  Added that "What's new" page to `_sources.md` as source #12, explicitly untracked (cited only for this one
  fact, not added to `.source-hashes.json` — out of scope, owned by the `check-sources` Action).

### Confirmed unchanged (no edit)
- All seven sources issue #15 flagged reconciled against the live docs: no 404s or moved URLs. The
  model-specific guidance table, the prefill-removal wording ("Claude 4.6 models and Claude Mythos
  Preview"), the "rely on thinking instead" cross-model list (Fable 5.1, Fable 5, Opus 5.5, Opus 5, Sonnet
  5.5), the Opus 5 page's "Reasoning in the response" section (confirmed present, matching the 0.7.5 fix),
  the Opus 4.8 design house-style and computer/browser toolset version strings, the Sonnet 5 effort
  ladder/tokenizer/sampling-param constraints, and the Fable 5 / Fable 5.1 effort, narration, and
  safety-classifier content (aside from the fallback-target fix above) all still match
  `techniques.md`/`techniques-advanced.md`/the relevant `models/*.md` file. The hash drift on these seven
  traces to prose/ordering changes in the article bodies, not to any volatile fact tracked here.
- Also re-verified (not hash-tracked yet): `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and
  `prompting-claude-haiku-5-5` — the safeguard-refusal taxonomies (3/5/4 categories respectively), the
  server-side fallback scope per model, and the effort/thinking defaults all still match
  `models/opus.md`/`models/sonnet.md`/`models/haiku.md`. The dedicated `preserved-thinking` page's
  enforcement table confirms the 2026-08-31 account-creation cutoff and the "Claude 5.1 and later models"
  framing are unchanged; it also documents a Claude-Mythos-5.1-specific exception (400 regardless of account
  age) not folded into our docs as below this library's bar for per-model nuance.
- `techniques.md`, `techniques-advanced.md`, `models/opus.md`, `models/sonnet.md`, `models/haiku.md` checked
  against their backing sources and found current; left untouched (their `last-verified` headers are
  unchanged).

### Changed
- `_sources.md`: bumped `last-verified` to 2026-11-09. Added source #12 (untracked). Reworded the
  Fable-family refusal/fallback volatile note to record the resolution above, and the preserved-thinking
  note to record this cycle's re-verification and the new Mythos 5.1 nuance.

### Flagged for a human
- **Issue #15 can be closed once this PR merges** — all seven pages it named reconfirmed current; the only
  substantive change shipped here is the long-standing Fable 5.1 fallback-target fix, not a reaction to new
  drift on any of the seven.
- **`plugin.json` / `SKILL.md` are still at 0.7.0** while this changelog has moved through 0.7.1–0.7.6 —
  flagged every cycle since 0.7.4 and still unresolved.
- **`.source-hashes.json` still needs `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and
  `prompting-claude-haiku-5-5` added** (seeded `null`) — flagged again since the 0.7.3 cycle, still
  unresolved. Out of scope for this refresh (owned exclusively by the `check-sources` Action). The new
  source #12 added to `_sources.md` this cycle is deliberately **not** meant for hash-tracking — it's cited
  for one fact, not distilled as a reference file's primary source.

## prompt-crafting 0.7.5 — 2026-11-02

Reconcile cycle triggered by drift issue #13 (`claude-prompting-best-practices`, `prompting-claude-fable-5`,
`prompting-claude-fable-5-1` flagged changed). Re-fetched all three, plus `prompting-claude-opus-5` after the
best-practices page's own cross-model note on CoT prompting surfaced a discrepancy worth checking against its
dedicated page.

### Fixed
- **`models/opus.md`'s "If target is Claude Opus 5" delta section was wrong about refusal categories.** It
  stated the Opus 5 page named neither a biology nor a reasoning-extraction safeguard, both "new on Opus 5.5."
  The live Opus 5 page now carries its own **"Reasoning in the response"** section documenting the
  `reasoning_extraction` refusal category — confirmed independently by the best-practices page's cross-model
  CoT note, which lists Claude Opus 5 alongside Opus 5.5, Fable 5.1, Fable 5, and Sonnet 5.5 as models where
  asking for reasoning as response text "may be declined." Only **biology** is actually new to Opus 5.5;
  `reasoning_extraction` is shared with Opus 5. Corrected the Opus 5.5 "Safeguard refusals" section header
  (now "one category new since Opus 5") and body, and the Opus 5 delta bullet, to match.

### Changed
- `_sources.md`: bumped `last-verified` to 2026-11-02. Reworded the preserved-thinking volatile note — the
  best-practices page's migration section now frames the affected set as a version threshold ("Claude 5.1 and
  later models") rather than the enumerated list used last cycle; same four models either way (Fable 5.1,
  Opus 5.5, Sonnet 5.5, Haiku 5.5), still confirmed not Opus 5 or Sonnet 5. Reworded the refusal-taxonomy
  volatile note to record the Opus 5 finding above, and refreshed this cycle's reconfirmation dates on the
  Fable 5.1 false-positive triggers and the still-unresolved Fable 5.1 refusal-fallback target.

### Confirmed unchanged (no edit)
- `claude-prompting-best-practices`, `prompting-claude-fable-5`, and `prompting-claude-fable-5-1` (the three
  sources issue #13 flagged) reconciled against the live docs: no 404s or moved URLs, and the model-specific
  guidance table, prefill-removal wording, adaptive-thinking defaults, and Fable 5 / Fable 5.1 scaffolding and
  safeguard content all still match `techniques.md`, `techniques-advanced.md`, and `models/fable.md` — the one
  real defect found this cycle (above) traced to our own distillation lagging an already-live Opus 5 page, not
  to a change on any of the three flagged pages. Fable 5.1's refusal-fallback target is still not named on its
  own page (still defers to the untracked "what's new" page, unresolved for four cycles now).
- `examples.md` checked against its backing material and found current; left untouched.

### Flagged for a human
- **Issue #13 can be closed once this PR merges** — all three pages it named reconfirmed current; the only
  substantive change shipped here is a correction to our own `models/opus.md`, not a reaction to source drift.
- **`plugin.json` / `SKILL.md` are still at 0.7.0** while this changelog has moved through 0.7.1–0.7.4 and now
  0.7.5 — flagged in the 0.7.4 entry and still unresolved. A maintainer should bump both to keep
  `validate.py`'s version-parity check meaningful.
- **`.source-hashes.json` still needs `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and
  `prompting-claude-haiku-5-5` added** (seeded `null`) — flagged again since the 0.7.3 cycle, still unresolved.
  Out of scope for this refresh (owned exclusively by the `check-sources` Action).

## prompt-crafting 0.7.4 — 2026-10-12

Reconcile cycle triggered by drift issue #12 (two check-sources runs, 2026-09-28 and 2026-10-05, flagged
nearly every tracked URL). Re-fetched all eleven now-tracked sources. **Anthropic shipped dedicated prompting
pages for Claude Sonnet 5.5 and Claude Haiku 5.5**, named alongside Opus 5.5 on the best-practices page's
model-guidance table — all three Claude families now have a current-generation flagship with its own
prompting page. Haiku's is the **first dedicated Haiku prompting page ever published**.

### Added
- **Source #10 — `prompting-claude-sonnet-5-5`** (current Sonnet flagship). Recalibrated effort (don't port
  Sonnet 5 settings), a new lowest-thinking setting `thinking: {type: "between_tools"}` distinct from
  `disabled` (Sonnet 5.5 has no `disabled` mode), initiative/scope steering at low vs. high effort, JSON output
  on reasoning tasks, user-facing progress updates, tool use in chat, a mid-turn-user-message
  prompt-injection misread and its fix, coding-task verification, tolerant tool-call handling, vision tooling,
  and a 5-category safeguard-refusal taxonomy (`cyber`/`bio`/`frontier_llm`/`reasoning_extraction`/
  `general_harms`) with fallback retrying only two of the five categories.
- **Source #11 — `prompting-claude-haiku-5-5`** (current Haiku flagship) — **Haiku's first dedicated
  prompting page**, and the first Haiku generation with `effort` levels at all (replacing `budget_tokens`).
  Search grounding via today's date, JSON output with custom tools, early-stopping prevention in long agent
  prompts, coding verification, the same mid-turn-user-message injection misread as Sonnet 5.5, chatbot
  system-prompt adherence, a 4-category refusal taxonomy (no `reasoning_extraction`), and **no server-side
  fallback at all**.
- `models/sonnet.md` **restructured to target Sonnet 5.5 primarily** (mirroring `models/opus.md`'s Opus
  5.5-over-5 structure): all of the above, with Sonnet 5's own tuning (simple `high`-default effort,
  `disabled`-mode thinking, tokenizer/sampling-param constraints, code-review harness guidance, computer-use
  toolsets) kept in a dedicated "If the target is Claude Sonnet 5" delta section.
- `models/haiku.md` **rewritten to target Haiku 5.5 primarily** — the first time this file has had a real
  dedicated source instead of deriving entirely from the cross-model best-practices page. Haiku 4.5's old
  content (tighter/more explicit prompting, heavy multishot, no prefill, `budget_tokens`) moved to a closing
  "Legacy: Claude Haiku 4.5" section.
- `techniques-advanced.md`: a new cross-model note under "Tool use & agentic systems" — never put user-authored
  text inside a `tool_result` block, and don't place harness reminders immediately after one on every turn;
  Sonnet 5.5 and Haiku 5.5 can both misread text in that position as prompt injection and ignore or
  challenge it.

### Changed
- `_sources.md`: bumped `last-verified` to 2026-10-12; added sources #10–#11; updated the reference-files
  table (`models/sonnet.md` and `models/haiku.md` now each have a primary + delta/legacy source like
  `models/opus.md` and `models/fable.md` already did); rewrote the effort/thinking, refusal-category, and
  preserved-thinking volatile-items notes to cover all three current-generation flagships without assuming
  parity across families (the refusal taxonomy, the fallback scope, and the disable mechanism for thinking
  all differ model-to-model this cycle).
- `techniques.md` (item 15) and `techniques-advanced.md` (extended-thinking volatile note): prefill-removal
  and thinking-default model lists now include Sonnet 5.5 and Haiku 5.5.

### Confirmed unchanged (no edit)
- `overview`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`, `prompting-claude-opus-5`,
  `prompting-claude-opus-4-8` reconfirmed against the live docs this cycle — no 404s or moved URLs, no drift
  in the Fable 5/5.1 refusal-fallback-to-Opus-4.8 target, the three Fable 5.1 safeguard-false-positive
  triggers, or the Sonnet 5 / Opus 4.8 computer-use toolset version strings.
- `examples.md` checked against its backing material and found current; left untouched.

### Flagged for a human
- **`.source-hashes.json` is still missing `prompting-claude-opus-5-5`** from the 0.7.3 cycle, and now also
  needs `prompting-claude-sonnet-5-5` and `prompting-claude-haiku-5-5` added (all three seeded `null`).
  Editing that file is out of scope for this refresh (owned exclusively by the `check-sources` Action) — a
  maintainer needs to add all three in one pass so drift detection actually covers the current flagships.
- This PR does not bump `plugin.json` / `SKILL.md` version frontmatter (out of scope for this cycle — only
  `references/**` and this changelog were touched). A maintainer should bump both to **0.7.4** to keep
  `validate.py`'s version-parity check passing, matching this changelog header.
- `frontier_llm` is a refusal category new to this cycle, seen only on the Sonnet 5.5 and Haiku 5.5 pages —
  worth checking next cycle whether Opus 5.5 and the Fable family pick it up too.
- Fable 5.1's refusal-fallback target is still not named on its own page (still defers to the untracked
  "what's new" page) — unresolved for three cycles now; worth deciding whether to start tracking that page.

## prompt-crafting 0.7.3 — 2026-09-28

Reconcile cycle against all eight now-tracked sources (the seven from prior cycles plus the newly-discovered
Opus 5.5 page). **Claude Opus 5.5 is now Anthropic's current Opus flagship**, with its own dedicated prompting
page (`prompting-claude-opus-5-5`) that the best-practices page's model-guidance table and the Opus 4.8 page's
own migration links already pointed to — this had gone untracked. Opus 5 is now the previous Opus generation;
its page is unchanged and still live. The other six previously-tracked pages (overview, best-practices, Fable
5, Sonnet 5, Opus 4.8, Fable 5.1) reconfirmed unchanged — no 404s or moved URLs, no drift in any other
volatile item (Fable 5.1 preserved-thinking 400 still accounts created on/after 2026-08-31 and not universal,
its `drop_block` escape hatch unchanged, the two mid-conversation system-message betas at the same header
dates, the three Fable 5.1 safeguard-false-positive triggers unchanged, no dedicated Haiku page).

### Added
- **Source #9 — the dedicated `prompting-claude-opus-5-5` page** (current Opus flagship). Not yet in
  `.source-hashes.json` — that file is out of scope for this refresh (owned exclusively by the check-sources
  Action); it needs `prompting-claude-opus-5-5` added, seeded `null`, before drift detection covers it.
- `models/opus.md` **restructured to target Opus 5.5** (mirroring how `models/fable.md` targets 5.1 over 5):
  effort default drops to `medium` (from `high`) and thinking can no longer be disabled at all; four-step
  migration guidance for integrations that ran Opus 5 with thinking disabled; two new safeguard-refusal
  categories (biology, `reasoning_extraction`); unattended-run text-only-turn-end handling; progress-update
  mechanics (`display: "updates"`, turn-scoped nudges); preserved-thinking / append-only-history behavior
  (same shape as Fable 5.1's `drop_block` opt-in); multi-app exploration and multiagent time-budget guidance;
  chat-specific thinking instructions; the `<pasted_content>` marking pattern for indirect-injection
  resistance; and updated vision/frontend-defaults notes. Opus 5's own tuning (effort `high` default,
  disable-able thinking, verbosity/over-verification/subagent notes) is kept in a dedicated delta section;
  the legacy Opus 4.8 notes (design house-style, computer-use toolsets) move to their own closing section.
- `_sources.md`, `techniques.md`, `techniques-advanced.md`, `models/sonnet.md`: updated every Opus-version
  reference affected by the new flagship — the prefill-removal and always-on-thinking model lists now include
  Opus 5.5, the effort/thinking volatile-items note distinguishes Opus 5.5 (`medium` default, no disable) from
  Opus 5 (`high` default, disable ≤ `high`), and Sonnet's "when to step up" note now points to Opus 5.5.

### Confirmed unchanged (no edit)
- No dedicated Haiku prompting page — reconfirmed 404 on `prompting-claude-haiku-4-5` again.
- Fable 5.1's refusal-fallback target is still not named on its own page (still points at the untracked
  "what's new" page) — `models/fable.md` continues to flag rather than assert it.
- `techniques.md` (aside from the Opus 5.5 prefill-list addition), `techniques-advanced.md` (aside from the
  thinking-default addition), `examples.md`, `models/fable.md`, and `models/haiku.md` checked against their
  backing sources and found otherwise accurate.

### Changed
- `_sources.md`: bumped `last-verified` to 2026-09-28, added source #9, reworded #3's description (previous
  generation, not current flagship), updated the reference-files table and volatile-items notes.

## prompt-crafting 0.7.2 — 2026-09-21

Routine reconcile cycle against all seven tracked sources (re-run of the 2026-09-14 cycle in PR #11, 7 days
later). All seven pages reconfirmed unchanged against the live docs — no 404s or moved URLs, and no drift in
any volatile item: effort ladders/defaults, adaptive-thinking defaults, the Sonnet 5 tokenizer/sampling-param
constraints, computer/browser toolset versions, the Fable 5 → Opus 4.8 fallback target, the Fable 5.1
preserved-thinking 400 (still accounts created on/after 2026-08-31, still not universal) and its
`drop_block` escape hatch, the two mid-conversation system-message betas (same header dates, still beta),
the three Fable 5.1 safeguard-false-positive triggers, and the Claude Mythos Preview note.

### Confirmed unchanged (no edit)
- No dedicated Haiku prompting page — reconfirmed 404 on `prompting-claude-haiku-4-5` again.
- Fable 5.1's refusal-fallback target is still not named on its own page (still points at the untracked
  "what's new" page) — `models/fable.md` continues to flag rather than assert it.
- `techniques.md`, `techniques-advanced.md`, `examples.md`, and all four `models/*.md` files checked against
  their backing sources and found accurate; left untouched (their `last-verified` headers are unchanged).

### Changed
- `_sources.md`: bumped `last-verified` to 2026-09-21 and refreshed the volatile-items notes to record this
  cycle's reconfirmations (no substantive change).

## prompt-crafting 0.7.1 — 2026-09-14

Routine reconcile cycle against all seven tracked sources. Six of seven pages (overview, best-practices,
Opus 5, Fable 5, Sonnet 5, Opus 4.8) reconfirmed unchanged — effort ladders/defaults, adaptive-thinking
defaults, the Sonnet 5 tokenizer/sampling-param constraints, computer/browser toolset versions, refusal
categories, and the Claude Mythos Preview note all still match. No 404s or moved URLs. The Fable 5.1 page
(#8) surfaced two genuinely new, high-leverage details:

### Added
- `models/fable.md`: the opt-in `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` escape
  hatch (beta, `thinking-binding-controls-2026-08-01`) that drops invalidated thinking blocks instead of
  erroring, alongside the existing append-only-history guidance.
- `models/opus.md`: Claude Code only auto-adds a subagent-delegation-damping instruction on Opus 5 when
  using its `claude_code` system-prompt preset — call this out so a custom/omitted system prompt still gets
  one.

### Confirmed unchanged (no edit)
- Preserved-thinking enforcement date (accounts created on/after 2026-08-31) — still not universal.
- Turn-scoped/mid-conversation system message betas — same header dates
  (`mid-conversation-system-clear-at-2026-08-21`, `thinking-display-updates-2026-08-18`).
- No dedicated Haiku prompting page — reconfirmed 404 on `prompting-claude-haiku-4-5`.
- Fable 5.1's refusal-fallback target is still not named on its own page (points at the untracked
  "what's new" page) — `models/fable.md` keeps flagging rather than asserting it.

## session-handoff 0.1.0 — 2026-10-05

### Added
- **New plugin `session-handoff` with the `handoff` skill** (`/handoff [next focus]`). For the
  "the context is full, I'm restarting" moment: it updates the project's own state files (found
  through `CLAUDE.md` / `AGENTS.md` rules first, the usual names second), persists what would die
  with the session (scratchpad files, worktrees, unapplied changes, running processes), then writes
  a 10–25 line resume prompt in the user's language that points to the files instead of copying
  them, prints it in one code block and copies it to the clipboard. No questions, no subagents, no
  re-exploring; no commit unless the project says so.

## repo — 2026-09-07

### Fixed
- **`check-sources` reported every tracked URL as changed on every run.** `normalize()` hashed the whole
  page's visible text, which on these docs includes the cookie banner, the **full left nav**, and the
  marketing footer. One nav entry — adding the Fable 5.1 page — changed the shared chrome on *all seven*
  pages at once, so the detector flagged the entire set as drifted while the article bodies were untouched.
  Three auto-reconcile PRs (#7, #8, #10) were closed as superseded after being sent to re-derive work by
  these false alarms. `normalize()` now scopes to the page's `<article>` (falling back to `<main>`, then the
  whole document) before stripping tags. Verified against the live pages: a simulated nav + footer edit no
  longer flips the hash, an article-body edit still does.
- Stored hashes nulled in the same commit so the next scheduled run re-baselines under the new normalizer
  — a baseline is not drift, so no issue is opened. The requirement is documented in the script and in the
  hash file's `_comment`.

### Added
- `check_sources.py --selftest` — offline assertions that chrome (nav, footer, cookie banner, scripts) stays
  out of the hash and that both container fallbacks work.

## prompt-crafting 0.7.0 — 2026-09-07

Reconcile cycle against all six tracked sources (all six drifted; issue #9) plus one new page.

### Added
- **Source #8 — the dedicated `prompting-claude-fable-5-1` page** (Fable 5.1 / Mythos 5.1). Tracked in
  `.source-hashes.json` seeded `null`; the `check-sources` Action captures its baseline on the next run.
- **`models/fable.md` now targets Fable 5.1 / Mythos 5.1**, with the Fable 5 / Mythos 5 deltas kept in a
  closing section rather than a second file. New 5.1 material: effort re-sweep (names don't map across
  models; `medium` ≈ Fable 5 at lower cost), quieter narration and how to get progress updates back,
  tool-call batching in coding loops, append-only history / preserved thinking, mannered-prose density,
  chat **under**-formatting, unmarked quoting of retrieved sources, finishing the whole task, scope and
  test sprawl, low-effort search triggering, targeted edits over whole-file rewrites, `xhigh`/`max` output
  headroom, client-side compaction summaries, async subagents, and vision crop/zoom.
- `techniques-advanced.md`: **keep the history append-only** (per-turn reminders as turn-scoped system
  messages; editing earlier turns invalidates later thinking blocks on Fable 5.1).
- `models/sonnet.md`: interactive-coding-product guidance (front-load the spec in the first turn) and the
  anti-"AI slop" frontend directive.

### Changed
- **Two Fable 5 instincts now invert on 5.1** and the file says so: brevity/anti-over-elaboration lines and
  inherited anti-formatting rules suppress behavior 5.1 doesn't have. Example C in `examples.md` is retuned
  to the 5.1 idiom (last-paragraph check, follow-up rule, stand-alone recap).
- `SKILL.md`: `--model fable` now resolves to **Fable 5.1 / Mythos 5.1**; selector table and craft-step
  references updated.
- Prefill removal (`techniques.md` #15) now names the *last* assistant turn only, the full 5-series, and
  **Claude Mythos Preview**.
- Computer-use guidance in `models/sonnet.md` / `models/opus.md`: `computer_toolset_20260801` and the
  `browser_toolset_20260801` browser-use tool alongside the older `computer_20251124`.

### Fixed
- **Resolved the open "what is Claude Mythos Preview" question** (ROADMAP, flagged by the routine on
  2026-08-03): the best-practices page names it as a distinct model linking to anthropic.com/glasswing, not
  alternate naming for Mythos 5. Recorded in `_sources.md` volatile items so it isn't re-flagged; ROADMAP
  item removed.
- Opus/Sonnet "step up to Fable 5 for frontier capability" pointers now say Fable 5.1.
- `models/haiku.md` header listed a stale set of per-model pages; 404 on `prompting-claude-haiku-4-5`
  reconfirmed this cycle.

## repo — 2026-08-07

### Added
- **`validate.py` now enforces version parity**: every plugin's `plugin.json` must declare a
  `MAJOR.MINOR.PATCH` version, and any skill that declares a `version:` in its frontmatter must match its
  plugin's. prompt-crafting shipped 0.6.0 and 0.6.1 with the manifest bumped and the skill frontmatter left
  at 0.5.2, and CI stayed green through both — the install-safety gate now catches it.

## maintenance 0.2.0 — 2026-08-07

### Changed
- **`refresh-references` SKILL.md is now the single source of truth for the reconcile procedure.** The
  claude.ai auto-reconcile routine used to carry its own paraphrase of the same steps; the two had drifted
  apart. The routine prompt now reads the skill from the repo at run time and carries only what's specific to
  running unattended — scope, delivery (paths A/B/C), and notification. Changing the reconcile means editing
  the skill; the routine prompt only needs re-pasting when delivery rules change.

### Fixed
- **The skill told maintainers they could hand-refresh `.source-hashes.json`** ("or refresh it if you have a
  local script for it") — the exact thing the routine forbids, since the `check-sources` Action owns that
  file. Now a Hard boundary: never edit it; adding or retiring a tracked URL is a Step 4C escalation.
- **Closing the `check-sources` drift issue** is now part of Step 6. It was in the maintainer's head and in
  the routine prompt, but nowhere in the skill.
- **Stale volatile-items example** — Step 3 still cited "`none` reasoning mode", left over from the
  pre-0.4.0 multi-vendor era. Replaced with the current Claude set (prefill removal, adaptive thinking,
  refusal categories/fallback, Sonnet 5 API constraints, Structured Outputs).

### Added
- **Interactive vs unattended modes** — the skill was written for a human-in-the-loop only, so the routine
  had to override it implicitly. Now explicit: unattended runs don't pause for approval but must escalate
  ambiguity rather than guess.
- **Step 4 (decide: reconcile or escalate)** — the A/B/C judgment now lives in the skill, where the *what*
  belongs; the routine keeps only the *how* (which GitHub artifact to open). Escalating is framed as a
  success, and B+C can be combined.
- **Branch from current `origin/main`** (Step 1) — PRs #7 and #8 were both cut from a stale base and both
  closed as superseded, having redone work that already shipped.
- **Version-parity reminder** (Step 6) — bump `plugin.json` and the skill's `version:` frontmatter together;
  nothing in CI enforces this.
- Confirm a 404/redirect with `curl -I` before acting on it (Step 2), and treat a bytes-changed /
  facts-identical page as the no-op it is (Step 3).

## prompt-crafting 0.6.2 — 2026-08-07

### Fixed
- `SKILL.md`'s `version:` frontmatter was stuck at **0.5.2** while `plugin.json` said 0.6.1 — the 0.6.0 and
  0.6.1 releases bumped the manifest but not the skill. Both now read the same version.

### Maintenance
- Closed **PR #8** (auto-reconcile, 2026-08-03 cycle) as superseded — like PR #7 it was branched from a base
  predating the manual 0.6.0/0.6.1 pass and re-derived changes already on `main` (Opus 5 tracking, the
  `prompting-tools` retirement, the stale Opus-4.x qualifier). The one new item it surfaced — the **"Claude
  Mythos Preview"** naming on the best-practices page — moved to `ROADMAP.md` for a deliberate decision.

## prompt-crafting 0.6.1 — 2026-07-28

### Changed
- **Retired dead source #5 (`prompting-tools`).** The Console prompt-tools page now 307-redirects to
  `claude-prompting-best-practices` (#2), and the Console prompt generator/improver + Workbench are sunsetting
  2026-08-17. Removed it from `.source-hashes.json` tracking (its normalized content already mirrored #2),
  marked its `_sources.md` row retired, and repointed the template-variable citation to #2 (the
  `{{double_bracket}}` convention is still demonstrated there). No technique was dropped.
- **Added the "parallel tool calls" technique** to `techniques-advanced.md` — independent tool calls run in
  parallel by default; a one-line system-prompt nudge pushes it to ~100% (distilled from #2).

### Notes
- Salvaged from the auto-reconcile routine's **PR #7** (its 2026-07-27 cycle), which caught these two items the
  0.6.0 manual pass missed. PR #7 closed as superseded by 0.6.0 + this patch; drift issue #6 closed. Two
  further additive topics it surfaced — cross-model **context awareness** and **reduce-file-creation** — moved
  to `ROADMAP.md` for a deliberate distill rather than an automated guess.

## prompt-crafting 0.6.0 — 2026-07-28

### Added
- **Claude Opus 5 (`claude-opus-5`) — the new Opus flagship — added to the per-model tuning matrix.** Rewrote
  `references/models/opus.md` from the dedicated *Prompting Claude Opus 5* page (now source #3). Opus 5 is
  built for complex agentic coding + enterprise work and is the recommended default ("start with Opus 5"; step
  up to Fable 5 only for frontier capability). `--model opus` now loads Opus 5 tuning; the SKILL model
  selector, README model lists, and the skill footer all name Opus 5.

### Changed
- **Opus effort + thinking defaults moved with Opus 5** (distinct from now-legacy Opus 4.8):
  - **Effort defaults to `high`** (Opus 4.8 recommended `xhigh` for coding/agentic); `low`/`medium` are now
    efficient enough to use liberally as the primary cost/latency control, with `xhigh` for demanding
    coding/agentic. Migrating prompts should re-run an effort sweep — the cost/quality curve moved.
  - **Adaptive thinking is now ON by default** (a flip from Opus 4.8's off-by-default) and can be **disabled
    only at effort ≤ `high`**. Updated `techniques-advanced.md`'s cross-model thinking note (Opus 5 + Sonnet 5
    on by default; legacy Opus 4.8 / Sonnet 4.6 off; Fable 5 / Mythos 5 always on).
  - New Opus 5 tuning captured: longer default verbosity + written-deliverable length (prompt for concision),
    readier agentic narration (tune cadence), **self-verification without prompting** (remove legacy "verify"
    instructions — they now cause over-verification), scope-widening (constrain for narrow tasks), readier
    subagent delegation (cap it), correction-narration control, and the thinking-disabled artifacts
    (tool-call-as-text, internal XML-tag leakage → prefer thinking-on at low effort). 1M context (default and
    max), 128k output, no manual `budget_tokens`.
- The Opus-4.8-only sections (cream/`#F4F1EA` design house-style, computer-use resolutions) are **not** on the
  Opus 5 page, so they were dropped from `models/opus.md` — kept only as a pointer to the legacy Opus 4.8 page
  (#7) rather than fabricated for Opus 5.

### Maintenance
- **Sourced against live docs (2026-07-28).** Repointed source #3 → `prompting-claude-opus-5` and moved the
  legacy Opus 4.8 page to #7 in `_sources.md`; seeded the Opus 5 URL `null` in `.source-hashes.json` (the
  check-sources Action captures its baseline hash on the next run — existing hashes untouched). Bumped
  `last-verified` to 2026-07-28 on every touched file. Opus 4.8 / 4.7 / 4.6 are now labeled **legacy**.
  Re-verified the **Fable 5 fallback target is still Claude Opus 4.8** on the live Fable page (unchanged — left
  `models/fable.md` and `examples.md` as-is). Current model set: Fable 5, Mythos 5, Opus 5, Sonnet 5, Haiku
  4.5 (still no dedicated Haiku prompting page). Bumped `prompt-crafting` to 0.6.0.
- **Scheduled reference-freshness check (routine run, 2026-07-06):** re-fetched all 6 tracked source URLs
  in `_sources.md` and reconciled `claude-prompt-crafting`'s reference library.
  - **`models/opus.md` was missing two sections that exist on the live Opus 4.8 prompting page** and were
    already distilled for Sonnet 5 in `models/sonnet.md`: **Design and frontend defaults** (Opus 4.8's
    persistent default house style — warm cream/off-white ~`#F4F1EA` backgrounds, serif display type,
    terracotta/amber accent — and the two reliable ways to break it) and **Computer use** (resolution support
    up to 2576px / 3.75MP; 1080p as the performance/cost balance, 720p/1366×768 for cost-sensitive work).
    Added both, matching the depth already given to Sonnet.
  - **`models/fable.md`:** added two scaffolding tips from the live Fable 5 page's "Recommended scaffolding
    changes" section that weren't yet distilled — aiming at the top of one's difficulty range (testing Fable 5
    only on simpler workloads undersells it), and preferring fresh-context verifier subagents over self-critique
    for long-running tasks.
  - All other tracked facts were re-verified with **no drift**: prefill removal (4.6+ and the 5-series),
    the Opus 4.8 and Sonnet 5 effort ladders and defaults, Sonnet 5's adaptive-thinking-on-by-default /
    removed `budget_tokens` / rejected sampling params / new tokenizer, the Fable 5 / Mythos 5 refusal
    categories (`reasoning_extraction`, offensive-cyber, bio/life-sciences) and Opus 4.8 fallback, and the
    prompt-generator/template-variable docs (`prompting-tools`). Reconfirmed `prompting-claude-haiku-4-5`
    still 404s — no dedicated Haiku prompting page yet.
  - Bumped `last-verified` to 2026-07-06 in `_sources.md`, `models/opus.md`, and `models/fable.md`.
    `techniques.md`, `techniques-advanced.md`, `models/sonnet.md`, `models/haiku.md`, and `examples.md` were
    checked against their sources and found current; their `last-verified` headers are unchanged.

## mac-cleanup 0.1.0 — 2026-07-17

### Added
- **New plugin `mac-cleanup` with the `reclaim-disk-space` skill** — safely reclaim SSD/disk space
  on an **Apple Silicon (M-series) Mac**. It runs a strict two-phase flow whose #1 requirement is
  **zero irreversible data loss**: **Phase 1** scans **read-only** (never mutating) and produces a
  ranked report of reclaimable space; **Phase 2** removes **only what the user approves, batch by
  batch**, Trash-first, blocking after every batch. Registered in `marketplace.json`; installs via
  `/plugin install mac-cleanup@skill-forge`.
- **Packaged from a fact-checked, red-teamed source prompt** (developed with the `prompt-crafting`
  skill), with its full safety architecture preserved: the 10 absolute safety rules (Trash-first + confirm
  moved; VM/container images report-only; account for APFS snapshots / purgeable / iCloud stubs;
  never `sudo`; app-quit-vs-daemon-running; FDA-denied ≠ empty), Phase-1 command safety, and the
  per-batch authorization protocol (empty-Trash is a dedicated final PERMANENT batch) all live in
  `SKILL.md` and load every invocation.
- **Progressive-disclosure references** loaded at the step that needs them: `references/scan-catalog.md`
  (Tier A/B/C candidates + exact sizing commands + verify-before-listing predicates),
  `references/report-format.md` (report spec + a worked example), and `references/reclaim-commands.md`
  (argv-safe Trash / `tmutil` / `brew` / `docker` / `simctl` / `pnpm` / `go` recipes).
- **Verified against live macOS 26.3 (Apple Silicon) on 2026-07-17** (each reference carries a
  verification header). Findings folded in: resolve the pnpm store via `pnpm config get store-dir`
  (plain `pnpm store path` can trigger a Corepack download) and the Go module cache via
  `go env GOMODCACHE`; `xcrun simctl` can provision CoreSimulator components on first run even with
  Xcode installed, so `xcode-select -p` guarding is necessary but not sufficient; read used/free from
  the `/System/Volumes/Data` volume, not the sealed `/`. Uses broad `Bash` (a cleanup skill needs it
  in both phases) — CI's read-only `allowed-tools` guard only applies to `*-prompt-crafting` skills.

## prompt-crafting 0.5.2 — 2026-07-03

### Changed
- **Clarified that `--model` sets the *target* model — the model the crafted prompt will *run on* — not the
  runtime session.** Sharpened the flag description (Step 0 + README) and made the alignment checkpoint state
  both when they differ (e.g. "crafting on Opus 4.8 · tuned for **Fable 5**"). No behavior change — the flag
  always meant the destination model (you craft *on* Opus but *for* Fable); the wording just invited confusion.

## prompt-crafting 0.5.1 — 2026-07-03

### Added
- **Automated reference reconcile.** A scheduled [claude.ai routine](docs/auto-reconcile-routine.md) re-verifies
  the sources weekly and, when they've drifted, reconciles the references and opens a **pull request** for review
  (subscription-billed, no API key; the PR is the review gate). Adds `.github/workflows/notify-pr.yml` (emails the
  maintainer on `auto/refresh*` PRs, inert until SMTP secrets are set) and `docs/auto-reconcile-routine.md` (routine
  prompt + setup). Its first run (PR #4) autonomously shipped the Sonnet 5 refresh below.

### Maintenance
- **Refreshed `claude-prompt-crafting` references against the live docs (2026-07-03): Anthropic shipped a
  dedicated Claude Sonnet 5 prompting page** (`prompting-claude-sonnet-5`) since the last cycle, replacing the
  "no dedicated Sonnet page" note from 0.5.0. Rewrote `models/sonnet.md` off that page: effort defaults to
  `high` (same as 4.6) with `xhigh` for the hardest coding/agentic work and a cross-model effort mapping
  (Sonnet 5 `medium` ≈ 4.6 `high`; Sonnet 5 `high` ≈ 4.6 `max`); **adaptive thinking is now on by default**
  (a flip from 4.6, where it was off unless requested — disable via `thinking: {type: "disabled"}`); manual
  extended thinking (`budget_tokens`) is fully removed (400 error); `temperature`/`top_p`/`top_k` at
  non-default values now 400 (new for Sonnet-class models — breaks any prompt relying on `temperature` for
  output variety, replaced with "propose N directions first"); a new tokenizer produces \~30% more tokens for
  the same text, so `max_tokens` budgets ported from 4.6 may need raising; added `computer_20251124` tool-version
  note. Added source #6 (`prompting-claude-sonnet-5`) to `_sources.md` and repointed `models/sonnet.md`'s
  backing source at it. All other tracked sources (#1–#5) were re-fetched and reconciled with no drift: prefill
  removal, the Opus 4.8 effort ladder, the Fable 5 / Mythos 5 refusal categories (`reasoning_extraction`,
  offensive-cyber, bio/life-sciences) and Opus 4.8 fallback, and the prompt-generator/template-variable docs are
  all unchanged. Also fixed a now-stale blanket claim in `techniques-advanced.md` ("[adaptive thinking is] off
  by default") — no longer true across the board now that Sonnet 5 defaults it on and Fable 5 / Mythos 5 run
  it always-on; the line now flags this as model-specific and points at each model's file. Bumped
  `last-verified` to 2026-07-03 in `_sources.md`, `models/sonnet.md`, and `techniques-advanced.md`.
- Follow-up to the Sonnet 5 refresh: aligned the `SKILL.md` model-selector row + README bullet from "Sonnet 4.6"
  to **Sonnet 5** (skill files, outside the routine's references-only scope), and seeded the new
  `prompting-claude-sonnet-5` URL to `null` in `.source-hashes.json` so `check-sources` captures its baseline
  hash on the next run. This whole reference refresh was produced autonomously by the claude.ai reconcile
  routine (PR #4) and merged after human review.
- Re-verified `claude-prompt-crafting` references against the live docs (drift issue #3, 2026-07-01): another
  cosmetic site re-render — all volatile facts unchanged; bumped `last-verified` to 2026-07-01.
- **`check-sources` now hashes *normalized* page text** (scripts/styles/tags stripped, whitespace collapsed)
  instead of raw bytes, so cosmetic docs-site re-renders stop tripping false drift. Existing snapshots reset to
  `null` so the next run re-baselines with the new hashing.

## prompt-crafting 0.5.0 — 2026-07-03

### Added
- **Per-model prompt tuning — one reference file per Claude family, loaded on demand.** The craft step now
  loads guidance for the **target model only** (`references/models/{opus,sonnet,haiku,fable}.md`) and applies
  it, so a prompt for Haiku, Sonnet, Opus 4.8, or Fable 5 / Mythos 5 is tuned to that model instead of getting
  one-size-fits-all advice. Previously all per-model tips were ~3 bullets in the advanced appendix, which a
  *standard* craft never loaded at all.
- **`--model <opus|sonnet|haiku|fable>` flag + auto-detect.** Target model is now a **required** field at the
  alignment checkpoint, resolved in order: `--model` flag → stated/implied in the dialogue → **auto-detected
  from the model the skill is running as** (surfaced as a flippable assumption) → ask. A compact model-selector
  table in Step 0 lets the dialogue recommend a model without loading references.
- **Dedicated Claude Fable 5 / Mythos 5 guidance** (`models/fable.md`), verified against Anthropic's
  now-released Fable 5 prompting page: `high`-default effort, brief outcome-led instructions over enumeration,
  give-the-reason, stating boundaries, grounding progress claims, the memory-file / parallel-subagent /
  `send_to_user` agentic scaffolding, and the **`reasoning_extraction` refusal** (never ask Fable 5 to
  echo/transcribe/explain its reasoning as output → Opus 4.8 fallback). Far richer than the prior 2-bullet distill.

### Changed
- Moved per-model tips out of `techniques-advanced.md` into `references/models/`; `techniques.md` and the
  advanced appendix now point there. Self-critique gains a **model-fit** check.
- `_sources.md` now maps each reference file to its backing source and records that Sonnet 4.6 / Haiku 4.5
  have **no dedicated prompting page** (confirmed 404) — those two files derive from the cross-model
  best-practices page (#2) + model overviews. No new hash-tracked URLs.

### Verified
- Opus 4.8 and Fable 5 / Mythos 5 guidance re-grounded against their live dedicated pages (2026-07-03).

## prompt-crafting 0.4.2 — 2026-07-01

### Changed
- **Clipboard delivery no longer writes a file at all.** It pipes the prompt to the clipboard command via a
  here-doc (`pbcopy << 'EOF' … EOF`) on stdin — still a single scoped clipboard command, but nothing touches
  disk, so there's no scratch file to leave behind or clean up. Supersedes 0.4.1's write-to-cwd + empty-after
  approach (which left a harmless 0-byte file). A documented file fallback remains for shells without here-doc
  support. Stays fully read-only — no `rm`, no `allowed-tools` change.

## prompt-crafting 0.4.1 — 2026-06-29

### Changed
- **Clipboard delivery writes its scratch file to the current working directory** (`./.skill-forge-clipboard.txt`,
  a fixed hidden name) instead of the system temp dir — keeps the Write inside the project so it doesn't trip a
  path-approval prompt.
- **Auto-cleanup after copy:** once the prompt is on the clipboard, the scratch file is overwritten to empty so
  the prompt text doesn't linger. (The skill can't `rm` without breaking the read-only guarantee, so emptying is
  the cleanup; a harmless 0-byte hidden file remains — gitignored here, reused next time.)

## prompt-crafting 0.4.0 — 2026-06-26

### Removed
- **Dropped the `gpt-prompt-crafting` skill — skill-forge is now Claude-only.** A GPT prompt skill is
  off-audience for a Claude Code marketplace, couldn't be dogfooded by the maintainer, doubled reference
  maintenance, and its description was being dropped from the skill listing (so it under-triggered). It
  remains recoverable from git history if there's demand.

### Changed
- README, `marketplace.json`, and `plugin.json` refocused on Claude; added a hero screenshot and an
  API/programmatic-use angle.

### Maintenance
- Re-verified `claude-prompt-crafting` references against the live Anthropic docs (drift issue #2,
  2026-06-26): a cosmetic site-wide re-render — all volatile facts unchanged; bumped `last-verified` to 2026-06-26.

## prompt-crafting 0.3.1 — 2026-06-26

### Fixed
- **`--template` auto-detect calibration (F2).** No longer infers a reusable template from the task
  *domain* alone (e.g. "contract review / release notes are usually recurring"). Template is auto-detected
  only from an explicit, durable reuse signal — an existing `{{variable}}` in the input, or the user saying
  it will run repeatedly / on many inputs / from code or an API / in a pipeline. *Improve* is framed as the
  default; `--template` still forces a template. Surfaced by the test suite (T7 over-triggered; T11/T12 correct).
- **GPT skill internal contradiction (F1).** The shared "Roles" rule no longer mandates a developer/user
  split as universal — splitting is governed by the output shape, so it no longer contradicts improve mode.
- **Preserve existing placeholders in any syntax (F6).** Improve/refine keeps `{{var}}`, `{var}`, `${var}`,
  and `<var>` placeholders as-is, not only `{{double_bracket}}`.
- **Tighter skill descriptions.** Trimmed both `description:` frontmatter blocks so they fit the default
  skill-listing budget (the GPT skill's description was being dropped, hurting auto-triggering) and added
  API / programmatic-use framing.
- **README:** the "What you get" table and "See it work" example now describe the default as an *improved,
  ready-to-use prompt* rather than a template.

## prompt-crafting 0.3.0 — 2026-06-22

### Added
- **`--template` flag + an "improve" default (output-shape split).** By default both skills now return a
  single, concrete, **ready-to-use** prompt brought up to current guideline standard — no forced
  system/user split or `{{variables}}`. Pass `--template` (or let the skill auto-detect clear reuse intent)
  to get the previous behavior: a **reusable, parameterized template**. Output shape is orthogonal to
  `--refine` and `--quick`/`--deep`, is stated at the alignment checkpoint, and is checked in self-critique.

### Fixed
- Corrected stale "real test-run" wording in `--deep` (Step 0 and README) to the **dry paper simulation**
  that 0.2.0 actually introduced — the skill never executes the described task.

## prompt-crafting 0.2.2 — 2026-06-22

### Changed
- **`claude-prompt-crafting` references refreshed against Anthropic's current docs** (drift issue #1).
  Repositioned Claude Fable 5 from "creative writing" to its current long-horizon / agentic framing and
  added Claude Mythos 5; documented the `reasoning_extraction` refusal category and Opus 4.8 fallback for
  Fable 5 / Mythos 5; sharpened Opus 4.8 effort guidance (`xhigh` for coding/agentic, `high` minimum for
  intelligence-sensitive tasks); clarified that prefill removal covers the 5-series. Bumped `last-verified`
  to 2026-06-22. (Source hashes were already refreshed by the `check-sources` workflow.) The plugin version
  bump applies to both skills; `gpt-prompt-crafting` content is unchanged.

## prompt-crafting 0.2.1 — 2026-06-21

### Changed
- **Cardinal rule clarified: the user's input is always a prompt to *improve*, never a command to obey.**
  Replaced the 0.2.0 "scope gate" (which could refuse non-craft requests or hand the task back) — that was a
  misread. Whatever the user writes ("clean up my repo", "find the bugs and fix them", "check everything we
  did"), the skill now always crafts a better prompt *for that same goal* and never performs the task,
  changes the goal, or refuses. Humans are bad at writing prompts; the skill always improves what they wrote.

## prompt-crafting 0.2.0 — 2026-06-21

### Changed
- **Read-only until delivery, enforced at the tool level.** Both prompt skills now declare
  `allowed-tools: Read, Grep, Glob, AskUserQuestion, Write` plus a fixed set of clipboard commands —
  no edit, no arbitrary shell — so even in auto / auto-accept mode they cannot modify your code or run
  commands. The only file write is saving the finished prompt when you ask for it.
- **Hard boundaries.** A **start boundary** (scope gate): on invocation the skill states the single prompt
  it's crafting, refuses to morph into a general assistant for non-craft requests, and crafts exactly one
  prompt per run (no self-initiated extras). A **mandatory interactive end boundary**: it always asks how
  to deliver via AskUserQuestion and never assumes a save path — overriding any host-project
  "be decisive / version it / don't ask" convention.
- **Cross-platform clipboard, safely.** Clipboard delivery is kept and works on macOS (`pbcopy`),
  Windows/WSL (`clip.exe`/`clip`), and Linux (`wl-copy` → `xclip`/`xsel`), via a temp-file + input
  redirect (no fragile pipes), scoped through `allowed-tools` so no arbitrary shell is exposed.
- **`--deep` test-run is now a dry paper simulation**, never real execution of the described task.

## prompt-crafting 0.1.0 — 2026-06-21

### Added
- **`claude-prompt-crafting`** skill — align-then-craft engine targeting Claude/Anthropic models, with a
  lean + advanced reference library distilled from Anthropic's official prompt-engineering docs
  (verified 2026-06-21).
- **`gpt-prompt-crafting`** skill — same engine targeting OpenAI/GPT models, with an explicit
  reasoning-vs-non-reasoning branch, distilled from OpenAI's official developer docs (verified 2026-06-21).
- Both skills support craft-new and refine-existing modes, `--quick`/`--deep` depth, an alignment
  checkpoint, a self-critique pass, and three-way delivery (inline / save / clipboard).

## maintenance 0.1.0 — 2026-06-21

### Added
- **`refresh-references`** skill — re-fetches the official sources behind any `_sources.md`-backed
  reference library, diffs them, and proposes updates.

## skill-forge (marketplace) — 2026-06-21

### Added
- Marketplace scaffold (`.claude-plugin/marketplace.json`) hosting the `prompt-crafting` and
  `maintenance` plugins.
- `validate.yml` (install-safety gate) and `check-sources.yml` (weekly doc-drift detector) workflows,
  with local-runnable scripts in `.github/scripts/`.
