# Task board: Plan document 04 — Team 4 Forward-Looking Intelligence

**Plan target:** `development/plans/04-forward-looking.md` (does not yet exist)
**Constitution:** `development/plans/master_plan.md` v0.5
**Constitutional supplements (BINDING):**
- `development/FounderDesicions/Desicion-task-5.md` (gate on doc 01)
- `development/FounderDesicions/Desicion-task-9.md` (gate on doc 02)
- `development/FounderDesicions/Desicion-task-13.md` (gate on doc 03 — closes doc 01 OQ #1, locks two-team co-write protocol on `vault/30-neighborhoods/`, establishes asymmetric build-order rule)
**Phase:** B — Team plans (master_plan §13)
**Template docs:** `development/plans/01-property-analyzer.md` v0.2 + `development/plans/02-market-scanner.md` v0.2 + `development/plans/03-macro-researcher.md` v0.2 — all Approved 2026-05-07; doc 03 is the latest exemplar of the canonical 14-section Phase B shape
**Status target on completion:** `Approved` (after task-05 Slava gate)

This is **planning work, not build work**. We produce one Markdown plan document specifying Team 4 (Forward-Looking Intelligence) — the team that maintains forecasts and regulatory-horizon notes across GR/CY/PT/ES.

---

## Required reading before starting any task

1. `development/plans/master_plan.md` v0.5 — constitution
2. `development/FounderDesicions/Desicion-task-5.md` — binding
3. `development/FounderDesicions/Desicion-task-9.md` — binding
4. `development/FounderDesicions/Desicion-task-13.md` — binding (closes doc 01 OQ #1, locks the co-write protocol on `vault/30-neighborhoods/`)
5. `development/plans/01-property-analyzer.md` v0.2
6. `development/plans/02-market-scanner.md` v0.2
7. `development/plans/03-macro-researcher.md` v0.2 — latest exemplar; mirror most closely. **Doc 03 §7.2 is mandatory reading** — it specifies the two-team co-write coordination protocol on `vault/30-neighborhoods/` that doc 04 inherits.
8. The three review files for calibration

---

## Tasks

| # | Task | Agent | Status | Depends on | Output |
|---|---|---|---|---|---|
| 01 | Research free public data sources for Forward-Looking (regulatory horizons, planned infra) | `data-source-researcher` | Done (2026-05-07) | — | `development/research/data-sources-forward-looking.md` (60 sources; thinnest coverage: CY due to Lotus Notes gazette + Greek-only + no parliamentary deliberation tracking) |
| 02 | Draft `04-forward-looking.md` — full plan document | `plan-author` | Done (2026-05-07) | 01 | `development/plans/04-forward-looking.md` (v0.1, ~6.8k words; 7 new OQs FL-1…FL-7; doc 03 MR-4 closed by recommendation: permitted not required, N-day staleness-logging obligation; §12 clean; doc 03 §7.2 protocol inherited correctly) |
| 03 | Review the draft against master_plan + all three decisions files | `plan-reviewer` | Done (2026-05-07) | 02 | `development/research/review-04-forward-looking.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical / 0 Major / 4 Minor; G/H/J/K all PASS) |
| 04 | Apply review fixes | `plan-author` | Done (2026-05-07) | 03 | `development/plans/04-forward-looking.md` v0.2 (4 Minor findings F-01/F-02/F-03/F-04 all applied; G/H/J/K all PASS; status remains `Draft — awaiting Slava review`) |
| 05 | Slava review gate on v0.2 | `human:slava` (with navigator-mode delegation) | Pending | 04 | Decision recorded in `../../FounderDesicions/Desicion-task-17.md`; on APPROVE: doc status → `Approved`, doc 05 unblocked |

---

## Constraints binding on doc 04 from prior decisions

Cumulative — extends every constraint from prior gates. Plan-author and plan-reviewer must enforce all of these:

**From `Desicion-task-5.md`:**
1. Channel filename ASCII: `shared/channels/meta-to-forward-looking.md`. Never `meta↔forward-looking.md`.
2. Confidence scale `high | medium | low` everywhere.
3. Re-records of forecasts / regulatory entries: versioned, never overwriting. **Especially important for forecasts** — when a regulatory event materializes or a forecast is revised, the prior version must be preserved for calibration backtesting.
4. Comp dedup at find layer + `source_count` signal — applies if Team 4 dedups regulatory sources or forecast inputs.
5. Credentialed-fetch / anti-bot: build-on-demand only.

**From `Desicion-task-9.md`:**
6. `vault/15-market-scans/` is Team 2's territory — read-only.
7. New-vault-folder pattern. **Likely not needed for doc 04** — `vault/40-forecasts/` and `vault/50-regulations/` already in master_plan §10.2.
8. Asymmetric build-order: Team 4 produces standalone-useful outputs (forecasts and regulatory notes are useful as research artifacts before Team 1 exists), so Team 1 should NOT be a hard build prereq for Team 4. Apply this asymmetry the same way doc 03 did.

**From `Desicion-task-13.md` (specifically relevant to doc 04):**
9. **Doc 01 OQ #1 is closed.** Team 1 (Property Analyzer) is strictly read-only on `vault/30-neighborhoods/`. Team 4 is one of two authorized writers (Team 3 being the other).
10. **Two-team co-write protocol on `vault/30-neighborhoods/` is locked in:** doc 04 inherits the §7.2 coordination protocol from doc 03 (named sections per team — `## Macro Researcher thesis (Team 3)` and `## Forward-Looking thesis (Team 4)`, `Last updated by:` stamps, no-delete rule, symmetric write protocol). Doc 04 may refine its own section structure but must respect Team 3's section.
11. **MR-4 from doc 03** (combined-thesis section requirements for `vault/30-neighborhoods/` notes — required vs permitted update on substantive change) is doc 04's first natural OQ to close. Doc 04 should resolve it if it can.

**From master_plan §10.2 (already canonical):**
12. Team 4 writes `vault/40-forecasts/` and `vault/50-regulations/`. Co-writes `vault/30-neighborhoods/` with Team 3. Reads `vault/10-properties/`, `vault/15-market-scans/`, `vault/20-markets/` (where Team 3 publishes).

---

## What Team 4 specifically does (from master_plan §12)

- Planned infrastructure horizons (metro extensions, airport changes, port/cruise developments, motorway openings)
- Regulatory horizons (golden visa changes, PGOU adjustments in Spain, NHR-style tax regime changes, short-term rental legislation, foreign-buyer restrictions, EU directives that ripple to national law)
- Forecast synthesis where appropriate (combining macro indicators from Team 3 with announced/regulatory drivers to project regional appreciation potential)
- Outputs feed Team 1 (per-property risk/opportunity context) and the meta-team
- Does NOT do single-listing analysis (Team 1), portal scanning (Team 2), backward-looking macro narrative (Team 3 — Team 4 is forward-looking), property forensics (Team 5), risk modeling (Team 6), sentiment (Team 7).

Sub-agents will plausibly include: orchestrator, regulatory-horizon-researcher, infrastructure-tracker, forecast-synthesizer, narrative-writer, manifest-writer.

---

## Differences from docs 01/02/03 to anticipate

- Doc 01 = single-listing depth; doc 02 = portal-scanning breadth; doc 03 = macro-narrative synthesis; **doc 04 = forward-looking forecasts and regulatory-horizon tracking**.
- Doc 04's data sources are very different: government gazettes (Diário da República in PT, BOE in ES, ΦΕΚ in GR, Cyprus Gazette), planning ministry portals, EU sources (Official Journal of EU), municipal infrastructure plans, transport authority roadmaps.
- Doc 04's outputs are *forward-dated* and *speculative-but-grounded* — every forecast must declare its time horizon, its evidence base, and its confidence (still `high|medium|low`). Calibration of forecasts is critically important downstream (doc 17).
- Doc 04 deals with **announcement-driven** events (regulatory changes get announced, infrastructure projects get gazetted) — different scraping patterns than doc 03's quarterly stats releases.
- Doc 04's failure modes will include: forecasts proven wrong (calibration concern), regulatory change rumored but not yet legislated (confidence concern), infrastructure delays/cancellations (versioning concern).

---

## Success criteria for the whole batch

- `development/plans/04-forward-looking.md` exists at v0.2.
- All 14 standard sections present.
- `plan-reviewer` verdict APPROVE or APPROVE WITH MINOR FIXES.
- All decisions-file constraints (1–12 above) honored throughout.
- §11.1 does NOT list Team 1 as a hard build prereq (asymmetric rule).
- Doc 04 inherits and confirms the two-team co-write protocol on `vault/30-neighborhoods/`.
- Doc 04 closes MR-4 if it can (combined-thesis section requirements).
- Task 05 (Slava gate) clears with APPROVED before doc 05 begins.

---

## Anti-patterns specific to this batch

- **Re-opening closed OQs.** Six closed across the three prior gates (doc 01 #2/#3/#4/#5/#9, doc 01 #1 closed at gate 13, doc 02 MS-2). Don't reopen.
- **Inventing a new vault folder.** `vault/40-forecasts/` and `vault/50-regulations/` are doc 04's. Use them.
- **Listing Team 1 as a hard build prereq.** Asymmetric rule says no.
- **Drifting into doc-03 macro-narrative idioms.** Doc 04 is forward-looking, not backward-looking.
- **Promising deterministic forecasts.** Forecasts are probabilistic; the doc must respect that confidence-level discipline applies double here.
- **Pre-specifying regulatory-API scrapers / NLP pipelines.** Build-on-demand.
- **Skipping the doc 01 OQ #1 ratification context.** Doc 04 must acknowledge the two-team co-write protocol explicitly in §7.2 and §11.
