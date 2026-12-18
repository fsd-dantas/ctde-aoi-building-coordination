# Critical review of the proposal

Certainty legend: **High** (derivable from the text or arithmetic), **Medium** (domain-consistent, needs source check), **Low** (judgement).

| # | Finding | Certainty | Recommended change |
|---|---|---|---|
| 1 | The arithmetic example (3 x 30 kW = 90 kW vs 70 kW limit => 20 kW reduction) is correct. | High | Keep; add a time-resolved example including the integration interval. |
| 2 | Source file is an *Annex II master's scholarship proposal*; the stated target is doctoral. Scope (5 specific objectives, 24 months) is master's-sized yet contains an experimental testbed. | High | For doctoral level, add a theoretical contribution (e.g., conditions/bounds on when joint design wins) beyond empirical benchmarking. |
| 3 | Research question asks *when* joint beats separate design; hypothesis states a *reduction in transmissions*. They are not the same claim. | High | State falsifiable hypotheses per CIMO proposition, with regime variables. |
| 4 | "Designing separately may be suboptimal" is true for generic coupled problems; the substantive question is magnitude. | High | Reframe the gap as a quantified optimality gap versus a separate-design baseline. |
| 5 | Premise to check: communication energy (millijoule-scale per message) is many orders of magnitude below building energy (kWh). Coupling via *cost* is therefore weak; coupling is real only via device battery lifetime, channel capacity, and information staleness. | Medium (first-principles estimate; quantify) | Quantify per-message energy for the chosen radio; justify which constraint is binding. |
| 6 | Baseline set lacks a non-learning joint design (event-triggered/AoI-threshold rule) and a centralized oracle. Without them, any gain cannot be attributed to MARL or to joint design. | High | Add B4 and B5 (see protocol). |
| 7 | "Same information and constraints" for MPC needs formalization (forecast quality, horizon, communication model). | Medium | Specify MPC (e.g., robust/stochastic) and its message-loss handling. |
| 8 | Constraints via Lagrangian penalty give no hard guarantee; overrun is a cost, not a safety constraint, but the formal object is a constrained Dec-POMDP. | Medium | Name the formulation (constrained Dec-POMDP) and report constraint-violation statistics, not only mean reward. |
| 9 | Success criterion (30% / 5%) is provisional and lacks a statistical test. | High | Use a pre-registered non-inferiority margin with confidence intervals across seeds and scenarios. |
| 10 | Tariff and regulatory specifics (overrun charge rules, tolerance, demand integration interval, REN 1.000/2021 applicability) are asserted, not derived. | Medium | Cite the exact articles and the measurement interval; align simulation time step. |
| 11 | Novelty claim is hedged ("to the best of my knowledge"); acceptable but unverified. | Medium | Run the systematic review first (PRISMA-style) and record search strings in the repo. |
| 12 | Test bench radio technology is unspecified; your lab experience (srsRAN, USRP B210, LTE Band 31/900 MHz, NS-3) suggests a feasible emulated-then-real path. | Low | Decide the radio and fix the loss/delay model from measurements, not assumptions. |

## Where this reconstruction may diverge from the proposal
The proposal treats information cost mainly as energy. From first principles, the more defensible couplings are channel capacity and staleness (AoI) driving PCC-level estimation error. If finding 5 holds, the energy-budget framing should be secondary.

## Overall certainty
About 85% on the structural findings (2, 3, 6, 9); below 95% on regulatory items (10) until sources are checked.

## References (ABNT)
DENYER, D.; TRANFIELD, D.; VAN AKEN, J. E. Developing design propositions through research synthesis. **Organization Studies**, v. 29, n. 3, p. 393-413, 2008.

KAUL, S.; YATES, R.; GRUTESER, M. Real-time status: how often should one update? In: IEEE INFOCOM, 2012, Orlando. **Proceedings** [...]. 2012.

YATES, R. D. et al. Age of information: an introduction and survey. **IEEE Journal on Selected Areas in Communications**, v. 39, n. 5, p. 1183-1210, 2021.

YU, C. et al. The surprising effectiveness of PPO in cooperative multi-agent games. In: NEURAL INFORMATION PROCESSING SYSTEMS, 35., 2022. **Anais** [...]. 2022.
