# Experimental methodology

## Proposed reporting protocol
1. Freeze source versions, dataset manifests, seeds and configuration.
2. Audit duplicates, conflicting labels and overlap across splits.
3. Separate training, validation, family-isolated holdout and protected controls.
4. Compare rule-based and lexical baselines with learned approaches under equivalent splits.
5. Evaluate semantic counterfactuals and lexical shortcuts separately from model accuracy.
6. Report per-class metrics, confusion matrices, coverage and abstention outcomes.
7. Record hardware, runtime, latency percentiles and memory use.
8. Preserve failed runs and distinguish planned, executed and accepted experiments.

Protected controls must not be used for fitting or hyperparameter selection. Training and production acceptance require separate authorization.

## Evidence
Every published number should identify its source artifact, experiment revision, denominator, metric definition and verification status. Reproducibility is limited until sufficient artifacts can be released.
