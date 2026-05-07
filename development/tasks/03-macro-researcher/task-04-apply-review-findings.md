# Task 04 — Apply review findings; finalize draft for Slava (doc 03)

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-03
**Blocks:** task-05

---

## Context

The plan-reviewer has issued a verdict on v0.1 of `development/plans/03-macro-researcher.md`. Apply the findings and produce v0.2.

Standard verdict handling:
- **APPROVE** — `Last updated` only; no version bump.
- **APPROVE WITH MINOR FIXES** or **REVISE** — address all Critical, Major, G/H/I-section findings; address Minor unless cost outweighs value (and note skipped ones with reason).
- **REJECT** — escalate; do not patch.

**Required reading:**
- `development/research/review-03-macro-researcher.md` — review findings
- `development/plans/03-macro-researcher.md` v0.1 — doc under revision
- `development/FounderDesicions/Desicion-task-5.md` — re-confirm compliance after edits
- `development/FounderDesicions/Desicion-task-9.md` — re-confirm compliance after edits
- `development/plans/01-property-analyzer.md` v0.2 + `development/plans/02-market-scanner.md` v0.2 — sanity-check that doc 03 v0.2 still mirrors structure

---

## What to deliver

Updated file: `development/plans/03-macro-researcher.md`.

- Bump version: 0.1 → 0.2.
- Status remains `Draft — awaiting Slava review`.
- Update document control footer with version bump + `Last updated`.
- Add a Changelog at the very end mirroring docs 01 v0.2 / 02 v0.2.

---

## Acceptance criteria

- [ ] All Critical findings addressed.
- [ ] All Major findings addressed.
- [ ] All G/H/I-section findings addressed regardless of stated severity.
- [ ] Minor findings addressed or explicitly listed as skipped with reason.
- [ ] Version bumped to 0.2.
- [ ] Status field still `Draft — awaiting Slava review`.
- [ ] Changelog at end references each finding ID resolved (or skipped, with reason).
- [ ] No new conflicts with master_plan or either decisions file introduced.
- [ ] Open questions list updated if review surfaced any.
- [ ] All decisions-file constraints still honored.
- [ ] Channel path is `meta-to-macro-researcher.md` (no `↔` reintroduced).
- [ ] Confidence scale unchanged.
- [ ] §1 final paragraph still enumerates all 14 sections.
- [ ] §11 still split 11.1 / 11.2.
- [ ] §14 still references both decisions files.
- [ ] Doc 01 OQ #1 recommendation still present and intact.

---

## Anti-patterns

- Advancing status field past `Draft — awaiting Slava review`.
- Silently dropping a finding without changelog entry.
- Re-opening a closed OQ from either decisions file as part of a "fix."
- Removing or weakening the doc 01 OQ #1 recommendation.

---

## Files this task creates

- None.

## Files this task modifies

- `development/plans/03-macro-researcher.md`

---

## Handoff to task-05

After this task: orchestrator marks task-04 Done; opens task-05; runs the gate per the navigator-mode pattern (Claude takes recommended paths, writes `Desicion-task-13.md`, marks task-05 Done, scaffolds `development/tasks/04-forward-looking/`).
