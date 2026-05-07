# Task 04 — Apply review findings; finalize draft for Slava

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-03
**Blocks:** task-05

---

## Context

The plan-reviewer has issued a verdict on v0.1 of `development/plans/02-market-scanner.md`. Your job: apply the findings and produce a clean v0.2 draft that Slava can review.

If the reviewer's verdict is **APPROVE**, only the document control's `Last updated` (or equivalent) needs touching — confirm with a one-line note that no fixes were required. (Skip the version bump; v0.1 → v0.2 is reserved for cases where edits actually happened.)

If the verdict is **APPROVE WITH MINOR FIXES** or **REVISE**, address every Critical and Major finding. Address every G-section finding (decisions-file compliance) regardless of stated severity — those are binding. Address Minor findings unless the cost outweighs the value, and note explicitly which Minor findings you skipped and why.

If the verdict is **REJECT**, do not patch — escalate. Stop and report to the human; the doc needs fundamental rework, which is a separate planning round and may require Slava input or re-scoping in master_plan itself.

**Required reading:**
- `development/research/review-02-market-scanner.md` — the review's findings
- `development/plans/02-market-scanner.md` v0.1 — the doc under revision
- `development/FounderDesicions/Desicion-task-5.md` — re-confirm compliance after edits
- `development/plans/01-property-analyzer.md` v0.2 — the canonical template; sanity-check that doc 02 v0.2 still mirrors its structure

---

## What to deliver

Updated file: `development/plans/02-market-scanner.md`.

- Bump version: 0.1 → 0.2.
- Status remains `Draft — awaiting Slava review` (this is still pre-Slava sign-off).
- Update document control footer with the version bump, `Last updated`, and any other metadata changes.
- Add a brief changelog at the very end (after document control), listing what was changed in response to which finding ID. Mirror doc-01's v0.2 changelog format exactly.

---

## Acceptance criteria

- [ ] All Critical findings from the review are addressed.
- [ ] All Major findings from the review are addressed.
- [ ] All G-section (decisions-file compliance) findings are addressed regardless of stated severity.
- [ ] Minor findings are addressed or explicitly listed as skipped with reason in the changelog.
- [ ] Version bumped to 0.2.
- [ ] Status field still `Draft — awaiting Slava review` (unchanged).
- [ ] Changelog at end of document references each finding ID resolved (or skipped, with reason).
- [ ] No new conflicts with master_plan or the decisions file introduced — re-check the "Conflicts" section.
- [ ] Open questions list updated if the review surfaced any.
- [ ] Decisions-file constraints still honored (re-verify all 6).
- [ ] Channel path is `meta-to-market-scanner.md` (no `↔` reintroduced anywhere).
- [ ] Confidence scale unchanged (`high | medium | low`).
- [ ] §1 final paragraph still enumerates all 14 sections.
- [ ] §11 still split into 11.1 build / 11.2 operational.
- [ ] §14 still references the decisions file.

---

## Anti-patterns

- Advancing the status field past `Draft — awaiting Slava review`. That's task-05's gate, not yours.
- Silently dropping a finding without listing it in the changelog as "skipped — reason."
- Re-opening a closed OQ from the decisions file as part of a "fix." If a finding seems to require re-opening, flag it back to Slava as an RFC, don't just do it.

---

## Files this task creates

- None.

## Files this task modifies

- `development/plans/02-market-scanner.md`

---

## Handoff to task-05

After this task completes, the document is ready for Slava's review. The orchestrator (the human running this workflow) should:

1. Mark task-04 status `Done` in the task board README.
2. Open task-05 and notify Slava that `development/plans/02-market-scanner.md` v0.2 is ready.
3. Wait for Slava sign-off before treating Phase B doc 02 as approved.
4. Do **not** start drafting docs 03 (Macro Researcher) until Slava confirms doc 02. Each Phase B doc gets its own gate per the cadence Slava set in the doc-01 decisions file (§7.3).
