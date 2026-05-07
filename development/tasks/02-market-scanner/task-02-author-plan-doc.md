# Task 02 — Draft plan document `02-market-scanner.md`

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-01
**Blocks:** task-03

---

## Context

Author the **second Phase B plan document** under `development/plans/`. This document specifies Team 2 — the Market Scanner — its mission, sub-agent structure, skills, inputs, outputs, data sources, workflow, failure modes, dependencies, conflicts, and open questions.

This is the **second use of the canonical Phase B template** established in `01-property-analyzer.md` v0.2. The structure is locked; reuse the section ordering exactly. Doc 02 differs from doc 01 in *content* (Market Scanner is breadth-not-depth, scans portals continuously, routes candidates upstream) but not in *shape*.

**Required reading first:**
- `development/plans/master_plan.md` v0.5 — constitution; §3 (constraints), §4 (working method), §6 (inter-team protocol), §8 (channels), §9 (shared layer), §10 (vault Philosophy 3), §12 (Team 2 mission as stated in master_plan)
- `development/FounderDesicions/Desicion-task-5.md` — **binding constitutional supplement.** Five OQs closed, channel-filename rename, confidence-scale lock-in. Honor every constraint listed there.
- `development/plans/01-property-analyzer.md` v0.2 — the canonical Phase B template. Mirror its 14-section structure, deferral patterns, dependency split.
- `development/research/data-sources-market-scanner.md` — output of task-01; cite it in §8.
- `development/research/data-sources-property-analyzer.md` — for cross-team source consistency.

**Hard rules (recap from your agent definition + decisions file):**

- Geographic scope: GR/CY/PT/ES only.
- Storage decisions follow master_plan §9.4 decision tree.
- Obsidian Philosophy 3: Market Scanner does **not** write `vault/10-properties/` — that's Team 1's entity-pair territory. Market Scanner owns its own entity surface (likely `vault/15-market-scans/` or similar; the doc must commit to one and justify against §10.2 writer policy).
- Manifest format per master_plan §7; channel format per §8 — point to those sections, do NOT redefine them.
- Channel filename is `shared/channels/meta-to-market-scanner.md` (ASCII, per OQ #9 closure).
- Don't pre-specify Postgres schemas, MCP servers, scrapers, skill internals — those belong to docs 11/12/13/14.
- Confidence scale `high | medium | low` everywhere — at run-level *and* per-claim. No exceptions. (OQ #2 closure.)
- Re-records of known listings: versioned, never overwriting. (OQ #4 closure.) If Market Scanner writes any listing-shaped Postgres rows, this constraint applies.
- Comp dedup: at the find/scan layer, with `source_count` signal preserved. (OQ #5 closure.)
- Credentialed-fetch / anti-bot: build-on-demand, not pre-provisioned. (OQ #3 closure.)
- Status field: `Draft — awaiting Slava review`. Do not advance unilaterally.

---

## What to deliver

`development/plans/02-market-scanner.md` (v0.1, Draft — awaiting Slava review).

Use the **canonical 14-section ordering** from doc 01:

1. What this document is
2. Team mission
3. In scope / out of scope
4. Inputs
5. Sub-agent structure
6. Skills
7. Outputs (Postgres / vault / artifacts / manifest / channel reply)
8. Data sources
9. Workflow
10. Failure modes
11. Dependencies on other plan docs (split into 11.1 build / 11.2 operational, per F-09 of doc-01's review)
12. Conflicts with master_plan
13. Open questions
14. Document control

In §1, replicate doc-01's "what this document does NOT do" paragraph adapted to Team 2. In §1's final paragraph, enumerate the 14 sections explicitly (per F-02 of doc-01's review).

In §14, include the master_plan version pin and a row pointing to the decisions file as a reference.

---

## What Team 2 specifically does (from master_plan §12, for grounding)

Master_plan §12 is the canonical mission statement; refine it in §2 of the new doc but do not contradict it. The shape:

- Scans portals continuously (manually-triggered in v1 per master_plan §4.4) for new and changed listings across GR/CY/PT/ES.
- Maintains a watchlist and a deduplicated candidate pool.
- Routes promising candidates to Team 1 (Property Analyzer) via the meta-team.
- Detects price-reduction events, new-on-market events, withdrawal events.
- Does **not** do single-listing depth analysis — that's Team 1's job.
- Does **not** do macro thesis — that's Team 3's job.

Sub-agents will plausibly include something like: orchestrator, portal-scanner-per-country, dedup, change-detector, candidate-router, manifest-writer. Don't over-specify; doc 09 will define the orchestrator pattern.

---

## Outputs to commit to (logical, not schematic)

Following doc-01's pattern:

- **Postgres writes** — at least: `listings_seen` (cardinality: many per scan), `listing_changes` (price-reduce / withdrawn events), `signals` (new-candidate, sharp-price-reduce, etc.). Logical only. Schema is doc 12.
- **Vault writes** — Market Scanner does not write `vault/10-properties/`. It writes its own narrative surface (commit to a folder; flag the §10.2 writer-policy implication if it's a new folder), plus `vault/99-runs/{date}-market-scanner-{run_id}.md` (per master_plan §10.2).
- **Raw artifacts** — `shared/artifacts/{date}/` for raw HTML / JSON of list pages and any captured listing snapshots. Same convention as doc 01.
- **Manifest** — per master_plan §7. Always populate confidence (run-level), Postgres-writes, vault-writes, raw-files, sources-consulted, open-issues, suggested-next-actions, costs.
- **Channel reply** — per master_plan §8.5; brief, conversational, status flip.

---

## Acceptance criteria

- [ ] File exists at `development/plans/02-market-scanner.md`.
- [ ] All 14 sections present in canonical ordering.
- [ ] §1 final paragraph enumerates all 14 sections explicitly.
- [ ] §11 split into 11.1 build prerequisites + 11.2 operational prerequisites.
- [ ] §12 "Conflicts with master_plan" exists, even if "None."
- [ ] §13 open questions are bulleted with proposed deferral target doc + owner.
- [ ] §14 document control includes Master_plan version reviewed against (0.5) and references the decisions file.
- [ ] Channel path uses ASCII `meta-to-market-scanner.md`. No `↔` glyph anywhere.
- [ ] Confidence scale is `high | medium | low` wherever confidence is mentioned.
- [ ] No closed OQ from doc 01 is silently re-opened. (If the doc proposes a different scale, it must be flagged as an RFC against the decisions file in §12, not done quietly.)
- [ ] No Postgres column types, scraper internals, MCP server APIs, skill prompts, or manifest-validation grammar.
- [ ] `development/research/data-sources-market-scanner.md` is cited in §8.
- [ ] Status field reads `Draft — awaiting Slava review`.

---

## Anti-patterns

- Drifting into doc-01-style single-listing depth language. Team 2 is breadth.
- Speculative scrapers / proxy-MCP / anti-bot bypass — keep these as triggers in §10, not specifications.
- Inventing scope (e.g. buyer matching, macro forecasting) — stay in lane.
- Re-opening any of the 5 closed OQs from doc-01's decisions file without flagging it as an explicit RFC.
- Pre-deciding doc 09's orchestrator pattern. §5 names roles; the pattern is doc 09's.

---

## Files this task creates

- `development/plans/02-market-scanner.md`

## Files this task modifies

- None.
