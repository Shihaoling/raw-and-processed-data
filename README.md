# Failure-aware truck–drone collaborative routing for multi-type coverage tasks

This repository contains the problem instances, experimental results, and first-stage model verification materials for:

Haoling Shi, Hongtao Lei, Lailong Luo, and Cheng Zhu. “Failure-aware truck–drone collaborative routing for multi-type coverage tasks.” *Applied Mathematical Modelling*, vol. 164 (April 2027), article 117407. [https://doi.org/10.1016/j.apm.2026.117407](https://doi.org/10.1016/j.apm.2026.117407)

First available online on 30 October 2026. Elsevier published the Version of Record on 2 November 2026.

## Find the data

| What are you looking for? | Files |
|---|---|
| Inputs for the 30 generated instances | [Instance JSON files grouped by target count](data/instances/generated/) |
| Nominal routes and algorithm comparisons | [SVNS planning summary](data/results/planning_svns/svns_planning_summary.csv) · [VNS and ALNS baseline guide](data/results/baselines/) |
| Recovery after drone failures | [Single-failure results](data/results/single_failure/single_failure_summary.csv) · [Simultaneous failures](data/results/simultaneous_failures/simultaneous_failure_summary.csv) · [Sequential failures](data/results/sequential_failures/sequential_failure_summary.csv) |
| Fleet size, endurance, and algorithm parameters | [Sensitivity experiments](data/results/parameter_sensitivity/) |
| Berlin Hauptbahnhof case study | [Geographic inputs](data/instances/gis/) · [SVNS plan](data/results/gis_case/svns_planning/) · [Recovery schedules](data/results/gis_case/failure_recovery_run/) |
| Numbers behind the article tables | [Numerical comparison records](data/validation/article_reported_values.json) · [Data guide and scope of the reported results](data/README.md) |
| Model constraints and solver checks | [Verification report (PDF)](constraint_verification/Constraint_Reduction_and_COPT_Verification.pdf) · [Scripts, inputs, and logs (ZIP)](constraint_verification/constraint_verification_package.zip) |

See the [data guide](data/README.md) for experimental settings, file formats, and which instances have individual five-run records. The [file manifest](data/validation/file_manifest.csv) lists paths, byte sizes, and SHA-256 digests for the files in `data/`.

### Reading instance names

The paper labels an instance by its distribution, number of area-coverage node pairs, and number of targets. In filenames the two counts appear in the opposite order. For example, **C-4-3** in the article is [`instance_C_3_4.json`](data/instances/generated/3/instance_C_3_4.json), a clustered instance with three targets and four area-coverage node pairs. The other distribution codes are `R` (random) and `RC` (random-clustered).

### Reproducing the constraint checks

The [verification guide](constraint_verification/README.md) covers the audit of 105 stored SVNS plans, constraint-removal tests on toy instances, and COPT comparisons on three small instances. The package includes an equation-number crosswalk, the original solver bounds and gaps, and instructions for running the checks. Re-solving the models requires COPT and a suitable license. [Package checksums](constraint_verification/SHA256SUMS.txt)

### Geographic data

The Berlin case uses geographic features from OpenStreetMap. Map data © OpenStreetMap contributors. [Attribution and licensing](https://www.openstreetmap.org/copyright)

### Earlier releases

The [archive](archive/) preserves the earlier experiments and their file manifest. For an older link, use the [directory and filename map](DIRECTORY_CHANGES.md) to locate its current counterpart or open the corresponding repository snapshot.
