# Task 01 — Research free macro data sources for Macro Researcher (GR/CY/PT/ES)

**Agent:** `data-source-researcher`
**Status:** Pending
**Depends on:** none
**Blocks:** task-02

---

## Context

Team 3 (Macro Researcher) maintains **country/region/city/neighborhood macro theses** across the four target countries. Inputs are macro-level: house price indices, rental yields, demographics, employment, tourism flows, regulatory/policy context. Outputs are *narrative* — Obsidian notes in `vault/20-markets/` and `vault/30-neighborhoods/` consumed by Teams 1 and 4 and the meta-team.

This is a **different consumption pattern** than docs 01 and 02:
- Doc 01 needed sources for deep single-listing pulls + comparables.
- Doc 02 needed sources for fast list-page scanning at scale.
- Doc 03 needs sources for **authoritative macro indicators with citation-grade provenance** — usually published by national statistics offices, central banks, EU bodies. Latency / release-cadence matters; per-property granularity does not.

Hard scope: GR / CY / PT / ES. No other countries.
Hard constraint: free / public sources only. Paid macro data (Confidencial Imobiliário full data, etc.) goes under "Paid (deferred — out of scope v1)" subsection only.

**Required reading:**
- `development/plans/master_plan.md` §3 (constraints), §17 (out of scope), §12 (Team 3 mission)
- `development/FounderDesicions/Desicion-task-5.md` — binding
- `development/FounderDesicions/Desicion-task-9.md` — binding
- `development/research/data-sources-property-analyzer.md` — for overlap; doc 01 §8 already lists Bank of Greece RPPI, INE PT/ES indices, CYSTAT/CBC as macro sources for per-listing context. Doc 03 needs to *go deeper* on these and add the demographic / employment / tourism layer.
- `development/research/data-sources-market-scanner.md` — for context on what Team 2 sees at the listing level
- `development/plans/01-property-analyzer.md` v0.2 §8 + `development/plans/02-market-scanner.md` v0.2 §8 — for the source-cataloguing pattern this task should mirror

---

## What to deliver

`development/research/data-sources-macro-researcher.md`

Structured per the `data-source-researcher` agent definition, with these macro-specific dimensions per source:

- **Release cadence** — monthly / quarterly / annual / ad-hoc
- **Latency** — how stale is "current"? E.g. "Q1 GDP released ~70 days after quarter end"
- **Series coverage horizon** — when does the data series start? When does it end? Are there structural breaks (methodology changes)?
- **Granularity** — national / NUTS-2 region / NUTS-3 region / municipality / neighborhood
- **Format** — JSON API / SDMX / CSV / Excel / PDF only / HTML scrape
- **Multi-country comparability** — Eurostat-harmonised vs national-only

Per country, cover at minimum:

1. **Central bank housing reports** — Bank of Greece, CBC (Cyprus), Banco de Portugal, Banco de España. Look for housing market reviews, residential property price indices (RPPIs), credit conditions.
2. **National statistics offices' real-estate pages** — ELSTAT (GR), CYSTAT (CY), INE PT, INE ES. House price indices, building permits, construction stats, vacancy.
3. **Demographic data** — population by region, age structure, migration flows, household formation. Critical for understanding rental demand.
4. **Employment / income data** — unemployment by region, average wages, median household income. Drives ability-to-pay.
5. **Tourism flows** — overnight stays, arrivals, seasonality. Critical for short-term-rental yield estimates in coastal / urban-core areas.
6. **Regulatory / policy context** — golden visa rules, tax regimes (ENFIA, IMI, IBI, immovable property tax CY), short-term rental regulations, foreign-buyer restrictions. Often published by ministry portals or tax authorities.

Cross-country / EU-level:

7. **Eurostat housing** — harmonised HPIs, housing cost burden, urban-rural breakdowns.
8. **ECB** — Statistical Data Warehouse, housing market sections.
9. **OECD** — affordability ratios, supply elasticity (less authoritative than national but useful for cross-country comparison).
10. **IMF Article IV reports** — country-specific housing market commentary, usually annually.

For each source: URL, coverage, language, access mode, release cadence, latency, granularity, format, multi-country comparability, your confidence.

End with:

- **Top 3 highest-confidence sources per country** the Macro Researcher should rely on first.
- **Top 3 cross-country sources** for harmonised comparison.
- **Gaps and limitations** — categories where free macro coverage is thin (e.g. neighborhood-level price data is rare; per-municipality permit data is patchy in Spain; Greek cadastre fragmentation limits some series).
- **Overlap-vs-divergence vs docs 01/02 source inventories.**
- Research date.

---

## Acceptance criteria

- [ ] File exists at `development/research/data-sources-macro-researcher.md`.
- [ ] All four countries (GR, CY, PT, ES) have their own section.
- [ ] Each country covers at minimum: central bank + national stats office + demographic + employment + tourism + regulatory.
- [ ] Cross-country / EU-level section exists (Eurostat, ECB, OECD, IMF).
- [ ] Every source row has URL, language, access mode, release cadence, latency, granularity, format, comparability, confidence.
- [ ] Paid sources isolated under "Paid (deferred — out of scope v1)" subsection if mentioned.
- [ ] Top-3 + cross-country + gaps + overlap-vs-prior-docs sections present.
- [ ] Research date stated.
- [ ] No source invented — uncertain entries flagged Confidence: Low with explicit reason.
- [ ] Both decisions files' constraints respected (no paid as primary, no countries beyond GR/CY/PT/ES).

---

## Anti-patterns

- Recommending paid providers (Confidencial Imobiliário, Idealista Data, RealAdvisor, etc.) as primary.
- Listing OECD or IMF as a *primary* source for any country — they aggregate national data and lag it; they're a comparison tool, not a primary feed.
- Treating Eurostat as authoritative for fine granularity — Eurostat harmonises, which means it loses national detail. Use it for comparison, not for "what's actually happening in Lisbon Q3."
- Listing the same sources as docs 01/02 without analyzing the *macro* dimension — release cadence, latency, multi-country comparability matter more than per-property coverage here.
- Claiming "comprehensive inventory" — never claim that.

---

## Files this task creates

- `development/research/data-sources-macro-researcher.md`

## Files this task modifies

- None.
