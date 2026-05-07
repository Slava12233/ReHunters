# Review: 04 — Team 4: Forward-Looking Intelligence (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** 2026-05-07
**Verdict:** APPROVE WITH MINOR FIXES

---

## Summary

An exceptionally mature v0.1 that absorbs every lesson from the doc-01, doc-02, and doc-03 review cycles. The doc correctly applies all five OQ closures from `Desicion-task-5.md`, all four compliance requirements from `Desicion-task-9.md`, and all four requirements from `Desicion-task-13.md` — including the two most important: Team 1 is not a hard build prerequisite for Team 4 (asymmetric build-order), and the co-write protocol is inherited-not-redefined with Team 4's section content specified without touching Team 3's section. The MR-4 closure attempt in §11.3 is present, well-reasoned, and reaches a sound recommendation. No Critical or Major findings. Four Minor findings, all one-phrase or one-sentence edits. Calibration target (doc-02 / doc-03 tightness) is met.

---

## Findings

### Critical (blocks approval)

_None._

### Major (should fix before approval)

_None._

### Minor (nice to fix)

- **[F-01] §8 — data-sources research file cited as "version draft" rather than a versioned designation.** In §8, the doc references `development/research/data-sources-forward-looking.md` with the parenthetical "(version draft, dated 2026-05-07)." The three prior plan docs all referenced their data-sources research files with "v0.1" version designations. Suggested fix: change "version draft" → "v0.1" (or "draft v0.1") to match the citation pattern established in docs 01–03.

- **[F-02] §11.3 MR-4 recommendation — the staleness-logging obligation's trigger condition references "materially affect the combined-thesis picture" without defining what "material" means.** Condition (b) is agent-judgement-dependent with no guidance. For a probabilistic forward-looking team, almost every new regulatory or infrastructure announcement could be argued to materially affect the combined thesis. Suggested fix: add one sentence in §11.3 after the staleness-logging obligation block: "The definition of 'materially affect the combined-thesis picture' is deferred to plan doc 12 / `vault/30-neighborhoods/_README.md` — examples: any change to the regulatory horizon, any infrastructure milestone update, or any confidence-level change on an existing forecast component."

- **[F-03] §13 FL-4 defers the value of N (staleness threshold) to doc 12 with "Recommended default: 60 days" but does not justify the default.** Suggested fix: add one rationale clause to FL-4 in §13: "Recommended default: 60 days (approximately 2 full macro-refresh cycles for Team 3's quarterly indicator cadence, ensuring the staleness threshold is calibrated to actual refresh frequency rather than an arbitrary clock)."

- **[F-04] §14 "Approval gate" field reads "Slava sign-off (next checkpoint: task-03-review-plan-doc.md)."** The Slava gate is task-05 per the established pattern, not task-03 (which is the current plan-reviewer review). Suggested fix: change "Slava sign-off (next checkpoint: task-03-review-plan-doc.md)" to "Slava sign-off (task-05-slava-review-gate.md)" — consistent with docs 01–03 §14.

### Positive notes

- §1's final paragraph enumerates all 14 sections explicitly with section numbers and canonical labels.
- §1 also announces the MR-4 closure attempt up front, matching the excellent signposting pattern from doc-03's §1 OQ #1 announcement.
- §2 mission statement includes the sentinel: "Any proposal to introduce numerical probability fields is an RFC against decisions file OQ #2 closure, not a default." The example given ("65% probability that the Athens Metro Line 4 opens by Q4 2027") makes the RFC requirement concrete and memorable.
- §4.1 includes the ASCII-channel-filename attribution note citing `Desicion-task-5.md` §3 sanity-check 2.
- §5 sub-agent split cleanly separates regulatory-horizon research from infrastructure tracking, the right decomposition for a team that monitors two distinct event-type streams.
- §6 skills correctly deferred ("to-be-defined-in-doc-14"). The `write-neighborhood-vault-note-fl-sections` skill description explicitly names the two section actions and `Last updated by:` stamp.
- §6 "On the confidence scale" paragraph actively defends the OQ #2 closure against forecasting-team-specific pressure (numerical probabilities), routes any RFC to the correct door, and cross-references §13 FL-2.
- §7.1 Postgres writes table contains no column types, indexes, or DDL. The versioning invariant paragraph defers schema design to doc 12.
- §7.2 co-write coordination model handles the inheritance exactly as required: explicitly says "This document does not redefine that protocol; it confirms adoption and specifies the content of Team 4's named section." Team 4's section structure is specified without touching Team 3's section.
- §8.1 opens with the "starting sources only" caveat from doc-01 F-07.
- §8.3 structural gaps framed as build-on-demand triggers; §10 failure modes use softened "shape TBD in doc 11 / 13" language.
- §9.1 steps 7 and 8 are explicitly labelled "Philosophy 3 pairing step — part 1" and "part 2."
- §10 failure mode table includes the Team 3 / Team 4 contradiction failure, the infrastructure-timeline-slip case, and "forecast contradicts a prior forecast" — all correctly resolved via INSERT-versioned rows and manifest open-issues.
- §11.1 explicitly states "Team 1 is NOT a hard build prerequisite for Team 4" with citation to `Desicion-task-13.md` §5 constraint #11. H2/J3 compliance met.
- §11.3 MR-4 closure is present, labelled, reasoned, correctly defers the N-day value to doc 12.
- §12 uses "None, and here's why" pattern correctly, enumerating all five vault write surfaces with explicit master_plan §10.2 attribution.
- §13 OQ table shows FL-1 through FL-7, all correctly formatted. The MR-4 closure is explicitly noted at the bottom.
- §14 document control pins all three decisions files with version, date, and constitutional-supplement characterization.

---

## Section G — Desicion-task-5.md compliance

**G1.** PASS. `meta-to-forward-looking.md` everywhere; no `↔` glyph anywhere.

**G2.** PASS. `high | medium | low` exclusively; §6 "On the confidence scale" defends the closure; §2 mission statement explicitly rules out numerical probability fields; §9.2 prohibits "numerical probability estimates."

**G3.** PASS. §4.4, §7.1, §9.1, §9.2 all reiterate INSERT-versioned-never-overwrite for `forecasts`, `regulatory_events`, `infrastructure_events`. The §10 "Forecast contradicts a prior forecast" failure mode demonstrates the discipline in action.

**G4.** PASS with nuance. OQ #5's `source_count` concept is correctly interpreted for forward-looking events as INSERT-versioned per announcement (not UPSERT). The `source_count` field is implicitly captured by versioned rows. FL-5 correctly defers schema specifics to doc 12.

**G5.** PASS. §10 uses "credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13)"; cites OQ #3 closure; build-on-demand framing.

**G6.** PASS. All five doc-01 closed OQs (#2, #3, #4, #5, #9) consumed correctly, none re-opened.

---

## Section H — Desicion-task-9.md compliance

**H1.** PASS. No new vault folder. All five vault writes (`vault/40-forecasts/`, `vault/50-regulations/`, `vault/30-neighborhoods/`, `vault/60-research-notes/`, `vault/99-runs/`) are sanctioned by master_plan §10.2.

**H2.** PASS. §11.1 states "Team 1 is NOT a hard build prerequisite for Team 4" with citation to `Desicion-task-13.md` §5 constraint #11 and standalone-useful-output reasoning.

**H3.** PASS. §4.5 designates `vault/15-market-scans/` as read-only with citation to `Desicion-task-9.md` §3 sanity-check 1.

**H4.** PASS. MS-2 (`vault/15-market-scans/` folder name ratified) is consumed correctly, not re-opened.

---

## Section J — Desicion-task-13.md compliance

**J1.** PASS. Doc 01 OQ #1 closure fully reflected. §7.2 vault-writes table states writer policy with Team 1 strictly read-only. §12 reinforces.

**J2.** PASS. Co-write protocol from doc 03 §7.2 inherited correctly: referenced not redefined. §7.2 explicitly states "This document does not redefine that protocol; it confirms adoption and specifies the content of Team 4's named section." Three sections named, ownership rules stated, `Last updated by:` stamp convention adopted, no-delete rule stated, symmetric model preserved.

**J3.** PASS. Asymmetric build-order rule applied correctly in §11.1 (see H2 above).

**J4.** PASS. No closed doc-03 OQ silently re-opened. MR-4 explicitly closed by recommendation in §11.3 (permitted-by-design).

---

## Section K — Doc-04-specific concern (MR-4 closure)

**K1.** PASS. The doc explicitly attempts to close MR-4 in §11.3.

**Recommendation:** PERMITTED (not REQUIRED) for the other team to refresh its neighborhood note section when one team makes a material change, combined with a staleness-logging obligation triggered when (a) the other team's section is more than N days old AND (b) the current run's findings materially affect the combined-thesis picture.

**Soundness assessment:**

The PERMITTED conclusion is correct for three well-stated reasons: (1) REQUIRED would create synchronous coupling between two independently-activatable teams in a manually-activated architecture, which is architecturally harmful; (2) the manifest `suggested-next-actions` mechanism is the correct channel for communicating staleness to the meta-team; (3) the meta-team then decides whether to issue a refresh TASK, preserving the correct routing layer.

The staleness-logging obligation is a clever and appropriate middle ground: it surfaces the staleness signal without blocking the current run.

The N-day value (suggested default: 60 days) is reasonable for a v1 system, and is correctly deferred to doc 12 for ratification rather than hardcoded.

The two minor gaps are flagged in F-02 and F-03 above. Overall: structurally sound, correctly positioned as requiring Slava ratification at the approval gate.

---

## Checklist results

| Section | Result |
|---|---|
| A. Constitution compliance (master_plan §3) | PASS |
| B. Working method compliance (master_plan §4) | PASS |
| C. Out-of-scope discipline (master_plan §17) | PASS |
| D. Required structure (14 sections) | PASS |
| E. Drift detection | PASS |
| F. Scope-of-this-doc discipline | PASS |
| G. Desicion-task-5.md compliance (G1–G6) | PASS (all six) |
| H. Desicion-task-9.md compliance (H1–H4) | PASS (all four) |
| J. Desicion-task-13.md compliance (J1–J4) | PASS (all four) |
| K. MR-4 closure attempt | PASS (minor caveats in F-02, F-03) |

---

## Recommended next actions

1. **Apply F-01** (one-word edit in §8): change "version draft" to "v0.1" in the data-sources file citation.
2. **Apply F-02** (one-sentence addition in §11.3): route the definition of "materially affect the combined-thesis picture" to doc 12.
3. **Apply F-03** (one-clause addition to FL-4 in §13): add rationale for the 60-day suggested default.
4. **Apply F-04** (one-value change in §14): change "Approval gate" from "task-03-review-plan-doc.md" to "task-05-slava-review-gate.md".
5. At the Slava review gate, MR-4 should be formally closed with Slava's ratification of the PERMITTED-plus-staleness-logging recommendation.

All four fixes are one-phrase or one-sentence edits requiring no structural changes.

---

## Document control

| Field | Value |
|---|---|
| Review ID | review-04-forward-looking |
| Reviewer | plan-reviewer |
| Reviewed document | `development/plans/04-forward-looking.md` v0.1 |
| Reviewed against master_plan version | 0.5 |
| Reviewed against decisions files | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final), `Desicion-task-9.md` (v1.0 final), `Desicion-task-13.md` (v1.0 final) |
| Calibration reference | review-01 (1M, 11m); review-02 (0/0/3); review-03 (0/0/3) |
| Date | 2026-05-07 |
| Verdict | APPROVE WITH MINOR FIXES |
| Findings | Critical: 0 / Major: 0 / Minor: 4 |
| G-section results | G1–G6: all PASS |
| H-section results | H1–H4: all PASS |
| J-section results | J1–J4: all PASS |
| K-section result | K1: PASS |
