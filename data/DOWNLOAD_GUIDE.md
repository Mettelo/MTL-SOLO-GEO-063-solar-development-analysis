# Download and access guide — MTL-SOLO-GEO-063-solar-development-analysis

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

REPD CSV is the core table, not the national raster or raw planning records. Filter solar projects and status/date as specified; verify project identifier and MW units. Download boundary GPKG and use lookup only if region not present. ArcGIS export link derived from verified ONS item ID. Inspect five records, missing coordinates and matched LAD codes.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [REPD Q3 2026 CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv) | File, export or API endpoint |
| 2 | [REPD publisher](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract) | File, export or API endpoint |
| 3 | [Data.gov.uk alternative catalogue](https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd) | Navigation / alternative |
| 4 | [LAD boundary GPKG](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0) | File, export or API endpoint |
| 5 | [LAD-region lookup CSV export](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/1c17a07ff8fc44218883049f0afa3de1/csv?layers=0) | File, export or API endpoint |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## Beginner walkthrough — get the exact data into QGIS

### Common download and opening steps (no coding required)

1. Install [QGIS LTR](https://qgis.org/download/) if not already installed. On your computer, open your project folder and create `data/raw/` and `data/processed/` if they do not exist. The filenames below are suggested local names, not guaranteed publisher filenames; record original name and edition in the [source manifest](metadata/SOURCE_MANIFEST.md).
2. Click the first route for **each required input**. When it opens a ZIP, save it, then right-click → Extract All (Windows) or double-click the ZIP (macOS). For a Shapefile, keep the .shp, .shx, .dbf and .prj files together in the extracted folder. Never try to open a ZIP as a CSV.
3. QGIS → Layer → Add Layer → Add Vector Layer → File → Browse to the .gpkg (or .shp) → Add. Where a GeoPackage contains several layers, choose those identified below. Right-click a layer → Open Attribute Table to confirm it has records.
4. For a feature-service fallback: QGIS → Data Source Manager → ArcGIS REST Server (called ArcGIS Feature Server in some versions) → New → paste the service URL → OK → Connect → choose the listed feature layer → Add. Right-click layer → Export → Save Features As → GeoPackage. Select or filter study-area features before exporting where feasible; tick Save only selected features if you made a selection. If the service is inaccessible, return to the catalogue route; do not use a map screenshot or tile as analytical geometry.
5. If the direct file opens an HTML error or is empty, use the alternative route beside it. For a CSV that opens as text in the browser, save the actual CSV, not a web page. If national files are large, use offered local-area downloads, or filter and save a local subset in QGIS; national downloads may still be necessary depending on the source. Do not upload bulk source data to GitHub unless the licence allows it and Mettelo has approved redistribution.

**Required inputs (two downloads plus region lookup if needed):**

| Input | Exact route and file choice | Suggested local name |
|---|---|---|
| October 2026 REPD snapshot | [Direct CSV (Q3 2026)](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv) → if unavailable use [DESNZ publication](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract), Documents → October 2026 CSV (or same-release Excel); [data.gov.uk catalogue](https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd) is another route to the publisher. Read the explanatory notes. | `data/raw/repd_2026_q3.csv` (or original XLSX) |
| LAD polygons | [LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0) → if unavailable, open the [ONS LAD catalogue](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc), follow the ONS portal resource, choose Download → GeoPackage (or Shapefile as a ZIP). Keep the December 2025 BGC edition, unless an official matching geography vintage is required. | `data/raw/lad_2025.gpkg` |
| LAD-to-region membership (required if the boundary lacks reliable region membership) | [LAD-to-region CSV](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/1c17a07ff8fc44218883049f0afa3de1/csv?layers=0) → if unavailable, open the [ONS lookup catalogue](https://www.data.gov.uk/dataset/c1d7290e-c00c-411d-a499-32e222b7bb59/local-authority-district-to-region-april-2025-lookup-in-en-v21), follow the ONS resource and choose Download → CSV. Use the matching LAD vintage and verify actual code fields. | `data/raw/lad_region_lookup.csv` |

**What to do in QGIS before analysis**

1. Open REPD in a spreadsheet, identify solar photovoltaic projects, project identifier, status, capacity unit and coordinate columns; retain raw data unchanged. Export a working CSV with valid known coordinates and keep rejected or missing coordinates separately.
2. Load the boundary vector layer and determine the LAD codes for Yorkshire and The Humber from official region membership. In Layer → Add Layer → Add Delimited Text Layer, set X and Y to the documented coordinate columns. If the source documentation says British National Grid eastings/northings, set EPSG:27700; if it documents another CRS, use that CRS instead. Never assign a CRS simply to make a map appear.
3. Reproject the point layer to the boundary CRS and use Processing Toolbox → Join attributes by location (point within polygon). Check that each accepted point matches at most one LAD; retain zero-match/boundary exceptions and identify the chosen region.
4. Data check: compare five point records to the raw file, including project ID, status, capacity and plausible geographic position; confirm the measured capacity unit and record missing coordinates. Continue with the [getting-started instructions](../project/GETTING_STARTED.md) for status mapping and aggregation.

**Before moving on:** check off every required input in the [source manifest](metadata/SOURCE_MANIFEST.md), including acquisition route, source vintage, file size, attribution and the first successful data check. For menu help see the [QGIS training manual](https://docs.qgis.org/latest/en/docs/training_manual/) and [join tool reference](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeneral.html). These routes are publisher-listed or official export/service routes; this guide does not claim that each binary download has been tested. If all official routes fail, stop and report the exact link, error and file needed to Mettelo rather than choosing unrelated data.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
