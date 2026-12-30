# Requirements traceability — MTL-SOLO-GEO-063

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Inspect project IDs, solar technology labels, statuses and capacity unit; freeze mapping for operational, consented non-operational and other/unknown. Do not count refused/withdrawn as consented. | D1 | AC1 | T1 plus artefact |
| R2 — Create points only from valid documented coordinates; use correct source CRS then align with boundaries. Inspect a sample and log out-of-region/unmatched points. | D2 | AC2 | T2 plus artefact |
| R3 — Spatially join points to LADs; handle boundary ambiguity without double counting. Aggregate unique projects and known MW by mapped status; keep missing MW separate. | D2 | AC2 | T3 plus artefact |
| R4 — Map project locations and LAD totals. Independently reconcile five site records, all mapped counts and MW sums; rank top three by known consented non-operational MW. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend further review, noting planning data threshold and snapshot limitations; no assumptions about delivery or economic viability. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
