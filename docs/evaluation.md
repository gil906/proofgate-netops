# Evaluation summary

- **Benchmark:** 1,725 evaluated runs; no unsafe commits or mid-rollout outages reported within the evaluated scenarios. The benchmark includes live local-model runs and deterministic replay. These results are not all live device trials.
- **Scaling:** At the evaluated sizes up to 256 switches, blast-radius verification reported 2.36x to 6.25x speedup relative to the monolithic verifier, with matching decisions in the evaluated comparisons.
- **Live testbed:** A 16-node FRRouting/SONiC Clos testbed recovered from 20 of 20 injected deployment faults. Forwarding-state comparison matched 5,806 of 5,820 entries across 120 states (99.759%).

The prototype has a restricted modeled configuration fragment. It rejects unsupported directives rather than attempting to guarantee arbitrary routing behavior. Emulator results do not replace hardware qualification. No raw traces or experiment inputs are included in this public release.
