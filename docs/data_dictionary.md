# Data dictionary

Column-by-column description of every CSV in `analysis/`. Unless noted, each row is one
(class, feature, environment-pair) comparison.

Shared identifier columns:

| Column | Meaning |
|---|---|
| `attack` | Traffic class: `benign`, `HTTP_Attack`, `SYN_Attack`, `TCP_Attack`, `UDP_Attack` |
| `feature` | Packet or flow feature the test is run on |
| `pair` | Environment pair: `real vs emulation`, `real vs simulation`, `emulation vs simulation` |
| `env` | Single environment: `real`, `emulation`, `simulation` |

Packet features: `packet_length`, `log_iat` (log10 inter-arrival time), `ttl`,
`tcp_flags` (categorical), `protocol` (categorical).

---

## packet_level/packet_statistical_tests.csv

Full test battery per (class, feature, pair) — 45 rows.

| Column | Meaning |
|---|---|
| `n1`, `n2` | Sample sizes of the two environments compared |
| `KS_D`, `KS_p` | Kolmogorov–Smirnov statistic and p-value |
| `MW_U`, `MW_p` | Mann–Whitney U statistic and p-value |
| `cliffs_delta`, `delta_lo`, `delta_hi` | Cliff's δ with bootstrap CI |
| `delta_mag` | Effect-size label (negligible / small / medium / large; Romano thresholds) |
| `W_norm`, `W_lo`, `W_hi` | Standardised mean difference `W/σ` with bootstrap CI |
| `JSD`, `JSD_lo`, `JSD_hi` | Jensen–Shannon divergence with bootstrap CI |
| `*_null_mean`, `*_null_p95` | Random-split null baseline (mean, 95th percentile) for each measure |
| `n_splits` | Number of block splits used for the block-null |
| `*_bnull_mean`, `*_bnull_max` | Block-split null baseline (mean, max) for each measure |
| `JSD_gt_null`, `delta_gt_null` | Whether the observed value exceeds the random-split null |
| `JSD_gt_bnull`, `delta_gt_bnull` | Whether it exceeds the block-split null |
| `JSD_over_bnull`, `W_over_bnull` | Ratio of observed value to the block-null baseline |
| `KS_p_holm`, `KS_p_bonf`, `KS_sig_holm` | Holm- and Bonferroni-corrected KS p-values and significance flag |
| `MW_p_holm`, `MW_p_bonf`, `MW_sig_holm` | Same for Mann–Whitney |

## packet_level/packet_categorical_jsd.csv

JSD of categorical fields that do not have an ordinal distance.

| Column | Meaning |
|---|---|
| `variable` | Categorical field (e.g. TCP flags, protocol) |
| `JSD` | Jensen–Shannon divergence between the two environments in `pair` |

## packet_level/packet_closeness_summary.csv

One row per class: which synthetic environment is closer to real, per measure.

| Column | Meaning |
|---|---|
| `packet_length_W`, `packet_length_JSD`, `packet_length_agreement` | `W/σ`, JSD and whether the two measures agree on packet length |
| `log_iat_W`, `log_iat_JSD`, `log_iat_agreement` | Same for log inter-arrival time |
| `ttl_W`, `ttl_JSD`, `ttl_agreement` | Same for TTL |
| `multivariate_MMD` | Multivariate MMD² for the class |

## packet_level/packet_jumbo_sensitivity_mmd.csv

Robustness of MMD² to how large/jumbo packets are handled.

| Column | Meaning |
|---|---|
| `MMD2_mean` | Mean MMD² over subsamples |
| `policy` | Jumbo-handling policy applied before computing MMD² |

---

## flow_level/flow_statistical_tests.csv

Same battery as the packet-level file, at the flow level (bidirectional 5-tuple flows, 15 s idle /
120 s active timeout, ≥ 2 packets, 22 features). Covers `benign`, `HTTP_Attack`, `SYN_Attack`,
`TCP_Attack` (UDP excluded — see [`../analysis/README.md`](../analysis/README.md)). Extra columns:

| Column | Meaning |
|---|---|
| `n_min` | Minimum flow count across the two environments |
| `insufficient_flows` | Flag: too few flows for a reliable test |

## flow_level/flow_descriptive.csv

Descriptive statistics per (class, feature, environment). Covers `benign`, `HTTP_Attack`,
`SYN_Attack`, `TCP_Attack` (UDP excluded).

| Column | Meaning |
|---|---|
| `N` | Number of flows |
| `mean`, `std` | Mean and standard deviation (`ddof = 1`) |
| `median`, `iqr` | Median and interquartile range |
| `skew` | Skewness (`scipy.stats.skew`, biased) |
| `kurt` | Excess kurtosis (`scipy.stats.kurtosis`, Fisher) |

---

## results/experiment_results_with_std.csv

Cross-environment detection results. **Semicolon-delimited, UTF-8 with BOM.** One row per
(scenario, model); metric cells are `mean ± sample_sd` over 3 seeds.

| Column | Meaning |
|---|---|
| `scenario` | Transfer direction (e.g. `Synth2Synth_Sim`, `Sim2Real`, `Emu2Real`, `Real2Real`) |
| `train_env`, `test_env` | Source and target environments |
| `model` | Detector (`DAZST`, DQN baselines, `LSTM-DQN`, `LogReg`, …) |
| `accuracy` | Accuracy |
| `f1_macro`, `f1_weighted` | Macro- and weighted-F1 (random guess ≈ 0.20 on the balanced 5-class test set) |
| `precision`, `recall` | Macro precision and recall |
| `train_time_s`, `latency_ms` | Training time (s) and per-sample inference latency (ms) |
| `n_test_classes` | Number of classes in the test set |
| `f1_benign`, `f1_HTTP_Attack`, `f1_SYN_Attack`, `f1_TCP_Attack`, `f1_UDP_Attack` | Per-class F1 |
