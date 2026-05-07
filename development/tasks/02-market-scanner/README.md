# Task board: Plan document 02 — Team 2 Market Scanner

**Plan target:** `development/plans/02-market-scanner.md` (does not yet exist)
**Constitution:** `development/plans/master_plan.md` (v0.5)
**Constitutional supplement:** `development/FounderDesicions/Desicion-task-5.md` (Slava decisions at v0.2 approval gate of doc 01, 2026-05-07)
**Phase:** B — Team plans (master_plan §13)
**Template doc:** `development/plans/01-property-analyzer.md` v0.2 (Approved 2026-05-07; canonical Phase B 14-section template)
**Status target on completion:** `Approved` (after task-05 Slava gate)

This is **planning work, not build work**. No code, no folder materialization (`teams/`, `shared/`, `vault/`, `infra/`). We produce one Markdown plan document specifying Team 2 (Market Scanner) — the team that scans portals for new listings and routes promising candidates to Property Analyzer (Team 1).

---

## Required reading before starting any task

1. `development/plans/master_plan.md` v0.5 — constitution
2. `development/FounderDesicions/Desicion-task-5.md` — supplements master_plan with 5 closed open-questions and the channel-filename rename. Treat as binding.
3. `development/plans/01-property-analyzer.md` v0.2 — the canonical Phase B template. Doc 02 must reuse the same 14-section ordering, the same deferral patterns, the same dependency split.
4. `development/research/review-01-property-analyzer.md` — the v0.1 review whose findings shaped the template. Useful for anticipating reviewer concerns on doc 02.

---

## Tasks

| # | Task | Agent | Status | Depends on | Output |
|---|---|---|---|---|---|
| 01 | Research free public data sources (GR/CY/PT/ES) for Market Scanner | `data-source-researcher` | Done (2026-05-07) | — | `development/research/data-sources-market-scanner.md` (54 sources; thinnest coverage: ES due to Idealista DataDome wall) |
| 02 | Draft `02-market-scanner.md` — full plan document | `plan-author` | Done (2026-05-07) | 01 | `development/plans/02-market-scanner.md` (v0.1, ~5.2k words; 7 new OQs MS-1…MS-7; §12 flags `vault/15-market-scans/` as new vault folder) |
| 03 | Review the draft against master_plan + decisions file | `plan-reviewer` | Done (2026-05-07) | 02 | `development/research/review-02-market-scanner.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical / 0 Major / 3 Minor; G1–G6 all PASS) |
| 04 | Apply review fixes; finalize draft for Slava | `plan-author` | Done (2026-05-07) | 03 | `development/plans/02-market-scanner.md` v0.2 (3 Minor findings F-01/F-02/F-03 all applied; G1–G6 still PASS; status remains `Draft — awaiting Slava review`) |
| 05 | Slava review gate on v0.2 | `human:slava` | Done (APPROVED 2026-05-07) | 04 | Decision in `../../FounderDesicions/Desicion-task-9.md`; doc status → `Approved` (v stays 0.2); MS-2 closed; `vault/15-market-scans/` ratified; build-order principle established; doc 03 unblocked |

Tasks 01–04 are agent work, run sequentially. Task 05 is the founder-approval gate per the cadence Slava set in doc-01's decisions file (§7.3): every Phase B doc gets its own gate, no batch approval.

---

## How to run

See `run-tasks.md` (mirrors doc-01's). For each task: open the task file, hand it to the named agent, verify acceptance criteria, mark Done.

---

## Constraints binding on doc 02 from prior decisions

These came out of task-05 on doc 01 and apply to **every** subsequent Phase B doc. The plan-author and plan-reviewer must enforce them:

1. **Channel filenames are ASCII.** Doc 02 references its channel as `shared/channels/meta-to-market-scanner.md`. Never `meta↔market-scanner.md`.
2. **Confidence scale is `high | medium | low` everywhere.** Doc 02 must not propose finer-grained scales for per-claim confidence. If it wants to, that's an RFC against the decisions file, not a default.
3. **Re-analysis = versioned, never overwrite.** When Market Scanner re-records a known listing, schema constraints from doc 12 will support versioning (per OQ #4 closure). Doc 02 should mention this in §7.1 if it commits any Postgres writes.
4. **Comp dedup at find-comps + `source_count` signal.** Same data-modeling commitment if Market Scanner deduplicates listings across portals (it likely does — that's its core job).
5. **Credentialed-fetch via build-on-demand MCP.** If Market Scanner hits paywall / login / agent-only portals, it transitions to `Status: Blocked` and surfaces `needs-credentialed-fetch` in the manifest. No speculative credentialed-fetch infrastructure.
6. **14-section structure preserved exactly.** Mission → in/out of scope → inputs → sub-agents → skills → outputs → data sources → workflow → failure modes → dependencies → conflicts → open questions → document control. Plus the "what this document is" intro section, totalling the canonical 14.

---

## Differences from doc 01 to anticipate (so doc 02 doesn't accidentally copy doc-01-isms)

- Doc 01 is **single-listing depth**. Doc 02 is **market-wide breadth**: portal scanning, candidate flagging, watchlist maintenance.
- Doc 02's outputs are *candidates* and *signals* routed to other teams (especially Team 1). It does not write `vault/10-properties/` notes directly — that's Team 1's Philosophy-3 responsibility on the property entity. Doc 02 likely owns a different vault folder (TBD — perhaps `vault/15-market-scans/` or `vault/80-deal-pipeline/`; the doc must commit to one).
- Doc 02's data-sources research (task-01) will overlap heavily with doc 01's, but the *use* differs: doc 01 needs sources for deep single-property pulls; doc 02 needs sources for fast list-page scraping with pagination + recency filters.
- Doc 02's failure modes will be different in shape — rate-limits, anti-bot, portal redesigns, deduplication-at-scale issues — not the per-listing forensics issues doc 01 deals with.
- Doc 02 likely depends on Team 1 being callable (the channel `meta-to-property-analyzer.md` is its downstream); doc 01 explicitly does not depend on Team 2.

---

## Success criteria for the whole batch

- `development/plans/02-market-scanner.md` exists at v0.2.
- All 14 standard sections present.
- `plan-reviewer` verdict is APPROVE or APPROVE WITH MINOR FIXES.
- All decisions-file constraints (1–6 above) are honored throughout the doc.
- §12 "Conflicts with master_plan" is either empty (with a "None, and here's why" note) or explicit about any new refinement.
- §13 open-questions list is consistent with the constraints — no re-litigating closed OQs from doc 01 unless explicitly framed as RFC.
- Task 05 (Slava gate) clears with APPROVED before doc 03 begins.

---

## Anti-patterns specific to this batch

- **Re-opening closed open-questions.** If doc 02's draft proposes a finer confidence scale, or non-ASCII channel filenames, or non-versioned re-records — that's a red flag to surface in review.
- **Copy-paste content from doc 01 instead of writing for the team's actual mission.** Doc 02 reuses *structure*, not *content*. Market Scanner ≠ Property Analyzer.
- **Speculative scrapers / portals coverage promises.** Stick to master_plan §4.2 — what the agent demands, not what we imagine it'll need.
- **Authoring before doc 01 references are pinned.** The plan-author needs to read both master_plan v0.5 *and* the decisions file before drafting.
