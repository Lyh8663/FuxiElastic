# AutoScale versus Prepaid-based schemes

Paper location: Section 6.1, "Exploring the Advantages of AutoScale", Figure 9, page 9. Mechanism: Section 3.3.

## Objective

Compare AutoScale with Prepaid-based schemes under three configurations, using quota utilization and cost as metrics.

## Configurations compared

* Pure Prepaid: 100 CU.
* Prepaid+Adhoc: 50 CU plus up to 50 CU on-demand.
* Prepaid+AutoScale: 50 CU plus a 50 CU elastic upper bound.

All schemes provide identical end-to-end execution time and request fulfillment.

## Workloads

Three workloads, each 60 minutes long:

* HighLoad: 80 to 120 CU.
* PeriodicLoad: 45 to 50 CU and 95 to 100 CU, alternating every 10 minutes.
* RandomLoad: 0 to 100 CU.

## Cost model

Normalized unit costs:

* Postpaid: 1.
* Adhoc: 1.512.
* AutoScale: 1.728.

## Metrics

Quota utilization and cost, reported per workload in Figure 9.

## Results

Figure 9, page 9.