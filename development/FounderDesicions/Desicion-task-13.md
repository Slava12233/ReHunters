# Slava decisions — task-13 (review gate on 03-macro-researcher.md v0.2)

**Decision date:** 2026-05-07
**Decided by:** Slava (founder, approval gate per master_plan §13) — exercising navigator-mode delegation to Claude for MVP architecture sub-decisions; verdict and reasoning recorded here for audit.
**Task closed:** task-05 of doc 03 (`development/tasks/03-macro-researcher/task-05-slava-review-gate.md`)
**Reviewed document:** `development/plans/03-macro-researcher.md` v0.2
**Reviewed against:** master_plan v0.5 + `Desicion-task-5.md` + `Desicion-task-9.md` (constitutional supplements)
**Companion review:** `development/research/review-03-macro-researcher.md` (3 Minor findings, all addressed in v0.2; G1–G6, H1–H4, I1 all PASS)

This file is the **third constitutional supplement** to master_plan v0.5, sequenced after `Desicion-task-5.md` and `Desicion-task-9.md`. **It also closes doc 01 OQ #1** (`vault/30-neighborhoods/` write policy), ratifying doc 03 §11.3's hold-the-line read-only recommendation.

---

## 1. Verdict

**APPROVED — v0.2 is good. Drafting of plan doc 04 (Forward-Looking Intelligence) may begin.**

`development/plans/03-macro-researcher.md` v0.2 is approved as-written. The doc honored every constraint from `Desicion-task-5.md` and `Desicion-task-9.md` (G1–G6, H1–H4, I1 all PASS in the review) and applied all 3 Minor findings cleanly. No further revisions required.

### What changes in the document control header

| Field | New value |
|---|---|
| Status | `Approved` |
| Approved by | Slava (via Claude navigator-mode delegation) |
| Approved date | 2026-05-07 |

**Version stays at 0.2.** Following the established pattern.

---

## 2. Cross-check: v0.2 changelog vs v0.1 review findings

All 3 Minor findings addressed; none skipped:

| # | Severity | Resolution |
|---|---|---|
| F-01 | Minor | §7.1 `markets` and `neighborhoods` table descriptions softened to "(structured fields TBD in doc 12; logically: …)" pattern; specific column-level enumerations removed. Mirrors doc-01 F-05 pattern. |
| F-02 | Minor | §7.1 versioning invariant paragraph: removed hardcoded `release_type` field name; replaced with conceptual description, deferring field naming to doc 12 (cross-references §13 MR-5). |
| F-03 | Minor | §12 acknowledges `vault/60-research-notes/` as a fourth vault write surface (already described in §7.2 / §9.1); confirmed within scope per master_plan §10.2's "any team can write here" policy; no conflict. |

**Skipped: none.**

**G/H/I-section compliance: G1–G6, H1–H4, I1 all PASS** — confirmed by the plan-reviewer and re-verified by the plan-author after edits.

---

## 3. Sanity-check item resolutions

The task-05 file flagged 9 sanity-check items. Resolutions in navigator mode:

### Sanity-check 1 — §7.2 co-write coordination model with Team 4 on `vault/30-neighborhoods/`

**Resolution: Accepted as-drafted.** The §7.2 model — named sections (`## Macro Researcher thesis (Team 3)` and `## Forward-Looking thesis (Team 4)`), `Last updated by:` stamps, symmetric write protocol, no-delete rule — is operationally concrete and avoids a synchronous build dependency between Teams 3 and 4. It correctly defers Team 4's section content to doc 04.

**Implication:** When doc 04 (Forward-Looking) is drafted, the plan-author for that doc must read doc 03 §7.2 and confirm the model is acceptable from Team 4's perspective. If Team 4 wants to refine the section structure, that's a doc-04 task and may produce an addendum at the doc-04 gate. No changes needed to doc 03 in that case — both teams write to the same note, but their sections are independently structured.

### Sanity-check 2 — §11.1 build prerequisites correctly omits Teams 1 and 2

**Resolution: Accepted as-drafted.** The asymmetric application of the downstream-team-as-prerequisite principle (from `Desicion-task-9.md` §5) is correct. Team 3 has standalone research value before Teams 1 and 2 exist — its outputs are readable directly by humans and the meta-orchestrator. This is genuinely different from Team 2's situation (Team 2's outputs are routed candidates that *require* Team 1 to be useful).

**Build-order implication for doc 16:** Team 3 can be built early, in parallel with or before Team 1. The §11.1 prereq list (docs 09, 11, 12, 13, 14, 15, 16) is the minimal set.

### Sanity-check 3 — Doc 01 OQ #1 recommendation (the centerpiece decision at this gate)

**Resolution: RATIFIED.** Slava (via navigator-mode delegation) ratifies the §11.3 recommendation:

> **Property Analyzer (Team 1) is strictly read-only on `vault/30-neighborhoods/`. No append-only carve-out.**

Full reasoning is documented in plan doc 03 §11.3. The three core arguments:

1. **Drift risk:** Adding a third writer to an already two-team co-write protocol increases coordination surface area more than linearly. Team 1's per-listing addenda would have a different information type and write trigger from Teams 3 and 4's macro/forward-looking theses; the risk of unflagged contradiction is real.
2. **Acceptable v1 latency:** For 8–15 deals per year with manual activation, the manifest open-issues → meta-team → Team 3/4 TASK routing path adds at most one extra session. The productivity cost of drift recovery exceeds this latency cost.
3. **Existing mechanism:** The manifest's `suggested-next-actions` field is precisely designed for Team 1 to surface neighborhood signals for the meta-orchestrator to route to Team 3 (or Team 4). The architecturally-correct path already exists.

**This closes doc 01 OQ #1 permanently.** Slava can revisit only via an explicit RFC against this ratification.

**Implications for downstream docs:**

- **Plan doc 01 (Property Analyzer):** §13 OQ #1 is now closed. When master_plan is patched to v0.6, the OQ should be removed from §13 and a one-line note added stating it was ratified read-only at this gate.
- **Plan doc 12 (Memory & Storage):** When doc 12 writes the `vault/30-neighborhoods/_README.md`, it must codify exactly **two authorized writers**: Team 3 (Macro Researcher) and Team 4 (Forward-Looking Intelligence). Team 1 is read-only. Other teams are read-only.
- **Plan doc 04 (Forward-Looking Intelligence):** The two-team co-write model is locked in. Doc 04 inherits the §7.2 coordination protocol from doc 03.
- **Plan doc 17 (Calibration):** When Team 1's per-property analyses surface neighborhood signals via manifests, doc 17's calibration should track how often those signals successfully propagate via meta-team routing to Team 3/4 updates. If propagation lag is consistently too long, that's evidence to revisit this decision in v2.

### Sanity-check 4 — §5 sub-agent split

**Resolution: Accepted.** 7 sub-agents (Orchestrator, Country-Data-Fetcher, Index-Aggregator, Cross-Country-Comparator, Narrative-Writer, Manifest-Writer, plus implicit dedup-indicators sub-agent in the skill column) is reasonable and the doc explicitly flags it as non-load-bearing pending doc 09's orchestrator pattern. Same disposition as docs 01 and 02.

### Sanity-check 5 — §8 data sources

**Resolution: Accepted.** Authoritative free macro sources lead (Bank of Greece, INE, CYSTAT, ECB SDW, BIS, Eurostat). Paid sources (Confidencial Imobiliário full data, Idealista Data) correctly isolated under §8.4 with the explicit-Slava-approval gate. The cited research file (`data-sources-macro-researcher.md`, 67 sources) is appropriately referenced without duplicating its content.

### Sanity-check 6 — §9 workflow

**Resolution: Accepted.** Manual activation correctly preserved (§9.1 step 1). Routes findings via manifest `suggested-next-actions`, no cross-team direct calls. Philosophy 3 pairing (Postgres row + vault note in same step) explicitly enforced in §9.1 steps 6–7.

### Sanity-check 7 — §10 failure modes

**Resolution: Accepted.** Stale macro data, release-lag, language-localization, and cross-team contradiction failures all handled via `Status: Blocked` + manifest open-issues (or `Status: Done` with `partial`), not speculative infrastructure. The `vault/30-neighborhoods/` contradiction failure mode is unique to this team and correctly resolved.

### Sanity-check 8 — §12 conflicts

**Resolution: Accepted after F-03 fix.** §12 now acknowledges all four vault writes (`vault/20-markets/`, `vault/30-neighborhoods/`, `vault/60-research-notes/`, `vault/99-runs/`) with explicit master_plan §10.2 attribution. Empty-of-actual-conflict; "None, and here's why" pattern correctly applied.

### Sanity-check 9 — §13 open questions

**Resolution:** All 7 OQs (MR-1 through MR-7) stay open — none closeable at this gate without doc 04 / 12 / 14 / 15 / 17 input.

- **MR-1** (neighborhood-level thesis with thin free data): Stays open. Defer to docs 12 / 15.
- **MR-2** (data-freshness as orthogonal dimension RFC): Stays open. Defer to doc 17 as RFC framing.
- **MR-3** (GR macro confidence ceiling): Stays open. Defer to doc 17 + team CLAUDE.md.
- **MR-4** (`vault/30-neighborhoods/` combined-thesis section requirements): Stays open. Defer to docs 04 / 12. Doc 04's plan-author will likely close this.
- **MR-5** (series versioning — "new release" vs "minor correction"): Stays open. Defer to doc 12.
- **MR-6** (macro indicator refresh cadence): Stays open. Defer to doc 09 + team CLAUDE.md.
- **MR-7** (`shared/artifacts/` retention for macro data): Stays open. Defer to doc 12.

---

## 4. Open-question status after this gate

| # | Topic | Status | Next checkpoint |
|---|---|---|---|
| MR-1 | Neighborhood-level thesis with thin data | Open | Plan docs 12 / 15 |
| MR-2 | Data-freshness orthogonal dimension RFC | Open | Plan doc 17 |
| MR-3 | GR macro confidence ceiling | Open | Plan doc 17 + team CLAUDE.md |
| MR-4 | `vault/30-neighborhoods/` combined-thesis section requirements | Open | Plan docs 04 / 12 |
| MR-5 | Series versioning definitions | Open | Plan doc 12 |
| MR-6 | Macro indicator refresh cadence | Open | Plan doc 09 + team CLAUDE.md |
| MR-7 | Macro `shared/artifacts/` retention | Open | Plan doc 12 |

**Plus closure of inherited question:**
| Doc 01 OQ # | Topic | Status after this gate |
|---|---|---|
| **#1** | `vault/30-neighborhoods/` write policy for Team 1 | **Closed — ratified read-only** (per §3 sanity-check 3) |

**Closed at this gate: 1 (inherited from doc 01) + 0 (from doc 03) = 1.**

Cumulative open-question count across plan docs 01 + 02 + 03:
- Doc 01: 4 open (was 9; 5 closed at task-5 + 1 closed here = 6 closed; 3 still open)
- Doc 02: 6 open (was 7; 1 closed at task-9)
- Doc 03: 7 open

**Cumulative: 16 open questions carrying forward, all pinned to specific downstream docs.** The closure rate — roughly half the questions raised at each gate get closed by gates of the next doc — suggests the planning system is converging.

Updated doc 01 open-question status (for cross-reference):
- OQ #1 **Closed** (this gate)
- OQ #2 Closed (task-5)
- OQ #3 Closed (task-5)
- OQ #4 Closed (task-5)
- OQ #5 Closed (task-5)
- OQ #6 Open (yield estimation, doc 14 / 17)
- OQ #7 Open (GR cadastre confidence ceiling, doc 17)
- OQ #8 Open (`shared/artifacts/` retention, doc 12)
- OQ #9 Closed (task-5)

---

## 5. Constraints binding on docs 04–08 from this gate

Cumulative — extends every constraint from prior gates:

**From `Desicion-task-5.md`:**
1. Channel filenames ASCII (`meta-to-{team}.md`).
2. Confidence scale `high | medium | low` everywhere.
3. Versioned re-records.
4. Comp/dedup at find layer + `source_count` signal.
5. Credentialed-fetch / anti-bot bypass: build-on-demand only.

**From `Desicion-task-9.md`:**
6. `vault/15-market-scans/` is Team 2's territory; read-only for everyone else.
7. New-vault-folder proposal pattern.
8. Downstream-team build-order principle.

**From this gate (`Desicion-task-13.md`):**
9. **Doc 01 OQ #1 closed permanently:** Team 1 is strictly read-only on `vault/30-neighborhoods/`. The `_README.md` written under doc 12 must codify exactly two authorized writers (Team 3 + Team 4); Team 1 read-only; other teams read-only.
10. **Two-team co-write model for `vault/30-neighborhoods/` is locked in:** doc 04 inherits the §7.2 coordination protocol from doc 03 (named sections per team, `Last updated by:` stamps, no-delete rule, symmetric write protocol). Doc 04 may refine its own section structure but must respect Team 3's section.
11. **Asymmetric build-order:** Teams that produce *standalone-useful* outputs (research / vault notes / data products) do not require their downstream consumers to be built first. Teams that produce *routing-only* outputs (where the output's primary value requires a destination team to be operational) do require their downstream as a hard prereq. Doc 16 inherits this distinction.
12. **Navigator-mode delegation continues** for MVP architecture sub-decisions; only verdicts and §3 constitutional changes go to Slava synchronously.

---

## 6. master_plan patches required (cumulative)

Patches accumulating for the future master_plan v0.5 → v0.6 patch task:

### From `Desicion-task-5.md`:
- 6.1 Channel-filename rename (global)
- 6.2 Optional reflection of closed OQs from doc 01

### From `Desicion-task-9.md`:
- 6.3 §10.2 writer-policy extension: `vault/15-market-scans/` with Team 2 as sole writer
- 6.4 §10.2 commentary on the new-vault-folder proposal pattern
- 6.5 Optional codification of the build-order principle in §4 working method
- 6.6 Optional codification of navigator-mode in §4

### From this gate:
- **6.7 §10.2 writer-policy update for `vault/30-neighborhoods/`:** explicitly codify "Team 3 (Macro Researcher) + Team 4 (Forward-Looking) — two-team co-write with named sections, `Last updated by:` stamp, no-delete rule. Team 1 (Property Analyzer) is strictly read-only. Other teams read-only."
- **6.8 Doc 01 §13 OQ #1 removal:** when master_plan v0.6 lands, plan doc 01 should be re-issued with OQ #1 removed from §13 (or marked Closed with cross-reference to `Desicion-task-13.md` §3 sanity-check 3).
- **6.9 §10.2 (or new section) build-order asymmetry rule:** standalone-useful vs routing-only output distinction.

### 6.10 Recommendation for the patching task

Same as before: bundle accumulated decisions into one coherent v0.5 → v0.6 patch. With three decisions files now accumulated, the patch threshold may be reached; recommended trigger is after task-17 (gate on doc 04) at the earliest, or earlier if the constitution gets too far out of sync with the supplements.

---

## 7. Next actions

### 7.1 For the plan-author (already executed)

- [x] Update `development/plans/03-macro-researcher.md` document control header (status → Approved, add Approved by + Approved date). Version stays 0.2.
- [x] Add this decisions file to the plan doc's references list under §14.
- [x] No other edits to plan doc 03 v0.2 are required.

### 7.2 For the orchestrator (Claude in this session — already executed below)

- [x] Update `development/tasks/03-macro-researcher/README.md`: mark task-05 as `Done (APPROVED 2026-05-07)`.
- [x] Update `development/tasks/03-macro-researcher/task-05-slava-review-gate.md` Outcome section.
- [x] Apply the plan-doc header changes from §7.1.
- [x] Scaffold `development/tasks/04-forward-looking/` mirroring doc-03's 5-task shape.
- [ ] The doc-04 plan-author brief must include this decisions file as a required reference. The plan-author for doc 04 should know that:
  - Team 4 (Forward-Looking) co-writes `vault/30-neighborhoods/` with Team 3, using the locked-in coordination protocol from doc 03 §7.2.
  - Team 4's primary entity is the "forecast" or "regulatory horizon event" → maps to existing master_plan §10.2 folders (`vault/40-forecasts/`, `vault/50-regulations/`). No new vault folder expected.
  - Team 4 is consumed by Team 1 (per doc 01 §4.3) but produces standalone research value, so Team 1 should NOT be a hard build prereq for Team 4 (apply the asymmetric rule from constraint #11 above).
  - MR-4 (combined-thesis section requirements for `vault/30-neighborhoods/`) is doc 04's first natural OQ to close.

### 7.3 For Slava — going forward

- Cadence preserved: every Phase B doc gets a gate. Navigator mode continues.

### 7.4 Deferred constitutional patches

- See §6 above. Accumulating; patch task to be triggered when threshold is reached.

---

## 8. Files this task creates

- `development/FounderDesicions/Desicion-task-13.md` (this file)
- `development/tasks/04-forward-looking/README.md` (scaffold)
- `development/tasks/04-forward-looking/run-tasks.md`
- `development/tasks/04-forward-looking/task-01-research-data-sources.md`
- `development/tasks/04-forward-looking/task-02-author-plan-doc.md`
- `development/tasks/04-forward-looking/task-03-review-plan-doc.md`
- `development/tasks/04-forward-looking/task-04-apply-review-findings.md`
- `development/tasks/04-forward-looking/task-05-slava-review-gate.md`

## 9. Files this task modifies

- `development/plans/03-macro-researcher.md` — document control header only (status → Approved)
- `development/tasks/03-macro-researcher/README.md` — task-05 marked Done; this decisions file linked
- `development/tasks/03-macro-researcher/task-05-slava-review-gate.md` — Outcome section filled in (canonical text in §10 below)

---

## 10. Outcome record (paste into task-05's "Outcome" section)

> **Decision:** APPROVED
>
> **Date:** 2026-05-07
>
> **Decision file:** `development/FounderDesicions/Desicion-task-13.md`
>
> **Notes:**
>
> v0.2 of `development/plans/03-macro-researcher.md` is approved. Drafting of plan doc 04 (Forward-Looking Intelligence) may begin.
>
> All 3 Minor findings from the v0.1 review (F-01, F-02, F-03) were applied cleanly in v0.2. G1–G6 (Desicion-task-5 compliance), H1–H4 (Desicion-task-9 compliance), and I1 (doc 01 OQ #1 recommendation present and sound) all PASS.
>
> **Centerpiece decision: doc 01 OQ #1 RATIFIED CLOSED.** Property Analyzer (Team 1) is strictly read-only on `vault/30-neighborhoods/`. No append-only carve-out. The §11.3 recommendation in plan doc 03 is ratified per its three-part reasoning (drift risk, acceptable v1 latency, existing manifest mechanism). Doc 12 must codify two authorized writers (Team 3 + Team 4) in `vault/30-neighborhoods/_README.md`.
>
> Two-team co-write model from doc 03 §7.2 is locked in. Doc 04 inherits the coordination protocol.
>
> Asymmetric build-order rule established: Teams producing standalone-useful outputs do not require downstream consumers as hard prereqs; Teams producing routing-only outputs do.
>
> All 7 doc-03 open questions (MR-1 through MR-7) stay open and pinned to downstream plan docs.
>
> Plan doc 03 stays at version 0.2. Document control header updated.
>
> Next: `development/tasks/04-forward-looking/` is scaffolded mirroring task-03's 5-task shape. The plan-author brief for doc 04 references master_plan v0.5 + all three decisions files + plan docs 01/02/03 v0.2 as templates and binding constraints.

---

## Document control

| Field | Value |
|---|---|
| Document ID | slava-decisions-task-13 |
| Version | 1.0 (final) |
| Author | Claude (in navigator mode for Slava) |
| Status | Final — closes task-05 of doc 03 |
| Date | 2026-05-07 |
| Master_plan version this supplements | 0.5 |
| Sequenced after | `Desicion-task-5.md` and `Desicion-task-9.md` (both 2026-05-07) |
| Closes | Doc 01 OQ #1 (`vault/30-neighborhoods/` write policy — ratified read-only for Team 1) |
| Decisions made | 9 sanity-checks resolved + 1 inherited OQ closed + co-write protocol locked + asymmetric build-order rule established |
| References | `development/plans/master_plan.md` v0.5; `development/FounderDesicions/Desicion-task-5.md`; `development/FounderDesicions/Desicion-task-9.md`; `development/plans/03-macro-researcher.md` v0.2; `development/research/review-03-macro-researcher.md`; `development/research/data-sources-macro-researcher.md`; `development/tasks/03-macro-researcher/task-05-slava-review-gate.md` |
| Supersedes | — |
| Superseded when | master_plan v0.6 lands and reflects these decisions inline |
