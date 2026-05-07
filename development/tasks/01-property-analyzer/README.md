# Task board: Plan document 01 — Team 1 Property Analyzer

**Plan target:** `development/plans/01-property-analyzer.md`
**Constitution:** `development/plans/master_plan.md` (v0.5)
**Phase:** B — Team plans (master_plan §13)
**Status target on completion:** `Draft — awaiting Slava review`

This is **planning work, not build work**. No code, no folder materialization (`teams/`, `shared/`, `vault/`, `infra/`). We produce one Markdown plan document that meets master_plan §3, §4, §17 discipline.

---

## Tasks

| # | Task | Agent | Status | Depends on | Output |
|---|---|---|---|---|---|
| 01 | Research free public data sources (GR/CY/PT/ES) for Property Analyzer | `data-source-researcher` | Done | — | `development/research/data-sources-property-analyzer.md` |
| 02 | Draft `01-property-analyzer.md` — full plan document | `plan-author` | Done | 01 | `development/plans/01-property-analyzer.md` |
| 03 | Review the draft against master_plan | `plan-reviewer` | Done | 02 | `development/research/review-01-property-analyzer.md` |
| 04 | Apply review fixes; finalize draft for Slava | `plan-author` | Done | 03 | `development/plans/01-property-analyzer.md` (revised) |
| 05 | Slava review gate on v0.2 | `human:slava` | Done (APPROVED 2026-05-07) | 04 | Decision recorded in `../../FounderDesicions/Desicion-task-5.md`; plan doc 01 status → `Approved` (version stays 0.2); 5 of 9 OQs closed; docs 02–08 unblocked |

Tasks 01–04 are agent work, run sequentially. Task 05 is the **founder-approval gate** — no automated agent; Slava decides. All Phase B work (docs 02–08) is blocked until task 05 resolves APPROVED.

---

## How to run

See `run-tasks.md` in this folder. In short:

1. Open task file, hand its contents to the named agent.
2. Agent does work, writes outputs, reports back.
3. Mark status `Done` in the table above (or `Blocked` with reason).
4. Move to next task.

Slava is the final approval gate (master_plan §20). Do not advance the plan doc's status field beyond `Draft — awaiting Slava review` without explicit sign-off.

---

## Success criteria for the whole batch

- `development/plans/01-property-analyzer.md` exists. ✅
- It has all 14 standard team-plan sections (mission → in/out of scope → inputs → sub-agents → skills → outputs → data sources → workflow → failure modes → dependencies → conflicts → open questions → document control). ✅
- `plan-reviewer` has issued an `APPROVE` or `APPROVE WITH MINOR FIXES` verdict. ✅ (APPROVE WITH MINOR FIXES, all findings applied in v0.2)
- Status on the document is `Draft — awaiting Slava review`. ✅
- Any conflicts with master_plan are explicit in the doc's "Conflicts" section. ✅ (none, per v0.2)
- Any open questions are added to the doc's "Open questions" list (and optionally surfaced for master_plan §18 cross-reference). ✅ (9 OQs)
- **Slava has issued APPROVED on v0.2** (task-05). ✅ (2026-05-07; see `development/FounderDesicions/Desicion-task-5.md`)

**Phase B doc 01 batch is complete.** Next: scaffold `development/tasks/02-market-scanner/` and proceed with docs 02–08, each with its own gate. Channel-filename glyph decision (`meta-to-{team}.md`, ASCII) and confidence-scale decision (`high|medium|low` everywhere) are now project-wide constraints from the decisions file.
