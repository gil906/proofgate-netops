# ProofGate-NetOps

**Research authors, in manuscript order:** Laura Nieto, Gilbert De Leon, and Jagan Mohan Reddy Peddabavi.

**Abstract—** A network configuration repair can produce a safe final state and still disrupt forwarding while switches apply it. ProofGate-NetOps is a research prototype for validating proposed repairs in multi-tenant Ethernet VPN (EVPN) and Virtual Extensible LAN (VXLAN) fabrics. It treats proposed repairs as untrusted, checks both the modeled final state and the staged transition, and uses a switch-local expiry lease to support rollback if deployment cannot complete safely. This companion reports aggregate results from a mixed benchmark, a scaling study, and an emulated live testbed. It neither distributes the prototype nor establishes production guarantees.

**Index Terms—** Configuration verification, EVPN, network operations, rollback, staged rollout, VXLAN.

**What this work proposes:** Let an LLM suggest the repair, but not authorize it. A separate verifier checks the destination and the path to get there; the rollout establishes replacement paths before removing working ones, and switches retain a local rollback mechanism if the change is not finalized. The [illustrated walkthrough](docs/proposal-walkthrough.md) follows one example from proposal to commit or recovery.

## I. Problem and Scope

EVPN distributes reachability information across a fabric; VXLAN can carry tenant traffic over the IP underlay [1], [2]. During a repair, different switches can temporarily hold different configurations. Checking only the converged final state misses the possibility that an intermediate state withdraws a working path before its replacement becomes available.

ProofGate-NetOps separates proposing a repair from deciding whether it may proceed. The safety checks apply to a restricted configuration fragment; unsupported directives are rejected rather than assumed safe. Figure 1 introduces the workflow. The design is evaluated at research scale, not offered as a deployment tool.

![Conceptual staged rollout with a verification checkpoint](images/proofgate-concept.jpg)

*Fig. 1. Verification checkpoint in a staged network repair.*

## II. Repair Workflow

| Phase | Question | Design response |
| --- | --- | --- |
| Verify | Is the proposed end state safe, and does the staged transition preserve modeled safety? | Check convergence and safety before accepting the change. The origin of the proposal does not make it safe. |
| Stage | Can the replacement be established before the current path is removed? | Use make-before-break ordering. The old and new paths can coexist during the transition (Fig. 2). |
| Recover | What happens if an applied change cannot be finalized safely? | A switch-local expiry lease supports rollback if the rollout cannot complete (Fig. 3). |

![One established path in the first panel; the original path and a parallel replacement in the second](images/proofgate-path-coexistence.jpg)

*Fig. 2. Make-before-break: establish a replacement while the existing path is still available, then retire the old path only after the replacement is ready.*

![Conceptual illustration of recovering to a stable state](images/proofgate-recovery.jpg)

*Fig. 3. Lease-based recovery: an unfinished rollout can revert rather than leave a provisional configuration in place.*

## III. Evaluation and Results

The study reports three separate evaluations (Table I). Blast-radius verification focuses on the region affected by a change, rather than treating every part of the fabric alike (Fig. 4). The scaling comparison asks whether narrowing the verification scope changes the decision and how much verifier time it saves.

**TABLE I. Reported outcomes by evaluation.**

| Evaluation | Reported outcome | Interpretation |
| --- | --- | --- |
| Mixed benchmark | 1,725 runs; zero observed unsafe commits and zero observed mid-rollout outages | Combines live local-model runs and deterministic replay. The total is not a count of physical-device trials or successful commits. |
| Scaling comparison | 2.36×–6.25× verification speedup over the monolithic verifier at evaluated sizes up to 256 switches; matching decisions in the evaluated comparisons | Measures verification speedup for the tested cases, not end-to-end rollout speed or equivalence for all inputs. |
| Emulated live testbed | Recovery in 20 of 20 injected deployment faults on a 16-node FRRouting/SONiC Clos testbed; 5,806 of 5,820 forwarding information base (FIB) entries matched across 120 states (99.759%) | Recovery and FIB agreement measure different outcomes. Fourteen entries did not match; the test does not establish hardware or vendor-wide behavior. |

![The full fabric is emphasized on the left; a smaller connected region is emphasized on the right](images/proofgate-verification-scope.jpg)

*Fig. 4. Conceptual comparison of full-fabric verification and verification scoped to an affected region. The highlighted nodes are illustrative, not an experiment topology or a scope-selection rule.*

## IV. Public Artifact and Limitations

Start with the [evaluation guide](docs/evaluation.md) for the meaning and limits of each result. The [aggregate CSV](data/evaluation-summary.csv) records the published counts, ratios, units, and scope. Readers can check the reported arithmetic from those values, but cannot rerun the experiments from this repository: it does not include the full implementation, experiment inputs, or raw traces. It is not a preprint, deployment guide, or vendor certification.

**Illustration disclosure—** The four figures on this page were generated with Meta AI (Muse) for this repository. They are conceptual illustrations, not experiment output, scientific evidence, or IEEE manuscript figures. The IEEE manuscript uses separate vector figures.

## References

[1] A. Sajassi *et al*., “BGP MPLS-Based Ethernet VPN,” RFC 7432, Feb. 2015. [Online]. Available: <https://www.rfc-editor.org/rfc/rfc7432>

[2] A. Sajassi *et al*., “A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN),” RFC 8365, Mar. 2018. [Online]. Available: <https://www.rfc-editor.org/rfc/rfc8365>
