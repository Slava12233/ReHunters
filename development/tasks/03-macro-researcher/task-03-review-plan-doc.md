# Task 03 — Review the draft of `03-macro-researcher.md` against master_plan + both decisions files

**Agent:** `plan-reviewer`
**Status:** Pending
**Depends on:** task-02
**Blocks:** task-04

---

## Context

Audit v0.1 of `development/plans/03-macro-researcher.md` against the constitution and both constitutional supplements. Produce a written review.

This is the **third Phase B review**. Calibrate against the doc-01 review (1 Major + 11 Minor) and the doc-02 review (0 Critical / 0 Major / 3 Minor). A doc-02-tight result on doc-03 v0.1 would be evidence that the Phase B template is working as intended.

You are read-only. Never edit the plan doc. Produce a review artifact.

**IMPORTANT:** You have Read/Glob/Grep only — no Write. Return the review as text in your final response. The parent (orchestrator) will write it to disk via the Write tool.

**Required reading:**

- `development/plans/master_plan.md` v0.5 — constitution. Read in full.
- `development/FounderDesicions/Desicion-task-5.md` — **binding** supplement.
- `development/FounderDesicions/Desicion-task-9.md` — **binding** further supplement.
- `development/plans/01-property-analyzer.md` v0.2 — first template
- `development/plans/02-market-scanner.md` v0.2 — latest template exemplar
- `development/research/review-01-property-analyzer.md` and `development/research/review-02-market-scanner.md` — calibration references
- The doc under review: `development/plans/03-macro-researcher.md` v0.1

---

## What to deliver (text content of)

`development/research/review-03-macro-researcher.md`

Use the standard review format:

```
# Review: 03 — Team 3: Macro Researcher (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** <date>
**Verdict:** APPROVE | APPROVE WITH MINOR FIXES | REVISE | REJECT

## Summary
<2–4 sentence overall assessment>

## Findings
### Critical (blocks approval)
### Major (should fix before approval)
### Minor (nice to fix)
### Positive notes

## Section G — Decisions-file compliance (Desicion-task-5.md)
G1. Channel path uses meta-to-macro-researcher.md (no ↔)
G2. Confidence scale high|medium|low exclusively
G3. Versioned re-records (no overwrite language) — applies to macro-indicator series
G4. Dedup + source_count signal — applies if doc dedups across overlapping series
G5. Credentialed-fetch as build-on-demand triggers
G6. No closed OQ from doc 01 silently re-opened (#2, #3, #4, #5, #9)

## Section H — Desicion-task-9.md compliance
H1. No new vault folder proposed (or, if proposed, follows the new-vault-folder pattern: §12 + §13 flag, numerical-slot ordering, entity-pair, ratification ask)
H2. Build-order principle applied correctly: Team 3's downstream consumers (Teams 1, 4) inform §11 dependencies
H3. vault/15-market-scans/ treated as read-only (Team 2's territory)
H4. No closed OQ from doc 02 silently re-opened (MS-2)

## Section I — Doc-03-specific concern
I1. Doc 01 OQ #1 (vault/30-neighborhoods/ append-only carve-out) — does the doc make a recommendation? If yes, is the reasoning sound? If no, this is at minimum a Major finding (the open question was specifically deferred to doc 03).

## Checklist results
A. Constitution: PASS | FAIL
B. Working method: PASS | FAIL
C. Out-of-scope: PASS | FAIL
D. Structure: PASS | FAIL
E. Drift: PASS | FAIL
F. Scope-of-doc: PASS | FAIL
G. Desicion-task-5 compliance: PASS | FAIL
H. Desicion-task-9 compliance: PASS | FAIL
I. Doc-03-specific: PASS | FAIL

## Recommended next actions

## Document control
| Review ID | review-03-macro-researcher |
| Reviewed against master_plan version | 0.5 |
| Reviewed against decisions files | Desicion-task-5 + Desicion-task-9 |
…
```

Severity policy:
- G/H section failures: at minimum Major. Silent re-opening of a closed OQ: Critical.
- I section failure (no recommendation on doc 01 OQ #1): Major.
- Standard A–F failures per master_plan / agent definition.

Verdict policy unchanged from prior gates.

When done, report back with: review text (parent will Write it), verdict, count of Critical / Major / Minor findings, G+H+I checklist results, standout positive notes.

---

## Acceptance criteria

- [ ] Review text returned in final response, ready for parent to Write to `development/research/review-03-macro-researcher.md`.
- [ ] Verdict assigned.
- [ ] Checklist A–I filled with PASS/FAIL.
- [ ] Findings tagged F-01, F-02, … with severity.
- [ ] Positive notes section non-empty.
- [ ] Document control footer pins both decisions files reviewed against.
- [ ] No edits to the plan doc itself.

---

## Anti-patterns

- Editing the plan doc. Hand findings to plan-author in task-04.
- Letting closed OQs slip past unnoticed (decisions files are binding).
- Letting doc-01 / doc-02 idioms creep into doc 03 unflagged.
- Failing to flag a missing doc 01 OQ #1 recommendation as Major.
- Issuing APPROVE when there are unresolved Major findings.
