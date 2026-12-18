# ProofGate-NetOps: Evaluation Guide

This guide explains the [aggregate CSV](../data/evaluation-summary.csv) accompanying the [project overview](../README.md). The three evaluations answer different questions; their counts should not be combined into a single success rate.

## I. Mixed Benchmark: Observed Safety Events

The benchmark covers 1,725 evaluated runs combining live local-model runs and deterministic replay. It reports no unsafe commits and no mid-rollout outages within the evaluated scenarios. The aggregate does not break down the two run classes or show how many proposed repairs were committed. Zero observed unsafe commits does not imply that all proposals were accepted or that the failure probability is zero.

## II. Scaling: Verification Cost and Decision Agreement

Blast-radius verification reported 2.36× to 6.25× speedup relative to monolithic verification at evaluated fabric sizes up to 256 switches. Speedup is the reference verifier's runtime divided by the scoped verifier's runtime; a ratio greater than 1 favors scoped verification. The two approaches reached matching decisions in the evaluated comparisons. The public CSV gives the range and the maximum fabric size, not per-size timings, a confidence interval, or end-to-end deployment latency.

## III. Emulated Live Testbed: Recovery and Forwarding Agreement

The 16-node FRRouting/SONiC Clos testbed recovered in 20 of 20 injected deployment faults. This is coverage of the specific injected cases, not a population-wide reliability estimate.

The forwarding-state comparison matched 5,806 of 5,820 FIB entries across 120 states. Dividing 5,806 by 5,820 and multiplying by 100 gives 99.759% when rounded to three decimal places. The remaining 14 entries did not match. This percentage counts entries, not states or recovered deployments; the aggregate does not show how the differences were distributed across states.

## IV. Reading the CSV

| Column | Meaning |
| --- | --- |
| `evaluation` | Experiment group: `benchmark`, `scaling`, or `live_testbed`. |
| `metric` | Identifier for the measured outcome within the group. |
| `value` | Numeric count or ratio, without display formatting. |
| `unit` | Unit of measurement, such as runs, switches, entries, or a ratio. |
| `scope` | Comparison basis, denominator, or qualification needed to interpret the row. |

Use the table to check the published summary, not as trial-level data. The prototype rejects unsupported directives outside its modeled configuration fragment. The public artifact does not include traces or experiment inputs; emulator results do not replace qualification on physical hardware.
