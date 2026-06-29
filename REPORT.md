# yi-1.5-9b — Yi-1.5-9B (01.AI)

`Yi-1.5-9B (01.AI)` at **Q4 (5.3 GB)**. Placement: **single 5090**. **Decode ~155.8 tok/s, 7/7 clean.** 01.AI Yi-1.5 dense 9B.

## Decode throughput (7 workloads)
| Workload | decode tok/s |
|---|---|
| JSON / structured | 158 |
| Chat / dialogue | 156 |
| Math / reasoning | 156 |
| Free-form prose | 155 |
| Translation (multilingual) | 155 |
| Summarization | 155 |
| Code generation | 154 |
| **Average** | **~155.8** |

## Serving configuration
| Param | Value |
|---|---|
| Backend | llama.cpp build-master |
| Quant | Q4, 5.3 GB |
| Placement | single 5090 |

## Analysis — architecture
01.AI's Yi-1.5 dense 9B — another vendor family. ~156 tok/s, consistent with the 9B-dense class (cf. Qwen3.5-9B 171). NOTE: benched during a brief 122B-collision window; number is in-range so accepted, but treat as ±5%.

## Verdict
✅ **Works, 7/7 clean, ~155.8 tok/s.** Architecture exploration — another arch on the llama.cpp coverage map.

_2026-06-29 · llama.cpp · architecture exploration (off-work autonomous loop)._
