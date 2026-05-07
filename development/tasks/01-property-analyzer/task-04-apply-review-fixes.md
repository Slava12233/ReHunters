# Task 04 — Apply review fixes; finalize draft for Slava

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-03
**Blocks:** none

---

## Context

The plan-reviewer has issued a verdict on the first draft of `development/plans/01-property-analyzer.md`. Your job: apply the findings and produce a clean draft that Slava can review.

If the reviewer's verdict is **APPROVE**, only the document control's `Last updated` (or equivalent) needs touching — confirm with a one-line note that no fixes were required.

If the verdict is **APPROVE WITH MINOR FIXES** or **REVISE**, address every Critical and Major finding. Address Minor findings unless the cost outweighs the value — and note explicitly which Minor findings you skipped and why.

If the verdict is **REJECT**, do not patch — escalate. Stop and report to the human; the doc needs fundamental rework, which is a separate planning round.

---

## What to deliver

Updated file: `development/plans/01-property-analyzer.md`.

- Bump version: 0.1 → 0.2.
- Status remains `Draft — awaiting Slava review` (this is still pre-Slava sign-off).
- Update document control footer with the version bump and any other metadata changes.
- Add a brief changelog at the very end (after document control), listing what was changed in response to which finding ID.

---

## Acceptance criteria

- [ ] All Critical findings from the review are addressed.
- [ ] All Major findings from the review are addressed.
- [ ] Minor findings are addressed or explicitly listed as skipped with reason.
- [ ] Version bumped to 0.2.
- [ ] Status field still `Draft — awaiting Slava review` (unchanged).
- [ ] Changelog at end of document references each finding ID resolved.
- [ ] No new conflicts with master_plan introduced — re-check the "Conflicts" section.
- [ ] Open questions list updated if the review surfaced any.

---

## Files this task creates

- None.

## Files this task modifies

- `development/plans/01-property-analyzer.md`

---

## Handoff to Slava

After this task completes, the document is ready for Slava's review. The orchestrator (the human running this workflow) should:

1. Mark task-04 status `Done` in the task board README.
2. Notify Slava that `development/plans/01-property-analyzer.md` v0.2 is ready.
3. Wait for Slava sign-off before treating Phase B doc 01 as approved.
4. Do **not** start drafting docs 02–08 until Slava confirms the team-plan template established here is good — they will reuse it.
