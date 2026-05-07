# Task 03 — Review the draft of `04-forward-looking.md` against master_plan + all three decisions files

**Agent:** `plan-reviewer`
**Status:** Pending
**Depends on:** task-02
**Blocks:** task-04

---

## Context

Audit v0.1 of `development/plans/04-forward-looking.md` against the constitution and three constitutional supplements. Produce written review.

**Fourth Phase B review.** Calibration: doc-01 v0.1 = 1 Major + 11 Minor; doc-02 v0.1 = 0/0/3; doc-03 v0.1 = 0/0/3. A doc-02/doc-03-tight result on doc-04 v0.1 would be evidence the template is mature.

You are read-only (Read/Glob/Grep) — no Write. Return complete review as text. Parent will Write to `development/research/review-04-forward-looking.md`.

**Required reading:**

- `development/plans/master_plan.md` v0.5
- `development/FounderDesicions/Desicion-task-5.md`, `Desicion-task-9.md`, `Desicion-task-13.md` — all binding
- `development/plans/01-property-analyzer.md` v0.2, `02-market-scanner.md` v0.2, `03-macro-researcher.md` v0.2
- All three review files (review-01, review-02, review-03) — calibration
- The doc under review

---

## What to deliver (text content of)

`development/research/review-04-forward-looking.md`

Standard format with **four extension sections**:

- **Section G — Desicion-task-5.md compliance** (G1: ASCII channel filename, G2: confidence scale, G3: versioned re-records — applies to forecasts/regs, G4: dedup + `source_count`, G5: credentialed-fetch build-on-demand, G6: no closed doc-01 OQ re-opened)
- **Section H — Desicion-task-9.md compliance** (H1: no new vault folder, H2: asymmetric build-order applied — Team 1 NOT a hard prereq for Team 4, H3: `vault/15-market-scans/` read-only, H4: no closed doc-02 OQ re-opened)
- **Section J — Desicion-task-13.md compliance** (NEW — J1: doc 01 OQ #1 closure respected — Team 1 strictly read-only on `vault/30-neighborhoods/`; J2: two-team co-write protocol from doc 03 §7.2 inherited correctly — named sections, `Last updated by:` stamps, no-delete, symmetric protocol; J3: asymmetric build-order distinction respected per §11.1; J4: no closed doc-03 OQ re-opened other than MR-4 which is allowed to be closed-by-recommendation here)
- **Section K — Doc-04-specific concern** (K1: doc 03 MR-4 — does doc 04 attempt to close it? If yes, is the recommendation sound? If no, that's not a Major — MR-4 is "try to close" not "must close" — but the doc should explicitly note why it's leaving it open)

Severity policy:
- G/H/J failures: at least Major. Silent re-opening: Critical.
- K failure: Minor (doc-04-specific isn't strictly required to close MR-4).
- Standard A–F failures.

Other spot-checks:
- §1 final paragraph enumerates 14 sections
- §11 split 11.1 / 11.2
- §14 references all three decisions files + master_plan version pin
- §12 "None, and here's why" pattern
- §7.1 logical tables only, no column types/indexes
- §10 failure-mode wording softened (no specific MCP shapes)
- §8.1 country bullets prefaced with "starting sources only"
- The two-team co-write protocol is correctly inherited in §7.2 — verify the doc doesn't redefine it but instead specifies Team 4's section structure and respects Team 3's section as defined in doc 03.
- Forecasts use `high|medium|low` confidence, not numerical probabilities

When done, return COMPLETE review text. Report-back: verdict, count of Critical/Major/Minor, A through K checklist results, standout positive notes.