# Curation guide

- Discovery: Wikidata (CC0) for candidates; Wikipedia for research leads.
- Verification: SEC EDGAR filings (8-Ks, former names, SIC), company
  releases, regulator records. SEC is the verification layer, not discovery.
- Every event: >=1 source. `verified` = primary/authoritative source.
  Otherwise `reported`. Conflicting accounts: `disputed`, note both.
- Date precision is explicit; circa beats a fabricated exact date.
- Brand vs company: if the brand identity persists across owners
  (e.g. Sepura, EF Johnson), it is its own entity/lane.
- Cross-segment entities (Icom, Garmin, JVCKENWOOD): one entity, multiple
  segment tags; the tree filters by segment.
- Scope boundaries: see `docs/radio-industry-scope.md`. Out: carriers
  (future telecom tree), dealers/integrators, component vendors unless they
  became OEMs.
- Ingestion tools under `tools/` may only propose candidates into a review
  queue. Nothing scraped publishes unverified.
