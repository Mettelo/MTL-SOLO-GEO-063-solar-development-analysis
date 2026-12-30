# Data acquisition — MTL-SOLO-GEO-063

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate. **New to geospatial data?** Follow the [beginner walkthrough](DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) in order: required files, publisher download actions, extraction, QGIS import and checks.


1. **[DESNZ REPD quarterly extract](https://www.gov.uk/government/publications/renewable-energy-planning-database-quarterly-extract)** — Under Documents choose Renewable Energy Planning Database: October 2026 (CSV, 4.98 MB) or Excel. Inspect coordinate and status fields and notes. Listing is versioned; record exact link.
   - Rights: OGL per https://www.data.gov.uk/dataset/a5b0ed13-c960-49ce-b1f6-3a6bbe0db1b7/repd ; credit DESNZ and preserve any third-party notices.
2. **[ONS LAD boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download vector boundary; select region by code/official lookup, check CRS. Use England-only analysis.
   - Rights: ONS OGL with OS attribution; https://www.ons.gov.uk/methodology/geography/licences

## Data grain and expected fields
Project/reference ID, technology, development status, installed capacity (MW), coordinate fields (verify CRS from provider notes), LAD geometry/code; flag unknown capacity or location.

October 2026 REPD snapshot, solar photovoltaic projects in one English region, unique current project records (exclude superseded/revised planning applications), one point-in-polygon join to comparable LADs.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[October 2026 REPD CSV](https://assets.publishing.service.gov.uk/media/6af42ff0a4004bdbe54e54a5/REPD_Publication_Q3_2026.csv)** — Download 4.98 MB publisher-listed file; retain original.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Use boundary layer, verify code matching.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV from catalogue; official LAD region membership.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
