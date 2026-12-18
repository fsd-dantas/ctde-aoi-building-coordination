# Pre-registered experimental protocol (draft v0)

## Baselines
- B0: local rules, periodic communication (current practice)
- B1: MPC with same information and constraints
- B2: MARL, periodic communication (separate design)
- B3: MARL, no communication (lower bound)
- B4: non-learning AoI/event-triggered rule with rule-based dispatch (isolates joint design from learning)
- B5: centralized oracle with ideal link (upper bound)
- **Proposed:** CTDE joint dispatch + transmission

## Factors
Packet loss, delay, outage duration, per-node energy budget, number of buildings (3-8), PV/load scenario (seen/unseen).

## Metrics
Transmissions, bytes, communication energy, mean/peak AoI, latency; tariff cost, overrun frequency and severity, peak demand; PV self-consumption; avoided CO2; battery equivalent cycles.

## Statistics
- >= 10 training seeds per method (to be justified by power analysis); report 95% bootstrap CIs.
- Primary claim: communication reduction >= delta_c with cost increase <= delta_k (non-inferiority margin) and no increase in overruns; margins fixed *before* experiments.
- Report negative results and regime boundaries.

## Reproducibility
Pinned dependencies, per-run config and seed logging, versioned scenarios, public code and data when licensing permits.
