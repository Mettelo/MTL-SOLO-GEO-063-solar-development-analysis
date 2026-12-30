# Solar Energy Development and Planning Status Analysis

**MTL-SOLO-GEO-063 · Mettelo Solo Project · Geospatial Analytics · Intermediate · 10–14 days · One participant**

## 1. What you are building

A regional officer needs to identify where large solar developments are concentrated and where consented capacity has not been recorded as operational.

**Stakeholder:** Regional renewable energy planning officer (simulated professional assignment).

**Business decision:** Which three administrative areas should be reviewed for consented non-operational solar capacity?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check. For a first-time QGIS user, follow the [beginner walkthrough](data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis).

- [REPD Q3 2026 CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv)
- [REPD publisher](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract)



1. **[DESNZ REPD quarterly extract](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract)** — Under Documents choose Renewable Energy Planning Database: October 2026 (CSV, 4.98 MB) or Excel. Inspect coordinate and status fields and notes. Listing is versioned; record exact link.
   - Rights: OGL per https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd ; credit DESNZ and preserve any third-party notices.
2. **[ONS LAD boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download vector boundary; select region by code/official lookup, check CRS. Use England-only analysis.
   - Rights: ONS OGL with OS attribution; https://www.ons.gov.uk/methodology/geography/licences

### Direct access and exact file selection

- **[October 2026 REPD CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv)** — Download 4.98 MB publisher-listed file; retain original.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Use boundary layer, verify code matching.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV from catalogue; official LAD region membership.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** Project/reference ID, technology, development status, installed capacity (MW), coordinate fields (verify CRS from provider notes), LAD geometry/code; flag unknown capacity or location.

**Scope:** October 2026 REPD snapshot, solar photovoltaic projects in one English region, unique current project records (exclude superseded/revised planning applications), one point-in-polygon join to comparable LADs.

**First checkpoint:** Open the CSV, find a real solar record and verify the coordinate definition and capacity unit before plotting.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. Where are mapped solar projects concentrated?
2. What recorded MW is operational versus consented non-operational?
3. Which three LADs have greatest recorded consented non-operational MW?

## 4. How to complete the project

1. **Explore and scope:** Inspect project IDs, solar technology labels, statuses and capacity unit; freeze mapping for operational, consented non-operational and other/unknown. Do not count refused/withdrawn as consented.
2. **Prepare data:** Create points only from valid documented coordinates; use correct source CRS then align with boundaries. Inspect a sample and log out-of-region/unmatched points.
3. **Build and analyse:** Spatially join points to LADs; handle boundary ambiguity without double counting. Aggregate unique projects and known MW by mapped status; keep missing MW separate.
4. **Evaluate and validate:** Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW.
5. **Recommend and hand over:** Recommend further review, noting planning data threshold and snapshot limitations; no assumptions about delivery or economic viability.

**Recommended path:** Default: Yorkshire and The Humber; October 2026 snapshot; solar photovoltaic projects only.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** A solar project with confirmed source coordinates plots in a plausible location; status and capacity units are mapped and the site ID is retained.

**Tools:** QGIS or Python/GeoPandas, pandas; no paid geocoding.

**Learning resources:** <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html> · <https://docs.qgis.org/latest/en/docs/training_manual/>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** scope and source manifest, status mapping
- **D2 — Implementation:** analysis/solar.qgz plus processing instructions or analysis/solar.py
- **D3 — Measured results:** outputs/solar_sites.gpkg, solar_lad_summary.csv, solar_map.png
- **D4 — Validation:** test results and reconcile.csv
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Geocode coverage | Valid spatially assigned solar IDs / scoped solar IDs; account for unknown/unmatched. |
| K2 | Unique project count | Count distinct IDs per status/LAD; reconcile with mapped population. |
| K3 | Known capacity | Sum valid MW per status/LAD; separate missing capacity; exact reconciliation at source precision. |
| K4 | Priority ranking | Top three eligible known consented non-operational MW; traceable site IDs. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: three consented projects 8, 12 and unknown MW = 20 known MW, one missing capacity, not total guaranteed potential.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-GEO-063-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** REPD threshold changed over time; no permitting, grid availability, financial return, construction prediction or individual landowner advice.

---
**Mettelo — Built for What’s Next**
