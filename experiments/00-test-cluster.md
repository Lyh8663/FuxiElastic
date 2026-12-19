# Evaluation environment

Paper location: Section 6 preamble, page 9. Sections 6.1 to 6.3 use the test cluster below. Section 6.4 reports production deployment measurements.

## Test cluster

* Production-grade test cluster.
* 114 heterogeneous nodes.
* 5,370 CPU cores.
* 21 TB of memory.
* Tens of thousands of user quotas.

This environment was chosen to protect tenant business information and to avoid interference between experimental and production environments.

## Platform context

* Alibaba Cloud MaxCompute processes tens of millions of jobs every day.
* Its scheduler manages more than 150,000 compute nodes and provisions over 17 million CPU cores.

## Production clusters

Section 6.4 reports measurements from Alibaba Cloud MaxCompute production clusters over one year of deployment.

Section 6.2 additionally reports request smoothing results from two production clusters named Shanghai-A and Shenzhen-B.