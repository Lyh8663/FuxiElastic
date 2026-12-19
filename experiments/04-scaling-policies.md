# Scaling policies in a resource-constrained scenario

Paper location: Section 6.2, "Real-time Scaling and Request Smoothing", Table 4, page 10. Mechanism: Sections 4.1 and 4.3.

## Objective

Evaluate real-time scaling and request smoothing in a resource-constrained scenario, measuring Prepaid service guarantees and overall resource utilization.

## Policies

The evaluation text names four policies:

* No scaling.
* Manual scaling.
* Real-time scaling without smoothing.
* Real-time scaling with smoothing.

Table 4 lists three strategies: w/o Scaling, Manual Scaling, and Real-time Scaling.

## Workload

* Resource-constrained scenario.
* Long-running Postpaid jobs nearly saturate the cluster.
* Prepaid users then issue 100 CU requests lasting 1,200 seconds.

## Metrics

* Request fulfillment.
* Resource cost, in cu\*h.
* ECS utilization.

## Results

Table 4, page 10.