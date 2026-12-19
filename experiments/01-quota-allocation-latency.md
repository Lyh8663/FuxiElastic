# Quota allocation time overhead

Paper location: Section 6.1, "Time Efficiency of Quota Allocation", Table 2, page 9. Mechanism: Section 3.1.

## Objective

Compare the per-allocation overhead of FuxiElastic's red-black tree based algorithm against progressive filling and Volcano-like algorithms across quota scales.

## Setup

* Environment: the test cluster described in [00-test-cluster.md](00-test-cluster.md).
* Methods compared: progressive filling, Volcano-like, red-black tree.
* Progressive filling iteratively allocates equal increments to unsatisfied quotas.
* Volcano-like algorithms implement Dominant Resource Fairness (DRF).
* Quota scales: 10, 100, 1,000, 10,000, and 100,000.
* The paper states that quota reallocation is triggered by demand or capacity changes.

## Metric

Quota allocation time overhead per allocation, reported in Table 2 for each method at each quota scale.

## Results

Table 2, page 9.