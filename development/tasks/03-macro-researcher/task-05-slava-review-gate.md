# Task 05 — Slava review gate on `03-macro-researcher.md` v0.2

**Agent:** `human:slava` (with navigator-mode delegation to Claude per `slava-prefers-navigator-mode` memory)
**Status:** Pending
**Depends on:** task-04
**Blocks:** drafting plan docs 04–08

---

## Context

`development/plans/03-macro-researcher.md` v0.2 is awaiting the gate. Per the cadence Slava set at task-09 (and the navigator-mode delegation), Claude takes recommended paths on architecture sub-decisions and captures them in `development/FounderDesicions/Desicion-task-13.md`. Slava is consulted only on verdict-level prompts and §3 constitutional changes.

**Read before deciding:**
- `development/plans/03-macro-researcher.md` v0.2
- `development/research/review-03-macro-researcher.md`
- `development/FounderDesicions/Desicion-task-5.md`
- `development/FounderDesicions/Desicion-task-9.md`
- `development/plans/master_plan.md` §3 / §4 / §17
- `development/plans/01-property-analyzer.md` v0.2 + `development/plans/02-market-scanner.md` v0.2 — for template-fidelity sanity-check

---

## What to deliver

A decision recorded here AND in `development/FounderDesicions/Desicion-task-13.md` if any new constitutional decisions are made.

### Option A — APPROVED

The doc is good. Drafting of plan doc 04 (Forward-Looking) may begin.

**Effect:**
- Update `development/plans/03-macro-researcher.md` document control: `Status: Approved`, `Approved by: Slava (via Claude navigator-mode delegation)`, `Approved date: <YYYY-MM-DD>`. Version stays 0.2.
- If new constitutional decisions made, capture in `Desicion-task-13.md`. Particularly: **whether to ratify doc 03's recommendation on doc 01 OQ #1** (the `vault/30-neighborhoods/` append-only carve-out question). Doc 01's OQ #1 closes when this gate ratifies one of the two paths.
- Scaffold `development/tasks/04-forward-looking/` mirroring doc-03's 5-task shape.

### Option B — REVISE

Specific items must change. Open `task-06-apply-slava-revisions.md` for plan-author. Doc 04 stays blocked.

### Option C — REJECT

Fundamental rework. Stop the doc-03 effort; re-scope.

---

## Specific items to sanity-check

Adapted from prior gates:

1. **§7 vault writes** — Team 3 writes `vault/20-markets/` and co-writes `vault/30-neighborhoods/` per master_plan §10.2. The doc must specify the coordination model with Team 4 on `vault/30-neighborhoods/`. Is the coordination model sound?
2. **§11.1 build prerequisites** — Does the doc correctly NOT list Team 1 as a hard build prereq for Team 3 (since Team 3's outputs have standalone research value even before Team 1 exists)?
3. **Doc 01 OQ #1 recommendation** — Does the doc make one? Which path (hold-the-line read-only vs append-only carve-out)? Is the reasoning sound?
4. **§5 sub-agent split** — Reasonable? Comparable to docs 01/02 in style?
5. **§8 data sources** — Authoritative free macro sources lead (Bank of Greece, INE, CYSTAT, etc.)? No paid sneaking in as primary?
6. **§9 workflow** — Manual activation respected? Routes findings via manifest, no cross-team direct calls?
7. **§10 failure modes** — Stale macro data / release-lag / language-localization handled via `Status: Blocked` + manifest, not speculative infra?
8. **§12 conflicts** — None, or explicit?
9. **§13 open questions** — Each defers to a target doc with an owner? Any closeable-now-by-navigator?

---

## Files this task creates

- `development/FounderDesicions/Desicion-task-13.md` (if new decisions made)
- `development/tasks/04-forward-looking/` scaffold (on APPROVE)

## Files this task modifies

- `development/plans/03-macro-researcher.md` (status / approval header on APPROVE)
- `development/tasks/03-macro-researcher/README.md` (task-05 status update)

---

## Outcome

**Decision:** APPROVED
**Date:** 2026-05-07
**Decision file:** `development/FounderDesicions/Desicion-task-13.md`

**Notes:**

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
