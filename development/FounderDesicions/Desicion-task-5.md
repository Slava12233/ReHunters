# Slava decisions — task-05 (review gate on 01-property-analyzer.md v0.2)

**Decision date:** 2026-05-07
**Decided by:** Slava (founder, approval gate per master_plan §13)
**Task closed:** task-05 (`development/tasks/01-property-analyzer/task-05-slava-review-gate.md`)
**Reviewed document:** `development/plans/01-property-analyzer.md` v0.2
**Reviewed against:** master_plan v0.5
**Companion review:** `development/research/review-01-property-analyzer.md` (12 findings, all addressed in v0.2)

This file is the **constitutional supplement** to master_plan v0.5 and the canonical record of all decisions made at this approval gate. It supersedes any earlier draft text in 01-property-analyzer.md v0.2 where the two conflict.

The development team should treat this file as a **required reference** alongside master_plan when authoring or reviewing any subsequent plan document, until master_plan is patched to v0.6 (see §6 below).

---

## 1. Verdict

**APPROVED — v0.2 is good, lock the template.**

`development/plans/01-property-analyzer.md` v0.2 is approved as-written. The 14-section structure it establishes is locked in as the canonical Phase B team-plan template. Drafting of plan documents 02–08 may begin.

The doc applied all 12 findings from the v0.1 review (1 Major, 11 Minor, 0 Critical) cleanly — verified by the cross-check in §2 below. No further revisions to the document text are required to clear this gate.

### What changes in the document control header

The plan-author should apply only this change to `development/plans/01-property-analyzer.md`:

| Field | New value |
|---|---|
| Status | `Approved` |
| Approved by | Slava |
| Approved date | 2026-05-07 |

**Version stays at 0.2.** Per Slava's decision in this gate, the OQ resolutions and channel-filename rename below are external annotations recorded in this file rather than inline edits to the plan doc. v0.2 remains the canonical version. A future revision (v0.3 or v1.0) may be issued if substantive content changes are required, but not for the annotations in this file.

---

## 2. Cross-check: v0.2 changelog vs review findings

For audit clarity, I (Slava) verified the v0.2 changelog against the v0.1 review's 12 findings before approving. All 12 are addressed:

| # | Severity | Resolution status |
|---|---|---|
| F-01 | Major | Resolved via path (a) — §7.2 reverted to read-only; OQ #1 owns the proposal; §12 explains the demotion |
| F-02 | Minor | §1 final paragraph enumerates all 14 sections explicitly |
| F-03 | Minor | OQ #9 added (now superseded by §3 of this file) |
| F-04 | Minor | §5 paragraph clarifies session-scoped skills |
| F-05 | Minor | §7.1 softened to logical fields |
| F-06 | Minor | §7.4 pins run-level scale to master_plan §7 |
| F-07 | Minor | §8.1 prefaced with "starting sources only" caveat |
| F-08 | Minor | §10 row reads "credentialed-fetch / anti-bot bypass capability" |
| F-09 | Minor | §11 split into 11.1 build / 11.2 operational |
| F-10 | Minor | Resolved jointly with F-01 |
| F-11 | Minor | Master_plan version pin added to §14 |
| F-12 | Minor | §2 glossary parenthetical added |

**Skipped findings: none.**

---

## 3. Sanity-check item resolutions (the five items the task file flagged)

### Sanity-check 1 — `vault/30-neighborhoods/` write policy

**Resolution: Open Question #1 stays open.** The doc's read-only-in-v1 default is correct. The append-only carve-out is not closed today; it will be revisited when plan doc 03 (Macro Researcher) is drafted, since that team owns the folder and should weigh in on the policy.

**Implication for §13 of the plan doc:** OQ #1 wording stays as-is — "Resolve when plan doc 03 (Macro Researcher) is drafted; if Slava approves, ratify in `vault/30-neighborhoods/_README.md` written under doc 12 *and* update §12 of this doc to flag the master_plan §10.2 refinement. If Slava declines, this question closes and §7.2 stays read-only."

**Implication for the meantime:** Property Analyzer is **strictly read-only on `vault/30-neighborhoods/`**. Any new neighborhood signal surfaced by a property analysis is routed via the manifest's `open-issues` / `suggested-next-actions` to the meta-team, which then issues a TASK to Macro Researcher / Forward-Looking. This is the §9.1 step 9 enforcement.

### Sanity-check 2 — `↔` glyph in channel filenames

**Resolution: Decided now (not deferred). Drop the `↔` glyph project-wide and adopt ASCII channel filenames.**

**New convention: Option A.**

```
shared/channels/meta-to-property-analyzer.md
shared/channels/meta-to-market-scanner.md
shared/channels/meta-to-macro-researcher.md
shared/channels/meta-to-forward-looking.md
shared/channels/meta-to-property-forensics.md
shared/channels/meta-to-risk-analyst.md
shared/channels/meta-to-sentiment-catalysts.md
shared/channels/meta-to-calibration.md
shared/channels/human-to-meta.md       (optional, per master_plan §8.8)
```

**Rationale:** Windows-first project; non-ASCII filenames cause real friction with git, shells, IDE search, and tools that escape paths into shell commands. The bidirectional implication of `↔` is preserved by docs and convention; we don't need it in the filename. "to" is mildly directional but the channel format itself (master_plan §8.5 task blocks with `author:` stamps on each entry) makes bidirectionality explicit at the content level.

**This decision supersedes:**
- master_plan v0.5 §8.1 (channel file listing)
- master_plan v0.5 §8.2 (long-lived channel format example)
- master_plan v0.5 §9.1 (`shared/` folder layout — channels listing)
- master_plan v0.5 §6.2 (worked example: "Meta-team appends a new task block to `shared/channels/meta↔property-analyzer.md`")
- 01-property-analyzer.md v0.2 §4.1 (channel path block)
- 01-property-analyzer.md v0.2 §7.4 (manifest example `trigger.channel` field)
- 01-property-analyzer.md v0.2 §9.1 step 1 (channel scan path)
- 01-property-analyzer.md v0.2 §13 OQ #9 (now resolved)

All these references should read `meta-to-property-analyzer.md` (and equivalents for other teams) going forward.

**Status of OQ #9 in plan doc 01:** Closed. When master_plan is patched to v0.6 (see §6 below), OQ #9 should be removed from §13 of the plan doc.

### Sanity-check 3 — §5 sub-agent split (7 sub-agents)

**Resolution: Accept as-is for v1.** The 7-sub-agent decomposition (Orchestrator, Listing-fetcher, Comps-finder, Pricing-analyst, Brief-matcher, Narrative-writer, Manifest-writer) is reasonable and the doc explicitly flags it as non-load-bearing.

**Forward-looking note:** When plan doc 09 (Per-Team Orchestrator Pattern) is drafted, the plan-author should be asked to consider whether a leaner pattern (3–4 sub-agents) would serve this team better. The doc's existing language — "if doc 09 lands on a leaner pattern, this team adopts it" — already reserves the right to re-prune.

### Sanity-check 4 — §11.1 build-prerequisite list

**Resolution: Accept the list as-is.** Plan documents 09, 11, 12, 13, 14, 15, 16 are confirmed as build prerequisites for the Property Analyzer team. Doc 17 stays in §11.2 as a consumption dependency, not a build prerequisite.

No additions, no removals. The list is correct.

### Sanity-check 5 — §12 "Conflicts with master_plan"

**Resolution: §12 is correct as-is.** The transparent documentation of what *was* a candidate conflict (the appendable carve-out), why it isn't anymore (demoted to OQ #1), and what would change if OQ #1 resolved differently is exactly the right pattern. Future plan docs should follow this approach when their §12 is empty: don't just write "None," write "None, and here's why" if recent revisions involved a near-conflict.

---

## 4. Open-question resolutions (the nine OQs in §13 of the plan doc)

### OQ #1 — `vault/30-neighborhoods/` write policy

**Resolution: Stays open. Revisit at plan doc 03 (Macro Researcher).** See §3 sanity-check 1 above.

### OQ #2 — Confidence-level scale

**Resolution: Decided. Stick with `high | medium | low` everywhere.**

The same three-bucket scale used at run-level (master_plan §7) is also used at per-claim level (Postgres rows + vault frontmatter). No finer-grained scale in v1.

**Rationale:** Simplest possible; consistent across all confidence emissions; sufficient for v1 calibration. If the calibration team (Team 8 / doc 17) eventually demonstrates that finer granularity materially improves backtest accuracy, the scale can be expanded then. Until then, simplicity wins.

**Implication for plan doc 01 §13 OQ #2:** Closed. Should be removed from the open-questions table when master_plan is next patched.

**Implication for plan doc 17 (Testing & Calibration Strategy):** OQ #2 is now a *constraint* on doc 17, not a question for it. Calibration metrics must operate against the three-bucket scale. If doc 17 wants to argue for a finer scale, it must do so as an explicit RFC against this decision.

### OQ #3 — Credentialed-fetch / agent-only listings

**Resolution: Decided. Build credentialed-fetch MCP when the wall is hit (build-on-demand).**

When the Property Analyzer encounters a listing source that requires login / paywall / agent-only access:

1. The team transitions the channel TASK to `Status: Blocked`
2. The manifest reports `status: failed` with an open-issue tagged `needs-credentialed-fetch`
3. The meta-team and Slava decide whether to invest in building a credentialed-fetch MCP for that source, or to skip the listing
4. If a credentialed-fetch MCP is built, it lives under `infra/mcp/` per master_plan §11 and is specified in plan doc 11

**Rationale:** Aligned with master_plan §4.2 (build-only-what's-demanded). No speculative MCP infrastructure; the wall must be hit, and Slava decides per-source whether the cost is justified.

**Implication for plan doc 01 §13 OQ #3:** Closed. Should be removed from the open-questions table.

### OQ #4 — Re-analysis policy

**Resolution: Decided. Always create a new versioned record (full history).**

When the meta-team re-issues a TASK against a listing already in `properties`, the Property Analyzer creates a new versioned `properties` row — never overwriting. The vault note pair gets a corresponding new entity-pair record (or an appended dated section, depending on plan doc 12's vault-versioning model).

**Rationale:** Full history preserves calibration value. We can backtest "what did we say about this listing in May" against "what did we say in August" against "what eventually happened." Overwriting destroys that signal. Storage cost is acceptable since `properties` rows are small and the volume is bounded by deal flow.

**Implication for plan doc 12 (Memory & Storage):** This decision is a *constraint* on doc 12's Postgres schema design. The `properties` table must support versioning, either via:

- A `version` column with a composite primary key `(property_id, version)`, OR
- A `properties_history` audit table populated by a trigger on writes to `properties`, OR
- Some other versioning approach equivalent in expressiveness

The specific schema is for doc 12 to decide, but the *capability* is fixed.

**Implication for plan doc 01 §13 OQ #4:** Closed.

### OQ #5 — Comp deduplication policy

**Resolution: Decided. Dedup at find-comps (one logical listing = one comp), but track source-count as a separate signal on each comp record.**

The same property listed on Idealista + Imovirtual + Casa SAPO + OLX counts as **one comp**. But each comp row in Postgres carries an additional field — `source_count` (integer ≥ 1) — recording how many distinct portals listed it.

**Rationale:** Treating duplicates as 4 comps inflates apparent "evidence" without adding statistical signal — there is one underlying property, one observation. Counting it as 1 is statistically correct. But multi-portal presence *is* useful information: it signals seller motivation (paying multiple portal fees), market visibility, and time-on-market. Capturing both gives downstream skills (`compute-pricing`, `estimate-yield`, calibration scoring) the option to use either signal.

**Implication for plan doc 14 (Skills Library):** The `find-comps` skill must implement dedup. Dedup logic (fuzzy-match across address / price / surface / agent reference number) is for doc 14 to specify but the *commitment* to dedup is fixed.

**Implication for plan doc 12 (Memory & Storage):** The `comps` table must include a `source_count` integer column.

**Implication for plan doc 01 §13 OQ #5:** Closed.

### OQ #6 — Yield estimation when local rent comps are thin

**Resolution: Stays deferred to plan docs 14 / 17.** No decision today. This is methodology, properly the calibration team's decision once they have data.

The Property Analyzer currently emits yield with a confidence flag; how that flag is set when rent comps are thin is for `estimate-yield` (doc 14) and the calibration team (doc 17) to specify.

**Implication for plan doc 01 §13 OQ #6:** Stays open, no wording changes.

### OQ #7 — Greek cadastre confidence ceiling

**Resolution: Stays deferred to plan doc 17.** No decision today. Whether GR property analyses auto-downshift run-level confidence (or rely on per-claim confidence) is a calibration team decision.

The decision in OQ #2 (three-bucket scale everywhere) does **not** preempt OQ #7 — auto-downshifting can happen within the three-bucket scale ("GR analyses cap at `medium` until lawyer-verified") without requiring finer granularity.

**Implication for plan doc 01 §13 OQ #7:** Stays open, no wording changes.

### OQ #8 — `shared/artifacts/` retention policy

**Resolution: Stays deferred to plan doc 12.** No decision today. Storage policy is doc 12's concern; v1 simply retains everything until doc 12 specifies otherwise.

**Implication for plan doc 01 §13 OQ #8:** Stays open, no wording changes.

### OQ #9 — Channel filename glyph

**Resolution: Closed. Adopted ASCII convention `meta-to-{team}.md` project-wide.** See §3 sanity-check 2 above.

**Implication for plan doc 01 §13 OQ #9:** Closed. Should be removed from the open-questions table when master_plan is next patched.

---

## 5. Summary table — open-questions status after this gate

| # | Topic | Status after this gate | Next checkpoint |
|---|---|---|---|
| 1 | `vault/30-neighborhoods/` write policy | Open | Plan doc 03 drafting |
| 2 | Confidence scale | **Closed** — high/medium/low everywhere | — |
| 3 | Credentialed-fetch / agent-only | **Closed** — build-on-demand MCP | Plan doc 11 / 13 |
| 4 | Re-analysis policy | **Closed** — versioned, never overwrite | Plan doc 12 |
| 5 | Comp deduplication | **Closed** — dedup + source_count signal | Plan docs 12 / 14 |
| 6 | Yield estimation, thin rent comps | Open | Plan doc 14 / 17 |
| 7 | GR cadastre confidence ceiling | Open | Plan doc 17 |
| 8 | `shared/artifacts/` retention | Open | Plan doc 12 |
| 9 | Channel filename glyph | **Closed** — ASCII `meta-to-X.md` | — |

**Closed: 5 / 9. Open: 4 / 9.** The closed ones reduce the open-question count in plan doc 01 from 9 to 4 once the next master_plan patch propagates.

---

## 6. master_plan patches required (deferred)

The following changes to `development/plans/master_plan.md` are required as a consequence of this gate, but **are deferred to a future dedicated patching task**, not applied as part of task-05.

This decisions file serves as the constitutional supplement until master_plan is bumped to v0.6.

### 6.1 Channel-filename rename — global

Every reference to `meta↔{team}.md` becomes `meta-to-{team}.md`. Every reference to `human↔meta.md` becomes `human-to-meta.md`.

**Touchpoints in master_plan v0.5:**

- §6.2 "The complete cycle (worked example)" — step 2 mentions `shared/channels/meta↔property-analyzer.md`
- §8.1 "Channel types" — long-lived channels listing (10 filenames including the optional human↔meta)
- §8.2 "Long-lived channel format" — example file path and header
- §8.3 "Per-task thread format" — references to threads under `shared/channels/threads/`
- §9.1 "The `shared/` folder" — folder tree showing channel filenames
- §15 "The 'happy path'" — stage 2 references writing TASK blocks to channel files

### 6.2 Reflect closed open-questions

If desirable, master_plan can also reflect the OQ resolutions to keep the constitution in sync with reality. Specifically:

- §7 (Manifest contract) — the run-level `confidence` field discussion can note that per-claim confidences also use the same three-bucket scale (resolution of OQ #2)
- §17 "What is explicitly out of scope (v1)" — could explicitly add "Speculative MCP servers built before a wall is hit" (resolution of OQ #3, though this is already implicit in §4.2)

These are optional polish, not required.

### 6.3 Recommendation for the patching task

When master_plan is next patched (likely after task-09 or task-13 — i.e. once docs 02–04 have accumulated their own decisions):

1. Bundle accumulated decisions from task-05 + subsequent gates into one coherent v0.5 → v0.6 patch
2. The patch task should reference all decision files that contributed
3. Each decision file should be archived (not deleted) as part of the audit trail
4. Once master_plan v0.6 lands, plan doc 01 can be re-issued as v0.3 (or v1.0) with OQ #2, #3, #4, #5, #9 removed and its `Master_plan version reviewed against` field bumped

Until then, this decisions file is the supplement.

---

## 7. Next actions

### 7.1 For the plan-author

- [ ] Update `development/plans/01-property-analyzer.md` document control header (status → Approved, add Approved by + Approved date). Version stays 0.2.
- [ ] Add this decisions file to the plan doc's references list under §14, alongside master_plan.md and the v0.1 review.
- [ ] No other edits to plan doc 01 v0.2 are required for this gate.

### 7.2 For the orchestrator

- [ ] Update `development/tasks/01-property-analyzer/README.md` task board: mark task-05 as `Done`.
- [ ] **Scaffold `development/tasks/02-market-scanner/`** mirroring task-01's 4-task shape:
  - `task-01-research-data-sources.md` (assigned to data-source-researcher agent)
  - `task-02-author-plan-doc.md` (assigned to plan-author agent)
  - `task-03-review-plan-doc.md` (assigned to plan-reviewer agent)
  - `task-04-apply-review-findings.md` (assigned to plan-author agent)
  - `task-05-slava-review-gate.md` (no agent; Slava review)
- [ ] The task-02 folder's plan-author brief must include this decisions file as a required reference, alongside master_plan v0.5 and plan doc 01 v0.2 (the canonical Phase B template).

### 7.3 For Slava — going forward

- [ ] **Approval gate cadence:** Slava reviews every Phase B plan doc (02 through 08). Each gets its own `task-05-slava-review-gate.md` checkpoint mirroring this one. Do not batch-approve. The 14-section template will look the same in every doc; reviewing each one ensures no team-specific drift accumulates.

### 7.4 Deferred constitutional patches

- [ ] Master_plan v0.5 → v0.6 patch task (deferred). Bundles channel-filename rename + closed-OQ reflections + any decisions accumulated from later gates. To be opened after task-09 (review gate on plan doc 02) at the earliest.

---

## 8. Files this task creates

- `development/decisions/slava-decisions-task-05.md` (this file)
- `development/tasks/02-market-scanner/README.md` (scaffold)
- `development/tasks/02-market-scanner/task-01-research-data-sources.md`
- `development/tasks/02-market-scanner/task-02-author-plan-doc.md`
- `development/tasks/02-market-scanner/task-03-review-plan-doc.md`
- `development/tasks/02-market-scanner/task-04-apply-review-findings.md`
- `development/tasks/02-market-scanner/task-05-slava-review-gate.md`

## 9. Files this task modifies

- `development/plans/01-property-analyzer.md` — document control header only (status → Approved)
- `development/tasks/01-property-analyzer/README.md` — task-05 marked Done; this decisions file linked
- `development/tasks/01-property-analyzer/task-05-slava-review-gate.md` — Outcome section filled in (see §10 below for the canonical text to paste in)

## 10. Outcome record (paste into task-05's "Outcome" section)

> **Decision:** APPROVED
>
> **Date:** 2026-05-07
>
> **Notes:**
>
> v0.2 of `development/plans/01-property-analyzer.md` is approved. The 14-section structure is locked in as the canonical Phase B team-plan template. Drafting of plan documents 02–08 may begin.
>
> All 12 findings from the v0.1 review (1 Major, 11 Minor) were applied cleanly in v0.2 — verified before approval.
>
> Five of nine open questions were resolved at this gate: OQ #2 (confidence scale = high/medium/low everywhere), OQ #3 (credentialed-fetch via build-on-demand MCP), OQ #4 (re-analysis = always versioned, never overwrite), OQ #5 (comp dedup at find-comps + source_count signal), OQ #9 (channel filenames switched to ASCII `meta-to-{team}.md` project-wide). Four questions remain open and tied to downstream plan docs: OQ #1 (revisit at doc 03), OQ #6 (doc 14/17), OQ #7 (doc 17), OQ #8 (doc 12).
>
> Master_plan patches required by these decisions are deferred to a future dedicated patching task; in the interim, the decisions file at `development/decisions/slava-decisions-task-05.md` is the constitutional supplement.
>
> Plan doc 01 stays at version 0.2 — these decisions are external annotations, not inline edits. Document control header is updated to `Status: Approved`, `Approved by: Slava`, `Approved date: 2026-05-07`.
>
> Going forward, every Phase B plan doc (02–08) will get its own Slava review gate task. No batch approval.
>
> Next: orchestrator scaffolds `development/tasks/02-market-scanner/` mirroring task-01's 4-task shape. The plan-author brief for that task must reference this decisions file alongside master_plan v0.5 and plan doc 01 v0.2 as the canonical template.

---

## Document control

| Field | Value |
|---|---|
| Document ID | slava-decisions-task-05 |
| Version | 1.0 (final) |
| Author | Slava (founder) — captured by Claude as thinking-partner |
| Status | Final — closes task-05 |
| Date | 2026-05-07 |
| Master_plan version this supplements | 0.5 |
| Decisions made | 5 sanity-checks resolved + 5 OQs closed + 4 OQs deferred |
| References | `development/plans/master_plan.md` v0.5; `development/plans/01-property-analyzer.md` v0.2; `development/research/review-01-property-analyzer.md`; `development/research/data-sources-property-analyzer.md` v0.1; `development/tasks/01-property-analyzer/task-05-slava-review-gate.md` |
| Supersedes | — |
| Superseded when | master_plan v0.6 lands and reflects these decisions inline |