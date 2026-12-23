# Mathematical baseline R1 — historical evidence

Date: 24 November 2026. Source: researcher-authored 03_KODA_AI_Olcum_ve_Benchmark.pdf, sections 03/02–03/04; corroborating consolidated presentation KODA_AI_Arastirma_Mimari_Benchmark_LinkedIn.pdf. These reports are not raw execution logs or independent replication.

| Component | Successful executions |
|---|---:|
| Turkish number parsing | 20086 |
| Decimal and fraction | 40030 |
| Place value | 50030 |
| Powers and roots | 60040 |
| Independent verification | 35 |
| Exact expression engine | 100 |
| Intent routing | 73 |
| MathService V0.12.1 | 43 |
| Total | 170437 |

## Synthetic benchmark subset
| Component | Tests | Reported elapsed seconds |
|---|---:|---:|
| Number parsing | 20020 | 0.412 |
| Decimal/fraction | 40000 | 0.506 |
| Place value | 50000 | 0.961 |
| Powers/roots | 60000 | 5.900 |
| Total | 170020 | approximately 7.778 |

Reported success 100% across these four controlled groups. Rounded component times sum to 7.779 s. Timing includes generation and checking, not user-facing latency. The subset is included in the 170437 total, not additional.

Verification: 14/14 correct results accepted; 21/21 incorrect results rejected; zero false accepts/rejects on these 35 cases. MathService V0.12.1 regression: 43/43, zero runtime errors in that run. Archive reported 19 source files and 13 reports.

## Limitations
Counts are successful test executions, not unique natural-language questions, training examples or proof of general mathematical reasoning. The source reports laboratory status, not production deployment. Raw logs and reproducibility artifacts remain to be reconciled. V2 results require a separate evidence entry. No 23 December experiment included.
