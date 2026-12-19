# Cluster-level failure compensation

Paper location: Section 6.3, "Cluster-level Failure Compensation", Table 8, page 11. Mechanism: Section 5.3.

## Objective

Evaluate cluster-level failure compensation under four conditions and two resource scenarios.

## Setup

- Failure duration: 10 minutes.
- Users continuously submit jobs under a 1,500 second deadline.
- Conditions compared: No Failure, No Compensation, and compensated failure with 1-minute and 5-minute supply durations.
- Resource scenarios in Table 8: Normal and Constrained.

## Metric

Task end-to-end completion time. Table 8 marks whether each task completes before the deadline.

## Results

Table 8, page 11.