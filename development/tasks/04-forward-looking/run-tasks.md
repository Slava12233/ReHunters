# Execution guide — Plan document 04 (Forward-Looking Intelligence)

Sequential. Same execution pattern as prior batches.

---

## How to run a task

For each task in order:
1. Open the task file (`task-NN-*.md`).
2. Launch the named agent. Pass full task file contents as prompt.
3. Verify acceptance criteria; if missed, push back.
4. Update `README.md`: flip Status from Pending to Done (or Blocked).
5. Move to next task.
6. **For task 03 specifically:** plan-reviewer has Read/Glob/Grep only — parent must Write the returned review text.

---

## Sequence

### Task 01 — `data-source-researcher`
- Output: `development/research/data-sources-forward-looking.md`
- Watch for: doc 04 needs sources for **regulatory horizons + planned infrastructure** — government gazettes (Diário da República PT, BOE ES, ΦΕΚ GR, Cyprus Gazette), EU Official Journal, planning ministries, transport authorities, golden-visa announcements. Different from docs 01/02/03 — these are announcement-driven (events, not series).

### Task 02 — `plan-author`
- Output: `development/plans/04-forward-looking.md` (v0.1, Draft)
- Watch for: scope creep; missing the doc-03 §7.2 inheritance; missing MR-4 closure attempt; asymmetric build-order rule misapplied.

### Task 03 — `plan-reviewer`
- Output: `development/research/review-04-forward-looking.md` (parent must Write)
- Watch for: Section G (Desicion-task-5 compliance), Section H (Desicion-task-9 compliance), Section J (Desicion-task-13 compliance — co-write protocol inherited correctly, doc 01 OQ #1 ratification respected).

### Task 04 — `plan-author`
- Output: `development/plans/04-forward-looking.md` (v0.2, Draft — awaiting Slava review)
- Watch for: status not advanced past Draft.

### Task 05 — Slava review gate (navigator-mode)
- Output: decision in `task-05-slava-review-gate.md` + `development/FounderDesicions/Desicion-task-17.md`
- On APPROVE: bump status to Approved; scaffold `development/tasks/05-property-forensics/`.

---

## Post-batch checklist

- [ ] `development/plans/04-forward-looking.md` exists at v0.2.
- [ ] Status: `Approved`.
- [ ] All 14 sections present.
- [ ] Reviewer verdict APPROVE or APPROVE WITH MINOR FIXES.
- [ ] `development/research/data-sources-forward-looking.md` exists.
- [ ] `development/research/review-04-forward-looking.md` exists.
- [ ] Task board reflects all 5 tasks Done.
- [ ] `development/FounderDesicions/Desicion-task-17.md` exists with gate decisions.
- [ ] Doc 03 MR-4 closed if doc 04 resolved it; otherwise still open.
- [ ] Scaffold `development/tasks/05-property-forensics/` once gate clears.

---

## If a task gets stuck

Same rules as prior batches. No materializing `teams/`/`shared/`/`vault/`/`infra/`. No re-opening closed OQs. plan-reviewer REJECT means stop.
