# Task 02 — Draft plan document `03-macro-researcher.md`

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-01
**Blocks:** task-03

---

## Context

Author the **third Phase B plan document**. Team 3 (Macro Researcher) is the macro-narrative-synthesis team — country/region/city/neighborhood theses for GR/CY/PT/ES, consumed by Teams 1 and 4 and the meta-team.

This is the **third use of the canonical Phase B template**. The structure is locked; reuse the section ordering from doc 02 v0.2 (which is itself a clean implementation of the doc-01-locked-in shape).

**Required reading:**

1. `development/plans/master_plan.md` v0.5 — constitution, in full
2. `development/FounderDesicions/Desicion-task-5.md` — **binding** constitutional supplement (5 closed OQs, channel-filename rename)
3. `development/FounderDesicions/Desicion-task-9.md` — **binding** further supplement (vault/15-market-scans/ ratified, new-vault-folder pattern, downstream-team build-order principle)
4. `development/plans/01-property-analyzer.md` v0.2 — first canonical Phase B template
5. `development/plans/02-market-scanner.md` v0.2 — latest exemplar; mirror this most closely for structure
6. `development/research/data-sources-macro-researcher.md` — output of task-01; cite in §8
7. `development/research/data-sources-property-analyzer.md` — for overlap notes
8. `development/research/data-sources-market-scanner.md` — for cross-team consistency

**Hard rules — recap (your task brief, agent definition, and both decisions files are authoritative):**

**Geographic / scope:**
- GR/CY/PT/ES only.
- Free / public macro sources only as primary; paid out of scope (master_plan §17).

**Decisions-file constraints (BINDING):**
- Channel filename: `shared/channels/meta-to-macro-researcher.md` — ASCII, no `↔` glyph anywhere.
- Confidence scale: `high | medium | low` everywhere — including for macro indicators where finer numerical granularity might tempt you (e.g. "70% confidence in this RPPI series being current"). No exceptions; if you want a finer scale, flag as RFC in §12.
- Re-records of macro indicators: versioned, never overwriting. Macro series get revised by national stats offices (e.g. Q1 GDP first release, then second release, then final). Each version preserved.
- Comp dedup + `source_count`: applies if Team 3 deduplicates macro indicators across overlapping sources (e.g. ECB SDW + national stats office both publishing the same series). One canonical row + `source_count` ≥ 1.
- Credentialed-fetch / anti-bot: build-on-demand only.

**Vault writes (from master_plan §10.2 + Desicion-task-9.md):**
- Team 3 writes `vault/20-markets/{country}-{city}.md` (or `{country}-{region}.md` for non-city macro notes).
- Team 3 co-writes `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` with Team 4 (Forward-Looking). The two teams must coordinate; the doc must specify the coordination model (e.g. distinct sections within a note, or one team owning each note with read-only access for the other).
- Team 3 reads but does NOT write `vault/10-properties/`, `vault/15-market-scans/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, `vault/80-deal-pipeline/`.
- Team 3 writes `vault/99-runs/{date}-macro-researcher-{run_id}.md` (per-team run logs).
- **No new vault folder needed** — `vault/20-markets/` and `vault/30-neighborhoods/` already in master_plan §10.2.

**Build-order principle (Desicion-task-9.md §5):**
- Team 3's outputs (`vault/20-markets/`, `vault/30-neighborhoods/`) are consumed by Team 1 (per master_plan §11.2 of doc 01) and Team 4. Team 1 is therefore a downstream consumer.
- BUT: Team 3 produces standalone narrative value — its outputs are useful even before Team 1 exists, as research artifacts. So Team 1 is NOT a build prerequisite for Team 3 in the same way Team 1 is for Team 2.
- §11.1 should list Team 3's prereqs as: docs 09, 11, 12, 13, 14, 15, 16. Possibly 04 (Forward-Looking) since they co-write `vault/30-neighborhoods/`. The plan-author should think this through.

**Doc 01 OQ #1 — REQUIRED RECOMMENDATION:**
Doc 01 §13 OQ #1 asked whether Property Analyzer (Team 1) should ever write (append-only) to `vault/30-neighborhoods/`, or strictly read-only. v0.2 default is read-only; the open question deferred resolution to **doc 03**. **Doc 03 must make a recommendation.** Two candidate paths:
- **Hold the line at read-only:** Team 1 surfaces neighborhood-level signals via manifest open-issues / suggested-next-actions, which the meta-team routes to Team 3 (or Team 4) as a TASK. Team 3 (or Team 4) then writes the update. Cleaner separation; slower turnaround.
- **Allow append-only carve-out for Team 1:** Team 1 may append to a `## Property Analyzer addenda` section of an existing `vault/30-neighborhoods/` note when a property analysis surfaces materially new neighborhood context. Faster turnaround; risks information drift if Team 3 doesn't cycle back to integrate the addenda.

The plan-author must pick one (with reasoning) and put the recommendation in §11 or §12. Slava ratifies at the gate.

**Structural:**
- 14 sections in canonical ordering (mirror doc 02 v0.2 exactly).
- §1 final paragraph must enumerate all 14 sections explicitly.
- §11 split into 11.1 build / 11.2 operational.
- §14 references both decisions files + master_plan version pin.
- Status: `Draft — awaiting Slava review`.

**Anti-patterns:**
- Don't pre-specify Postgres schemas, MCP servers, scrapers, skill internals.
- Don't drift into doc-01 single-listing language or doc-02 portal-scanning language. Team 3 is macro narrative.
- Don't silently re-open any closed OQ from either decisions file.
- Don't propose a new vault folder — `vault/20-markets/` and `vault/30-neighborhoods/` cover it.
- Don't skip the doc 01 OQ #1 recommendation.

**Content shape (from master_plan §12 Team 3):**
- Country / region / city / neighborhood macro theses across GR/CY/PT/ES.
- Synthesizes house price indices, rental yields, vacancy, demographics, employment, tourism, regulatory context.
- Outputs consumed by Team 1, Team 4, meta-team.
- Likely sub-agents: orchestrator, country-data-fetcher (per-country specialist), index-aggregator, narrative-writer, manifest-writer.
- Workflow per channel task: pick `Status: Pending` → fetch indicators for the requested geography → synthesize narrative → write `vault/20-markets/` and/or `vault/30-neighborhoods/` note pair (with Postgres `markets` / `neighborhoods` row in same step per Philosophy 3) → manifest → channel reply.

When done, report back with:
- File written
- Section count and rough word count
- Any open questions added (and their proposed deferral targets)
- Any conflicts with master_plan or with the decisions files flagged in §12
- The recommendation made on doc 01 OQ #1 with reasoning
- What was deferred to other plan docs
- Confirmation that all relevant decisions-file constraints honored
- Confirmation that the channel path is ASCII `meta-to-macro-researcher.md` everywhere
