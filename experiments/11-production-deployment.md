# Production deployment

Paper location: Section 6.4, page 11. Related discussion: Section 7, pages 11 to 12.

## Scope

Measurements from Alibaba Cloud MaxCompute production clusters, covering all on-demand tenants.

## Stated deployment conditions

- FuxiElastic is deployed in production clusters of Alibaba Cloud MaxCompute and manages all on-demand tenants.
- Tenant-level quota isolation and adaptive MaxQuota are in effect.
- A minimum instance lifetime constraint is applied.
- Elastic provisioning is measured over the past year.

## Reported quantities

Section 6.4 reports:

- SLA for reserved-resource users.
- Quota satisfaction for on-demand users across production clusters.
- ECS acquisition success rate before and after the minimum instance lifetime constraint.
- Number of ECS instances scaled over the past year, and the fraction effectively utilized.
- Average scaling latency before and after FuxiElastic.

The values are in Section 6.4, page 11.