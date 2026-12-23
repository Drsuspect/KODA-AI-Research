# Historical data integrity and failure analysis

Scope: historical transcript, through 22 December 2026. Evidence is transcript-level, not independent reproduction.

## G5-I-A — observed terminal output
| Check | Result |
|---|---:|
| Protected inputs verified | 13 |
| Training records / unique token sequences | 3900 / 3900 |
| Validation records / unique token sequences | 780 / 780 |
| Duplicate groups, either split | 0 |
| Intent, operation, behavior label conflicts, either split | 0 |
| Train-validation exact token overlap | 0 |
| Optimizer steps | 0 |
| Test records loaded | 0 |

Terminal status: G5_I_A_DATA_AUDIT_COMPLETED. Source: historical conversation compilation, G5-I-A terminal output.

Exact token disjointness does not demonstrate semantic or template-family disjointness, nor correctness of labels.

## G5-H — class imbalance and failure analysis
Source: historical compilation, G5-H analysis (rendered pages 33–34, one-based).
Expression calculation had 862 training examples; proportional allocation had 31 (27.8:1). Compound proportion and percentage change had 32 examples each, with reported F1 of 93.3% and 80%; percentage increase (32 examples) and reverse percentage (33 examples) had zero F1. Sample count alone does not explain these failures.

Behavior training distribution: solve 2900, clarify 380, refuse 220, no solution 100, retrieval 300 (total 3900). Solve dominates at 74.36%. The transcript reports that weighted behavior loss was not active in G5-H; this is a hypothesis for controlled investigation, not an established causal explanation.

## Reporting rules
Do not conflate audit PASS with model acceptance. Do not treat G5-I proposed targets or script print statements as observed results. No 23 December runs included.