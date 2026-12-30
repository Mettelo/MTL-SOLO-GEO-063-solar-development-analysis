# Getting started — Solar Energy Development and Planning Status Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS or Python/GeoPandas, pandas; no paid geocoding. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html> · <https://docs.qgis.org/latest/en/docs/training_manual/>.

## First session (30–90 minutes excluding downloads/install)

**Before downloading:** use the [beginner data-to-QGIS walkthrough](../data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) for exact required datasets, fallback routes, formats, file locations and opening steps.

1. **[DESNZ REPD quarterly extract](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract)** — Under Documents choose Renewable Energy Planning Database: October 2026 (CSV, 4.98 MB) or Excel. Inspect coordinate and status fields and notes. Listing is versioned; record exact link.
   - Rights: OGL per https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd ; credit DESNZ and preserve any third-party notices.
2. **[ONS LAD boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download vector boundary; select region by code/official lookup, check CRS. Use England-only analysis.
   - Rights: ONS OGL with OS attribution; https://www.ons.gov.uk/methodology/geography/licences

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open the CSV, find a real solar record and verify the coordinate definition and capacity unit before plotting.

### Direct access and exact file selection

- **[October 2026 REPD CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv)** — Download 4.98 MB publisher-listed file; retain original.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Use boundary layer, verify code matching.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV from catalogue; official LAD region membership.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: Yorkshire and The Humber; October 2026 snapshot; solar photovoltaic projects only.

### First five practical steps
1. Open CSV in LibreOffice/pandas, inspect unique technology/status values, reference ID, capacity unit and coordinate column names. Choose solar photovoltaic exactly as labelled; create `config/status_mapping.csv` mapping every observed status to operational/consented non-operational/other/unknown. Exclude superseded/revised applications, duplicates and non-active predecessor records from capacity aggregation if identifiable; retain exception counts. If linkage unclear, report ambiguity instead of double counting.
2. Use the ONS lookup to identify region LADs. QGIS > Add Delimited Text Layer: X=easting, Y=northing only if the REPD coordinate documentation establishes British National Grid; otherwise assign documented CRS, never guess. Check points visually and reject missing/zero/invalid coordinates with reasons.
3. Use Reproject layer to match boundary CRS, then Join attributes by location (point within polygon); inspect unmatched or multi-match records; for on-boundary ambiguity isolate, never assign twice. Filter mapped LAD codes to region. Keep separate location and capacity exclusions.
4. Aggregate unique project IDs and known numeric MW by LAD/status. Sum only verified comparable MW; retain missing MW count. Export CSV and make point map by status with LAD summary visual (chart or colour). Inspect five raw projects and totals; ranking by known consented non-operational capacity.
5. Save `analysis/solar.qgz` or script and source/status mapping; annotate map with period, scope, units, exclusions. If geographic assignment conflicts with published site LAD, investigate; do not silently overwrite.

**Stop-and-check:** A solar project with confirmed source coordinates plots in a plausible location; status and capacity units are mapped and the site ID is retained.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Inspect project IDs, solar technology labels, statuses and capacity unit; freeze mapping for operational, consented non-operational and other/unknown. Do not count refused/withdrawn as consented.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze October 2026 REPD snapshot, solar photovoltaic projects in one English region, unique current project records (exclude superseded/revised planning applications), one point-in-polygon join to comparable LADs. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. Where are mapped solar projects concentrated?
2. What recorded MW is operational versus consented non-operational?
3. Which three LADs have greatest recorded consented non-operational MW?

## Days 2–5 — Build

Create points only from valid documented coordinates; use correct source CRS then align with boundaries. Inspect a sample and log out-of-region/unmatched points.

Spatially join points to LADs; handle boundary ambiguity without double counting. Aggregate unique projects and known MW by mapped status; keep missing MW separate.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/solar_sites.gpkg (project_id,status_group,capacity_mw,lad_code,location_valid); outputs/solar_lad_summary.csv: lad_code,status_group,project_count,known_capacity_mw,missing_capacity_count; outputs/solar_map.png.

## Days 5–8 — Validate

Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Project/status integrity | Audit IDs, status mapping and technology filter. | No duplicate counted project; unknowns visible. |
| T2 — CRS and bounds | Check declared source CRS, coordinates and five plotted points. | Correct geography or explicit rejection. |
| T3 — Spatial assignment | Audit boundary intersection/ambiguous IDs. | Each mapped site assigned once or isolated. |
| T4 — Capacity reconciliation | Independently sum five records and region totals. | Exact to source precision, no zero-filling. |
| T5 — Clean rerun | Re-run from source freeze. | Same counts, MW and rankings. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Geocode coverage | Valid spatially assigned solar IDs / scoped solar IDs; account for unknown/unmatched. |
| K2 | Unique project count | Count distinct IDs per status/LAD; reconcile with mapped population. |
| K3 | Known capacity | Sum valid MW per status/LAD; separate missing capacity; exact reconciliation at source precision. |
| K4 | Priority ranking | Top three eligible known consented non-operational MW; traceable site IDs. |

## Final days — Handover

Recommend further review, noting planning data threshold and snapshot limitations; no assumptions about delivery or economic viability.

- **D1 — Discovery and governance:** scope and source manifest, status mapping
- **D2 — Implementation:** analysis/solar.qgz plus processing instructions or analysis/solar.py
- **D3 — Measured results:** outputs/solar_sites.gpkg, solar_lad_summary.csv, solar_map.png
- **D4 — Validation:** test results and reconcile.csv
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 10–14 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. REPD threshold changed over time; no permitting, grid availability, financial return, construction prediction or individual landowner advice.

**Interpretation example (not project results):** Illustrative: three consented projects 8, 12 and unknown MW = 20 known MW, one missing capacity, not total guaranteed potential.
