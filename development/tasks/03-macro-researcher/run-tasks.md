# Execution guide — Plan document 03 (Macro Researcher)

Sequential. Do not parallelize — each task consumes the previous task's output.

---

## How to run a task

For each task in order:

1. Open the task file (`task-NN-*.md`).
2. Launch the named agent via the `Agent` tool with `subagent_type: <agent-name>`. Pass the full task file contents as the prompt.
3. When the agent returns, verify the **acceptance criteria** are all met. If any are not met, push back to the agent with the specific gap before marking done.
4. Update `README.md` in this folder: flip the task's Status from `Pending` to `Done` (or `Blocked` with reason).
5. Move to the next task.
6. **For task 03 specifically:** the `plan-reviewer` agent has Read/Glob/Grep only — no Write. The parent must persist the returned review text via Write to the expected file path.

---

## Sequence

### Task 01 — `data-source-researcher`
- Input: master_plan.md §3 + §17; both decisions files; `development/research/data-sources-property-analyzer.md` and `development/research/data-sources-market-scanner.md` for overlap awareness; plan doc 01 v0.2 §8 + plan doc 02 v0.2 §8 for the source-cataloguing pattern.
- Output: `development/research/data-sources-macro-researcher.md`.
- Watch for: doc 03 needs sources optimized for **macro/index data** — national statistics offices, central banks, Eurostat. Per-property and listing-level sources are out of scope here (already covered by docs 01 / 02). Distinguish authoritative free macro sources (Bank of Greece, INE, CYSTAT, etc.) from secondary aggregators.

### Task 02 — `plan-author`
- Input: master_plan.md (full), both decisions files, plan doc 01 v0.2, plan doc 02 v0.2 (the latest template exemplar), data-sources research from task-01.
- Output: `development/plans/03-macro-researcher.md` (v0.1, Draft).
- Watch for: scope creep into doc 11/12/13/14/15 territory; over-specifying schemas; missing "Conflicts" section; **violating any of the 10 constraints listed in `README.md`**; copy-paste of doc-01 / doc-02 content where doc-03-specific content is required; missing the doc 01 OQ #1 recommendation on `vault/30-neighborhoods/` write policy.

### Task 03 — `plan-reviewer`
- Input: `development/plans/03-macro-researcher.md`, master_plan.md, both decisions files, plan docs 01 v0.2 + 02 v0.2.
- Output: `development/research/review-03-macro-researcher.md` (parent must Write).
- Watch for: review must be read-only — no edits to the plan doc itself. Reviewer must additionally check doc 03 against both decisions files (extending the G-section checklist with G7+ for `Desicion-task-9.md` constraints if needed).

### Task 04 — `plan-author`
- Input: review file + draft.
- Output: `development/plans/03-macro-researcher.md` (v0.2, Draft — awaiting Slava review).
- Watch for: status field must NOT advance past `Draft — awaiting Slava review`; that's the gate's job.

### Task 05 — Slava review gate (navigator-mode delegation per `slava-prefers-navigator-mode` memory)
- Input: `development/plans/03-macro-researcher.md` v0.2 + `development/research/review-03-macro-researcher.md` + both decisions files.
- Output: a decision (APPROVED / REVISE / REJECT) recorded in `task-05-slava-review-gate.md` plus `development/FounderDesicions/Desicion-task-13.md` capturing any new constitutional decisions.
- Claude takes recommended paths on architecture sub-decisions; verdict-level escalation only on big-picture verdicts and §3 constraint changes.
- On APPROVE: bump status to `Approved`; scaffold `development/tasks/04-forward-looking/`.
- On REVISE: open `task-06-apply-slava-revisions.md` for plan-author.
- On REJECT: stop, escalate.

---

## Post-batch checklist

After all five tasks are `Done`:

- [ ] `development/plans/03-macro-researcher.md` exists at v0.2.
- [ ] Status field reads `Approved` with date and approver.
- [ ] All 14 standard sections present.
- [ ] Reviewer verdict APPROVE or APPROVE WITH MINOR FIXES.
- [ ] `development/research/data-sources-macro-researcher.md` exists.
- [ ] `development/research/review-03-macro-researcher.md` exists.
- [ ] Task board (README.md) reflects all five tasks `Done`.
- [ ] `development/FounderDesicions/Desicion-task-13.md` exists with the gate decisions.
- [ ] Doc 01 OQ #1 has a recommendation in doc 03; if Slava ratifies, doc 01's §13 OQ #1 can be marked closed in the next master_plan patch.
- [ ] Scaffold `development/tasks/04-forward-looking/` once task-05 clears.

---

## If a task gets stuck

Same rules as doc-02's batch:
- `data-source-researcher` can't verify a source → flag confidence Low, don't block.
- `plan-author` finds master_plan / decisions-file ambiguity → flag in §12, don't invent resolution.
- `plan-reviewer` issues REJECT → stop, escalate.
- Any agent asks to create `teams/` / `shared/` / `vault/` / `infra/` → refuse (planning phase).
- Any agent proposes re-opening a closed OQ → surface as RFC, don't quietly drop the constraint.
