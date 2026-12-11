# Distributed Demand Response for a Simulated Lunar Outpost

**Matej Krsteski · Parallel and Distributed Processing course project · FINKI, UKIM**

When power runs short at a crewed lunar outpost, some equipment can pause while the habitat stays powered. A rover charger, for example, can pause only if it still has time to deliver the required charge before departure. This project asks how an outpost coordinator could find enough devices that can safely reduce their demand during the shortage.

## Phase 1 research

I reviewed how distributed demand-response systems choose which devices to adjust and verify how much those devices reduce their power draw. A late offer can leave a useful device out of the selection. If an acknowledgment goes missing after selection, the coordinator cannot tell from the messages alone whether the device acted on the request.

The proposed simulation assigns groups of devices to worker processes. Each worker checks the operating limits of its devices and tells the coordinator how much power they can cut. The simulation would record actual power draw so that the requested reduction can be checked independently of the replies the coordinator receives.

[Read the Phase 1 report (PDF)](phase-1-report.pdf)

## Planned evaluation

For each worker count, I plan to compare timely, delayed, and missing replies while keeping the devices, operating limits, and selection rule fixed. I will measure how long the coordinator takes to select devices and how much less power those devices draw relative to their original schedule. I will also check whether rovers receive their required charge and whether deferred science tasks finish by their deadlines.
