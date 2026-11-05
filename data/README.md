# Experiment data

These files accompany *Failure-aware truck–drone collaborative routing for multi-type coverage tasks*. They cover planning and failure recovery on 30 generated instances and an illustrative case around Berlin Hauptbahnhof. [Published article](https://doi.org/10.1016/j.apm.2026.117407)

## Find a result

| Experiment | Records |
|---|---|
| First-stage planning | The [SVNS summary](results/planning_svns/svns_planning_summary.csv) gives the five-run statistics. [Instance-level results](results/planning_svns/) include routes and [records of which runs were retained](results/planning_svns/route_record_provenance.json). Individual results are available for all five runs on six re-solved instances. The other 24 retain aggregate statistics and a feasible nominal route for recovery. |
| Planning baselines | The [VNS and ALNS guide](results/baselines/README.md) identifies the common-model objective values used in the published comparison and separates the runs by drone endurance. |
| Single-drone failure | The [single-failure summary](results/single_failure/single_failure_summary.csv) gives the actual failure time, failed drone, and recovery results for each of the 30 cases. [Detailed records](results/single_failure/rtar_core_output/) include event states and schedules. The [historical event spreadsheet](results/single_failure/historical_single_failure_events.xlsx) preserves the earlier inputs. The published experiment uses updated events on the six re-solved instances. |
| Simultaneous failures | The [simultaneous-failure summary](results/simultaneous_failures/simultaneous_failure_summary.csv) records recovery after two drones fail at the same time, with complete recovery in all 27 cases. |
| Sequential failures | The [sequential-failure summary](results/sequential_failures/sequential_failure_summary.csv) contains 27 generated records. Select rows with `achieved_failures` of 2, 3, or 4 for the 18 cases reported in the article. The remaining nine rows have one failure each. |
| Fleet size and sortie duration | The [fleet-size summary](results/parameter_sensitivity/fleet_size_summary.csv) compares fleets of one to five drones. The [sortie statistics](results/parameter_sensitivity/sortie_statistics.json) identify the settings for the duration and composition analyses, including their different drone speeds. The [experiment directory](results/parameter_sensitivity/) also contains individual runs and parameter spreadsheets. |
| Berlin GIS case | [SVNS planning](results/gis_case/svns_planning/) contains the truck and drone schedules. [Failure recovery](results/gis_case/failure_recovery_run/) contains the original and recovered schedules for the same mission. |

## Instance inputs

The [generated instances](instances/generated/) are grouped by the number of coverage targets (`3`, `6`, `9`, or `12`). Each JSON file contains target geometry, coverage nodes, and candidate truck stops. Names follow `instance_<distribution>_<targets>_<area_coverage_node_pairs>.json`. `C` means clustered, `R` random, and `RC` random-clustered. For example, `instance_C_3_4.json` has three targets and four area-coverage node pairs. The article lists the same case as **C-4-3**, placing the pair count before the target count.

The [GIS inputs](instances/gis/) include the normalized model instance (`instance_berlin_hbf_svns.json`) and a summary of the model input (`svns_notebook_input_summary.json`). The [source directory](instances/gis/source/) contains the geographic features, the Overpass response, and the record of how the features were converted into the model instance. Map data © OpenStreetMap contributors. [Attribution and license](https://www.openstreetmap.org/copyright)

## Model settings

The generated-instance planning, baseline, failure-recovery, and fleet-size experiments use truck and drone speeds of 20 and 30 coordinate-distance units per model time unit, respectively. Launch and retrieval each take 0.1 time units. Drone endurance is 15 time units and truck endurance is 200. The Berlin case uses two drones, launch and retrieval times of 0.05, and drone endurance of 10.

## Validation and provenance

- The [reported-values file](validation/article_reported_values.json) connects instance-level results to the article’s tables. Its `simultaneous_summary` includes all 27 simultaneous-failure cases. Its `sequential` section contains all 27 generated sequential records, while the `all` group of `sequential_summary` summarizes the 18 multi-failure cases.
- The [node-level audit](validation/validation-node-audit.json) checks validation tables and unfinished coverage nodes. The [historical pre-correction audit](validation/historical_pre_correction_audit.json) records 7 completed simultaneous-failure cases in an earlier analysis. Use the [published simultaneous-failure summary](results/simultaneous_failures/simultaneous_failure_summary.csv) for the article’s results.
- The [file manifest](validation/file_manifest.csv) gives the path relative to `data/`, byte count, and SHA-256 digest for every file in this directory except the manifest itself. Hashes use the bytes stored in Git, including LF line endings. An [earlier manifest](../archive/previous_file_manifest.csv) preserves the original checksums, including 62 entries computed before conversion from CRLF to LF.
- The [constraint verification package](../constraint_verification/) contains the constraint-reduction report, verification scripts, and solver logs.
