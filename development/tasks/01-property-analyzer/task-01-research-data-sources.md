# Task 01 — Research free data sources for Property Analyzer (GR/CY/PT/ES)

**Agent:** `data-source-researcher`
**Status:** Pending
**Depends on:** none
**Blocks:** task-02

---

## Context

The Property Analyzer team's job is **deep analysis of a single listing**. Before drafting its plan document, we need a credible, current inventory of the **free, public data sources** it would draw on, per country.

Hard scope: Greece, Cyprus, Portugal, Spain. No other countries.
Hard constraint: free / public sources only. Paid providers are out of scope in v1 per master_plan §17 (list them under a separate "Paid (deferred)" subsection if you find them, but do not recommend them).

Read `development/plans/master_plan.md` §3 (constraints) and §17 (out of scope) before starting.

---

## What to deliver

A single research artifact:

`development/research/data-sources-property-analyzer.md`

Structured per the format in your agent definition. Per country, cover at minimum:

1. **Listing portals** — where agents/sellers post (e.g. Spitogatos in GR, Idealista in PT/ES, Bazaraki in CY).
2. **Comparable-sales / transaction data** — historical sale prices if any are public.
3. **Cadastral / land registry** — official parcel & ownership records.
4. **Planning / permits** — zoning, building permits portals.
5. **Property tax / official valuations** — government-assessed values where public.
6. **Photos / floor plans** — typical sources beyond the listing itself.

For each source: URL, coverage, language, access mode, friction, your confidence.

End with:
- A summary section noting the **top 3 highest-confidence sources per country** that the Property Analyzer team should rely on first.
- A list of **gaps** — categories where free coverage is thin and the Property Analyzer will likely hit a wall (so the plan doc can flag them as future infrastructure triggers per master_plan §4.2).
- Research date.

---

## Acceptance criteria

- [ ] File exists at `development/research/data-sources-property-analyzer.md`.
- [ ] All four countries (GR, CY, PT, ES) have their own section.
- [ ] Each country has at least: listing portals + cadastral/registry + comparable-sales subsections.
- [ ] Every source row has a URL, language, access mode, friction, confidence.
- [ ] Paid sources are isolated under a "Paid (deferred — out of scope v1)" subsection if mentioned at all.
- [ ] Top-3 + gaps summary section is present.
- [ ] Research date stated.
- [ ] No source is invented — uncertain entries are flagged Confidence: Low with explicit reason.

---

## Anti-patterns

- Recommending paid providers as primary.
- Including countries other than GR/CY/PT/ES.
- Listing sources without URLs.
- Claiming "comprehensive inventory" — never claim that.

---

## Files this task creates

- `development/research/data-sources-property-analyzer.md`

## Files this task modifies

- None. (Task board status update happens in `README.md` after handoff.)
