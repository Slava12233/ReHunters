# Task 01 — Research free data sources for Market Scanner (GR/CY/PT/ES)

**Agent:** `data-source-researcher`
**Status:** Pending
**Depends on:** none
**Blocks:** task-02

---

## Context

The Market Scanner team's job is **breadth-not-depth**: scan listing portals across the four target countries continuously (in v1: when manually invoked, per master_plan §4.4), surface promising new listings, deduplicate against what's already known, and route candidates to the meta-team for routing to Team 1 (Property Analyzer).

This is a different consumption pattern than Team 1's. Team 1 needs sources for **deep single-listing fetches with comparables**. Team 2 needs sources optimized for **list-page scanning at scale**: pagination, recency filters, "new today" or "price-reduced" feeds, change-detection between scans.

A lot of overlap with the doc-01 inventory is fine — same portals, different access pattern. But the analysis dimensions are different.

Hard scope: Greece, Cyprus, Portugal, Spain. No other countries.
Hard constraint: free / public sources only. Paid providers are out of scope in v1 per master_plan §17.

**Required reading before starting:**
- `development/plans/master_plan.md` §3 (constraints), §17 (out of scope), §12 (Team 2 mission as stated in the constitution)
- `development/FounderDesicions/Desicion-task-5.md` — constitutional supplement; treat as binding
- `development/research/data-sources-property-analyzer.md` — for overlap awareness; cite where Team 2 can reuse Team 1's sources, and where Team 2's needs diverge
- `development/plans/01-property-analyzer.md` v0.2 §8 — for the source-cataloguing pattern this task should mirror

---

## What to deliver

A single research artifact:

`development/research/data-sources-market-scanner.md`

Structured per the `data-source-researcher` agent definition, but with these Market-Scanner-specific dimensions added per source:

- **List-page accessibility** — can the source be paginated? Does it expose a "new this week" filter, an RSS / Atom feed, an XML sitemap, or a JSON API endpoint that lists recent listings?
- **Recency / change-detection** — does the source expose listing-modified timestamps? Removed-listing signals (404 on previously-seen URLs) usable for "sold/withdrawn" inference?
- **Anti-bot posture for repeated scans** — different from one-off fetch friction. Does the portal rate-limit aggressively? Block known scraping patterns? Use Cloudflare / DataDome / Akamai bot management?
- **Volume estimate** — order-of-magnitude listings per country (so the team can size scan cadence vs. coverage trade-offs).

Per country, cover at minimum:

1. **Listing portals** — Spitogatos / XE.gr (GR), Bazaraki / Tospitimou (CY), Idealista PT / Imovirtual / Casa SAPO (PT), Idealista ES / Fotocasa / Habitaclia (ES), and any others worth listing.
2. **Aggregators / cross-portal feeds** — services that aggregate multiple portals (often paid; flag as such).
3. **New-listing signals** — RSS feeds, "novedades" pages, sitemap.xml, public APIs.
4. **Off-market / niche channels** — auction sites (FNAC.PT, Subastas.com, etc.), bank-owned property listings (REOs), municipal property auctions.
5. **Macro signals useful at the scan tier** — Bank of Greece RPPI, INE PT/ES indices, etc. — for "is this listing priced sensibly relative to current market?" snap checks during scanning (the deeper analysis stays at Team 1).

For each source: URL, coverage, language, access mode, friction (general + anti-bot), volume estimate, your confidence.

End with:

- A summary section noting the **top 3 highest-confidence list-page sources per country** the Market Scanner should rely on first.
- A list of **gaps and infrastructure triggers** specific to scanning at scale (rate limits forcing slower cadence, anti-bot measures forcing credentialed/proxied access, portals lacking recency signals forcing full re-scans).
- A list of **overlap-vs-divergence** vs the Property Analyzer source inventory — where the same source is used differently.
- Research date.

---

## Acceptance criteria

- [ ] File exists at `development/research/data-sources-market-scanner.md`.
- [ ] All four countries (GR, CY, PT, ES) have their own section.
- [ ] Each country covers at minimum: listing portals + new-listing signals + off-market channels.
- [ ] Every source row has URL, language, access mode, friction (general + anti-bot), volume estimate, confidence.
- [ ] Paid sources isolated under a "Paid (deferred — out of scope v1)" subsection if mentioned.
- [ ] Top-3 + gaps + overlap-vs-Team-1 sections present.
- [ ] Research date stated.
- [ ] No source is invented — uncertain entries flagged Confidence: Low with explicit reason.
- [ ] Decisions-file constraints respected (no paid providers as primary, no countries beyond GR/CY/PT/ES).

---

## Anti-patterns

- Recommending paid aggregators as primary even though they'd "make scanning easy."
- Assuming credentialed-fetch / anti-bot bypass infrastructure — that's a build-on-demand trigger per OQ #3 closure, not a baseline.
- Listing the same sources as doc 01 without analyzing the *scanning* dimension on each.
- Claiming "comprehensive inventory" — never claim that.

---

## Files this task creates

- `development/research/data-sources-market-scanner.md`

## Files this task modifies

- None. (Task board status update happens in `README.md` after handoff.)
