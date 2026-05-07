# Execution guide — Plan document 01 (Property Analyzer)

Sequential. Do not parallelize — each task consumes the previous task's output.

---

## How to run a task

For each task in order:

1. Open the task file (`task-NN-*.md`).
2. Launch the named agent via the `Agent` tool with `subagent_type: <agent-name>`. Pass the full task file contents as the prompt, plus any contextual hints the orchestrator wants to add.
3. When the agent returns, verify the **acceptance criteria** are all met. If any are not met, push back to the agent with the specific gap before marking done.
4. Update `README.md` in this folder: flip the task's Status from `Pending` to `Done` (or `Blocked` with reason).
5. Move to the next task.

---

## Sequence

### Task 01 — `data-source-researcher`
- Input: master_plan.md §3 + §17.
- Output: `development/research/data-sources-property-analyzer.md`.
- Watch for: paid sources sneaking in as primary recommendations.

### Task 02 — `plan-author`
- Input: master_plan.md (full), `development/research/data-sources-property-analyzer.md`.
- Output: `development/plans/01-property-analyzer.md` (v0.1, Draft).
- Watch for: scope creep into doc 11/12/13/14/15 territory; over-specifying schemas; missing "Conflicts" section.

### Task 03 — `plan-reviewer`
- Input: `development/plans/01-property-analyzer.md`, master_plan.md.
- Output: `development/research/review-01-property-analyzer.md`.
- Watch for: review must be read-only — no edits to the plan doc itself.

### Task 04 — `plan-author`
- Input: review file + draft.
- Output: `development/plans/01-property-analyzer.md` (v0.2, Draft — awaiting Slava review).
- Watch for: status field must NOT advance past `Draft — awaiting Slava review`; that's Slava's gate.

### Task 05 — `human:slava` (founder-approval gate)
- Input: `development/plans/01-property-analyzer.md` v0.2 + `development/research/review-01-property-analyzer.md`.
- Output: a decision (APPROVED / REVISE / REJECT) recorded in `task-05-slava-review-gate.md`.
- No automated agent. Slava reads, decides, records.
- On APPROVE: bump status to `Approved`, version to 1.0, scaffold `development/tasks/02-market-scanner/`.
- On REVISE: open `task-06-apply-slava-revisions.md` for `plan-author`.
- On REJECT: stop Phase B prototype work, escalate.

---

## Post-batch checklist

After all four tasks are `Done`:

- [ ] `development/plans/01-property-analyzer.md` exists at v0.2.
- [ ] Status field reads `Draft — awaiting Slava review`.
- [ ] All 14 standard sections are present.
- [ ] Reviewer verdict was APPROVE or APPROVE WITH MINOR FIXES (else escalate before claiming done).
- [ ] `development/research/data-sources-property-analyzer.md` exists.
- [ ] `development/research/review-01-property-analyzer.md` exists.
- [ ] Task board (README.md) reflects all four tasks `Done`.
- [ ] Notify Slava that the doc is ready.
- [ ] **Do not start docs 02–08** until Slava confirms the team-plan template here is good — those docs will reuse this structure, so the template needs to be locked in first.

---

## If a task gets stuck

- **`data-source-researcher` can't verify a source** — fine; it should flag confidence Low and continue. Don't block on it.
- **`plan-author` finds master_plan ambiguity** — flag in the doc's "Conflicts with master_plan" section. Don't invent a resolution.
- **`plan-reviewer` issues REJECT** — stop. Do not run task-04. Escalate to the human; the doc needs fundamental rework, which is a separate planning round (probably needs Slava input).
- **Any agent asks for permission to create `teams/` / `shared/` / `vault/` / `infra/`** — refuse. This is planning phase. Master_plan §6 of CLAUDE.md is explicit: those directories don't exist until the build phase, after doc 16.
