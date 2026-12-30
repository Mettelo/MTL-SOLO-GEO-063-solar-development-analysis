# Local build and reproducibility

QGIS or Python/GeoPandas, pandas; no paid geocoding.

1. **Explore and scope:** Inspect project IDs, solar technology labels, statuses and capacity unit; freeze mapping for operational, consented non-operational and other/unknown. Do not count refused/withdrawn as consented.
2. **Prepare data:** Create points only from valid documented coordinates; use correct source CRS then align with boundaries. Inspect a sample and log out-of-region/unmatched points.
3. **Build and analyse:** Spatially join points to LADs; handle boundary ambiguity without double counting. Aggregate unique projects and known MW by mapped status; keep missing MW separate.
4. **Evaluate and validate:** Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW.
5. **Recommend and hand over:** Recommend further review, noting planning data threshold and snapshot limitations; no assumptions about delivery or economic viability.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/solar_sites.gpkg (project_id,status_group,capacity_mw,lad_code,location_valid); outputs/solar_lad_summary.csv: lad_code,status_group,project_count,known_capacity_mw,missing_capacity_count; outputs/solar_map.png.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
