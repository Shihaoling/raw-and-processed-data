# First-stage constraint verification

These materials document the numerical checks of the first-stage routing formulation in [Failure-aware truck–drone collaborative routing for multi-type coverage tasks](https://doi.org/10.1016/j.apm.2026.117407).

| File | Use |
|---|---|
| [Verification report (PDF)](Constraint_Reduction_and_COPT_Verification.pdf) | Read the constraint reductions and numerical comparisons. |
| [Verification package (ZIP)](constraint_verification_package.zip) | Reproduce the checks using the included scripts, instances, stored plans and solver logs. The package also includes the report in PDF and Word formats. |
| [SHA-256 checksums](SHA256SUMS.txt) | Verify the package, report and this README after downloading them. |

## Experiments and equation numbers

The package checks each applicable model row against 105 stored SVNS plans (30 main experiments and 75 fleet-size runs). It also tests the effects of removing constraints on two toy instances and compares first-stage formulations using COPT on three small instances. The small-instance comparisons report feasible solutions, bounds and nonzero optimality gaps.

The reports, scripts and solver logs use equation numbers from the first revision. The package's `equation_crosswalk.csv` maps these to the published formulation. The package README explains which C-4-3 observations come from a 2,400-second log and which RC-4-3 observations come from separate confirmation runs.

## Run the checks

Extract the ZIP and follow its README. The archived records can be checked without COPT. To rerun the optimization, use the documented COPT installation and license requirements.
