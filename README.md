# GPU CONNECT

**Status: Design stage. Code in development.**

GPU CONNECT is a planned open-source layer that links GPU telemetry, job records, software environments, and data provenance into a single, verifiable **reproducibility bundle** for each GPU run.

It is developed by **Dynamic Artificial Intelligence Laboratories Inc (DAIL)**, a 501(c)(3) nonprofit research organization in Louisville, Kentucky.

## The Problem

Scientific AI and simulation work increasingly runs on shared and cloud GPUs, but it is often hard to prove afterward exactly how a result was produced. GPU performance data, job records, environments, and input data usually live in separate systems.

## Planned Approach

GPU CONNECT will build on existing, widely used tools rather than replace them:

| Component | Builds on | Purpose |
|---|---|---|
| Policy-bound manifest | Open Policy Agent | Define what a run is allowed to use and record |
| Telemetry layer | NVIDIA DCGM / NVML, OpenTelemetry, X-ScaleMonitoring | Capture GPU behavior during each run |
| Correlated event record | Slurm, W3C PROV | Link telemetry to the exact job and data |
| Reproducibility bundle | Apptainer, RO-Crate, SHA-256 | Package everything so others can verify it independently |

## Planned Feasibility Pilot

A small pilot on cloud H100 GPUs at two sites is planned for late December 2026 to early January 2027. It will test whether the existing building blocks can be linked and will measure monitoring overhead. Results will be posted here when available.

## Collaborator

[X-ScaleSolutions](https://x-scalesolutions.com/): technical collaboration on X-ScaleMonitoring integration.

## License

Apache License 2.0

## Contact

Dr. Lawrence H. Williams, Jr., Founder and Principal Investigator, DAIL
lwilliams@dail.us
