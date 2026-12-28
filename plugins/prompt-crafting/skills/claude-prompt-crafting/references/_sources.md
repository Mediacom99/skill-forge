# Sources — claude-prompt-crafting references

**last-verified: 2026-12-28** · vendor: Anthropic · official docs only.

> **2026-12-28 cycle — major finding: Claude Opus 5.6 and Claude Sonnet 5.6 have shipped**, superseding Opus
> 5.5 and Sonnet 5.5 as the current Opus and Sonnet flagships. Neither had a hash entry to drift (the same
> structural gap that let Fable 5.2 go undetected in the 0.7.7 cycle — hash-diffing can only flag drift on a
> URL already in `.source-hashes.json`; it can't discover a brand-new page). Found via the
> `claude-prompting-best-practices` page's (#2) now-updated model-guidance table, which named two dedicated
> pages this library didn't track: **#20** (`prompting-claude-opus-5-6`) and **#21**
> (`prompting-claude-sonnet-5-6`). Haiku did not move this cycle — Haiku 5.5 is still the current Haiku
> flagship. Genuine findings, all fixed:
> 1. **`models/opus.md` and `models/sonnet.md` rewritten to target the new flagships**, mirroring how prior
>    cycles retargeted each file when its family's flagship changed (Fable 5.1→5.2 in 0.7.7, Opus 5→5.5 in
>    0.7.3). Former primary-target content for Opus 5.5 / Sonnet 5.5 moved into new "If the target is Claude
>    Opus 5.5" / "...Sonnet 5.5" delta sections. Key deltas: Opus 5.6's effort default stays `medium`
>    (unchanged from 5.5) but it thinks more per turn at the same level and writes **more concisely** by
>    default (a reversal from earlier Opus generations); Sonnet 5.6's default **drops to `medium`** (from
>    5.5's `high`) and **drops `between_tools` entirely** — adaptive thinking is now Sonnet's only mode, same
>    as Opus. Both pages document a long list of new sample prompts (research-output throttling, check-in
>    reduction, slow-command/compaction headroom, webpage-edit speedup, memory-save-after-each-action,
>    system-prompt-rule reinforcement, citation restoration, formatting-instruction adherence) — distilled at
>    the same depth the existing files already gave Opus 5.5/Sonnet 5.5.
> 2. **Preserved thinking's 400 is no longer "possibly" for these two models — it's the default.** The
>    `preserved-thinking/prefix-checks` page (#18) now lists Claude Opus 5.6 and Claude Sonnet 5.6 alongside
>    Fable 5.2/Mythos 5.2/Mythos 5.1 as unconditional "400 error" rows; Opus 5.5, Sonnet 5.5, Fable 5.1, and
>    Haiku 5.5 keep the account/platform-gated "possible 400 error" behavior. Fixed in `models/opus.md`,
>    `models/sonnet.md`, `models/fable.md` (the shared note), and `techniques-advanced.md`.
> 3. **Refusal-category taxonomy widened again.** Claude Opus 5.6 gains **`frontier_llm`** (absent from Opus
>    5.5's own page) and a broader biology safeguard; Claude Sonnet 5.6 gains **`cryptanalysis`** (absent from
>    Sonnet 5.5 — Sonnet 5.6 now has all six categories, matching Fable 5.2). The `cryptanalysis` category
>    itself widened on both 5.6 models to cover math/complexity-theory/theoretical-CS research that might
>    indirectly help break deployed cryptography, not just direct cryptography-breaking research — confirmed
>    on #19 (`reference/categories`), which also gave the first per-category default-fallback mapping for
>    Sonnet (`cyber`/`frontier_llm` → Sonnet 5; `bio`/`cryptanalysis` → Sonnet 5.5; `reasoning_extraction`/
>    `general_harms` → none). Fallback targets: **Opus 5.6 → Opus 5.5, Opus 5, Opus 4.8** (three, confirmed on
>    #17); **Sonnet 5.6 → Sonnet 5.5, Sonnet 5** (two, confirmed on #17). Fixed in `models/opus.md`,
>    `models/sonnet.md`, and `models/fable.md` (the `cryptanalysis`-sharing note, now also naming Opus 5.6 and
>    Sonnet 5.6).
> 4. **Computer use: `computer_20251124` is now fully retired on both new flagships**, including on Amazon
>    Bedrock (where Opus 5.5 and Sonnet 5.5 still accept it) — only `computer_toolset_20260801` works. Fixed
>    in `models/opus.md` and `models/sonnet.md`.
> 5. **Row #15's "Keep reasoning in thinking blocks" citation no longer resolves.** A background re-check of
>    every other tracked and untracked source this cycle found that the general `refusals-and-fallback`
>    landing page (#15) no longer has a section by that name — the per-model list of which models' pages
>    discuss avoiding `reasoning_extraction` by reading thinking instead has apparently moved, and the only
>    live per-model list for this fact is `reference/categories`' (#19) own "Reasoning extraction" section,
>    which already names Claude Opus 5.6 and Claude Sonnet 5.6 among the models that can return the category.
>    Re-pointed the citation in `models/haiku.md` (from #15 to #19) and in row #15 below; left the volatile-item
>    note's model list as #19 now states it (unchanged in substance — Opus 5.6/Sonnet 5.6 simply added).
>
> Everything else re-checked clean via a parallel re-fetch of every remaining tracked and untracked source
> (`overview`, `prompting-claude-opus-5`, `prompting-claude-sonnet-5`, `prompting-claude-opus-4-8`,
> `prompting-claude-fable-5`, `prompting-claude-fable-5-1`, `prompting-claude-fable-5-2`,
> `prompting-claude-haiku-5-5`, `fallback-credit`, `whats-new-fable-5-2`): no 404s, no moved URLs, and every
> other volatile fact (model lists, effort defaults/ladders for the unmoved models, the Fable/Haiku refusal
> taxonomies and fallback targets, computer-use toolset strings on legacy models, Opus 4.8's design house
> style) matches `techniques.md`, `techniques-advanced.md`, `examples.md`, and every untouched part of the
> `models/` files exactly.

The `refresh-references` skill and the `check-sources.yml` workflow read the URL list below.
When updating, re-fetch each URL, reconcile `techniques.md` / `techniques-advanced.md`, then bump
the `last-verified` dates here and in those files.

| # | URL | Covers |
|---|-----|--------|
| 1 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview | Prompt-engineering router; presupposes success criteria + a way to test |
| 2 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices | The living reference: opens with a **model-specific guidance table** (which page to read per model), then clarity, examples, XML, roles, thinking, chaining, output/format, tool use, agentic, capability tips, migration |
| 3 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5 | **Opus 5** (previous Opus generation — current flagship is Opus 5.5, #9): effort default `high`, thinking on-by-default (disable only ≤ `high`), verbosity/narration, scope + over-verification, subagents |
| 4 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5 | **Fable 5 / Mythos 5** (still live, now the previous Fable generation): brief instructions, give-the-reason, memory file, no inline reasoning |
| 5 | _(retired 2026-07-28)_ `prompting-tools` | **RETIRED** — now 307-redirects to #2 (best-practices); the Console prompt-generator/-improver + Workbench sunset 2026-08-17. Removed from tracking (its normalized content already mirrored #2). The `{{double_bracket}}` template convention it covered is still demonstrated on #2. |
| 6 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5 | **Sonnet 5** (previous Sonnet generation — current flagship is Sonnet 5.5, #10): effort default `high`, adaptive thinking on-by-default (disable at any effort), new tokenizer, no sampling params |
| 7 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8 | **Legacy** Opus 4.8 page (still live) — literal instruction-following, effort ladder, 64k budget, design house-style (`#F4F1EA`), computer-use toolsets |
| 8 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1 | **Fable 5.1 / Mythos 5.1** (**legacy as of this cycle — superseded by Fable 5.2, #13**; added 2026-09-07): effort re-sweep, progress updates, tool-call batching, append-only history, writing density, chat formatting, quoting sources, finishing the task, compaction summaries, scope/test sprawl, low-effort search, safeguard false positives, targeted edits, long outputs, async subagents, vision crop/zoom |
| 9 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5 | **Opus 5.5** (previous Opus generation — current flagship is Opus 5.6, #20; added 2026-09-28, superseded 2026-12-28): effort default `medium`, thinking cannot be disabled at all, migrating a thinking-disabled Opus 5 integration, safeguard-refusal categories (biology, reasoning-extraction, and a narrow `cryptanalysis`/`cyber` cryptography carve-out — no `frontier_llm`), unattended-run text-only turn-ends, progress-update mechanics, multi-app exploration, multiagent time budgets, chat thinking instructions, pasted-text marking, vision tooling, frontend defaults |
| 10 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5 | **Sonnet 5.5** (previous Sonnet generation — current flagship is Sonnet 5.6, #21; added 2026-10-12, superseded 2026-12-28): recalibrated effort (workload-dependent starting point, `high` default), the `between_tools` lowest-thinking setting (**removed on Sonnet 5.6**), initiative/scope steering, JSON output on reasoning tasks, progress updates, tool use in chat, mid-turn-user-message injection misread, coding verification, tolerant tool-call handling, vision tooling, 5-category safeguard refusals (`cyber`/`bio`/`frontier_llm`/`reasoning_extraction`/`general_harms` — no `cryptanalysis`) with partial fallback |
| 11 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5 | **Haiku 5.5** (current Haiku flagship — unmoved this cycle; added 2026-10-12) — **first-ever dedicated Haiku prompting page**: first Haiku model with `effort` levels (replaces `budget_tokens`), search grounding with today's date, JSON output with custom tools, early-stopping prevention, coding verification, mid-turn-user-message injection misread, chatbot system-prompt adherence, 5-category safeguard refusals (`cyber`/`frontier_llm`/`bio`/`general_harms`/`reasoning_extraction` — the last stated in prose rather than the page's own bulleted list; resolved 2026-12-07, see below), no server-side fallback |
| 12 | ~~https://platform.claude.com/docs/en/models/fable-5-1/whats-new-fable-5-1~~ — redirects to https://platform.claude.com/docs/en/models/fable-5-1/overview | **Retired**, confirmed again this cycle (still 307-redirects; the overview page's "Resources" card list still has no "what's new" link). **Resolved 2026-12-14** — the fact this source supported ("the permitted fallback targets for Claude Fable 5.1 are Claude Opus 4.8 and Claude Opus 5," cited in `models/fable.md`) is now independently re-confirmed by new source #16 (`fallback-credit`), which states the same two targets directly. The prior cycle's "flagged for a human" note no longer applies. |
| 13 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 | **Fable 5.2 / Mythos 5.2 (current Fable flagship, superseding 5.1).** Discovered 2026-11-30 via the Fable 5.1 model-overview page ("Claude Fable 5.1 is a legacy model, and Claude Fable 5.2 is the current Fable model") and the best-practices page's (#2) now-updated model-guidance table. Covers: effort calibration, finishing the whole task, approvals, code ownership, user-facing progress updates, subagent delegation expectations, caution that builds up across sessions, reviewing prompts/harnesses written for earlier models, writing reports for low-context readers, and a safeguard-refusal taxonomy — six named categories plus `null` (`cyber`, `cryptanalysis`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`). **Re-fetched 2026-12-28: still unchanged, and still doesn't mention Opus 5.6 or Sonnet 5.6 anywhere** (its own cross-references to "earlier models" still name only Fable 5.1 and Opus 5.5). **Not yet added to `.source-hashes.json`** — out of scope this cycle, owned by the check-sources Action; flagged below alongside the still-missing Opus 5.5/5.6, Sonnet 5.5/5.6, and Haiku 5.5 entries |
| 14 | https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2 | **Untracked** (cited only for facts the dedicated prompting page, #13, doesn't itself state): the source for the four breaking API changes (prefix-check 400s, thinking-block model-pairing, `computer_20251124` retirement, advisor-tool pairing) and pricing (Fable 5.2 $8/$40 per MTok vs. Fable 5.1's $10/$50, input/output — confirmed exact figures this cycle, ~20% cheaper) — re-fetched again 2026-12-28, unchanged. Its "Refusals, fallback, and billing" section still only links out (to #17) rather than stating Claude Fable 5.2's fallback targets directly. |
| 15 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback | **Untracked** (cross-model landing page covering every current model's refusal mechanics; not added to `.source-hashes.json` — out of scope, owned by the check-sources Action). Restructured in an earlier cycle: no longer states category scoping or fallback targets inline — it now links out to dedicated reference subpages for both, sources #19 (`reference/categories`) and #17 (`reference/fallback-models`); see those rows for the facts this row used to carry. **Re-fetched 2026-12-28: the page's own "Keep reasoning in thinking blocks" section, previously cited for the per-model `reasoning_extraction`-avoidance list, no longer exists under that name (or any form found) on this URL** — that per-model list now lives only at #19's "Reasoning extraction" section; re-pointed the citation in `models/haiku.md` and the volatile-item note below. The page's frontmatter and availability tables now list `claude-opus-5-6` and `claude-sonnet-5-6` among supported models, confirming the refusal/fallback feature set already covers both new flagships. |
| 16 | https://platform.claude.com/docs/en/build-with-claude/fallback-credit | Covers the manual-retry "fallback credit" discount mechanism. Restructured in an earlier cycle: the "Where it works" section a prior cycle's note described (per-model permitted fallback targets) is gone from this page — it's now a beta-feature guide (usage, redemption, availability-by-platform) with no per-model target list of its own. The authoritative target table lives only at #17; don't cite this page for fallback targets. **Re-fetched 2026-12-28, still unchanged** apart from its frontmatter's supported-model list now including `claude-opus-5-6`/`claude-sonnet-5-6`. Untracked, not added to `.source-hashes.json` — out of scope, owned by the check-sources Action. |
| 17 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models | Untracked (the canonical "Permitted fallback models" table; supersedes #16 for this fact; not added to `.source-hashes.json` — out of scope). **Re-fetched 2026-12-28, two new rows added this cycle: Claude Opus 5.6 → Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8 (three); Claude Sonnet 5.6 → Claude Sonnet 5.5, Claude Sonnet 5 (two).** Everything else unchanged: **Claude Fable 5.2:** Claude Fable 5.1, Claude Opus 5, Claude Opus 4.8. **Claude Fable 5.1, Claude Fable 5:** Claude Opus 5, Claude Opus 4.8. **Claude Opus 5.5:** Claude Opus 5, Claude Opus 4.8. **Claude Opus 5:** Claude Opus 4.8. **Claude Sonnet 5.5:** Claude Sonnet 5. **Claude Haiku 5.5:** none (no server-side fallback, no fallback credit). Also still notes the Fable-5.1-as-target cryptanalysis-only nuance on Bedrock/Google-managed — still judged too narrow for this lean reference. |
| 18 | https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks | Untracked (not added to `.source-hashes.json` — out of scope). Its "What each model does when the prefix check fails" table shows the 400-on-invalidated-thinking-block behavior is **not** uniform across the nine preserved-thinking models. **Re-fetched 2026-12-28: Claude Opus 5.6 and Claude Sonnet 5.6 join the unconditional "400 error" row this cycle**, alongside **Claude Fable 5.2, Claude Mythos 5.2, and Claude Mythos 5.1**. **Claude Fable 5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5 remain "possibly" 400**, gated by account/project first-use date (on or after 2026-08-31) and only on Amazon Bedrock and Google Cloud (Google managed) — elsewhere, or for pre-cutoff accounts there, the stale block can reach the model unbilled with no error. Fixed in `models/opus.md`, `models/sonnet.md`, `models/fable.md`, and `techniques-advanced.md`. |
| 19 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories | Untracked (the category-to-model scoping table that used to live inline on #15; not added to `.source-hashes.json` — out of scope). **Re-fetched 2026-12-28: `cryptanalysis` now also scoped to Claude Opus 5.6 and Claude Sonnet 5.6** (previously Fable 5.2/Mythos 5.2 and Opus 5.5 only) — **Sonnet 5.6 is the first Sonnet generation to carry it**, giving it "all six" like Fable 5.2, while Sonnet 5.5 and Haiku 5.5 keep "all but `cryptanalysis`" (5 categories). Claude Opus 5.6 is described as `cyber`/`cryptanalysis`/`bio`/`frontier_llm`/`reasoning_extraction` "among others" — the page doesn't explicitly confirm or rule out `general_harms` for Opus 5.6; treat it as possible and handle every category value regardless (flagged below for a human). New dedicated sections confirm the cryptography-category widening to math/complexity-theory/theoretical-CS research on Opus 5.6/Sonnet 5.6 specifically, and a default-fallback table by category (used in `models/sonnet.md`'s rewrite). `reasoning_extraction`'s model list now explicitly includes Claude Opus 5.6 and Claude Sonnet 5.6 alongside the unchanged Fable 5.2/5.1/5 + matching Mythos, Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5 — this is now the citation for that fact (see row #15). Still doesn't give Fable 5.1 a full category count of its own; that open question (carried in `models/fable.md` as "three categories") remains unresolved pending stronger evidence. |
| 20 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6 | **New this cycle. Opus 5.6** (current Opus flagship, superseding 5.5): same `medium` effort default as 5.5 but thinks more per turn at a given level; keeping research focused (new throttling prompt), asking for progress updates (now needs an explicit "state your plan" instruction), reducing unnecessary check-ins, speeding up/caching long-running commands, leaving `max_tokens` room for compaction summaries (≥16,000, or ≥64,000 at `xhigh`/`max`), asking for full detail in written work (Opus 5.6 is **more concise by default** than 5.5 — a reversal), keeping replies within a word limit, having the model work out calculations step by step, keeping quote/code blocks under their bullets, asking for more polished visual work, time estimates, and safeguard refusals (`bio`, `cyber`, **`cryptanalysis`** (widened to math/complexity-theory research), **`frontier_llm`** (**new to Opus with 5.6**), `reasoning_extraction`). Preserved thinking now 400s **by default** (not "possibly"); `computer_20251124` fully retired (even on Bedrock); fallback targets Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8 (three). **Not yet added to `.source-hashes.json`** — out of scope, owned by the check-sources Action |
| 21 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6 | **New this cycle. Sonnet 5.6** (current Sonnet flagship, superseding 5.5): effort default **drops to `medium`** (from 5.5's `high`); **`between_tools` thinking mode removed — adaptive is the only mode**, same shape as Opus; works more thoroughly (~10% more cost at default levels on coding in Anthropic's testing); limiting unrequested changes/questions, limiting long web research, reducing computer-use pauses, speeding up webpage edits, asking for progress updates and complete final reports, saving progress to memory, using compaction on long tasks (with two alternate summarization prompts), reducing calls to removed tools, reinforcing system-prompt rules, restoring missing citations, and **following formatting instructions very closely**; safeguard refusals now **all six categories** (`cyber`, **`cryptanalysis`** (new since 5.5), `bio` (broader safeguard), `frontier_llm`, `reasoning_extraction`, `general_harms`) with a named per-category default-fallback map. Preserved thinking now 400s **by default**; `computer_20251124` fully retired (even on Bedrock); fallback targets Claude Sonnet 5.5, Claude Sonnet 5 (two). **Not yet added to `.source-hashes.json`** — out of scope, owned by the check-sources Action |

## Reference files → sources
Which source backs which reference file (reconcile the file when its backing source drifts). Each per-model
file also carries its own `last-verified` header.

| Reference file | Backed by |
|----------------|-----------|
| `techniques.md` · `techniques-advanced.md` | #1, #2 (template variables now covered by #2; former #5 retired) |
| `models/opus.md` (Opus 5.6 + Opus 5.5 + Opus 5 deltas + legacy Opus 4.8 notes) | **#20** primary (current flagship, new this cycle) + **#9** (Opus 5.5, previous generation) + **#3** (Opus 5, two generations back) + **#7** (legacy Opus 4.8) + **#19** (untracked, cited for refusal-category model scope — supersedes #15, which now only links out to it) + **#17** (untracked, fallback targets) |
| `models/fable.md` (Fable 5.2 / Mythos 5.2 + legacy Fable 5.1 / Fable 5 deltas) | **#13** primary (current frontier) + **#8** (Fable 5.1, now legacy) + **#4** (Fable 5 base) + **#12**, **#14** (untracked, no longer state fallback targets directly) + **#17**, **#18**, **#19** (untracked, the current fallback-target, preserved-thinking, and category-scope facts) |
| `models/sonnet.md` (Sonnet 5.6 + Sonnet 5.5 + Sonnet 5 deltas) | **#21** primary (current flagship, new this cycle) + **#10** (Sonnet 5.5, previous generation) + **#6** (Sonnet 5, two generations back) + **#19** (untracked, refusal-category/fallback-map scope) |
| `models/haiku.md` (Haiku 5.5 + legacy Haiku 4.5 notes) | **#11** primary (current flagship, unmoved this cycle) + **#2** for the legacy Haiku 4.5 section (no dedicated 4.5 page ever shipped) + **#19** (untracked, re-pointed this cycle from #15 for the `reasoning_extraction` category) |

> Fifteen prompting URLs are now identified (thirteen previously tracked plus **Opus 5.6** (#20) and
> **Sonnet 5.6** (#21), both discovered this cycle from the best-practices page's (#2) now-updated
> model-guidance table — the same structural gap that let Fable 5.2 go undetected in the 0.7.7 cycle:
> **hash-diffing can only ever flag drift on a URL already in `.source-hashes.json` — it cannot discover a
> brand-new page.** This refresh **cannot seed `.source-hashes.json` itself** — editing that file is out of
> scope for this cycle (the check-sources Action owns it exclusively); the Action (or a maintainer) needs to
> add `prompting-claude-opus-5-6` and `prompting-claude-sonnet-5-6` (seeded `null`), plus the still-missing
> `prompting-claude-fable-5-2`, `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and
> `prompting-claude-haiku-5-5` — six URLs in total, flagged every cycle since 0.7.3/0.7.4 for the latter four
> and now again for the two new ones — before drift detection actually covers the current flagships.

## Volatile items to recheck each cycle
- **Prefill removal** — applies to Claude 4.6 and newer, incl. the whole 5-series (Fable 5.2 / Mythos 5.2 /
  Fable 5.1 / Mythos 5.1 / Fable 5 / Mythos 5 / Opus 5.6 / Opus 5.5 / Opus 5 / Sonnet 5.6 / Sonnet 5.5 /
  Sonnet 5 / Haiku 5.5 — **Opus 5.6 and Sonnet 5.6 confirmed this cycle via their migration guides**) **and
  Claude Mythos Preview**; it's the *last* assistant turn only. *(Settled 2026-09-07: "Claude Mythos Preview"
  is a distinct model named on #2 — it links to anthropic.com/glasswing — not alternate naming for Mythos 5.
  It has no dedicated prompting page; don't re-flag it.)*
- **Effort levels & adaptive thinking** — parameter names, levels (low…max), defaults move per model
  (**Fable 5.2** (current frontier): default `high`, re-sweep rather than porting a 5.1 value, most of the
  capability gain is already present at `high`, `low` scores close to what 5.1 needed higher effort for;
  **Fable 5.1** (now legacy): default `high`, gains largest at the top, `medium` ≈ Fable 5 at lower cost,
  `low` competitive with smaller models; **Opus 5.6** (new this cycle — current Opus flagship): default stays
  **`medium`** (unchanged from 5.5) but thinks more per turn at the same level — re-sweep anyway; thinking
  **still cannot be disabled at all**; **Opus 5.5** (now previous generation): same `medium` default,
  thinking cannot be disabled; **Opus 5** (two generations back): default `high`, `low`/`medium`
  efficient/liberal, `xhigh` for demanding coding/agentic, thinking on by default but disable-able at effort
  ≤ `high`; **Sonnet 5.6** (new this cycle — current Sonnet flagship): default **drops to `medium`** (down
  from Sonnet 5.5's `high`) and works more thoroughly per level (~10% more cost at default on coding in
  Anthropic's own testing); **`between_tools` is gone — adaptive thinking is the only mode**, same shape as
  Opus; **Sonnet 5.5** (now previous generation): `high` is the API default but pick a workload-dependent
  starting point (`medium` for well-specified agentic coding, `medium`/`low` for chat); lowest thinking
  setting is **`between_tools`** (not `disabled` — Sonnet 5.5 has no `disabled` mode), accepted at effort ≤
  `high` only; **Sonnet 5** (two generations back): `high` default, thinking on by default, disable-able
  (`disabled`) at any effort; **Haiku 5.5** (current flagship, unmoved this cycle, **first Haiku model with
  effort levels at all**): default **`medium`**, thinking on by default, disable-able (`disabled`) at effort
  ≤ `high` only (400 at `xhigh`/`max`) — replaces Haiku 4.5's `budget_tokens`. Legacy Opus 4.8 / Sonnet 4.6
  default thinking **off**. The Fable family (5.2 / 5.1 / 5), **Opus 5.6, Opus 5.5, and (new this cycle)
  Sonnet 5.6** are adaptive-thinking-only with no disable option at all. **Effort names do not map to the
  same amount of thinking across models or even across generations of the same family** — re-sweep per
  model, every cycle a new generation ships (Opus 5→5.5→5.6, Sonnet 5→5.5→5.6, Haiku 4.5→5.5, Fable 5.1→5.2
  all moved the cost/quality curve).
- **`between_tools` thinking mode — now Sonnet 5.5-only (previous generation), removed on Sonnet 5.6)** — a
  third thinking state alongside adaptive-on and (on models that support it) disabled: lowest-latency,
  accepted only at effort ≤ `high` (400 at `xhigh`/`max`), rejects `display`/`budget_tokens`/`block_binding`
  fields (400), and blocks per-message effort changes (400 — use adaptive thinking if you need
  mid-conversation effort changes). In a tool-less request it means **no thinking at all**, unlike adaptive
  thinking at low effort which still thinks when complexity warrants it. **Confirmed this cycle that no other
  model picked it up before Sonnet 5.6 dropped it** — a request that sends it to Sonnet 5.6 now returns a 400
  naming `"thinking.type.adaptive"` instead.
- **Per-model pages** — model names (Opus / Sonnet / Haiku / Fable / Mythos + versions) and their tips
  change; current set: **Fable 5.2 / Mythos 5.2** (current frontier, own page — #13), Fable 5.1 / Mythos 5.1
  (**now legacy**, own page — #8), Fable 5 / Mythos 5, **Opus 5.6** (new this cycle — current Opus flagship,
  own page — #20), Opus 5.5 (now previous generation, own page — #9), Opus 5 (two generations back, own
  page — #3), **Sonnet 5.6** (new this cycle — current Sonnet flagship, own page — #21), Sonnet 5.5 (now
  previous generation, own page — #10), Sonnet 5 (two generations back, own page — #6), **Haiku 5.5**
  (current Haiku flagship, **unmoved this cycle**, own page — #11 — the first dedicated Haiku prompting page
  ever shipped), Haiku 4.5 (legacy, no dedicated page of its own — still backed by #2 + the model overview).
  **Opus 4.8 / 4.7 / 4.6 are legacy** (the 4.8 page is still live, tracked as #7). Every current-generation
  flagship across all four families (Fable 5.2, Opus 5.6, Sonnet 5.6, Haiku 5.5) now has a dedicated page,
  named together on the best-practices page's (#2) model-guidance table — which also now names Opus 5.6 and
  Sonnet 5.6's own previous-generation pages (5.5) as a second guidance row each, same pattern as the Fable
  family's three-deep ladder.
- **A `cryptanalysis` category, now scoped to five models and widened in meaning.** A cyber-adjacent safeguard
  for research aimed at breaking widely used cryptography deployed in real-world systems (including
  legacy/deprecated schemes; some benign math research can trigger it too) has its own named category.
  **New this cycle: Claude Opus 5.6 and Claude Sonnet 5.6 both gain it** (Sonnet's first generation to carry
  it at all), confirmed on their own dedicated pages (#20, #21) and the cross-model category table (#19) —
  joining **Claude Fable 5.2 / Mythos 5.2** and **Claude Opus 5.5**. On Opus 5.6 and Sonnet 5.6 specifically,
  their own pages state the category now also covers research in math, complexity theory, and theoretical
  computer science that might indirectly help break deployed cryptography, not only direct
  cryptography-breaking research — a widening of meaning, not just model scope; whether Fable 5.2/Opus 5.5's
  narrower framing has also widened isn't stated on their own pages, so don't assume it has. These refusals
  can carry either `cryptanalysis` or plain `cyber`, so handle both; the Cyber Verification Program doesn't
  lift either. Still not present on Sonnet 5.5, Haiku 5.5, or Fable 5.1's own pages as fetched this cycle —
  recheck whether it spreads further next cycle. Fixed in `models/opus.md`, `models/sonnet.md`, and
  `models/fable.md`.
- **Safeguard refusal category taxonomy is widening and diverging by model** — **Opus 5.6** (new this cycle)
  gains **`frontier_llm`** (absent from Opus 5.5's own page) plus the wider `cryptanalysis` above and a
  broader biology safeguard, named alongside `cyber`, `bio`, and `reasoning_extraction` — its own page's
  wording ("...among others") doesn't explicitly confirm or rule out `general_harms`, left open below; Opus
  5.5 (now previous generation) still names only 4 (`cyber`, `bio`, `cryptanalysis`, `reasoning_extraction` —
  no `frontier_llm`); **Sonnet 5.6** (new this cycle) gains `cryptanalysis` and a broader biology safeguard,
  reaching **all six** (`cyber`, `cryptanalysis`, `bio`, `frontier_llm`, `reasoning_extraction`,
  `general_harms`) — matching Fable 5.2's count, though Fable's taxonomy still differs in having an explicit
  `null` catch-all that Sonnet's doesn't; Sonnet 5.5 (now previous generation) names 5 (no `cryptanalysis`);
  **Haiku 5.5 names 5** (unmoved this cycle, matching Sonnet 5.5's taxonomy: `cyber`, `frontier_llm`, `bio`,
  `general_harms`, `reasoning_extraction`); **Fable 5.2 names 6 plus a `null` fallback** (`cyber`,
  `cryptanalysis`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`, `null`) — widened from
  Fable 5.1's 3 (`cyber`, `bio`, `reasoning_extraction`, no `frontier_llm`/`general_harms`/`cryptanalysis`).
  **Resolved 2026-11-02:** the dedicated **Opus 5** page (two generations back, #3) carries its own
  "Reasoning in the response" section naming `reasoning_extraction` — so that category was not new to Opus
  5.5, only **biology** was (and now `frontier_llm` is new again with 5.6). **Row #15's cross-model
  "rely on thinking instead" / "Keep reasoning in thinking blocks" citation no longer resolves** (re-checked
  this cycle — see row #15 above); the authoritative per-model list for which models can return
  `reasoning_extraction` now lives only at #19's "Reasoning extraction" section, which lists Claude Fable
  5.2/5.1/5 (plus matching Mythos), Claude Opus 5.6/5.5/5, Claude Sonnet 5.6/5.5, and Claude Haiku 5.5 —
  **Opus 5.6 and Sonnet 5.6 added this cycle**, otherwise unchanged. Re-point any remaining citation of the
  old #15 section to #19. **Server-side fallback scope also diverges by model, and now has a named
  per-category default map on Sonnet**: Opus 5.6/5.5 retry every category except `general_harms` and
  `reasoning_extraction` (the `general_harms` exclusion is **new this cycle, stated explicitly for Opus
  5.6** — recheck whether it already held for 5.5 too, not previously documented either way); **Sonnet 5.6's
  default map is `cyber`/`frontier_llm` → Sonnet 5, `bio`/`cryptanalysis` → Sonnet 5.5, none for
  `reasoning_extraction`/`general_harms`**; **Sonnet 5.5 retries only `cyber` and `frontier_llm`** (to Sonnet
  5); **Haiku 5.5 has no server-side fallback at all**; **Fable 5.1 falls back to Claude Opus 4.8 or Claude
  Opus 5; Fable 5.2 adds Claude Fable 5.1 as a third target**, with categories that have no recommended
  fallback (e.g. `reasoning_extraction`) returning the refusal unretried. Don't assume parity across
  families — recheck each model's own page every cycle.
- **Mid-turn user messages can be misread as prompt injection (Sonnet 5.5, Haiku 5.5 — new this cycle)** — both
  pages describe the same failure: a genuine user message arriving right after a `tool_result` (inside the
  block, or as a mid-conversation system message placed directly after one) can be treated as untrusted
  injected text. Fix is the same on both: never put user text inside a `tool_result` block; append it as a
  text block after the last `tool_result` in the user turn; keep harness notices in a separate
  mid-conversation system message. Recheck whether Opus 5.5 / Fable 5.1 share this behavior — their pages as
  fetched this cycle don't mention it either way.
- **Refusal categories & fallback (Fable family)** — **Fable 5.2** widened to 6 named categories plus `null`
  (`cyber`, `cryptanalysis`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`, `null`) — see the
  taxonomy item above. Its fallback targets are **Claude Fable 5.1, Claude Opus 5, and Claude Opus 4.8**
  (three), confirmed this cycle on the canonical `fallback-models` reference page (#17, which superseded #16
  for this fact when #16 was restructured — see row #16/#17 above); the untracked "What's new in Claude
  Fable 5.2" page (#14) still just links out rather than naming the targets itself. **Fable 5.1** (now
  legacy) keeps its narrower 3-category taxonomy (`cyber`, `bio`, `reasoning_extraction`), and its own
  fallback targets, also confirmed via #17, are **Claude Opus 5 and Claude Opus 4.8**. `models/fable.md` and
  `examples.md` already matched this and needed no change. On **Fable 5.2** and **Fable 5.1**, false
  positives are down from Fable 5's launch and source-code vulnerability finding is permitted; the three
  triggers (compile-check phrasing, lesser-known languages, base64 in tool output) persisted unchanged this
  cycle and apply to both generations.
- **Preserved thinking / append-only history** — editing earlier turns invalidates later thinking blocks, on
  **nine** models: Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6,
  Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, and Claude Haiku 5.5 (**Opus 5.6 and Sonnet 5.6 added
  this cycle**; still confirmed *not* Fable 5/Mythos 5, Opus 5, or Sonnet 5). The dedicated
  `preserved-thinking/prefix-checks` page's (#18) per-model table splits the failure mode in two: **Claude
  Fable 5.2, Claude Mythos 5.2, Claude Mythos 5.1, Claude Opus 5.6, and Claude Sonnet 5.6 always 400** on an
  invalidated block, unconditionally — no account-date gate at all. **Claude Fable 5.1, Claude Opus 5.5,
  Claude Sonnet 5.5, and Claude Haiku 5.5 instead only "possibly" 400**, and only on Amazon Bedrock and
  Google Cloud (Google managed): there, the 400 applies to accounts/projects that first used Claude on that
  platform on or after **2026-08-31**; elsewhere, or for pre-cutoff accounts/projects on those two
  platforms, a failing block can instead reach the model unbilled with no error. **Notably, Opus 5.6 and
  Sonnet 5.6 both moved into the "always 400" camp from their own previous generation's "possibly" camp** —
  worth watching whether this becomes the pattern for every ".6" release, or is specific to these two. Fixed
  in `models/opus.md`, `models/sonnet.md`, `models/fable.md` (the shared section the lean appendix defers to),
  and `techniques-advanced.md`'s brief mention. The opt-in
  `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (beta,
  `thinking-binding-controls-2026-08-01`) escape hatch is unchanged and still documented in `models/fable.md`,
  `models/opus.md`, and `models/sonnet.md`.
- **Turn-scoped and mid-conversation system messages** — the `clear_at: "next_user_message"` and
  `thinking.display: "updates"` mechanics are in **beta** (headers `mid-conversation-system-clear-at-2026-08-21`,
  `thinking-display-updates-2026-08-18`), unchanged this cycle and now confirmed used identically on Opus
  5.6/5.5 and Sonnet 5.6/5.5. Per-message effort changes need the `mid-conversation-output-config-2026-07-01`
  beta header (seen on the Haiku 5.5 and Fable 5.2 pages). Recheck for GA / header changes each cycle.
- **Sonnet API constraints** — `temperature`/`top_p`/`top_k` at non-default values return 400 (unchanged
  since Sonnet 5, carried through 5.5 and 5.6); manual extended-thinking `budget_tokens` is removed (400) on
  all three. Sonnet 5's tokenizer produces ~30% more tokens for the same text vs. Sonnet 4.6 (re-check
  `max_tokens` budgets ported from 4.6); Sonnet 5.5/5.6's own pages don't repeat a tokenizer-specific claim
  but do warn that effort levels are recalibrated per generation — don't assume parity on either axis
  without re-sweeping. **New on Sonnet 5.6:** `tool_choice` of type `any`/`tool` (forced tool use) now also
  returns 400 for anyone migrating from Sonnet 5 or earlier (unchanged from Sonnet 5.5, which already lacked
  it) — use `auto` plus strict tool use/Structured Outputs instead.
- **Computer / browser tool versions** — Sonnet 5 and Opus 4.8 still list the `computer_toolset_20260801`
  toolset and `browser_toolset_20260801` alongside the older `computer_20251124`; resolutions still cap at
  2576px / 3.75MP. **New this cycle: Opus 5.6 and Sonnet 5.6 both retire `computer_20251124` outright,
  including on Amazon Bedrock** (where Opus 5.5/Sonnet 5.5 still accept it) — only `computer_toolset_20260801`
  works anywhere. This mirrors Fable 5.2, which retired the same tool a cycle earlier (400 on every platform
  except Amazon Bedrock, per its untracked "What's new" page, #14) — Fable 5.2 kept the Bedrock exception that
  Opus 5.6/Sonnet 5.6 just dropped; worth rechecking whether Fable drops it too in a future cycle.
- **Structured Outputs / API surface** — verify the current way to force formats. Sonnet 5.5's page documents
  a `stop_reason: "max_tokens"` failure mode specific to combining structured outputs with reasoning-heavy
  JSON tasks at low/medium effort — treat that stop reason as a failed attempt and retry, per `models/sonnet.md`.
  **New this cycle:** Sonnet 5.6's migration guide documents a new `schema_enforcement_failed` stop reason for
  rare schema mismatches (not returned by 5.5) and higher strict-tool complexity limits (256 tools, not 20) —
  judged too deep/API-surface-specific for this lean prompting reference; flagged for a human in this cycle's
  CHANGELOG entry rather than added here.

> NOTE: Anthropic docs are also served from `docs.anthropic.com` / `docs.claude.com`; the
> `platform.claude.com` paths above are the canonical ones as of the verified date.
