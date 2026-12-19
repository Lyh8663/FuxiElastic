# ECS elastic scaling for the Shuffle process

Paper location: Section 6.2, "ECS Scaling Support for Shuffle Process", Table 7, page 10. Mechanism: Section 4.4.

## Objective

Evaluate the impact of ECS elastic scaling on Shuffle bottlenecks through four scenarios.

## Scenarios

* E1: a single heavy Shuffle workload with 100 CU and no significant bottleneck.
* E2: six concurrent jobs that saturate CU capacity.
* E3: scaling to 600 CU, which removes the compute bottleneck but exposes DFS I/O as the new constraint.
* E4: further applying Local Disk Shuffle (LDS) to elastically expand disk resources and offload Shuffle data to disk-attached ECS instances.

## Metrics

* System condition.
* Bottleneck resource.
* Execution time in seconds.

## Results

Table 7, page 10.