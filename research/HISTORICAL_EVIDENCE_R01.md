# Historical evidence — preliminary extraction

Cutoff: 22 December 2026 inclusive. Source: historical conversation compilation supplied by the researcher (249 pages). These are transcript-reported results, not independently reproduced benchmarks. Original artifacts remain to be reconciled.

| Experiment | Sample | Metric | Result | Evidence status |
|---|---:|---|---|---|
| Retrieval, 29 Sep | 90 | MiniLM Hit@1 / Hit@3 / Hit@5 | 88.89% / 92.22% / 92.22% | Transcript cites benchmark report |
| Retrieval, 29 Sep | 90 | MoganBERT Hit@1 / Hit@3 / Hit@5 | 93.33% / 95.56% / 95.56% | Transcript cites benchmark report |
| Retrieval, 29 Sep | 90 | MiniLM / MoganBERT MRR | 0.9065 / 0.9450 | Transcript |
| Retrieval, 29 Sep | 90 | MiniLM / MoganBERT nDCG@5 | 0.8907 / 0.9269 | Transcript |
| Retrieval, 29 Sep | 90 | Mean CPU latency, MiniLM / MoganBERT | 28.61 / 81.97 ms | Transcript |
| Retrieval, 16 Dec | 45 | E5-small Hit@1 / Hit@5 counts | 14 / 27 | Transcript |
| Retrieval, 16 Dec | 45 | Static 32D Hit@1 / Hit@5 counts | 7 / 19 | Transcript |
| Retrieval, 16 Dec | 45 | TF-IDF Hit@1 / Hit@5 counts | 21 / 35 | Transcript |
| Retrieval, 16 Dec | 45 | Hybrid Hit@1 / Hit@5 counts | 23 / 36 | Transcript |
| Retrieval, 16 Dec | 50 | MoganBERT / TF-IDF / hybrid Hit@1 counts | 30 / 32 / 34 | Transcript |
| Gemma training 18 evaluation | 120 | Base / training 17 / training 18 accuracy | 59.17% / 66.67% / 85.83% | Transcript |
| Gemma training 18 evaluation | 120 | False approvals, same order | 34 / 31 / 6 | Transcript |
| Gemma training 18 + review | 120 | Accuracy / false approvals | 85% / 4 | Transcript |
| Gemma training 19 evaluation | 120 | Base / training 18 / training 19 accuracy | 61.67% / 87.50% / 91.67% | Transcript |
| Gemma training 19 evaluation | 120 | False approvals, same order | 30 / 8 / 7 | Transcript |
| Gemma training 19 + review | 120 | Accuracy / false approvals | 85% / 3 | Transcript |
| G5-H | validation | Intent / concept / behavior F1 | 84.75% / 92.50% / 76.60% | Transcript |
| G5-H | validation | Operation F1 / joint accuracy | 62.30% / 66.03% | Transcript |
| G5-H | validation | Risky solve decisions / zero-F1 operation classes | 40 / 2 | Transcript |

## Interpretation
The September retrieval set included 78 automatically generated, source-near queries. Later retrieval sets are distinct and should not be treated as a controlled longitudinal comparison. Training 18 and 19 use different 120-example evaluation sets; comparisons are valid within each set, not as a single fixed-test trajectory. Review gating trades accuracy for fewer false approvals. Training 20 is a target, not a demonstrated result in the extracted evidence. G5-H has unresolved operation-class failures. No production or peer-review claim.

## Exclusions
23 December experiments, including E.12 outputs with 23 December source timestamps, are excluded from this historical snapshot. No private logs, paths, weights or datasets are distributed.
