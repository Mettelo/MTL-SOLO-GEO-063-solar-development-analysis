# Practical implementation walkthrough — Solar Energy Development and Planning Status Analysis

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: Yorkshire and The Humber; October 2026 snapshot; solar photovoltaic projects only.

## 2. Acquire actual data
- **[October 2026 REPD CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv)** — Download 4.98 MB publisher-listed file; retain original.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Use boundary layer, verify code matching.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV from catalogue; official LAD region membership.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Open CSV in LibreOffice/pandas, inspect unique technology/status values, reference ID, capacity unit and coordinate column names. Choose solar photovoltaic exactly as labelled; create `config/status_mapping.csv` mapping every observed status to operational/consented non-operational/other/unknown. Exclude superseded/revised applications, duplicates and non-active predecessor records from capacity aggregation if identifiable; retain exception counts. If linkage unclear, report ambiguity instead of double counting.

### Step 2
Use the ONS lookup to identify region LADs. QGIS > Add Delimited Text Layer: X=easting, Y=northing only if the REPD coordinate documentation establishes British National Grid; otherwise assign documented CRS, never guess. Check points visually and reject missing/zero/invalid coordinates with reasons.

### Step 3
Use Reproject layer to match boundary CRS, then Join attributes by location (point within polygon); inspect unmatched or multi-match records; for on-boundary ambiguity isolate, never assign twice. Filter mapped LAD codes to region. Keep separate location and capacity exclusions.

### Step 4
Aggregate unique project IDs and known numeric MW by LAD/status. Sum only verified comparable MW; retain missing MW count. Export CSV and make point map by status with LAD summary visual (chart or colour). Inspect five raw projects and totals; ranking by known consented non-operational capacity.

### Step 5
Save `analysis/solar.qgz` or script and source/status mapping; annotate map with period, scope, units, exclusions. If geographic assignment conflicts with published site LAD, investigate; do not silently overwrite.


## 4. Completion checkpoint

A solar project with confirmed source coordinates plots in a plausible location; status and capacity units are mapped and the site ID is retained.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
