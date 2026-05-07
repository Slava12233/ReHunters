# Execution guide — Plan document 02 (Market Scanner)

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
- Input: master_plan.md §3 + §17; decisions file (`development/FounderDesicions/Desicion-task-5.md`); `development/research/data-sources-property-analyzer.md` (for overlap awareness).
- Output: `development/research/data-sources-market-scanner.md`.
- Watch for: doc 02 needs sources optimized for **list-page scanning** (pagination, recency filters, "new today" feeds) — not just deep single-listing fetches. Distinguish portals where listing pages can be scraped at scale from those where each property requires a separate fetch.

### Task 02 — `plan-author`
- Input: master_plan.md (full), decisions file, plan doc 01 v0.2 (template), data-sources research from task-01.
- Output: `development/plans/02-market-scanner.md` (v0.1, Draft).
- Watch for: scope creep into doc 11/12/13/14/15 territory; over-specifying schemas; missing "Conflicts" section; **violating any of the 6 decisions-file constraints listed in `README.md`**; copy-paste of doc-01 content where doc-02-specific content is required.

### Task 03 — `plan-reviewer`
- Input: `development/plans/02-market-scanner.md`, master_plan.md, decisions file, plan doc 01 v0.2.
- Output: `development/research/review-02-market-scanner.md`.
- Watch for: review must be read-only — no edits to the plan doc itself. Reviewer must additionally check doc 02 against the decisions file (closed OQs not re-opened, channel filenames ASCII, etc.).

### Task 04 — `plan-author`
- Input: review file + draft.
- Output: `development/plans/02-market-scanner.md` (v0.2, Draft — awaiting Slava review).
- Watch for: status field must NOT advance past `Draft — awaiting Slava review`; that's Slava's gate.

### Task 05 — `human:slava` (founder-approval gate)
- Input: `development/plans/02-market-scanner.md` v0.2 + `development/research/review-02-market-scanner.md` + decisions file.
- Output: a decision (APPROVED / REVISE / REJECT) recorded in `task-05-slava-review-gate.md` plus a sibling decisions file under `development/FounderDesicions/` if any new constitutional decisions are made.
- No automated agent. Slava reads, decides, records.
- On APPROVE: bump status to `Approved` (version stays 0.2 unless content changed); scaffold `development/tasks/03-macro-researcher/`.
- On REVISE: open `task-06-apply-slava-revisions.md` for `plan-author`.
- On REJECT: stop, escalate.

---

## Post-batch checklist

After all five tasks are `Done`:

- [ ] `development/plans/02-market-scanner.md` exists at v0.2.
- [ ] Status field reads `Approved` with date and approver.
- [ ] All 14 standard sections are present.
- [ ] Reviewer verdict was APPROVE or APPROVE WITH MINOR FIXES.
- [ ] `development/research/data-sources-market-scanner.md` exists.
- [ ] `development/research/review-02-market-scanner.md` exists.
- [ ] Task board (README.md) reflects all five tasks `Done`.
- [ ] Any new constitutional decisions Slava made at task-05 are captured in a fresh file under `development/FounderDesicions/`.
- [ ] Notify Slava that the doc is ready (only relevant before task-05).
- [ ] Scaffold `development/tasks/03-macro-researcher/` once task-05 clears.

---

## If a task gets stuck

- **`data-source-researcher` can't verify a source** — fine; it should flag confidence Low and continue. Don't block on it.
- **`plan-author` finds master_plan / decisions-file ambiguity** — flag in the doc's "Conflicts with master_plan" section. Don't invent a resolution.
- **`plan-reviewer` issues REJECT** — stop. Do not run task-04. Escalate to Slava; the doc needs fundamental rework.
- **Any agent asks for permission to create `teams/` / `shared/` / `vault/` / `infra/`** — refuse. Planning phase. Master_plan §6 of CLAUDE.md is explicit: those directories don't exist until the build phase, after doc 16.
- **Any agent proposes re-opening a closed OQ from doc 01's decisions file** — surface to Slava as an RFC. Don't quietly drop the constraint.
