# Adaptive MaxQuota recommendation versus static policies

Paper location: Section 6.1, "Adaptive MaxQuota Recommendation", Table 3, pages 9 to 10. Mechanism: Section 3.2.

## Objective

Evaluate adaptive MaxQuota recommendation under four mixed Prepaid/Postpaid scenarios against static MaxQuota policies.

## Scenarios

- Periodic-Fluctuation: periodic Postpaid demand variation within 500 to 1000 CU.
- Large-Long-Running: large requests with long execution times.
- Stable-Low-Peaks: stable demand with noticeable low peaks.
- Stable-High-Peaks: stable demand with occasional high peaks.

## Static policies compared

- Fixed 300 CU.
- Fixed 2000 CU.
- 7-day average demand.
- 7-day peak demand, defined as the third-highest value.

Table 3 pairs each scenario with one static policy and the adaptive scheme.

## Metrics

- RU: cluster resource utilization.
- RF: request fulfillment.

## Results

Table 3, pages 9 to 10.