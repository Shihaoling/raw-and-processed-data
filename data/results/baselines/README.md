# VNS and ALNS planning baselines

These records support the first-stage comparison of self-learning variable neighborhood search (SVNS), variable neighborhood search (VNS), and adaptive large neighborhood search (ALNS). [Published article](https://doi.org/10.1016/j.apm.2026.117407)

| Files | Contents |
|---|---|
| [Common-model evaluation](baseline_common_model_evaluation.csv) | One row per instance with the SVNS mean completion time, the VNS and ALNS best-of-five values, and the percentage reduction relative to each baseline. |
| [Published endurance setting](published_endurance_15/) | Five runs per instance for each baseline with drone endurance `DD = 15` model time units, as in the published comparison. |
| [Historical endurance setting](historical_endurance_5/) | Earlier runs of the same two baselines with drone endurance `DD = 5` model time units. |

## Reading the comparison

`svns_obj_mean` is the mean completion time over five SVNS runs. The article uses `vns_best_common_model` and `alns_best_common_model` for the baselines. These columns give the best completion times across five runs after evaluating plans under the same scheduling model. The `*_best_reported` columns preserve the completion times from the baseline run records. Each `*_gap_percent` is calculated as `100 × (baseline − SVNS mean) / baseline`, using the corresponding common-model baseline value.

Each endurance directory has `VNS/` and `ALNS/` subdirectories with 30 instance files per algorithm. Each JSON file records the method parameters and five run records, including truck and drone routes, completion times, and runtimes. In filenames such as `result_ALNS_C_9_30_V_5.json`, `V_5` means five drones. The endurance is recorded separately in `parameters.DD`.
