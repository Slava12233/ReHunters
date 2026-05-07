# Slava decisions — task-09 (review gate on 02-market-scanner.md v0.2)

**Decision date:** 2026-05-07
**Decided by:** Slava (founder, approval gate per master_plan §13) — exercising navigator-mode delegation to Claude for MVP architecture sub-decisions; verdict and reasoning recorded here for audit.
**Task closed:** task-05 of doc 02 (`development/tasks/02-market-scanner/task-05-slava-review-gate.md`)
**Reviewed document:** `development/plans/02-market-scanner.md` v0.2
**Reviewed against:** master_plan v0.5 + `Desicion-task-5.md` (constitutional supplement)
**Companion review:** `development/research/review-02-market-scanner.md` (3 Minor findings, all addressed in v0.2; G1–G6 all PASS)

This file is the **second constitutional supplement** to master_plan v0.5, sequenced after `Desicion-task-5.md`. It supersedes any earlier draft text in `02-market-scanner.md` v0.2 where the two conflict (which they do not, in this revision).

The development team should treat this file as a **required reference** alongside master_plan and `Desicion-task-5.md` when authoring or reviewing any subsequent plan document, until master_plan is patched to v0.6.

---

## 1. Verdict

**APPROVED — v0.2 is good. Drafting of plan doc 03 (Macro Researcher) may begin.**

`development/plans/02-market-scanner.md` v0.2 is approved as-written. The doc honored every constraint from `Desicion-task-5.md` (G1–G6 all PASS in the review) and applied all 3 Minor findings from the v0.1 review cleanly. No further revisions are required to clear this gate.

### What changes in the document control header

The plan-author should apply only this change to `development/plans/02-market-scanner.md`:

| Field | New value |
|---|---|
| Status | `Approved` |
| Approved by | Slava (via Claude navigator-mode delegation) |
| Approved date | 2026-05-07 |

**Version stays at 0.2.** Following the pattern from `Desicion-task-5.md` §1, OQ resolutions and refinements made at this gate are external annotations recorded in this file rather than inline edits to the plan doc.

---

## 2. Cross-check: v0.2 changelog vs v0.1 review findings

For audit clarity, the v0.2 changelog was verified against the v0.1 review's 3 findings before approving:

| # | Severity | Resolution status |
|---|---|---|
| F-01 | Minor | §2 wording softened: "continuously refreshed" → "periodically refreshed (on each manual activation)"; "always-on scanning layer" → "systematically activated scanning layer" |
| F-02 | Minor | §10 open-issue strings softened: removed "proxy MCP" naming and "Playwright / Puppeteer" tooling references; replaced with "anti-bot bypass capability (shape TBD in doc 11 / 13)" pattern |
| F-03 | Minor | §10 scan-timeout row's "per master_plan §16" reference qualified with "(system success criteria)" |

**Skipped findings: none.**

**G-section compliance (Desicion-task-5.md constraints): G1–G6 all PASS** — confirmed by the plan-reviewer and re-confirmed by the plan-author after edits.

---

## 3. Sanity-check item resolutions

The task-05 file flagged 8 sanity-check items. Resolutions in navigator mode:

### Sanity-check 1 — `vault/15-market-scans/` folder

**Resolution: APPROVED as-drafted. The folder is ratified.**

Team 2 (Market Scanner) writes `vault/15-market-scans/{country}-{scan_id}.md` as the Philosophy 3 narrative pair to the `scan_runs` Postgres entity. The folder is numbered between `vault/10-properties/` (Team 1) and `vault/20-markets/` (Team 3) — clean ordering that signals "scan-tier observations, narrower than market-level, broader than per-property."

**Rationale (navigator mode):**
- Philosophy 3 (master_plan §10) requires every Postgres entity to have a paired vault note. `scan_runs` is a legitimate entity; it needs a folder.
- Reusing `vault/80-deal-pipeline/` (the meta-team's folder per master_plan §10.2) would conflate scan-run narratives with deal-stage narratives — different abstraction level, different writers.
- Using only `vault/99-runs/` (the per-team run-log folder) breaks Philosophy 3 — `vault/99-runs/` is for *operational* run logs, not entity-paired narrative; the `scan_runs` entity would have no pair.
- The numerical slot 15 fits the existing convention (10 = property entity / 20 = market / 30 = neighborhood / 40 = forecast / 50 = regulation / 70 = buyer brief / 80 = deal pipeline / 99 = run logs).

**Implications:**
- Master_plan v0.5 §10.2 writer policy is **refined** — `vault/15-market-scans/` is added with Team 2 (Market Scanner) as the sole writer. Other teams are read-only on this folder.
- This refinement gets folded into the next master_plan patch (see §6 below).
- Doc 02 §13 MS-2 (folder name ratification) is **closed** — no longer an open question.
- Doc 02 §12 conflict #1 (new vault folder pending Slava ratification) is **resolved** as a ratified extension.

**Sets a precedent for docs 03–08:** if Team N's primary entity does not map to an existing master_plan §10.2 folder, Team N may propose a new `vault/NN-{slug}/` folder. The proposal must be flagged in §12 and §13, follow the existing numerical-slot convention, name the entity it pairs with, and be ratified by Slava at the team's review gate.

### Sanity-check 2 — §5 sub-agent split (6 sub-agents)

**Resolution: Accept as-is for v1.** Same disposition as doc 01's sanity-check 3. The 6-sub-agent decomposition is reasonable; the doc explicitly flags it as non-load-bearing pending doc 09's orchestrator pattern.

### Sanity-check 3 — §8 data sources

**Resolution: Accept.** Free-only respected, source-cycle hygiene called out, no paid aggregators slipping in as primary. The DataDome wall on Idealista PT/ES is correctly framed as a future-infrastructure trigger under build-on-demand discipline.

### Sanity-check 4 — §9 manual-activation discipline

**Resolution: Accept after F-01 fix.** The §2 wording softening in v0.2 (F-01) realigns the mission-statement prose with the manual-activation constraint. Workflow correctly routes candidates upstream via the meta-team without cross-team direct calls.

### Sanity-check 5 — §10 failure modes via `Status: Blocked`

**Resolution: Accept after F-02 fix.** Open-issue strings no longer name specific MCP shapes pre-doc-11. Decision gates ("Slava decides") preserved.

### Sanity-check 6 — §11.1 build prerequisites including Team 1

**Resolution: Accept as-drafted — Team 1 stays as a hard build prerequisite for Team 2.**

**Rationale (navigator mode):** The strict-isolation principle (master_plan §4.3) says teams communicate only through the shared layer — that is satisfied by Team 2 surfacing candidates via its manifest, not by direct calls. But "build prerequisite" is a different question: it asks whether Team 2 can be *useful* before Team 1 exists. The answer is no — Team 2's primary output (routed candidates) requires a destination. Without Team 1, manifests pile up with `suggested-next-actions: route to Property Analyzer` that go nowhere. Doc 16 (Build Sequence) inherits Team 1 → Team 2 as a hard ordering constraint.

This is the simplest model and matches v1's "8–15 closed deals" ambition — Team 2 alone produces no closeable deals; Team 1 is needed for the analysis depth that justifies a fee.

If a future revision wants to relax this (e.g. a "scan-only mode" where Team 2 just builds a watchlist for Slava to manually triage), that's an RFC against this decision, not a default.

### Sanity-check 7 — §12 conflicts

**Resolution: Both items resolved.**
- Item 1 (new vault folder): now ratified per sanity-check 1 above. §12 should be re-stated in the next master_plan patch as a noted extension, not a pending conflict.
- Item 2 (channel-filename supersession): correctly attributed to `Desicion-task-5.md`; not a new conflict.

After this gate, doc 02's §12 effectively reads: "None remaining." The original §12 text is preserved in v0.2 for transparency; an editor's note that both items are now resolved should be added when master_plan is patched.

### Sanity-check 8 — §13 open questions, with MS-2 and MS-5 candidates for closing now

**Resolution:**
- **MS-1 (scan cadence):** Stays open. Defer to doc 09 / team CLAUDE.md.
- **MS-2 (vault folder name):** **Closed** — see sanity-check 1 above. Folder name `vault/15-market-scans/` is ratified.
- **MS-3 (dedup fuzzy-match threshold):** Stays open. Defer to doc 14 / 17 — calibration concern.
- **MS-4 (coverage-gap declaration format):** Stays open. Defer to doc 15.
- **MS-5 (watchlist filter location):** **Stays open. Defer to doc 12.** Recommended option taken — let doc 12 (Memory & Storage) decide whether watchlist config is runtime-derived from the buyer brief or persistent in a `watchlists` Postgres table. This is a schema concern at heart, properly doc 12's call.
- **MS-6 (first-scan bootstrap mode):** Stays open. Defer to docs 09 / 10.
- **MS-7 (artifact retention for scan-tier pages):** Stays open. Defer to doc 12.

---

## 4. Open-question status after this gate

| # | Topic | Status after this gate | Next checkpoint |
|---|---|---|---|
| MS-1 | Scan cadence granularity | Open | Plan doc 09 / team CLAUDE.md |
| MS-2 | `vault/15-market-scans/` folder name | **Closed** — ratified | — |
| MS-3 | Dedup fuzzy-match threshold | Open | Plan docs 14 / 17 |
| MS-4 | Coverage-gap declaration format | Open | Plan doc 15 |
| MS-5 | Watchlist filter location | Open | Plan doc 12 |
| MS-6 | First-scan bootstrap mode | Open | Plan docs 09 / 10 |
| MS-7 | Scan-tier artifact retention | Open | Plan doc 12 |

**Closed at this gate: 1 / 7. Open: 6 / 7.**

Combined with `Desicion-task-5.md`'s closures, the cumulative count of open questions across plan docs 01 + 02 is now: 4 (from doc 01) + 6 (from doc 02) = **10 open questions** carrying forward into docs 03–08, with most pinned to specific downstream docs.

---

## 5. Constraints binding on docs 03–08 from this gate

These extend the constraints from `Desicion-task-5.md` and are binding on every subsequent Phase B doc:

1. **`vault/15-market-scans/` is ratified.** Team 2 owns it; other teams are read-only. (Master_plan §10.2 refinement; folded into v0.6 patch.)
2. **The "new-vault-folder proposal" pattern is established.** Future teams whose primary entity does not map to an existing master_plan §10.2 folder may propose a new `vault/NN-{slug}/` folder using the numerical-slot convention. Proposals must be flagged in §12 and §13, follow numerical-slot ordering, name the entity they pair with, and be ratified at the team's review gate.
3. **Build-order policy:** When Team A produces outputs whose primary destination is Team B, Team B is a hard build prerequisite for Team A — even though strict isolation is satisfied via the shared layer. This is the rule for all upstream-downstream team pairs (e.g. Team 2 → Team 1; later: Team 3, 4, 5, 6, 7 → Team 1 / meta).
4. **Navigator-mode delegation:** Slava has delegated MVP architecture sub-decisions to Claude for v1. Each gate produces a `Desicion-task-N.md` that captures the navigator-mode choices with reasoning. Verdict (APPROVED / REVISE / REJECT) and §3 constitutional constraints remain Slava-only.

---

## 6. master_plan patches required (deferred — accumulating)

Cumulative list of patches needed for master_plan v0.5 → v0.6, now extended by this gate:

### From `Desicion-task-5.md` (still pending):
- 6.1 Channel-filename rename — `meta-to-{team}.md` everywhere
- 6.2 Optionally reflect closed OQs from doc 01 (#2, #3, #4, #5, #9)

### Added by this gate (`Desicion-task-9.md`):
- 6.3 **§10.2 writer-policy extension:** add `vault/15-market-scans/` with Team 2 (Market Scanner) as sole writer.
- 6.4 **§10.2 commentary:** add a one-paragraph note on the new-vault-folder proposal pattern (numerical-slot convention, entity-pair requirement, gate ratification).
- 6.5 **§13 build-order principle:** optionally codify the "downstream-team is build prerequisite for upstream-team" rule as a working-method note (or leave it as an emergent rule per gate decisions).
- 6.6 **§4 working method:** optionally codify navigator-mode delegation as a v1-MVP working pattern (or keep it as a Slava-Claude operational convention not in the constitution).

### 6.7 Recommendation for the patching task

Unchanged from `Desicion-task-5.md` §6.3: bundle accumulated decisions from task-5, task-9, and subsequent gates into one coherent v0.5 → v0.6 patch. Trigger the patch task after task-13 (gate on doc 03) at the earliest, or whenever the accumulated decisions would meaningfully change a Phase B doc author's reading.

---

## 7. Next actions

### 7.1 For the plan-author

- [ ] Update `development/plans/02-market-scanner.md` document control header (status → Approved, add Approved by + Approved date). Version stays 0.2.
- [ ] Add this decisions file to the plan doc's references list under §14, alongside master_plan v0.5, `Desicion-task-5.md`, and the v0.1 review.
- [ ] No other edits to plan doc 02 v0.2 are required.

### 7.2 For the orchestrator (Claude in this session)

- [x] Update `development/tasks/02-market-scanner/README.md`: mark task-05 as `Done (APPROVED 2026-05-07)`.
- [x] Update `development/tasks/02-market-scanner/task-05-slava-review-gate.md` Outcome section.
- [x] Apply the plan-doc header changes from §7.1 above.
- [x] Scaffold `development/tasks/03-macro-researcher/` mirroring doc-02's 5-task shape:
  - `README.md` (task board referencing master_plan v0.5, `Desicion-task-5.md`, `Desicion-task-9.md`, plan doc 01 v0.2 + plan doc 02 v0.2 as templates)
  - `run-tasks.md`
  - `task-01-research-data-sources.md` (data-source-researcher)
  - `task-02-author-plan-doc.md` (plan-author)
  - `task-03-review-plan-doc.md` (plan-reviewer)
  - `task-04-apply-review-findings.md` (plan-author)
  - `task-05-slava-review-gate.md` (next gate; references future `Desicion-task-13.md`)
- [ ] The doc-03 plan-author brief must include this decisions file as a required reference. The plan-author for doc 03 should know that:
  - Team 3 (Macro Researcher) writes `vault/20-markets/` and `vault/30-neighborhoods/` (master_plan §10.2 — already established writers; confirms doc 01 OQ #1's read-only constraint on Team 1)
  - Team 3 is one of the **operational dependencies** for Team 1 (Property Analyzer reads `vault/20-markets/` for macro context) — but that does not make Team 3 a *build* prerequisite for Team 1.
  - Team 3's primary entity is the "market" or "neighborhood" — already mapped to existing vault folders, so no new-vault-folder proposal expected.

### 7.3 For Slava — going forward

- Verdict cadence is preserved: every Phase B doc gets a gate. But navigator mode (per `slava-prefers-navigator-mode` memory) means Claude takes recommended paths on architecture sub-decisions and writes a `Desicion-task-N.md` for each gate. Slava's involvement is limited to: (a) responding to verdict-level prompts, (b) approving §3 constitutional constraint changes, (c) optionally reviewing accumulated decisions before a master_plan v0.6 patch task.

### 7.4 Deferred constitutional patches

- See §6 above. Patch task is deferred; this decisions file plus `Desicion-task-5.md` are the live constitutional supplements until v0.6 lands.

---

## 8. Files this task creates

- `development/FounderDesicions/Desicion-task-9.md` (this file)
- `development/tasks/03-macro-researcher/README.md` (scaffold)
- `development/tasks/03-macro-researcher/run-tasks.md`
- `development/tasks/03-macro-researcher/task-01-research-data-sources.md`
- `development/tasks/03-macro-researcher/task-02-author-plan-doc.md`
- `development/tasks/03-macro-researcher/task-03-review-plan-doc.md`
- `development/tasks/03-macro-researcher/task-04-apply-review-findings.md`
- `development/tasks/03-macro-researcher/task-05-slava-review-gate.md`

## 9. Files this task modifies

- `development/plans/02-market-scanner.md` — document control header only (status → Approved)
- `development/tasks/02-market-scanner/README.md` — task-05 marked Done; this decisions file linked
- `development/tasks/02-market-scanner/task-05-slava-review-gate.md` — Outcome section filled in (canonical text in §10 below)

---

## 10. Outcome record (paste into task-05's "Outcome" section)

> **Decision:** APPROVED
>
> **Date:** 2026-05-07
>
> **Decision file:** `development/FounderDesicions/Desicion-task-9.md`
>
> **Notes:**
>
> v0.2 of `development/plans/02-market-scanner.md` is approved. Drafting of plan doc 03 (Macro Researcher) may begin.
>
> All 3 Minor findings from the v0.1 review (F-01, F-02, F-03) were applied cleanly in v0.2. G1–G6 (decisions-file compliance from `Desicion-task-5.md`) all PASS.
>
> One open question closed at this gate: MS-2 (`vault/15-market-scans/` folder name — ratified). Six open questions remain open and tied to downstream plan docs: MS-1 (doc 09), MS-3 (docs 14/17), MS-4 (doc 15), MS-5 (doc 12), MS-6 (docs 09/10), MS-7 (doc 12).
>
> Two §12 items resolved: the new vault folder is ratified (now an extension, not a conflict); the channel-filename supersession was already attributed correctly to `Desicion-task-5.md`.
>
> Build-order policy established: Team 1 stays a hard build prerequisite for Team 2 (downstream-team is build prerequisite for upstream-team principle). Doc 16 inherits this.
>
> This gate exercised the navigator-mode delegation Slava set during the gate (see `slava-prefers-navigator-mode` memory). Architecture sub-decisions taken on recommended paths; reasoning captured in `Desicion-task-9.md`.
>
> Plan doc 02 stays at version 0.2. Document control header updated to `Status: Approved`, `Approved by: Slava (via Claude navigator-mode delegation)`, `Approved date: 2026-05-07`.
>
> Next: `development/tasks/03-macro-researcher/` is scaffolded mirroring task-02's 5-task shape. The plan-author brief for doc 03 references master_plan v0.5, `Desicion-task-5.md`, `Desicion-task-9.md`, plan doc 01 v0.2, and plan doc 02 v0.2 as the canonical templates and binding constraints.

---

## Document control

| Field | Value |
|---|---|
| Document ID | slava-decisions-task-09 |
| Version | 1.0 (final) |
| Author | Claude (in navigator mode for Slava) |
| Status | Final — closes task-05 of doc 02 |
| Date | 2026-05-07 |
| Master_plan version this supplements | 0.5 |
| Sequenced after | `Desicion-task-5.md` (2026-05-07) |
| Decisions made | 8 sanity-checks resolved + 1 OQ closed + 1 vault folder ratified + 1 build-order principle established |
| References | `development/plans/master_plan.md` v0.5; `development/FounderDesicions/Desicion-task-5.md`; `development/plans/02-market-scanner.md` v0.2; `development/research/review-02-market-scanner.md`; `development/research/data-sources-market-scanner.md`; `development/tasks/02-market-scanner/task-05-slava-review-gate.md` |
| Supersedes | — |
| Superseded when | master_plan v0.6 lands and reflects these decisions inline |
