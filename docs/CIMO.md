# CIMO formulation

Framework: Context-Intervention-Mechanism-Outcome (Denyer, Tranfield & van Aken, 2008). A CIMO statement is a *design proposition*: "in context C, applying intervention I triggers mechanism M, producing outcome O."

| Element | Specification | Status |
|---|---|---|
| **C - Context** | Grid-connected campus/condominium (Group A, medium voltage), 3-8 buildings, PV + battery + flexible loads, contracted-demand limit at the PCC, supervisory control at minute scale, lossy/delayed/intermittent low-power wireless links with per-node energy budget | Defined; parameter ranges to be fixed in protocol |
| **I - Intervention** | CTDE policy that jointly outputs (a) battery/flexible-load action and (b) a transmit/no-transmit decision, observing local state, last received message and its Age of Information (AoI) | Defined; algorithm candidate MAPPO |
| **M - Mechanism** | (H-M1) Transmission is valuable only when it reduces uncertainty about aggregate PCC demand relative to the current margin to the contracted limit; AoI-aware policies defer transmissions when margin is large and increase them as margin shrinks. (H-M2) Learned joint policy exploits the correlation between building states to infer others' state from stale information. | **Hypothesized, not demonstrated.** Must be tested by ablation (see protocol) |
| **O - Outcome** | Primary: transmissions and communication energy (reduction), demand-overrun frequency/severity (non-inferior). Secondary: tariff cost, PV self-consumption, avoided CO2, battery equivalent cycles, latency, AoI | Defined; thresholds provisional |

## Design propositions to test
- **P1.** In contexts with moderate loss and delay, the joint policy reduces transmissions >= X% versus periodic-communication MARL with overrun non-inferiority.
- **P2.** Advantage vanishes (or reverses) when links are near-ideal or near-total outage; the regime boundary is a deliverable.
- **P3.** A hand-designed AoI/event-triggered rule closes most of the gap, i.e., learning is not the active ingredient (null hypothesis to be beaten).

## Mechanism-isolating ablations
No-communication; periodic communication; AoI-threshold rule without learning; learned communication with AoI removed from observation; oracle (ideal link).
