# Directory and filename changes

The article's Data Availability Statement links to [the repository homepage](https://github.com/Shihaoling/raw-and-processed-data).

## Publication update · 5 November 2026

The following names distinguish experiments reported in the article from earlier runs and identify the contents of individual files. To retrieve a file under its former name, open the [snapshot before the publication update](https://github.com/Shihaoling/raw-and-processed-data/tree/2919215a0dbf072c8fe542f22159d97fe866d76e). Files within each renamed directory keep their filenames.

| Previous path | Current path |
|---|---|
| `data/results/baselines/dd15_rerun/` | [Published baselines, drone endurance 15](data/results/baselines/published_endurance_15/) |
| `data/results/baselines/original_dd5/` | [Historical baselines, drone endurance 5](data/results/baselines/historical_endurance_5/) |
| `data/results/gis_case/vns_run/` | [Berlin case, nominal SVNS plan](data/results/gis_case/svns_planning/) |
| `data/results/planning_svns/collected_results.csv` | [SVNS planning summary](data/results/planning_svns/svns_planning_summary.csv) |
| `data/results/single_failure/results.csv` | [Single-failure recovery summary](data/results/single_failure/single_failure_summary.csv) |
| `data/results/single_failure/fail_drone_id_time.xlsx` | [Historical single-failure event inputs](data/results/single_failure/historical_single_failure_events.xlsx) |
| `data/validation/manuscript_numbers.json` | [Article comparison records](data/validation/article_reported_values.json) |
| `data/validation/data-document-correction-audit.json` | [Historical audit of pre-correction results](data/validation/historical_pre_correction_audit.json) |
| `constraint_verification/round2_constraint_verification.zip` | [Constraint verification package](constraint_verification/constraint_verification_package.zip) |

## Collection reorganization · 24 October 2026

The former top-level directories contain short guides to their current locations. Use the [snapshot before the reorganization](https://github.com/Shihaoling/raw-and-processed-data/tree/4211439c4ae4225932b5f8f3f531a152410364fd) for file-level links that use the original paths.

| Previous path | Current location |
|---|---|
| `current_revision_data/` | [Article data](data/) |
| `current_revision_data/results/baselines/ALNS/` | [Historical ALNS baselines](data/results/baselines/historical_endurance_5/ALNS/) |
| `current_revision_data/results/baselines/VNS/` | [Historical VNS baselines](data/results/baselines/historical_endurance_5/VNS/) |
| `round2_constraint_verification/` | [Constraint verification](constraint_verification/) |
| `results/` | [Earlier experimental results](archive/legacy_results/) |

The October reorganization moved the collections, removed generated caches, and rebuilt the data manifest from the files stored on GitHub. The [archived manifest](archive/previous_file_manifest.csv) includes 62 checksums calculated before Git converted line endings from CRLF to LF. Source paths embedded in experimental records document their original locations.
