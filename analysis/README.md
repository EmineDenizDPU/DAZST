# Analysis outputs

Every CSV behind the paper's distribution-shift tables, figures, and detection-results tables.
A column-by-column description of each file is in [`../docs/data_dictionary.md`](../docs/data_dictionary.md).

Packet-level statistics cover the five classes (`benign`, `HTTP_Attack`, `SYN_Attack`,
`TCP_Attack`, `UDP_Attack`). Flow-level statistics cover four classes — `benign`, `HTTP_Attack`,
`SYN_Attack`, `TCP_Attack` — because **UDP is excluded from the flow-level analysis** (see below).
All comparisons use the three environment pairs (`real vs emulation`, `real vs simulation`,
`emulation vs simulation`).

```text
analysis/
├── packet_level/
│   ├── packet_statistical_tests.csv      # KS, Mann–Whitney, Cliff's δ, W/σ, JSD + null baselines + Holm/Bonferroni
│   ├── packet_categorical_jsd.csv        # JSD of categorical fields (TCP flags, protocol)
│   ├── packet_closeness_summary.csv      # per-class W/σ, JSD, agreement verdicts + multivariate MMD²
│   └── packet_jumbo_sensitivity_mmd.csv  # MMD² sensitivity to jumbo/large-packet handling
│
├── flow_level/
│   ├── flow_statistical_tests.csv        # same test battery at the flow level (22 flow features)
│   └── flow_descriptive.csv              # N, mean, SD, median, IQR, skewness, kurtosis per flow feature
│
└── results/
    └── experiment_results_with_std.csv   # cross-environment detection results (mean ± sample SD)
```

## Methods (what produced these numbers)

- **Distance / divergence measures:** Kolmogorov–Smirnov statistic, Mann–Whitney U, Cliff's δ
  (Romano thresholds 0.147 / 0.33 / 0.474), standardised mean difference `W/σ`, Jensen–Shannon
  divergence (50 bins, log base 2), and multivariate MMD² (RBF kernel, median heuristic, 1000-sample
  subsets × 20).
- **Significance:** bootstrap confidence intervals (B = 100); a **random-split null** (30 repetitions,
  95th percentile) and a **block-split null** (all 10 half/half splits, max); Holm–Bonferroni correction
  over the 45 packet-level tests.
- **Stability:** 10 independent draws, reported as stable when a verdict holds in ≥ 8/10 draws
  (margins W/σ 0.10, JSD and MMD 0.03).
- **Descriptive statistics:** skewness via `scipy.stats.skew` (biased), kurtosis via
  `scipy.stats.kurtosis` (Fisher/excess), standard deviation with `ddof = 1`.

## Reading the results file

`results/experiment_results_with_std.csv` is **semicolon-delimited** and UTF-8 with a BOM. Each
metric cell is formatted as `mean ± sample_sd` over 3 seeds. Load it with:

```python
import pandas as pd
df = pd.read_csv("analysis/results/experiment_results_with_std.csv", sep=";", encoding="utf-8-sig")
```

`scenario` encodes the transfer direction (e.g. `Synth2Synth_Sim`, `Sim2Real`, `Emu2Real`,
`Real2Real`); `train_env` / `test_env` give the source and target environments; per-class columns are
`f1_benign`, `f1_HTTP_Attack`, `f1_SYN_Attack`, `f1_TCP_Attack`, `f1_UDP_Attack`.

## Scope of the released flow-level files

This repository contains only the data used in the paper:

- **UDP is excluded from the flow-level files.** The real-environment UDP flow records were affected
  by a flow-extraction issue, so UDP is not part of the flow-level distribution analysis. Accordingly,
  `flow_descriptive.csv` and `flow_statistical_tests.csv` cover `benign`, `HTTP_Attack`, `SYN_Attack`,
  and `TCP_Attack` only. (UDP is still fully analysed at the **packet** level.)
- **Flow-level MMD is not released.** Multivariate MMD² is reported only at the packet level
  (`packet_closeness_summary.csv`, `packet_jumbo_sensitivity_mmd.csv`); the flow-level MMD table is not
  part of the paper.
- **SYN flows are unidirectional**, so backward-direction flow features are not defined for the SYN
  class; the corresponding rows are absent by construction.
