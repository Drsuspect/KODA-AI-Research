# Resource efficiency evaluation

Resource efficiency is a research objective, not an established result. Compare models on identical tasks, input lengths, precision, hardware and batch sizes. Report median and p95 latency, peak RAM/VRAM, throughput, accuracy and coverage. Measure energy in joules per completed task with a documented measurement boundary; do not infer energy from latency alone. Separate training from inference costs and warm from cold runs.

Historical timing observations are documented in [research evidence](research/README.md). A controlled comparative resource benchmark remains pending.
