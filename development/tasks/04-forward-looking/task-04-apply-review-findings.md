# Task 04 — Apply review findings; finalize draft for Slava (doc 04)

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-03
**Blocks:** task-05

---

## Context

Apply plan-reviewer findings on v0.1 of `development/plans/04-forward-looking.md`; produce v0.2.

Verdict handling unchanged from prior batches.

**Required reading:**
- `development/research/review-04-forward-looking.md`
- `development/plans/04-forward-looking.md` v0.1
- All three decisions files
- `development/plans/03-macro-researcher.md` v0.2 — for changelog format

---

## What to deliver

Updated `development/plans/04-forward-looking.md` v0.2.

- Bump 0.1 → 0.2.
- Status remains `Draft — awaiting Slava review`.
- Update `Last updated`.
- Add Changelog mirroring docs 01/02/03 v0.2 changelog format.

---

## Acceptance criteria

- [ ] All Critical findings addressed.
- [ ] All Major findings addressed.
- [ ] All G/H/J/K-section findings addressed regardless of stated severity.
- [ ] Minor findings addressed or skipped with reason.
- [ ] Version 0.2.
- [ ] Status unchanged.
- [ ] Changelog at end.
- [ ] No new conflicts.
- [ ] All decisions-file constraints still honored (G1–G6, H1–H4, J1–J4).
- [ ] Channel path ASCII intact.
- [ ] Confidence scale unchanged.
- [ ] §1 final paragraph 14 sections.
- [ ] §11 split 11.1 / 11.2.
- [ ] §14 references all three decisions files.
- [ ] Two-team co-write protocol from doc 03 §7.2 still inherited correctly.
- [ ] Asymmetric build-order rule still applied (Team 1 NOT a hard prereq).
- [ ] Doc 03 MR-4 recommendation (if made) intact; or its absence still explained.

---

## Anti-patterns

- Advancing status past Draft.
- Silently dropping a finding.
- Re-opening closed OQs as part of a "fix."
- Removing the doc 03 §7.2 inheritance.

---

## Files

Creates: none. Modifies: `development/plans/04-forward-looking.md`.

---

## Handoff

Mark Done; orchestrator runs gate per navigator-mode pattern.
