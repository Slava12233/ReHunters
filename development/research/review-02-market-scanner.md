# Review: 02 — Team 2: Market Scanner (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** 2026-05-07
**Verdict:** APPROVE WITH MINOR FIXES

---

## Summary

A clean, well-structured v0.1 that visibly incorporates every lesson from the doc 01 review cycle and the `Desicion-task-5.md` constitutional supplement. The doc correctly applies all five closed OQs from the decisions file (confidence scale, credentialed-fetch as build-on-demand, re-record versioning, dedup plus `source_count`, ASCII channel filenames), explicitly enumerates the 14 template sections in §1, splits §11 into build and operational prerequisites, pins both the master_plan version and the decisions file in §14, and correctly flags the new `vault/15-market-scans/` folder in §12 with explicit pending-Slava-ratification language. No Critical or Major findings. Three Minor findings, all one-phrase or one-sentence edits.

---

## Findings

### Critical (blocks approval)

_None._

### Major (should fix before approval)

_None._

### Minor (nice to fix)

- **[F-01] §2 — "continuously refreshed" and "always-on scanning layer" imply autonomous operation.** The opening sentence of §2 describes the team as keeping "a continuously refreshed, deduplicated candidate pool," and the closing paragraph characterises it as "the breadth-first, **always-on scanning layer**." Both phrases connote an autonomously running process, which is in tension with master_plan §3 (activation model: manual) and §4.4 (no autonomous schedulers in v1). The bulleted list within §2 correctly says "in every manual activation," and §9.1 step 1 correctly describes manual task pick-up. The mission-statement prose should align with the same constraint. Suggested fix: replace "continuously refreshed" with "periodically refreshed (on each manual activation)" and "always-on scanning layer" with "systematically activated scanning layer."

- **[F-02] §10 failure-mode rows name concrete infrastructure shapes in manifest open-issue text.** The DataDome/Cloudflare failure-mode row's manifest open-issue text reads "needs credentialed-fetch or **proxy MCP** — {portal} blocked," naming a specific infrastructure shape. The 403/rate-limit row suggests "escalate to **Playwright / Puppeteer browser automation**," naming specific tooling. Doc 01 v0.2 addressed the analogous finding (F-08) by softening to "credentialed-fetch / anti-bot bypass capability, shape TBD in doc 11 / 13." The same softening should be applied here, because these open-issue strings will propagate into live manifests before doc 11 (MCP Layer) specifies any shapes. Suggested fix: change "needs credentialed-fetch or proxy MCP" to "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13)" and "escalate to Playwright / Puppeteer browser automation" to "escalate to browser-automation MCP (shape TBD in doc 11 / 13)."

- **[F-03] §10 scan-timeout row cites "master_plan §16" ambiguously.** The final failure-mode row reads "per master_plan §16" to justify the human-tolerable-time constraint. Master_plan §16 is the system success-criteria section, which does include this language ("each team's run completes in human-tolerable time"). However, plan doc 16 is the Build Sequence document, and readers familiar with the plan-doc numbering may misread the reference. Suggested fix: add a qualifier — "per master_plan §16 (system success criteria)" — so the reference is unambiguous.

### Positive notes

- §1's final paragraph explicitly enumerates all 14 template sections in order with section numbers, directly addressing F-02 from the doc 01 review. This sets up docs 03–08 to cargo-cult the same audit pattern cleanly.
- §4.1 includes an explicit explanatory note about the `meta-to-market-scanner.md` ASCII convention, citing the decisions file's sanity-check 2 as the supersession authority. This is exactly the right attribution pattern for a doc that departs from master_plan v0.5 worked examples.
- §7.1 applies all three relevant OQ closures (OQ #4 versioning, OQ #5 dedup plus `source_count`, OQ #2 confidence scale) in one tightly reasoned block, each with an explicit decisions-file citation. The reference discipline is a model for docs 03–08.
- §7.2 introduces the new `vault/15-market-scans/` folder with a clear Philosophy 3 rationale, an explicit entity-pair link to the `scan_runs` Postgres entity, and an explicit flag that the folder name is a proposal pending Slava ratification. The same item is correctly deferred in §13 MS-2 to plan doc 12.
- §8.1 correctly opens with the "starting sources only" caveat, directly applying F-07 from doc 01.
- §8.2 structures all scanning gaps as build-on-demand infrastructure triggers, each citing OQ #3 closure. The DataDome row is notably precise: wall identified, decisions-file precedent cited, decision gate named.
- §11.2 correctly categorises doc 10 (Meta-Orchestrator) as an operational dependency rather than a build prerequisite, with clear reasoning about what part of the candidate-routing loop closes once the meta-orchestrator is operational.
- §12 uses the "None, and here's why" pattern recommended in decisions-file sanity-check 5. The two items (new vault folder and channel-filename supersession) are documented transparently with correct attribution. The observation that the channel-filename change "is not a new conflict introduced by this document" is exactly right.
- §14 includes both "Master_plan version reviewed against | 0.5" and a "Decisions file reviewed against" row — exceeding the F-11 minimum from doc 01.
- The breadth-vs-depth discipline is enforced throughout: §3 explicitly lists "Directly issuing TASKs to Team 1" as out of scope, §9.2 reiterates it, and the §2 mission statement makes the distinction the "most important sentence in this document." This is active resistance to the most common drift risk for this team.

---

## Section G — Decisions-file compliance (`Desicion-task-5.md`)

- **[G1] Channel path uses `meta-to-market-scanner.md` (no `↔`) everywhere it appears.** PASS. §4.1 channel path block reads `shared/channels/meta-to-market-scanner.md`. §4.1 includes an explanatory note citing the decisions file for the ASCII supersession. §9.1 step 1 uses `shared/channels/meta-to-market-scanner.md`. §7.4 `trigger.channel` field reads `meta-to-market-scanner`. No `↔` glyph appears anywhere in the document.

- **[G2] Confidence scale is `high | medium | low` exclusively at run-level AND per-claim. No finer granularity proposed.** PASS. §6 states every skill emits confidence at `high` / `medium` / `low`. §7.1 `signals` table carries "a confidence level (`high` / `medium` / `low`)" per row. §7.4 run-level confidence uses `high | medium | low` with an explicit OQ #2 closure citation. The candidate priority tier (`high` / `medium` / `low`) in §6 and §7.1 uses the same labels for a different semantic dimension (routing priority, not confidence), but is consistently labeled "priority tier" rather than "confidence" — it does not introduce finer granularity and does not violate G2.

- **[G3] If Postgres listing-shaped writes are committed, versioning is implied or stated (no overwrite language for re-records).** PASS. §7.1 contains an explicit "Versioning constraint (from decisions file OQ #4 closure)" block: "`listings_seen` rows are never overwritten destructively — when a listing is re-observed, its fields are updated in place (UPSERT) but prior change events are preserved in `listing_changes`." The phrase "never overwritten destructively" is precise; the history-retention rationale is stated.

- **[G4] If dedup is described, it commits to dedup + `source_count` signal preserved as a separate field.** PASS. §7.1 carries an explicit "Deduplication constraint (from decisions file OQ #5 closure)" block: one row per property in `listings_seen`, with `source_count` (integer ≥ 1) recording how many distinct portals listed it. §6 `dedup-listings` skill description says "Return a deduplicated set with `source_count` ≥ 1 on each record." §9.1 step 5 cites the OQ #5 closure inline. The commitment is triply stated and unambiguous.

- **[G5] Credentialed-fetch / anti-bot: described as build-on-demand triggers (Status: Blocked + manifest open-issue), not pre-provisioned infra.** PASS. §8.2's DataDome row explicitly states: "manifest open-issue + `Status: Blocked` if coverage is critically thin; Slava decides whether to invest in anti-bot bypass for this portal. Per decisions file OQ #3 closure, this is explicitly build-on-demand." §10 frames portal blocks as triggers via manifest open-issues. No speculative MCP is pre-built, specified, or implied as existing. (The naming of "proxy MCP" as an open-issue string in §10 is a wording-tightening item flagged as F-02, not a G5 failure — the decision gate is correctly preserved.)

- **[G6] No closed OQ from doc 01's decisions file is silently re-opened. The five closed OQs are: #2 (confidence scale), #3 (credentialed-fetch), #4 (re-record versioning), #5 (dedup + source_count), #9 (channel filename ASCII).** PASS. All five are correctly consumed, not re-opened:
  - OQ #2: Applied as `high | medium | low` everywhere; not re-opened.
  - OQ #3: Applied as build-on-demand with decisions-file citation; not re-opened.
  - OQ #4: Applied as UPSERT with change history in `listing_changes`; not re-opened.
  - OQ #5: Applied with explicit `source_count` field; not re-opened.
  - OQ #9: Applied as `meta-to-market-scanner.md` throughout; not re-opened.

  No closed OQ is revisited, proposed for reversal, or treated as still open anywhere in the document.

---

## Checklist results

**A. Constitution (master_plan §3): PASS.**
- Geographic scope: GR / CY / PT / ES only; §8.1 enumerates exactly these four countries; no others treated as in-scope.
- Architecture: one Claude Code session per master_plan §5.2 Principle 1 (§5 cites this explicitly); sub-agents are session-internal invocation patterns.
- Inter-team protocol: manifests upward (§7.4, §9.1 steps 10–11), channels bidirectional (§4.1, §7.5); neither schema redefined.
- Storage decisions follow §9.4 decision tree: Postgres for structured listing data (`listings_seen`, `listing_changes`, `signals`, `scan_runs`); vault for narrative scan-run summaries (`vault/15-market-scans/`, `vault/99-runs/`); `shared/artifacts/` for raw HTML and JSON; `shared/inbox/` for manifests; channels for replies.
- Philosophy 3: correctly applied to the `scan_runs` entity — Postgres row paired with `vault/15-market-scans/` narrative note, both written by Market Scanner in the same run (§9.1 step 9). Extension of Philosophy 3 to a new entity type is correctly flagged in §12.
- Source provenance: mandatory per §6 ("Every skill emits provenance"), §7.3 (raw artifacts traceable to source URL), §7.4 (sources-consulted list in every manifest).
- Two-tier output: channel reply (§7.5) is the conversational summary (3–6 sentences); manifest (§7.4) is the structured drill-down including the full candidate routing table. Two-tier design is realized.

**B. Working method (master_plan §4): PASS (minor wording note — see F-01).**
- Agents-first: §5 specifies sub-agent roles without specifying orchestration internals; no infrastructure committed.
- Build-only-what's-demanded: §8.2 gaps framed as infrastructure triggers with build-on-demand gates; §10 failures use `Status: Blocked` plus manifest open-issue rather than specifying pre-built services. Minor wording softening recommended (F-02) for manifest open-issue strings.
- Strict isolation: §3 and §9.2 explicitly prohibit opening TASKs to other teams; all cross-team routing goes through the meta-orchestrator. No cross-team direct calls described.
- Manual activation: §9.1 step 1 describes manual task pick-up correctly. §2 wording slightly undermines this (F-01).
- Local-first: not contradicted; no cloud or multi-tenant infrastructure assumed.

**C. Out-of-scope discipline (master_plan §17): PASS.**
- No countries beyond GR / CY / PT / ES.
- Team 9 (Buyer Intelligence) explicitly deferred in §3.
- No mobile apps, auth, billing, public APIs.
- Paid sources explicitly out of scope per §8.3, with the same "explicit Slava approval" gate used in doc 01.
- No cron or autonomous schedulers described (§2 wording is slightly loose — see F-01 — but the intent and structure are correct).
- No platform-selling assumptions.

**D. Required structure (14 sections): PASS.**
- All 14 sections present in canonical order, matching the template locked in by doc 01 v0.2.
- "Conflicts with master_plan" section (§12) exists with substantive content — not "None," but a clear enumeration of two items.
- Open questions (§13) are bulleted (MS-1 through MS-7) with proposed deferral target and owner for each.
- Document control footer (§14) includes all required fields: ID, Version, Author, Status, Reviewers, Approval gate, Last updated, Master_plan version pin, Decisions file pin, References list.
- Status correctly set to "Draft — awaiting Slava review"; not advanced unilaterally.

**E. Drift detection: PASS.**
- No silent contradiction with master_plan. The only substantive extension (new vault folder `vault/15-market-scans/`) is explicitly surfaced in §12 with rationale and pending-ratification language.
- The channel-filename convention change from master_plan v0.5 is correctly attributed to the decisions file as the constitutional supplement, not introduced as a new deviation by this document.
- Terminology matches master_plan §19 glossary throughout ("manifest," "channel," "TASK block," "sub-agent," "skill," "signal," "buyer brief").
- References to other plan documents use correct numbers per master_plan §13: 09, 10, 11, 12, 13, 14, 15, 16, 17 all cited with correct phase placement.

**F. Scope-of-this-doc discipline: PASS.**
- Doc does not specify Postgres column types, scraper internals, MCP server APIs, skill prompts, manifest validation grammar, or orchestration routing.
- §7.1 commits to logical tables and per-run cardinalities only; "schema details (column types, indexes, foreign keys, write semantics, foreign keys) are deferred to plan doc 12" is explicit.
- §6 skills are named with one-liner descriptions and "to-be-defined-in-doc-14" annotations throughout; no skill internals specified.
- Minor wording tightening on infrastructure shape names recommended (F-02) but these appear in example open-issue strings, not in infrastructure specifications or build commitments.

**G. Decisions-file compliance: PASS — all G1 through G6 checks pass (see Section G above).**

---

## Recommended next actions

1. **Apply F-01** (two-phrase edit in §2): replace "continuously refreshed" and "always-on scanning layer" with manually-activation-aligned language. Exact suggested replacements are in the finding above.
2. **Apply F-02** (two-row edit in §10 failure-mode table): soften "proxy MCP" and "Playwright / Puppeteer browser automation" to capability descriptions with "shape TBD in doc 11 / 13." Exact suggested replacements are in the finding above.
3. **Apply F-03** (one-phrase edit in §10): add "(system success criteria)" qualifier to the "per master_plan §16" citation in the scan-timeout row.
4. All three fixes are one-phrase or one-sentence edits requiring no structural changes. Once applied, this document is clean for the Slava review gate (task-05).
5. No action needed on `vault/15-market-scans/` before Slava review — the §12 flag plus §13 MS-2 deferral is the correct handling and is already in place.

---

## Document control

| Field | Value |
|---|---|
| Review ID | review-02-market-scanner |
| Reviewer | plan-reviewer |
| Reviewed document | `development/plans/02-market-scanner.md` v0.1 |
| Reviewed against master_plan version | 0.5 |
| Reviewed against decisions file | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final, 2026-05-07) |
| Date | 2026-05-07 |
| Verdict | APPROVE WITH MINOR FIXES |
| Findings | Critical: 0 / Major: 0 / Minor: 3 |
| G-section results | G1: PASS / G2: PASS / G3: PASS / G4: PASS / G5: PASS / G6: PASS |
