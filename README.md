# Distributed Demand Response for a Simulated Lunar Outpost

**Matej Krsteski · Phase 1 · Parallel and Distributed Processing · FINKI, Ss. Cyril and Methodius University in Skopje**

[Read the Phase 1 report (PDF)](phase-1-report.pdf)

## The problem

When power runs short at a lunar outpost, the habitat still needs electricity. A rover charger can pause, provided it has enough time to finish charging before departure. To find out how a coordinator could handle these decisions, I reviewed how distributed demand-response systems choose which devices to adjust and verify that demand fell.

## Proposed simulation

Each worker process would check the operating limits of a group of devices and tell the coordinator how much power they can cut. A late offer can leave the coordinator with fewer devices to choose from. If a selected device’s acknowledgment goes missing, the coordinator may be unsure whether the device acted on the request. The simulation would record device power draw separately from the messages to measure how much demand fell.

## Evaluation plan

For each worker count, I plan to compare timely, delayed, and missing replies using the same devices, operating limits, and selection rule. I’ll time device selection and compare the selected devices’ power draw with their original schedule. The simulation will also record whether rovers receive their required charge and whether deferred science tasks finish on time.
