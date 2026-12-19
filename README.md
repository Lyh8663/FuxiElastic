# FuxiElastic: Elastic Resource Management for Large-Scale Multi-Tenant Serverless Computing in Alibaba Cloud

Artifact repository for the NSDI '27 paper of the same title.

## Getting Started Instructions

No installation, hardware, cloud account, or dataset download is required. Open `paper.pdf`. Section 2 describes the platform, Sections 3 to 5 describe the mechanisms, and Section 6 describes the evaluation setup and results. The `experiments/` directory records the setup of each Section 6 experiment, with page references into the paper.

## Detailed Instructions

### Contents

`paper.pdf`: the accepted NSDI '27 version of the paper.

`experiments/`: one document per experiment in Section 6, recording the setup stated in the paper. Each document cites its section, table or figure, and page. Start at [experiments/README.md](experiments/README.md).

### Scope

This repository provides the paper and the experiment configuration documents. It does not include source code, binaries, container images, or production traces. FuxiElastic is deployed inside Alibaba Cloud MaxCompute, and its implementation is proprietary industrial code that we are not licensed to release.

### Measurement environments

- Sections 6.1 to 6.3: a production-grade test cluster of 114 heterogeneous nodes with 5,370 CPU cores and 21 TB of memory, serving tens of thousands of user quotas.
- Section 6.4: Alibaba Cloud MaxCompute production clusters, measured over one year of deployment.

Both environments are internal to Alibaba Cloud. The reported measurements depend on Alibaba's scheduler, ECS control plane, and tenant workload mix, and cannot be regenerated outside those environments.

## Contact

For artifact-related questions, please contact:

- Yuhao Lin: yuhao_lin@whu.edu.cn
- Xianyang Zhao: xianyang.zhaoxiany@alibaba-inc.com
- Zhi Li: zhi.lizhi@alibaba-inc.com