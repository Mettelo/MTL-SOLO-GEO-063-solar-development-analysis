# Project brief — MTL-SOLO-GEO-063

**Solar Energy Development and Planning Status Analysis** | Geospatial Analytics | 10–14 days | Intermediate | Solo

## Commission
A regional officer needs to identify where large solar developments are concentrated and where consented capacity has not been recorded as operational.

Stakeholder: Regional renewable energy planning officer. Decision: Which three administrative areas should be reviewed for consented non-operational solar capacity?

## Scope
October 2026 REPD snapshot, solar photovoltaic projects in one English region, unique current project records (exclude superseded/revised planning applications), one point-in-polygon join to comparable LADs.

## Required questions
1. Where are mapped solar projects concentrated?
2. What recorded MW is operational versus consented non-operational?
3. Which three LADs have greatest recorded consented non-operational MW?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Inspect project IDs, solar technology labels, statuses and capacity unit; freeze mapping for operational, consented non-operational and other/unknown. Do not count refused/withdrawn as consented.
- R2: Create points only from valid documented coordinates; use correct source CRS then align with boundaries. Inspect a sample and log out-of-region/unmatched points.
- R3: Spatially join points to LADs; handle boundary ambiguity without double counting. Aggregate unique projects and known MW by mapped status; keep missing MW separate.
- R4: Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW.
- R5: Recommend further review, noting planning data threshold and snapshot limitations; no assumptions about delivery or economic viability.

## Data
1. **[DESNZ REPD quarterly extract](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract)** — Under Documents choose Renewable Energy Planning Database: October 2026 (CSV, 4.98 MB) or Excel. Inspect coordinate and status fields and notes. Listing is versioned; record exact link.
   - Rights: OGL per https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd ; credit DESNZ and preserve any third-party notices.
2. **[ONS LAD boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download vector boundary; select region by code/official lookup, check CRS. Use England-only analysis.
   - Rights: ONS OGL with OS attribution; https://www.ons.gov.uk/methodology/geography/licences

## Output contract
outputs/solar_sites.gpkg (project_id,status_group,capacity_mw,lad_code,location_valid); outputs/solar_lad_summary.csv: lad_code,status_group,project_count,known_capacity_mw,missing_capacity_count; outputs/solar_map.png.

## Acceptance and handover
- **D1 — Discovery and governance:** scope and source manifest, status mapping
- **D2 — Implementation:** analysis/solar.qgz plus processing instructions or analysis/solar.py
- **D3 — Measured results:** outputs/solar_sites.gpkg, solar_lad_summary.csv, solar_map.png
- **D4 — Validation:** test results and reconcile.csv
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Geocode coverage | Valid spatially assigned solar IDs / scoped solar IDs; account for unknown/unmatched. |
| K2 | Unique project count | Count distinct IDs per status/LAD; reconcile with mapped population. |
| K3 | Known capacity | Sum valid MW per status/LAD; separate missing capacity; exact reconciliation at source precision. |
| K4 | Priority ranking | Top three eligible known consented non-operational MW; traceable site IDs. |

REPD threshold changed over time; no permitting, grid availability, financial return, construction prediction or individual landowner advice.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
