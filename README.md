# Multi-Agent UAV Search

> **Tentative structure:** this repository is being organised by the team. The
> final baseline, experiment contents, and instructions are still to be agreed.

This repository is intended to contain the final shared baseline and the
experiments for our multi-agent UAV search project.

## Proposed layout

```text
├── src/                          # Shared baseline and environment
├── configs/                      # Shared baseline configuration
├── checkpoints/                  # Final model checkpoints, if stored here
├── tests/                        # Shared baseline tests
├── experiments/
│   ├── communication_loss/       # Packet loss experiments
│   ├── communication_range/      # Communication range experiments
│   └── architecture/             # Model architecture experiments
└── results/                      # Selected final tables and figures
```

These folders are placeholders; the team can add, rename or combine them as
our final project structure becomes clear. Each experiment should eventually
have a README describing its research question, differences from the shared
baseline, configuration, commands, and results. Common code belongs in `src/`
where practical to avoid copies drifting apart.

## Baseline and reproducibility

The team still needs to agree on the final baseline commit, configuration,
checkpoints and evaluation protocol. Once agreed, this README should record:

- Setup and dependencies, and commands for a minimal run and the tests.
- The baseline's source commit and model checkpoint identifiers and checksums.
- Evaluation layout and training seeds, metrics, and commands to reproduce the
  results in the report.
- Where to obtain large checkpoints or raw outputs if they are stored elsewhere.

The folders currently contain placeholders only. No baseline or experiment
results have been added yet.
