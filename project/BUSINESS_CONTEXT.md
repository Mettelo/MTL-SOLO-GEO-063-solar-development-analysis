# Business case study — Solar Energy Development and Planning Status Analysis

## Client and situation
Regional renewable energy planning officer is the simulated commissioner, not a real engagement or endorsement. A regional officer needs to identify where large solar developments are concentrated and where consented capacity has not been recorded as operational.

## Objective and decision
Which three administrative areas should be reviewed for consented non-operational solar capacity?

## Scope and assumptions
October 2026 REPD snapshot, solar photovoltaic projects in one English region, unique current project records (exclude superseded/revised planning applications), one point-in-polygon join to comparable LADs. Data represent their documented release and coverage; verify actual schema and values. Timebox 10–14 days, one participant, no paid service.

## Questions
1. Where are mapped solar projects concentrated?
2. What recorded MW is operational versus consented non-operational?
3. Which three LADs have greatest recorded consented non-operational MW?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Geocode coverage | Valid spatially assigned solar IDs / scoped solar IDs; account for unknown/unmatched. |
| K2 | Unique project count | Count distinct IDs per status/LAD; reconcile with mapped population. |
| K3 | Known capacity | Sum valid MW per status/LAD; separate missing capacity; exact reconciliation at source precision. |
| K4 | Priority ranking | Top three eligible known consented non-operational MW; traceable site IDs. |

## Limitations
REPD threshold changed over time; no permitting, grid availability, financial return, construction prediction or individual landowner advice.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
