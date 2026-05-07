# Task 03 — Review the draft of `02-market-scanner.md` against master_plan + decisions file

**Agent:** `plan-reviewer`
**Status:** Pending
**Depends on:** task-02
**Blocks:** task-04

---

## Context

The plan-author has produced v0.1 of `development/plans/02-market-scanner.md`. Your job: audit it against the constitution and the constitutional supplement, and produce a written review.

This is the **second review** in Phase B. Calibrate against the doc-01 review (`development/research/review-01-property-analyzer.md`) — same standard, same checklist, same verdict policy. The doc-01 review found 1 Major and 11 Minor on v0.1; an analogous distribution on doc 02's v0.1 would be normal.

You are read-only. Never edit the plan doc. Produce a review artifact.

**Required reading first:**

- `development/plans/master_plan.md` v0.5 — constitution. Read in full.
- `development/FounderDesicions/Desicion-task-5.md` — constitutional supplement. **This is binding.** Doc 02 must honor every constraint here, including:
  - Channel filenames ASCII (`meta-to-market-scanner.md`)
  - Confidence scale `high | medium | low` everywhere
  - Re-record policy: versioned, never overwrite
  - Comp dedup: dedup + `source_count` signal
  - Credentialed-fetch: build-on-demand only
- `development/plans/01-property-analyzer.md` v0.2 — the canonical Phase B template. Doc 02 should mirror its structure exactly.
- `development/research/review-01-property-analyzer.md` — for calibration on what kinds of findings Phase B reviews surface.
- The doc under review: `development/plans/02-market-scanner.md` v0.1.

---

## What to deliver

A written review at:

`development/research/review-02-market-scanner.md`

Use the review format specified in your agent definition:

```
# Review: 02 — Team 2: Market Scanner (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** <date>
**Verdict:** APPROVE | APPROVE WITH MINOR FIXES | REVISE | REJECT

## Summary
<2–4 sentence overall assessment>

## Findings

### Critical (blocks approval)
- [F-01] …

### Major (should fix before approval)
- …

### Minor (nice to fix)
- …

### Positive notes
- …

## Checklist results
A. Constitution: PASS | FAIL
B. Working method: PASS | FAIL
C. Out-of-scope: PASS | FAIL
D. Structure: PASS | FAIL
E. Drift: PASS | FAIL
F. Scope-of-doc: PASS | FAIL

## Recommended next actions
- …

## Document control
| Field | Value |
| Review ID | review-02-market-scanner |
…
```

In addition to the standard checklist (A–F), add a **Section G — decisions-file compliance**, checking specifically:

- [ ] G1. Channel path uses `meta-to-market-scanner.md` (no `↔`).
- [ ] G2. Confidence scale is `high | medium | low` exclusively.
- [ ] G3. If Postgres listing-shaped writes are committed, versioning is implied or stated (no overwrite language).
- [ ] G4. If dedup is described, it commits to dedup + `source_count`.
- [ ] G5. Credentialed-fetch / anti-bot: described as build-on-demand triggers, not as pre-provisioned infra.
- [ ] G6. No closed OQ from doc 01 is silently re-opened. If a refinement is proposed, it must be flagged as an explicit RFC in §12, not slipped in elsewhere.

If any G item fails, that is at minimum a Major finding (because the decisions file is binding); silent re-litigation of closed OQs is a Critical.

---

## Acceptance criteria

- [ ] Review file exists at `development/research/review-02-market-scanner.md`.
- [ ] Verdict is one of APPROVE / APPROVE WITH MINOR FIXES / REVISE / REJECT.
- [ ] Checklist A–F filled in with PASS/FAIL.
- [ ] Section G (decisions-file compliance) added with G1–G6 individually checked.
- [ ] Findings are tagged F-01, F-02, … with severity.
- [ ] Positive notes section is non-empty (signal what's working — calibrates downstream docs).
- [ ] Document control footer includes "Reviewed against master_plan version" (0.5) and "Reviewed against decisions file" (Desicion-task-5.md).
- [ ] No edits to the plan doc itself.

---

## Anti-patterns

- Editing the plan doc. (Hand findings to plan-author in task-04.)
- Letting closed OQs slip past unnoticed. The decisions file is binding.
- Letting doc-01-style content (single-listing depth) creep into doc 02 unflagged. Doc 02 is breadth.
- Issuing APPROVE when there are unresolved Major findings.

---

## Files this task creates

- `development/research/review-02-market-scanner.md`

## Files this task modifies

- None.
