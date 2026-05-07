# Task 03 — Review the Property Analyzer plan draft

**Agent:** `plan-reviewer`
**Status:** Pending
**Depends on:** task-02
**Blocks:** task-04

---

## Context

A first draft of `development/plans/01-property-analyzer.md` exists. Audit it against the constitution (`development/plans/master_plan.md`) and the team-plan structure rules in your agent definition.

This is the *first* Phase B team plan, so this review also implicitly stress-tests the team-plan template that docs 02–08 will reuse. Be thorough.

---

## What to deliver

Single file: `development/research/review-01-property-analyzer.md`.

Use the review format defined in your agent definition. Run the full checklist (A–F):
- A. Constitution compliance (master_plan §3)
- B. Working method (§4)
- C. Out-of-scope discipline (§17)
- D. Required structure (14 sections)
- E. Drift detection (silent contradictions, terminology, doc references)
- F. Scope-of-this-doc discipline (no over-reaching into docs 09/11/12/13/14/15)

Pay particular attention to:
1. **Philosophy 3 application** (§10) — does Property Analyzer's vault-write story respect entity-paired notes? Does it accidentally write to a folder owned by another team?
2. **Storage decision tree** (§9.4) — every output destination should fall cleanly out of the tree.
3. **Manifest/channel discipline** (§7/§8) — does the doc redefine these (bad), or just point to them (good)?
4. **Skills handled abstractly** — skill names + one-liners only, internals deferred to doc 14.
5. **No speculative infrastructure** — no specific scrapers, MCP servers, or DB schemas.

End with a clear verdict (APPROVE / APPROVE WITH MINOR FIXES / REVISE / REJECT) and a numbered list of findings, severity-tagged.

---

## Acceptance criteria

- [ ] File `development/research/review-01-property-analyzer.md` exists.
- [ ] All six checklist sections (A–F) explicitly addressed.
- [ ] Verdict stated.
- [ ] Each finding has a severity (Critical / Major / Minor) and a clear "what to fix" sentence.
- [ ] No edits made directly to `01-property-analyzer.md` (review is read-only).
- [ ] If verdict is APPROVE WITH MINOR FIXES or REVISE, findings are actionable for plan-author to apply in task-04.

---

## Files this task creates

- `development/research/review-01-property-analyzer.md`

## Files this task modifies

- None. Especially not `development/plans/01-property-analyzer.md`.
