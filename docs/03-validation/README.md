# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Project/status integrity | Audit IDs, status mapping and technology filter. | No duplicate counted project; unknowns visible. |
| T2 — CRS and bounds | Check declared source CRS, coordinates and five plotted points. | Correct geography or explicit rejection. |
| T3 — Spatial assignment | Audit boundary intersection/ambiguous IDs. | Each mapped site assigned once or isolated. |
| T4 — Capacity reconciliation | Independently sum five records and region totals. | Exact to source precision, no zero-filling. |
| T5 — Clean rerun | Re-run from source freeze. | Same counts, MW and rankings. |
