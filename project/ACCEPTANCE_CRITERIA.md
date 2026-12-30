# Acceptance criteria — MTL-SOLO-GEO-063

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Project/status integrity | Audit IDs, status mapping and technology filter. | No duplicate counted project; unknowns visible. |
| T2 — CRS and bounds | Check declared source CRS, coordinates and five plotted points. | Correct geography or explicit rejection. |
| T3 — Spatial assignment | Audit boundary intersection/ambiguous IDs. | Each mapped site assigned once or isolated. |
| T4 — Capacity reconciliation | Independently sum five records and region totals. | Exact to source precision, no zero-filling. |
| T5 — Clean rerun | Re-run from source freeze. | Same counts, MW and rankings. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
