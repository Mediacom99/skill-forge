# Sources — claude-prompt-crafting references

**last-verified: 2026-12-21** · vendor: Anthropic · official docs only.

> **2026-12-21 cycle:** Re-fetched all thirteen tracked prompting pages plus the untracked cross-model pages
> (#14, #15, #16), and discovered that #15 (`refusals-and-fallback`) and #16 (`fallback-credit`) have both
> been restructured since last cycle: the category table and the per-model fallback-target list they used to
> carry inline now live on dedicated reference subpages, newly added below as **#17** (`fallback-models`),
> **#18** (`preserved-thinking/prefix-checks`, pulled in while re-verifying the preserved-thinking claim), and
> **#19** (`categories`). Three genuine findings, all fixed:
> 1. **Preserved thinking's 400 isn't uniformly account-date-gated.** Every `models/*.md` file (and the
>    volatile item below) stated "a 400 for accounts created on or after 2026-08-31" across all seven
>    preserved-thinking models alike. The new #18 shows this is wrong for three of them: **Claude Fable 5.2,
>    Mythos 5.2, and Mythos 5.1 always 400** on an invalidated thinking block, unconditionally. Only **Fable
>    5.1, Opus 5.5, Sonnet 5.5, and Haiku 5.5** have the account-date-gated "possible 400" behavior, and even
>    then only on Amazon Bedrock and Google Cloud (Google managed) — elsewhere, or for pre-cutoff
>    accounts/projects there, the stale block can reach the model unbilled with no error at all. Fixed in
>    `models/fable.md` (the shared section) and `techniques-advanced.md`'s brief mention.
> 2. **Fable 5's fallback targets were incomplete.** `models/fable.md` cited the Fable 5 page's own prose for
>    "Claude Opus 4.8" as its only fallback target. The canonical table at #17 lists **Claude Opus 5 and
>    Claude Opus 4.8** — two targets, not one; the Fable 5 page's prose just never mentioned the first. Fixed
>    in `models/fable.md`.
> 3. **#15/#16 restructured; citations updated.** The general `refusals-and-fallback` page no longer states
>    its own category-to-model scoping or per-model fallback targets inline — it now links out to the new
>    `reference/categories` (#19) and `reference/fallback-models` (#17) subpages. Likewise `fallback-credit`
>    (#16) dropped the "Where it works" section a prior cycle's note described; the authoritative per-model
>    target table now lives only at #17. Re-pointed the citations in `models/fable.md` and in the table below
>    so future cycles check the pages that actually carry these facts, rather than the general landing pages.
>    (Re-fetched both new reference pages' content against every current claim in
>    `models/opus.md`, `models/sonnet.md`, and `models/haiku.md` too — all of it, including the `cryptanalysis`
>    scoping from last cycle and every other category/fallback fact, still matches exactly; no other file
>    needed a change.)
>
> Everything else re-checked clean: model lists, effort defaults/ladders, thinking-disable rules, the
> `between_tools` mode, computer-use toolset strings, and the refusal-category taxonomy per model all still
> match `techniques.md`, `techniques-advanced.md`, `examples.md`, and every `models/` file exactly. No new
> model generation (no "5.6" of any family) has shipped. `frontier_llm` is still absent from Opus 5.5's own
> page as fetched this cycle — re-check again next cycle.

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
| 9 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5 | **Opus 5.5** (current Opus flagship; added 2026-09-28): effort default drops to `medium`, thinking cannot be disabled at all, migrating a thinking-disabled Opus 5 integration, safeguard-refusal categories (biology, reasoning-extraction, and — **new 2026-12-14** — a narrow `cryptanalysis`/`cyber` cryptography carve-out), unattended-run text-only turn-ends, progress-update mechanics, multi-app exploration, multiagent time budgets, chat thinking instructions, pasted-text marking, vision tooling, frontend defaults |
| 10 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5 | **Sonnet 5.5** (current Sonnet flagship; added 2026-10-12): recalibrated effort (workload-dependent starting point), the new `between_tools` lowest-thinking setting, initiative/scope steering, JSON output on reasoning tasks, progress updates, tool use in chat, mid-turn-user-message injection misread, coding verification, tolerant tool-call handling, vision tooling, 5-category safeguard refusals (`cyber`/`bio`/`frontier_llm`/`reasoning_extraction`/`general_harms`) with partial fallback |
| 11 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5 | **Haiku 5.5** (current Haiku flagship; added 2026-10-12) — **first-ever dedicated Haiku prompting page**: first Haiku model with `effort` levels (replaces `budget_tokens`), search grounding with today's date, JSON output with custom tools, early-stopping prevention, coding verification, mid-turn-user-message injection misread, chatbot system-prompt adherence, 5-category safeguard refusals (`cyber`/`frontier_llm`/`bio`/`general_harms`/`reasoning_extraction` — the last stated in prose rather than the page's own bulleted list; resolved 2026-12-07, see below), no server-side fallback |
| 12 | ~~https://platform.claude.com/docs/en/models/fable-5-1/whats-new-fable-5-1~~ — redirects to https://platform.claude.com/docs/en/models/fable-5-1/overview | **Retired**, confirmed again this cycle (still 307-redirects; the overview page's "Resources" card list still has no "what's new" link). **Resolved 2026-12-14** — the fact this source supported ("the permitted fallback targets for Claude Fable 5.1 are Claude Opus 4.8 and Claude Opus 5," cited in `models/fable.md`) is now independently re-confirmed by new source #16 (`fallback-credit`), which states the same two targets directly. The prior cycle's "flagged for a human" note no longer applies. |
| 13 | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2 | **Fable 5.2 / Mythos 5.2 (current Fable flagship, superseding 5.1).** Discovered 2026-11-30 via the Fable 5.1 model-overview page ("Claude Fable 5.1 is a legacy model, and Claude Fable 5.2 is the current Fable model") and the best-practices page's (#2) now-updated model-guidance table. Covers: effort calibration, finishing the whole task, approvals, code ownership, user-facing progress updates, subagent delegation expectations, caution that builds up across sessions, reviewing prompts/harnesses written for earlier models, writing reports for low-context readers, and a safeguard-refusal taxonomy — **re-fetched 2026-12-14: now six named categories plus `null`**, up from the five previously recorded (its own bulleted list now names `cryptanalysis` alongside `cyber`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`). **Not yet added to `.source-hashes.json`** — out of scope this cycle, owned by the check-sources Action; flagged below alongside the still-missing Opus 5.5 / Sonnet 5.5 / Haiku 5.5 entries |
| 14 | https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2 | **Untracked** (cited only for facts the dedicated prompting page, #13, doesn't itself state): the source for the four breaking API changes (prefix-check 400s, thinking-block model-pairing, `computer_20251124` retirement, advisor-tool pairing) and pricing (Fable 5.2 input/output run ~20% cheaper than Fable 5.1) — re-fetched again 2026-12-21, unchanged. Its "Refusals, fallback, and billing" section still only links out (to #17) rather than stating Claude Fable 5.2's fallback targets directly. |
| 15 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback | **Untracked** (cross-model landing page covering every current model's refusal mechanics; not added to `.source-hashes.json` — out of scope, owned by the check-sources Action). **Restructured this cycle:** no longer states category scoping or fallback targets inline — it now links out to dedicated reference subpages for both, new sources #19 (`reference/categories`) and #17 (`reference/fallback-models`); see those rows for the facts this row used to carry. Still confirms, in its own availability tables, that classifier refusals and (separately) Managed Agents support are live on the same model set as before (no new model). |
| 16 | https://platform.claude.com/docs/en/build-with-claude/fallback-credit | Covers the manual-retry "fallback credit" discount mechanism. **Restructured this cycle:** the "Where it works" section a prior cycle's note described (per-model permitted fallback targets) is gone from this page — it's now a beta-feature guide (usage, redemption, availability-by-platform) with no per-model target list of its own. The authoritative target table now lives only at #17; don't cite this page for fallback targets going forward. Untracked, not added to `.source-hashes.json` — out of scope, owned by the check-sources Action. |
| 17 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models | **New this cycle, untracked** (the canonical "Permitted fallback models" table; supersedes #16 for this fact; not added to `.source-hashes.json` — out of scope). **Claude Fable 5.2:** Claude Fable 5.1, Claude Opus 5, Claude Opus 4.8. **Claude Fable 5.1, Claude Fable 5:** Claude Opus 5, Claude Opus 4.8 — **note Claude Fable 5 also permits Opus 5**, not just Opus 4.8 as `models/fable.md` previously (and incorrectly) stated from the Fable 5 page's own prose; fixed this cycle. **Claude Opus 5.5:** Claude Opus 5, Claude Opus 4.8. **Claude Opus 5:** Claude Opus 4.8. **Claude Sonnet 5.5:** Claude Sonnet 5. **Claude Haiku 5.5:** none (no server-side fallback, no fallback credit). Also notes the same Fable-5.1-as-target cryptanalysis-only nuance on Bedrock/Google-managed that #16 used to carry — still judged too narrow for this lean reference. |
| 18 | https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks | **New this cycle, untracked** (not added to `.source-hashes.json` — out of scope). Its "What each model does when the prefix check fails" table shows the 400-on-invalidated-thinking-block behavior is **not** uniform across the seven preserved-thinking models as every `models/*.md` file previously stated: **Claude Fable 5.2, Claude Mythos 5.2, and Claude Mythos 5.1 always 400** (unconditional); **Claude Fable 5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5 only "possibly" 400**, gated by account/project first-use date (on or after 2026-08-31) and only on Amazon Bedrock and Google Cloud (Google managed) — elsewhere, or for pre-cutoff accounts there, the stale block can reach the model unbilled with no error. Fixed in `models/fable.md` and `techniques-advanced.md`. |
| 19 | https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories | **New this cycle, untracked** (the category-to-model scoping table that used to live inline on #15; not added to `.source-hashes.json` — out of scope). Confirms, unchanged from last cycle: `cryptanalysis` scoped to **Claude Fable 5.2, Claude Mythos 5.2, and Claude Opus 5.5 only**; Claude Sonnet 5.5 and Claude Haiku 5.5 have "all but `cryptanalysis`" (5 categories); Claude Opus 5 has "fewer" categories than Opus 5.5 (no `cryptanalysis`, matching the existing `models/opus.md` note). `reasoning_extraction`'s model list is unchanged (Fable 5.2/5.1/5 + matching Mythos, Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5). Still doesn't give Fable 5.1 a full category count of its own, so the open question of whether its taxonomy is narrower than Fable 5.2's (carried in `models/fable.md` as "three categories") remains unresolved pending stronger evidence. |

## Reference files → sources
Which source backs which reference file (reconcile the file when its backing source drifts). Each per-model
file also carries its own `last-verified` header.

| Reference file | Backed by |
|----------------|-----------|
| `techniques.md` · `techniques-advanced.md` | #1, #2 (template variables now covered by #2; former #5 retired) |
| `models/opus.md` (Opus 5.5 + Opus 5 deltas + legacy Opus 4.8 notes) | **#9** primary (current flagship) + **#3** (Opus 5, previous generation) + **#7** (legacy Opus 4.8) + **#19** (untracked, cited for the `cryptanalysis` category's model scope — supersedes #15, which now only links out to it) |
| `models/fable.md` (Fable 5.2 / Mythos 5.2 + legacy Fable 5.1 / Fable 5 deltas) | **#13** primary (current frontier) + **#8** (Fable 5.1, now legacy) + **#4** (Fable 5 base) + **#12**, **#14** (untracked, no longer state fallback targets directly) + **#17**, **#18** (untracked, the current fallback-target and preserved-thinking facts) |
| `models/sonnet.md` (Sonnet 5.5 + Sonnet 5 deltas) | **#10** primary (current flagship) + **#6** (Sonnet 5, previous generation) |
| `models/haiku.md` (Haiku 5.5 + legacy Haiku 4.5 notes) | **#11** primary (current flagship, first dedicated Haiku page) + **#2** for the legacy Haiku 4.5 section (no dedicated 4.5 page ever shipped) |

> Thirteen prompting URLs are now identified (eleven previously tracked plus **Fable 5.2**, #13, discovered
> this cycle from the Fable 5.1 model-overview page's "Fable 5.1 is a legacy model, Fable 5.2 is the current
> Fable model" notice and the best-practices page's now-updated model-guidance table). This refresh **cannot
> seed `.source-hashes.json` itself** — editing that file is out of scope for this cycle (the check-sources
> Action owns it exclusively); the Action (or a maintainer) needs to add `prompting-claude-fable-5-2`,
> `prompting-claude-opus-5-5`, `prompting-claude-sonnet-5-5`, and `prompting-claude-haiku-5-5` — each seeded
> `null` — before drift detection covers them. **All four are still absent from `.source-hashes.json` as of
> this cycle** (only the original seven URLs are tracked) — the Opus/Sonnet/Haiku 5.5 gap was flagged again in
> the 0.7.5/0.7.6 PRs and remains unresolved; Fable 5.2 is a new instance of the same gap, and a structural one:
> **hash-diffing can only ever flag drift on a URL already in the file — it cannot discover a brand-new page.**
> The Fable 5.2 release was found by this cycle's manual source-by-source fetch, not by the Action, precisely
> because no hash entry existed to drift. A maintainer should add all four URLs in one pass.

## Volatile items to recheck each cycle
- **Prefill removal** — applies to Claude 4.6 and newer, incl. the whole 5-series (Fable 5.2 / Mythos 5.2 /
  Fable 5.1 / Mythos 5.1 / Fable 5 / Mythos 5 / Opus 5.5 / Opus 5 / Sonnet 5.5 / Sonnet 5 / Haiku 5.5) **and
  Claude Mythos Preview**; it's the *last* assistant turn only. *(Settled 2026-09-07: "Claude Mythos Preview"
  is a distinct model named on #2 — it links to anthropic.com/glasswing — not alternate naming for Mythos 5.
  It has no dedicated prompting page; don't re-flag it.)*
- **Effort levels & adaptive thinking** — parameter names, levels (low…max), defaults move per model
  (**Fable 5.2** (new this cycle — current frontier): default `high`, re-sweep rather than porting a 5.1
  value, most of the capability gain is already present at `high`, `low` scores close to what 5.1 needed
  higher effort for; **Fable 5.1** (now legacy): default `high`, gains largest at the top, `medium` ≈ Fable 5
  at lower cost, `low` competitive with smaller models; **Opus 5.5** (current Opus flagship): default
  **`medium`** (down from Opus 5's `high`), thinking **cannot be disabled at all**; **Opus 5** (previous
  generation): default `high`, `low`/`medium` efficient/liberal, `xhigh` for demanding coding/agentic,
  thinking on by default but disable-able at effort ≤ `high`; **Sonnet 5.5** (current flagship): levels
  **recalibrated** vs. Sonnet 5 (re-sweep, don't port), `high` is the API default but pick a
  workload-dependent starting point (`medium` for well-specified agentic coding, `medium`/`low` for chat);
  lowest thinking setting is **`between_tools`** (not `disabled` — Sonnet 5.5 has no `disabled` mode),
  accepted at effort ≤ `high` only; **Sonnet 5** (previous generation): `high` default, thinking on by
  default, disable-able (`disabled`) at any effort; **Haiku 5.5** (current flagship, **first Haiku model
  with effort levels at all**): default **`medium`**, thinking on by default, disable-able (`disabled`) at
  effort ≤ `high` only (400 at `xhigh`/`max`) — replaces Haiku 4.5's `budget_tokens`. Legacy Opus 4.8 /
  Sonnet 4.6 default thinking **off**. The Fable family (5.2 / 5.1 / 5) and **Opus 5.5** are
  adaptive-thinking-only with no disable option at all. **Effort names do not map to the same amount of
  thinking across models or even across generations of the same family** — re-sweep per model, every cycle a
  new generation ships (Opus 5→5.5, Sonnet 5→5.5, Haiku 4.5→5.5, and now Fable 5.1→5.2 all moved the
  cost/quality curve).
- **`between_tools` thinking mode (Sonnet 5.5 only, new this cycle)** — a third thinking state alongside
  adaptive-on and (on models that support it) disabled: lowest-latency, accepted only at effort ≤ `high`
  (400 at `xhigh`/`max`), rejects `display`/`budget_tokens`/`block_binding` fields (400), and blocks
  per-message effort changes (400 — use adaptive thinking if you need mid-conversation effort changes). In a
  tool-less request it means **no thinking at all**, unlike adaptive thinking at low effort which still thinks
  when complexity warrants it — recheck whether any other model picks up this mode in a future cycle.
- **Per-model pages** — model names (Opus / Sonnet / Haiku / Fable / Mythos + versions) and their tips
  change; current set: **Fable 5.2 / Mythos 5.2** (new this cycle — current frontier, own page — #13),
  Fable 5.1 / Mythos 5.1 (**now legacy**, own page — #8), Fable 5 / Mythos 5, **Opus 5.5** (current Opus
  flagship, own page — #9), Opus 5 (previous generation, own page — #3), **Sonnet 5.5** (current Sonnet
  flagship, own page — #10), Sonnet 5 (previous generation, own page — #6), **Haiku 5.5** (current Haiku
  flagship, own page — #11 — **the first dedicated Haiku prompting page ever shipped**), Haiku 4.5 (legacy,
  no dedicated page of its own — still backed by #2 + the model overview). **Opus 4.8 / 4.7 / 4.6 are
  legacy** (the 4.8 page is still live, tracked as #7). Every current-generation flagship across all four
  families (Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5) now has a dedicated page, named together on the
  best-practices page's (#2) model-guidance table. Re-checked this cycle: Opus 5.5, Sonnet 5.5, and Haiku
  5.5 are all still current — no "5.6" generation has shipped for any of those three families; Fable is the
  only family that moved.
- **New 2026-12-14 — a `cryptanalysis` category, scoped to three models only.** A narrow, cyber-adjacent
  safeguard for research aimed at breaking widely used cryptography deployed in real-world systems (including
  legacy/deprecated schemes; some benign math research can trigger it too) now has its own named category,
  confirmed on **Claude Fable 5.2 / Mythos 5.2** and **Claude Opus 5.5** only — their own dedicated pages (#13,
  #9) and the cross-model category table (now at #19, re-confirmed unchanged this cycle; was inline on #15
  before that page's restructuring) all agree on this scope. These refusals can carry either `cryptanalysis`
  or plain `cyber`, so handle both; the Cyber Verification Program doesn't lift either. Not present on Sonnet
  5.5, Haiku 5.5, or Fable 5.1's own pages as fetched this cycle — recheck whether it spreads to them next
  cycle. Fixed in `models/opus.md` and `models/fable.md`.
- **Safeguard refusal category taxonomy is widening and diverging by model** — Opus 5.5 names 3 categories
  (biology, cybersecurity, `reasoning_extraction`) plus the new narrow `cryptanalysis` carve-out above;
  **Sonnet 5.5 names 5** (`cyber`, `bio`, `frontier_llm`,
  `reasoning_extraction`, `general_harms`); **Haiku 5.5 also names 5**, matching Sonnet 5.5 (`cyber`,
  `frontier_llm`, `bio`, `general_harms`, and `reasoning_extraction` — **resolved 2026-12-07:** its own page's
  category list omits `reasoning_extraction`, but states it separately in the same section, and the cross-model
  categories reference (now at #19; was inline on #15) lists Haiku 5.5 among the models that return it,
  settling two prior cycles' open question); **Fable 5.2 names 6 plus a `null` fallback** (`cyber`, `cryptanalysis` — new this
  cycle, see above — `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`, `null`) — widened from Fable
  5.1's 3 (`cyber`, `bio`, `reasoning_extraction`, no `frontier_llm`/`general_harms`/`cryptanalysis`), now
  exceeding Sonnet 5.5's taxonomy by the explicit `null` catch-all plus the narrow `cryptanalysis` carve-out.
  `frontier_llm` (declining requests that could assist a
  competing model's development) now appears on Sonnet 5.5, Haiku 5.5, and Fable 5.2 — still absent from
  Opus 5.5's own page as fetched this cycle; recheck next cycle whether Opus 5.5 gains it too. **Resolved
  2026-11-02:** the dedicated **Opus 5** page (previous generation, #3) carries its own "Reasoning in the
  response" section naming `reasoning_extraction` — so that category was not new to Opus 5.5, only
  **biology** was. **Changed this cycle:** the best-practices page's (#2) "rely on thinking instead" note no
  longer inlines its own model list — it now links out to the `refusals-and-fallback` page's (#15) "Keep
  reasoning in thinking blocks" section, whose list names Claude Fable 5.2, Fable 5.1, and Fable 5 (plus the
  matching Mythos models), Opus 5.5, Opus 5, Sonnet 5.5, **and Haiku 5.5** — so "still not Haiku 5.5",
  carried in this note for three prior cycles, is now resolved the other way: Haiku 5.5 is included. Re-fetch
  #15 if that list changes again. **Server-side fallback scope also diverges by
  model**: Opus 5.5 retries every category except `reasoning_extraction`; **Sonnet 5.5 retries only `cyber`
  and `frontier_llm`** (not `bio`, `reasoning_extraction`, or `general_harms`); **Haiku 5.5 has no
  server-side fallback at all**; **Fable 5.1 falls back to Claude Opus 4.8 or Claude Opus 5; Fable 5.2 adds
  Claude Fable 5.1 as a third target (changed 2026-12-14 — see below)**, with categories that have no
  recommended fallback (e.g. `reasoning_extraction`) returning the refusal unretried. Don't assume parity
  across families — recheck each model's own page every cycle.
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
  **seven** models: Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.5,
  Claude Sonnet 5.5, and Claude Haiku 5.5 (still confirmed *not* Fable 5/Mythos 5, Opus 5, or Sonnet 5).
  **Corrected this cycle — the 400 isn't uniform across those seven.** The best-practices page (#2) no longer
  enumerates them inline at all; it now links out to the dedicated `preserved-thinking/prefix-checks` page
  (new source #18), whose own per-model table shows the failure mode actually splits in two: **Claude Fable
  5.2, Claude Mythos 5.2, and Claude Mythos 5.1 always 400** on an invalidated block, unconditionally — no
  account-date gate at all, resolving (the other way than assumed) the Mythos-5.1-specific nuance flagged two
  cycles ago, since Fable 5.2 and Mythos 5.2 turn out to share it too, not just Mythos 5.1. **Claude Fable
  5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5 instead only "possibly" 400**, and only on
  Amazon Bedrock and Google Cloud (Google managed): there, the 400 applies to accounts/projects that first
  used Claude on that platform on or after **2026-08-31**; elsewhere, or for pre-cutoff accounts/projects on
  those two platforms, a failing block can instead reach the model unbilled with no error. Fixed in
  `models/fable.md` (the shared section both `models/opus.md` and the lean appendix defer to) and in
  `techniques-advanced.md`'s brief mention. The opt-in
  `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (beta,
  `thinking-binding-controls-2026-08-01`) escape hatch is unchanged and still documented in `models/fable.md`
  and `models/opus.md`.
- **Turn-scoped and mid-conversation system messages** — the `clear_at: "next_user_message"` and
  `thinking.display: "updates"` mechanics are in **beta** (headers `mid-conversation-system-clear-at-2026-08-21`,
  `thinking-display-updates-2026-08-18`), unchanged this cycle and now confirmed used identically on Opus 5.5
  and Sonnet 5.5. **New this cycle:** per-message effort changes need the `mid-conversation-output-config-2026-07-01`
  beta header (seen on the Haiku 5.5 page; Sonnet 5.5's page describes the same mechanism without citing the
  header string — confirm it matches next cycle). Recheck all three for GA / header changes.
- **Sonnet API constraints** — `temperature`/`top_p`/`top_k` at non-default values return 400 (unchanged,
  Sonnet 5 and carried to 5.5); manual extended-thinking `budget_tokens` is removed (400) on both generations.
  Sonnet 5's tokenizer produces ~30% more tokens for the same text vs. Sonnet 4.6 (re-check `max_tokens`
  budgets ported from 4.6); Sonnet 5.5's own page doesn't repeat a tokenizer-specific claim but does warn that
  effort levels are recalibrated — don't assume parity on either axis without re-sweeping.
- **Computer / browser tool versions** — Sonnet 5 and Opus 4.8 still list the `computer_toolset_20260801`
  toolset and `browser_toolset_20260801` alongside the older `computer_20251124`; resolutions still cap at
  2576px / 3.75MP. Neither the Sonnet 5.5 nor the Haiku 5.5 page repeats toolset version strings (their
  vision sections cover crop/zoom tooling only) — not necessarily a drop, just not reiterated; recheck if a
  computer-use-specific page appears for either. **New this cycle:** Fable 5.2 retires the older
  `computer_20251124` tool outright (400 on every platform except Amazon Bedrock) — only the
  `computer_toolset_20260801` toolset is accepted elsewhere, per its untracked "What's new" page (#14).
- **Structured Outputs / API surface** — verify the current way to force formats. New this cycle: Sonnet 5.5's
  page documents a `stop_reason: "max_tokens"` failure mode specific to combining structured outputs with
  reasoning-heavy JSON tasks at low/medium effort — treat that stop reason as a failed attempt and retry,
  per `models/sonnet.md`.

> NOTE: Anthropic docs are also served from `docs.anthropic.com` / `docs.claude.com`; the
> `platform.claude.com` paths above are the canonical ones as of the verified date.
