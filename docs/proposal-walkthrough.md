# ProofGate-NetOps: What the System Proposes

**Abstract—** ProofGate-NetOps does not ask a language model to decide whether its own network repair is safe. The model proposes a candidate change. A separate verifier checks the modeled transition as well as the intended final state, a planner orders the updates to preserve the working path, and switches can roll back provisional changes locally if deployment does not finish. The example below is hypothetical and uses one tenant's path for clarity. It is not a trace from the evaluation.

**LaTeX assets:** [Transition safety (PDF)](../images/latex/proofgate-why-transition-matters.pdf) · [Verification gate (PDF)](../images/latex/proofgate-proposal-not-permission.pdf) · [Switch-local recovery (PDF)](../images/latex/proofgate-local-lease-outcomes.pdf). Each PDF embeds the original raster at 3.5 in wide (approximately 654 pixels per inch); these are not vector redraws.

## I. Why the Order of a Repair Matters

Suppose two switches carry traffic for a tenant over a working path that needs replacement. The candidate repair is valid once both switches apply it. But if one switch withdraws the working path before the replacement is established, the tenant can lose connectivity even though the same switches eventually reach the correct configuration. Figure 1 shows what an end-state-only check misses.

![Three panels show a working blue path, an intermediate gap, and a working teal replacement path between the same endpoints](../images/proofgate-why-transition-matters.jpg)

*Fig. 1. A working start and finish do not rule out an interruption between them. The middle panel illustrates the ordering problem, not an observed outage.*

## II. A Proposal Is Not Permission to Deploy

The LLM supplies a candidate repair, not a safety decision. ProofGate-NetOps uses a separate, fail-closed gate based on satisfiability modulo theories (SMT), a way to check logical constraints over modeled network state. The gate checks routing convergence and safety within the supported configuration fragment. A candidate may proceed only with a supported rollout that passes the modeled checks; when the system cannot establish safety within that model, it does not approve the change (Fig. 2).

![A candidate document enters a verification gate, which branches toward an intact network or a stop symbol](../images/proofgate-proposal-not-permission.jpg)

*Fig. 2. A proposed repair must pass independent verification before deployment. Neither a plausible explanation nor a correct-looking final configuration is sufficient on its own.*

For the Fig. 1 example, the planner looks for a **make-before-break** sequence: keep the current path, establish the replacement, then retire the current path. The [rollout illustration in the README](../README.md#ii-repair-workflow) shows the coexistence stage. This is how the planner addresses the interruption in Fig. 1, rather than merely deciding whether the final configuration looks right.

## III. Recovery Does Not Depend on the Coordinator Returning

Even a verified plan can be interrupted during deployment. A switch-local lease limits how long an applied change can remain provisional. If the deployment completes and the change is finalized, the switch keeps the new configuration. If the lease expires without finalization, the switch can roll back the provisional change locally rather than wait for a coordinator to reconnect (Fig. 3). The lease is a recovery mechanism, not a guarantee against every device or network failure.

![A switch with a local timer branches toward the replacement path when finalized or the previous path when the lease expires](../images/proofgate-local-lease-outcomes.jpg)

*Fig. 3. Local lease outcomes: keep the finalized change, or revert after expiration without finalization.*

## IV. What the Evidence Supports

The proposal combines three safeguards that address different failure modes: verify a candidate before allowing it to deploy, order its changes so the working path is not removed prematurely, and recover provisional changes locally when rollout does not finish. The [evaluation guide](evaluation.md) separates benchmark safety observations, verifier scaling, and live-testbed recovery. Those results are limited to the supported model and evaluated scenarios; they are not a guarantee for arbitrary configurations or production hardware.

**Illustration disclosure—** The three figures on this page were generated with Meta AI (Muse). They are conceptual explanations, not experimental data or testbed diagrams.
