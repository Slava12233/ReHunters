# Review: 03 — Team 3: Macro Researcher (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** 2026-05-07
**Verdict:** APPROVE WITH MINOR FIXES

---

## Summary

An exceptionally clean v0.1 that absorbs every lesson from the doc-01 and doc-02 review cycles. The doc correctly applies all five closed OQs from `Desicion-task-5.md`, both decisions files in `Desicion-task-9.md`, the `vault/15-market-scans/` read-only discipline, and the ASCII channel-filename convention. The co-write coordination model for `vault/30-neighborhoods/` is specified clearly and avoids synchronous build dependency between Teams 3 and 4. The required OQ #1 recommendation (§11.3) is present, well-reasoned, and reaches a sound conclusion. No Critical or Major findings. Three Minor findings, all one-phrase or one-sentence edits.

---

## Findings

### Critical (blocks approval)

_None._

### Major (should fix before approval)

_None._

### Minor (nice to fix)

- **[F-01] §7.1 — `markets` table description names specific logical fields, tiptoing into doc 12's territory.** The "What it records" cell for the `markets` table enumerates: "geography ID, country code, administrative level (country / NUTS-2 / NUTS-3 / municipality), population, latest RPPI / HPI value + release date, latest building permit count, latest unemployment rate, latest annual tourism nights, confidence, provenance." This is the same category of issue as F-05 in the doc-01 review — naming column-level hints before doc 12 has set the schema. The `neighborhoods` table description also names "geography ID, parent market ID." Doc 01 v0.2 addressed the same issue by softening to "(structured fields TBD in doc 12; logically: identification, location, structural attributes, pricing, derived metrics, provenance, confidence)." Doc 03 should apply the same softening pattern, explicitly deferring logical field enumeration to doc 12. Suggested fix: replace the enumeration in both table rows with a "(structured fields TBD in doc 12; logically: geography identification, administrative level, key macro indicators, confidence, provenance)" style.

- **[F-02] §7.1 — `release_type` field name introduced in the versioning invariant paragraph.** The versioning invariant paragraph (following the `macro_indicators` table row) refers to inserting "a new row with `release_type: revised` (or `final`) alongside the existing `release_type: first` row." `release_type` is a concrete column name, and OQ MR-5 in §13 explicitly defers to plan doc 12 to define `release_type` values (first / revised / final / correction). The column name should not appear as a fixed schema commitment in §7.1 before it has been ratified by doc 12 — MR-5 even notes the open question. The paragraph should be softened to describe the versioning behavior conceptually without hard-coding the field name. Suggested fix: replace "`release_type: revised` (or `final`)... `release_type: first`" with a paraphrase such as "a new row marked as a revised release alongside the existing first-release row — specific release-type field values are deferred to plan doc 12 (see §13 MR-5)."

- **[F-03] §12 — "None, and here's why" pattern is partially applied but the `vault/60-research-notes/` write is not acknowledged.** Doc 03 writes to `vault/60-research-notes/` (§7.2 third table row, §9.1 step 7). Master_plan §10.2 line 717 explicitly permits this ("any team can write here for non-entity essays") so there is no conflict. However, the §12 section lists the team's vault writes as "`vault/20-markets/`, `vault/30-neighborhoods/`, `vault/99-runs/`" and does not mention `vault/60-research-notes/`. The omission means a reader checking §12 for write-surface completeness would miss one of the four vault folders this team writes. The doc 02 pattern (§12 explicitly enumerates all material points) is slightly cleaner. Suggested fix: add a one-sentence note in §12 acknowledging `vault/60-research-notes/` writes are also within scope per master_plan §10.2's "any team can write here" policy — confirming no conflict.

### Positive notes

- §1's final paragraph explicitly enumerates all 14 template sections in order with section numbers, maintaining the audit pattern established by doc 02.
- §1 also announces the OQ #1 recommendation (on `vault/30-neighborhoods/` write policy) up front, so readers know where to find it. This is excellent signposting.
- §4.1's note on channel filename attribution (citing `Desicion-task-5.md` §3 sanity-check 2 as the supersession authority) mirrors the doc-02 pattern exactly.
- §6's explicit "On the confidence scale" paragraph is a model response to the OQ #2 closure — it names the closed decision, cites the decisions file, explains why finer granularity would be tempting for macro data, and routes any future RFC to the correct door (an RFC against the decisions-file closure rather than a silent deviation). This is the clearest articulation of the closed-OQ-consumption pattern across all three docs.
- §7.1's deduplication and versioning blocks are triply-cited (§2 mission, §4.3, §7.1) with explicit decisions-file references, consistent with the doc-02 standard.
- §7.2's co-write coordination model for `vault/30-neighborhoods/` is clear, operationally concrete (named sections, `Last updated by:` stamp, symmetric write protocol, no-delete rule), and avoids a synchronous build dependency between Teams 3 and 4. It correctly does not pre-specify the Team 4 section content, deferring that to doc 04.
- §8.1 opens with the "starting sources only" caveat established in doc-01 F-07. §8.2 correctly structures all macro gaps as build-on-demand infrastructure triggers.
- §8.5 source-cycle hygiene goes beyond the prior docs by naming specific structural breaks (CYSTAT December 2025 HPI revision, INE ES IPV rebase, NHR termination, Spain golden visa termination) with recommended labelling actions. This is high operational value for the team when built.
- §10 failure modes include the `vault/30-neighborhoods/` contradiction failure (Team 3 data contradicts Team 4 narrative), which is a scenario unique to this team. The recommended resolution (surface tension in manifest and combined-thesis section, do not overwrite Team 4's section) is correct.
- §11.3's OQ #1 recommendation is present, explicitly labelled as "required recommendation," and correctly places the reasoning in §11 (adjacent to the dependency discussion) rather than burying it in the OQ table.
- §11.3's reasoning (three enumerated points: drift risk, acceptable latency for v1, existing mechanism via manifest suggested-next-actions) is sound and directly addresses the two candidate paths. This is the correct pattern for closing an open question with a recommendation.
- §11.1's treatment of Teams 1 and 2 as non-prerequisites — with an explicit citation to `Desicion-task-9.md` §5 and an explanation of why Team 3's outputs have standalone value — correctly applies the downstream-team-as-prerequisite principle from the decisions file without copy-pasting it blindly.
- §13 MR-2 is exemplary: it explicitly acknowledges a temptation to propose a data-freshness dimension, explains why it is orthogonal (not a finer confidence scale), declines to introduce it unilaterally, and routes any future proposal through a formal RFC against the OQ #2 closure. This is exactly how a well-disciplined plan doc handles edge cases near closed decisions.
- §14 pins both decisions files with version, date, and constitutional-supplement characterization — exceeding the minimum F-11 standard from doc 01.

---

## Section G — Decisions-file compliance (Desicion-task-5.md)

**G1. Channel path uses `meta-to-macro-researcher.md` (no `↔`) everywhere it appears.**
PASS. §4.1 channel path block reads `shared/channels/meta-to-macro-researcher.md`. §4.1 includes an explanatory note citing `Desicion-task-5.md` §3 sanity-check 2. §7.4 `trigger.channel` reads `meta-to-macro-researcher`. §9.1 step 1 uses `shared/channels/meta-to-macro-researcher.md`. §12 explicitly attributes the convention to the decisions file. No `↔` glyph appears anywhere in the document.

**G2. Confidence scale is `high | medium | low` exclusively, with no finer granularity proposed.**
PASS. §6 states every skill emits confidence at `high` / `medium` / `low`. §7.1 `signals`, `macro_indicators`, `markets`, and `neighborhoods` rows all carry `high | medium | low` confidence. §7.4 run-level confidence uses `high | medium | low` with explicit OQ #2 closure citation. §6's "On the confidence scale" paragraph actively defends the closed decision against macro-indicator-specific pressure. §13 MR-2 correctly routes any data-freshness concern as a potential RFC, not a deviation.

**G3. Versioned re-records (no overwrite language) — applies to `macro_indicators` series.**
PASS. §4.3 states "On write, the team always inserts a new versioned row — never overwrites." §7.1 states "`macro_indicators` rows are never overwritten" with explicit versioning invariant language and a calibration rationale. §9.1 step 6 and §9.2 both reiterate the no-overwrite commitment. The decisions-file OQ #4 closure is cited explicitly. The commitment is stated at least four times across the doc, which is appropriate given that `macro_indicators` is the primary time-series store and the versioning discipline is the most consequential behavior to get right.

**G4. Dedup + `source_count` signal — applies here for overlapping indicator series across sources.**
PASS. §2 references the "comp-dedup + `source_count` principle from decisions file OQ #5 closure." §5 sub-agent table describes the `dedup-indicators` skill with explicit `source_count` ≥ 1 language. §6's `dedup-indicators` skill description cites OQ #5 closure directly. §7.1 `macro_indicators` table row includes "`source_count` ≥ 1 records how many sources confirmed this observation (dedup-indicators closure per Desicion-task-5.md OQ #5)." §10 failure-mode table handles the irreconcilable-divergence case by retaining both rows with `source_count`=1 each. Fully and correctly applied.

**G5. Credentialed-fetch / anti-bot bypass capability described as build-on-demand triggers, not pre-provisioned infra.**
PASS. §10 failure-mode table's anti-bot row reads: "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13) — {source} blocked." This is the exact softened language established by doc-01 F-08 and confirmed in doc-02 F-02. The row also explicitly cites "Build-on-demand per decisions file OQ #3 closure: `Status: Blocked` if coverage critically thin; Slava decides." No speculative MCP is pre-built or implied as existing. §11.1's MCP dependency is correctly framed as "Specs for any MCP servers the team needs once it provably hits a wall."

**G6. No closed OQ from doc 01 silently re-opened (#2, #3, #4, #5, #9).**
PASS. All five are correctly consumed, not re-opened:
- OQ #2: Applied as `high | medium | low` everywhere, defended explicitly in §6. Not re-opened.
- OQ #3: Applied as build-on-demand with decisions-file citation in §10. Not re-opened.
- OQ #4: Applied as insert-never-overwrite in `macro_indicators` with explicit rationale. Not re-opened. MR-5 refines the definition of "new release" — a legitimate downstream question that does not challenge the closure.
- OQ #5: Applied with explicit `source_count` ≥ 1 in `dedup-indicators`. Not re-opened.
- OQ #9: Applied as `meta-to-macro-researcher.md` throughout. Not re-opened.

No closed OQ is revisited, proposed for reversal, or treated as still open.

---

## Section H — Desicion-task-9.md compliance

**H1. No new vault folder proposed (or, if proposed, follows the new-vault-folder pattern).**
PASS. Team 3 writes to vault folders already sanctioned by master_plan §10.2: `vault/20-markets/` (Macro Researcher listed as writer), `vault/30-neighborhoods/` (Macro Researcher + Forward-Looking listed as writers), `vault/60-research-notes/` (any team can write), and `vault/99-runs/` (every team logs here). No new folder is proposed. This is correctly documented in §12.

**H2. Build-order principle applied correctly — Team 3's downstream consumers (Teams 1, 4) inform §11 dependencies.**
PASS. §11.1 explicitly states that Teams 1 and 2 are NOT hard build prerequisites for Team 3, citing `Desicion-task-9.md` §5 and the reasoning that Team 3's outputs (vault notes, Postgres rows) have standalone research value readable by human team members and the meta-orchestrator before Teams 1 or 2 are operational. This is the correct asymmetric application of the build-order principle: Team 2 is a prerequisite for Team 1 (doc 02 established), but neither Team 1 nor Team 2 is a prerequisite for Team 3. The justification correctly distinguishes "produces outputs that require a specific destination team to be useful" (Team 2 → Team 1) from "produces outputs that are useful independently" (Team 3). Team 4 is treated correctly as a soft dependency — not a hard build prerequisite but worthy of cross-review before either team is built.

**H3. `vault/15-market-scans/` treated as read-only (Team 2's territory).**
PASS. §4.5 explicitly designates `vault/15-market-scans/` as read-only with a direct citation to `Desicion-task-9.md` §3 sanity-check 1. §7.2 (fourth paragraph from bottom) states "The team does not write to `vault/10-properties/`, `vault/15-market-scans/`..." §9.2 repeats the non-write commitment. Triply stated, correctly attributed.

**H4. No closed OQ from doc 02 silently re-opened (MS-2).**
PASS. MS-2 (`vault/15-market-scans/` folder name ratified) is consumed correctly — the folder appears as read-only context in §4.5 with its ratified name, not as an open question. The ratification is attributed to `Desicion-task-9.md` §3 sanity-check 1. MS-2 is not re-opened, not questioned, and not treated as pending anywhere in the document.

---

## Section I — Doc-03-specific concern

**I1. Doc 01 OQ #1 (`vault/30-neighborhoods/` append-only carve-out for Team 1) — recommendation present and reasoning sound.**
PASS. §11.3 ("Recommendation on doc 01 OQ #1") is explicitly labelled as a required recommendation per §1's announcement paragraph. It presents both candidate paths (hold the line at read-only; allow append-only carve-out), states the recommendation clearly ("Hold the line at read-only for Team 1. No append-only carve-out."), and provides three enumerated reasons:
1. Drift risk from adding a third writer with a different information type and write trigger.
2. Acceptable latency of the manifest open-issues → meta-team → Team 3 TASK routing path for v1's deal volume.
3. Existing mechanism (manifest `suggested-next-actions`) precisely designed for this routing.

The reasoning is sound. Point 1 is directly grounded in the complexity of the two-team co-write protocol already required for Teams 3 and 4 (§7.2), making a compelling empirical case that the coordination surface area grows faster than linearly with the number of writers. Point 2 correctly applies v1 scale (8–15 deals per year, manual activation) to calibrate the acceptable latency. Point 3 closes the loop by showing the alternative path already exists and is the architecturally intended mechanism.

The recommendation's implication is correctly stated: Team 1 remains read-only on `vault/30-neighborhoods/`, ratification happens at this document's approval gate, and the `vault/30-neighborhoods/_README.md` (written under doc 12) codifies the final three-author model.

No weakness identified. This is a model recommendation on an inherited open question.

---

## Checklist results

**A. Constitution (master_plan §3): PASS.**
- Geographic scope: GR / CY / PT / ES only; §3 and §8.1 enumerate exactly these four countries; no others treated as in-scope.
- Architecture: one Claude Code session per master_plan §5.2 Principle 1 (§5 cites this explicitly); sub-agents are session-internal invocation patterns.
- Inter-team protocol: manifests upward (§7.4, §9.1 steps 8–9), channels bidirectional (§4.1, §7.5); neither schema redefined.
- Storage decisions follow §9.4 decision tree: Postgres for structured macro data (`markets`, `neighborhoods`, `macro_indicators`, `signals`); vault for narrative entity notes (`vault/20-markets/`, `vault/30-neighborhoods/`) and essays (`vault/60-research-notes/`); `shared/artifacts/` for raw downloads (PDFs, Excel, CSV); `shared/inbox/` for manifests; channels for replies.
- Philosophy 3: correctly applied — Postgres entity pairs with vault note, always written in the same run step (§9.1 steps 6–7 are explicitly labelled "Philosophy 3 pairing step — part 1" and "part 2"). Never written separately.
- Source provenance: §6 ("Every skill emits provenance"), §7.3 (every raw artifact traceable to source URL and release date), §7.4 (sources-consulted list in every manifest). Non-negotiable, honored.
- Two-tier output: channel reply (§7.5, 3–6 sentences) is the conversational summary; manifest (§7.4) is the structured drill-down including the indicator delta table. Two-tier design is realized.

**B. Working method (master_plan §4): PASS.**
- Agents-first: §5 specifies sub-agent roles without specifying orchestration internals; no infrastructure committed.
- Build-only-what's-demanded: §8.3 structures macro data gaps as infrastructure triggers; §10 failure modes use `Status: Blocked` plus manifest open-issues rather than pre-built services; §11.1 MCP dependency deferred correctly per §4.2.
- Strict isolation: §3 and §9.2 prohibit opening TASKs to other teams; all routing suggestions go through the manifest's `suggested-next-actions` for the meta-orchestrator to action. No cross-team direct calls described.
- Manual activation: §9.1 step 1 describes manual task pick-up; no autonomous schedulers or cron implied anywhere.
- Local-first: not contradicted; no cloud or multi-tenant infrastructure assumed.

**C. Out-of-scope discipline (master_plan §17): PASS.**
- No countries beyond GR / CY / PT / ES.
- Team 9 (Buyer Intelligence) explicitly deferred in §3.
- No mobile apps, auth, billing, public APIs.
- Paid sources explicitly out of scope per §3 ("Paid macro data providers... Out of scope in v1 per master_plan §17") and §8.4.
- No cron or autonomous schedulers described.
- No platform-selling assumptions.

**D. Required structure (14 sections): PASS.**
- All 14 sections present in canonical order, matching the template locked in by doc 01 v0.2. §1 enumerates all 14 explicitly.
- "Conflicts with master_plan" section (§12) exists. Content follows the "None, and here's why" pattern (with one minor omission — `vault/60-research-notes/` not mentioned — flagged as F-03).
- Open questions (§13) are tabulated (MR-1 through MR-7) with proposed deferral target and owner for each. All correctly formatted.
- Document control footer (§14) includes all required fields: ID, Version, Author, Status, Reviewers, Approval gate, Last updated, Master_plan version pin, Decisions files pin, References list.
- Status correctly set to "Draft — awaiting Slava review"; not advanced unilaterally.

**E. Drift detection: PASS.**
- No silent contradiction with master_plan. All vault writes fall within master_plan §10.2's stated writer permissions.
- The `vault/30-neighborhoods/` co-write with Team 4 is consistent with master_plan §10.2 (listed as "Macro Researcher + Forward-Looking write").
- The channel-filename convention change from master_plan v0.5 is correctly attributed to `Desicion-task-5.md` as the constitutional supplement.
- Terminology matches master_plan §19 glossary throughout ("manifest," "channel," "TASK block," "sub-agent," "skill," "signal," "buyer brief," "Philosophy 3").
- References to other plan docs use correct numbers per master_plan §13: 04, 09, 10, 11, 12, 13, 14, 15, 16, 17 all cited with correct phase placement.

**F. Scope-of-this-doc discipline: PASS (with two minor softening items — F-01, F-02).**
- Doc does not specify Postgres column types, indexes, foreign keys, or migration DDL.
- §7.1 commits to logical tables and per-run cardinalities. "Schema details (column types, indexes, foreign keys, versioning mechanism) are deferred to plan doc 12" is present.
- Two soft over-reaches identified: specific logical field enumeration in the `markets` table description (F-01) and the `release_type` field name in the versioning invariant paragraph (F-02). Both are minor and require language softening only.
- §6 skills are named with one-liner descriptions and "to-be-defined-in-doc-14" annotations throughout; no skill internals specified.

**G. Desicion-task-5.md compliance: PASS — G1 through G6 all pass (see Section G above).**

**H. Desicion-task-9.md compliance: PASS — H1 through H4 all pass (see Section H above).**

**I. Doc-03-specific concern: PASS — OQ #1 recommendation present and reasoning sound (see Section I above).**

---

## Recommended next actions

1. **Apply F-01** (one-to-two phrase edits in §7.1 `markets` and `neighborhoods` table rows): soften the "What it records" column from specific field enumeration to a higher-level logical description, deferring field names to doc 12. Pattern: "(structured fields TBD in doc 12; logically: geography identification, administrative level, key macro indicators, confidence, provenance)."

2. **Apply F-02** (one-phrase edit in §7.1 versioning invariant paragraph): remove the hard-coded `release_type` column name from the invariant paragraph and replace with a conceptual description, cross-referencing MR-5 for the field-name decision. Suggested language: "a new row marked as a revised release alongside the existing first-release row — specific release-type field values deferred to plan doc 12 (see §13 MR-5)."

3. **Apply F-03** (one-sentence addition in §12): acknowledge `vault/60-research-notes/` writes in the conflicts section, noting they are within scope per master_plan §10.2's "any team can write here" policy. No conflict exists; the addition is for completeness of the non-conflict record.

4. All three fixes are one-phrase or one-sentence edits requiring no structural changes. Once applied, the document is clean for the Slava review gate (task-05).

5. At the Slava review gate, OQ #1 should be formally closed with Slava's ratification of the read-only recommendation, which will allow plan doc 01 §13 OQ #1 to be removed (or marked Closed). The `vault/30-neighborhoods/_README.md` written under doc 12 should then codify exactly two authorised writers: Team 3 and Team 4.

6. Plan doc 04 (Forward-Looking Intelligence) author should be given §7.2 of this document as a mandatory read — the co-write coordination model for `vault/30-neighborhoods/` was drafted from Team 3's perspective and must be confirmed acceptable from Team 4's perspective before either team is built (noted in §11.1 and MR-4).

---

## Document control

| Field | Value |
|---|---|
| Review ID | review-03-macro-researcher |
| Reviewer | plan-reviewer |
| Reviewed document | `development/plans/03-macro-researcher.md` v0.1 |
| Reviewed against master_plan version | 0.5 |
| Reviewed against decisions files | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final, 2026-05-07) and `development/FounderDesicions/Desicion-task-9.md` (v1.0 final, 2026-05-07) |
| Date | 2026-05-07 |
| Verdict | APPROVE WITH MINOR FIXES |
| Findings | Critical: 0 / Major: 0 / Minor: 3 |
| G-section results | G1: PASS / G2: PASS / G3: PASS / G4: PASS / G5: PASS / G6: PASS |
| H-section results | H1: PASS / H2: PASS / H3: PASS / H4: PASS |
| I-section result | I1: PASS |
