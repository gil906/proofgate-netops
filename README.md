# ProofGate-NetOps

ProofGate-NetOps is a research prototype for verifying and staging proposed configuration repairs in multi-tenant EVPN/VXLAN networks. A change can look safe when finished and still interrupt forwarding while it rolls out. The prototype checks both the proposed end state and a staged rollout before allowing a change.

**Research authors, in manuscript order:** Laura Nieto, Gilbert De Leon, and Jagan Mohan Reddy Peddabavi.

![Concept illustration of a staged rollout and verification checkpoint](images/proofgate-concept.jpg)

## How it works

| Step | Purpose |
| --- | --- |
| Verify | Treat the proposed repair as untrusted. Check convergence and safety before accepting it. |
| Stage | Plan make-before-break changes so the replacement is established before the existing path is withdrawn. |
| Recover | Use a switch-local expiry lease to revert a change if the rollout cannot safely complete. |

![Concept illustration of recovering to a stable state](images/proofgate-recovery.jpg)

## Results and limitations

See the [evaluation summary](docs/evaluation.md) and its [aggregate CSV](data/evaluation-summary.csv). The results describe controlled evaluations, including both live local-model runs and deterministic replay. They do not establish production guarantees, and they should not be read as vendor-wide certification.

## Release scope

This research companion publishes a project overview and aggregate results, not the preprint, full implementation, or raw logs. It does not contain production configuration, credentials, or deployment instructions. The two Muse illustrations are conceptual artwork, not scientific evidence or manuscript figures.
