# Joint Dispatch and Transmission under Constrained IoT: a CTDE Study

Research scaffold for the dissertation project *Multi-agent coordination of building demand with PV and batteries under constrained IoT communication: a CTDE approach for campuses and urban condominiums* (PPGCIS/PUCPR; advisor: M. E. Pellenz).

**Status:** pre-registration stage. No empirical result exists yet; nothing in this repository should be read as a finding.

## Core question
Under which conditions (loss, delay, outage, device energy budget) does *jointly* deciding battery/flexible-load dispatch and information transmission outperform designing them separately, while respecting the contracted demand at the point of common coupling (PCC)?

## Structure
- `docs/CIMO.md` - Context-Intervention-Mechanism-Outcome formulation
- `docs/proposal_review.md` - critical review of the proposal with certainty levels
- `docs/protocol.md` - pre-registered experimental protocol (baselines, metrics, statistics)
- `src/` - environment extension and algorithms (empty)
- `experiments/` - configs, seeds, logs (empty)

## Reproducibility rules
Fixed seeds recorded per run; configs versioned; library versions pinned; negative results reported.

## License
See `LICENSE-NOTICE.md`.
